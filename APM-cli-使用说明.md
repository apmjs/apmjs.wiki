# APM cli 使用说明

> APM CLI 尚未开发完成，这里提供如何使用 npm cli 来使用我们的包管理服务。

Web 服务地址：http://apmjs.baidu.com

本文档是内部包管理工具的使用说明。现仍处于 Demo 阶段，欢迎试水和提议。

## 概述

本包管理工具就是一个 npm 镜像，仅允许内部模块。

## 初始化配置

需要设置源，以及注册用户。

```bash
npm set registry http://apmjs.baidu.com
npm adduser --registry http://apmjs.baidu.com
```

## 发布搜索和安装

发布：

```bash
npm install test --save
# 安装为开发依赖
npm install test --save-dev
```

> 有命令行工具后这些过程会更加方便。至少不要再手写 registry 了。

搜索：

```bash
npm search test --registry http://apmjs.baidu.com
```

安装：

```bash
npm init
npm publish --registry http://apmjs.baidu.com
```