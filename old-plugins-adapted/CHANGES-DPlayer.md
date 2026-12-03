# DPlayer 适配 Typecho 1.3.0 的改动

来源：旧站 usr/plugins/DPlayer（视频播放器），原版本 1.1.1。

## 改动 1：Plugin.php — playerHeader 钩子已死，改挂 footer

- `Typecho_Plugin::factory('Widget_Archive')->header = ['DPlayer_Plugin', 'playerHeader']`
  → `footer`。VOID 主题不调用 `$this->header()`，header 钩子永远不会触发；
  `playerHeader` 输出的 DPlayer CSS 改挂到 footer（主题调用 `$this->footer()`）。
  `playerFooter` 本来就在 footer 钩子上，两个回调都会执行
  （1.3.0 的 `Plugin::__set` 是追加式注册）。

## 未改动

- 播放器 JS/CSS 从公共 CDN 加载；旧文章的弹幕开关是关闭的，不调弹幕服务器。
