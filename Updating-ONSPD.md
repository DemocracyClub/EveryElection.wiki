Every ~3 months we need to update ONSPD. Polling Bot will [raise an issue](https://github.com/DemocracyClub/EveryElection/issues/313) to tell us about the new release.

Unfortunately we can't easily grab the zip straight from the ONS website any more (the big file downloads all generate a temporary expiring token to stop us from doing this). I've taken to grabbing the latest one and saving it in https://ons-cache.s3.amazonaws.com/ because we need to be able to grab it in the WhereDIV deploy scripts as well.

Then we can run `manage.py import_onspd_remote https://ons-cache.s3.amazonaws.com/onspd/ONSPD_MAY_2018_UK.zip` (for example) to import it. Downloading and unzipping that file requires more memory than a `t2.micro` has, so run it from a beefier instance.

This can be done [without disrupting production traffic](https://github.com/DemocracyClub/EveryElection/pull/558).