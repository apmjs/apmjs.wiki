apm 在下载和使用缓存的过程中，都会进行完整性检查。

## 下载检查

apm 下载 registry 给出的 tar 包时，会创建一个写入文件流和一个checksum流，只有checksum成功才会进行后续的安装步骤。完整性检查的规则如下：

* 将 [amd-lock][amd-lock]/[registry][registry]（前者优先）给出的 [integrity][sri] 与下载得到的文件进行比对。
* 如果上述 sri 不存在，将 registry 给出的 [shasum][sha1] 与下载得到的文件进行比对。
* 若比对成功，计算 integrity 写入 lock，并填充缓存。

## 缓存检查

在命中缓存时，会根据包的 integrity 来检查是否可用。如果存在 lock 文件，则优先使用该文件中的完整性戳。规则如下：

* 将 lock 中的 [integrity][sri] 与缓存的文件进行比对。
* 如果没有 lock，将 registry 提供的 integrity/shasum（前者优先）与文件进行比对。

[amd-lock]: https://github.com/apmjs/apmjs/wiki/APM-lock-(zh)
[registry]: https://docs.npmjs.com/misc/registry
[sri]: https://w3c.github.io/webappsec/specs/subresourceintegrity/
[sha1]: https://tools.ietf.org/html/rfc3174