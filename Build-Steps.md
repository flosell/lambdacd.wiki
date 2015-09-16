# Contract

LambdaCD build steps are regular clojure functions that fulfil a lightweight contract:

* They must take two arguments, `args` and `ctx`
* They must return a map with at least the key `:status` set.

This makes the following the minimal correct LambdaCD build step:

```clojure
(defn some-step [args ctx]
  {:status :success})
```

# Input

## `args`

The first argument taken by any LambdaCD build step is used to share data between build steps.
It contains the output of the previous build-step plus, potentially, global values under the `:global` key.

Container-Steps like `with-git` might also use `args` to communicate information to their children (e.g. the `:revision` in the case of `with-git`).
Details on this can be found in the [documentation](/flosell/lambdacd/wiki/Container-Steps) of the respective container steps.

## `ctx`

The second argument taken by any LambdaCD build step is used to access the LambdaCD context it is running in and provides meta-information about the current step and data to access LambdaCD APIs.

# Output

Every LambdaCD build step must return a map that contains the output of the step that will be passed on to the next step as `args`.
This can be arbitrary data but a few keys have special meaning or are manditory:

* `:status` (mandatory): Communicates the steps state. Can be `:success`, `:failure`, `:waiting` (only makes sense while a step is running) or `:killed`.
  Pipeline Steps need to be successful for the pipeline to continue.
  Missing or other `:status` values will be treated as a failure of the step.
* `:out` (optional): The console output of this step that will be displayed in the UI
* `:global` (optional): Value must be a map. All key-value-pairs in this map will be provided to all subsequent steps under the `:global`-key of `args`.
  If more than one step returns global values, those will be merged.
  Global values can be helpful for information that is relevant for all steps in the pipeline, e.g. the version of artifacts built early in the pipeline
