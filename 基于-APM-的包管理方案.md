# 包管理设计方案

为提倡代码复用，促进提升代码质量，提出了内部包管理系统的设计方案。本方案使用 npm 架构，通过内部搭建 npm 镜像和 npm 工具来实现。

本文档概要性地描述设计方案。其他操作规范细节包括版本发布规则、依赖方式请参考：

* [Semantic Versioning](https://github.com/harttle/apmjs/wiki/Semantic-Versioning)
* [CLI Usage](https://github.com/harttle/apmjs/wiki/CLI-Usage)

## 设计思想

### 权衡的版本控制

构件系统中引入版本是为了解决两个问题：*如何升级* 和 *如何依赖*。不论采用怎样的版本策略，软件依赖和升级的矛盾总是存在的。依赖太强会使得单个构件升级困难甚至死锁，依赖太松散则会存在大量的冗余。

> 关于版本冗余，这在服务器端（比如 npm+node、pip+python 环境）不存在问题，但 Web 前端通常希望尽量减少文件数量，甚至对文件进行打包。

引入**语义版本**是一种权衡方案，给出了开发者和使用者须遵守的约定。语义版本的概念请参考：<http://semver.org/lang/zh-CN/>

### 只使用私有包

只使用私有包，不从 npm 公共源直接引入外部包。能够方便地使用外部包很酷，但直接使用 npm 包有一些难以回避的缺点：

* **可能破坏语义版本**。万一某个 sb  用小版本发布了一个 break change，线上服务就会挂。但公司内部可以根据发版规范来追责。
* **不能完美 AMD 兼容**。Web 前端和 Nodejs 有一个很大的区别就是 CommonJS 和 AMD。外部包不一定支持 AMD，在未来版本也不一定继续支持 AMD。
* **不是为 Web 前端设计**。多数 npm 包是为 Node.js 设计的，倾向于兼容各种环境，不会单独为 AMD 进行性能调优。

### 分离的编译打包

本方案意在从包管理的维度解决代码复用的问题，编译打包等线上优化方案可以独立存在。

目前状态：每个页面全量打包，将来迁移到 @yuanwei 的公共 AMD 服务。

## 实现方案

实现方案基于 npm。维护一个私有 npm 服务并只维护内部包，同时给出方便的命令行工具。

### 服务器端

基于 sinopia 搭建服务器端，有必要的话 fork 它。目标功能点：

* 包管理：publish package、install package、search package
* 用户管理：注册、登录、基本的 package 权限控制
* 文档服务：搜索、README.md、包的元信息

软件地址：https://github.com/rlidwka/sinopia/
使用说明：http://thejackalofjavascript.com/maintaining-a-private-npm-registry/

### 命令行工具

需要提供类 npm 的命令行工具，绑定到私有包管理服务。

目标使用方式请参考： http://agroup.baidu.com/sfr/md/article/300059