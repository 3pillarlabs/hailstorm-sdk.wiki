## Introduction

This is a collection of configuration options for power users.

## Master Slave Mode

Hailstorm does not use JMeter master slave mode by default. To enable it -
```ruby
Hailstorm.application.config do |config|
  config.master_slave_mode = true
end
```

## Maximum Threads per Agent

Hailstorm arbitrarily increases the number of threads per AWS instance as the instance size is increased. Thus,
a ``t2.small`` instance will have less number maximum of threads than a ``m3.large``. The default number of threads per
default ``m3.small`` instance is around 50. To control this, use the ``cluster.max_threads_per_agent`` property on a per cluster basis.

```ruby
Hailstorm.application.config do |config|
  # EC2 configuration
  config.clusters(:amazon_cloud) do |cluster|
    cluster.access_key  = 'ARIBJPJYFZNVWTYR7NQB'
    cluster.secret_key  = 'B+{Kr;<^Cxt:(Z*4>Bc4#z%r7Kdd9&J(?cwa}{7@'
    cluster.region      = 'us-east-1'
    cluster.max_threads_per_agent = 100
  end
end
```

## Samples Breakup Intervals

The generated report displays a percentage breakup of the request time of samplers per page as per the intervals setup. The default intervals are set as 1,3,5. This example will illustrate the point in more detail:

Suppose you generate 10 requests for a page and get the following response times (in seconds): 1.2, 0.2, 1.0, 3.0, 3.3, 5.1, 0.1, 5.2, 4.1, 6.0.

Given this breakup of the response time for this page will be reported as follows (s - second):

---------------|--------------|---------------|---------------|--------------
**Interval**   | Less than 1s | From 1s to 3s | From 3s to 5s | Over 5s
**Count**      | 2            | 3             | 3             | 3
**Percentage** | 20%          | 20%           | 30%           | 30%

You can add/remove more intervals using the ``samples_breakup_interval`` property:
```ruby
Hailstorm.application.config do |config|
  config.samples_breakup_interval = "1,3,5,10" # don't forget the quotes!
end
```
