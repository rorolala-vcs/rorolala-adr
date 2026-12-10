---
base-commit: 610c3d8
date: 2026-12-04
work-on: wip/root-tree
---

# 根部树对象与本地 refs（root tree and local refs）

## Goal

让 Workspace 根成为一等树对象，并给只在本地存在的树一个名字。`rola bring <TREE> .` 可以接管根；`tree init --set-name` 在 `.rola/info/tree/current` 写下当前树的名字；`sync` 建立上游条目后创建 `.rola/info/tree/refs/<name>`；`rola tree refs` 列出 refs，`set-refs` 创建或移动，`rm-refs` 删除；之后 `rola retrack . <ref>` 切换追踪，`rola status .` 把 refs 画成胶囊，`rola pack --garbage-collect` 把 refs 当作根。refs 只存在于本地，绝不进入上游。

## 现状

以下事实来自当前树，步骤中的改动都以它们为起点。

- 根树已经在本地可用。`rola tree init . --force` 写 `.rola-tree` 和暂存区，`rola tree add .` 暂存工作，`rola track .` 在 `LayoutPath::root()` 建立树条目（`src/write/track.rs:2339`，`:2507`）。集成测试 `tests/tree/src/main.rs:941` 覆盖了 `tree init .`、`tree add .`、`track .` 和 `status .`。
- `rola status` 在根树内走树的状态（`app/cli/rola/src/cmd_status.rs:1182`），`rola status .` 把根解析成 `LayoutPath::root()` 并读取树条目的版本链（`app/cli/rola/src/cmd_status.rs:857`）。
- `rola retrack .` 和 `rola tweak .` 目前不可用。两者都经过 `src/write/path.rs:42` 的 `local_path`，该函数把空相对路径当作 Workspace 之外并返回 `PathRefusal::OutsideWorkspace`（`:53`）。`cmd_retrack.rs:643` 和 `cmd_tweak.rs:326` 原样接收这个拒绝。`tree_above`（`src/write/retrack.rs:2353`）对根路径也返回 `None`，所以根树的 Workspace ignore 规则会被漏掉。
- `rola sync` 目前无法为根树建立远程条目。`create_remote_path`（`src/write/sync.rs:48`）用 `LayoutPath::new(local_path.as_str())` 读本地路径，而根路径的 `as_str()` 是空串，`LayoutPath::new("")` 被拒绝，于是 `planned_path` 为 `None`。`sync_apply.rs:916` 的 `Kind::Create` 分支遇到 `planned_path` 为 `None` 时直接跳过，没有说出原因。
- `rola bring <TREE> .` 目前不会把树放到根。`destination`（`src/write/bring.rs:1632`）把根上的 `.` 读成 `Destination::Under("")`，`landing`（`:1691`）保留远程路径，所以 `main` 仍落在 `main`。远程根树（路径为空）则在 `landing` 里被 `LayoutPath::new("")` 拒绝，`resolve`（`:1417`）以 `Refusal::Unnamed` 结束。两种情况都不是根接管。
- `rola hold .` 和 `rola giveup .` 已经能处理根树。`src/write/ownership.rs:324` 的 `expand` 先用 `Tree::locate` 找树，再用 `Tree::layout_path`（`modules/tree/src/tree.rs:136`）取根路径，根本身就是保留路径。
- `status .` 的历史图已经能画来源胶囊，`app/cli/rola/src/graph.rs:482` 的 `source_of` 和 `:867` 的绘制负责 `(LOCAL:PATH)`、`(VAULT:PATH)` 这类标签。refs 还没有接进去。
- GC 的根目前是 Layout 条目和 store 记录的其他地点。`src/gc.rs:204` 只把 `layout.entries()` 的版本放进队列，`app/cli/rola/src/cmd_pack/gc.rs:314` 的 `connected_live` 也只读连接地点的 Layout 与索引。refs 还没有加入可达性闭包。

## Decisions

| Decision                    | Value                                                                                                                                    | Why                                                                                                            |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `current` 文件              | `./.rola/info/tree/current`，一行，内容是尚未建立上游的 UUID 的临时名字                                                                  | 新 UUID 在 Vault 上还没有路径，需要一个名字；sync 成功后失效但不删除。                                         |
| 本地 refs 目录              | `./.rola/info/tree/refs/<name>`，名字里的 `/` 原样还原成目录层级                                                                         | ref 名是本地标签，路径层级让 `feature/dev` 这样的名字自然落成 `refs/feature/dev`。                             |
| ref 文件内容                | 一行 `<uuid> <hash-cache>`                                                                                                               | ref 的目标是 UUID；hash 是这个 UUID 当前对象的缓存。本地条目不在 Layout 时，owner 取当前账户，描述从树结构读。 |
| `tree init --set-name`      | 只写 `current`，不写 ref                                                                                                                 | 这时还没有 UUID，ref 要等 sync 建立上游条目后才能写。                                                          |
| `track .`                   | 不创建 ref；更新根 UUID 的所有 ref 的 hash 缓存                                                                                          | ref 在 sync 成功后才建立；track 只让已有 ref 跟上 UUID 的版本。                                                |
| `sync`                      | 读 `current` 创建上游条目；成功后创建 `refs/<current>`；`current` 失效但不删除；更新根 UUID 的 ref 缓存                                  | ref 是上游建立后的本地标签；current 只负责第一次命名。                                                         |
| `retrack <ref>`             | 切到 ref 的 UUID 与解析出的版本；不碰 `current`                                                                                          | ref 已经指向已知 UUID；current 只用于未建立上游的新 UUID。                                                     |
| `retrack .` 版本移动        | 更新根 UUID 的所有 ref 的 hash 缓存；不碰 `current`                                                                                      | ref 的目标是 UUID，版本变化时缓存跟随。                                                                        |
| `retrack --fork --set-name` | 只写 `current=<name>`，不创建 ref                                                                                                        | 新 UUID 还没有上游；sync 成功后才有 ref。                                                                      |
| `bring <TREE> .`            | 创建 `refs/<name>` 指向被带入的 UUID；name 默认是远程 Layout 路径，`--set-name <NAME>` 覆盖；不碰 `current`                              | UUID 与上游已经存在，ref 直接可用。远程根树没有路径，必须给 `--set-name`。                                     |
| 同名 ref                    | `write_ref` 覆盖同名文件，旧 UUID 失去这个名字                                                                                           | 这是 branch 移动的语义；旧树没有别的 ref 时，GC 之后可以被回收。                                               |
| 根树模式的作用对象          | 只作用于 Rola Workspace，不是 git worktree；只保留 `.rola` 与 `.rola-tree`                                                               | `.git` 不保护。提示必须说明目录下全部内容会被删除、本地 Layout 会清空、所有编辑会消失。                        |
| `tree init` 在根上          | 与 `bring .` 同一件事：删除全部工作、清空 Layout、建立空根树；两者用同一个破坏性提示                                                     | 两者都把 Workspace 切换到根树模式。根上必须给 `--set-name`。                                                   |
| 解析顺序                    | refs -> UUID -> version -> path                                                                                                          | 用户指定的顺序。ref 名可以长得像 UUID 或 hash，ref 优先。                                                      |
| ref 的类型                  | 只允许树 UUID。ref 的 UUID 在 Layout 里是文件，或 ref 的缓存版本读不出树结构，都是错误                                                   | ref 是树的标签，不是文件的标签。强行把文件 UUID 写进 ref 必须在求解时失败。                                    |
| GC                          | refs 加入可达性闭包，连接地点是 Workspace 时也读它的 refs                                                                                | 本地独有树的链只被 ref 指着，GC 不读 ref 就会把它删掉。                                                        |
| `status .` 胶囊             | 未上游的 `current` 画 `(current:<name>)`；已上游的 ref 画 `(ref:<name>)`                                                                 | current 是临时名，ref 是建立上游后的本地标签。                                                                 |
| 退出码                      | 沿用 `EC_ERR_TREE_ARGUMENT`（94）、`EC_ERR_LAYOUT`（190）、`EC_ERR_RETRACK_ARGUMENT`（251）、`EC_ERR_BRING`（240）、`EC_ERR_SYNC`（230） | 一个字节的空间已经接近用尽，每个失败已经有对应主题。                                                           |
| 根接管的 undo               | 不写 journal，帮助文本说明不可撤销                                                                                                       | 未记录的文件在 store 里没有内容可恢复，只恢复一半的 undo 比没有更危险。                                        |

## 命令映射

| git 操作                           | rola 命令                                         | 当前状态                                            |
| ---------------------------------- | ------------------------------------------------- | --------------------------------------------------- |
| `git init`                         | `rola init`                                       | 已存在（`app/cli/rola/src/cmd_init.rs`）。          |
| `git remote add ...`               | `rola bind rola://...`                            | 已存在（`app/cli/rola/src/cmd_bind.rs`）。          |
| 克隆一棵树到根                     | `rola bring main .`                               | 本计划 S7 新增根接管。                              |
| `git status`                       | `rola status`                                     | 根树内已显示树状态。                                |
| `git log`                          | `rola status .`                                   | 已按根条目的版本链显示；S10 追加 refs 胶囊。        |
| `git add` / `git rm` / `git reset` | `rola tree add` / `tree rm` / `tree reset`        | 已存在，根树直接可用。                              |
| `git commit`                       | `rola track .`                                    | 已存在；S4 让根树提交同时写 ref。                   |
| `git push` / `git pull`            | `rola sync`                                       | 已存在；S6 用 `current` 到 ref 的关联建立根树条目。 |
| `git fetch`                        | `rola fetch`                                      | 已存在，拉 Layout 和索引，不拉内容。                |
| `git reset` 版本                   | `rola retrack .`                                  | 本地根路径解析由 S2 补齐。                          |
| `git checkout <branch>`            | `rola retrack . <UUID>` 或 `rola retrack . <REF>` | 根路径由 S2 补齐，ref 解析由 S5 补齐。              |
| `git checkout -b dev`              | `rola retrack . --fork --set-name dev`            | S5 新增：只写 `current`，sync 后才有 ref。          |
| `git branch`                       | `rola tree refs`                                  | S8 新增：列出或增加本地 ref。                       |
| `git branch -d`                    | `rola tree rm-refs`                               | S8 新增。                                           |
| `git branch -f`                    | `rola tree set-refs`                              | S8 新增。                                           |
| 获得编辑权                         | `rola hold .`                                     | 已存在，根树经 `Tree::layout_path` 展开。           |
| 让出编辑权                         | `rola giveup .`                                   | 已存在，同上。                                      |

## Steps

### S1. 定义 `current` 与本地 refs 的存储

- **Files**: `utils/constants/src/lib.rs:105`，新文件 `src/tree_refs.rs`，`src/lib.rs` 的模块列表，新文件的 `mod tests`
- **Change**:
  - 增加 `pub const WORKSPACE_TREE_CURRENT_FILE: &str = "./.rola/info/tree/current";` 与 `pub const WORKSPACE_TREE_REFS_DIR: &str = "./.rola/info/tree/refs/";`。
  - 新 `src/tree_refs.rs`，放在根模块而不是 `src/write/` 下，因为 `src/gc.rs` 也要读 ref，而 `gc` 不应依赖 `write`。公开：
    - `pub enum RefError { Io(String), Malformed { path: String }, Name(RefNameError) }`，带 `Display`；`write` 和命令各自映射到自己的错误类型。
    - `RefName`，一个路径形状的本地名字。规则与 `LayoutPath::new` 相同，允许 `/` 分层，拒绝空名、`.`、`..`、绝对路径和以 `@` 开头的名字。`RefName::new(text)` 返回 `Result<Self, RefNameError>`，错误变体 `Empty`、`Shape`、`Reserved`。
    - `pub struct TreeRef { pub name: RefName, pub id: Uuid, pub cached: Blake3Hash }`。`id` 是 ref 的目标；`cached` 是这个 UUID 当前对象的缓存，不是 ref 的指向。
    - `pub fn current(root: &Path) -> Result<Option<RefName>, RefError>`，读 `current`，去掉行尾空白，空文件视为没有。
    - `pub fn write_current(root: &Path, name: &RefName) -> Result<(), RefError>`，创建 `.rola/info/tree/` 并写入一行。
    - `pub fn clear_current(root: &Path) -> Result<(), RefError>`，删除 `current`，`NotFound` 视为成功。
    - `pub fn refs(root: &Path) -> Result<Vec<TreeRef>, RefError>`，递归读 `refs/` 下的每个文件，名字由相对路径用 `/` 拼成；跳过目录本身。
    - `pub fn ref_by_name(root: &Path, name: &RefName) -> Result<Option<TreeRef>, RefError>`。
    - `pub fn write_ref(root: &Path, tree_ref: &TreeRef) -> Result<(), RefError>`，创建父目录并写一行 `<uuid> <hash-hex>`。
    - `pub fn remove_ref(root: &Path, name: &RefName) -> Result<(), RefError>`，留给后面的 refs 编辑；本计划只有测试使用。
  - 文件格式：一行，两个空格分隔的字段。UUID 用 `Uuid::from_str`，hash 用 `Key::from_str`。坏文件返回 `RefError::Malformed`。调用 `write` 的地方把 `RefError` 映射成 `WriteError::Tree` 或 `WriteError::Precondition`，命令映射成自己的错误。
  - 单元测试：`current` 往返与清空、嵌套 ref 名落到目录、坏行被拒绝、空 refs 目录返回空列表。
- **Verify**: `cargo test -p librororala --lib write::tree_refs`
- **Status**: done 2026-12-05

### S2. 让 `.` 和 `tree_above` 认得出根树

- **Files**: `src/write/path.rs:42`，同文件 `mod tests:123`，`src/write/retrack.rs:2353`，同文件 `mod tests`
- **Change**: `local_path` 在 `strip_prefix` 得到空相对路径时返回 `LayoutPath::root()`，不再落到 `LayoutPath::from_relative` 的 `OutsideWorkspace`。文档改为说明根是 Workspace 内的保留路径。`tree_above` 在 `path.is_root()` 时检查根条目，根条目是树就返回根路径；否则根树的 `read_by` 会拿到空规则集，`retrack` 就漏掉 Workspace 的 ignore 规则。`collapse`、`cut` 和 `tweak` 随后经过 `tree_above`，在根条目是树时作用在根树上。
- **Verify**: `cargo test -p librororala --lib write::path`，`cargo test -p librororala --lib write::retrack`
- **Status**: done 2026-12-05

### S3. 根树模式：`tree init` 删除工作并建立空根树

- **Files**: `app/cli/rola/src/tree/cmd_tree_init.rs:30`，`:53`，`:69`，`:97`，`:157`，`src/write/tree_init.rs:175`，`app/cli/rola/i18n/cmd_tree.yml:187`，`tests/tree/src/main.rs:954`
- **Change**:
  - 在 `src/write/tree_init.rs` 增加 `pub fn clear_root(workspace: &Workspace, layout: &Layout) -> Result<usize, WriteError>`：删除根目录下除 `.rola` 与 `.rola-tree` 之外的每个条目，收集 Layout 条目并在一个 batch 里全部 `remove_entry`，返回删除的路径数。这个函数由 `tree init` 根模式与 `bring .` 共用。
  - 增加 `ARG_SET_NAME`，`StateTreeInit` 增加 `set_name: Option<String>`。
  - `handle_tree_init` 在 `plan_at` 之后判断 `plan.is_root`。根上先校验 `set_name`：缺失返回 `ErrorTreeInitNameRequired`（94），`RefName::new` 失败返回 `ErrorTreeInitName`（94）。非根给了 `--set-name` 返回 `ErrorTreeInitNameNotRoot`（94）。
  - 根上打印 `root_mode.confirm`，它是与 `bring .` 共用的破坏性提示，说明会删除目录下全部内容、清空本地 Layout、所有编辑消失、只保留 `.rola` 与 `.rola-tree`，并且不可撤销。终端询问，`--force` 跳过；拒绝返回 `ErrorTreeCancelled`（94）。
  - 根上调用 `clear_root`，再 `Staging::ensure_store` 建立空根树，最后 `tree_refs::write_current(held.get_root(), &name)`。`ResultTreeInit` 增加 `name` 与 `cleared`，根上渲染 `tree.init.result_root`、`tree.init.result_root_name`、`tree.init.result_cleared`；`collapsed` 在根上为 0。
  - `init` 的根模式在 `!force` 时返回 `WriteError::Precondition`，这是 C ABI 的安全网；CLI 先确认再传 `force`，不会渲染成独立错误。
  - 非根保留现有的折叠行为：`tree init DIR` 把已记录文件折叠进第一个版本，不删除未记录文件，提示仍是 `tree.init.confirm_collapse`。
  - `complete_tree_init` 接收 `ShellContext`，正在填 `--set-name` 时返回 `suggest!()`，否则保持 `Suggest::file_comp()`。
  - `tree_init` 的 `///` 文档说明根上会删除全部工作并建立空根树，`# Errors` 列出新错误。
  - 更新 `tests/tree/src/main.rs:954`：先写 `a.psd`，执行 `tree init . --force --set-name root`，断言 `a.psd` 已被删除、`.rola/info/tree/current` 为 `root`、`.rola-tree` 存在、Layout 为空。再写一个新文件，`tree add .`、`track .`，断言根条目记录。添加一个没有 `--set-name` 的根工作区，断言退出 94 与 `--set-name` 文本；添加一个没有 `--force` 且拒绝确认的根工作区，断言工作未被删除。
- **Verify**: `cargo ci i18n`，`cargo ci integration-test`
- **Status**: done 2026-12-05

### S4. `track .` 让已有 ref 的缓存跟上根 UUID

- **Files**: `src/write/track.rs:2329`（`commit_tree`），`src/tree_refs.rs`，同文件 `mod tests`，`tests/tree/src/main.rs:941`
- **Change**:
  - `tree_refs` 增加 `pub fn update_cached_version(root: &Path, id: Uuid, version: Blake3Hash) -> Result<usize, RefError>`：遍历 refs，把 UUID 等于 `id` 的每一项的 hash 缓存改成 `version`，保留 name，返回更新了几项。
  - `commit_tree` 在版本写定、Layout 条目提交、`tree.write_local_id(entry_id)` 之后，如果 `path.is_root()`，调用 `update_cached_version(tree.workspace_root(), entry_id, *version_key.digest())`。新建条目时还没有 ref，这次调用更新零项；已有 ref 的根树在提交新版本后缓存跟上。
  - 树没有新版本时也要更新缓存：`commit_tree` 有两条提前返回的路径，一条是 staged/description 都没有，一条是结构未变。两条都要在返回前调用同一个更新，保证 ref 缓存与根条目一致。把更新提成一个本地闭包，三条出口共用。
  - 只在 `layout.dir()` 是 Workspace 自己的 Layout 时更新 ref；Vault 的只读副本不写本地 ref。更新失败返回 `WriteError::Tree`，原因带上 ref 路径。
  - `track` 不创建 ref，也不改 `current`；ref 在 `sync` 成功后才创建。
  - 集成测试：`tests/tree` 的 `root_tree` 在 `track .` 之后断言 `.rola/info/tree/refs/` 还没有 `root`；`tests/cli` 的 Vault 场景在 `sync` 之后断言 `refs/root` 新建，再 `track .` 一次断言缓存版本跟到新版本。
- **Verify**: `cargo test -p librororala --lib write::track`，`cargo test -p librororala --lib tree_refs`，`cargo ci integration-test`
- **Status**: done 2026-12-05

### S5. `retrack` 先解析 refs；fork 只写 `current`

- **Files**: `src/write/retrack.rs:584`，`:965`，`:2054`，`:2516`，`:2880`，`app/cli/rola/src/cmd_retrack.rs:189`，`:302`，`:643`，`:1281`，`app/cli/rola/i18n/cmd_retrack.yml`，`tests/tree/src/main.rs:941`
- **Change**:
  - `EntryTarget` 增加 `Ref(TreeRef)`。`recording_of` 增加 `refs: &[TreeRef]` 参数，先按 `name` 精确匹配；匹配到就返回 `Recording::Entry(EntryTarget::Ref(tree_ref))`。没有匹配才继续数字、UUID、hash、路径。`cmd_retrack` 和库内 `retrack_path` 都从 Workspace 读 refs 后传入。
  - `retrack_tree_entry` 处理 `EntryTarget::Ref`：
    - 如果 ref 的 UUID 在本地 Layout 或已跟踪 Vault 的 Layout 里是 `File`，返回 `RetrackRefusal::RefNotTree`。
    - 解析版本：UUID 在本地 Layout 或 Vault 的 Layout 里时用条目的版本，并调用 `update_cached_version` 把 ref 缓存对齐；不在时用 ref 的缓存版本。
    - 用解析出的版本读树结构；读不出结构也返回 `RefNotTree`。
    - 根条目的数据用三处来源依次重建：本地 Layout 的条目、已跟踪 Vault 的条目、当前账户（没有账户时为 None）+ 版本结构里的描述 + 空 preference，最后 `.with_kind(Tree)`。
    - 写回工作区、baseline、`write_local_id`，并把根条目切到 ref 的 UUID 与版本。切换不碰 `current`；`current` 只服务还没有上游的新 UUID。
  - `retrack_tree_fork` 返回的 `RetrackedTree` 增加 `id: Uuid`。CLI 的 `moved_state` 读到它后，如果 `--set-name` 给了名字，只调用 `tree_refs::write_current(name)`，不创建 ref。ref 在 `sync` 成功后才出现。current 写入失败返回 `ErrorRetrackRefWrite`（250）。
  - 版本形式的 `retrack .`（不是 fork，也不是 entry target）成功后，调用 `update_cached_version` 更新根 UUID 的所有 ref 缓存；不碰 `current`。
  - refs 与 `current` 只在 Layout 是 Workspace 自己的 Layout 时读写；`chosen` 返回 Vault 的只读副本时，refs 不参与解析，`--set-name` 拒绝。
  - 校验顺序：`--set-name` 没有 `--fork` 时返回 `ErrorRetrackSetName`（251）；`--fork` 根树没有 `--set-name` 返回 `ErrorRetrackRootName`（251）；`--set-name` 但不是根树返回 `ErrorRetrackNameNotRoot`（251）；名字交给 `RefName::new`，失败返回 `ErrorRetrackName`（251）。
  - 新增 `ErrorRetrackRef`（`RefNotTree`、`Malformed`）用 251，`ErrorRetrackRefWrite` 用 250。`retrack` 的 `///` 文档和 `# Errors` 列出新错误。
  - 结果：`ResultRetrackTree` 增加 `name: Option<String>`；fork 渲染 `retrack.result_tree_name`，说明 sync 后才会建立 ref。
  - 测试：ref 名像 UUID 或 hash 时 ref 优先；ref 指向文件 UUID 时退出 251；fork 只写 `current`，`refs/` 仍为空；`tests/cli` 的 Vault 场景创建 ref 后，`retrack . <ref>` 切回旧树并恢复工作区，且不动 `current`。
- **Verify**: `cargo test -p librororala --lib write::retrack`，`cargo ci i18n`，`cargo ci integration-test`
- **Status**: done 2026-12-05

### S6. `sync` 建立上游条目，成功后创建 ref

- **Files**: `src/write/sync.rs:230`，`:308`，`src/write/sync_apply.rs:916`，`:1033`，`app/cli/rola/src/cmd_sync.rs:556`，`:802`，`app/cli/rola/i18n/cmd_sync.yml`，`src/tree_refs.rs` 的测试
- **Change**:
  - `plan`（`src/write/sync.rs:230`）读 `current`，把 `root_name: Option<RefName>` 传给 `local_entries`。`local_entries` 在 `local_path` 是根路径、`data.kind() == EntryKind::Tree`、`kept(Kind::Create, direction)` 时，`planned_path` 用 `current.as_str()`；没有 `current` 时为 `None`，由 apply 报告。sync 之前不需要 `refs/<current>` 存在，ref 正是这次 sync 成功后要创建的东西。
  - `sync_apply` 的 `Kind::Create` 分支在 `planned_path` 为 `None` 时不再 `continue`，而是 push `messages.no_name`。`Messages` 增加 `no_name` 与 `ref_not_written`，`cmd_sync` 用 `t!("sync.write_no_name")`、`t!("sync.write_ref_not_written")` 填充。
  - 远程 `Create` 返回 `Written` 且条目是根树时，`write_fetched_copy` 在写完远程副本后调用 `tree_refs::write_ref`，写 `TreeRef { name: current, id: root uuid, cached: 本地版本 }`。ref 写入失败时 push `messages.ref_not_written`。ref 的名字就是上游创建时用的路径名。
  - `sync` 不删除 `current`。上游条目建立后 `current` 失效，因为根 UUID 已经在 Vault 的 Layout 里；文件按用户要求保留。之后 `retrack <ref>` 不再依赖 `current`。
  - 如果根条目已经不是 `Create`（远程已经有这个 UUID），`current` 原样保留并视为失效；同步按 UUID 认条目。发送或接收改变了根条目的版本时，调用 `tree_refs::update_cached_version` 把根 UUID 的 ref 缓存对齐。
  - `render_result_sync_plan` 把空 `local_path` 显示为 `.`；当一条 `Create` 树没有 `planned_path` 时，在 stderr 打印 `sync.hint_root_name`。
  - 单元测试：根条目 + `current` 时 `planned_path` 是名字；没有 `current` 时是 `None`。集成测试：`sync` 成功后 `current` 还在，`refs/<current>` 新建，`status .` 画 `(ref:<current>)`。
- **Verify**: `cargo test -p librororala --lib write::sync`，`cargo ci i18n`，`cargo ci integration-test`
- **Status**: done 2026-12-05

### S7. `rola bring <TREE> .` 接管根并创建 ref

- **Files**: `src/write/bring.rs:142`，`:1382`，`:1777`，`app/cli/rola/src/cmd_bring.rs:177`，`:233`，`:327`，`:397`，`app/cli/rola/i18n/cmd_bring.yml:3`，`tests/cli/src/main.rs`
- **Change**:
  - 在 `src/write/bring.rs` 增加 `pub fn resolve_root_tree(remote: &Layout, layout: &Layout, reference: &str) -> Result<Wanted, Refusal>`。引用可以是 UUID、`.` 或 Vault 布局里的一个路径。只接受一个 `EntryKind::Tree` 条目，landing 是 `LayoutPath::root()`。新增 `Refusal::RootNotTree`、`Refusal::RootOccupied { uuid }`、`Refusal::RootMany`。根已经记录树时拒绝，提示用 `rola retrack . <UUID>` 或 `rola retrack . <REF>` 切换。
  - 增加 `pub fn root_dirty(workspace: &Workspace, layout: &Layout) -> Result<bool, WriteError>`。Layout 有任何条目、`Merging::read` 非空、`WORKSPACE_TWEAKING_DIR` 有文件、或根目录下除 `.rola`、`.rola-tree` 外还有条目，都算脏。`.git` 也算脏，因为这是 Rola Workspace，不是 git worktree。
  - 给 `bring_in` 增加 `mode: BringMode` 和 `force: bool`。`BringMode::RootTree` 在写入前，如果 `!force && root_dirty` 返回 `WriteError::Precondition`，这是 C ABI 的安全网。然后调用 `tree_init::clear_root` 删除受保护路径之外的工作并清空 Layout，再照常调用 `write_worktree`、`Staging::ensure_store`、`Tree::open`、baseline、`write_local_id`、`batch.create_file(id, data, &LayoutPath::root())`。
  - `BringRequest::run` 在 `to` 规范化后等于 Workspace 根、`refs.len() == 1`、`join.is_none()` 时走 `resolve_root_tree` 和 `BringMode::RootTree`，`force` 用 `common.force`。`rola_write_bring` 因此自动获得同一行为，答案仍是一个条目，`local_path` 为空；不新增 FFI 字段。
  - `cmd_bring` 在 `handle_bring` 中识别根目标。根目标要求恰好一个引用、没有 `--join`、没有 `--by-name`，否则返回 `ErrorBringRootOne`。解析出树后，先打印 `bring.root.confirm_intro`，再打印与 `tree init .` 共用的 `root_mode.confirm`；`--force` 跳过询问，没有终端则回答否，拒绝返回 `ErrorBringRootCancelled`。确认后把 `force` 传给 `bring_in`。根接管总是询问，不因根为空而跳过。
  - `bring .` 在接管成功后总是创建一个 ref。默认名字取 `remote.path_of(id)`，例如 `main`；`--set-name <NAME>` 覆盖它。远程根树没有路径，必须给 `--set-name`，否则返回 `ErrorBringRootName`。名字交给 `RefName::new` 校验，失败也返回 `ErrorBringRootName`。ref 指向被带入的 UUID，缓存版本是被带入的版本。`bring .` 不碰 `current`。
  - ref 写入失败返回 `ErrorBringRootRef`（240），文本说明根已经接管但 ref 没有写入。
  - 根接管不打开 journal，不写 `LayoutSnapshot`/`FileStates`，结果用新的 `ResultRootTree { uuid, version, vault, reference, ref_name }` 渲染 `bring.root.result`、`bring.root.result_ref` 和 `bring.root.result_use`。
  - 新增错误：`ErrorBringRootOne`、`ErrorBringRootNotTree`、`ErrorBringRootOccupied`、`ErrorBringRootCancelled`、`ErrorBringRootName`、`ErrorBringRootRef`。拒绝与取消用 `EC_ERR_BRING`（240），参数类用 `EC_ERR_BRING_ARGUMENT`（241）。库里的 `WriteError::Precondition` 是 C ABI 的安全网，CLI 先确认再传 `force`，不会渲染成独立错误。
  - 集成测试：在 `tests/cli/src/main.rs` 增加一个 `root_bring` 函数。用现有的本地 Vault 设置，在一个 Workspace 里把 `main` 目录做成树、`track`、`sync`；在第二个空 Workspace 里 `bind` 同一个 Vault，先放一个哨兵文件和 `.git/` 目录，执行 `bring main . --force`，断言根树标记存在、Layout 根条目存在、哨兵文件与 `.git` 都被删除、`refs/main` 存在、`current` 未被写入、`status` 干净、`status .` 画 `(ref:main)`。再执行 `bring main . --force --set-name dev`，断言 `refs/dev` 存在且 `refs/main` 仍在。对已有根树执行一次 `bring main . --force`，断言 `ErrorBringRootOccupied`。再在一个新 Workspace 里不加 `--force` 运行，断言在没有终端时被取消且没有删除。
- **Verify**: `cargo test -p librororala --lib write::bring`，`cargo ci i18n`，`cargo ci integration-test`
- **Status**: done 2026-12-05

### S8. refs 命令：`refs`、`rm-refs`、`set-refs`

- **Files**: 新 `app/cli/rola/src/tree/cmd_tree_refs.rs`，新 `app/cli/rola/src/tree/cmd_tree_rm_refs.rs`，新 `app/cli/rola/src/tree/cmd_tree_set_refs.rs`，`app/cli/rola/src/tree/cmd_tree.rs`（dispatcher 与帮助），`app/cli/rola/i18n/cmd_tree.yml`，`tests/tree/src/main.rs`，`tests/cli/src/main.rs`
- **Change**:
  - `rola tree refs`：只用于列出。列出 `current`（如果有效）与全部 refs，一行一项，格式 `name  uuid  short-hash`，按名字排序。给任何参数都返回 `ErrorTreeRefsArgument`（94）。
  - `rola tree set-refs <NAME> <UUID|REMOTE_PATH>`：创建或覆盖 `refs/<NAME>`。目标是 UUID 时在本地 Layout 或已跟踪 Vault 的缓存 Layout 里找；目标是 remote path 时在缓存 Layout 里找。缓存不在时返回 `ErrorTreeRefsNotCached`（94），帮助提示 `rola fetch`。目标必须是树；文件 UUID 返回 `ErrorTreeRefsNotTree`（94）。名字由调用者显式给出，所以没有“自动命名”分支。覆盖就是 branch 移动；旧 UUID 失去这个名字。
  - `rola tree rm-refs <NAME>`：删除一个 ref；名字不存在返回 `ErrorTreeRefsNotFound`（94）。删除只动 `.rola/info/tree/refs/<NAME>`，不碰 `current`，不碰其他 ref。
  - 三个命令都只在 Workspace 里工作，只读写 Workspace 自己的 Layout 的目标；Vault 的 Layout 只作为 remote path 与 UUID 的来源，不写回。三者都不碰 `current`。
  - `cmd_tree.rs` 的 `dispatcher!` 与帮助列出三个新词；每个命令都有 `#[command]`、`#[help]`、`#[metadata]`、`#[completion]`、`#[renderer]`。
  - 新错误：`ErrorTreeRefsArgument`（94）、`ErrorTreeRefsNotTree`（94）、`ErrorTreeRefsNotFound`（94）、`ErrorTreeRefsNotCached`（94）、`ErrorTreeRefsFailed`（99）。
  - 测试：在 `tests/tree` 里对一个本地记录的树执行 `set-refs dev <UUID>`、`refs` 列表、`retrack . dev`、`rm-refs dev`；对文件 UUID 执行 `set-refs bad <UUID>` 断言退出 94；`refs` 带参数断言退出 94。在 `tests/cli` 的 Vault 场景里用 remote path 执行 `set-refs main main`，断言列表有 `main`，GC 在 `--grace 0` 下保留它的链，`rm-refs main` 后再 GC 收集。
- **Verify**: `cargo ci i18n`，`cargo ci integration-test`
- **Status**: done 2026-12-05

### S9. GC 把 refs 加入可达性闭包

- **Files**: `src/gc.rs:186`（`live_of`），`src/write/collect.rs:212`，`:268`，`app/cli/rola/src/cmd_pack/gc.rs:142`，`:314`（`connected_live`），`src/tree_refs.rs`，`src/gc.rs` 的测试
- **Change**:
  - `live_of` 增加 `refs: &[TreeRef]` 参数。每个 ref 先验证它的版本能读出树结构，再以 `(version, EntryKind::Tree)` 入队；验证失败返回新的 `CollectFailure::Ref { name, reason }`，GC 不进行任何删除。没有 ref 的调用传空切片。
  - `src/write/collect.rs` 的 `plan_at` 与 `collect_at` 用 `Workspace::locate(directory)` 读 refs 并传入；Vault 或裸 store 传空切片。
  - `cmd_pack/gc.rs` 的 `collect` 读当前 Workspace 的 refs；`connected_live` 在读到连接的 Workspace 时也读它的 refs，并把闭包 absorb 进来。连接的 Vault 没有 refs。
  - `Live` 的文档更新：根是 Layout 条目、refs 和连接地点的 Layout/refs。
  - 测试：一个本地独有树由 ref 指向，`--grace 0` 的 GC 保留它的链；删除 ref 后再 GC，链被收集。一个 ref 指向文件 UUID 时 GC 以 `CollectFailure::Ref` 停止。一个连接 Workspace 的 ref 保护的链，在另一个地点发起 GC 时也被保留。
- **Verify**: `cargo test -p librororala --lib gc`，`cargo test -p librororala --lib write::collect`，`cargo ci integration-test`
- **Status**: done 2026-12-05

### S10. `status .` 把 refs 画成胶囊

- **Files**: `app/cli/rola/src/cmd_status.rs:502`（`chain_of_target`），`:589`（`sources_of`），`app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs`（`ResultVcsIndexLookback`），`app/cli/rola/src/graph.rs:482`（`source_of`），`:867`（绘制），`app/cli/rola/i18n/cmd_status.yml`
- **Change**:
  - `chain_of_target` 只在 Workspace 里读 refs 与 `current`。refs 只保留 UUID 等于所示树条目的项；ref 的目标是 UUID，所以胶囊画在根条目当前版本的行上，缓存版本只用于不在任何 Layout 里的 UUID。`current` 只在根 UUID 还没有上游条目（已跟踪 Vault 的 Layout 里没有它）时有效；这时把 `{ name: current, version: 根条目版本, current: true }` 加进 `ResultVcsIndexLookback` 的新字段 `refs: Vec<StatusRef>`。已有上游时 `current` 失效，不再追加。Vault 的 Layout 不画本地 refs 胶囊。
  - `graph::draw` 在画完来源胶囊后，按版本 hash 匹配这些名字，在行尾追加胶囊。`current: true` 写成 `(current:<name>)`，ref 写成 `(ref:<name>)`。多个名字用空格分开。`--json` 的行也带 `refs`。
  - 胶囊用现有 `Ink` 的 source 色调，不新增颜色。ref 名带 `/` 时原样显示。
  - ref 指向的版本不在显示的链里时不显示，`status` 不因此失败。ref 文件坏了时 `status` 以 `ErrorStatusRef` 失败并说出文件路径，退出码用 `EC_ERR_LAYOUT`（190）。
  - 测试：`tree init --set-name root`、`track .` 后，`status .` 的输出包含 `(current:root)`；`sync` 后变成 `(ref:root)`；`retrack . --fork --set-name dev` 后，`status .` 包含 `(current:dev)`，旧 `refs/root` 因为 UUID 不同不画在当前链上；`sync` 后变成 `(ref:dev)`；`retrack root` 后，`status .` 画 `(ref:root)`，失效的 `current=dev` 不画。
- **Verify**: `cargo ci i18n`，`cargo ci integration-test`
- **Status**: done 2026-12-05

### S11. 文档、changelog、交接构建与清理

- **Files**: `book/concepts/workspace.md:37`，`book/concepts/layout.md:68`，`dev/CHANGELOG-DETAILS.md`，`build/`（生成物）
- **Change**: 在两篇概念文档里各加一段，说明 Workspace 根可以是一棵树，根用 `.` 命名，本地 refs 在 `.rola/info/tree/refs/`，`current` 在第一次同步前命名根树。加载 `changelog-entry` skill，用 `cargo changelog` 记录 `rola bring <TREE> .`、`tree init --set-name`、`retrack --fork --set-name`、`retrack . <ref>`、`tree refs`/`rm-refs`/`set-refs`、`status .` 的 refs 胶囊和 GC 的 refs 根。运行 `cargo dev export-cli` 和 `cargo dev export-lib`，最后运行 `python dev/clean-up/clean-up-worktree.py`。
- **Verify**: `cargo ci i18n`，`cargo changelog --help`，`cargo dev export-cli` 与 `cargo dev export-lib` 的退出码为 0。
- **Status**: done 2026-12-05

## Verification

按改动涉及的步骤运行，不跑完整门禁。

1. `cargo ci fmt`：所有 Rust 改动。
2. `cargo ci i18n`：`cmd_tree.yml`、`cmd_track.yml`、`cmd_retrack.yml`、`cmd_bring.yml`、`cmd_sync.yml`、`cmd_status.yml` 的新 key。
3. `cargo ci test`：`src/tree_refs.rs`、`src/write/path.rs`、`src/write/retrack.rs`、`src/write/track.rs`、`src/write/sync.rs`、`src/write/bring.rs`、`src/gc.rs` 的单元测试。
4. `cargo ci clippy`：新函数、新枚举和命令状态字段。
5. `cargo ci doc`：新公开项需要文档，`missing_docs` 会检查。
6. `cargo ci integration-test`：`tests/tree` 和 `tests/cli` 的根树、refs、胶囊和 GC 场景。

不运行 `cargo ci generated`：本计划不新增退出码常量，也不新增 `#[lazyffi]` 符号。`RetrackedTree.id` 只在 Rust 侧使用，`WriteRetrack` 不增加字段，C 头文件不变。不运行 `dotnet-lint` 和 `dotnet-check`：没有 C# 改动。完整门禁在提交前按项目规则再跑。

## Out of scope

- 完整的 branch 编辑，比如批量 rename、reflog 和 ref 的移动历史。`refs`、`rm-refs`、`set-refs` 已在本计划 S8。
- reflog 或 ref 的移动历史。
- 一个 Workspace 多个可写 Layout。`current` 与 refs 是 Workspace 级的，本计划只服务 Workspace 自己的 Layout。
- 新增 `pull` 或 `push` 命令。`sync` 继续承担两个方向。
- 非根树的名字。非根树的 Layout 路径就是它的远程名字。
- 根接管的完整 undo。未记录文件没有 store 内容可恢复。
- 用 sync 发布一个落后版本。这不由本计划处理，提案在 `todo/draft-sync-force-up/README.md`。
- 在树扫描中默认排除 `.git`。本计划只保护它不被根接管删除。

## Revisions

| Date       | Base    | What changed                                                                                                                                   |
| ---------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-04 | 610c3d8 | 用 `current` 与 `.rola/info/tree/refs/` 取代单一的 `default-name`，加入 refs 解析、`tree refs`/`rm-refs`/`set-refs`、status 胶囊和 GC 可达性。 |

## User-facing text

以下是新增或修改的运行时文本，实现时照抄，不另行措辞。

| Key                                   | en                                                                                                                                                                        | zh-CN                                                                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `tree.init.help` usage line           | `{init} [DIR] [--force] [--set-name <NAME>]`                                                                                                                              | `{init} [目录] [--force] [--set-name <名称>]`                                                                         |
| `tree.init.help` flag                 | `(--set-name <NAME>) "Name the root tree when it first goes to a Vault"`                                                                                                  | `(--set-name <名称>) "根树第一次同步到保险库时使用的名字"`                                                            |
| `tree.init.err_name_required`         | "`--set-name` is required when the Workspace root is made a tree"                                                                                                         | "把工作区根变成树时必须给出 `--set-name`"                                                                             |
| `tree.init.err_name_required_help`    | "The root tree has no path of its own, so name it before its first sync"                                                                                                  | "根树没有自己的路径，请在第一次同步前给它一个名字"                                                                    |
| `tree.init.err_name_not_root`         | "`--set-name` is only for the Workspace root; `%{path}` already names this tree"                                                                                          | "`--set-name` 只用于工作区根；`%{path}` 已经是这棵树的名字"                                                           |
| `tree.init.err_name_not_root_help`    | "Run `rola tree init` without `--set-name` for a tree under the root"                                                                                                     | "根下的树不需要 `--set-name`，直接用 `rola tree init`"                                                                |
| `tree.init.err_name`                  | "`%{name}` cannot be a tree's name"                                                                                                                                       | "`%{name}` 不能作为树的名字"                                                                                          |
| `tree.init.err_name_help`             | "Give a name with at least one component, no `..`, and no leading `@`"                                                                                                    | "请给出至少一个组成部分、不含 `..` 且不以 `@` 开头的名字"                                                             |
| `tree.init.err_name_write`            | "The tree was made, but its name could not be written: %{cause}"                                                                                                          | "树已建好，但名字没有写入：%{cause}"                                                                                  |
| `tree.init.err_name_write_help`       | "Check that `.rola/info/tree/` is writable"                                                                                                                               | "请检查 `.rola/info/tree/` 是否可写"                                                                                  |
| `tree.init.result_root_name`          | "The root tree will go to the Vault as `%{name}`"                                                                                                                         | "根树将以 `%{name}` 这个名字同步到保险库"                                                                             |
| `root_mode.confirm`                   | "This deletes everything under the Workspace root, clears the local Layout, and all edits are lost. Only `.rola` and `.rola-tree` are kept. This cannot be undone. [y/N]" | "这会删除工作区根下的全部内容，清空本地布局，所有编辑都会丢失。只保留 `.rola` 和 `.rola-tree`。这一步不可撤销。[y/N]" |
| `tree.init.help` note                 | "At the Workspace root this clears the Layout and deletes all work; `--set-name` is required"                                                                             | "在根上会清空布局并删除全部工作；必须给出 `--set-name`"                                                               |
| `tree.init.result_root`               | "The Workspace root is an empty tree now; its first version is recorded by `rola track`"                                                                                  | "工作区根现在是一棵空树；第一个版本由 `rola track` 记录"                                                              |
| `tree.init.result_cleared`            | "%{count} paths under the Workspace root were deleted"                                                                                                                    | "工作区根下的 %{count} 个路径已删除"                                                                                  |
| `retrack.help` flag                   | ``(--set-name <NAME>) "Name the new root tree when `--fork` makes one"``                                                                                                  | ``(--set-name <名称>) "`--fork` 产生新的根树时给它一个名字"``                                                         |
| `retrack.err_set_name_fork`           | "`--set-name` needs `--fork`"                                                                                                                                             | "`--set-name` 必须与 `--fork` 一起使用"                                                                               |
| `retrack.err_set_name_fork_help`      | "A name belongs to the new Uuid a fork makes, so the two are given together"                                                                                              | "名字属于分叉产生的新 Uuid，因此两者要一起给出"                                                                       |
| `retrack.err_root_name_required`      | "The Workspace root is a tree, so `--fork` must give `--set-name`"                                                                                                        | "工作区根是一棵树，`--fork` 必须给出 `--set-name`"                                                                    |
| `retrack.err_root_name_required_help` | "The new root tree has no path of its own, so name it before its first sync"                                                                                              | "新的根树没有自己的路径，请在第一次同步前给它一个名字"                                                                |
| `retrack.err_name_not_root`           | "`--set-name` is only for the Workspace root; `%{path}` already names this tree"                                                                                          | "`--set-name` 只用于工作区根；`%{path}` 已经是这棵树的名字"                                                           |
| `retrack.err_name`                    | "`%{name}` cannot be a tree's name"                                                                                                                                       | "`%{name}` 不能作为树的名字"                                                                                          |
| `retrack.err_name_help`               | "Give a name with at least one component, no `..`, and no leading `@`"                                                                                                    | "请给出至少一个组成部分、不含 `..` 且不以 `@` 开头的名字"                                                             |
| `retrack.err_name_write`              | "The record moved, but the name could not be written: %{cause}"                                                                                                           | "记录已移动，但名字没有写入：%{cause}"                                                                                |
| `retrack.err_ref_not_tree`            | "Ref `%{name}` names a file, not a tree"                                                                                                                                  | "引用 `%{name}` 指向的是文件，不是树"                                                                                 |
| `retrack.err_ref_not_tree_help`       | "Point the ref at a tree Uuid and a tree version"                                                                                                                         | "请让引用指向树的 Uuid 与树的版本"                                                                                    |
| `retrack.err_ref_malformed`           | "Ref `%{name}` does not read"                                                                                                                                             | "引用 `%{name}` 无法读取"                                                                                             |
| `retrack.err_ref_malformed_help`      | "Write `<UUID> <HASH>` in `.rola/info/tree/refs/<NAME>`"                                                                                                                  | "请在 `.rola/info/tree/refs/<名字>` 中写入 `<UUID> <HASH>`"                                                           |
| `retrack.err_ref_write`               | "The record moved, but the ref could not be written: %{cause}"                                                                                                            | "记录已移动，但引用没有写入：%{cause}"                                                                                |
| `retrack.result_tree_name`            | "The root tree will go to the Vault as `%{name}`"                                                                                                                         | "根树将以 `%{name}` 这个名字同步到保险库"                                                                             |
| `bring.help` usage line               | `{bring} <TREE> . [--set-name <NAME>] "Make the tree the Workspace root, replacing the work and the Layout"`                                                              | `{bring} <树> . [--set-name <名称>] "把这棵树变成工作区根，替换现有工作与布局"`                                       |
| `bring.help` set-name                 | `(--set-name <NAME>) "Name the local ref; the remote Layout path is used when it is not given"`                                                                           | `(--set-name <名称>) "给本地引用起名；不给时用远程 Layout 的路径"`                                                    |
| `bring.help` force                    | `(--force) "Go ahead when the Workspace root holds work, and skip the shared-history check for a variant bring"`                                                          | `(--force) "工作区根有工作时仍然继续，并跳过变体带入的共享版本检查"`                                                  |
| `bring.help` note                     | "`rola bring <TREE> .` deletes the work under the Workspace root and clears its Layout; it cannot be undone"                                                              | "`rola bring <树> .` 会删除工作区根下的工作并清空布局，这一步不可撤销"                                                |
| `bring.root.confirm_intro`            | "Bring `%{reference}` in as the Workspace root."                                                                                                                          | "要把 `%{reference}` 带入为工作区根。"                                                                                |
| `bring.root.result`                   | "The Workspace root now records tree `%{uuid}` at `%{version}`"                                                                                                           | "工作区根现在记录树 `%{uuid}`，版本 `%{version}`"                                                                     |
| `bring.root.result_ref`               | "Ref `%{name}` now names it"                                                                                                                                              | "引用 `%{name}` 现在指向它"                                                                                           |
| `bring.root.result_use`               | "Use `.` for it: `rola status .`, `rola retrack .`, `rola track .`"                                                                                                       | "用 `.` 指代它：`rola status .`、`rola retrack .`、`rola track .`"                                                    |
| `bring.root.err_name`                 | "`%{name}` cannot be a ref name"                                                                                                                                          | "`%{name}` 不能作为引用名"                                                                                            |
| `bring.root.err_name_help`            | "Give a name with at least one component, no `..`, and no leading `@`"                                                                                                    | "请给出至少一个组成部分、不含 `..` 且不以 `@` 开头的名字"                                                             |
| `bring.root.err_name_required`        | "A tree at the Vault's root has no path, so give `--set-name`"                                                                                                            | "保险库根上的树没有路径，请给出 `--set-name`"                                                                         |
| `bring.root.err_name_required_help`   | "Name the local ref with `--set-name <NAME>`"                                                                                                                             | "请用 `--set-name <名称>` 给本地引用起名"                                                                             |
| `bring.root.err_ref`                  | "The root was taken over, but the ref could not be written: %{cause}"                                                                                                     | "根已接管，但引用没有写入：%{cause}"                                                                                  |
| `bring.root.err_one`                  | "A root tree is brought in one at a time"                                                                                                                                 | "根树一次只能带入一棵"                                                                                                |
| `bring.root.err_one_help`             | "Name one tree and `.` as the destination"                                                                                                                                | "请只指定一棵树，并把 `.` 作为目标"                                                                                   |
| `bring.root.err_not_tree`             | "`%{reference}` does not name a tree"                                                                                                                                     | "`%{reference}` 没有指向一棵树"                                                                                       |
| `bring.root.err_not_tree_help`        | "Name one tree of the Vault's Layout, by path or Uuid"                                                                                                                    | "请用路径或 Uuid 指定保险库布局中的一棵树"                                                                            |
| `bring.root.err_occupied`             | "The Workspace root already records tree `%{uuid}`"                                                                                                                       | "工作区根已经记录了树 `%{uuid}`"                                                                                      |
| `bring.root.err_occupied_help`        | "Use `rola retrack . <UUID>` or `rola retrack . <REF>` to switch the root to another tree"                                                                                | "请用 `rola retrack . <UUID>` 或 `rola retrack . <引用>` 把根切换到另一棵树"                                          |
| `bring.root.err_cancelled`            | "The tree was not brought in"                                                                                                                                             | "没有带入树"                                                                                                          |
| `bring.root.err_cancelled_help`       | "Run it on a terminal to answer the confirmation, or give `--force` to answer yes"                                                                                        | "请在终端中运行以回答确认，或用 `--force` 回答是"                                                                     |
| `sync.write_no_name`                  | "the root tree has no current name to go to the Vault by"                                                                                                                 | "根树没有同步到保险库时使用的当前名字"                                                                                |
| `sync.write_ref_not_written`          | "the tree was created, but the ref could not be written: %{cause}"                                                                                                        | "树已创建，但引用没有写入：%{cause}"                                                                                  |
| `sync.result_ref_created`             | "Ref `%{name}` now names tree `%{uuid}` at `%{version}`"                                                                                                                  | "引用 `%{name}` 现在指向树 `%{uuid}`，版本 `%{version}`"                                                              |
| `sync.hint_root_name`                 | "This root tree has no current name; name it with `rola retrack . --fork --set-name <NAME>` before syncing"                                                               | "这棵根树还没有当前名字；请先用 `rola retrack . --fork --set-name <名字>` 给它一个名字再同步"                         |
| `status.help_refs`                    | "The pending name is drawn as `(current:NAME)`; local refs are drawn as `(ref:NAME)`"                                                                                     | "待建立上游的名字画成 `(current:名字)`，本地引用画成 `(ref:名字)`"                                                    |
| `status.err_ref_malformed`            | "A local tree ref does not read: `%{path}`"                                                                                                                               | "本地树引用无法读取：`%{path}`"                                                                                       |
| `status.err_ref_malformed_help`       | "Fix or remove the file under `.rola/info/tree/refs/`"                                                                                                                    | "请修复或删除 `.rola/info/tree/refs/` 下的文件"                                                                       |

### refs 命令

| Key                          | en                                                                            | zh-CN                                                               |
| ---------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `tree.help` refs line        | `{refs} "List local tree refs"`                                               | `{refs} "列出本地树引用"`                                           |
| `tree.help` rm-refs line     | `{rm-refs} <NAME> "Remove a local ref"`                                       | `{rm-refs} <名字> "删除一个本地引用"`                               |
| `tree.help` set-refs line    | `{set-refs} <NAME> <UUID\|REMOTE_PATH> "Create or move a local ref"`          | `{set-refs} <名字> <UUID\|远程路径> "创建或移动一个本地引用"`       |
| `tree.refs.help`             | `# List local tree refs` + `{refs}`                                           | `# 列出本地树引用` + `{refs}`                                       |
| `tree.refs.description`      | "List local tree refs"                                                        | "列出本地树引用"                                                    |
| `tree.rm_refs.help`          | `# Remove a local tree ref` + `{rm-refs} <NAME>`                              | `# 删除一个本地树引用` + `{rm-refs} <名字>`                         |
| `tree.rm_refs.description`   | "Remove a local tree ref"                                                     | "删除一个本地树引用"                                                |
| `tree.set_refs.help`         | `# Create or move a local tree ref` + `{set-refs} <NAME> <UUID\|REMOTE_PATH>` | `# 创建或移动一个本地树引用` + `{set-refs} <名字> <UUID\|远程路径>` |
| `tree.set_refs.description`  | "Create or move a local tree ref"                                             | "创建或移动一个本地树引用"                                          |
| `tree.refs.added`            | "Ref `%{name}` now names tree `%{uuid}` at `%{version}`"                      | "引用 `%{name}` 现在指向树 `%{uuid}`，版本 `%{version}`"            |
| `tree.refs.removed`          | "Ref `%{name}` was removed"                                                   | "引用 `%{name}` 已删除"                                             |
| `tree.refs.err_argument`     | "`rola tree refs` takes no arguments"                                         | "`rola tree refs` 不接受参数"                                       |
| `tree.set_refs.err_argument` | "`set-refs` needs a name and one tree target"                                 | "`set-refs` 需要一个名字和一个树目标"                               |
| `tree.refs.err_not_tree`     | "`%{target}` names a file, not a tree"                                        | "`%{target}` 指向的是文件，不是树"                                  |
| `tree.refs.err_not_found`    | "No local ref named `%{name}`"                                                | "没有名为 `%{name}` 的本地引用"                                     |
| `tree.refs.err_not_cached`   | "The tracked Vault's Layout is not cached; run `rola fetch`"                  | "已跟踪保险库的布局没有缓存；请先运行 `rola fetch`"                 |
| `tree.refs.err_failed`       | "The ref could not be read or written: %{cause}"                              | "引用无法读取或写入：%{cause}"                                      |

## Open questions
