Just some quick notes for developing/working-on this gem (if you're contributing, etc.)

Working with Rails Gems is similar to working with a Rails project. Just some quick notes.

# Getting started

Fork this gem from Github

Then:

```
bundle install
rspec spec
```

For `console`

```
bundle console
```

For complex testing/hacking - use one of the [sample apps](https://github.com/wiseleyb/rei-postgres-replication) or create a test Rails app and change the gem file to something like:

```
gem 'koyo-postgres-replication', path: '../../koyo/koyo-postgres-replication'
```

TODO: Flush this out more