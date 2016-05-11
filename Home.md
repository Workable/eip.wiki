# how to add a TTL index

`db.aggregation_repository.createIndex( { "createdAt": 1 }, { expireAfterSeconds: 3600 } )`