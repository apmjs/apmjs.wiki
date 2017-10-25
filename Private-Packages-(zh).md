## 私有包与私有服务器

**Scoped Package** 是 NPM 对私有软件包的解决方案，这些软件包可以发布在私有服务器上，也可以发布者 NPM 官方服务器（需要付费）。
AMD 直接采用了 NPM 的机制来维护 *Scoped Package*。本文介绍如何通过 *私有服务器* 和 *Scoped Package* 来进行私有包的开发。

需要在 APM 上使用私有 NPM 包时，可以配置 NPM 镜像或者代理服务器。完成后会得到 Registry URL，例如：`http://apmjs.baidu.com`

> Scoped Package 是指添加前缀命名空间的软件包（例如`@baidu/foo`），Private Package 是指私有软件包。后者可以通过私有镜像服务器或付费 NPM 实现，而前者可以是 Private Package，也可以是 Public Package（例如 NPM Orgs）。

## 下载私有镜像的包

可以配置根据包名的前缀来选择镜像，例如 `@baidu/` 前缀的包都走 `http://apmjs.baidu.com` 下载：

```bash
npm config set @baidu:registry http://apmjs.baidu.com
```

## 发布到私有服务器

以发布到 `http://apmjs.baidu.com` 为例：

1. 确定私有包的 Scope，比如 `@baidu`
2. 配置 NPM：`npm login --registry=http://apmjs.baidu.com --scope=@baidu`
3. 软件包命名：在 `package.json` 中 `name` 字段应当包含 Scope，如：`{"name": "@baidu/foo"}`
4. 发布：`npm publish`

## 防止发布到外网

对于私有包，我们希望能够防止不小心发布到外网（由于 NPM 发布的包是不可撤回的）。对于 Scoped Package，`npm publish --access` 默认为 `private`，因此发布时 NPM 会以 402 Payment Required 拒绝。因此只需要符合如下规范就不会不小心发布到外网：

* 私有包名总是添加 Scope，比如 `@baidu/foo`

> 另外，为了防止不小心发布，可以设置 `"private": true`，参考：[package.json][pkg]。
## 相关链接

* Scoped Packages: <https://docs.npmjs.com/misc/scope>
* NPM Publish: <https://docs.npmjs.com/cli/publish>
* NPM Enterprise: <https://www.npmjs.com/enterprise>

[pkg]: https://docs.npmjs.com/files/package.json>