Because LambdaCD is more than a simple ring-handler (i.e. it has background-threads with side effects), just passing the UI ring-handler to lein-ring is going to produce some strange behaviour. 

To get auto-reloading to work with [lein-ring](https://github.com/weavejester/lein-ring), we therefore need to make sure our pipelines get shut-down (using the [shutdown-sequence](https://github.com/flosell/lambdacd/wiki/Configuration)) and re-started (using a [runner](https://github.com/flosell/lambdacd/wiki/Pipeline-Runners)) on reload. 

For details and a full example, see:  
* https://github.com/flosell/lambdacd-auto-reload-example
* [LambdaCD issue #153](https://github.com/flosell/lambdacd/issues/153)