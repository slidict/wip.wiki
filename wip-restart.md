# wip restart

Stops and starts the configured stack in the background.

```
wip restart
```

## Behavior

In container and compose-native modes, wip stops the primary container, attempts to stop each
dependency, then starts the dependencies and primary container. If the primary stop returns
nonzero, wip returns that status and skips startup. Dependency stop failures do not block startup.

In bridged Compose mode, wip runs the Compose tool’s `stop`, then `up -d` if the stop succeeds.
wip does not request a rebuild.

## When to use it

Use restart to refresh running processes while keeping their containers. To apply settings that
require recreating the containers, use [wip down](wip-down) followed by [wip up](wip-up).

## Related

- [wip ps](wip-ps)
- [wip stop](wip-stop)
