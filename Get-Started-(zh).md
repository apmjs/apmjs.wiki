APM 是基于 npm 的 AMD 包管理工具，用于发布和安装 AMD 模块。

## 准备工作

安装 Node.js (>=4)，并安装 `apmjs`:

```bash
npm install -g apmjs
apm --version
```

## 安装一个包

安装 AMD 包和安装 NPM 包的方式没有区别，只是 APM 包会下载到 `amd_modules` 中，并生成 `amd_modules/index.json` 供 AMD 加载器使用。

```bash
apm install foo
```

此时生成的文件目录如下：

```
.
└── amd_modules
    ├── foo.js
    ├── foo
    │   ├── index.js
    │   ├── one.js
    │   ├── package.json
    │   └── two.js
    └── index.json
```

其中 `index.json` 包含了所安装 AMD 包的位置、名称等信息：

```
cat amd_modules/index.json
[
  {
    "name": "foo",
    "version": "1.0.0",
    "filepath": "foo/index.js",
    "fullpath": "/Users/harttle/tmp/hello/amd_modules/foo/index.js"
  }
]
```

其中 `foo.js` 的存在使得整个 `amd_modules` 目录符合 AMD 规范。其内容如下：

```javascript
define(['./foo/index'], function (mod) { return mod; })
```

## 使用 AMD Modules

`amd_modules` 目录符合 AMD 规范，使用 apm 安装的包非常简单：

1. 设置 RequireJS 的 `baseUrl` 到 `amd_modules` 目录。
2. 直接 `require` 你安装的包名。例如 `foo` 会引用到 `foo.js`，它会帮你找到对应的主文件。

## 发布一个包

APM 包是一种特殊的 NPM 包，发布一个 APM 包和发布 NPM 包没有区别。

对于需要同时兼容 CMD 和 AMD 的包，可以在 `package.json` 中用 `index` 和 `browser` 字段来区别，例如：

```bash
{
  "name": "foo",
  "main": "foo.js",
  "browser": "dist/foo.min.js"
}
```

APM 会识别其中的 `dist/foo.min.js` 作为 AMD 包的文件地址。APM 实现的 `browser` 字段符合 [browser][browser] 规范。

## 参考链接

* 一个完整 APM 包发布、安装的示例： https://github.com/jetwg/apm-demo
* package.json 文档： https://docs.npmjs.com/files/package.json
* `browser` 字段规范： https://github.com/defunctzombie/package-browser-field-spec

[browser]: https://github.com/defunctzombie/package-browser-field-spec