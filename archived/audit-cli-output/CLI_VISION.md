# CLI 视觉草案

状态：草案，未实现。基线是 `AUDIT-2026-12-06-180653.md`，提交 `183584a`。

## 要解决的问题

现在的 CLI 输出分成两套：

- 帮助页、错误行和少数状态行走 `trd!`，有主题、有颜色、有错误级别。
- 大多数查询结果走默认模板或手写字符串，没有表格、没有类型颜色、标识符是完整长度。

进度条是第三套：形状好看，颜色、字形和语言却独立于其余输出。

这份草案定义一套视觉语法，让默认人类输出、错误与提示、进度条读起来像同一个程序，同时不破坏机器输出。

## 三个输出通道

| 通道                      | 读者 | 内容                         | 稳定性                           |
| ------------------------- | ---- | ---------------------------- | -------------------------------- |
| 默认输出                  | 人   | 表格、短标识、颜色、阅读块   | 随主题和终端宽度变化，不承诺脚本 |
| `--json`、`--json-pretty` | 程序 | 全量字段、完整长度、稳定键名 | 稳定契约                         |
| `--format <TEMPLATE>`     | 程序 | 模板、全量字段、完整长度     | 稳定契约                         |

规则：

- 结果走 stdout，错误和进度走 stderr。
- 默认输出是为人设计的。脚本读取 `--json` 或 `--format`，不解析表格。
- `--no-color` 和 `--theme-choice` 作用于每一个视觉面，包括表格和进度条。
- stdout 不是终端时使用 `Text` 主题：没有颜色，列仍然对齐，标识符仍然按规则缩短。
- `--json` 和 `--format` 永远给完整值。缩短只发生在默认输出。

这一条需要在根帮助和 `rola docs` 的输出文章里写清楚。现在没有写，见审计 AD-009。

## 查询命令的形状

### 什么时候用表格

- 两条以上同构记录，字段相同，用表格。
- 单条记录、单个值，直接输出值，不加表头。`account current`、`vault default`、`inv-idx version-num`、`vcs-index read`、`tree cat-desc` 属于这一类。
- 只有一列且每行是一个标识符，保持一行一个，不加表头。`storage ls-storaged`、`vcs-index ls-str`、`inv-idx *-dep` 属于这一类。
- 状态和差异是阅读块，不是表格。`status`、`tree status`、`tree diff-stat`、`vcs-index lookback` 保持现在的分块和标记。
- 空结果输出一句翻译文本，不输出空表头。

### 表格语法

沿用 `Table` 的语法，视觉参照是 `gh issue list`：

- 没有边框。
- 表头加粗并下划线，标题大写。
- 列之间两个空格。
- 列宽先按内容自然排布，再由 `fill` 列铺到终端宽度。
- 单元格按终端列宽换行，中文和拉丁文对齐一致。
- 没有颜色时，大写表头仍然能区分表头和数据。

列的顺序：

1. 身份列，例如 `PATH`、`NAME`、`UUID`、`NUMBER`。
2. 人的标签，例如 `NAME`、`DESCRIPTION`。
3. 详情列，例如 `VERSION`、`OWNER`、`ADDRESS`。

列宽：

- 标识符用 `Column::auto`。
- 计数、编号用 `Column::fixed`。
- 描述、片段用 `Column::fill`。

### 目标形状示例

`layout entries`，表格提案：

```text
PATH                UUID      VERSION
Assets/hero.psd     3f2a9c1e  7c1d0e2
Assets/logo.psd     9b4e7d02  2a8f3c0
```

`account ls`，增加当前账户列：

```text
NAME   CURRENT
alice  yes
bob    -
```

`vault ls`，增加默认 Vault 列：

```text
NAME    ADDRESS                         DEFAULT
origin  https://vault.example.com:7410  yes
backup  https://backup.example.com:7410 -
```

`vcs-index ls-versions` 的目标：

```text
NUMBER  VERSION  VARIANT
3       7c1d0e2  2a8f3c0
?       9b4e7d0  -
```

`storage ls-storaged` 保持一行一个，只缩短和着色：

```text
7c1d0e2
2a8f3c0
```

`docs --search` 是参考实现，不改：

```text
ARTICLE          DESCRIPTION                         MATCHED
layout-entries   How a Layout lists its entries      ...the entry's **UUID**...
```

## 标识符

### 长度

| 类型                         | 表格和列表                         | `--json`、`--format`、单值命令        |
| ---------------------------- | ---------------------------------- | ------------------------------------- |
| 版本哈希、变体哈希、提交哈希 | 7 位十六进制                       | 完整 64 位                            |
| 存储键                       | 7 位十六进制，颜色区分存储键       | 完整键，保留 `blake3:` 或 `manifest:` |
| UUID                         | 8 位十六进制，或者完整 36 位，待定 | 完整 36 位                            |
| 路径                         | 完整，按列换行                     | 完整                                  |
| 账户、所有者                 | 完整                               | 完整                                  |
| Vault 名称、地址             | 完整，按列换行                     | 完整                                  |
| 时间                         | 完整                               | 完整                                  |

7 位是项目已经有的规则：`graph` 的哈希头 (`app/cli/rola/src/graph.rs:24-25`)、`short_hash` (`modules/vcs/src/lookback.rs:287`)、`status` 的 `short` (`cmd_status.rs:942`)、`version` 的提交头 (`cmd_version.rs:67`) 都用 7 位。草案沿用 7 位，不引入第二套长度。

UUID 的 8 位是提案，不是现状。现在 `layout` 命令只接受完整 UUID (`layout/cmd_layout_entry.rs:95-96`)。规则是“显示什么，就接受什么”：

- 显示 8 位 UUID，命令必须接受唯一前缀，和哈希命令今天的行为一致 (`hash.rs:66-68`，`hash.rs:79-108`)。
- 如果这条规则不采纳，UUID 在默认输出里保持完整 36 位，只做类型着色。

### 前缀

- 默认人类输出不写 `blake3:` 前缀。类型由列名和颜色表达。
- 单值存储命令保留现有前缀，因为前缀同时说明内容是怎么保存的：`storage write-file` 输出 `blake3:<hex>` 或 `manifest:<hex>`。
- `vcs-index` 的哈希命令保持现有的裸十六进制，不在这轮统一前缀。前缀是否统一列为待决项。

### 完整值的出口

完整标识符有三个出口，不需要新增 `--full`：

- `--json`，字段里的值是完整标识符。
- `--format '{{ entries.uuid }}'`，模板绑定完整值。
- 单值命令，例如 `rola vcs-index hash`、`rola storage write-file`，按契约输出完整值。

如果实际使用中仍觉得不方便，再讨论 `--full`，见待决项。

## 颜色

### 角色

命令只声明角色，不写颜色。颜色由 `cli-theme` 在一处映射。

| 角色       | 用在                   | `Simple` | `Pretty` | 说明                        |
| ---------- | ---------------------- | -------- | -------- | --------------------------- |
| `Identity` | UUID、条目身份         | 亮品红   | 亮品红   | 和版本、路径区分开          |
| `Revision` | 版本、变体、提交哈希   | 亮白加粗 | 亮白加粗 | 和 `graph` 现有的哈希色一致 |
| `Content`  | 存储键、清单键         | 亮青     | 亮青     | 内容对象的身份              |
| `Location` | Vault 名称、地址、远端 | 亮蓝     | 亮蓝     | 位置                        |
| `Person`   | 账户、所有者、管理员   | 亮绿     | 亮绿     | 人                          |
| `Muted`    | 时间、计数、占位 `-`   | 亮黑     | 亮黑     | 次要信息                    |
| `Emphasis` | 搜索命中、必须注意的词 | 红加粗   | 红加粗   | 只给搜索和提示              |
| `Path`     | 文件路径、Layout 路径  | 默认色   | 默认色   | 路径是主体，不抢标记的颜色  |

### 状态标记

状态颜色只落在标记上，不落在整行路径上。现有规则保留：

| 标记 | 含义           | 颜色   |
| ---- | -------------- | ------ |
| `+`  | 新增、未记录   | 绿     |
| `-`  | 删除、丢失     | 红     |
| `*`  | 修改、内容变化 | 黄     |
| `>`  | 重命名         | 蓝     |
| `!`  | 冲突、需要处理 | 红     |
| `&`  | 合并中、受阻   | 黄或红 |
| `?`  | 未跟踪         | 绿     |

颜色不是唯一载体。标记、列名、大写表头必须在去掉颜色后仍然能读。

### 主题降级

- `Pretty`：可以使用亮色和真彩色，字形可以更丰富。
- `Simple`：十六色，ASCII 符号。`theme.rs:22-30` 已经这样承诺，表格和进度条要遵守。
- `Text`：没有颜色，没有 Unicode 装饰。表格仍然对齐，表头靠大写区分。
- `DesktopFriendly`：保留标记语言原文，由 Desktop 端绘制。表格和进度条不把 ANSI 写进这条通道。

### 一个渲染层

现在有四个绘制引擎：`TextRendering`、`Table`、`graph`、进度条。目标是把它们收到同一个主题开关后面：

- `Table` 的 `RunStyle` 扩展为语义角色，或者新增 `Role`，由 `cli-theme` 统一映射。
- `Table` 不再直接调用 `colored`，颜色开关和 `ThemeChoice` 走 `cli-theme`。
- `graph` 保留 `colored` 的实现可以，但颜色表要来自同一处角色映射。
- 进度条接 `ThemeChoice` 和颜色开关，见第 6 节。

## 进度条

### 保留

进度条的形状不动：

- 固定列：spinner、12 列标签、进度线、百分比、7 位的当前内容名。
- 未知长度用跑马灯，已知长度用填充线。
- 2 秒延迟，短任务不闪。
- 输出到 stderr。
- `--no-progress` 完全关闭。
- JSONL 记录保持不变，给 Desktop 和脚本读。

`PIECE = 7` 和哈希头一致，保留。

### 改变

只改 token 层，不改布局：

- 颜色从角色表来。等待用 `Muted` 或黄，上传用青，下载用绿，工作用蓝，和现在一样，但由主题统一给出，并跟随 `--no-color`。
- `Simple` 和 `Text` 使用 ASCII 字形：`=`、`>`、`-`、`|`、`/`、`\`，不再无条件使用 `━`、`╸`、`─` 和盲文 spinner。
- 标签进 i18n。英文 `UPLOADING`、`DOWNLOADING`、`WAITING`、`WORKING` 对应的中文可以是 `上传中`、`下载中`、`等待中`、`处理中`。12 列宽度足够。
- `Pretty` 保留现在的 `━╸─` 和 spinner，观感不变。

### 颜色关闭时的进度

去掉颜色后，方向仍然可读：

- 上传用 `^` 或 `↑`，下载用 `v` 或 `↓`。
- 等待用 spinner，工作用普通线。
- 百分比和标签保留。

## 错误、警告、帮助

这一层已经是一套，不需要重做：

- `err_line!`、`warn_line!`、`help_line!` 负责级别、前缀和颜色。
- 错误和进度走 stderr。
- 帮助页由 `trd!` 和 `help::render` 绘制。
- 退出码不变。

查询结果接入同一套主题后，一个程序里就只有一种颜色语言和一种降级规则。

## 命令映射

下表是默认人类输出的目标形态。单值命令保持一行，不为了统一而套表格。

| 命令                            | 现在                       | 目标                                            |
| ------------------------------- | -------------------------- | ----------------------------------------------- |
| `docs --search`                 | 表格，命中高亮             | 参考实现，不改                                  |
| `account`                       | 一行一个，标记当前         | 表格：`NAME`、`CURRENT`                         |
| `account ls`                    | 一行一个，丢掉当前         | 表格：`NAME`、`CURRENT`                         |
| `account current`               | 单值                       | 单值，保留                                      |
| `vault`                         | 手工对齐，标记当前         | 表格：`NAME`、`ADDRESS`、`DEFAULT`              |
| `vault ls`                      | 手工对齐，丢掉默认         | 表格：`NAME`、`ADDRESS`、`DEFAULT`              |
| `vault default`                 | 单值                       | 单值，保留                                      |
| `vault admin`                   | 一行一个                   | 一行一个，加 `Person` 颜色                      |
| `layout ls`                     | 手工对齐                   | 表格：`NAME`、`TRACKING`                        |
| `layout entries`、`entries`     | 三列手写，完整标识符       | 表格：`PATH`、`UUID`、`VERSION`，短标识         |
| `layout ls-ownership`           | 句子，完整 UUID            | 表格：`UUID`、`OWNER`，短 UUID                  |
| `layout read-ownership`         | 句子，完整 UUID            | 单条记录，短 UUID 或完整 UUID 按待决项          |
| `layout tree-diff`              | 关键字行                   | 阅读块，加状态标记颜色                          |
| `status`                        | 阅读块，有颜色             | 保留，统一短哈希和角色色                        |
| `tree status`                   | 阅读块，有颜色             | 保留，统一短哈希和角色色                        |
| `tree ls-tree`                  | git 风格行，完整存储键     | 保留 git 风格行，短存储键，`Content` 色         |
| `tree ls-staging-tree`          | 同上                       | 同上                                            |
| `tree refs`                     | UUID 完整，版本 7 位       | 表格：`NAME`、`UUID`、`VERSION`，短标识         |
| `tree diff-stat`                | 阅读块，有颜色             | 保留，统一角色色                                |
| `opslog`                        | 句子列表                   | 表格：`#`、`COMMAND`、`TIME`、`CHANGES`         |
| `inv-idx list`                  | `kind hash`，完整哈希      | 表格：`KIND`、`HASH`，短哈希                    |
| `inv-idx *-dep`                 | 完整哈希                   | 一行一个，短哈希                                |
| `vcs-index ls-str`              | 完整哈希                   | 一行一个，短哈希                                |
| `vcs-index ls-variants`         | 完整哈希                   | 表格：`VARIANT`、`BASE`、`STORAGE`、`JOIN`      |
| `vcs-index ls-versions`         | 完整哈希                   | 表格：`NUMBER`、`VERSION`、`VARIANT`            |
| `vcs-index ls-remote-*`         | 完整哈希                   | 一行一个，短哈希，`Revision` 色                 |
| `vcs-index read`                | 完整哈希                   | 单条记录，完整哈希                              |
| `vcs-index lookback`            | 图，7 位哈希，有颜色       | 保留，接入角色表                                |
| `vcs-index search-source`       | `target sources`           | 表格：`TARGET`、`SOURCES`                       |
| `vcs-index can-retrack-offline` | `target yes/no`            | 表格：`TARGET`、`OFFLINE`，`yes` 绿，`no` 黄    |
| `storage ls-storaged`           | `blake3:` 加完整哈希       | 一行一个，短哈希，`Content` 色                  |
| `storage ls-manifests`          | `manifest:` 加完整哈希     | 一行一个，短哈希，`Content` 色                  |
| `key`                           | 完整路径                   | 一行一个，路径色                                |
| `support`                       | 英文标签                   | 标签进 i18n，数值按角色着色                     |
| `fsck`                          | 句子                       | 阅读块，问题行按状态着色                        |
| `explain exit-code`             | 单值句子                   | 单值，保留                                      |
| `version`                       | banner                     | 保留，品牌例外，不套表格                        |
| `sync plan`                     | `kind path -> remote uuid` | 表格：`KIND`、`PATH`、`REMOTE`、`UUID`，短 UUID |
| `bring`                         | uuid 加路径                | 表格：`UUID`、`REMOTE`、`LOCAL`，短 UUID        |

`git-rola` 暂不进入这张表。是否跟随 `rola` 的主题，见待决项。

## 实施顺序

1. 在 `cli-theme` 里加角色层：`Role`、角色到颜色的映射、表格的 `Run` 支持角色、`short_hash` 和 `short_uuid` 的唯一实现。补单元测试。
2. 决定“待决项”一节，尤其是 UUID 长度和默认输出契约。
3. 改输出路径。先让默认人类输出不再经过默认模板，或者让模板支持渲染后的表格。这一步决定后面所有表格能不能落地。
4. 转换高频查询：`layout entries`、`vault ls`、`account ls`、`storage ls-*`、`vcs-index ls-*`、`inv-idx list`。
5. 转换单列列表和状态阅读块，统一短标识和角色色。
6. 改进度条：角色色、ASCII 降级、i18n 标签。布局不动。
7. 改测试。`tests/cli` 里解析默认文本的断言改用 `--json` 或 `--format`。给 `cli-theme` 的表格和角色补单元测试，覆盖空结果和宽字符。
8. 写文档。根帮助和 `rola docs` 说明三个通道、默认输出的不稳定性、短标识和完整值的出口。
9. 跑门禁。至少 `cargo ci fmt-check`、`i18n`、`test`、`clippy`、`doc`；提交前跑完整 `cargo ci check`。

## 已定与待决

已定：

| 编号 | 决定                                                     | 理由                                         |
| ---- | -------------------------------------------------------- | -------------------------------------------- |
| D1   | UUID 在默认输出里显示 8 位，接受 UUID 的命令接受唯一前缀 | 和哈希“显示什么就接受什么”一致               |
| D2   | 不加 `--full`                                            | `--json` 和 `--format` 已经是完整值的出口    |
| D3   | 英文表头大写，中文表头用翻译后的词                       | `gh issue list` 的观感，中文没有大小写       |
| D4   | 进度条标签用 `上传中`、`下载中`、`等待中`、`处理中`      | 12 列足够，和帮助页的语言一致                |
| D5   | `git-rola` 暂不进入这套视觉，文档写明边界                | 它是 git 的子命令，纯文本面是有意的          |
| D6   | 默认输出正式声明为不稳定，脚本用 `--json` 或 `--format`  | 表格和颜色可以自由改，不需要迁就解析脚本     |
| D7   | 表格和列表里的存储键用裸十六进制，单值命令保留现有前缀   | 前缀是存储方式的说明，表格里由列名和颜色承担 |

仍待决：无。实现中如果发现新接口问题，回到这里补一行，再改计划。

## 验收

- 在 Pretty、Simple、Text 三种主题下，表格列对齐，表头可读，颜色角色可区分。
- `--no-color` 下，所有信息仍然可读，状态靠标记，表头靠大写。
- `--lang zh-CN` 下，帮助、表格标题、空结果和进度条标签都是中文。
- 默认输出里的短标识可以粘回命令。7 位哈希今天可以，UUID 按 D1 接受唯一前缀。
- `--json` 和 `--format` 的字段、完整值和键名不变。
- 进度条在 `--no-progress` 下完全消失，在 JSONL 模式下不输出 ANSI。
- `cli-theme` 的表格单元测试覆盖每种角色、空结果和宽字符。
- `tests/cli` 不再依赖默认文本的字段顺序和颜色。
