* Automated backups snapshot every 5 minutes, can restore to basically any time.  Max retention 35 days
* Micro is on the [free usage tier](http://aws.amazon.com/free/)
* scales 5gb - 3tb
* multi AZ, primary automatically fails over to secondary -- transparently

## postgresql.conf

* db parameter groups, can configure via formulas (based on available memory, etc)
* sets config file if "static" apply type

* version 9.3.1
* wizard for creating (or CLI)

## Permissions

* superuser role + `rds_superuser` role

## Extensions

* rds.extensions parameter (lists all available extensions -- not just PostGIS)

## Moody's

* Good experience
* If you're already using PostgreSQL, easy to switch
* Lots of stuff becomes easy (read replicas, backups, etc)

## Questions

* pgdump
* logs available via API, including slow query
* moving legacy data (Moody's guy said flat files)
