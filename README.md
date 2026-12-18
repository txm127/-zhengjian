# ref-check ｜ 参考文献核验插件

一个 DeepSeek Harness 插件：把论文里的参考文献逐条丢给 Crossref / DataCite / OpenAlex，**告诉你哪条是编的、哪条信息抄错了、哪条 DOI 写反了**，并可选按 GB/T 7714-2015 或 APA 重排。

做这个是因为一个很具体的场景：现在用 AI 写综述，最怕的不是文笔，是参考文献。作者、年份、期刊看着都对，DOI 一查是空的。一篇 60 条引用的稿子，人工一条条去核要一个下午，不核又不敢投。

## 它长什么样

拿 `examples/demo.md`（7 条真真假假的文献）跑一遍，8 秒出结果：

```
共 7 条，其中 疑似不存在 1、著录有误 1、无法核验 2、通过 3

[5] 疑似不存在  Adaptive knowledge graph alignment for cross-domain recommendation
    各源均无此 DOI  →  大概率是编造的

[1] 著录有误    Deep learning
    | 年份 | 2016 | 2015 |     ← DOI 是对的，年份抄错了一年，直接改

[4] 面向科研数据治理的元数据质量评估框架
    中文文献大多没有国际 DOI，Crossref/OpenAlex 根本查不到 —— 不算造假，请去 CNKI 核对
```

判定分六档，界限划在「机器敢不敢下结论」上：

| 结论 | 什么情况 | 给人什么 |
| --- | --- | --- |
| 通过 | 查到了，题名、年份、卷期、页码、作者都对得上 | 什么都不用做 |
| 著录有误 | 查得到，但某个字段不一致 | 逐字段列出「你写的 / 权威记录是」 |
| DOI 有误 | DOI 查不到，但那篇文献真实存在 | 直接给出正确 DOI |
| 待人工确认 | 有好几条很像的，机器不敢定 | 列前 3 个候选让你挑 |
| 疑似不存在 | 各源都查不到，题名还很像 AI 编的 | 建议删掉重找 |
| 无法核验 | 中文文献 / 专著 / 报告，或接口被限流 | 明确说「这里我查不了，去哪查」 |

## 装上用

前置三件事：Node 20+（dsh 0.3 官方要求 24+，22 能跑但会警告）、`pnpm`（`npm i -g pnpm`）、`npm i -g @deepseek-ai/dsh`。下面两条路都实测过。

**A. 本地调试：挂源码，不污染 profile（推荐先走这条）**

在项目根目录建一个 `dev.local.yml`：

```yaml
- insert:
    - id: dsh-ref-check
      name: 'D:/路径/ref-check/src/index.mjs'   # 你的绝对路径，用正斜杠
```

然后：

```bash
dsh web --patch ./dev.local.yml
```

启动日志里出现 `[dsh-ref-check] ref_check 已注册（最多核验 40 条）` 就是挂上了，浏览器打开它打印的带 token 的地址即可。改完 `src/` 里的代码重启就生效。

**B. 正式安装：装进 profile**

```bash
dsh plugin --profile web add ./ref-check     # 装进默认的 web profile
dsh web
# 卸载：dsh plugin --profile web remove dsh-ref-check
```

装完可以这样确认它进了配置树：

```bash
dsh --profile web --dump-config | grep ref-check
```

**C. 只想在命令行用，不需要 dsh**

```bash
node bin/refcheck.mjs check draft.md --style gbt7714
```

在 dsh 里不需要记参数，直接说人话：

> 帮我把 `paper/refs.bib` 核一遍，查不到的标出来，顺手排成 GB/T 7714。

模型会调用 `ref_check`，参数只有四个：`path` 或 `text`（二选一）、`style`（`gbt7714` / `apa`）、`maxItems`。

命令行同样支持，退出码可以直接挂到投稿前的检查脚本上（0 全通过，1 有问题）：

```bash
refcheck check refs.bib -s gbt7714 -o 核验报告.md
refcheck check - < refs.bib        # 从标准输入读
refcheck parse refs.bib            # 只看解析结果，不联网
```

## 几个关键取舍

写的过程中有四个决定，值得说一下，因为它们决定了这东西是「能用」还是「能信」。

**1. 为什么查三个库，而不是只查 Crossref。**
Crossref 对会议论文覆盖极差。实测「Attention is all you need」在 Crossref 里搜不到正文记录，只查它会把这篇 NeurIPS 经典论文判成「不存在」——这种误报出现一次，用户就再也不信这个工具了。所以改成 Crossref + DataCite（管 arXiv 和数据集）+ OpenAlex（题名召回好），任何一源命中即可。这个 bug 是靠跑真实数据发现的，不是我提前想到的。

**2. 中文文献查不到，不许说成造假。**
`情报学报` 这类中文期刊绝大多数没有国际 DOI，Crossref 里就是空的。第一版会把它们全标成「疑似不存在」——对一个中国学生来说这工具直接就废了。现在专门做了一层「覆盖盲区」降级：中文文献、专著、报告查不到时标为「无法核验」，并告诉你去 CNKI、读秀核对。**宁可少报，不可错报。**

**3. 网络层必须自带限流和退避。**
第一次直接打 Crossref 就吃了 429。现在每个请求带 mailto 进 polite pool、请求间隔 150ms、429 按 Retry-After 退避、失败重试 3 次；三条路都挂了才算「无法核验」，不算「不存在」。区分的意义是：接口抽风和文献造假是两件事，不能混成一句「查不到」。

**4. 解析器只做「有把握」的部分。**
`LECUN Y` 是姓在前名缩写，跟英文习惯正好反着，按空格拆会把姓读成 `Y`——这会让 DOI 明明正确的条目报出「第一作者不符」。现在对 GB/T 格式单独处理，中文姓名整串当姓不拆（机构作者更不能拆），比不出来的时候跳过而不是判错。

## 代码结构

```
src/
  core/
    parse.mjs    解析 BibTeX / GB/T 7714 编号表 / APA 风格列表
    doi.mjs      DOI 抽取（吃掉句末标点、doi.org 前缀）
    lookup.mjs   Crossref / DataCite / OpenAlex 查询、限流、退避
    verify.mjs   字段比对与六档判定（产品的核心）
    format.mjs   GB/T 7714-2015 与 APA 7 输出
    report.mjs   报告渲染
    index.mjs    唯一对外入口：文本进，报告出
  index.mjs      dsh 宿主插件：把 core 注册成 ref_check 工具
bin/refcheck.mjs 命令行入口
test/            30 个用例
```

CLI 和插件调的是同一个 `checkText()`，不存在「终端里能用、对话里不能用」的分裂。

## 验证情况

- **30 个单元测试全过**（23 个离线用例覆盖解析/比对/格式化，7 个覆盖插件契约），其中必须回答「编的能不能抓到、真的会不会冤枉」。
- **插件契约在真实的 `@deepseek-ai/dsh-tools@0.3.0-rc.3` 上验证过**：`defineTool` 编译参数 schema 通过，工具真的被注册出来，`execute` 能跑通并返回报告。中间被真实 SDK 纠正过一次——可选参数不能写 `required: false`，必须整个省略。
- **`dsh plugin add` 装进临时 profile 成功**，`--dump-config` 能看到 `dsh-ref-check` 这一层正确进入配置树。
- 没做的：还没接真实模型跑一次对话（需要 API key），所以「模型会不会正确调用它」只验证到工具描述和参数 schema 这一层。

## 已知局限

- 只认期刊/会议论文和预印本，图书、学位论文、标准只做格式占位。
- 中文文献基本无法核验（没有开放 API），这是外部约束，不是实现问题。
- 题名相似度阈值（0.9 通过 / 0.8 待确认）是拿十几条样本调的，还没在几百条的真实文献库上校准。
- 一次最多 40 条（配置可调），再多会被公共接口限流。

## 下一步

1. **接 CNKI/万方的替代源**：哪怕只是「拿题名去搜索引擎看有没有这条」，也比现在的空白强。
2. **在真实文献库上校准阈值**：找 3 个同学各拿自己的毕业论文试，统计误报率——这是唯一能让「待人工确认」这档真正有用的办法。
3. **回写正文**：现在只出报告，下一步应该能直接改 `.bib` 或 Word 里的参考文献域。
4. **做一张 Web UI 卡片**：会话里直接显示红黄绿三色表格，而不是一大段 Markdown。

## 许可

MIT。核验用的是 Crossref / DataCite / OpenAlex 的公开接口，请遵守它们的速率限制；建议在配置里填自己的邮箱（`mailto`）进入 polite pool。
