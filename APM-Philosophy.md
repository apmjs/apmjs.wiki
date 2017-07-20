Despite npm runs well in Node.js, package managers works poorly for AMD modules. This is why we came out with APM, and here are our assumptions:

## Frontend packages always collide

For historical reasons, JavaScript standards are poorly implemented, especially in modularization aspects. Libraries rarely cause no global side-effect, thus it's difficult to run multiple versions of a same package.

APM chooses to embrace this situation, by restricting every package to be single-versioned upon deployment. This requires conflict checking when `npm install`, and additional [dependency resolving strategies][dr] to pickup the right version (rather than the latest matching version).

## Packages depend on others

A dependency is a link to another software in the source or registry. Adhere to the Separate-of-Concerns principle, this concept is especially useful for decoupling and reuse. The problem is how to specify the dependencies.

If the dependency specifications are too tight, you are in danger of version lock, if dependencies are specified too loosely, you will inevitably be bitten by version promiscuity. [Semantic Version][semver] is strongly encouraged and  heavily used in APM.

## Everyone is willing to upgrade a dependency

The first hypothesis implies that there must exist a dependency tree in which every package is single-versioned. Any adoption of a non-compliant upgrade in the lower layer requires all packages depending that one to be upgraded.

In this sense, the whole set of packages should be maintained by an active and responsible team. In the worst case, a quick adoption of that lower-layer package can be accomplished by renaming that package name.

[dr]: https://github.com/jetwg/apmjs/wiki/Dependency-Resolving
[semver]: https://github.com/jetwg/apmjs/wiki/Semantic-Versioning-(zh)