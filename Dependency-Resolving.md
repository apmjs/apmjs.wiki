To **resolve dependencies of a package `package`**, APM follows these steps:

1. Read in the description file `package.json` of `package`, and parse all dependencies as a set of `dependences`.
2. Let `dependencyTree` be a tree with a single node, whose value is `package`
3. For every entry `name, semver` in `dependencies`, **try to install the remote package specified by `name` and `semver`, given `dependencyTree`**

To **try to install the remote package specified by `name` and `semver`, given `dependencyTree`**, APM follows these steps:

1. **Get information for package `name`**, let `versions` be the available versions listed in that information.
2. Let `latest` be the latest matching version in `versions` compliant with `semver`.
3. Add {`name`, `version`} pair into the `dependencyTree`.
4. **Check the version compliance in `dependencyTree`**.

To **get information for package `name`** (async), APM follows these steps:

1. Request the registry for package `name`, let `responseText` be the requested description string
2. Parse `responseText` as a JSON object, with `name`, `versions`, `dependencies` fields properly set according to `responseText`.
3. Return that object.

**Check the version compliance in `dependencyTree`** can be simply done by walk through the tree and check whether there exist non-compliant versions of

