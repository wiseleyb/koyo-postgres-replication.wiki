We pass `row` to `app/models/koyo_repl_handler_service#koyo_handle_all_replication` and any model [that has registered a callback](https://github.com/wiseleyb/koyo-postgres-replication/wiki/Model-call-backs). We have a helper class - but the raw data is available as well. Here are some examples:

TODO: flush this out