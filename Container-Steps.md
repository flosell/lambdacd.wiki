**under construction**

# Git

## `wait-for-git [ctx repo-uri branch options]`

Step that waits for a commit on the specified branch in the specified repository. Polls the repository in regular intervals.

Options are key-value pairs:

* `:ms-between-polls`: The number or milliseconds to wait between two polling requests to the repository (default: 10000 i.e. 10 seconds)

Returns:

* `:revision`: The revision of the most recent commit

### Example:

```clojure
(defn wait-for-commit-on-lambdacd-repo [args ctx]
  (git/wait-for-git ctx "git@github.com:flosell/lambdacd.git" :ms-between-polls 1000))
```

## `wait-with-details`

## `with-git`


# Control Flow

## `in-parallel`

## `either`

## `junction`

## `run`

# Manual Trigger

# Shell
