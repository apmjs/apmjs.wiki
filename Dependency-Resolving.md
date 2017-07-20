This article describes the dependency resolving related algorithms, as well as the worst-case complexity accordingly.

## Dependency Resolving

To **resolve dependencies of a package `package`**, run the following steps:

1. Read in the description file `package.json` of `package`, and parse all dependencies as a set of `dependences`.
2. Let `dependencyTree` be a tree with a single node, whose value is `package`.
3. For every entry `name, semver` in `dependencies`, **try to install the remote package specified by `name` and `semver`, given `dependencyTree`**.

## Install a Package

To **try to install the remote package specified by `name` and `semver`, given `dependencyTree`**, run the following steps:

1. **Get information for package `name`**, let `versions` be the available versions listed in that information.
2. Let `latest` be the latest matching version in `versions` compliant with `semver`.
3. Check if {`name`, `version`} is compliant with `dependencyTree`. Add this node into the `dependencyTree` if true, fallback this node otherwise.

## Fallback a Package

To **fallback a node {`name`, `version`} in `dependencyTree`**, run the following steps:
 
1. Remove the node and all its dependencies from the `dependencyTree`.
2. Find previous matching version {`name`, `version`}, goto step 3 of **try to install the remote package specified by `name` and `semver`, given `dependencyTree`**. 
3. If there's no fallback for `name`, fallback its parent.

## Get Package Info

To **get information for package `name`** (async), run the following steps:

1. Request the registry for package `name`, let `responseText` be the requested description string.
2. Parse `responseText` as a JSON object, with `name`, `versions`, `dependencies` fields properly set according to `responseText`.
3. Return that object.

## Compliance Checking

To check if {`name`, `version`} is compliant with `dependencyTree`, a walk through maybe too expensive. Consider maintain a map indicating compliant status for each tree-node.

## Algorithm Complexity

Given the total package count N, and average matching-version count M, the overall worst-case complexity of **resolve dependencies of a package `package`** algorithm will reach O(N\*N\*M), in which O(N) for install attempts, O(M) for fallbacks, and O(N) for compliance checking.

With the optimized **compliance checking** implemented, the complexity of compliance checking is O(1), thus the overall worst-case complexity will be O(N*M).