# Intro

Whoops. For whatever reason, we've got the wrong geographies assigned to some divisions and no one noticed until a user raises an issue. This page covers the process for fixing our boundary data after we've already created elections that use it.

# Triage Process

## Fix the elections
The first port of call is correcting the affected elections' `division_geography_id`. First, create a list of (`election_id`, `correct_division_geography_id`) tuples.

Ex:
```python
to_change = [
    ("local.shropshire.oswestry-south.2025-05-01", 22292),
    ("local.shropshire.oswestry-south-east.2025-05-01", 22291),
    ("local.shropshire.oswestry-north-east.2025-05-01", 22294),
    ("local.shropshire.oswestry-north.2025-05-01", 22293),
]
```

In a django shell on the production instance, run something like:


```python
for election_id, geog_id in to_change:
    print(election_id, geog_id)
    ee = Election.public_objects.get(election_id=election_id)
    ee.division_geography_id = geog_id
    ee.save()
```

For this change to show up on downstream sites, we have to re-create the parquet files. (TODO: add link to this process). Because we de-normalise the `division_geography` on the election model, our sites should no longer be showing the bad boundaries after the parquet files are updated. However, we still need to correct the link between division and geography, otherwise future elections will be made with the same problem.

## Fix the Database

`DivisionGeography` and `OrganisationDivision` have a one-to-one relations, so to do any swapping around, we'll need to work around a few database constraints.

We can't just set two `DivisionGeography`s to point at the same `OrganisationDivision`, because the Unique constraint is `IMMEDIATE`, meaning it's checked at the end of each statement. So our alternative is to free up one `OrganisationDivision` by pointing it's `DivisionGeography` to somewhere else and then swap things around.

However, We can't set a `DivisionGeography`'s `division_id` to None or a non-existent id, because of the ForeignKey constraint. Luckily, the ForeignKey constraint is `DEFERRED`, meaning it won't be checked until the end of a transaction. So, if we wrap our code in a transaction, then we can get away with it:

```python
with transaction.atomic():
     # Grab the divisions you want to swap (in this case oswestry_south mistakenly has oswestry_south_east's geography and vice-versa)
     oswestry_south_div = OrganisationDivision.objects.get(pk=33942) 
     oswestry_south_east_div = OrganisationDivision.objects.get(pk=33943)
     # Grab the geographies you want to swap:
     oswestry_south_geog = DivisionGeography.objects.get(pk=22292)
     oswestry_south_east_geog = DivisionGeography.objects.get(pk=22291)
     # Set one geographies division_id to a non-existent division and save it
     oswestry_south_geog.division_id = 99999 # This is possible because we're in a transaction
     oswestry_south_geog.save()
     # Assign the correct geography to the newly freed up division:
     oswestry_south_east_geog.division = oswestry_south_east_div
     oswestry_south_east_geog.save()
     # Correct the the other division
     oswestry_south_geog.division = oswestry_south_div
     oswestry_south_geog.save()
```

Note that this won't work without the transaction because of the FK constraint.

Alternatively, you could do this directly in the DB:

```sql
BEGIN;
UPDATE organisations_divisiongeography
    SET division_id = 999999   -- out of range
WHERE id = 22292;
UPDATE organisations_divisiongeography
    SET division_id = 33943   -- correct
WHERE id = 22291;
UPDATE organisations_divisiongeography
    SET division_id = 33942   -- correct
WHERE id = 22292;
COMMIT;
```

Now future elections will be made with the correct boundaries.