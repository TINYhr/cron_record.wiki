# Store cron parts

Each part of cron (minute is not supported, hour, day, month, day of week) is stored separated as bigint, which used as a bit range. Using bit range, we could store more than 1 number, to support range.

```
i.e. month:
1 => 2
3 => 8
1,2,3 => 2 + 4 + 8 = 14
* = 1,2,3...11,12 => 2 + 4 + ... + 2048 + 4096 = 8190
```

This keeps data integrity but still support better in query. 

# Query cron

When query cron by a specific moment, we just simply compare if time part is in according bit range or not. 

```
i.e. Query Jan against month_part = 2
Jan = 1
BIT_CONVERT[1] = 2
Query: 2 & 2 = 2 >= 1 => match

Query Feb against month_part = 2
Jan = 2
BIT_CONVERT[2] = 4
Query: 4 & 2 = 0 < 1 => not match

Query Feb against month_part = 14 = 2 + 4 + 8
Jan = 2
BIT_CONVERT[2] = 4
Query: 4 & 14 = 4 >= 1 => match
```

The conner case is with weekday, which make query a bit more complex. If both day and day of week are present (not match any), any day matches one of those 2 conditions are matched.

```
i.e. cron "0 1 1 * 2" with match "At 01:00 on day-of-month 1 and on Tuesday."
if today was 2020-06-04
next at 2020-06-09 01:00:00
then at 2020-06-16 01:00:00
then at 2020-06-23 01:00:00
then at 2020-06-30 01:00:00
then at 2020-07-01 01:00:00
```

Ref [crontab.guru](https://crontab.guru/#0_1_1_*_2)

## Match any query

`*` are stored as all bits enabled, so any values are matched

# Example

```
cron = "0 15 * * 2"
```

Will be stored as:

```
"cron_hour"=>32768,
"cron_day"=>4294967294,
"cron_month"=>8190,
"cron_day_of_week"=>4
```

When query:

```
Time.new(2020, 6, 2, 15, 0, 0, 0)
=> 2020-06-02 15:00:00 +0000
```

This time will be converted to

```
hour: CronRecord::BIT_CONVERT[time_at.hour] => 32768
day: CronRecord::BIT_CONVERT[time_at.day] => 4
month: CronRecord::BIT_CONVERT[time_at.month] => 64
day_of_week: CronRecord::BIT_CONVERT[time_at.wday]) => 4
```

Then compared against cron parts:

```
hour: 32768 & 32768 = 32768
day: 4294967294 & 4 = 4
month: 8190  & 64 = 64
day_of_week: 4 & 4 = 4
```

So at `Time.new(2020, 6, 2, 15, 0, 0, 0)`, cron will be matched. 

See detail in unit test document outputs and explanation in [Testing](https://github.com/TINYhr/cron_record/wiki/Testing)

