## Add registry

```bash
# registry
apmjs config set registry http://registry.npm.taobao.org
# scoped registry, install @baidu/xxx goes here
apmjs config set @baidu:registry http://apmjs.baidu.com
```

## Installing

```bash
# Install all dependencies
apmjs install
# Install and save a package
apmjs install ralltiir --save
# install a specific version
npm install ralltiir@2.5.0
```

## Updating

```bash
# update all satisfying package.json
npm update
# update ralltiir satisfying package.json
npm update ralltiir
# update ralltiir and package.json
npm install ralltiir@latest
```

## Login to a registry

```bash
# login to publish packages
apmjs adduser --registry=http://registry.npmjs.com
# login for scoped packages
apmjs adduser --registry=http://registry.npmjs.com --scope=@baidu
```
