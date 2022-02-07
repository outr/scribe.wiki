### Performance Comparison

*UPDATE*: For the benchmark visualization for the latest data (2022.02.06): https://jmh.morethan.io/?source=https://raw.githubusercontent.com/outr/scribe/master/work/benchmark/2022.02.06.benchmarks.json

*UPDATED*: 2.6.0 Release (2018.08.27), [Scribe is just shy of four times faster than Log4J 2 (2.11.1)](http://jmh.morethan.io/?gist=https://gist.githubusercontent.com/darkfrog26/86a625b3a9a5e91e5228334b5e422bc6/raw/7727cc81a16fd3396a5a893f6be3ada0e119eece/scribe-2018.08.27.benchmarks.json)
*UPDATED*: As of 2.3.3, [Scribe is roughly three times faster than Log4J 2 (2.11.0)](http://jmh.morethan.io/?gist=https://gist.githubusercontent.com/darkfrog26/2adabe432f47aa97c7188bc62422fc45/raw/e1d14f1e65fefe22ea646408569a5462d7f924bd/benchmark.json)

Scribe is now the fastest logging framework in existence. Here is a chart comparing Log4J 2, Scala Logging, and Scribe:

![All Frameworks Graph](https://raw.githubusercontent.com/outr/scribe/master/work/images/2018.08.28.benchmark-all.png)

Scribe synchronously averages over 2.1 million logged records per second single-threaded. Log4J, on the other hand, maxes out at roughly 587 thousand per second.

In addition, to see the graph over time:

![All Frameworks Chart](https://raw.githubusercontent.com/outr/scribe/master/work/images/2018.08.28.benchmark-all-lines.png)

## Log4J vs Scribe
![Log4J vs Scribe](https://raw.githubusercontent.com/outr/scribe/master/work/images/2018.08.28.benchmark-log4j.png)

## Log4J Trace vs Scribe
To clarify what we mean by "trace", this includes trace details for the class, method, and line numbers in each log record.
![Log4J Trace vs Scribe](https://raw.githubusercontent.com/outr/scribe/master/work/images/2018.08.28.benchmark-log4j-trace.png)

## ScalaLogging vs Scribe
![ScalaLogging vs Scribe](https://raw.githubusercontent.com/outr/scribe/master/work/images/2018.08.28.benchmark-scala-logging.png)

## Scribe vs Scribe Async
![Scribe vs Scribe Async](https://raw.githubusercontent.com/outr/scribe/master/work/images/2018.08.28.benchmark-async.png)

For more information [check out the original blog post](http://www.matthicks.com/2018/02/scribe-2-fastest-jvm-logger-in-world.html)

Charts generated [using nilskp's jmh-charts](https://nilskp.github.io/jmh-charts/)
