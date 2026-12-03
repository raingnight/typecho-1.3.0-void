# MenuTree 适配 Typecho 1.3.0 的改动

来源：旧站 usr/plugins/MenuTree（按标题自动生成目录树），原版本 0.1.1。

## 改动：无

- 代码零改动。1.3.0 的 `filter()` 给 `contentEx` / `excerptEx` 回调传 3 个参数，
  旧签名 `($html, $widget, $lastResult)` 直接可用；`Widget_Abstract_Contents`
  通过兼容别名解析。
- 注意：测试站数据库里没有 `plugin:MenuTree` 配置行（旧站的配置是空的），
  激活时由 CLI 脚本新建空配置行，其余三插件保留已有配置不动。
