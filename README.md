[README.md](https://github.com/user-attachments/files/37008844/README.md)
# 阿软记账 · 快捷指令无痕记账

一个手机优先的 PWA 记账应用：在 iPhone 上用「快捷指令」截屏 → 从图像中提取文本 → 把**纯文本**交给应用自动记账，截图不写入相册；同时保留上传支付截图 / 小票照片的识图入口。

金额先用本地规则解析（顺序、锚点词、排除词、算术校验），低置信度时才调用用户自己配置的 OpenAI 兼容大模型兜底。账目、待确认、关键词规则都存在本机 IndexedDB，可导出 CSV / JSON、换机恢复。

**同一套代码支持 iPhone 和安卓**：iOS Safari、Android Chrome / Edge 都可以直接打开，并「添加到主屏幕」当作 App 使用；不需要 Mac、Xcode、Android SDK 或应用商店上架。

> **关于“安装包”**：这个项目交付的是 PWA 网站包，不是 `.apk` / `.ipa`。`release/shizhang-pwa.zip` 解压后是网页文件，必须先放到 HTTPS 静态托管才能让手机安装；同一个网址可以在 iPhone Safari 和安卓 Chrome 里「添加到主屏幕」。没有任何一个原生安装文件能同时直接安装到 iOS 和 Android。

<p align="center">
  <img src="docs/screenshots/home.png" width="240" alt="首页：月度汇总、分类构成、最近记录" />
  <img src="docs/screenshots/pending-duplicate.png" width="240" alt="疑似重复：展示第一次记录，由用户选择确实是两笔或忽略重复" />
  <img src="docs/screenshots/scan-text.png" width="240" alt="识图页：截图识别与剪贴板文本两个入口" />
</p>

> 截图里的账目是 E2E 测试生成的示例数据；仓库里不包含任何真实消费记录。

## 功能

- **iPhone 快捷指令无痕文本记账**：快捷指令在系统内完成「截屏 → 从图像中提取文本 → URL 编码 → 打开 URL」，把纯文本通过 `#add?text=<编码文本>` 交给应用。全程不添加「存储到相册」动作，PWA 不接收、不保存原始图像，也不请求相册权限。
- **自动解析与入账**：应用启动和 `hashchange` 时解析文本；高置信度标准支付页直接记一笔，低置信度、无金额或算术校验失败等进入「待确认」。读取 hash 后立即清理地址栏，避免重复触发；疑似重复不会自动入账，也不会静默丢弃，而是展示首次记录让你选择“确实是两笔”或“忽略重复”。
- **剪贴板备用入口**：用户点击「读取剪贴板文字」触发 iOS 粘贴授权；被拒绝或不支持时，可在文本框手动粘贴 OCR 文本再解析。
- **本地规则解析**：按行保留行号；全角转半角、`￥` 统一为 `¥`、负号统一、去多余空格；金额候选按锚点词/排除词/上下方位置/货币符号/符号/页面主信息区评分；优先「商户全称 / 收款方全称 / 商户名称 / 商品说明 / 商品」和「支付时间 / 付款时间 / 创建时间」；按商户和商品关键词归类。
- **算术校验**：解析明细、打包费/配送费、优惠，以及商品总价/原价兜底，验证 `明细合计 + 费用 − 优惠 ≈ 实付总额`（容差 0.01 元）；不一致就降置信度、进入待确认并触发 AI。
- **AI 兜底**：在「我的」配置 OpenAI 兼容的 Base URL / API Key / Model / 超时。只有本地置信度不足、无金额、多候选接近、算术校验失败、未知版式时才调用；只发送 OCR 文本和由同一文本算出的解析上下文，不发送图片或账本。
- **AI 结果本地二次校验**：严格校验 JSON 结构、金额格式、币种、置信度范围；AI 金额必须有 OCR 中非排除项金额作为依据，或能通过本地算术校验；与规则冲突时，高置信度规则结果不会被无依据覆盖；AI 失败/超时/未配置 Key 时保留规则结果，不静默写入错误金额。
- **待确认列表**：低置信度账单橙色高亮，疑似重复账单用红色高亮并展示第一次记录的金额、商户、时间、支付方式和来源；可修改金额、商户、分类、日期、支付方式和收支类型后再入账，也可忽略。修正后自动学习关键词规则，同类文本下次可命中。
- **IndexedDB 存储**：账目、待确认、关键词规则、AI 设置、去重占位全部存 IndexedDB（`idb` 库）；旧的 localStorage 账本按记录 id 合并迁移，写入成功后才移除旧键。
- **导出与备份**：CSV（带 BOM，仅已入账账目）；JSON 完整备份包含账目、待确认、关键词规则、AI 接口配置；**API Key 永不进入备份**；旧版只含 `transactions` 的 JSON 仍可导入。
- **原有的截图识图**：选择截图 / 照片、粘贴剪贴板截图或桌面拖入；支持 PNG、JPG、WebP（设备能解码的 HEIC 也可以）。图片 OCR 在本机完成，截图不上传；识别结果先填入可编辑表单，核对后保存。
- **明细、统计、手动记账**：按月分组、搜索、收支/分类筛选；月度支出/收入/结余、近 6 个月柱状图、分类排行和文字洞察；手动记支出/收入、编辑和删除。
- **PWA**：可安装到 iPhone / 安卓主屏幕；界面、OCR 引擎和账目离线可用。
- **界面**：移动端优先，桌面居中显示；支持系统深色模式；首页金额可隐藏。

## 手机上使用

### 方式一：部署到 HTTPS 静态托管（推荐，能安装）

构建产物是纯静态文件，`dist/` 可以直接放到任意静态托管：

```bash
npm install
npm run build
# 把 dist/ 目录部署到 GitHub Pages / Cloudflare Pages / Vercel / Netlify 等
```

- 仓库已经包含 GitHub Pages 工作流：[.github/workflows/deploy.yml](.github/workflows/deploy.yml)。把代码推到 GitHub 的 `main` 分支，然后在仓库 **Settings → Pages → Source** 选择 **GitHub Actions**，等待 Actions 完成后访问 `https://<你的用户名>.github.io/<仓库名>/`。
- 用 **Cloudflare Pages / Vercel / Netlify** 时：构建命令填 `npm run build`，输出目录填 `dist`，Node 版本选 24。
- 想快速试一下：打开 [Netlify Drop](https://app.netlify.com/drop)，把本地的 `dist` 文件夹拖进去即可得到一个 HTTPS 地址（以平台实际页面为准）。

部署好后：

- **iPhone**：用 Safari 打开链接 → 底部「分享」→「添加到主屏幕」。
- **安卓**：用 Chrome 打开链接 → 右上角菜单 →「安装应用」或「添加到主屏幕」。
- 安装后从主屏幕打开，会以全屏应用形态运行；图标、启动背景色已配置好。
- 更新到本次版本后，在「我的」页底部应显示 **版本 1.2.0**，并包含“疑似重复”待确认流程。

> 安装到主屏幕和 Service Worker 离线能力需要 **HTTPS**（或 `localhost`）。部署到全新域名后，旧地址下的本地数据不会自动迁移，请先在旧地址导出 JSON，再到新地址导入。

### 方式二：同一 Wi-Fi 下临时试用

```bash
npm run dev -- --host
# 终端会打印 Network: http://192.168.x.x:5173/
```

手机和电脑连同一个 Wi-Fi，在手机浏览器输入上面的 Network 地址即可使用上传、识别、记账、导出。通过局域网 HTTP 打开时，浏览器通常不会启用 Service Worker / 安装提示；这只是试用方式，正式使用请走方式一。

> 如果手机打不开，请检查 Windows 防火墙是否允许 Node 入站，或换用部署方式。

### 方式三：帽子云（国内可直连，需要 GitHub / Gitee / 公开 Git 仓库）

帽子云的静态网站不支持直接上传 ZIP，需要先放到 Git 仓库。项目里已经有一份**无需构建的纯静态上传目录** `dist/`（`index.html` 在最外层）：

1. 在 GitHub 新建一个仓库（例如 `aruan-jizhang`），把 `dist/` 里面的全部文件和文件夹上传到仓库根目录，确保根目录直接能看到 `index.html`。
2. 登录 [帽子云控制台](https://dash.maoziyun.com/)，新建 → 静态网站；应用名称只能用 4~20 位小写字母/数字，例如 `aruanjizhang`。
3. 部署来源选 **Git（公开仓库）**，填 `https://github.com/<你的用户名>/aruan-jizhang.git`；或选 GitHub 授权后选仓库。分支填 `main`；根目录留空；**构建命令留空**；**输出目录留空**（纯静态文件就在根目录）。
4. 部署完成后用临时域名打开。注意：按帽子云当前规则，**每次部署生成的临时域名只有 15 天有效**；长期使用需要在应用详情页申请 `maozi.run` 子域名，或绑定自己的域名。申请 `maozi.run` 要求网站底部或侧边栏有「帽子云」超链接，并限制为非商业个人站点；本应用页脚已经加入该链接。

更详细的步骤见 [docs/MAOZIYUN-DEPLOY.md](docs/MAOZIYUN-DEPLOY.md)。

## iPhone 快捷指令配置

完整步骤、剪贴板备用方案、存储隔离说明和真机验收清单见 **[docs/IOS-SHORTCUTS.md](docs/IOS-SHORTCUTS.md)**。

核心动作只有四步：

```text
截屏
  → 从图像中提取文本
  → URL 编码
  → 打开 URL：https://<你的域名>/#add?text=<URL编码结果>
```

- **不要添加「存储到相簿 / 保存到照片 / Save to Photos」动作。** 部分 iOS 版本会在添加「截屏」后自动附带「存储到相簿」，必须左滑删除。
- 建议把快捷指令绑定到「轻点背面」或操作按钮，在支付成功页直接触发；不要在快捷指令 App 内点运行。
- 首次使用前确认应用已联网打开过一次，Service Worker 缓存后才能离线使用。

### 快捷指令 → 应用的数据流

1. 应用启动或触发 `hashchange` 时解析 `location.hash` 中的 `#add?text=`；兼容 `#/add?text=`。
2. 读入后立刻用 `history.replaceState` 清理 hash，页面刷新不会被再次触发。
3. 空文本、缺少参数或超过 12000 字：提示并跳到识图页，不写入数据。
4. 同一份 OCR 文本归一后计算 SHA-256 指纹（非安全上下文退化为本地双哈希），在 IndexedDB 中占用一次导入；处理中占位 2 分钟过期，应用崩溃不会永久卡死。
5. 先本地解析，再按需 AI 兜底；随后做疑似重复判断：订单号相同直接判重，订单号不同直接判两笔；没有订单号硬证据但文本或关键字段高度相似时，本次结果放进「疑似重复」待确认，不会自动入账。
6. 高置信度且未疑似重复的账单自动入账；低置信度或疑似重复的账单存入待确认并自动打开待确认页。疑似重复卡片会显示第一次记录，由你选择“确实是两笔，入账”或“忽略重复”。
7. 应用全程不读取图片、不请求相册权限，不保存原始图像。

> **iOS 存储隔离：**「打开 URL」通常会进入 Safari，是否直接进入已安装的主屏 PWA 取决于系统版本。Safari 和主屏 PWA 的本地存储可能彼此隔离。若你只用主屏 PWA，建议使用剪贴板备用方案（识图页 →「读取剪贴板文字」），或通过 JSON 备份在两个入口之间迁移。详见 [iOS 文档](docs/IOS-SHORTCUTS.md)。

## 文本识别与 AI 兜底怎么工作

### 本地规则解析

实现位于 [src/lib/receiptParser.ts](src/lib/receiptParser.ts)：

1. **归一化**：全角转半角、`￥/¥` 统一、负号统一、去多余空格与零宽字符；按原始顺序保留行号。
2. **屏蔽噪声**：日期、时间、订单号、交易号、流水号、手机号、卡号、百分比等先按位屏蔽，避免被当成金额。
3. **金额候选**：支持 `[-+]?\s*¥?\s*\d{1,3}(?:,\d{3})*(?:\.\d{1,2})?` 与纯数字，统一转为整数分；拒绝非法千分位、夹在字母/数字中的伪金额。
4. **角色判定**：金额前（或行末金额后）最近的语义标签决定角色：
   - 总额锚点词：`支付成功 / 付款成功 / 交易成功 / 实付 / 实付金额 / 付款金额 / 合计 / 总计 / 订单金额 / 应付金额`，另兼容 `支付金额 / 实际支付 / 优惠后` 等；
   - 排除/明细词：`打包费 / 配送费 / 优惠 / 立减 / 红包 / 原价 / 商品总价 / 余额 / 积分 / 手续费 / 订单号 / 交易单号 / 商户单号` 等。费用、优惠、原价、商品总价等行默认不作为总额候选。
5. **评分**：锚点词同行加权；紧邻「支付成功/付款成功/交易成功」下方的最大金额加权；带负号或 `¥` 加权；页面靠前/主信息区加权；排除词行剔除。
6. **算术校验**：`明细金额之和`（没有明细时退回 `商品总价`，再退回 `原价`）`+ 打包费/配送费 − 优惠`，与选中实付比较，容差 1 分。不一致会把置信度压到 0.55 以下并触发待确认。
7. **字段提取**：
   - 商户优先 `商户全称 / 收款方全称 / 商户名称 / 商品说明 / 商品`，其次收款方、交易对方、商家、店铺等，最后品牌词和标题启发式；
   - 时间优先 `支付时间 / 付款时间 / 创建时间`，再 `交易时间 / 下单时间`；日期识别失败时用当天；
   - 分类按商户、商品名和明细关键词映射，匹配不到再用全文；
   - 支付方式按微信、支付宝、银行卡、现金等信号推断。
8. **置信度**：锚点层级、货币符号/±号/小数、候选分差、是否未知版式、算术校验、页面位置综合评分；0.85 是自动入账阈值。多个不同金额候选分差小于 12 分、无锚点未知版式、置信度不足、无金额或算术失败都会触发 AI。
9. **统一输出**（[src/types.ts](src/types.ts) 的 `RecognitionResult`）：

```json
{
  "amountCents": 2400,
  "amount": "24.00",
  "currency": "CNY",
  "merchant": "瑞幸咖啡",
  "time": "2026-12-30 09:15",
  "date": "2026-12-30",
  "timeOfDay": "09:15",
  "category": "food",
  "paymentMethod": "wechat",
  "items": [],
  "confidence": 0.87,
  "evidenceLines": [{ "line": 4, "text": "-¥24.00", "role": "total" }],
  "needsReview": false,
  "source": "rule",
  "arithmetic": { "checked": false, "consistent": null, "feeCents": 100, "discountCents": 600 }
}
```

金额内部用整数分计算；输出 `amount` 为两位小数的元字符串，避免浮点误差。`source` 取 `rule / ai / manual`。

### AI 兜底与本地二次校验

实现位于 [src/lib/ai.ts](src/lib/ai.ts) 和 [src/lib/recognize.ts](src/lib/recognize.ts)。

- **触发**：无金额、多候选分差小、置信度 `< 0.85`、算术校验失败或未知版式。高置信度规则结果不会调用 AI。
- **请求**：`POST` 到用户填写的 OpenAI 兼容 `/chat/completions`（Base URL 也可直接填完整接口），`temperature: 0`、`response_format: { type: "json_object" }`；消息只包含 system 提示词、OCR 纯文本和规则解析上下文。**不发送图片、不发送账本。**
- **强制 JSON 结构**：

```json
{
  "amount": 24,
  "currency": "CNY",
  "merchant": "瑞幸咖啡",
  "time": "2026-12-30 09:15",
  "category": "food",
  "items": [],
  "confidence": 0.93,
  "reason": "实付 24.00，打包费和优惠已排除"
}
```

- **提示词约束**：`amount` 必须是实际支付总额；忽略打包费、配送费、优惠、原价、余额、积分、手续费、订单号等；证据不足必须返回 `amount: null` 并说明需要人工确认。
- **本地二次校验**：
  1. 校验返回是合法 JSON 对象，字段类型正确；`amount` 为 `null` 或最多两位小数的正数；`confidence` 在 0~1；最多 50 条 items。
  2. 把 AI 金额转成整数分，检查是否出现在 OCR 的**非排除项**金额中，或者能与本地明细算术结果一致（允许直接计算总额）。仅在费用/优惠/原价/余额等行出现或根本不在 OCR 中的 AI 金额会被拒绝。
  3. 重新用本地明细做算术校验；不一致把置信度压到 0.55 并强制进入待确认。
  4. 高置信度、算术通过且已有金额的规则结果是被锁定的：AI 只能补全缺少的商户、分类、时间和明细，不能改动金额。
  5. 低置信度规则结果与 AI 冲突时，只有 AI 置信度 `≥ 0.85`、有 OCR/算术依据且算术校验通过才可采用 AI 金额；否则保留规则结果并进入待确认。
  6. AI 返回 `null`、无依据、低置信度都会进入待确认。
- **失败降级**：未配置 Key、网络不可用/CORS 失败、HTTP 错误、超时、非 JSON 响应都会保留本地规则结果；原本需要复核的进入待确认，页面展示 AI 失败原因，不崩溃、不静默入账。
- **API Key 隐私**：仅存当前浏览器 IndexedDB，不进入 JSON 备份；设置页明确提示浏览器扩展/本机恶意程序仍可能读取，建议使用专用、限额、可撤销的 Key，公共电脑不要保存。

### 自动入账还是待确认

| 场景 | 处理 |
| --- | --- |
| 本地规则置信度 ≥ 0.85、有金额、算术校验通过/不适用 | 自动记一笔 |
| AI 兜底结果置信度 ≥ 0.85、金额有依据、算术校验通过/不适用 | 自动记一笔（`source: ai`） |
| 无金额、置信度 < 0.85、算术校验失败、候选冲突、AI 失败/超时/返回 null | 进入「待确认」，不进入账本统计 |
| 订单号相同 | 直接判为同一笔，跳过 |
| 订单号不同 | 直接判为两笔，继续正常入账流程 |
| 无订单号硬证据但文本/关键字段高度相似 | 进入「疑似重复」待确认，展示第一次记录 |
| 截图 / 照片 OCR | 无论置信度高低，先进入可编辑核对表单；保存后入账 |
| 剪贴板 / 手动粘贴文本 | 与快捷指令走同一入口：高置信度自动入账，否则进入待确认 |

> 「待确认」账单只有确认后才会进入账本、明细和统计；确认时可修改金额、商户、分类、日期、支付方式和收支类型。修正后只要关键词有效，就会生成或更新关键词规则（优先使用原始 OCR 中出现的商户名作为关键词，映射到最终商户、分类、类型和支付方式）；下次本地解析命中规则时，选择对应商户/分类/支付方式，但不会把低置信度金额的置信度“洗白”。

### 疑似重复怎么判断

实现位于 [src/lib/duplicates.ts](src/lib/duplicates.ts)。判断优先使用硬证据，再使用结构化相似度；**不会仅凭“金额相同”或“来源相同”就认定为重复**。

1. 从 OCR 文本提取订单号（订单号、交易单号、商户单号等），写入识别元数据，不参与金额计算。
2. 与**全部已入账交易**比较订单号；与 **24 小时内已入账交易**做文本/字段相似比较；与所有尚未处理的待确认账单比较：
   - **双方都有订单号且相同**：确定为同一笔，直接跳过；
   - **双方都有订单号且不同**：确定为两笔，即使金额、商户、时间、来源全都相同；
   - 只有一方有订单号：不能直接判两笔，继续比较金额、商户、时间、来源等字段；
   - **没有订单号、OCR 文本完全一致**：进入疑似重复待确认；
   - **没有订单号、OCR 文本不同但金额、收支类型相同，且支付日期/时间、商户、支付方式没有冲突**：高度相似时进入疑似重复待确认；
   - 已知的金额、支付时间、商户或支付方式不同：视为两笔，不打扰用户。
3. 同一次 OCR 结果先与未处理的待确认比较：已有相同/相似待确认时直接提示先处理，不重复堆卡片。
4. `金额 + 类型` 是相似比较的前提；两个字段任一冲突（如时间不同、商户不同、来源不同）就判为两笔。没有时间时，必须商户与支付方式都相同且日期相同才提示疑似重复。
5. 疑似重复卡片保留第一次已入账记录不变；“确实是两笔，入账”会新增一笔并标记 `duplicateConfirmed`，“忽略重复”只移除本次待确认卡片。两种选择都不会静默修改已有账目。

> 局限：仅凭 OCR 文本无法做到绝对的身份确认。如果两笔真实交易连订单号都没有、金额/商户/支付方式相同、支付时间还精确到同一分钟，或者同一笔交易的 OCR 文本变化很大，仍可能出现“疑似重复”提示；此时由用户在待确认里做最终判断。订单号相同/不同的硬判断不受时间窗口限制；文本或字段相似度只回看 24 小时。

## 存储、迁移与备份

- 数据库：IndexedDB `aruan-jizhang`，Object Store：`transactions`、`pending`、`keywordRules`、`settings`、`importClaims`。
- 旧版 localStorage（键 `shizhang.ledger.v1`）在应用启动时自动读入，按记录 id 与 IndexedDB 合并；**只有 IndexedDB 事务成功后才删除旧键**，失败则原样保留以便下次重试。
- 旧的 localStorage 数据不会在迁移成功后继续保留；如果清除浏览器数据，需要从之前的 JSON 备份恢复。
- IndexedDB 不可用时（例如受限隐私模式）应用会退回显示旧 localStorage 账本并提示立即导出 JSON；本地数据库不可用期间的新增保存会失败并给出提示，不会假装成功。
- 完整 JSON 备份包含 `transactions / pending / rules / ai`（`ai` 仅 Base URL、Model、Timeout）；`version` 仍为 1，新字段均为可选，旧备份只含 `transactions` 也能导入。
- 导出 CSV 只包含已入账账目，新增来源标签「快捷指令/文本」；待确认不入 CSV。

## 已知限制

- 交付的是 PWA 网站包，不是 `.apk` / `.ipa`；iOS 安装需要 Safari「添加到主屏幕」，安卓用 Chrome「安装应用」。
- **iOS 相册照片数不变** 依赖于快捷指令中没有「存储到相簿」动作；电脑端端到端测试无法替代 iPhone 真机相册核对，详见 [真机验收清单](docs/IOS-SHORTCUTS.md#七iphone-真机验收清单)。应用本身不保存图片、不请求相册权限。
- 快捷指令的「打开 URL」在 iOS 上通常会进入 Safari；与主屏 PWA 的存储可能隔离。用剪贴板备用入口或 JSON 备份迁移。
- 疑似重复判断依赖 OCR 能提取到的信息：没有订单号、两笔交易金额/商户/支付方式完全相同且支付时间也在同一分钟时，会先进入疑似重复待确认，不会自动记第二笔；同一笔交易的 OCR 文本变化较大时，也可能被作为疑似重复提示。最终由你在待确认里确认。已入账交易的比较窗口为 24 小时。
- URL 有长度限制；文本超过 12000 字会提示改用剪贴板，不会截断后入账。
- 本地规则是基于版式的启发式，不是通用 NLP；未知版式需要待确认或 AI。OCR 对清晰、字号大的截图效果最好；模糊、倾斜、艺术字、复杂小票可能需要手动修正。
- 自动分类主要依赖商户/商品关键词；冷门商户会落入「其他」，可在待确认里修正并沉淀规则。
- AI 兜底依赖用户自己的 OpenAI 兼容服务：接口需支持 `response_format: json_object` 与浏览器跨域（CORS），模型是否严格遵循 JSON 结构由服务决定；返回格式错误会被拒绝并保留规则结果。超时默认 18 秒，可在 5~60 秒调整。
- 目前只支持人民币（CNY），不支持多币种、预算、周期账、账户转账或银行自动同步。
- 录音 / 语音输入不在本应用范围内（这是纯记账应用）。

## 本地开发

环境：Node.js 24+、npm。开发不需要 Python 或 Android SDK；仓库已经提交了生成好的 PWA 图标和 OCR 资源。

```bash
npm install
npm run dev        # http://localhost:5173
npm run prepare:ocr  # 仅当 public/tesseract 资源缺失时需要重新生成
npm run build      # 类型检查 + 生产构建（dist/）
npm run preview    # 预览 dist/，http://localhost:4173
```

说明：在受限 Windows 沙箱里 npm 生命周期脚本可能无法启动，可用 `npm install --ignore-scripts`；生产脚本 `npm run build` 仍然可以运行。普通本机环境直接 `npm install` 即可。

### 测试

```bash
npm test
```

- **133 个单元测试**（Vitest，9 个文件）：旧解析器兼容、本地规则/排除词/锚点/算术/字段优先级/关键词规则（`receiptParser.test.ts`）、疑似重复判断（`duplicates.test.ts`）、AI 请求/严格校验/兜底合并与防覆盖（`ai.test.ts`）、hash 编码与去重指纹（`quickAdd.test.ts`）、IndexedDB/备份扩展规范化（`storage.test.ts`）、分类、统计、CSV、导出。
- **端到端测试**（需要先 `npm run build`，并让 `npm run preview -- --port 4173` 运行）：
  - `node scripts/e2e.mjs`：手动支出/收入、明细搜索筛选编辑、真实 OCR 上传合成微信截图、统计、CSV/JSON 导出、JSON 导入、PWA / Service Worker、离线刷新、深色模式。
  - `node scripts/e2e-quick.mjs`：快捷指令 hash 自动入账、微信 `24/1/6` 与支付宝 `30/6/24` 用例、重复 URL 进入疑似重复待确认、展示首次记录、忽略重复不新增账目、确认“确实是两笔”才新增第二笔、同金额同来源但付款时间/订单号不同直接算两笔、疑似重复未处理时不重复堆卡片、非标准页待确认、待确认修改与关键词规则、AI 设置、低置信度 AI 兜底（Playwright 本地拦截，不访问外网）、AI 超时、断网规则识别/待确认、空文本、超长文本、剪贴板与手动粘贴、JSON 备份不含 Key。
  - 两个脚本默认使用 Windows 上的 Edge（`channel: 'msedge'`），macOS / Linux 请按环境修改浏览器渠道；在受限沙箱里启动浏览器可能需要更高权限。
- 本次交付的验证结果：单元测试 **133/133 通过**；`scripts/e2e.mjs` 与 `scripts/e2e-quick.mjs` 均通过（报告写入 `tests/output/`，被 `.gitignore` 忽略）。E2E 生成的界面截图位于 `docs/screenshots/`。

## 技术栈与目录

- React 19 + TypeScript 7 + Vite 8
- Tesseract.js 7（本地 WASM OCR）+ `tesseract.js-core`
- `idb` 7（IndexedDB 封装）
- vite-plugin-pwa / Workbox（Manifest、Service Worker、运行时缓存 OCR 资源）
- lucide-react 图标、原生 CSS（无 UI 框架）
- Vitest 单元测试、Playwright 浏览器 E2E

```text
├─ public/
│  ├─ icons/                  PWA 图标（192 / 512 / maskable / Apple Touch）
│  ├─ tesseract/              OCR worker、WASM core、chi_sim + eng 模型
│  └─ favicon.svg
├─ scripts/
│  ├─ copy-tesseract-assets.mjs   准备本地 OCR 资源
│  ├─ generate_icons.py           生成 PWA 图标（已提交 PNG，一般不需要跑）
│  ├─ generate_sample_screenshot.py 生成合成测试截图
│  ├─ e2e.mjs                     原有 OCR / 账本回归端到端
│  └─ e2e-quick.mjs               快捷指令 / AI / 待确认 / 离线端到端
├─ src/
│  ├─ components/            BottomNav、TransactionForm 等
│  ├─ data/                  分类、品牌词表
│  ├─ lib/
│  │  ├─ receiptParser.ts    本地规则：行号、金额候选、角色、评分、算术、字段
│  │  ├─ ai.ts               OpenAI 兼容请求、Prompt、严格 JSON 校验
│  │  ├─ recognize.ts        规则+AI 触发与二次合并、防覆盖
│  │  ├─ quickAdd.ts         #add?text 解析、长度限制、文本指纹
│  │  ├─ duplicates.ts       订单号硬判断 + 结构化疑似重复比较
│  │  ├─ rules.ts            待确认修正 → 关键词规则
│  │  ├─ db.ts               IndexedDB、迁移、去重占位
│  │  ├─ storage.ts          规范化、旧备份兼容、新备份字段
│  │  ├─ parser.ts           原有 OCR 启发式（兼容旧测试与共享工具）
│  │  ├─ ocr.ts / image.ts   本机图片 OCR 与预处理
│  │  └─ csv.ts / stats.ts / money.ts / date.ts / categorize.ts
│  ├─ pages/                 首页 / 明细 / 识图 / 统计 / 我的 / 待确认
│  ├─ store/                 LedgerContext：账本 + 待确认 + 规则 + AI 设置
│  └─ App.tsx / main.tsx / index.css / types.ts
├─ tests/                    单元测试、OCR 测试截图、输出报告
├─ docs/
│  ├─ IOS-SHORTCUTS.md       iPhone 快捷指令配置与真机验收
│  ├─ MAOZIYUN-DEPLOY.md     帽子云部署说明
│  ├─ RESEARCH.md            同类项目调研
│  └─ screenshots/           页面与深色模式截图
└─ .github/workflows/deploy.yml  GitHub Pages 部署工作流
```

## 参考与调研

写这个项目前调研了几个 GitHub 上的同类开源项目，功能借鉴与差异详见 [docs/RESEARCH.md](docs/RESEARCH.md)：

- [mayswind/ezbookkeeping](https://github.com/mayswind/ezbookkeeping)（6,300+ stars，MIT）：自托管个人财务、PWA 手机端、收据图识别、强大的导入导出。
- [jamesqquick/quickspense](https://github.com/jamesqquick/quickspense)：AI 小票识别 + 人工核对状态流 + CSV 导出。
- [seriaati/keni](https://github.com/seriaati/keni)：图片 / PDF / 语音等多输入的交易提取与分类。
- [letehaha/moneymatter](https://github.com/letehaha/moneymatter)：iOS 小票扫描并根据历史消费习惯推荐账户、商户和分类。
- [emanuelegaliano/Receipt](https://github.com/emanuelegaliano/Receipt)：Flutter + 端侧 RapidOCR 的安卓收据扫描器。

这个项目**没有复制它们的代码**；它最初是一个本地优先的轻量 MVP，现在在此基础上加入了可选的自带 Key AI 兜底和 iOS 快捷指令纯文本链路，仍不依赖任何后端或账号系统。

## 后续可以做

- 用 Capacitor 包装成原生壳，接入 Android / iOS 分享面板，并绕开 Safari 与主屏 PWA 的存储隔离。
- 原生端快捷指令入口（如 App Intent），让快捷指令直接打开主屏应用的文本入口，而不经过 Safari 或剪贴板。
- 自定义分类与关键词、预算、周期记账、账户与转账、多币种、多设备同步。
- 原生端加密存储与生物识别锁；为 API Key 增加系统钥匙串存储。

## License

[MIT](LICENSE)
