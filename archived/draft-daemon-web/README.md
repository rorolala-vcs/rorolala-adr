# rola daemon --web 草稿

状态：页面形状与字段清单的静态样例。没有监听端口，没有路由，没有动任何 `app/`、`modules/` 代码。

样例文件：

| 文件                 | 作用                                         |
| -------------------- | -------------------------------------------- |
| `index.html`         | 三个主 tab 加条目 tab 的组合样例，数据是假的 |
| `style.css`          | 默认样式，cgit 风格，明暗两套配色            |
| `style-drafting.css` | 衬线与工程制图风，纸张与蓝图的明暗两套配色   |
| `style-retro.css`    | 复古印刷与终端风，奶油纸张与琥珀终端两套配色 |

直接用浏览器打开 `index.html`。tab 和明暗主题是纯 CSS。右上角有一个只属于草稿的 `draft style` 按钮，点一下循环切换默认、工程制图、复古三套样式表，这一段用小段 JavaScript。跨对象链接写的是真实路由的形状，静态打开时不会真的跳转。

## 标题与配置

页面上的标题分三层：

| 位置                | 内容                           | 来源与默认值                                       |
| ------------------- | ------------------------------ | -------------------------------------------------- |
| 产品名              | `rola daemon --web`            | 固定，写成带 CLI flag 的样子                       |
| 浏览器标题与 H1     | namespace 名，示例为 `example` | 默认取 namespace，可以被网站标题的配置覆盖         |
| H1 下的描述         | Vault 对自己的描述             | `vault.toml` 的 `[vault_config] vault_description` |
| 概要里的 vault name | Vault 的名称                   | `vault.toml` 的 `[vault_config] vault_name`        |

示例页直接把默认值写出来：

```toml
[vault_config]
vault_name = "Local Vault"
vault_description = "New Rola Vault"
```

网站标题的覆盖项还没有定名字，草稿里只记录“可以覆盖，默认是 namespace”，不先发明配置键。

## 数据来自哪里

| 显示内容                                       | 来源                                                |
| ---------------------------------------------- | --------------------------------------------------- |
| namespace、Vault 路径、是否可达                | `modules/daemon` 的 registry                        |
| Vault 名称、描述、管理员、绑定的 store         | `vault.toml` 的 `[vault_config]` 和 `[auth]`        |
| 模型版本                                       | `storage/rolast.toml` 与 `layout/model-version`     |
| 路径到 `Uuid` 的映射、条目字段、孤儿           | `modules/layout` 的 `Layout`、`Slot`、`MutableData` |
| 版本、变体、作者、消息、版本号、链、未合入变体 | `modules/vcs` 的索引，版本号由链推导                |
| 存储键、分块、manifest                         | `modules/storage`                                   |
| 树节点、文件内容键                             | `modules/tree` 的 `RLTN` 节点                       |
| 反向引用                                       | `modules/inverse-index`                             |

所有页面只调用已有的读路径，不新增 action。网页是 daemon 的第二个入口，不是新的协议层。

## 三个主 tab

| tab     | 结构                                                                                               |
| ------- | -------------------------------------------------------------------------------------------------- |
| Layout  | 一整棵 Layout 树，按缩进一次展开，不按目录逐层进入。每一行带 kind、owner、version 和说明。         |
| Members | 同样是一棵树，根是成员名和 `?`。成员下面是该成员持有的原 Layout 路径，`?/` 放没人持有的条目。      |
| Index   | 服务端的对象表，按类型分组：Versions、Variants、Creator 字符串、Message 字符串、存储对象、树节点。 |

Layout 树里的树条目直接标成 `tree`，文件条目标成 `file`。孤儿分两种列出：有条目没有路径，有路径没有条目。

Members 里，目录行只是路径上下文，不表示该成员持有这些目录。文件条目只出现在它自己的 holder 下面，目录条目按自己的 owner 出现在对应的成员或 `?/` 下。`?/` 是没人持有的条目，不是错误。

Index 是对象视角，不是路径视角。一个 hash 属于哪一类、被谁引用、能跳到哪个页面，都在这里回答。短前缀在唯一时解析成完整 hash。

## 条目页

点击 Layout 或 Members 树里的条目，进入条目页。条目页顶部再有三个 tab：

| tab      | 内容                                                                                                         |
| -------- | ------------------------------------------------------------------------------------------------------------ |
| Entry    | 路径、`Uuid`、kind、owner、version、description、preference、内容键或树根键                                  |
| Versions | 从根版本到当前版本的编号链、变体、作者、消息、base、join、未合入变体                                         |
| Tree     | 树条目的根节点、子节点、文件内容键和条目形状。文件条目的 Tree tab 在样例里保留为空状态，真实渲染可以隐藏它。 |

版本号不落盘，要从版本往根走才能算出来。页面显示编号时要在 daemon 侧缓存，不能让每次请求重复回溯。根版本不画进链，`V0` 是第一个真实版本。

## 路由形状

主 tab 与条目 tab 都能用路径表达，静态样例用 `?view=` 只是演示。

| 路由                             | 页面                  |
| -------------------------------- | --------------------- |
| `/`                              | 机器与 namespace 列表 |
| `/<ns>/`                         | Layout tab            |
| `/<ns>/members/`                 | Members tab           |
| `/<ns>/index/`                   | Index tab             |
| `/<ns>/index/versions/<hash>/`   | 版本对象              |
| `/<ns>/index/variants/<hash>/`   | 变体对象              |
| `/<ns>/index/creators/<hash>/`   | Creator 字符串        |
| `/<ns>/index/messages/<hash>/`   | Message 字符串        |
| `/<ns>/index/objects/<hash>/`    | 存储对象              |
| `/<ns>/index/trees/<hash>/`      | 树节点                |
| `/<ns>/entries/<uuid>/`          | 条目 Entry tab        |
| `/<ns>/entries/<uuid>/versions/` | 条目 Versions tab     |
| `/<ns>/entries/<uuid>/tree/`     | 树条目的 Tree tab     |

## 启动参数

```sh
rola-daemon [--web|--no-web] [--css <FILE>]
```

| 参数           | 作用                                                                  |
| -------------- | --------------------------------------------------------------------- |
| `--web`        | 本次运行启动 HTTP 监听，即使 preference 里的 `web.web` 是 `false`。   |
| `--no-web`     | 本次运行不启动 HTTP 监听，即使 preference 里的 `web.web` 是 `true`。  |
| `--css <FILE>` | 本次运行把 `FILE` 作为样式覆盖表，等价于临时改 `web-style-override`。 |

`--web` 和 `--no-web` 是同一件事的两面，不写时由 preference 决定。`--port` 仍然是 daemon 协议端口，web 用另一个端口，即 `web-http-port`。

`--css` 只在 web 启动时有意义。它命名的文件在启动时读取，文件读不到就按启动失败处理，不回退到内嵌样式。`--css` 不写时由 `web-style-override` 决定。

## Preference schema

web 作为 daemon preference 的一节：

```toml
[web]
web = false                 # 默认关
web-http-port = 7718
web-style = "default"       # default | drafting | retro
web-style-override = ""     # 留空，也可以指定具体的 css 文件
```

| 键                       | 类型    | 默认      | 含义                                              |
| ------------------------ | ------- | --------- | ------------------------------------------------- |
| `web.web`                | bool    | `false`   | 是否随 daemon 启动 HTTP 监听。                    |
| `web.web-http-port`      | integer | `7718`    | HTTP 监听端口，与协议端口 `--port` 分开。         |
| `web.web-style`          | string  | `default` | 内嵌样式，接受 `default`、`drafting`、`retro`。   |
| `web.web-style-override` | string  | 空        | 在嵌入式样式之后加载的额外 CSS 文件，空表示不加。 |

优先级：

| 设置     | 运行参数              | preference                                 |
| -------- | --------------------- | ------------------------------------------ |
| 是否启用 | `--web` 或 `--no-web` | `web.web`                                  |
| 样式     | `--css`               | `web-style-override`，再回退到 `web-style` |
| 端口     | 暂无                  | `web-http-port`                            |

`web-style-override` 是覆盖表，不是替代表：先发内嵌样式，再发这个文件，所以它可以改 CSS 变量和规则。`--css` 给出的文件也一样叠在内嵌样式之后。

实现上要注意，当前 preference schema 的 `PreferenceKind` 只有 `Bool`。`web-http-port` 需要整数，`web-style` 需要字符串或枚举，`web-style-override` 需要字符串，所以 `modules/daemon/build.rs` 里的生成器和 `preference_schema.rs` 要一起扩展，`cfg` 的写入与检查也跟着走。

完整键名是 `web.web`，读起来重复。如果你想换个名字，可以把字段改成 `enabled`，序列化为 `web.enabled`。草稿先按你给的 `web` 写。

## 硬边界

- **只读。** 所有写动作仍然走 CLI，网页不提供表单提交。
- **不碰私钥。** `keys/` 目录不出现在任何页面，也不出现在错误信息里。
- **内容字节默认不发送。** 页面只给 hash 和大小。要下载内容需要单独的决定和单独的开关，草稿不假设它存在。
- **没有时间。** `Version`、`Variant`、`Creator`、`Message` 都不存时间，所以页面不显示提交时间，也不伪造。
- **`mine` 需要身份。** 匿名网页只能显示 `free` 和 `held by <account>`，判断不了“这是我拿的”。要做 `mine` 就得先决定认证方式。
- **数字要缓存。** 版本号每读一次都要走链，Index 页列出大量版本时要在 daemon 侧缓存编号。
- **大列表分页。** Layout 和存储都可能很大，树按需展开或分页，不能一次渲染全部节点。

## 样式与主题

三套样式表，每套都有明暗两套配色，颜色全部走 CSS 变量：

| 样式     | 观感                                                             |
| -------- | ---------------------------------------------------------------- |
| 默认     | 中性等宽，细边框，当前这套 cgit 风格                             |
| 工程制图 | 衬线正文，网格纸背景，双线边框，大写标签，蓝图上用浅蓝线         |
| 复古     | 打字机等宽，粗边框和偏移阴影，奶油纸张上是棕色，暗色下是琥珀终端 |

草稿里的三套样式对应 `web-style` 的三个值：

| draft style 按钮 | `web-style`      | 文件                                       |
| ---------------- | ---------------- | ------------------------------------------ |
| default          | `default`        | `style.css`                                |
| drafting         | `drafting`       | `style-drafting.css`                       |
| retro            | `retro`          | `style-retro.css`                          |
| 外部文件         | 不用 `web-style` | `web-style-override` 或 `--css` 命名的文件 |

- 默认跟随 `prefers-color-scheme`。
- 明暗切换用两个单选按钮加 `:has()`，纯 CSS。
- 样式切换用右上角的 `draft style` 按钮，这个按钮只在草稿里存在，真实服务端改用 `web-style` 和 `web-style-override`。
- 真实服务端同时接受 `?theme=light` 与 `?theme=dark`，直接给 `<body data-theme="...">` 赋值，这样不依赖 `:has()`，也能被缓存成两个版本。

## 待决定

1. **认证。** 默认只绑 loopback、只读、无认证，是不是够？如果网页要对局域网开放，是用 token、还是复用账号密钥、还是只允许管理员？
2. **内容字节。** 要不要提供 `?raw` 下载？如果提供，按 `Uuid` 还是按存储键，要不要权限？
3. **网站标题的覆盖键。** 放在 `[vault_config]` 旁边，还是像 `[web]` 这样单独一节？
4. **嵌套 Vault。** 根 Vault 的 `vaults/` 在网页里是单独 namespace，还是合成一个只读视图？
5. **搜索。** 路径、`Uuid`、hash 前缀、作者、消息分别支持到什么程度？谁是搜索的后端，逆索引还是线性扫描？
6. **分页与缓存。** 每页多少条，`ETag` 用什么，版本号缓存放在 daemon 进程内还是复用逆索引。
7. **多 namespace 的根路径。** `/` 列机器，还是默认跳到 `localhost`？
8. **i18n。** 页面文字先只做英文，还是同时进 `en` 与 `zh-CN` 两套。
9. **绑定地址。** `web-http-port` 只说了端口，没说绑哪个地址。默认只绑 loopback，还是让 preference 再出一个 `web-bind`？
10. **web 端口要不要运行参数。** 目前只有 `web-http-port`，没有 `--web-port`。临时改端口是走 `--css` 那样的运行参数，还是只改 preference？
11. **`--css` 不带 `--web`。** 是拒绝，还是自动打开 web？草稿目前只在 web 启动时读它。
12. **`web.web` 的键名。** 完整键是 `web.web`，要不要改成 `web.enabled`。

## 下一步

1. 先确认三个主 tab、条目三 tab、标题映射，以及 `[web]` 四个键。
2. 扩展 preference schema 的 `PreferenceKind`，让整数和字符串也能生成、列出、写入和检查。
3. 在 daemon 里加一个只读 HTTP 监听，复用现有读路径，不新增 action。
4. 把样例的表格拆成模板，接真实 Layout 与索引。
5. 用 `tests/daemon` 或新的 suite 检查路由、状态码和只读性。
