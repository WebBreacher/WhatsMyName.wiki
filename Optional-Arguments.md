`-h`, `--help`
show this help message and exit

`-u USERNAME`, `--username USERNAME`
If this param is passed then this script will perform the lookups against the given user name instead of running checks against the JSON file.

`-se`, `--stringerror`
Creates a site by site file for files that do not match strings. Filenames will be `se-(sitename).(username)`

`-s [SITE [SITE ...]], --site [SITE [SITE ...]]`
If this parameter is passed the script will check only the named site or list of sites.

`-d`, `--debug`
Enable debug output