# Accessing State

The current and past state of pipelines and their structure can be accessed through the functions in [`lambdacd.state.core`](https://github.com/flosell/lambdacd/blob/master/src/clj/lambdacd/state/core.clj). This namespace provides a stable, easy to use wrapper around the functionalities of the pipeine state component. For details, see the inline docstrings in the code. 

# Implementing custom storage

By default, LambdaCD saves the history of pipeline-runs on disk in the LambdaCD home-dir (see [Configuration](https://github.com/flosell/lambdacd/wiki/Configuration)). This behaviour can be replaced by implementing a custom pipeline state component and passing it to `assemble-pipeline` as an additional parameter. For example, [SimonMonecke](https://github.com/SimonMonecke) created an [implementation](https://github.com/SimonMonecke/lambdacd-mongodb) saving state in MongoDB

To create a custom pipeline state component, implement the protocols in [`lambdacd.state.protocols`](https://github.com/flosell/lambdacd/blob/master/src/clj/lambdacd/state/protocols.clj).