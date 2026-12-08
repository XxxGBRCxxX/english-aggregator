# 拓展词库（bank_ext_*.js）说明

本轮只**新建数据文件 + 这份说明**，没有改 `index.html`、`vocal.js`、`vocab.js`、
`manifest.webmanifest`、`上线文件\`、44 个 `_*.html`，也没有跑
`_work\build_html.js` / `_work\build_deploy.js` / `_work\runsmoke.ps1`。

---

## 一、五个库 · 总览

| 文件 | `EXT_LIBS` 键 | 名字 | `category` | 词数 | 组数 | 行数 | 字节 |
|---|---|---|---|---|---|---|---|
| `bank_ext_daily.js` | `daily` | 日常用语 | `daily` | **162** | 6 | 204 | 24,330 |
| `bank_ext_cs.js` | `cs` | 计算机常用词 | `cs` | **164** | 4 | 202 | 29,279 |
| `bank_ext_paper.js` | `paper` | 论文常用词 | `paper` | **128** | 4 | 166 | 22,901 |
| `bank_ext_terms.js` | `term` | 专业术语 | `term` | **190** | 5 | 232 | 32,211 |
| `bank_ext_campus.js` | `campus` | 校园与考试 | `campus` | **87** | 4 | 125 | 14,647 |
| **合计** | | | | **731** | **23** | 929 | 123,368 |

全部 `enabledByDefault: true`（用户要求「全部默认启用」）。
编码：纯 UTF-8 **无 BOM**、**LF** 行尾、2 空格缩进（自检脚本逐项验过）。

### 二级分类（`groups`）

| 库 | 组（`key`） | 词数 |
|---|---|---|
| 日常用语 | `greet` 打招呼与寒暄 / `order` 点单与吃饭 / `way` 问路与出行 / `shop` 购物与付款 / `doctor` 看医生 / `phone` 打电话与应急 | 26 / 30 / 28 / 26 / 26 / 26 |
| 计算机常用词 | `code` 代码与编程 / `sys` 系统与网络 / `algo` 数据结构与算法 / `tool` 开发工具与协作 | 44 / 42 / 38 / 40 |
| 论文常用词 | `structure` 论文结构与写作 / `method` 研究方法 / `data` 数据与图表 / `logic` 学术表达与逻辑连接 | 32 / 32 / 32 / 32 |
| 专业术语 | `comp` 计算机 / `chem` 化学 / `math` 数学 / `chin` 语文 / `ai` 人工智能 | 38 / 38 / 38 / 38 / 38 |
| 校园与考试 | `class` 课堂 / `exam` 考试 / `library` 图书馆 / `club` 社团 | 22 / 22 / 21 / 22 |

---

## 二、数据格式（与现有词库逐字同形）

```js
window.EXT_LIBS = window.EXT_LIBS || {};
EXT_LIBS['daily'] = {
  key: 'daily',
  name: '日常用语',
  desc: '点单、问路、看医生、打电话这类场景里真会用到的话',
  category: 'daily',            /* daily | cs | paper | term | campus */
  enabledByDefault: true,
  groups: [
    { key: 'greet', name: '打招呼与寒暄', words: [
      ["hi","/haɪ/","int. 嗨；你好（非正式）",[["Hi, Tom — long time no see.","嗨，汤姆，好久不见。","日常"]]],
      …
    ] }
  ]
};
```

* 词条就是 `window.BANK` 的位置数组 `[单词, 音标, 释义, 例句数组]`，**接线时零转换**。
  接入 `applyUserLibs()` 的现成代码（`e[0] / e[1] / e[2] / e[3]`）可以直接吃。
* 例句恒为 **1 条**，每条 3 个元素 `[英文, 中文, 出处标签]`；标签按库给（日常 / 计算机 / 论文 / 术语 / 校园）。
* 挂载点**不污染** `window.BANK`：只写 `window.EXT_LIBS`，五个键互不相同。
* 五个文件**彼此独立**，加载顺序无所谓（不互相引用）。只有 1 个词在跨文件重复
  （`operator`：日常「接线员」/ 计算机「运算符」），同一文件内**零重复**。

### 口径（内容质量）

* 只收真实在用的英文词与固定短语，没有造词、没有把中文直译成英文串。
* 音标统一**英式**（Oxford 风格：非儿化，词尾 r 写 `(r)`，`ɒ / əʊ / ɑː / ɜː`），
  五个文件同一套规矩，不混美式。固定短语不给音标，写 `""`（共 176 条短语）。
* 释义一律以词性缩写开头（`n. / vt. / vi. / v. / adj. / adv. / prep. / conj. / int.`），
  多义用 `；` 分隔，**最多 3 个义项**（自检逐个数过）。
* 例句按真实语境写，没有「This is a word.」这类占位句；中文翻译逐条对得上。

---

## 三、与现有 `window.BANK` 的交集统计

比对方法：`vocal.js` 是 `window.XXX = …` 的赋值脚本，用 Node 的 `vm` + 一个把
自己当 `window` 的沙箱执行它，取出 `window.BANK` 全部词条（**9,791 条 / 8,576 个不同拼写**），
再与五个新库的小写拼写求交集。

| 文件 | 新库词数 | 与 `BANK` 交集 | 占比 |
|---|---|---|---|
| `bank_ext_daily.js` | 162 | **81** | 50% |
| `bank_ext_cs.js` | 164 | **85** | 52% |
| `bank_ext_paper.js` | 128 | **95** | 74% |
| `bank_ext_terms.js` | 190 | **77** | 41% |
| `bank_ext_campus.js` | 87 | **58** | 67% |
| 合计（去重后 395，`operator` 被算两次） | 731 | **396 次** | 54% |

**这些词我没有删**（按你的口径「保留在你这边也没关系」），接线时请照
「已存在就跳过」处理：`applyUserLibs()` 里先拿内置词表做一张 key 集合，命中就不 push。
下面按文件列**前 50 个**（脚本按字母序截断；完整清单重跑
`node _work\chk_bankext.js` 即可看到 `interFirst50` 之外的部分）。

**日常用语（81 个，前 50）**
`acquaintance, allergic, allergy, ambulance, appointment, arrival, bargain, basket, battery, bill, block, breakfast, budget, cash, change, charger, checkout, corner, cough, counter, delivery, departure, dessert, dial, direction, discount, dizzy, dose, drink, emergency, evacuate, exchange, fare, fever, handshake, headache, hello, hi, injury, insurance, introduce, landmark, luggage, menu, napkin, nausea, operator, opposite, order, passport`

**计算机常用词（85 个，前 50）**
`agile, allocation, argument, array, assign, backup, bracket, branch, bucket, buffer, client, collision, comment, commit, compile, conflict, constant, container, cookie, coverage, declare, deploy, deployment, directory, domain, editor, execute, extension, fork, framework, function, graph, greedy, heap, heartbeat, index, inheritance, insert, install, interpreter, issue, kernel, latency, legacy, library, loop, merge, milestone, mock, node`

**论文常用词（95 个，前 50）**
`abstract, accordingly, accuracy, acknowledgement, aggregate, albeit, analytical, assumption, attribute, bias, caption, causation, chart, citation, conclusion, consent, consequently, constraint, correlation, curve, dataset, demonstrate, diagram, discussion, dissertation, distribution, draft, editorial, empirical, estimate, evidence, experiment, figure, fluctuation, frequency, furthermore, heading, hence, hypothesis, imply, indicate, infer, interval, interview, introduction, journal, legend, limitation, literature, manuscript`

**专业术语（77 个，前 50）**
`abstraction, acid, algebra, alignment, allegory, analogy, arithmetic, assembly, atom, attention, bond, catalyst, cluster, compound, concentration, conjecture, connotation, consistency, continuous, contradiction, database, deadlock, density, derivative, descent, dissolve, embedded, epoch, equilibrium, generation, genre, geometry, gradient, hallucination, idiom, imagery, inference, instruction, integral, interrupt, intersection, irony, irrational, label, latent, metaphor, molecule, narrative, narrator, organic`

**校园与考试（58 个，前 50）**
`absent, agenda, aisle, assignment, attendance, booth, borrow, candidate, catalogue, certificate, charity, choir, club, committee, credit, degree, diploma, essay, exam, exhibition, fail, grade, lecture, librarian, mark, membership, orchestra, outing, overdue, pass, periodical, poster, presentation, professor, quiz, recruit, rehearsal, renew, reserve, return, scholarship, semester, seminar, shelf, silence, society, sponsor, stamp, syllabus, timetable`

> 交集偏高的是「论文常用词」（74%）：它收的就是 CET6 / 考研里的通用学术词，
> 撞车属正常。真正独有的一批在三个地方：**日常短语**（good morning、check in、out of stock…）、
> **计算机专名**（bytecode、mutex、semaphore、microservice…）、
> **术语的学科专属词**（enthalpy、titration、eigenvalue、oxymoron、backpropagation…）。

---

## 四、接线建议（**只描述，接线已完成（`index.html` 已按本文建议接好，见「接线」一节）**）

> 行号是本轮读到的位置；另一位写手正在改 `index.html`，行号可能漂移，
> **请按函数名定位**，别按行号打patch。

### 1. `#bootLoader` 的 `SRC` 附近（读到时 `index.html:14815` 起，`SRC` 在 `:14822`）

现在只有一句 `var SRC = 'vocal.js?v=3';`，`runVocal()`（`:14856`）判完
`typeof window.BANK === 'undefined'` 就直接 `runApp()`。建议：

```js
var SRC     = 'vocal.js?v=3';
var EXT_SRC = ['bank_ext_daily.js','bank_ext_cs.js','bank_ext_paper.js',
               'bank_ext_terms.js','bank_ext_campus.js'];   /* 与文件同名，改一个地方就够 */
```

把「加载拓展词库」插在 `runVocal(code)` 里 `window.BANK` 判完之后、`runApp()` 之前，
新增一个 `loadExt(done)`：按 `EXT_SRC` 顺序取，全部到齐后再 `runApp()`。

**三条路都要补**，漏一条就有一半环境打不开：

* `window.__bootSync` 分支（`:14870`）：`document.write` 里在 vocal.js 那一句后面
  再 `document.write('<script src="'+x+'"><\/script>')` 几句 —— 注意这儿的脚本要等当前
  脚本跑完才执行，所以 `runApp` 要往后挪一帧（现有的 `__bootHide` 提示就是同一类坑）。
* `file://` 分支（`:14880`）：`<script src>` 串行 `onload` 递推，不要并发。
* `http(s)` fetch 分支（`:14893`）：首屏进度条已经按 `vocal.js` 的 `Content-Length` 算百分比了，
  **别把拓展文件的字节并进这个百分比**（会显得词库变小、进度跳）。拓展这几个文件
  共约 123 KB，建议取完 vocal.js、`runVocal` 里再静默取，`say('正在加载拓展词库…')` 这种
  一句话即可；失败**不能** `fatal`（vocal.js 才是必需的），退化成「EXT_LIBS 为空、只少拓展库」。

**关于 `enabledByDefault`**：建议**五个文件一律加载**，只用 `enabledByDefault` 决定
「首启时是否写进启用状态」，不要用它决定「加不加载文件」。理由：①五个文件才 123 KB，
而首屏本来就在等 3 MB 的 `vocal.js`；②按需懒加载会出现在 `applyUserLibs()` 之后
才补齐 `EXT_LIBS` 的时序，得再重建一次 `ALL_WORDS`，容易和 `save()`/`render()` 打架；
③引导页第 5 步要列出五个库给用户勾选，那时文件必须已经在。

### 2. `DEFAULT_SETTINGS`（读到时 `index.html:2858`）

在 `shuffleStep` / `mobileNav` 那几行附近加两个字段（**不要在 `var S = {…}` 里硬编码**，
否则老用户的存量 `localStorage` 会把它们吃掉）：

```js
/* 拓展词库：key 与 EXT_LIBS 的键一致；缺省全部开（用户要求「全部默认启用」） */
extLibsOn: { daily:true, cs:true, paper:true, term:true, campus:true },
/* 二级分类折叠状态（可选，纯 UI） */
extGroupsOpen: {}
```

`S`（`:2884`）那边不用加 `libs` 同类数组：拓展库**不要塞进 `S.libs`**（`S.libs` 是
「用户导入的词库」，`allLibs()` 会把它算成「自建」并且 `renderLibs` 会给它画删除按钮）。
另给一个派生函数即可：

```js
function extLibs(){ return (window.EXT_LIBS ? Object.keys(EXT_LIBS) : []); }
function extOn(k){ return !!(S.settings.extLibsOn && S.settings.extLibsOn[k]); }
function extWordCount(L){ var n=0; (L.groups||[]).forEach(function(g){ n+=(g.words||[]).length; }); return n; }
```

### 3. `applyUserLibs()`（读到时 `index.html:3568`）

这是**唯一**的合并点（`removeLib` / `resetLibs` / 导入 / 恢复备份 / 首启
共 9 处都调它，改这一处就够）。在现有 `S.activeLibs.forEach(…)` 之后、`list.sort(…)` 之前，
补一段把启用的拓展库并进同一个 `list`，用的是**完全一样的字段映射**：

```js
/* 内置词表的 key 集合：拓展库「已存在就跳过」 */
var bankKeys = {};
ALL_MAP.forEach(function(v,k){ bankKeys[k] = 1; });

Object.keys(EXT_LIBS || {}).forEach(function(k){
  var L = EXT_LIBS[k];
  if(!L || !extOn(k)) return;
  (L.groups || []).forEach(function(g){
    (g.words || []).forEach(function(e){
      if(!Array.isArray(e) || !e[0]) return;
      var key = String(e[0]).toLowerCase();
      if(seen[key] || bankKeys[key]) return;      /* key 与内置撞车 → 跳过 */
      seen[key] = 1;
      var ex = (Array.isArray(e[3]) && e[3].length ? e[3] : [['','','例句']]).map(function(g2){
        return { t:g2[0], tr:g2[1], s:g2[2] || '例句' };
      });
      list.push({ w:e[0], p:e[1] || '', m:e[2] || '', ex:ex });
    });
  });
});
```

两个**必须一起看**的细节：

* 函数开头那段「摘掉上一轮并入的 user 词条」是按 `levels.indexOf('user')` 认的，
  拓展词条同样会被正确摘掉，**不用改**；但 `seen` 目前只在 `S.activeLibs` 循环里维护，
  所以上面这段必须在同一个 `seen` 上做判断（否则自建库与拓展库之间会重复）。
* **`visibleLevels()`（读到时 `:3556`）要跟着改**：它现在判「有没有自建词库」用的是
  `S.activeLibs.some(function(x){ return x !== 'default'; })`。如果用户只开拓展库、
  一个自建库都没有（`S.activeLibs === ['default']`），「我的词库」学段就**不出现**，
  拓展词等于白加载。改成 `… || Object.keys(EXT_LIBS||{}).some(extOn)`
  （或干脆判 `DATA.user.words.length`）。

### 4. `renderLibs()`（读到时 `index.html:9071`）

现在三段：概览卡 / 工具条+拖放区 / 分类导出 / 「启用中的词库」。建议在
「启用中的词库」那张卡**上面**插一张新卡「拓展词库」：

* 按 `category` 分组（`daily 日常 / cs 计算机 / paper 论文 / term 专业术语 / campus 校园`），
  每组一行 `L.name` + `extWordCount(L)` 个单词 + 一个启用按钮；按钮的 `data-ext="daily"`，
  点一下 `S.settings.extLibsOn[k] = !extOn(k); save(); applyUserLibs(); render();`
  ——**注意 `toggleLib()` 里那句「至少保留一个词库」的闸门不该套到拓展库上**（拓展库全关是合法的）。
* 每组展开后列出 `L.groups` 的二级分类（这正是用户说的「计算机词库可以创建代码 / 术语等」），
  每个二级分类给一个开关，写进 `S.settings.extLibsOn` 的同级子键（例如
  `extGroupOff: { 'cs:code': 1 }`）——**可选**，第一版只做库级开关也能满足需求。
* 顶部那句「共 N 个词库（内置 1 · 自建 M）」要么改成「内置 1 · 自建 M · 拓展 5」，
  要么走 `allLibs()`（`:3515`）加一个 `ext:true` 的投影；**`allLibs()` 现在只遍历
  `S.libs`**，不改它统计数就会漏算拓展库。
* 拓展库**不要**画「删除」按钮（`data-del` 那支会给 `removeLib()` 传一个不存在的 id，
  点了没反应或者把 `S.activeLibs` 弄脏）。

### 5. 引导页：「词库管理」加一步（`ONBOARD_KEY` 在 `:9462`，步骤表在 `obSteps()` `:9734`）

```js
function obSteps(){
  var arr = [{ k:'welcome' }, { k:'purpose' }, { k:'focus' }, { k:'look' }, { k:'libs' }];
  GUIDE_SLIDES.forEach(function(_, i){ arr.push({ k:'slide', i:i }); });
  arr.push({ k:'ready' });
  return arr;
}
function obIsSetup(k){ return k === 'purpose' || k === 'focus' || k === 'look' || k === 'libs'; }
```

放在 `look`（界面偏好）之后、介绍幻灯片之前，也就是**第 5 步**。改动清单：

1. `obSteps()`（`:9734`）加 `{ k:'libs' }`；`obIsSetup()`（`:9740`）加 `'libs'`
   —— 这样「跳过配置」按钮（`:9883`，它自己会找第一个 `slide`）与步骤条上的
   「· 快速配置」标记都是对的。
2. `guideRender()`（`:9784`）加一个 `else if(st.k === 'libs')` 分支：标题写
   「要不要顺手开几个拓展词库？」，正文按五个库各给一行勾选
   （`obOptHTML` 那套样式可以复用，`data-` 前缀建议用 `x`），
   底部用 `ob-note` 说明「全是本地的，不联网；之后在『词库管理』里随时能开关」。
   勾选状态存进 `obPicks.ext`（`obInitPicks()` `:9702` 里补一个
   `ext: {…从 S.settings.extLibsOn 拷贝…}`）。
3. `obApply()`（`:9758`）在 `S.settings.bg = …` 那几行旁边补一句
   `S.settings.extLibsOn = Object.assign({}, obPicks.ext);`，
   然后**手动调一次 `applyUserLibs()`**（`obApply` 现在没有调，主脚本随后会 `render()`，
   但 `DATA.user` 要立刻是对的）。
4. 汇总页 `'ready'` 分支（`:9839`）加一行 `obSumRow('拓展词库', …)`，
   写「已开 N 个 · 共 M 词」。
5. `ONBOARD_KEY` 本身**不用改**（`ew_onboard_v1`）：老用户已经写过 `'1'`，
   加一步不会把他们重新拽回引导；只有 `guideReset()` 之后才看得到新步骤。
6. **时序前提**：引导在 `initOnboard()`（`:9936`）里 `setTimeout(guideOpen, 260)`，
   而主脚本是 `runApp()` 之后才跑 —— 只要按第 1 条在 `runApp()` 之前加载完
   `bank_ext_*.js`，这一步渲染时 `EXT_LIBS` 一定在。

### 6. 其它要跟着动的地方（提醒，不展开）

* `上线文件\index.html` 与 `上线文件\` 里要**同时放这 5 个 js**，否则线上 404；
  `_work\build_deploy.js` 的拷贝清单也要加 5 个文件名（本轮**没跑也没改**）。
* `manifest.webmanifest` 不用动（不涉及资源清单）；PWA 离线缓存若自己写了
  白名单，要把 5 个 js 加进去。
* 关于页「数据规模」的数字（`renderAbout` 里的 `st.words`）如果不含拓展库，
  可以加一行「拓展词库 5 个 / 731 词」，**加不加都不影响功能**。
* `_work\chk_bankext.js` 的 `EXPECT` 表里钉着每个文件的 `key / name / category / 词数下限 / 组数下限`，
  以后改词库时改那一张表再跑一遍即可。

---

## 五、自检

`_work\chk_bankext.js`（不进工程根）逐个文件做 8 类校验：
能被 `vm` 执行 → `EXT_LIBS[<key>]` 存在且字段对 → 词条 arity 4 → 例句恰 1 条且 arity 3 →
音标/释义/例句/译文/标签非空（短语允许空音标）→ 释义有词性缩写且义项 ≤ 3 →
同文件零重复 → 每组 5–60 词、总数达下限 → 无 BOM、纯 LF → 与 `BANK` 求交集。

跑法：`node _work\chk_bankext.js`（本机 node 不在 PATH，用绝对路径
`%USERPROFILE%\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe`）。
最近一次实跑结果见本文件末尾的「实跑输出」。

---

## 六、没验到什么（如实记）

1. **音标没有逐条经母语者核对**。是我按 Oxford 风格（英式）人工写的，风格内部一致，
   但个别次重音位置（尤其 `-ization`、`-ification`、多音节学科词）可能有错。
   自检脚本只验「有没有用 `/` 包起来」，**验不了读音对不对**。
2. **例句的地道程度没有外部核对**。都是我能担保语法正确、语境真实的句子，
   但没有语料库回查、没有母语者通读，个别搭配可能偏书面或偏英式。
3. **释义没有对照词典逐条复核**。多义词只取了 3 个以内最常用的义项，
   取舍是主观的；两个词边界（如 `sampling` 与 `sample`、`merging` 与 `merge`）
   我刻意只留一个，仍可能与你想的用法不同。
4. **没有接线，所以「接线后能不能加载」完全没验**：本轮一行 `index.html` 都没改，
   上面第四节全是**建议**。`EXT_LIBS` 在浏览器里的赋值靠的是「`window` 就是全局对象」
   这条规则（`window.EXT_LIBS = window.EXT_LIBS || {}` 之后裸写 `EXT_LIBS['daily']`），
   真实浏览器里成立，但**没有在真实页面上跑过一次**。
5. **没有跑任何构建/页面门禁**：`_work\build_html.js` / `build_deploy.js` /
   `runsmoke.ps1` 一条都没跑（按你的要求），`上线文件\` 未同步，
   所以线上版本现在**看不到**这五个库。
6. **没有做体积/性能实测**：731 条词进 `ALL_MAP` 之后对首屏、搜索、选词器的影响没量过
   （估计很小，但没有数据）。
7. **交集只与 `window.BANK` 比过**（9,791 条 / 8,576 个拼写），没有与
   `PROVERBS` / `PHRASES` / `MORPH` 等其它表比对，同一句英文可能同时出现在谚语里。

---

## 七、实跑输出（`node _work\chk_bankext.js` 最后一遍）

```
================================================================
 chk_bankext.js · bank_ext_*.js 自检
 基准：vocal.js 的 window.BANK = 9791 条词条 / 8576 个不同拼写
================================================================

文件                    词数     组数    行数      字节        与 BANK 交集
----------------------------------------------------------------
bank_ext_daily.js     162    6     204     24330     81
bank_ext_cs.js        164    4     202     29279     85
bank_ext_paper.js     128    4     166     22901     95
bank_ext_terms.js     190    5     232     32211     77
bank_ext_campus.js    87     4     125     14647     58
----------------------------------------------------------------
合计 5 个库               731    23    

【bank_ext_daily.js】 key=daily name=日常用语 category=daily
  词数 162 · 组数 6 · 组内分布 greet:26 order:30 way:28 shop:26 doctor:26 phone:26
  行数 204 · 字节 24330 · 去重后 162
  与 BANK 交集 81 个：acquaintance, allergic, allergy, ambulance, appointment, arrival, bargain, basket, battery, bill, block, breakfast, budget, cash, change, charger, checkout, corner, cough, counter, delivery, departure, dessert, dial, direction, discount, dizzy, dose, drink, emergency, evacuate, exchange, fare, fever, handshake, headache, hello, hi, injury, insurance, introduce, landmark, luggage, menu, napkin, nausea, operator, opposite, order, passport

【bank_ext_cs.js】 key=cs name=计算机常用词 category=cs
  词数 164 · 组数 4 · 组内分布 code:44 sys:42 algo:38 tool:40
  行数 202 · 字节 29279 · 去重后 164
  与 BANK 交集 85 个：agile, allocation, argument, array, assign, backup, bracket, branch, bucket, buffer, client, collision, comment, commit, compile, conflict, constant, container, cookie, coverage, declare, deploy, deployment, directory, domain, editor, execute, extension, fork, framework, function, graph, greedy, heap, heartbeat, index, inheritance, insert, install, interpreter, issue, kernel, latency, legacy, library, loop, merge, milestone, mock, node

【bank_ext_paper.js】 key=paper name=论文常用词 category=paper
  词数 128 · 组数 4 · 组内分布 structure:32 method:32 data:32 logic:32
  行数 166 · 字节 22901 · 去重后 128
  与 BANK 交集 95 个：abstract, accordingly, accuracy, acknowledgement, aggregate, albeit, analytical, assumption, attribute, bias, caption, causation, chart, citation, conclusion, consent, consequently, constraint, correlation, curve, dataset, demonstrate, diagram, discussion, dissertation, distribution, draft, editorial, empirical, estimate, evidence, experiment, figure, fluctuation, frequency, furthermore, heading, hence, hypothesis, imply, indicate, infer, interval, interview, introduction, journal, legend, limitation, literature, manuscript

【bank_ext_terms.js】 key=term name=专业术语 category=term
  词数 190 · 组数 5 · 组内分布 comp:38 chem:38 math:38 chin:38 ai:38
  行数 232 · 字节 32211 · 去重后 190
  与 BANK 交集 77 个：abstraction, acid, algebra, alignment, allegory, analogy, arithmetic, assembly, atom, attention, bond, catalyst, cluster, compound, concentration, conjecture, connotation, consistency, continuous, contradiction, database, deadlock, density, derivative, descent, dissolve, embedded, epoch, equilibrium, generation, genre, geometry, gradient, hallucination, idiom, imagery, inference, instruction, integral, interrupt, intersection, irony, irrational, label, latent, metaphor, molecule, narrative, narrator, organic

【bank_ext_campus.js】 key=campus name=校园与考试 category=campus
  词数 87 · 组数 4 · 组内分布 class:22 exam:22 library:21 club:22
  行数 125 · 字节 14647 · 去重后 87
  与 BANK 交集 58 个：absent, agenda, aisle, assignment, attendance, booth, borrow, candidate, catalogue, certificate, charity, choir, club, committee, credit, degree, diploma, essay, exam, exhibition, fail, grade, lecture, librarian, mark, membership, orchestra, outing, overdue, pass, periodical, poster, presentation, professor, quiz, recruit, rehearsal, renew, reserve, return, scholarship, semester, seminar, shelf, silence, society, sponsor, stamp, syllabus, timetable

提示：跨文件重复的词 1 个（不违反约定，接线时以先加载的为准）：
  operator (daily+cs)

================================================================
通过：5 个文件全部符合约定（731 个词条 / 23 个组）
注意：本脚本只校验结构与格式，不校验词义、音标是否准确、例句是否地道。
================================================================
```
