# CommentFilter 1.2.0（jrotty 魔改版）适配 Typecho 1.3.0 — 改动记录

> 基础：旧站 `/home/docker/lnmp/html/usr/plugins/CommentFilter/` 原样复制，版本 1.2.0 保持不变。
> 目标：Typecho 1.3.0 + PHP 8.3。Fang 于 2026-12-03 11:00 明确批准迁移两个插件。
> 旧站配置已随数据库导入测试站（`plugin:CommentFilter`，JSON 转换后），激活时保留原配置，不覆盖。

## 审计结果（对照 `typecho-1.3.0/var/Widget/Feedback.php` 与 `Archive.php`）

| 检查项 | 结论 |
|---|---|
| `Widget_Feedback->comment` 过滤钩子 | 存在，签名 `filter('comment', $comment, $content)` 与插件 `filter($comment, $post)` 一致；`$comment` 数组键（`ip`/`text`/`author`/`url`）未变 |
| `Typecho_Widget_Exception` | 1.3.0 别名为 `Typecho\Widget\Exception`，继承 `Typecho\Exception`，`Feedback::comment()` 的 `catch (\Typecho\Exception)` 能接住，评论失败流程正常 |
| `Typecho_Widget` / `Typecho_Cookie` / 表单元素 | 旧式类名在 1.3.0 有别名，与已验证的 VOID 插件用法一致 |
| `Widget_Archive->header` 钩子 | **已死**：1.3.0 的 `Archive::header()` 不再调用插件钩子（只剩 `headerOptions` 过滤）。机器人校验的隐藏域注入函数从此不再被调用 |

## 改动（1 处）

`Plugin.php`：`activate()` 里把隐藏域注入从 `Widget_Archive->header` 改挂到
`Widget_Archive->footer`（1.3.0 的 `footer()` 仍有 `pluginHandle()->call('footer', $this)`，
VOID 主题 `includes/footer.php:170` 会调用 `$this->footer()`）。回调签名由
`add_filter_spam_input($header, $archive)` 改为 `add_filter_spam_input($archive)`，
因为 footer 钩子只传一个参数，旧签名在 1.3.0 下会报参数不足。脚本本身仍在
`window.onload` 时给评论表单补隐藏域，放在页脚同样生效。

## 对 Fang 配置的影响

旧站配置里 `opt_spam` 是 `none`（机器人校验未启用），所以这次改动对现有行为没有
实际影响——即使不改，插件的其他过滤（IP 段 / 非中文 / 禁止词 / 敏感词 / 昵称 /
链接）也都正常工作。改动只是为了以后他如果启用机器人校验时功能是通的。

## 未改动

过滤逻辑、所有默认值、配置表单、`filter()` 的 7 项检查顺序与 `abandon`/`spam`/`waiting` 处理。
