LambdaCD uses [Logback](http://logback.qos.ch/) as a logging framework. 

No special logging configuration is shipped by default which can make the output very noisy. You can use all the normal ways to configure logback to change this. For example, place a `logback.xml` file in your projects `resources` folder. The LambdaCD repo contains an [example](https://github.com/flosell/lambdacd/blob/master/resources/logback.xml) that configures Logback to `stdout` and makes the output less noisy. 

For details, refer to the [Logback Manual](http://logback.qos.ch/manual/configuration.html).  