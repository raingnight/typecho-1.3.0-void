# Meting 适配 Typecho 1.3.0 的改动

来源：旧站 usr/plugins/Meting（APlayer 在线音乐播放器），原版本 2.1.2。

## 改动 1：Plugin.php — header 钩子已死，改挂 footer

- `Typecho_Plugin::factory('Widget_Archive')->header` → `footer`。
  VOID 主题不调用 `$this->header()`，header 钩子永远不会触发；主题调用
  `$this->footer()`，所以 `header()` 输出的 CSS/JS（APlayer 样式、meting_api 变量）
  改挂到 footer。`footer()` 本来就在 footer 钩子上，两个回调都会执行
  （1.3.0 的 `Plugin::__set` 是追加式注册）。

## 改动 2：Plugin.php — 依赖版本声明

- 文件头 `@dependence 14.10.10-*` → `1.0-*`。
  1.3.0 的依赖检查 `version_compare("1.3.0", "14.10.10-*", ">=")` 为 false，
  不改会拒绝激活。

## 未改动

- 不触发 `?do=update` 自更新（会从 GitHub 下载）；访客播放器请求歌曲时才走
  action 接口调音乐平台，验证时只渲染文章页面，不调音乐接口。
