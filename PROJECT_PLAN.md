# AIDOKE 爱杜可官网｜开发与验收方案

目标仓库 [2975722324-sys/onetwo](https://github.com/2975722324-sys/onetwo) 根目录。规划基线为 AIDOKE-V8.zip，未核对远端版本。GPT 负责方案、双语内容审核、代码与视觉验收。WorkBuddy 负责实现、测试、提交和返工。合并与上线由项目负责人决定。

## 01 开工检查

1. 读取仓库约定、默认分支、当前提交、工作树和现有构建脚本。若已有新版，先列出与 V8 的差异，保留新增内容及本地未提交文件。已有同名计划先对比，禁止整库覆盖。
2. 以 V8 的 site.js、style.css、七个 HTML 和原始照片为参考。若项目为空，在本地从授权的 V8 包读取资源，缺失时列清单，先做不依赖素材的工作。禁止从其他品牌借罐图、配方、检测数字和二维码。
3. 先保存首页中英文桌面和移动基准截图。首页默认构图及既有文案保留，先解决导航、响应式和可用性。提案中新增标题仅在原文缺失时采用。品牌介绍全文按原顺序保留，附录仅供查找。
4. 仅部署静态站点文件。计划、报告原件、开发截图、密钥、源压缩包均不进入发布目录。

## 02 技术与文件

- 延续多页 HTML5、原生 CSS、普通 defer JavaScript 和 WebP。静态站可直接打开，也可部署到 /onetwo/ 子路径。保留现有 style.css 单数文件名。沿用现有框架的仓库先报告迁移成本，避免为本次改动引入第二套构建。
- 七页共享少量布局，CSS 自定义属性与 BEM 足够表达设计。暂不引入 Tailwind、React 或 CDN，避免运行时依赖及大规模类名变更。图文直接写入 HTML，JS 做增强，首屏避免等待整个 site.js 渲染。
- 源码按页面拆分时建议 styles/base.css、styles/home.css 等由 style.css 汇入，scripts/menu.js、scripts/recipes.js 等通过 defer 按需加载。原有 site.js 与新脚本不得重复绑定。保留原图路径，所有内部资源用相对地址，不依赖 fetch 读取本地 JSON。
- 默认英文，中文沿用 ?lang=zh，中文文档语言 zh-CN。切换保留当前路径、筛选条件和锚点，站内链接传递语言，店铺 URL 不追加语言。默认 HTML 含英文正文，中文字符串用静态映射或预生成页面。禁用脚本时英文正文和真实链接可用。每页 title 为本地化页名 | AIDOKE，description 取该页首段。域名确认后再添加 canonical。

## 03 视觉、类名与交互

轻盈的日常运动与早餐摄影，女性为主要出镜者，保留家庭及不同生活场景。首页第一帧不用草地。用真实罐身、粉质和食物细节表达纯净感，避免医疗实验室、浓重滤镜、满屏浮卡、统一大圆角和重复照片。优先继承 V8 颜色，下列为缺失时的候选值，非官方色。

|变量|建议|用途|
|---|---|---|
|--paper / --ink|#FFFCF8 / #272633|背景及正文|
|--tint / --accent|#F9EDF0 / #863C58|食谱浅底与重点链接|
|--wrap|1200px|主容器最大宽度|
|--gutter|clamp(20px,5vw,80px)|左右留白|
|--section-gap|clamp(56px,8vw,112px)|章节间距|

- 使用系统无衬线、苹方、微软雅黑。H1 为 clamp(34px,5vw,72px)，H2 为 26–44px，正文 16–18px、行高 1.65。标题按语义换行，英文长词允许换行。正文对比度目标 4.5:1。
- .l-wrap、.l-split 控制布局，.c-nav__link、.c-button--primary 为共享组件，.p-product__gallery 限页面，.u-sr-only 用于读屏。行为用 data-action，状态用 aria-expanded、aria-pressed、hidden。禁止用文字、nth-child 或样式类定位业务数据。
- 1024px 起双栏 5:7，768–1023px 根据内容折行，低于 768px 单栏。菜单放不下即收起。触控区至少 44px，焦点清晰。移动菜单 Esc 关闭并归还焦点。图片渐显 220ms、位移不超过 12px，减少动态偏好下取消；脚本失效时内容仍可见。
- 包装图 contain，生活照 cover 并逐张校准焦点。声明像素宽高，首屏主图优先，其余延迟加载。保留商标、罐盖、罐身比例及颜色。建议首屏图片总量不超过 600KB，超出时说明画质取舍。

## 04 页面合同

公共外壳与下文各 main 组合。示例给出语义结构，生成时填入实际图片、可见文字、完整链接与无障碍名称。每页仅一个 h1。导航依次为首页、产品介绍、日常营养、蛋白食谱、关于我们、产地与品质、购买渠道。页脚服务与联系仅保留已确认服务入口，不新增联系方式。

```html
<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Home | AIDOKE</title><link rel="stylesheet" href="./style.css">
<script defer src="./site.js"></script></head>
<body data-page="index">
<a class="u-skip" href="#main">Skip to content</a>
<header class="c-header"><a href="./index.html"><img src="./logo.webp" alt="AIDOKE"></a>
<button aria-controls="nav" aria-expanded="false" data-action="menu">Menu</button>
<nav id="nav" class="c-nav" aria-label="Main"></nav><a href="?lang=zh" lang="zh-CN">中文</a></header>
<!-- Replace this comment with the page main -->
<footer class="c-footer"><a href="./shop.html">Where to Buy</a></footer>
</body></html>
```

### 首页 · index.html

Pure nutrition. Just protein. / 纯净营养·只留蛋白

首屏保留产品主视觉和了解产品按钮，进入 product.html。依次展示单一配料、好冲泡、新西兰原产，再展示早餐与运动搭配。蛋白创意厨房放在正文底部，链接 recipes.html。轮播支持手动切换与暂停，隐藏页停止播放。

```html
<main id="main" class="p-index">
  <h1>Pure nutrition. Just protein.</h1>
  <section id="hero" class="p-index__hero"><a href="./product.html">Explore the product</a></section>
  <section id="benefits" class="p-index__benefits"><!-- localized copy and media --></section>
  <section id="product" class="p-index__product"><!-- localized copy and media --></section>
  <section id="daily" class="p-index__daily"><!-- localized copy and media --></section>
  <section id="kitchen" class="p-index__kitchen"><!-- localized copy and media --></section>
</main>
```

### 产品介绍 · product.html

AIDOKE Whey Protein Isolate Powder / 爱杜可分离乳清蛋白粉

主图旁列品名和购买渠道。缩略图按钮切换真实角度并更新替代文字。配料与蛋白质含量分开显示。营养表使用 caption 和行列标题，切换每100克与每份时同步单位。冲泡方式采用静态步骤，不恢复模拟冲泡游戏。保存说明沿用标签。

```html
<main id="main" class="p-product">
  <h1>AIDOKE Whey Protein Isolate Powder</h1>
  <section id="gallery" class="p-product__gallery"><figure></figure></section>
  <section id="ingredient" class="p-product__ingredient"><!-- localized copy and media --></section>
  <section id="nutrition" class="p-product__nutrition"><table><caption>Nutrition information</caption><tbody></tbody></table></section>
  <section id="mixing" class="p-product__mixing"><ol></ol></section>
  <section id="storage" class="p-product__storage"><!-- localized copy and media --></section>
</main>
```

### 日常营养 · lifestyle.html

Daily Nutrition / 日常营养

早餐、运动、家庭餐桌分别配不同照片。晨间用燕麦杯导向食谱，运动场景导向冲泡步骤。营养指南合并至本页 #guide，以 details 展示配料、量勺与过敏原问答。清理不存在的 guide.html 内链。

```html
<main id="main" class="p-lifestyle">
  <h1>Daily Nutrition</h1>
  <section id="morning" class="p-lifestyle__morning"><!-- localized copy and media --></section>
  <section id="movement" class="p-lifestyle__movement"><!-- localized copy and media --></section>
  <section id="family" class="p-lifestyle__family"><!-- localized copy and media --></section>
  <section id="guide" class="p-lifestyle__guide"><details><summary>What is whey isolate?</summary></details></section>
</main>
```

### 蛋白食谱 · recipes.html

One ingredient, many ways. / 一种配料，多种搭配。

全部、早餐、饮品、加餐四类按钮，默认全部。保留香蕉燕麦杯、冰拿铁蛋白饮、莓果酸奶碗、芒果奶昔。每道列明用时、一人份用料、顺序步骤与致敏原。筛选更新结果数，详情关闭后回到原卡。无脚本时全部食谱可展开。

```html
<main id="main" class="p-recipes">
  <h1>One ingredient, many ways.</h1>
  <section id="filters" class="p-recipes__filters"><button aria-pressed="true" data-action="all">All</button></section>
  <section id="dishes" class="p-recipes__dishes"><ul class="c-recipes"></ul></section>
  <section id="method" class="p-recipes__method"><!-- localized copy and media --></section>
</main>
```

### 关于我们 · about.html

Our approach to everyday nutrition / 我们眼中的日常营养

品牌理念优先，完整移植 V8 中英文长文，逐段核对。用早餐与户外摄影分隔长文，末尾链接产地与品质。不得杜撰成立年份、团队履历、工厂或背书。

```html
<main id="main" class="p-about">
  <h1>Our approach to everyday nutrition</h1>
  <section id="story" class="p-about__story"><!-- localized copy and media --></section>
  <section id="values" class="p-about__values"><!-- localized copy and media --></section>
  <section id="everyday" class="p-about__everyday"><!-- localized copy and media --></section>
</main>
```

### 产地与品质 · origin.html

From New Zealand / 从新西兰出发

使用 hills.webp 或 pasture.webp 标明牧场风光示意。说明生产与灌装地，展示如何查看罐底批次及日期。不得把示意图描述成自有牧场，不展示报告编号、生产商和检测时间。

```html
<main id="main" class="p-origin">
  <h1>From New Zealand</h1>
  <section id="landscape" class="p-origin__landscape"><!-- localized copy and media --></section>
  <section id="sourcing" class="p-origin__sourcing"><!-- localized copy and media --></section>
  <section id="batch" class="p-origin__batch"><!-- localized copy and media --></section>
</main>
```

### 购买渠道 · shop.html

Where to Buy / 购买渠道

天猫为真实外链，另开窗口时附 noopener noreferrer。抖音使用 douyin.webp，鼠标悬停或键盘聚焦可预览，点击打开可保存大图，Esc 或关闭按钮退出并回焦。不得重绘二维码。

```html
<main id="main" class="p-shop">
  <h1>Where to Buy</h1>
  <section id="tmall" class="p-shop__tmall"><!-- localized copy and media --></section>
  <section id="douyin" class="p-shop__douyin"><button data-action="qr">Douyin</button><dialog><img src="./douyin.webp" alt="AIDOKE Douyin QR code"></dialog></section>
</main>
```

## 05 数据与资源核对

V8 文案中每 100 g 粉含 92 g 蛋白质，一平勺约 5 g。比例 0.92 仅用于该版本。计算使用粉重乘比例，最后保留一位小数。5、10、15 g 对应约 4.6、9.2、13.8 g。食谱中的数字仅计粉末贡献。单一配料不能写成蛋白质纯度 100%。上线前与爱杜可当前包装复核，若有冲突暂停对应数据发布，其他开发继续。不得添加疗效、绝对承诺或未经核实的认证。

V8 中天猫链接含损坏的 shopSearchKeyword 参数。建议使用下列用户提供链接，保留商品 ID，发布前用手机和桌面核对落地店铺。抖音另行扫码确认账号。

https://aiduke.tmall.com/?ali_refid=a3_430582_1006:2720440707:H:fVMKTqt2mJh8Ra4XPhG6iQ%3D%3D:96a241e148a48b0919a09b55dd276da3&ali_trackid=318_96a241e148a48b0919a09b55dd276da3&spm=a21n57.1.hoverItem.1&topIds=1025263929027

V8 原图索引（按实际画面选择）

breakfast.webp, DSC09414.webp, powder.webp, DSC09408.webp, family.webp, life0.webp, molecule.webp, DSC09453.webp, logo.webp, douyin.webp, life2.webp, hills.webp, life1.webp, DSC09404.webp, DSC09407.webp, DSC09451.webp, life3.webp, pasture.webp, wave.webp, dish0.webp, DSC09401.webp, DSC09416.webp, milk.webp, DSC09410.webp, bowl.webp, run.webp, dish2.webp, dish3.webp, dish1.webp

## 06 分工、审查与回滚

|任务|分支|可修改范围|验收重点|
|---|---|---|---|
|P1|feat/aidoke-home|公共外壳、首页、基础样式和导航|首屏对照、双语、菜单和所有入口|
|P2|feat/aidoke-product|产品、产地及各自样式|图集、表格、单位、批次说明|
|P3|feat/aidoke-daily|日常营养与食谱及其脚本|筛选、制作步骤、锚点、过敏原|
|P4|feat/aidoke-brand|关于与购买页|全文逐段比对、天猫、抖音|
|P5|test/aidoke-release|测试与部署文档|全站回归、离线包和子目录部署|

P1 先确定共享接口，合并后 P2–P4 可分别开分支并行。仅 P1 维护共享文件，其他任务需要变更共享接口时单独列出。空仓库先导入经授权的 V8 基线，未就绪的链接不得以空地址冒充完成。按任务提交，禁止直接推默认分支、强推、自动合并、部署或修改权限。

### 给编码 AI 的首条指令

> 读取根目录 PROJECT_PLAN.md 和仓库约定。只做 P1。报告基线提交、V8 差异和缺失素材后继续可做部分。保留现有首页视觉及所有其他页面。创建独立分支，完成后自测并创建草稿 PR。给出链接、提交 SHA、改动文件、测试结果和中英文桌面及手机对照截图。没有执行的测试写明未测。不要修改方案或发布。

### 验收清单

- 运行本地静态服务，例如 python -m http.server 8080。分别测试站点根路径、父目录下 /onetwo/ 和直接打开 index.html。检查控制台、网络请求、大小写、空链接、缺失资源。
- 320、390、768、1024、1440px 逐页检查两种语言。无横向溢出，罐盖完整，文字不盖商标，键盘可访问，200% 缩放仍能操作。检查 Safari 与 Chromium，缺少的设备如实列出。
- 中文首页 → 产品 → 冲泡 → 食谱筛选 → 详情 → 返回 → 购买。切换英文后重复。检查刷新、后退、二维码关闭、菜单焦点、减少动画、慢网首屏。
- PR 提供基线与当前 SHA、变更摘要、测试命令、失败项、截图和仍需人工验证项。不贴整仓代码或二进制 Diff。截图放在有权访问的 PR 附件。
- GPT 审核指令：只读本次差异、关联上下文和截图。按阻断、重要、建议排序，每条写文件与行号、复现、影响、最小修改和复测条件。未见截图不判断视觉通过。输出可直接交编码 AI 的修复清单，禁止代写实现。
- 编码 AI 在原分支逐项修复，返回问题编号与新 SHA。复审只核新增差异及受影响路径。若合并后回归，通过 revert 对应合并提交开回滚 PR，保留历史。负责人确认后再部署。

## 07 WorkBuddy 接入与首次任务

1. 从 https://www.workbuddy.cn/ 获取桌面版并登录。ChatGPT 的 GitHub 授权不会自动转给本地客户端。配置入口见 [WorkBuddy MCP 指南](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/MCP-Guide)。
2. 在插件 → MCP 服务器 → 配置 MCP 中检查 GitHub 服务。若版本支持远程 HTTP 与 OAuth，可使用 [GitHub 官方服务](https://github.com/github/github-mcp-server) https://api.githubcopilot.com/mcp/ 并在授权页选择目标仓库。若不支持，请使用本机登录的 GitHub CLI 配合 Git，不必阻塞本地开发。禁止把令牌放进仓库、提示词或截图。
3. 首次只读测试：确认 2975722324-sys/onetwo、默认分支 main、根目录 PROJECT_PLAN.md 的标题，检查 index.html、site.js、style.css 和 logo.webp 是否存在。不要打印密钥或私有配置。
4. 若缺 V8 基线，从工作目录旁的 AIDOKE-V8.zip 读取，在独立分支 chore/aidoke-v8 上只导入静态网站文件，不提交压缩包，不覆盖方案。先检查文件列表、外链及敏感信息，运行基准测试，发起独立草稿 PR。基线合并后再做 P1，避免混淆原有代码和新改动。
5. 将 PR 链接交给 GPT 只读审核。WorkBuddy 依照审核清单在原分支修订。未配置自动化时由用户启动每轮任务。

## 附录｜V8 中英文文案对照

按源文件出现顺序摘录静态双语字段，动态拼接、数组及完整段落仍以 V8 源文件为准。旧导航词仅用于核对，执行第 04 节的合并规则。以下为历史版本内容，产品数据依第 05 节核验。

|序号|English|简体中文|
|---|---|---|
| 1 | en | zh |
| 2 | Daily Nutrition | 日常营养 |
| 3 | Menu | 菜单 |
| 4 | Close | 关闭 |
| 5 | Banana oat cup | 香蕉燕麦杯 |
| 6 | 40 g instant oats, 120 ml milk, ½ banana, a pinch of cinnamon, 15 g AIDOKE | 即食燕麦 40 克、牛奶 120 毫升、半根香蕉、少许肉桂粉、爱杜可 15 克 |
| 7 | Iced protein latte | 冰拿铁蛋白饮 |
| 8 | 150 ml cold milk, 30 ml chilled espresso, ice, 15 g AIDOKE | 冷牛奶 150 毫升、冷却的浓缩咖啡 30 毫升、冰块、爱杜可 15 克 |
| 9 | Berry yogurt bowl | 莓果酸奶碗 |
| 10 | 150 g plain yogurt, 60 g berries, 10 g flaked almonds, 15 g AIDOKE | 原味酸奶 150 克、混合莓果 60 克、杏仁片 10 克、爱杜可 15 克 |
| 11 | Mango smoothie | 芒果奶昔 |
| 12 | 120 g mango, 150 ml cold milk, 15 g AIDOKE Whey Protein Isolate Powder | 芒果果肉 120 克、冷牛奶 150 毫升、爱杜可分离乳清蛋白粉 15 克 |
| 13 | min | 分钟 |
| 14 | AIDOKE Whey Protein Isolate | 爱杜可分离乳清蛋白粉 |
| 15 | Pure nutrition starts with a simple choice. | 尊重营养的本质 |
| 16 | Pure nutrition. | 纯净营养· |
| 17 | Just protein. | 只留蛋白 |
| 18 | AIDOKE Whey Protein Isolate Powder. One ingredient, easy to mix. | 爱杜可分离乳清蛋白粉，一种配料，日常好冲泡。 |
| 19 | Explore product | 了解产品 |
| 20 | One ingredient. | 一种配料 |
| 21 | Your way. | 随心搭配 |
| 22 | Discover our New Zealand whey protein isolate. | 了解新西兰原装进口的分离乳清蛋白粉。 |
| 23 | Out in the | 走到户外 |
| 24 | fresh air. | 自在出发 |
| 25 | Simple ideas for the moments between adventures. | 从晨跑到早餐，按自己的节奏出发。 |
| 26 | Explore lifestyle | 探索活力日常 |
| 27 | Made in New Zealand | 新西兰制造 |
| 28 | How to mix | 查看冲泡方法 |
| 29 | One ingredient | 单一配料 |
| 30 | High in protein | 高蛋白 |
| 31 | Easy to mix | 好冲泡 |
| 32 | New Zealand origin | 新西兰原产 |
| 33 | New Zealand | 新西兰制造 |
| 34 | Tmall | 天猫 |
| 35 | Visit store | 进入店铺 |
| 36 | Douyin | 抖音 |
| 37 | Show QR code | 查看二维码 |
| 38 | Our product | 产品介绍 |
| 39 | One ingredient leaves the flavour up to you. Shake with water or stir into your usual breakfast. | 配料表里只有分离乳清蛋白粉。加水摇匀，或拌进熟悉的早餐，口味由自己决定。 |
| 40 | Protein per 5 g | 每 5 克含蛋白质 |
| 41 | Net weight | 每罐净含量 |
| 42 | See nutrition details | 查看营养成分 |
| 43 | The ingredient list | 纯净配方 |
| 44 | One ingredient. | 配料表，只有一行。 |
| 45 | Whey protein isolate powder. That’s the whole list. The sweetness of a banana or the bitterness of coffee is yours to add. | 分离乳清蛋白粉。至于香蕉的清甜、咖啡的微苦，都留给你自己搭配。 |
| 46 | Read the label | 读懂配料表 |
| 47 | Water first. Powder next. | 先加水，再加粉。 |
| 48 | For one serving, add three level scoops (about 15 g) to water. Close the lid and shake until dissolved. | 一杯温水，加入 3 平勺粉（约 15 克），拧紧杯盖，摇至充分溶解。 |
| 49 | Water | 用水量 |
| 50 | Water temperature | 水温 |
| 51 | See all three steps | 查看冲泡三步骤 |
| 52 | Prepared drink | 冲泡成品 |
| 53 | A rhythm of your own | 日常，自有节奏 |
| 54 | Breakfast together | 一起吃早餐 |
| 55 | A coffee break | 午后咖啡 |
| 56 | Back from the trail | 户外归来 |
| 57 | Illustration | 概念示意 |
| 58 | Protein by the scoop | 一勺里，有多少蛋白质？ |
| 59 | Made and packed in New Zealand | 新西兰生产，原装灌装 |
| 60 | Find the country of origin on the label and the batch code on the base of the tin. | 原产国看罐身标签，批次与保质期看罐底喷码。 |
| 61 | Explore the origin | 了解产地 |
| 62 | Sample testing | 样品检测 |
| 63 | What was tested? | 糖类与过敏原，检测了什么？ |
| 64 | Read the results for five sugars and selected allergens, and what “not detected” means. Contains milk. | 查看五种糖类和部分过敏原的送检结果，了解“未检出”的含义。本品含奶制品。 |
| 65 | Read the findings | 查看检测说明 |
| 66 | Small gestures, every day. | 关爱，藏在生活细节里。 |
| 67 | Remembering how your parents like breakfast. Making time for your own. These small acts shape the way we think about nutrition. | 记得父母爱吃的早餐，也给忙碌的自己留一份。爱杜可对营养的理解，就从这些小事开始。 |
| 68 | Recipes | 食谱灵感 |
| 69 | The protein kitchen | 蛋白创意厨房 |
| 70 | Start with oats and fruit, or try a chilled latte. Browse breakfasts, drinks and snacks. | 从一杯香蕉燕麦到一碗莓果酸奶，看看分离乳清蛋白粉还能怎么搭配。 |
| 71 | View all recipes | 查看全部食谱 |
| 72 | One serving is about 3 level scoops. Approximate values calculated from the label for powder only. | 每份约 3 平勺。按产品标签折算，数值为约值，仅计粉末。 |
| 73 | Values from the product label. | 数据来自产品标签。 |
| 74 | 5 g ≈ 1 level scoop. Values are calculated from the label for powder only. | 5 克约为 1 平勺。以上数值按产品标签折算，仅计粉末。 |
| 75 | Enlarge photo | 放大照片 |
| 76 | Ingredients: 100% whey protein isolate powder. Contains milk. | 配料表：分离乳清蛋白粉 100%。本品含奶制品。 |
| 77 | Easy to mix · Water first, then powder | 好冲泡 · 先加水，再加粉 |
| 78 | Per 5 g | 每 5 克 |
| 79 | Per 15 g | 每份 15 克 |
| 80 | Per 100 g | 每 100 克 |
| 81 | Mixing guide | 冲泡指南 |
| 82 | Easy to mix in three steps | 简单三步，好冲泡 |
| 83 | Pour in 150–300 ml of water at or below 40°C. | 先倒入 150–300 毫升温水，水温不超过 40℃。 |
| 84 | Add 2–3 level scoops (about 10–15 g) of powder. | 加入 2–3 平勺蛋白粉（约 10–15 克）。 |
| 85 | Close the lid and shake until dissolved. Enjoy promptly. | 拧紧杯盖，摇至充分溶解，冲好后尽快饮用。 |
| 86 | Try a recipe | 试试更多搭配 |
| 87 | After opening | 开罐后 |
| 88 | Storing your tin | 妥善保存每一罐 |
| 89 | Seal the lid after each use. Store in a cool, dry place, ideally below 25°C. Refrigeration is not recommended. Finish within four weeks of opening and before the date on the base. | 每次取用后盖紧罐盖，置于阴凉干燥处，低于 25℃ 更佳。建议不要放入冰箱冷藏。开封后 4 周内且在罐底所示保质期内食用完毕。 |
| 90 | Five sugars | 五种糖类 |
| 91 | Glucose, fructose, sucrose, lactose and maltose were not detected in the submitted sample. The limit of quantification was 0.050 g per 100 g for each sugar. | 送检样品中，葡萄糖、果糖、蔗糖、乳糖和麦芽糖均未检出。各项定量限均为 0.050 克/100 克。 |
| 92 | Selected allergens | 部分过敏原 |
| 93 | The submitted sample tested negative for the gluten, egg, peanut and soy allergens tested. This product contains milk. | 送检样品中，麸质、蛋类、花生和大豆致敏原均未检出。本品含奶制品。 |
| 94 | Inside the tin | 配料与营养 |
| 95 | One ingredient. A closer look. | 一种配料，细看每一份营养 |
| 96 | Protein per 100 g of powder. | 每 100 克粉末含蛋白质 92.0 克。 |
| 97 | Low in fat | 低脂肪 |
| 98 | Fat per 100 g of powder. | 每 100 克粉末含脂肪 0.9 克。 |
| 99 | Protein per serving | 每份蛋白质 |
| 100 | About 13.8 g of protein in a 15 g serving, before adding other ingredients. | 按包装每份 15 克折算，约含蛋白质 13.8 克，不含其他食材。 |
| 101 | Source: AIDOKE ingredient list and nutrition panel. The 100% on the ingredient list refers to whey protein isolate powder as the sole ingredient. | 数据来自爱杜可产品配料表和营养成分表。配料表中的 100% 表示唯一配料为分离乳清蛋白粉，蛋白质含量请看营养成分表。 |
| 102 | Sample testing | 送检项目 |
| 103 | What did the lab find? | 从糖类到过敏原 |
| 104 | These results apply only to the samples tested. “Not detected” does not mean zero or guarantee the absence of allergens. | 以下结果仅适用于相应送检样品。“未检出”不等于含量为零，也不能排除过敏风险。 |
| 105 | Contains milk. | 致敏原提示：本品含奶制品。 |
| 106 | Source: SGS-CSTC Standards Technical Services (Qingdao) Co., Ltd., AIDOKE Whey Protein Isolate Powder sugar and allergen test reports. | 来源：通标标准技术服务（青岛）有限公司出具的爱杜可分离乳清蛋白粉糖类及过敏原检测报告。 |
| 107 | A place at the table | 为彼此留一段早晨 |
| 108 | One person is heading out early. Another likes to linger. Even ten minutes together at the table can be enough to hear what the day holds. | 有人赶着出门，有人喜欢慢慢吃。哪怕只在餐桌旁坐上十分钟，也能听听彼此今天的安排。 |
| 109 | A view beyond the screen | 去窗边，换个视角 |
| 110 | While the coffee cools, step away from the screen. Look out at the street, stretch or take a short walk with a colleague. | 趁咖啡还烫，离开屏幕一会儿。看看窗外的街景，伸个懒腰，或约同事一起下楼走走。 |
| 111 | A walk worth remembering | 记住沿途的风景 |
| 112 | After a hike, the best memories often come from the pauses. A friend waited at the bend. Someone spotted a patch of wildflowers. | 徒步回来，最常聊起的往往是停下来的瞬间。有人在转弯处等你，有人发现了山坡上的一片野花。 |
| 113 | Everyday life and nutrition | 生活里的营养选择 |
| 114 | How to read a protein label | 读懂蛋白质标签 |
| 115 | View the nutrition panel | 查看产品营养表 |
| 116 | Our Story | 品牌故事 |
| 117 | What we choose to keep. | 少一些繁复，多一份纯净 |
| 118 | Read our story | 阅读品牌故事 |
| 119 | Our philosophy | 品牌初心 |
| 120 | At AIDOKE, we started with a question. When you reach for protein, what do you want in the scoop? Our answer was whey protein isolate. That one ingredient gives you room to decide what else goes into your glass. | 在爱杜可看来，纯净的起点，是清楚地知道什么才是真正重要的。我们把目光放回蛋白质本身。配料表只写一项，杯里还有什么，由你决定。 |
| 121 | Our roots | 产地选择 |
| 122 | Made and packed in New Zealand | 在新西兰生产与灌装 |
| 123 | We keep the ingredient list short and the nutrition facts easy to read, down to a single scoop. | 配料表只写一种原料，营养成分细算到一平勺。我们希望每个人都能看懂自己杯中的营养。 |
| 124 | Everyday care | 日常关爱 |
| 125 | Sometimes it’s remembering how your parents like their breakfast. Sometimes it’s making time for your own. We want nutrition to fit naturally into these ordinary moments, at every stage of life. | 记住父母喜欢的早餐，也给忙碌的自己留一份。我们希望，营养能自然地融入每个阶段的日常。因为真正长久的关爱，往往源于对生活细节的认真。 |
| 126 | Common questions | 常见问题 |
| 127 | How much is one serving? | 一份是多少？ |
| 128 | The label specifies three scoops, about 15 g of powder, providing about 13.8 g of protein. | 包装标注每份 3 勺，约 15 克粉，含约 13.8 克蛋白质。 |
| 129 | Can I mix it with milk? | 可以用牛奶冲泡吗？ |
| 130 | Yes. You can also stir it into juice or rice cereal. Use liquids no warmer than 40°C. | 可以。也可加入果汁、米糊等流质食物中调匀，温度不超过 40℃。 |
| 131 | Does it contain milk? | 含有奶制品吗？ |
| 132 | Yes. Whey protein isolate is derived from milk. | 含有。分离乳清蛋白来源于牛奶。 |
| 133 | Where is the batch code? | 如何查看批次？ |
| 134 | Check the base of the tin for the batch number and date. | 批次号与日期见罐底。 |
| 135 | How should I store it? | 开罐后如何保存？ |
| 136 | Seal tightly and keep cool and dry. Refrigeration is not recommended. Use within four weeks of opening and before the date on the base. | 盖紧罐盖，阴凉干燥处保存，建议不放冰箱。开封后 4 周内且在保质期内食用完毕。 |
| 137 | From New Zealand | 从新西兰出发 |
| 138 | Illustrative landscape | 牧场风光示意 |
| 139 | Country of origin | 原产国 |
| 140 | From pasture to tin | 从牧场到罐装 |
| 141 | New Zealand’s dairy tradition drew us here. AIDOKE whey protein isolate powder is made and packed in New Zealand. | 新西兰的牧场和乳业传统吸引了我们。爱杜可分离乳清蛋白粉在新西兰生产、灌装，原产国标注在包装上。 |
| 142 | Batch details | 批次信息 |
| 143 | Check the base | 看一看罐底 |
| 144 | Look underneath the tin for the batch number, production date and best-before date. | 查看手中这一罐的批次号、生产日期和保质期，请以罐底喷码为准。 |
| 145 | What is whey isolate? | 什么是分离乳清蛋白？ |
| 146 | Whey is a component of milk. Filtration concentrates its protein and removes much of the fat and lactose. AIDOKE still contains milk. | 乳清来自牛奶。通过过滤分离，可去除部分脂肪和乳糖，浓缩其中的蛋白质。爱杜可仍含奶制品。 |
| 147 | Why do the numbers say 100% and 92 g? | 配料表的 100% 和营养表的 92 克有什么区别？ |
| 148 | The ingredient list tells you what went into the tin. Only whey protein isolate powder was used. The nutrition panel tells you that 100 g of this powder contains 92 g of protein. | 配料表说明用什么做，100% 指配料只有分离乳清蛋白粉。营养成分表说明含多少，每 100 克粉含 92 克蛋白质。 |
| 149 | How much protein is in a scoop? | 一平勺有多少蛋白质？ |
| 150 | One level scoop weighs about 5 g. Multiply by 0.92 to get about 4.6 g of protein. Two level scoops provide about 9.2 g and three about 13.8 g. | 一平勺约 5 克，乘以 0.92，约含 4.6 克蛋白质。两平勺约含 9.2 克，三平勺约含 13.8 克。 |
| 151 | Which numbers should I compare? | 比较两款产品时看哪一栏？ |
| 152 | Check that both labels refer to the powder, then compare the same weight, such as 100 g. Scoop sizes can vary. | 先确认两张营养成分表都按粉末标示，再比较相同重量下的数值，例如每 100 克。不同产品的量勺大小可能不同。 |
| 153 | Does one ingredient mean no allergens? | 单一配料就没有过敏原吗？ |
| 154 | No. Whey comes from milk. Always check both the ingredient list and the allergen statement. | 配料种类少也可能含有过敏原。乳清来自牛奶，阅读配料表时也要留意致敏原提示。 |
| 155 | One ingredient, many ways. | 一种配料，多种搭配。 |
| 156 | min · Serves one | 分钟 · 一人份 |
| 157 | Method | 制作方法 |
| 158 | The 15 g of AIDOKE Whey Protein Isolate Powder provides about 13.8 g of protein. Other ingredients are excluded from this figure. Contains milk. | 15 克爱杜可分离乳清蛋白粉提供约 13.8 克蛋白质，未计入其他食材。本食谱含奶制品。 |
| 159 | AIDOKE on Douyin | 爱杜可抖音 |
| 160 | AIDOKE Douyin QR code | 爱杜可抖音二维码 |
| 161 | Scan with Douyin or save the image and open it in the Douyin scanner. | 打开抖音扫一扫，或保存图片后在抖音扫一扫中从相册识别。 |
| 162 | Ideally below | 建议低于此温度 |
| 163 | weeks | 周 |
| 164 | After opening | 开封后在此期限内食用完毕 |
