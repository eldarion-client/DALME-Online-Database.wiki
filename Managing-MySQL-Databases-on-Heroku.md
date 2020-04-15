We prefer the JawsDB MySQL add-on on Heroku

## Creating a backup
- Retrieve credentials from the `JAWS_<COLOR>` config var
- Parse out connection string:

```
# given mysql://pw2t70a26k4n9fii:ojhcqy7rps1oj3ug@hcm4e9frmbwfez47.cbetxkdyhwsb.us-east-1.rds.amazonaws.com:3306/pv6jjxqonibtku4a
export MYSQL_USER=pw2t70a26k4n9fii
export MYSQL_PASSWORD=ojhcqy7rps1oj3ug
export MYSQL_HOST=hcm4e9frmbwfez47.cbetxkdyhwsb.us-east-1.rds.amazonaws.com
export MYSQL_DB=pv6jjxqonibtku4a
```
- Pass variables to `mysqldump`:
```
mysqldump -h $MYSQL_HOST -u $MYSQL_USER -p$MYSQL_PASSWORD --column-statistics=0 --add-drop-database $MYSQL_DB > backup.sql
```

## Loading a new dump
- Add a new `jawsdb:leopard` resource ([https://dashboard.heroku.com/apps/dalme-online/resources/new?addonService=jawsdb](https://dashboard.heroku.com/apps/dalme-online/resources/new?addonService=jawsdb)
- Retrieve credentials from the `JAWS_<COLOR>` config var
- Parse out connection string:

```
# given mysql://pw2t70a26k4n9fii:ojhcqy7rps1oj3ug@hcm4e9frmbwfez47.cbetxkdyhwsb.us-east-1.rds.amazonaws.com:3306/pv6jjxqonibtku4a
export MYSQL_USER=pw2t70a26k4n9fii
export MYSQL_PASSWORD=ojhcqy7rps1oj3ug
export MYSQL_HOST=hcm4e9frmbwfez47.cbetxkdyhwsb.us-east-1.rds.amazonaws.com
export MYSQL_DB=pv6jjxqonibtku4a
```
- Load dump
```
mysql  \
  --user=$MYSQL_USER \
  --password=$MYSQL_PASSWORD \
  --host=$MYSQL_HOST \
  $MYSQL_DB < <dump.sql>
```
- Update `DATABASE_URL` with the value of the `JAWS_COLOR` config var
- Delete any unused JawsDB resources
## Resources
[JawsDB Docs](https://devcenter.heroku.com/articles/jawsdb)