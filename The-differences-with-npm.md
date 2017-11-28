APM is designed for AMD packages, differences with npm include flattened dependency list, AMD entry files, and install/update details.

# Flattened Dependency List

Dependencies in npm are organized as a descendant tree, thus there could be different versions of the same package. APM flattens all dependencies into the top level directory (aka. `amd_modules`).

# Install Wont Update

`npm install liquidjs` **WILL** update liquidjs to the latest satisfying one, whild `apm` won't. `apm update` instead does this job.

# Lock File

`apm-lock.json` (apm) has a similiar format with `package-lock.json` (npm), while:

* `require` field is removed. We believe lock files should not duplicate the dependency tree.
* `resolve` field is removed. It's annoying to merge `package-lock.json` from developers with different `registry` config. We may have a separated cache descriptor file, if there need to be one.