# CommentToMail 2.3.3 适配 Typecho 1.3.0 — 改动记录

> 基础：旧站 `/home/docker/lnmp/html/usr/plugins/CommentToMail/` 原样复制，版本 2.3.3 保持不变；
> `.git` 目录与旧缓存文件 `cache/W5ELn1p` 未复制。目标：Typecho 1.3.0 + PHP 8.3。
> Fang 于 2026-12-03 11:00 明确批准迁移两个插件。
> 旧站配置已随数据库导入测试站（`plugin:CommentToMail`，JSON 转换后，SMTP 为 smtp.qq.com:465/SSL），
> 激活时保留原配置，不覆盖。

## 审计结果（对照 `typecho-1.3.0` 源码）

| 检查项 | 结论 |
|---|---|
| `Widget_Feedback->finishComment` 与 `Widget_Comments_Edit->finishComment` | 均存在，`call('finishComment', $this)`；Feedback 挂件在插入评论后会把行数据 push 进自身，`parseComment()` 用到的 `cid/coid/created/author/authorId/ownerId/mail/ip/text/status/parent/title/permalink` 均可取（`title`/`permalink` 来自 `Widget\Base\Comments` 的魔术方法） |
| `Helper::addAction/addPanel/removeAction/removePanel` | 签名与插件调用一致 |
| `Widget_Users_Author` / `Widget_Archive@404` / `simpleLogin` / `Widget_Notice` / `Widget_Interface_Do` / `Typecho_Common::randString/url` / `Typecho_Date` / `Typecho_Db` | 均存在或有别名 |
| `lib/class.phpmailer.php`（PHPMailer 5.2.7） | 见改动 1 |
| `lib/class.smtp.php` | 见改动 2 |
| `Plugin.php::socket()` 自请求 | 见改动 3 |

## 改动（3 处）

1. **`lib/class.smtp.php:565`（发信路径上必定 fatal）**：`data()` 方法里
   `while (list(, $line_out) = @each($lines_out))`，`each()` 在 PHP 8.0 已移除，
   走 SMTP 发信时必定报 `Call to undefined function each()`。改为
   `foreach ($lines_out as $line_out)`，语义相同（按顺序遍历）。
2. **`lib/class.phpmailer.php:2175`（潜在 fatal）**：`encodeFile()` 里
   `$magic_quotes = get_magic_quotes_runtime();`，该函数在 PHP 8.0 已移除。
   magic quotes 自 PHP 5.4 起恒为 false，改为 `$magic_quotes = false;`。
   `encodeFile()` 只在邮件带附件或内嵌图片时调用，当前模板无图片，属防御性修复。
3. **`Plugin.php::socket()`（测试站上必定失败）**：旧代码写死端口 80/443，忽略 URL 里的
   端口；测试站用 18080，自请求会打到 80 端口（另一台 Go 博客程序），邮件动作永远
   跑不到。改为 URL 里有端口时用 URL 的端口。标准端口的线上站行为不变。

## 部署时补充（非代码改动）

- 插件包里原来没有 `log/` 目录，`mailLog()`（`log/mailer_log.txt`）与 `ban()`
  （`log/ban_*.list`）写日志需要它；部署时新建空 `log/` 目录。
- `cache/` 目录必须存在且可被 www-data（uid 33）写入，激活时会检查。
- 旧缓存文件 `cache/W5ELn1p`（旧站遗留的序列化评论）未复制。

## 未改动

邮件模板（`owner.html`/`guest.html`）、控制台面板（`page/console.php`/`Console.php`）、
`Action.php` 的收发流程、`parseComment()` 的异步自请求机制、配置表单。
PHPMailer 其余代码未动（5.2.7 在 PHP 8.3 上除上述两处外无已知的致命调用；
`each()` 全库仅此一处，`create_function`/花括号取下标均无）。

## 待验证项

- 后台“评论邮件提醒”控制台面板（需 Fang 登录后查看；注册已随激活完成）。
- `testMail` 测试发信表单（未使用；验证用真实评论触发的流程代替，不另发测试邮件）。
