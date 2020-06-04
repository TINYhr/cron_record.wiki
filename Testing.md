# Unit test

All tests aim to make sure of statement coverage. 
It also provides ActiveRecord integration, we'll perform test with ActiveRecord model. 

# Integration tests

This should be cron variants. These test are verbose and not run on CI automatically. `CronRecordTestHelper` will try to generate all supported cron string, then use `fugit` (which lays under sidekiq scheduler) to generate 2 times, matched and unmatched generated cron to test. `cron_record` must pass `fugit` test to be used. 