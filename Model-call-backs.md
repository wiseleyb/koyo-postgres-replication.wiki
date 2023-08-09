There are two ways to find out about replication events. One is a global handler in `app/models/koyo_repl_handler_service#koyo_handle_all_replication(row)` which catches all events. The other is a model/table level event handler. This is how you register a model event handler.

In the example below `handle_replication` will be called whenever the `users` table has a create/update/delete event

See [DataRow spec](https://github.com/wiseleyb/koyo-postgres-replication/wiki/Koyo::Repl::DataRow-data-spec) for what `row` contains

```Ruby
class User < ApplicationRecord
  include Koyo::Repl::Mod

  # Register method for replication
  koyo_repl_handler :handle_replication

  # This is called when a row is created/updated/deleted
  # You don't want to do DB updates from this or you will likely
  # create an infinite loop
  # This needs to be REALLY fast if you have a lot of db traffic
  # For example: if you're doing something like calling an API from this
  # method you should async it (put it in Sidekiq, ActiveJob, etc)
  # See DataRow spec for info on what row contains
  # https://github.com/wiseleyb/koyo-postgres-replication/wiki/Koyo::Repl::DataRow-data-spec
  def self.handle_replication(row)
    puts row.to_yaml
  end
end
```