The event-bus can be used to pass around or react to events happening in LambdaCD, such as updates to the state of a pipeline run. 

It's based on the core.async [pub/sub](https://github.com/clojure/core.async/wiki/Pub-Sub) abstraction (a good introduction can be found [here](https://yobriefca.se/blog/2014/06/04/publish-and-subscribe-with-core-dot-asyncs-pub-and-sub/). 

# Usage

The main entry-point is the [lambdacd.event-bus](https://github.com/flosell/lambdacd/blob/master/src/clj/lambdacd/event_bus.clj) namespace with convenience-functions to publish and subscribe to events: 

* `publish [ctx topic payload]`: Publishes an event with a given `payload` for a particular `topic`
* `subscribe [ctx topic]`: Returns a channel with a subscription for events with the given `topic`. The events on this channel contain the `payload` and metadata about the event (e.g. the `topic`)
* `only-payload [subscription]`: Takes a channel (usually the result of `subscribe`) and returns a channel that contains only the payload for the event
* `unsubscribe [ctx topic subscription]`: Unsubscribe from a topic. Takes the result of `subscribe` and the `topic` subscribed to

# Events: 

Currently, the following topics are provided by LambdaCD: 

* `:step-finished`: Event that gets triggered after a build step is finished. Can be used to trigger notifications in other systems or to react a finished build step. For example used by [runners](https://github.com/flosell/lambdacd/blob/master/src/clj/lambdacd/runners.clj) to determine when to start a new pipeline-run. The payload looks like this: 
```clojure
{:build-number 3
 :step-id `(1 2 3)
 :final-result {:status :success :foo :baz}}
```
* `:step-result-updated`: Event that gets triggered whenever a step updates it's result. For example used by pipeline-state components to save updates pipeline state to disk. The payload looks like this: 
```clojure
{:build-number 3
 :step-id `(1 2 3)
 :step-result {:status :running}}
```

# Custom topics
Build pipelines or components can define their own classes of events just by publishing events to a topic of their choosing. For example, the [manual trigger](https://github.com/flosell/lambdacd/blob/master/src/clj/lambdacd/steps/manualtrigger.clj) uses this to notify build steps waiting for a user interaction once the user has clicked the trigger button in the UI. 