This article describes the dependency resolving related algorithms, as well as the worst-case complexity.

> Since `0.0.2`, apmjs no longer support auto-fallback. The dependency resolving algorithm is quite straightforward since then.

## Dependency Resolving

To **resolve dependencies of a package `package`**, run the following steps:

1. Read in the description file `package.json` of `package`, and parse all dependencies as a set of `dependences`.
2. Let `dependencyTree` be a tree with a single node, whose value is `package`.
3. For every entry `name, semver` in `dependencies`, **add the dependency `name@semver` to `dependencyTree`**.

## Add a Dependency

To **add a dependency `name@semver` to `dependencyTree`**, run the following steps:

1. **Get information for package `name`**, let `versions` be the available versions listed in that information.
2. Let `latest` be the latest matching version in `versions` compliant with `semver`.
3. Check if {`name`, `version`} conflicts with `dependencyTree`. Add this node into the `dependencyTree` if true, try upgrade the conflicting node otherwise.

## Get Package Info

To **get information for package `name`** (async), run the following steps:

1. Request the registry for package `name`, let `responseText` be the requested description string.
2. Parse `responseText` as a JSON object, with `name`, `versions`, `dependencies` fields properly set according to `responseText`.
3. Return that object.

## Upgrade the Conflicting Node

Upon conflict, a warning will always be printed by *Conflict Checking*. To avoid sweeping upgrades, the dependency resolving need to continue. In the meantime, it's a good policy to upgrade the conflicting node. This means:

**If you're outdated and conflict with others, apmjs prints a warning and makes you updated.**

## Conflict Checking

To check if {`name`, `version`} conflicts with `dependencyTree`,

1. Traverse `dependencyTree`, for each `node`:
2. If `node.name` is not equal to `name`, continue;
3. If `node.version` is not equal to `version`, print a warning informing the author to upgrade a dependency.

> A map maybe useful to reduce complexity.

## Algorithm Complexity

Given the total package count N, with the optimized O(1) *conflict checking* implemented, the overall worst-case complexity is O(N).