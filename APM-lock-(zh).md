APM lock 用来锁定开发完成时的版本，保证后续的测试和部署都会安装完全相同的版本（而不是默认的最新的符合要求的版本）。只需把 APM 生成的 `amd-lock.json` 提交到代码库中。

> 之所以需要锁定版本，是因为 `package.json` 中定义的是[语义版本][semver]（也就是一个版本范围）。这样做是为了方便地获取更新（比如声明只获取 bugfix），同时声明一个可接受的版本范围。因此每次 install 得到的都是符合要求的最新版本。这会导致开发完成时的版本和最终部署时安装的不一致（后者更新）。

## lock 机制

APM 的 lock 机制与 NPM 大致相同。即在 `package.json` 之外设立一个 `amd-lock.json`，其中保存开发时真正安装的具体版本、来源，以及校验信息。

## 如何锁定版本

每次 install, update 等操作后，apm 都会自动更新 `amd-lock.json` 中的信息。你只需要把这个文件提交到代码仓库中，这样后续开发、测试和部署时就可以下载到相同的版本。

见 <https://github.com/npm/npm/issues/17979>

## 如何更新版本

更新版本是指，把已有依赖升级到 `package.json` 中声明的最新版本。通常用来获取新特性或bugfix，应该在每次进行开发时都这样做。
升级的操作方式与 npm 完全相同：

```bash
apmjs update
```

这条命令会更新所有的包（当然它们仍然符合 `package.json` 的声明），同时更新 `amd-lock.json`。
等效于直接删除 `amd_modules` 并重新 `apmjs install`。如果只更新一个包可以使用：

```bash
apmjs update xxx
```

## 如何升级版本

这里的“升级”区别于“更新”，是指升级到超出 `package.json` 中声明的版本（比如升级一个大版本，而`package.json` 中声明只接受小版本升级）。
此时需要直接 `install` 指定的版本，例如：

```bash
# 更新到最新
npm install --save xxx@latest
# 更新到某个版本
npm install --save xxx@2.3.3
```

此时 `package.json` 和 `amd-lock.json` 也会相应地改变。

## amd-lock.json

格式大致与 [NPM lock][package-lock.json] 相同。但有如下区别：

* 不包含 lock 文件版本字段，以及互相之间的依赖信息（require 字段）。
* 不反应未保存的依赖。只有在 `package.json` 中声明的依赖，以及它们的递归依赖才会被记录在 `amd-lock.json` 中。

[semver]: http://semver.org
[package-lock.json]: https://docs.npmjs.com/files/package-lock.json