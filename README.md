# muse-find-a-way · 想办法

让 Muse 被网站挡住时，别一挡就把活交回给你。

我们（三少科技）先用 5 道题实测了没装技能的 Muse：

| 题 | 结果 |
|---|---|
| 读一条 X 推文的全文和数据 | ❌ 403，试一次就放弃，让用户自己打开 |
| 画一个 GitHub 仓库每天新增 star 的折线图 | ✅ 两分钟画好，数字和接口一致 |
| 拿一条 YouTube 视频的完整文字稿 | ⚠️ 总结很准，但不给逐字稿 |
| 按行程写一封接机邮件 | ✅ 全对 |
| 搜 X 上对某个开源项目的评价 | ⚠️ 403，换了网页来源，但 X 上一条也没拿到 |

Muse 并不笨。有现成办法的题它做得很好，也不乱编。
它的毛病集中在一处：**被挡住以后，试一次就交回给用户**。这个技能就治这一处。

## 它做什么

三条规矩：

1. **先换路，再交回**：说「做不到」之前，至少试 3 条不同的路。
2. **只走正门**：只拿公开内容；不绕付费墙、不破解、不替你登录。
3. **交付前对账**：你要了几样，它给了几样，逐样核对。

外加两份清单：

- `routes.md`：普通人最常卡住的 6 类情况——链接打不开、视频要文字稿、订餐厅/预约/买东西被拦、查价格查数据、文件打不开、要装新工具。每一类都分成「Muse 自己能换的路」和「真正要你本人做的事」。
- `vetting.md`：Muse 想用 GitHub 上找到的第三方工具之前，要过的 6 项安全检查。

**你不用装任何工具，也不用懂技术。** 清单里括号中的工具名是写给 Muse 看的，它会在自己的云电脑里用。

**这个仓库里没有任何要执行的代码**，全是说明文字。你装之前可以花两分钟全部读完。

## 安装

把下面这句话发给 Muse：

> 请安装这个技能：https://github.com/sanshao85/muse-find-a-way 。只把 skills/find-a-way 文件夹装进你的自定义技能目录；再把 AGENTS-addon.md 里的内容加到 AGENTS.md 末尾，加之前先给我看。

## 卸载

告诉 Muse：删掉 find-a-way 技能文件夹，再把 AGENTS.md 末尾「## 想办法」那一段删掉。

## 它不做什么

- 不绕付费墙、不破解、不替你登录、不碰别人的私密内容。
- 不自动安装任何东西：要用第三方工具，先检查、再问你。
- 不往 MEMORY.md、AGENTS.md 里加东西（除了安装时你同意加的那一小段）。走通的路只记一行到 `memory/routes-verified.md`。

## 更新记录

- v1.1（2026-12-11）：
  - 换路清单改成按普通人常见卡点分类（链接打不开、视频要文字稿、订餐厅被拦、查数据、文件打不开、要装新工具），每类分「Muse 自己能换的路」和「要你本人做的事」。
  - 实测发现：用户拒绝一个「与 microsoft.com 分享信息」的请求后，Muse 会停掉整个任务。加了一条：拒绝的是那一个请求，不是整个任务。
  - 视频文字稿：先拿字幕，再用本地、不上报的转写工具。
- v1.0（2026-12-11）：第一版。

## 许可

MIT。

---

## English (short)

A no-code skill for Meta's Muse agent: when a site blocks it (403, login wall, rate limit), try at least three different public routes before handing the work back; only use public content; check deliverables against the request before saying "done"; vet any third-party code before running it. See `skills/find-a-way/`.
