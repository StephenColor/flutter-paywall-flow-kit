# PaywallFlow Kit for Flutter ⚡

> ### 🎮 [在线交互试玩 →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> 这一系列套件的可点击 HTML 演示：流式 Markdown 对话、一次完整语音回合、一块看板，十款套件一页看完。不用安装、不用注册。

[English](README.md) | **简体中文**

**六套付费墙与试用转化模板，共用一个控制器**：商店本地化价格原样显示、加载态不再编价格、方案切换有动画、折扣金额算得准、恢复购买与法务页脚齐备 —— **零第三方依赖**。

> 本仓库是产品展示页 —— 只放说明文档、商业许可和截图，**不含任何源代码**。完整 Flutter 源码（`flutter_paywall_flow_kit` 1.1.2，`lib/` 下 27 个 Dart 文件、约 6,900 行）作为付费套件出售。

| 渠道 | 价格 | 商品页 |
| --- | --- | --- |
| **Gumroad**（一次买断，含源码 ZIP） | **$1.90** | [stephencolor.gumroad.com/l/flutter-paywall-flow-kit](https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit) |
| **Codester**（源码市场，含商业授权） | **$15** | [codester.com/items/77816](https://www.codester.com/items/77816/paywallflow-kit-for-flutter-6-paywall-templates) |

[![PaywallFlow 全部界面](showcase/screens-overview.png)](https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit)

## 它解决什么问题

付费墙失败的原因往往很无聊，但每一个都直接影响收入：

- 屏幕上的价格是浮点数格式化出来的，和用户收到的收据对不上 —— 或者商店实际卖的是当地的区域价格，你手里的数字根本不是那个价；
- “立省 40%” 是三次改价之前手打上去的，价格早就变了；
- 月付 / 年付切换在弹窗关闭后自己重置了；
- 商品还在向商店请求，页面先画了一个价格和“立省 50%”，等真价格回来又跳一下；
- 系统字号放大，购买按钮被挤到屏幕外面看不见了。

PaywallFlow 就是围绕这几类事故做的六套模板。它们共享同一个 `ChangeNotifier` 控制器，所以选中项、购买中、恢复中这些状态，在**换模板、关弹窗、走完引导页**之后都还在。

## v1.1 新增（2026 年 12 月）

三条都来自 1.0 上线后开发者的真实反馈，没有为此增加任何依赖：

**商店价格按原样显示。** 把 StoreKit 的 `displayPrice`、Play Billing 的 `formattedPrice` 传进 `PaywallProduct.priceString`，页面就原样画 `29,99 €`、`₹2,499`、`1 299 kr`。`Money` 继续负责算术，也是没有商店字符串时的回退。折合月价与优惠角标只在商店字符串与 `Money` 对得上（比对数字与币种）时才出现：如果区域价格对不上，派生标签自动消失，而不是在屏幕上和真实价格打架。

**还没拿到商品时的加载态。** `PaywallController.loading(onLoadProducts: ...)` 起手为空，六套模板统一画静态骨架屏：没有价格、没有优惠角标、按钮禁用；请求失败会显示原因，并且“重试”真的会再去问一次商店。商品已经在手上？直接 `setProducts(newList)`。1.0 的构造方式与行为完全不变。

**字号超过 2 倍的场景。** 六套模板现在都在 **360dp + 3.0 倍字号**（以及 320dp + 3.0 倍）下跑 widget 测试，并修掉了测试找出的两处真实溢出：优惠标签改为等比缩小而不是把方案名挤出所在行；折扣价那一行改为换行而不是撑破卡片。

完整记录见 [`CHANGELOG.md`](CHANGELOG.md)。

![加载态](showcase/screen-10-loading.png)

## 六套模板

| 模板 | 适合什么场景 |
| --- | --- |
| `TrialTimelinePaywall` | 把免费试用画成三个具体的日子 —— 今天、提醒日、首次扣款日，让“什么时候开始扣钱”就贴在购买按钮旁边 |
| `FeatureMatrixPaywall` | 免费与付费功能对照表，按使用场景分组；用弹性行布局，功能名再长也只是换行，不会把付费列挤出 320 dp |
| `TierCardsPaywall` | 月付 / 年付 / 终身三张卡片，带动态选中环，以及**由价格算出来**的优惠角标 |
| `MinimalProductPaywall` | 一个价格、一句承诺、一个按钮，极致克制 |
| `RetentionOfferSheet` | 取消订阅时的挽留弹层：一个具体折扣，“保留我的方案”在上、“继续取消”在下 |
| `OnboardingPaywallFlow` | 两页价值说明 + 进度条，最后落在报价页上 |

## 金额是精确的

价格一律用**整数最小货币单位**存储，并按币种自身的十进制位数格式化（美元 2 位、日元 0 位）。折合月价是四舍五入的整数除法：`$29.99/年` 显示为 `$2.50/月`，绝不会出现 `$2.4991`。

优惠比例由两个真实价格算出来；当省钱不成立时，角标**不会出现** —— 月付年付同价、年付比月付还贵、月付价为 0、终身方案、或者算下来四舍五入为 0 的情况，一律不显示。不存在 `-0%`。

## 计费仍然归你

`onPurchase` 与 `onRestore` 是你要写的两个异步回调。StoreKit、Google Play Billing、RevenueCat、Paddle、网页结账，全都能接。没有插件、没有平台通道、没有锁定。

购买状态是状态机，不是一个 `bool`：`idle → pending → success`，取消与失败都有明确类型。连点两下只会扣一次钱，购买进行中方案切换会被锁住，所以收据永远不会有歧义。

## 界面

| 三档卡片 | 功能对照 | 单产品页 |
| --- | --- | --- |
| ![三档卡片](showcase/screen-2-tier-cards.png) | ![功能对照](showcase/screen-3-feature-matrix.png) | ![单产品页](showcase/screen-4-single-product.png) |

| 取消挽留弹层 | 引导漏斗 | 320 dp + 2 倍字号 |
| --- | --- | --- |
| ![挽留弹层](showcase/screen-5-retention-sheet.png) | ![引导漏斗](showcase/screen-6-onboarding.png) | ![窄屏](showcase/screen-8-narrow-320.png) |

![试用时间线](showcase/screen-1-trial-timeline.png)

## 用法

```dart
import 'package:flutter_paywall_flow_kit/paywall_flow_kit.dart';

final PaywallController controller = PaywallController(
  products: <PaywallProduct>[
    PaywallProduct(
      id: product.id,
      name: '年付',
      price: const Money(2999),               // 用于算术：$29.99，整数分
      priceString: product.displayPrice,      // 画在屏幕上：'$29.99' / '29,99 €'
      period: BillingPeriod.year,
      trialDays: 7,
      highlighted: true,
    ),
    PaywallProduct(
      id: monthly.id,
      name: '月付',
      price: const Money(499),
      priceString: monthly.displayPrice,
      period: BillingPeriod.month,
    ),
  ],
  onPurchase: (PaywallProduct product) => myStore.buy(product.id),
  onRestore: () => myStore.restore(),
);

// 任选一套模板，控制器同一个：
TrialTimelinePaywall(controller: controller);
```

商品还在请求中时，换成加载态起手：

```dart
final PaywallController controller = PaywallController.loading(
  onLoadProducts: () async => myStore.fetchPaywallProducts(),
  onPurchase: (PaywallProduct product) => myStore.buy(product.id),
);

unawaited(controller.loadProducts());   // 拿到后自动切成真实价格
```

想一次看全六套模板和它们共用的零件，用 `PaywallGalleryScreen` 即可 —— 演示 App 里就是它。

## 质量基线与实测数据

- **185 项测试**（`flutter test`，16 个测试文件）全部通过，覆盖：零位小数币种的金额格式化、半进位舍入、相对月付的省钱比例、与 `Money` 一致/不一致的商店价格、加载 → 就绪 → 失败 → 重试全过程、连点两次、恢复购买的空白 / 成功 / 失败三种结果、`dispose` 之后才完成的异步回调、六套模板在明暗两种主题下的渲染，以及 **320dp + 2 倍字号、360dp + 3 倍字号、320dp + 3 倍字号、320dp + 1.8 倍字号**（安卓系统字号上限，此时整页滚动、购买按钮与恢复购买一起移动）下全部模板零溢出
- `flutter analyze`：**0 issues**（Flutter 3.50.0 / Dart 3.14.0）
- 打包好的 ZIP 解压到干净目录后，重新跑过同样的 analyze 与 test
- 除 Flutter SDK 外**没有任何依赖**
- 演示 App 带一个模拟商店，离线可跑 —— 不需要 Key、不需要网络、不需要 IAP 沙盒
- 上面的截图全部由 Flutter 自己的光栅化器从真实组件渲染，不是图片编辑器里拼的

## 环境要求

Flutter 3.35+（实测 3.50）· Dart 3.9+ · 无第三方包。

## 商业授权

商业许可：一位开发者一份许可，可用于无数量限制的 App 与闭源修改；不得转售或再分发源码。完整条款见 `LICENSE-COMMERCIAL.md`。

## 常见问题

**用了它还要接 IAP 插件吗？**
要，但只接在你自己那一侧。套件负责界面、价格计算和购买状态机；真正的扣款由你在 Purchase 回调里调用 StoreKit / Play Billing / RevenueCat 完成。

**价格能用商店返回的字符串吗？**
能。把 `displayPrice` / `formattedPrice` 交给 `priceString`，页面原样显示，区域价格、逗号小数点、货币符号都不会被改写。同时保留 `Money` 给算术用；当两者数字或币种对不上时，折合月价和优惠角标会自动隐藏，不会给出互相矛盾的两个数字。

**商品还没拿到时页面长什么样？**
骨架屏：没有价格、没有角标、按钮禁用。用 `PaywallController.loading(onLoadProducts: ...)` 起手即可，商品到了自动切换，失败还能重试。

**支持本地化吗？**
界面文案集中在 `PaywallStrings` 里，替换成你自己的语言即可，不必改模板；价格文本会自动跟随商店字符串。

## 链接

- Gumroad：https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit
- Codester：https://www.codester.com/items/77816/paywallflow-kit-for-flutter-6-paywall-templates
- 商店主页：https://stephencolor.gumroad.com?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit
- 同系列：https://stephencolor.gumroad.com/l/flutter-voice-mode-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit · https://stephencolor.gumroad.com/l/flutter-streaming-markdown-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit
- 开发手记：https://dev.to/stephencolor/four-paywall-bugs-in-flutter-two-i-designed-out-two-that-bit-me-62j

## 已验证测试与已修 Bug 日志

- **测试套件 —— 185 项测试：通过 185、跳过 0、失败 0。** `flutter analyze`：0 问题（Flutter 3.50 / Dart 3.14）。
- **测试全绿之后才抓出并修掉的真 Bug：1 个** —— 大字号排版 · 无障碍。
- **Bug 日志摘录（据审计记录译出）：**

> 固定高度 56 / 52 dp、单行标签的按钮在 3.0× 字号下会把较长的本地化文案裁掉，连价格和恢复购买入口一起裁没。修复：改为 minHeight + 内边距 + 换行，并在 1.8× 与 3.0× 下测试。

以上数字与公开的 [2026 归档站](https://stephencolor.github.io/ios-flutter-2026-archive/) 一致：十款 Flutter 套件合计 1,731 项测试、20 个真 Bug（2026 年 12 月审计）。

## 已知局限 / 不在范围内

- **本仓库是展示页，不是商品本身。** 这里只有 README、授权与截图；完整源码（`lib/` 与 185 项测试）在付费压缩包里。本仓没有任何 `.dart` 文件。
- **技术栈与要求：** Flutter 3.35+（在 3.50 上测试），Dart 3.9+；零第三方依赖。
- **计费仍然归你。** `onPurchase` 与 `onRestore` 是你写的异步回调 —— StoreKit、Play Billing、RevenueCat、Paddle 或网页收银台都行。不含任何插件、平台通道或绑定；演示用模拟商店离线运行。
- **商品由你提供**：通过 `PaywallController.loading(onLoadProducts:)` 或 `setProducts(list)` 传入；商品到达前，每套模板都画静态骨架屏：没有价格、没有优惠角标、按钮禁用。
- **派生标签让位给商店价格。** `priceString` 原样显示；当区域价格字符串与 `Money` 数值对不上时，折合月价和优惠角标会自动隐藏，而不是和屏幕上的价格互相矛盾。

## 购买前须知（FAQ）

**压缩包里有什么？买之前能先试用吗？**
Gumroad 压缩包里是完整源码（`lib/`）、185 项测试、截图、README、`CHANGELOG.md` 与商业授权。买前可以先[点开在线演示](https://stephencolor.github.io/flutter-ai-starter-kit/)：同系列演示页，HTML 版，无需安装。

**拿到的是什么授权？能用在客户项目里吗？**
商业授权，一位开发者一份许可：可用于不限数量的 App、客户项目与闭源修改；不得转售或再分发源码。完整条款见 `LICENSE-COMMERCIAL.md`。

**退款、支付方式和全家桶怎么算？**
30 天退款保证 —— 回复 Gumroad 收据即可退款。Gumroad 结账目前仅支持银行卡付款，结账页不提供 PayPal。也可以看 [Flutter Production Suite 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit)：十款一起 **$14.90**（单买合计 $19.00）。

---

## Flutter Production Suite 全家桶

十款零依赖 Flutter 套件，合计 1,731 项测试。本仓是其中之一——[10-in-1 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit) 一次拿到全部十款，**$14.90**，逐款单买则要 $19.00。

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit">
    <img src="showcase/series-cover-1280x720.png" alt="Flutter Production Suite 十款套件" width="880">
  </a>
</p>

| # | 套件 | 它解决什么 |
|---|------|-----------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | 流式 AI 对话 + 订阅付费墙 |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | 全屏语音助手：波形、聆听与打断 |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | 流式 Markdown 聊天界面：代码块与工具调用卡片 |
| 04 | **PaywallFlow Kit**（本套件） | 六套付费墙与试用漏斗，共用一套购买状态机 |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | 离线优先同步队列与同步状态 UI |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | 首启引导、权限预热与聚光灯导览 |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | 多步向导表单：异步校验、分支与草稿续填 |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | 命令面板：模糊搜索、排序与标签分面 |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | 预约时段、日程与跨时区墙钟时间 |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | 看板引擎：分数排序键、WIP 上限、批量撤销 |

每个仓库的授权一致：可用于任意数量的 App、可修改、可闭源发布。购买全家桶拿到的是同样的十个包，
外加一份总览 README 和一个列明每款版本与测试数的清单。
