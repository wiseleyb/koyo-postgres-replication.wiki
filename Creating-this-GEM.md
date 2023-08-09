There are two main types of gems. 1) pure Ruby, 2) Rails based (sometimes called plugins or engines). This gem is Rails based. In theory this could be done as pure Ruby but I'm more comfortable with using Rails stuff like ActiveRecord, Rspec, etc. 

Created initial gem with

```
rails plugin new koyo-postgres-replication \
    --mountable \
    --skip-test \
    --dummy_path=spec/dummy \
    --skip-action-mailer \
    --skip-action-mailbox \
    --skip-action-text \
    --skip-active-job \
    --skip-active-storage \
    --skip-action-cable \
    --skip-asset-pipeline \
    --skip-javascript \
    --skip-hotwire \
    --skip-jbuilder \
    --no-api
```

Guide: https://www.hocnest.com/blog/testing-an-engine-with-rspec/