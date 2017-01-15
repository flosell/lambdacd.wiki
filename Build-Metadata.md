# Overview

_introduced in version 0.13.0_ 

Build Steps can retrieve and change build metadata by accessing the atom `:build-metadata-atom` in `ctx`. Changes to this atom are automatically persisted and available throughout the build. This can be used to manage state that should be shown to the user in the UI or to manage state for higher level APIs. 

# Reserved Values

Build Metadata is a map of mostly arbitrary values. However, some have special meaning for LambdaCD or a supporting library: 

_none so far_

# Supporting functions 

* `lambdacd.steps.support/assoc-metadata!` is a shorthand that simplifies an `assoc` on the build-metadata
