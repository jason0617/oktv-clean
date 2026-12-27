# OK影视清理配置

来源：[kygsmsc/tvbox-config](https://github.com/kygsmsc/tvbox-config)，2026-12-27 快照。原始配置及各站点归原作者所有。

## 使用

在 OK影视点播配置中填写：

```
https://ghproxy.net/https://raw.githubusercontent.com/jason0617/oktv-clean/main/config.json
```

原始直链：

```
https://raw.githubusercontent.com/jason0617/oktv-clean/main/config.json
```

## 清理结果

原有 400 个站点，保留 163 个，移除 237 个。移除项与逐个依赖检查结果见 audit.json。

- 移除含未解析相对路径的站点。
- 移除依赖返回 403、其他 HTTP 错误、超时、格式不符或 JAR 校验不符的站点。
- 不设置全局 spider；type 3 保留各自原 JAR，不混换插件。
- type 0/1 去除不必要的 jar 字段，置于列表前面。
- 暂不纳入未验证的直播列表、解析器及其他附加设置。

这是一次性清理快照，没有自动更新。HTTP 与文件格式检查不代表电视端插件运行、搜索或播放通过。没有执行第三方 JAR/JS，没有验证 OK影视 5.9.9 的全部运行时兼容性；依赖还可能需要模块或自行访问其他网络地址。超时项目按当前环境暂时排除，并非认定永久失效。代理服务和上游可用性会变化。
