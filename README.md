# Seller Net Sheet Skill

一个用于制作卖方净收益预估表的 Codex Skill，适合房地产经纪人快速向屋主说明：房屋出售以后，扣除佣金、过户费用、贷款及其他支出，预计可以拿到多少钱。

The skill creates seller-facing real-estate net proceeds estimates as editable Excel workbooks, printable webpages, and PDFs.

## 主要功能

- 根据地址识别 California County 和 City。
- 只需房屋地址：自动查询 Redfin 房屋资料、Redfin Estimate、近期成交与挂牌竞争，并用其他公开来源交叉核对，给出 Low / Likely / High 售价区间。
- 自动把 Likely sale price 带入净收益表；无需用户自行填写面积或每平方英尺价格，且售价仍可随时修改。
- 根据当地交易惯例判断 Escrow、Owner's Title Policy 和 Transfer Tax 的付款方。
- 按具体 Title Company、policy 类型和售价档位查询 title 与 escrow 费用。
- 区分基础 County Documentary Transfer Tax 与额外 City Transfer Tax；没有城市税时不显示该项目。
- 计算 listing commission、seller-paid buyer-broker compensation、检查、NHD、清洁、staging、home warranty 等费用。
- 未提供佣金时，默认按 Listing Agent 2.5% 和 Buyer Agent 2.5% 估算；两项都可以调整，合同或用户输入优先。
- 根据房屋类型和面积保守估算 home warranty 与 cleaning。
- 有 HOA 的房产自动加入可修改的 HOA documents ordering fee 估算；月费、transfer fee 和 move fee 只在实际发生时另行计算。
- 将 Listing Agent 支付的项目单独显示，但不从卖方净收益中扣除。
- 加入 mortgage、HELOC 或其他 lien payoff 后计算预计实际到手金额。
- 可生成交互式网页计算器：直接修改售价和费用、增加或删除项目、切换固定金额/百分比与付款方，并实时更新净收益。
- 网页会把 title、escrow、transfer tax 等地区性费用绑定到生成时的房产与售价；地址或售价改变后会要求重新核对，避免沿用旧房产费用。
- 在资料完整时估算 gain/loss，并与 cash proceeds 分开显示。
- 自动生成 Excel、网页和 PDF；修改售价或费用后同步重新计算三种格式。

## 输出内容

每份 Seller Net Sheet 会清楚区分：

1. Estimated sale price
2. Total estimated selling and closing costs
3. Net before debt payoff
4. Estimated cash to seller
5. Estimated gain or loss（仅在成本基础资料完整时）

不适用或完全由买方支付的项目会被隐藏，不会用 `$0` 填充页面。未知但会影响最终结果的贷款或费用会显示为 `To confirm`。

## 安装方法

下载或 clone 本仓库，然后把完整的 `seller-net-sheet` 文件夹复制到 Codex skills 目录：

- Windows：`C:\Users\<username>\.codex\skills\seller-net-sheet`
- macOS/Linux：`~/.codex/skills/seller-net-sheet`

重新启动 Codex，或开启一个新任务。

## 使用示例

只提供房屋地址（以下为虚拟示例）：

```text
使用 $seller-net-sheet，帮我计算：
123 Example Ave, Sample City, CA 90000
```

Skill 会先查询 Redfin 和其他可用公开资料，选择经过 comparables 支持的 Likely sale price，再生成已经填好售价的 Seller Net Sheet。Redfin Estimate 只作为参考，不会单独决定售价。

指定售价：

```text
使用 $seller-net-sheet，按照 $1,200,000 的售价计算卖方净收益。
```

修改已有估算：

```text
把售价改成 $1,250,000，buyer-broker compensation 改成 2%，然后同步更新 Excel、网页和 PDF。
```

也可以直接用英文：

```text
Use $seller-net-sheet to estimate seller net proceeds for <property address>.
```

## 计算原则

- Excel 是计算来源；网页和 PDF 从同一组数据生成。
- Title 和 escrow 优先采用实际 quote；没有 quote 时使用当前 title-company rate book 或 calculator。
- California closing-cost allocation 属于当地惯例并可由合同协商，purchase contract 优先。
- Listing Agent 支付的费用只作展示，不计入 seller deductions。
- Mortgage payoff 影响现金到手金额，但不影响房屋 gain/loss 的计算。

## 免责声明

本工具生成的是前期规划估算，不是最终 settlement statement、escrow demand、loan payoff、税务计算或法律意见。实际费用、credits、prorations、贷款余额和税务结果可能不同，最终数字应由 escrow/title、lender 以及 seller 的税务或法律顾问确认。

## Privacy

This repository contains workflow instructions only. It does not include customer information, prior property reports, generated seller statements, credentials, or API keys.
