# WeTypecho 适配 Typecho 1.3.0 的改动

来源：旧站 usr/plugins/WeTypecho（微信小程序 API 插件），原版本 0.1。

## 改动 1：Action.php — `Typecho_Response` 不存在

- 删除 `$this->res = new Typecho_Response();`（及 `$res` 属性）。
  1.3.0 里没有 `Typecho_Response` 这个类，每次 `/api/*` 调用都会 fatal。
- `export()` 改用 widget 自身的 `$this->response->throwJson(...)`（`\Typecho\Widget\Response`，
  1.3.0 核心 widget 都是这么用的）。

## 改动 2：Plugin.php activate() — 公告表 SQL 文件名/表名错误

- `file_get_contents('usr/plugins/WeTypecho/sql/hiai_notice.sql')` → 实际文件是
  `sql/msg_notice.sql`；表名检查从拼错的 `'{$prefix}hitypecho'` 改为 `'notice'`
 （msg_notice.sql 建的是不带前缀的 `notice` 表）。
- 三处 SQL 文件读取都改为 `dirname(__FILE__) . '/sql/...'`，不再依赖当前工作目录。

## 未改动

- 激活本身不发任何外部请求；调用微信接口（api.weixin.qq.com）只发生在有人带合法
  apiSecret 访问 `/api/getaccesscode` 或 `/api/login` 时。
- `Widget_Archive:beforeRender` 的 view_count 钩子、路由/动作/面板注册方式在 1.3.0 下不变。
