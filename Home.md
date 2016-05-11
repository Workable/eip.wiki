# how to add a TTL index

`db.aggregation_repository.createIndex( { "createdAt": 1 }, { expireAfterSeconds: 3600 } )`

To reconfigure the index with a different expireAfterSeconds value: drop and recreate the index