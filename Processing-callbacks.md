When processing callbacks in `app/models/koyo_repl_handler_service#koyo_handle_all_replicaion(row)` or `app/models/{some-model}.rb#handle_replication(row)` there are some best practices.

1. Don't do database updates from these methods or you risk an infinite loop.
2. The code in these methods needs to be REALLY fast if you have a busy database. You probably want to just call an async method to Sidekiq or ActiveJob from these methods. 

# Gotchas

When calling async systems like Sidekiq or ActiveJob remember that if you're running multiple servers you risk having things processed out-of-order... and order generally matters for database changes.

Some solutions to this: 

1. setup a separate sidekiq/activejob server just for this system. See [this thread on how to do this with Sidekiq](https://www.reddit.com/r/rails/comments/vtd8j6/how_configure_multiple_sidekiq_instance_with/)
2. We ended up just dumping to a super simple Redis queue and created a super simple server to pull from that. 

Both of these solutions add to server costs. This should be considered before adopting the strategy of using a replication-slot