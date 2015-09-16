# Structure

The structure of a pipeline in LambdaCD is defined as a [syntax-quoted](https://blog.8thlight.com/colin-jones/2012/05/22/quoting-without-confusion.html) list of functions. 

```clojure
(def pipeline
  `(
    (either
      wait-for-manual-trigger
      wait-for-repo)
    (with-repo
      run-tests
      compile-and-deploy)))
```

Those functions are the [Build Steps](/flosell/lambdacd/wiki/Build-Steps). You can either directly put in functions that fulfill the build-step contract or calls to a function that returns a function that fulfills the same contract. Those functions will be evaluated when starting the pipeline. 

# Parameterization

Pipeline Structures don't have to be static. They can be generated on the fly, using all the usual methods for dealing with (syntax-quoted) lists.
They can be concatenated, filtered, mapped.
Specifically, the unquote-operator `~` can be used to include dynamic values:

```clojure
(defn mk-pipeline-def [repo-uri test-command]
  `(
     wait-for-manual-trigger
     (with-repo ~repo-uri
                (run-tests ~test-command)
                publish)))
```

See also [Howto](/flosell/lambdacd/tree/master/doc/howto.md)