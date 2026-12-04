---
layout: default
title: "ChatGPT代充指南：Plus、Pro、Go 与 Codex 充到自己的账号"
description: "国内读者的 ChatGPT代充说明：Plus、Pro、Go 与 Codex 的官方差别，支付宝和微信代充的步骤，以及如何核对价格、续费和账号风险。非 OpenAI 官方。"
permalink: /
crumb: 指南
---

# ChatGPT代充指南

> **利益关系说明。** 本指南由 MY-GPT NET（my-gpt.net）维护，我们与文中推荐的服务存在利益关系；非 OpenAI 官方。

这篇指南写给准备给自己的 ChatGPT 账号开通 Go、Plus 或 Pro，或给 Codex 补充用量的人。前半部分按 OpenAI 帮助中心整理方案、额度和官网付款失败时的原因；后半部分按 MY-GPT NET 的公开页面说明用支付宝或微信办理时的步骤、标价和条款。下单从 [chatgpt代充](https://my-gpt.net/) 进入。

本指南不介绍共享账号，也不介绍如何改变网络位置或绕过地区限制。

## 本指南里的其他页面

- [ChatGPT充值流程：Plus、Pro 与 Go](plus-pro-go.md)：从选套餐到扫码，含手机上复制 Session 的注意事项。
- [Codex充值与额度说明](codex.md)：会员里的 Codex 和额外点数是两笔账。
- [ChatGPT 充值常见报错与排查](troubleshooting.md)：card declined、payment not approved、付完不显示会员。
- [如何判断 gpt代充平台是否靠谱](daichong-pingtai.md)：一份对任何代充平台都适用的核对清单。
- [gpt充值常见问题](faq.md)：密码、续费、发票、已有会员。

## 官网结账和代充各管哪一段

在 chatgpt.com 上订阅时，帮助中心写明的付款方式主要是支持地区的信用卡或借记卡，部分国家另有当地方式，例如印度的 UPI、巴西的 Pix、印尼的 GoPay。[多币种与付款方式](https://help.openai.com/en/articles/10421635-multicurrency-billing)这篇在 2026-12 的正文里没有把支付宝或微信支付列为官网结账方式。

MY-GPT NET 是独立第三方。它用支付宝或微信收取人民币，再为你在订单里验证通过的那个 ChatGPT 账号办理 Go、Plus 或 Pro，或补充 Codex 点数。会员记在你的账号上。聊天记录和登录方式仍是这个账号原来的。

两套账单要分开看。ChatGPT 订阅和 OpenAI API 是两套计费，[官方账单说明](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform)写得很明确：API 额度不能拿来付 ChatGPT 订阅，ChatGPT 里买的用量点数也不是 API 余额。

## 使用地在不在官方支持名单

[ChatGPT 与 API 的支持国家与地区](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)列出目前可以访问 ChatGPT 网页、移动应用和 API 的地方。同一篇文章写明：在名单之外访问或向名单之外提供访问，账号可能被封禁或暂停。2026-12-04 核对时，这份名单里有台湾，没有中国大陆、香港、澳门。名单会改，以帮助中心原文为准。

同一组说明还要求，官网付款所用的卡由支持名单内的银行发行。卡组织拒绝、3D Secure 没做完、发卡地不在名单里，都会让官网结账停在拒付。代充换的是付款这一段，它不改写上面的地区规则，也不能保证账号之后一直可以登录、不会被限制。

若页面出现 “OpenAI's services are not available in your country.”，先对照支持名单。[不支持地区的说明](https://help.openai.com/en/articles/9131992-chatgpt-and-api-services-in-unsupported-countries-and-territories)另外写了：从支持地区回到本地后仍看到这条错误时，可以清缓存、换浏览器或无痕窗口再试。这条只适用于你当时人已经在支持地区。

## 套餐怎么选

官方都是按月扣费，Go、Plus、Pro 目前都没有年付，也不能一次预付好几个月。来源：[What is ChatGPT Go?](https://help.openai.com/en/articles/11989085-what-is-chatgpt-go)、[What is ChatGPT Plus?](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus)、[About ChatGPT Pro tiers](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)。

可以按使用强度缩小范围，再打开账号里的 Usage 看自己是否真的撞到限额：

- 日常对话、更多图片、更多文件和数据分析：官方把 Go 放在 Free 之上。Go 含有比免费更高的这些额度；部分高级能力和插件仍要 Plus 或更高方案。Go 的美元标价帮助中心没有写死，要看 chatgpt.com 的定价页。
- 需要比免费更广的模型和工具：Plus，官方标价 20 美元/月。具体模型以账号里的模型选择器为准，官方说明模型会调整。
- 编程、研究和长任务经常把 Plus 用到限额：看 Pro。官方三档是 Pro 100（100 美元/月）、Pro 200（200 美元/月）、Pro 500（500 美元/月）。帮助中心写明 Pro 200 的包含用量高于 Pro 100，Pro 500 最高。能完成多少任务取决于模型、任务和设置，不能把档位差换算成固定的任务条数。
- 会员还在，只是 Codex 或 Work 的额度用完了：看额外 Credits，不要为了点数再买一个月会员。点数不改变方案、不延长订阅天数。见 [Codex 额度说明](codex.md)。
- 当前已经有付费会员：MY-GPT NET 的条款写明，未到期继续购买会员可能覆盖现有权益，剩余时长不会叠加。想换档或提前续，先在付款前问客服，或等到这一期结束。

人民币标价来自 [gpt充值](https://my-gpt.net/) 在 2026-12-04 的公开页面，完整档位在 [Go、Plus 与 Pro 套餐](https://my-gpt.net/plans)。下单页会再显示一次应付金额。下表之后如果和页面不一致，以下单页为准。

| 方案 | 官方月费 | 服务标价（2026-12-04） | 条款中的服务期 |
| --- | --- | --- | --- |
| Go | 帮助中心未写死美元价 | ¥90 | 1 个月 |
| Plus | 20 美元 | ¥179，页面同时印有 ¥189 | 30 天 |
| Pro 100 | 100 美元 | ¥859 | 30 天 |
| Pro 200 | 200 美元 | ¥1589 | 30 天 |
| Pro 500 | 500 美元 | ¥3880 | 30 天 |

服务页把 Pro 100 称作原来的 5x，并写 Codex 额度大约是 Plus 的 5 倍；Pro 200 称作原来的 20x。OpenAI 当前的 Pro 说明没有公布这样一组固定倍数，还写过 Pro 100 与 Pro 500 的 Work / Codex 包含额度相对此前有上调。对照和选档时，以帮助中心和 Settings → Usage 为准，服务页的「几倍」只当作它自己的旧称呼。

Pro 的 Ultrafast 也以帮助中心为准：Pro 500 包含 Ultrafast；Pro 200 只在 Codex 里对 GPT-6.2 Sol 提供 Ultrafast；购买额外 credits 不会给 Pro 100 打开 Ultrafast，也不会让 Pro 200 在更多模型上使用它。对 GPT-6 Astra 和 GPT-6.1 Sol，Ultrafast 先按标准速率的 8 倍消耗方案内额度，额度用完后再按标准点数速率的 6 倍消耗 credits。这是消耗倍率。Pro 100、Pro 200、Pro 500 目前在 Work 和 Codex 里没有 5 小时限额，但仍有包含额度，用完要等重置或使用符合条件的点数。

服务页的 Go 商品写的是「不含 Codex」。官方 [Codex 与方案](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)的说法更细：Codex 包含在包括 Free 和 Go 在内的各方案里，用量随方案变化；Codex Cloud 向符合条件的 Plus、全部 Pro 档以及部分团队方案开放，不包含在 Free 和 Go 里。若目标是 Cloud 或更高的编程额度，按官方说明看 Plus 或 Pro，并在下单页看清商品说明。开通之后账号里实际出现的功能，以 OpenAI 为准。

## 代充订单实际怎么走

站点把办理收成四步，细节和手机操作在 [充值流程](plus-pro-go.md)。

1. 选择 Go、Plus 或 Pro。看清名称、人民币金额和服务期。这一步还没有扣款。
2. 登录要充值的那个 ChatGPT 账号，按页面打开并完整复制 Session JSON。系统用它核验账号，条款写明不需要登录密码。
3. 核对页面上的邮箱、当前会员状态、套餐和金额，再用支付宝或微信扫码。条款写明：验证不通过不会进入付款。
4. 保存订单号。付款确认后订单进入处理。服务页写的是通常 1 分钟左右；支付回调或排队会更慢。状态以订单查询页为准，处理中不要再付一笔。

Session JSON 是登录态，能代表这个账号。只粘贴到你决定使用的那个网站的下单框。不要发到微信、邮件或截图里。MY-GPT NET 的条款也写了：客服不通过聊天收集 Session JSON。页面如果只有 `{}`，说明当前浏览器没登录，回到上一步，不要手工拼一段 JSON。

## 到期、续费和发票

在 chatgpt.com、App Store 或 Google Play 直接订阅的，续费和取消都在购买渠道处理。官方方案按月自动续费；取消后一般可以用到当前账期结束。帮助中心提醒：Apple 上一次失败的续费看起来像已经停用，但 Apple 仍可能重试；这时如果又在网页上新开一笔，可能变成两笔订阅。见 [避免 iOS、Android 与网页重复扣费](https://help.openai.com/en/articles/20001043-how-do-i-avoid-being-charged-twice-if-you-subscribe-to-chatgpt-on-ios-android-and-the-web)。

MY-GPT NET 的条款写的是另一件事：会员订单服务期按商品计算，Plus / Pro 为 30 天，Go 为 1 个月，到期即止；不会用支付宝或微信再自动扣一笔。官方侧那份订阅是否还会在某个账单日续费，帮助中心没有替第三方作出规定。到期前后打开 ChatGPT 的 Settings → Billing，看订阅状态、购买渠道和下次日期。

条款同时写明：本服务不另开发票。充完之后，在对应 ChatGPT 账号里查看官方订阅状态和那里提供的账单信息。

确认无法完成充值的订单，条款写的是全额退款、当天处理、原路退回支付宝或微信；到账时间取决于支付渠道。这是该站的书面条件，适用于「确认无法完成」的订单。已经完成的订单有疑问，用订单号让客服核对。本指南不把这句话扩成「任何情况都退」。

## 付完没有显示，或官网直接拒卡

先分清钱是在哪付的。在 chatgpt.com 上看到 card declined、payment was not approved，或发卡行验证没完成，按官方拒付说明处理，见 [报错排查](troubleshooting.md)。代充订单则先查订单状态，处理中不要重复付款。

会员名称要在同一个账号的设置里看。通过 App Store 或 Google Play 购买的 Go，官方写明可能要等几分钟，并重启应用后才显示。

## 把 Session 交给平台之前

代充必须核验账号，所以你会交出一段敏感凭据。平台值不值得交，看它有没有把这些事写成可以复查的页面：充到哪一个邮箱、要不要密码、未付款前能否停下、订单号能不能自己查、失败时退款条件写在哪、有没有把共享号包装成会员。清单和本站对得上的地方、对不上就不该替你打包票的地方，写在 [怎样判断平台](daichong-pingtai.md)。

## 哪份文字优先

功能、用量、支持地区、官方退款和账单，以 OpenAI 帮助中心和账号内 Usage、Billing 的显示为准。人民币价格、订单状态、服务期和「确认无法完成则退款」，以 my-gpt.net 下单页和该站服务条款为准。本指南写于 2026-12-04。两边若已更新，以那两处为准。

更多短问答在 [FAQ](faq.md)。

## 帮助中心条目

- [What is ChatGPT Plus?](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus)
- [What is ChatGPT Go?](https://help.openai.com/en/articles/11989085-what-is-chatgpt-go)
- [About ChatGPT Pro tiers](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)
- [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
- [Using Credits for flexible usage](https://help.openai.com/en/articles/12642688-using-credits-for-flexible-usage-in-chatgpt-personal-plans)
- [Managing usage with GPT-6 Astra in Work and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex)
- [Why was my credit card declined?](https://help.openai.com/en/articles/7232916-why-was-my-credit-card-declined)
- [ChatGPT and API supported countries and territories](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)
