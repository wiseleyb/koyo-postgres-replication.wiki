This is Rspec-specific. I apologize if you're using test-unit. 

By default rspec specs run inside database transactions. This is a fast way to run things but doesn't work with replication slots since the replication slot is only updated when something is committed. 

To get around this I recommend using [Database Cleaner](https://github.com/DatabaseCleaner/database_cleaner)

Add this to your `Gemfile` and `bundle install`

```
group :test do
  gem 'database_cleaner-active_record'
end
```

Then change `spec/rails_helper.rb` like so:

```
RSpec.configure do |config|
  config.use_transactional_fixtures = false
  DatabaseCleaner.strategy = :truncation
```

You can see one of the example projects for a working example like [this Rails 7 example](https://github.com/wiseleyb/rei-postgres-replication/blob/rails-7-example/spec/rails_helper.rb)