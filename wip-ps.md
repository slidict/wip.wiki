# wip ps

Shows the current state of the stack. `wip status` is an alias.

```
wip ps
wip status
```

## Output

In container and compose-native modes, wip prints the primary container first, then its
dependencies. Each row has four tab-separated fields: name, state, configured image, and configured
ports. A dash marks a missing image or port list.

```text
app	running	myapp:dev	3000:3000
db	not found	postgres:16	-
```

States include `created`, `running`, `exited`, `deleted`, `unknown`, and `not found`.
A missing container is reported as `not found` and the command still exits zero.

## Under compose mode

In bridged Compose mode, wip runs the configured Compose tool’s `ps` and returns its exit code.
The tool controls the output format.

## Related

- [wip up](wip-up)
- [wip logs](wip-logs)
- [wip restart](wip-restart)
