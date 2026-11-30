# PaywallFlow Kit for Flutter ⚡

[English](README.md) | **简体中文**

**六套付费墙与试用转化模板，共用一个控制器**：方案切换有动画、折扣金额算得准、恢复购买与法务页脚齐备 —— **零第三方依赖**。

> 本仓库是产品展示页 —— 只放说明文档、商业许可和截图，**不含任何源代码**。完整 Flutter 源码（`flutter_paywall_flow_kit` 1.0.0，`lib/` 下 26 个 Dart 文件、6,210 行）作为付费套件出售。

| 渠道 | 价格 | 商品页 |
| --- | --- | --- |
| **Gumroad**（一次买断，含源码 ZIP） | **$2.90** | [stephencolor.gumroad.com/l/flutter-paywall-flow-kit](https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit) |

（当前仅 Gumroad 在售；上架 Codester 后会在这里补上链接。）

[![PaywallFlow 全部界面](showcase/screens-overview.png)](https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit)

## 它解决什么问题

付费墙失败的原因往往很无聊，但每一个都直接影响收入：

- 屏幕上的价格是浮点数格式化出来的，和用户收到的收据对不上；
- “立省 40%” 是三次改价之前手打上去的，价格早就变了；
- 月付 / 年付切换在弹窗关闭后自己重置了；
- 系统字号放大到 2 倍，“立即购买”被挤到屏幕外面看不见了。

PaywallFlow 就是围绕这四类事故做的六套模板。它们共享同一个 `ChangeNotifier` 控制器，所以选中项、购买中、恢复中这些状态，在**换模板、关弹窗、走完引导页**之后都还在。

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
      id: 'yearly',
      name: '年付',
      price: const Money(2999),          // $29.99，整数分
      period: BillingPeriod.year,
      trialDays: 7,
      highlighted: true,
    ),
    PaywallProduct(
      id: 'monthly',
      name: '月付',
      price: const Money(499),
      period: BillingPeriod.month,
    ),
  ],
  onPurchase: (PaywallProduct product) => myStore.buy(product.id),
  onRestore: () => myStore.restore(),
);

// 任选一套模板，控制器同一个：
TrialTimelinePaywall(controller: controller);
```

想一次看全六套模板和它们共用的零件，用 `PaywallGalleryScreen` 即可 —— 演示 App 里就是它。

## 质量基线与实测数据

- **108 项测试**（`flutter test`，12 个测试文件）全部通过，覆盖：零位小数币种的金额格式化、半进位舍入、相对月付的省钱比例、连点两次、恢复购买的空白 / 成功 / 失败三种结果、`dispose` 之后才完成的异步回调、六套模板在明暗两种主题下的渲染，以及全部模板在 **320 dp 宽 + 2 倍字号下无溢出**
- `flutter analyze`：**0 issues**（Flutter 3.50.0 / Dart 3.14.0）
- 除 Flutter SDK 外**没有任何依赖**
- 演示 App 带一个模拟商店，离线可跑 —— 不需要 Key、不需要网络、不需要 IAP 沙盒
- 上面的截图全部由 Flutter 自己的光栅化器从真实组件渲染，不是图片编辑器里拼的

## 环境要求

Flutter 3.22+（实测 3.50）· Dart 3 · 无第三方包。

## 商业授权

商业许可：一位开发者一份许可，可用于无数量限制的 App 与闭源修改；不得转售或再分发源码。完整条款见 `LICENSE-COMMERCIAL.md`。

## 常见问题

**用了它还要接 IAP 插件吗？**
要，但只接在你自己那一侧。套件负责界面、价格计算和购买状态机；真正的扣款由你在 `onPurchase` 里调用 StoreKit / Play Billing / RevenueCat 完成。

**价格能用我后台返回的字符串吗？**
建议传整数最小单位。字符串价格没法可靠地算折合月价和优惠比例，而这两个数字恰恰是付费墙最容易被用户抓错的地方。

**支持本地化吗？**
界面文案集中在 `PaywallStrings` 里，替换成你自己的语言即可，不必改模板。

## 链接

- Gumroad：https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit
- 商店主页：https://stephencolor.gumroad.com
- 同系列：https://stephencolor.gumroad.com/l/flutter-voice-mode-kit · https://stephencolor.gumroad.com/l/flutter-streaming-markdown-kit
- 开发手记：https://dev.to/stephencolor/four-paywall-bugs-in-flutter-two-i-designed-out-two-that-bit-me-62j
