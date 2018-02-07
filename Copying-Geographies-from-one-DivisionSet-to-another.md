I've needed to do this twice. If it happens again, its probably worth generalising and making a management command for this:

```python
# old_divset_id=NNNN
# new_divset_id=NNNN

old_divset = OrganisationDivisionSet.objects.get(pk=old_divset_id)
new_divset = OrganisationDivisionSet.objects.get(pk=new_divset_id)

geographies = [(div.name, div.geography) for div in old_divset.divisions.all()]

for name, geog in geographies:
    # get the corresponding division from the new division set based on name match
    div = OrganisationDivision.objects.get(name=name, divisionset=new_divset)

    geog.pk = None  # unset the PK so this is a 'new' object
    geog.division_id = div.id  # set the division id 
    geog.save()  # re-save a new geography record

    # attach it to the target division
    div.geography = geog
    div.save()
```