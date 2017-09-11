# System Cron:
_**17 * /10 * * * * root /opt/scripts/sync-deployments.sh**_

At 17 seconds past the minute, every 10 minutes, rsync the FTP server to the private ERDDAP folders.

_**18 18 8 * * * ec2-user /home/ec2-user/bin/backup_mongo.sh > /home/ec2-user/backup_mongo.log 2>&1**_

Backup the mongo database everyday at 8:18 am to a zip file and push to s3 bucket (s3://ioosngdac/backups/)

_**19 0 19 6 * * root /root/archive-access-logs.sh > /root/archive-access-logs.log 2>&1**_

On the 6th day of the month backup the access logs

# Glider Cron:

_**@hourly source ~/.bash_profile && workon gliderdac && ~/full_sync > ~/sync.log 2>&1**_
 
Runs Hourly at top of hour.
 
Runs the following script:

### create/delete directories for public erddap/thredds
_**~/glider-dac/scripts/create_data_dirs /data/data/priv_erddap /data/data/pub_erddap /data/data/thredds**_

The above command will copy the structure of the priv_erddap dirs (expected to be user1/deployment1, user1/deployment2, user2/deployment1...) to pub_erddap and thredds subdirs. NO FILES ARE COPIED.

This script is used to pre-create the locations that will be used to hold the product of making
wget calls to the private erddaps.
 
### create catalogs
_**~/glider-dac/scripts/build_erddap_catalog.py priv_erddap /data/data/priv_erddap /data/catalog /home/glider/ioosngdac/erddap/templates/private**_

Build the ERDDAP catalogs for the private ERRDAP server.

Function Arguments:
1. ('mode', choices=['priv_erddap', 'pub_erddap'], help='Which ERDDAP to build the catalog for')
2. ('data_dir', help='The directory where netCDF files are read from')
3. ('catalog_dir', help='The directory where the datasets.xml will reside')
4. ('templates', help='The directory where the XML templates exist')
5. ('-r', '--root-dir', help='The directory where the root netCDF files are, and the deployment.json files')

_**~/glider-dac/scripts/build_erddap_catalog.py pub_erddap /data/data/pub_erddap -r /data/data/priv_erddap /data/catalog /home/glider/ioosngdac/erddap/templates/public**_
 
Same as above for the public ERRDAP server.
 
_**15 * /2 * * *  source ~/.bash_profile && workon gliderdac && python ~/glider-dac/scripts/replicatePrivateErddapDeployments.py > ~/wget.log 2>&1**_
 
Every 2 hours, this is checking the private ERDDAP server for datasets that don’t exist on public server. If its been updated, it downloads new aggregated datasets to the public server

_**0 * /6 * * * source ~/.bash_profile && workon gliderdac && python ~/glider-dac/scripts/replicatePrivateErddapDeployments.py -f > ~/wget.log 2>&1**_

Every 6 hours this is checking the private ERDDAP server for datasets that don’t exist on public server. If its been updated, it downloads new aggregated datasets to the public server. The -f flag simply forces it to check all deployments, not just recent ones.
 
_**@daily source ~/.bash_profile && workon gliderdac && python ~/glider-dac/scripts/download_waf.py /data/catalog/waf -e http://data.ioos.us/gliders/erddap -s .erddap >/dev/null 2>&1**_

A script to scrape ISO 19115 Documents from a running ERDDAP instance. In the case of Glider DAC, this should download from the public ERDDAP instance. The documents should be in a directory with no other contents and served as a static directory.

Function arguments:
1. ('destination', help='Folder to download the ISO documents into')
2. ('-e', '--erddap', help='URL to ERDDAP, example: http://coastwatch.pfeg.noaa.gov/erddap')
3. ('-t', '--thredds', help='URL to THREDDS catalog.xml, example: http://data.ioos.us/gliders/thredds/catalog.xml')
4. ('-s', '--suffix', help='Suffix for the file to include a filename suffix to prevent service clobbering')
 
_**@daily source ~/.bash_profile && workon gliderdac && python ~/glider-dac/scripts/download_waf.py /data/catalog/waf -t http://data.ioos.us/gliders/thredds/catalog.xml -s .thredds >/dev/null 2>&1**_

Same as above but for the Thredds catalog

_***/10 * * * * source ~/.bash_profile && workon gliderdac && cd ~/glider-dac-status && python manage.py get_status > ~/logs/get_status.txt 2>&1**_

Every 10 minutes update the Glider-Dac status page JSON feed. It’s the get_dac_status method here: https://github.com/ioos/glider-dac-status/blob/master/status/tasks.py

Status page is here: https://data.ioos.us/gliders/status/

_***/15 * * * * /bin/bash /home/glider/ncei_archive.sh >/dev/null 2>&1**_

Every 15 minutes this script runs to create symlinks of archivable datasets and generate an MD5 sum. Script is located at glider-dac/scripts/archive_datasets.py.

_**@daily source ~/.bash_profile && workon gliderdac && cd ~/glider-dac && source .env && python migrations/20150916_checksum.py > /dev/null 2>&1**_
 
_**@daily source ~/.bash_profile && workon gliderdac && cd ~/glider-dac-status && python status/profile_plots.py $PWD/web/static/profiles > ~/logs/profiles.log 2>&1**_

Every day, builds a directory of profile plots from the GliderDAC deployments.

_**@daily /bin/bash /home/glider/update_wmo.sh > /home/glider/update_wmo.log 2>&1**_
 
A script to get WMO IDs and attribution from netCDF files and apply them to the dataset in mongo

_**12 19 * * * /home/glider/apply_qartod.sh > /home/glider/logs/apply_qartod.log 2>&1**_
 
Once a day at 7:12 pm, the qartod script is run on the deployments (glider-dac/scripts/glider_qartod.py). Each of the providers are listed individually in this bash script. This needs to be updated. 

Example:

```
$PYTHON scripts/glider_qartod.py -c data/qc_config.yml -v -r /data/data/priv_erddap/aoml
$PYTHON scripts/glider_qartod.py -c data/qc_config.yml -v -r /data/data/priv_erddap/bios
$PYTHON scripts/glider_qartod.py -c data/qc_config.yml -v -r /data/data/priv_erddap/corie
$PYTHON scripts/glider_qartod.py -c data/qc_config.yml -v -r /data/data/priv_erddap/drudnick
$PYTHON scripts/glider_qartod.py -c data/qc_config.yml -v -r /data/data/priv_erddap/lfiorentino
```

_**13 4 * * * source ~/.bash_profile && workon gliderdac && cd ~ && aws s3 sync /data/submission > ~/logs/glider-backups.log 2>&1**_

Once a day at 4:13 am, the FTP directory (/data/submission) is synced to S3.

_**@daily source ~/.bash_profile && /home/glider/bin/backup-logs.sh >/dev/null 2>&1**_

Every day, this script will zip up rotated logs in ~/logs and upload them to S3 then delete them.



