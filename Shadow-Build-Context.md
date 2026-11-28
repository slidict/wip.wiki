# Build Context Caching

`wip build` (and a compose-native `build:` on `wip up`) never hands `wslc build` a build context on
the WSL filesystem directly. When the context is on the WSL side, wip keeps a persistent,
incrementally updated copy of it on the Windows side and builds from that. There is nothing to
configure.

> **Coming from v1?** The Ruby implementation made this opt-in with a `shadow_context:` key. That
> key is gone, and setting it is now a configuration error — see
> [Configuration Errors](Configuration-Errors#build-context). Remove it; the cache is automatic.

## Which path a build takes

| Build context | What wslc builds from |
|---|---|
| On the WSL filesystem (`\\wsl.localhost\…`, `\\wsl$\…`) | the persistent cache, filtered by [`.dockerignore`](Dockerignore) |
| On a Windows drive, no effective `.dockerignore` rules | the context itself, in place |
| On a Windows drive, with `.dockerignore` rules | a temporary filtered copy, removed after the build |

A cached build says so:

```console
$ wip build
wip: staging build context (\\wsl.localhost\Ubuntu\home\me\app)
wip: copying build context files: 812/812
wip: using cached build context at C:\Users\me\AppData\Local\wip\contexts\<hash>\context
```

## Where the cache lives

```
%LOCALAPPDATA%\wip\contexts\
  <sha256-of-context-path>\
    lock            # exclusive lock held for the whole build
    manifest.json   # what was copied last time, and its fingerprints
    context\        # the staged context handed to wslc
```

One directory per source path, so every project on the machine shares the same root. Deleting a
project's directory is safe: the next build copies everything again.

## How it stays incremental

On each build:

1. Walk the context, applying [`.dockerignore`](Dockerignore). Ignored directories are not entered.
2. Fingerprint every included entry: links by their target, files by size + modification time.
3. Compare against `manifest.json`:
   - **changed or new** → copied
   - **removed, or newly ignored** → deleted from the cache, pruning directories left empty
   - **unchanged** → skipped
4. Write the new manifest, then run `wslc build` from `context\`.

The first build copies everything; later builds copy only what changed.

### Robustness

- **An exclusive lock** is held across the build, so two concurrent builds of the same context
  can't interleave.
- **Copies are atomic**: each entry is written under a temporary name and renamed into place, so an
  interrupted build leaves the previous copy rather than a half-written file.
- **A missing or unreadable manifest** discards the cached context and rebuilds it, rather than
  leaving stale or newly ignored files behind.

## Symbolic links need Developer Mode

Links are copied as links, never followed — following one could pull files from outside the build
context (a private key, say) into the image. Creating a link on Windows needs Developer Mode or an
elevated shell, so a staged context (cached or temporary) containing a link fails without it:

```
Could not recreate the symbolic link <path> in the staged build context: <reason>

Creating symbolic links on Windows needs Developer Mode, or an elevated shell. Enable Developer
Mode, or remove the link from the build context — wip will not copy what it points at, since that
could pull files from outside the context into the image.
```

Fix: turn on Developer Mode in Windows Settings, or add the link to
`.dockerignore` if the build doesn't need it.

## Related

- [Dockerignore](Dockerignore) — what gets included in the first place
- [wip build](wip-build)
- [Compose Build](Compose-Build)
