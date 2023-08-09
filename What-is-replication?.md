From [Replication Slot in Postgres by Ladynobug](https://medium.com/@LadyNoBug/replication-slot-in-postgres-5059527a9e69): "A replication slot is a feature in PostgreSQL that ensures that the master server will retain the WAL logs that are needed by the replicas even when they are disconnected from the master."

tl;dr (but you should read that article by Ladynobug) replication slots record all database actions and allow you to `peek` at them (see what's in there) or `read them once` ... so it's similar to a typical queue system.

# Why would you use these?

There are tons of reasons and tons of alternatives. 

Example: You have a no-sql store (like Elastic-Search) that needs to be in-sync with your database. You could do this "the Rails way" with `after-save` type patterns. You could do this with a service type architecture that updates things. And either of those might be a better solution for you. At a previous company we ended up implementing replication slots for a few reasons:

1. You have multiple teams updating the database, not always from the Rails project, not always communicating with each other effectively, etc. Say someone just runs this in SQL `update users set admin=false` ... this won't hit any Rails code. Or say another team is using a different language and updating data and you want to capture it. Replication slots solve that

2. For large projects call backs like `after-save` become a huge mess, pretty quickly. Using a replication slot allows you to pull out logic required for changes into a clean code area that's simple to maintain, test, etc. 

# Gotchas with replication

## Replication Slot Size

If you don't keep up with reading from the slot it'll eventually get so large that reads from it time out. I haven't found a great solution to this yet (please let me know if you have ideas by creating [an issue](https://github.com/wiseleyb/koyo-postgres-replication/issues)). This is `data lossy` which could be a huge problem for some solutions. The way we dealt with this was to just rebuild the no-sql we were updating using the replication slot. You should seriously consider this issue though before going down this path. 

## Monitoring

For production code you really need to monitor this stuff via log analysis of some kind. This code provides some crude ways to do this via callbacks but you probably want to setup something like DataDog to monitor replication slot size, latency, etc. I might right up strategies around this in the future.

## Runaway slot size

As the replication slot size grows (because it's not being read from) you can eventually max out disk space on your postgres server. Thus the importance of monitoring. 