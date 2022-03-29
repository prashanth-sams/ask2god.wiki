#### MongoDB export database

```
mongodump --uri 'mongodb://localhost:27017' --db manager --out .
```

#### MongoDB restore database
```
mongorestore -d manager -c manager manager.bson
```

#### list databases, drop database
```
mongo

> show databases
> use manager
> db.dropDatabase()
```