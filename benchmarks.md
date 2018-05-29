### Performance Comparison

*UPDATED*: As of 2.3.3, [Scribe is roughly three times faster than Log4J 2 (2.11.0)](https://jmh.morethan.io/?gist=https://gist.githubusercontent.com/darkfrog26/2adabe432f47aa97c7188bc62422fc45/raw/e1d14f1e65fefe22ea646408569a5462d7f924bd/benchmark.json)

Scribe is now the fastest logging framework in existence. Here is a chart comparing Log4J 2, Scala Logging, and Scribe:

![All Frameworks Graph](https://raw.githubusercontent.com/outr/scribe/master/work/images/2018.01.31.benchmark-all.png)

That's right. Scribe averages nearly 1.2 million logged records per second single-threaded. Log4J on the other hand
maxes out at roughly 652k per second.

In addition, to see the graph over time:

![All Frameworks Chart](https://raw.githubusercontent.com/outr/scribe/master/work/images/2018.01.31.benchmark-all-lines.png)

For more information [check out the blog post](http://www.matthicks.com/2018/02/scribe-2-fastest-jvm-logger-in-world.html)
