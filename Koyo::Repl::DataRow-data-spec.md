We pass `row` to `app/models/koyo_repl_handler_service#koyo_handle_all_replication` and any model [that has registered a callback](https://github.com/wiseleyb/koyo-postgres-replication/wiki/Model-call-backs). We have a helper class - but the raw data is available as well. Here are some examples:

We wrap `row` in `Koyo::Repl::DataRow` just to help with parsing a bit. See raw examples of data returned from Postgres below

```
dr = Koyo::Repl::DataRow.new(raw_json_from_postgres) # see examples below
dr.row       # raw json from Postgres
dr.kind      # inster/update/delete
dr.table     # table being changed
dr.id        # id of table being changed, this is null for tables with composite keys
dr.id_type   # integer or uuid, this is null for tables with composite keys
dr.ids       # ids of table (Array) - for composite primary key table
dr.id_types  # id_types of table (Array) - for composite primary key table
dr.columns   # all columns from table (array)
dr.column_types # all types for all columns from table (array - indexes to dr.columns)
dr.values.   # all values from table (array - indexes to dr.columns)
```

# Examples of data from Postgres Replication Slots

## Create

`User.create(name: "Test-name #{Time.now}")`

```
{"kind"=>"insert",
 "schema"=>"public",
 "table"=>"users",
 "columnnames"=>["id", "name", "created_at", "updated_at"],
 "columntypes"=>["bigint", "character varying", "timestamp(6) without time zone", "timestamp(6) without time zone"],
 "columnvalues"=>[2, "Test-name 2023-08-13 10:40:26 -0700", "2023-08-13 17:40:26.096609", "2023-08-13 17:40:26.096609"]}
```

## Delete

`User.last.destroy`

```
{"kind"=>"delete",
 "schema"=>"public",
 "table"=>"users",
 "oldkeys"=>{"keynames"=>["id"], "keytypes"=>["bigint"], "keyvalues"=>[2]}}
```

## Update 

`User.first.update_columns(name: "Test-name2 #{Time.now}")`

```
{"kind"=>"update",
 "schema"=>"public",
 "table"=>"users",
 "columnnames"=>["id", "name", "created_at", "updated_at"],
 "columntypes"=>["bigint", "character varying", "timestamp(6) without time zone", "timestamp(6) without time zone"],
 "columnvalues"=>[1, "Test-name2 2023-08-13 10:44:13 -0700", "2023-08-13 17:35:49.462156", "2023-08-13 17:35:49.462156"],
 "oldkeys"=>{"keynames"=>["id"], "keytypes"=>["bigint"], "keyvalues"=>[1]}}
```

## Composite keys

While this isn't "the way to do things in Rails" if you're dealing with tables that have multiple primary keys in Postgres the data changes around `id` and `oldkeys`

### Composite:Create

Note that it no longer gives you information on `id`. DataRow.id/id_type will be nil in this case.

```
{"kind"=>"insert",
 "schema"=>"public",
 "table"=>"user_interests_non_rails",
 "columnnames"=>["user_id", "interest_id", "created_at", "updated_at"],
 "columntypes"=>["integer", "integer", "timestamp(6) without time zone", "timestamp(6) without time zone"],
 "columnvalues"=>[69, 61, "2023-08-20 15:59:57.826607", "2023-08-20 15:59:57.826607"]}
```

### Composite:Update

Note this now sets `ids` and `id_types` while `id` and `id_type` will be null.

```
{"kind"=>"update",
 "schema"=>"public",
 "table"=>"user_interests_non_rails",
 "columnnames"=>["user_id", "interest_id", "created_at", "updated_at"],
 "columntypes"=>["integer", "integer", "timestamp(6) without time zone", "timestamp(6) without time zone"],
 "columnvalues"=>[61, 67, "2023-08-20 16:09:07.506977", "2023-08-20 15:57:17.301382"],
 "oldkeys"=>{"keynames"=>["user_id", "interest_id"], "keytypes"=>["integer", "integer"], "keyvalues"=>[61, 67]}}
```

### Composite:Delete

Note this now sets `ids` and `id_types` while `id` and `id_type` will be null.

```
{"kind"=>"delete",
 "schema"=>"public",
 "table"=>"user_interests_non_rails",
 "oldkeys"=>{"keynames"=>["user_id", "interest_id"], "keytypes"=>["integer", "integer"], "keyvalues"=>[61, 70]}}
```