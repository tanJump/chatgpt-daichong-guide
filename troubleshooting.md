---
layout: default
title: "ChatGPT 充值报错排查：card declined、未到账与会员不显示"
description: "排查 ChatGPT 充值时的 card declined、payment not approved、付完不显示会员、Session 为空和重复付款。官网刷卡和代充订单分开说明。"
permalink: /troubleshooting/
crumb: 报错排查
---

# ChatGPT 充值常见报错与排查

> **利益关系说明。** 本指南由 MY-GPT NET（my-gpt.net）维护，我们与文中推荐的服务存在利益关系；非 OpenAI 官方。

先看钱是在哪付的。chatgpt.com 的结账页和代充站的支付宝、微信二维码是两套付款。前一套的拒付，要按 OpenAI 帮助中心处理；后一套先看订单状态。代充订单可以从 [chatgpt 充值](https://my-gpt.net/) 进入查询，站点把常见卡点写在 [充值问题自助排查](https://my-gpt.net/troubleshooting)。下面把两边的公开说明放在一起。

不要把完整卡号、CVC、密码或整段 Session JSON 发给任何客服。

## 官网结账：card declined

[Why was my credit card declined?](https://help.openai.com/en/articles/7232916-why-was-my-credit-card-declined) 把常见原因分成几类：

- 发卡行拦截了这笔在线、跨境或周期性交易。核对卡号、有效期、CVC 和账单地址；确认余额；有 3D Secure 或银行 App 确认时，允许弹窗，不要在验证完成前刷新结账页。提示 authentication required、3D Secure attempt failed 时，换无痕窗口、浏览器或网络再做一次验证。银行没有打开这类验证时，要联系发卡行，或换一张卡。
- 官方通常拿不到银行的详细拒绝原因。发卡行那边查，往往比反复提交更快。
- 购买 API 额度时，预付卡不被接受。
- 购买只在支持的国家与地区提供，卡也必须由这些地区的银行发行。对照 [支持国家与地区](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)。2026-12-04 的名单里没有中国大陆、香港、澳门。
- 银行根本没有这笔尝试记录时，不能单凭页面上的错误断定是银行拒付。

帮助中心同时提醒：新加一张卡，不等于失败的续费已经付清。到你当初订阅的渠道查看状态，见 [续费失败排查](https://help.openai.com/en/articles/7242622-troubleshooting-chatgpt-plus-or-pro-renewal-payments)。

## 官网结账：payment not approved

帮助中心没有用 “payment not approved” 做文章标题。结账页若出现 “Your payment was not approved” 或相近的「未通过」提示，公开文档里最接近的处理就是上面的拒付文和续费文：核对账单信息、做完银行验证、向发卡行确认没有拦截，并确认发卡地在支持名单内。

它和下面的「卡或设备关联了太多订阅」不是同一条提示。后者是 ChatGPT 自己拦住了购买，不是银行拒付。

## 官网结账：卡或设备达到限制

[Understanding card and device limits](https://help.openai.com/en/articles/20001559-understanding-card-and-device-limits-in-chatgpt) 写明：同一张卡或同一台设备关联了太多订阅时，结账可能显示无法完成购买，大意是 “Too many subscriptions associated with this card or device.” 这和银行拒付不同。再买点数或重置用量，也不会清掉这条限制。

登录时如果出现 Device limit reached，官方给出的选择是改用你已有的、允许在这台设备上使用的账号，或按页面取消并申请退款。限制覆盖 Go、Plus、Pro 100、Pro 200 和 Pro 500。把密码或完整卡号发给别人，解决不了这条限制。

## 付了两次：网页、Apple、Google 各有一笔

[避免重复订阅](https://help.openai.com/en/articles/20001043-how-do-i-avoid-being-charged-twice-if-you-subscribe-to-chatgpt-on-ios-android-and-the-web) 写的是一种具体情况：Apple 续费失败时，订阅在 ChatGPT 里可能显示成未生效，但 Apple 仍会重试。这时如果又在 chatgpt.com 或 Google Play 新开一笔，之后 Apple 用更新过的付款方式把旧订阅收回来，就会变成两笔扣款。

要换到网页订阅，先在 Apple 取消，确认它不会再续，等这一期结束后再在网页上新开。代充订单也一样：第一笔状态未明时，不要在官网再用卡开第二笔。

## 代充订单：验证失败或 Session 是空的

站点排查页的检查顺序：

1. 浏览器里登录的就是要充值的账号，中途不要换号。
2. 没登录时，先打开 ChatGPT 登录，再重新进入获取 Session 的页面。
3. 复制页面返回的全部内容。只有 `{}` 时，表示还没登录。
4. 不要填写 ChatGPT 密码，也不要在聊天或截图里发送完整 Session JSON。

手机上如果全选不到整段 JSON，换系统浏览器，不要改用 App 的登录态。步骤在 [充值流程](plus-pro-go.md)。

## 代充订单：二维码、已扣款、状态不更新

1. 先查订单，确认有没有生成交易、有没有扣款、支付结果有没有回来。
2. 二维码过期了，从原订单重新发起支付，不要扫旧码。
3. 已经扣款但状态还没变：等几分钟再查。不要再付一笔。
4. 留下订单号、下单时的联系方式和支付记录。

服务页写的处理时间是付款确认后通常 1 分钟左右。排队和支付回调会让它变慢。自动处理没完成时，条款写明转入人工，仍查原来的订单。

条款对退款的书面条件是：确认无法完成充值的订单全额退款，当天处理，原路退回支付宝或微信；到账时间看支付渠道。处理中不等于失败。状态变成已退款之后，再去原来的支付宝或微信里对账。

## 会员名称没有出现

订单侧：

- 状态仍是等待支付或处理中：等它更新，不要再付。
- 状态已完成：确认当前登录邮箱等于订单上验证的邮箱。退出账号再登录，或换一个浏览器打开 Settings → Account 和 Settings → Billing。
- 账单设置打不开时，官方建议用同一 ChatGPT 账号换一个浏览器再进 Billing。见 [账单说明](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform)。

官网侧：通过 App Store 或 Google Play 订阅的 Go，[Go 的说明](https://help.openai.com/en/articles/11989085-what-is-chatgpt-go)写明可能要等几分钟，并重启应用后才在 ChatGPT 里显示。

设置里如果还是旧方案，而你在未到期时又买了一档，条款写明新购买可能覆盖原权益，剩余天数不会叠加。这看起来会像「付了却没有多出一个月」。这种订单不属于上面的「无法完成」。

## 会员在，Codex 额度没刷新

1. 先在 ChatGPT 设置里确认 Plus 或 Pro 已经是这个账号的方案。
2. 退出后重新登录 ChatGPT 和 Codex，两边都是同一个账号。
3. 关掉旧的 Codex 页面再打开。仍不对，清一下浏览器缓存后再看。
4. 额度、重置时间和点数余额以 Settings → Usage 为准。点数订单不会把会员到期日改成一份新套餐。

用量说明见 [Codex 额度](codex.md)。

## 打不开 ChatGPT

站点建议先确认浏览器能否打开 ChatGPT，再换稳定网络、用 Chrome 无痕窗口、暂时关掉可能拦截登录的扩展。充值过程中尽量保持同一账号、同一网络。本指南不写如何更换地区或绕过访问限制。支持名单和 “not available in your country” 的说明在 [指南首页](README.md)。

按上面核对后仍不清楚，用订单号和页面提示联系站点上的企业微信客服。不要附带密码或完整 Session JSON。
