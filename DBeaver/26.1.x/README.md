# DBeaver 26.1.5 GaussDB 增强版使用指南

应用构建：`26.1.5.202611270250`；生态仓发布标签：`dbeaver-gaussdb-26.1.5-20261204`；更新日期：2026-12-04。发布附件保留已验收归档的 `20261130-package-list` 文件名，提供 Linux x86_64、Linux ARM64/aarch64、Windows x86_64 便携包及当前用户安装包。

## 1. 概述

本版本基于 DBeaver 26.1.5 官方源码及其 GaussDB 核心插件进行增强，面向 GaussDB 日常开发、存储过程调试和 Package 管理场景。

本次增强复用了 DBeaver 的数据库对象模型、SQL 编辑器、Eclipse RCP 和通用调试框架，并补充了以下能力：

- GaussDB 兼容模式识别及按能力显示功能入口。
- 存储过程和函数的断点调试。
- 单步进入（F7）、单步跳过（F8）、单步退出（Shift+F7）、继续（F9）和终止（F10）。
- 断点新增、启用、禁用、删除和统一管理。
- 局部变量查看与修改、监视变量、调用堆栈及源码跳转。
- `refcursor` / `sys_refcursor` 游标状态摘要、只读属性展开及属性监视。
- 调试结束后的提交或回滚选择。
- Package 规格、包体及整体编译，编译错误定位和批量删除。
- 分区表的分区方式、分区键、一级及二级分区列表、边界与刷新。
- 低权限用户无法读取可选 `pg_object` 目录时，Package 列表回退到基础 `gs_package` 目录，不因可选联表失败而显示为空。
- 调试完成结果视图保留 `IN` / `INOUT` 输入及 `OUT` / `INOUT` 输出；游标输出显示 JDBC 返回的游标名称。
- GaussDB DDM（M 协议端口）连接入口、逻辑表元数据与分页查询，以及 GaussDB 128 位 `LARGE SEQUENCE` 属性和 DDL 展示。

源码基线：

- [本次完整增强源码（生态仓 Release 附件）](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-gaussdb-enhanced-source-20261204.tar.gz)
- 源码归档以 `5065375f8143f2e2d651a106bcfe332b759fb3c8` 为基线，并显式记录 46 个随构建交付的工作树变更；完整组件记录见 [SOURCE-REVISIONS.json](./SOURCE-REVISIONS.json)，逐文件摘要见归档内 `SOURCE-MANIFEST.json`。
- [独立测试工程](https://github.com/jarrenL/gaussdb-dbeaver-tests)

- [既有 R3 图形界面操作指南（在线阅读，含历史截图）](./GAUSSDB_GUI_OPERATION_MANUAL.md)
- [当前连接、调试、Package 与 DDM 操作手册 V1.12（Word，直接下载）](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/GaussDB_DBeaver_Debug_and_Package_Manual_20261121.docx)
- [源码组件与修订记录](./SOURCE-REVISIONS.json)

## 2. 适用范围

| 项目 | 当前发布范围 |
| --- | --- |
| 客户端版本 | DBeaver 26.1.5 GaussDB 增强版 |
| 客户端系统 | Linux x86_64、Linux ARM64/aarch64、Windows x86_64；Windows 不提供 ARM64 原生包 |
| 已验数据库 | GaussDB 507 A/M 真实连接；分区展示与刷新使用 507 集中式 ORA，范围见第 9 节 |
| 数据库兼容模式 | 支持识别 ORA/A、MYSQL/B、TD/C、PG、M；具体功能按服务端能力开放 |
| PL/SQL 调试 | 服务端具备 `DBE_PLDEBUGGER` 接口且用户有相应权限时开放 |
| Package | 以支持 Package 的集中式 ORA 环境为完整能力范围；其他部署形态按服务端能力降级 |

M 兼容模式支持连接、对象浏览和基础 SQL 操作，但不声明支持 PL/SQL 调试。客户端会在入口和启动阶段检查数据库兼容模式、过程语言、调试接口签名及用户权限，不满足条件时给出明确提示。

## 3. 下载与完整性校验

本次生态仓 Release 提供四个客户端二进制、三个产品文件清单、完整增强源码和独立 Word 手册。Linux 先执行 `uname -m`；Windows 本轮只提供 x86_64 包：

| 平台 | 客户端下载 | 产品文件清单 |
| --- | --- | --- |
| Linux `x86_64` | [Linux x86_64 客户端](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-linux-x86_64-20261130-package-list.tar.gz) | [Linux x86_64 清单](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-linux-x86_64-20261130-package-list.PRODUCT-MANIFEST.json) |
| Linux `aarch64` | [Linux ARM64 客户端](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-linux-aarch64-20261130-package-list.tar.gz) | [Linux ARM64 清单](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-linux-aarch64-20261130-package-list.PRODUCT-MANIFEST.json) |
| Windows x86_64 便携版 | [ZIP](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list.zip) | [Windows x86_64 清单](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list.PRODUCT-MANIFEST.json) |
| Windows x86_64 当前用户安装版 | [Setup EXE](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list-setup.exe) | [同一 Windows x86_64 清单](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list.PRODUCT-MANIFEST.json) |

- [Release 页面](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/tag/dbeaver-gaussdb-26.1.5-20261204)
- [SHA256SUMS](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/SHA256SUMS)
- [完整增强源码（含匹配的 dbeaver-common）](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-gaussdb-enhanced-source-20261204.tar.gz)
- [当前连接、调试、Package 与 DDM 操作手册 V1.12（Word）](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/GaussDB_DBeaver_Debug_and_Package_Manual_20261121.docx)

独立 Word 附件采用英文文件名以兼容下载平台，正文为中文；客户端归档内仍保留中文文件名。当前 V1.12 附件覆盖统一连接入口、驱动与 JDBC 参数、调试、Package、分区和 DDM 操作。第 8 节截图保留为既有 R3 图形验收参考，不表示每张图都在本轮重新拍摄。客户端归档内的旧发布链接是构建时快照；当前包、校验文件和源码附件以本节为准。

普通安装只需对应架构的客户端；操作时可参照在线指南或 Word 手册。需要自行编译或审阅实现时，再下载完整增强源码。

GitHub Release 页面自动提供的 **Source code (zip/tar.gz)** 是生态仓本身的文档树快照。要获取本增强版 DBeaver 源码，请下载上述显式命名的 `dbeaver-gaussdb-enhanced-source-20261204.tar.gz`；其中包含完整 `dbeaver/`、精确匹配的 `dbeaver-common/` 和逐文件哈希记录 `SOURCE-MANIFEST.json`。

将所选客户端和 `SHA256SUMS` 放在同一目录，执行以下命令核对已下载文件。每个已下载文件都应显示 `OK`；未下载的其他架构及附件通过 `--ignore-missing` 跳过。发布文件的预期摘要以本次 Release 的 `SHA256SUMS` 为准。

```bash
uname -m
sha256sum --ignore-missing -c SHA256SUMS
```

Windows PowerShell 可按 `SHA256SUMS` 自动核对已下载的 ZIP 或 EXE（把 `$asset` 改为实际文件名）：

```powershell
$asset = 'dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list.zip'
$expected = @{}
Get-Content .\SHA256SUMS | ForEach-Object {
    if ($_ -match '^([0-9a-fA-F]{64})\s+\*?(.+)$') { $expected[$Matches[2]] = $Matches[1].ToLowerInvariant() }
}
$actual = (Get-FileHash ".\$asset" -Algorithm SHA256).Hash.ToLowerInvariant()
if ($actual -ne $expected[$asset]) { throw "SHA-256 mismatch: $asset" }
"OK: $asset"
```

## 4. 安装与启动

所有客户端均内置 Java 21。建议解压或安装到新目录，不要覆盖正在使用的旧目录。

x86_64 机器：

```bash
mkdir dbeaver-gaussdb-linux-x86_64
tar -xzf dbeaver-ce-26.1.5-gaussdb-linux-x86_64-20261130-package-list.tar.gz -C dbeaver-gaussdb-linux-x86_64
cd dbeaver-gaussdb-linux-x86_64
./dbeaver/dbeaver
```

ARM64/aarch64 机器使用另一份归档：

```bash
mkdir dbeaver-gaussdb-linux-aarch64
tar -xzf dbeaver-ce-26.1.5-gaussdb-linux-aarch64-20261130-package-list.tar.gz -C dbeaver-gaussdb-linux-aarch64
cd dbeaver-gaussdb-linux-aarch64
./dbeaver/dbeaver
```

如果启动文件没有执行权限：

```bash
chmod +x dbeaver/dbeaver
./dbeaver/dbeaver
```

需要强制使用简体中文启动时：

```bash
./dbeaver/dbeaver -nl zh
```

Windows 便携版 ZIP 的顶层目录是 `dbeaver/`。使用全新目标目录解压，并显式指定独立工作区：

```powershell
$destination = "$env:LOCALAPPDATA\GaussDBClient-20261204"
Expand-Archive .\dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list.zip -DestinationPath $destination
& "$destination\dbeaver\dbeaver.exe" -data "$env:LOCALAPPDATA\DBeaver-GaussDB\workspace"
```

Setup EXE 为当前用户安装，不申请管理员权限；版本目录已存在时会拒绝覆盖。卸载程序只删除安装清单中的程序文件，不递归删除工作区或用户后来添加的文件。Windows 包未签名，SmartScreen 或企业终端策略可能拦截；先核对 SHA-256，并按组织的软件准入流程处理，不要为安装而关闭系统防护。

![简体中文配置](./imgs/language-config.png)

关闭窗口后，后台进程可能还需十几秒保存工作区并退出。请等待进程结束后再启动下一实例，否则可能出现 `Can't lock workspace`。

## 5. 首次创建连接与配置 JDBC 驱动

先按以下顺序完成连接，再进入存储过程或 Package 调试。详细全窗口截图与逐步标注见[在线操作手册](./GAUSSDB_GUI_OPERATION_MANUAL.md)，也可下载上面的 Word 手册离线查看。

1. 确认数据库管理员提供的主机、端口、数据库名、账号及兼容模式；数据库地址填写服务器可访问地址，而不是本机解压目录。
2. 通过“数据库 → 新建数据库连接”或工具栏“新建连接”进入向导，选择唯一的 **GaussDB** 入口；O/A/ORA 与 M 库都使用此入口。按以下步骤添加与目标库版本匹配的 JDBC JAR。
3. 填写连接参数；M 库勾选 **M 兼容库：mCompatible=true、yearIsDateType=true**，A/O 库不勾。此项只设置本连接的 JDBC 参数，不修改数据库兼容模式。 URL 模式请勿在查询串中重复填写 `mCompatible` 或 `yearIsDateType`；页面会提示移除冲突项，以保证勾选设置与实际生效值一致。执行“测试连接”，成功后完成向导，确认左侧“数据库导航器”可展开。
4. 展开目标数据库与 Schema，确认可以看到表及受支持的存储过程／函数／包；再按第 6、7 节配置调试和编译。


发布包不内置 GaussDB JDBC 驱动。请使用与目标数据库版本匹配、经过组织审批的驱动：

1. 启动 DBeaver，选择“数据库”→“驱动管理器”。
2. 选择 **GaussDB**，点击“编辑”；也可在新建连接向导里点击“编辑驱动设置”。
3. 在“库”页添加 GaussDB JDBC JAR。
4. 默认常用 `gsjdbc4.jar` 对应 `org.postgresql.Driver` 与 `jdbc:postgresql:`；若官方 JAR 实际使用 `com.huawei.gaussdb.jdbc.Driver`，在驱动编辑页配套设置 `jdbc:gaussdb:`。按 JAR 的实际类名与协议配套，不凭文件名判断，也不因 O 模式强制换包；不要混入多个冲突版本。
5. 保存后新建连接，填写主机、端口、数据库、用户名和密码。
6. 点击“测试连接”，成功后完成向导。再在 SQL 编辑器查询 `version()`、`current_database()`、`current_user` 和 `pg_settings.sql_compatibility`，确认真实目标；测试成功框不代替这些查询。

R3 新建连接列表统一为一个 **GaussDB** 入口；旧三个驱动定义仍在内部保留，已保存连接按原定义加载，驱动管理器仍可调整配置。本轮统一入口使用匹配的 `gsjdbc4.jar`，在两种架构上完成 GaussDB 507 A/M 真实连接、模式识别、M 参数保存与重新打开；另完成临时表、中文及 SQL NULL 绑定和回滚的 JDBC 验证。此结果不代表全部驱动版本或 M 数据类型均已验收。

客户端不会在后台静默修改会话级私有参数。若特定服务端能力要求额外参数，能力检查或错误信息会明确提示，由用户或数据库管理员确认后显式设置。

GaussDB 内置驱动默认取消“Thread safe driver”，使同一连接上的语句和结果读取互斥，避免多 Schema 并发刷新触发驱动内部异常；不同连接仍可并行。旧工作区或自定义驱动若显式启用了此选项，请在“数据库 → 驱动管理器 → 编辑驱动”中取消后重新连接。这是客户端选项，不修改数据库会话参数。

新版新建连接列表（统一 GaussDB 入口，旧连接定义保留）：

![新建连接只显示一个 GaussDB 入口](./imgs/new-connection-gaussdb.png)

在连接向导的“主要”页选择 M 兼容选项；A/O 库不勾选：

![连接页显式 M 兼容 JDBC 选项](./imgs/connection-m-options.png)

点击右下角“编辑驱动设置”查看或修改驱动类；主机模式下 JDBC 协议由实际驱动类生成，返回连接页核对实际 URL：

![驱动类与 URL 模板](./imgs/connection-driver-class.png)

当前连接的 JDBC 参数位于“驱动属性”页，图中 `mCompatible=true` 对应已勾选的 M 选项：

![当前连接的 JDBC 驱动属性](./imgs/connection-driver-properties.png)

## 6. 调试存储过程或函数

### 6.1 启动调试

1. 在“数据库导航器”中展开目标数据库、模式及“存储过程”或“函数”。
2. 打开需要调试的对象并保存源码。
3. 在可执行代码行左侧标尺双击设置断点。
4. 选择“数据库”→“数据库调试...”，或工具栏调试（小虫）图标的下拉菜单→“数据库调试配置...”，新建数据库调试配置；具体例程的右键“调试方式”也可作为入口。
5. 选择数据源和例程，为所有 `IN`/`INOUT` 参数填写值。
6. 点击“调试”。

复合对象入参以数据库类型的文本格式填写，例如 `(1,张三)`；字段内包含逗号时为该字段加双引号，例如 `(2,"Alice, Jr.")`，整个输入值不再包一层 SQL 单引号。调试器依据参数真实类型 OID 读取所属 Schema，并在调用中限定用户定义类型的名称；过程和类型位于不同 Schema 时也能找到对应类型。内置数值、文本等参数沿用原有调用方式。

需要把整个参数设为 SQL NULL 时，在“输入方式”中选择 SQL NULL；不要用字符串值代替空值。当前仍通过文本输入复合对象，并未提供逐字段对象编辑器。

![复合类型入参暂停后的字段值](./imgs/object-parameter-debug.png)

“运行”→“运行配置...”通用菜单仍保留，供其他启动类型使用；数据库调试类型只在“调试配置”中提供。普通 SQL 请在 SQL 编辑器中执行。

![调试源码和断点](./imgs/debug-source.png)

### 6.2 调试控制与变量

| 操作 | 快捷键 | 说明 |
| --- | --- | --- |
| 单步进入 | F7 | 进入当前行调用的过程或函数 |
| 单步跳过 | F8 | 执行当前行但不进入被调用对象 |
| 单步退出 | Shift+F7 | 运行到当前调用层返回 |
| 继续 | F9 | 运行到下一个断点或结束 |
| 终止 | F10 | 终止当前调试会话 |

在“变量”视图中可以查看局部变量；选择可修改变量后编辑其值。监视视图支持按变量名添加监视项。服务端拒绝的类型、常量或非法值会显示明确错误，不会伪装为修改成功。

查看游标状态：

1. 让过程在 `OPEN`、`FETCH` 或 `CLOSE` 之后的代码行暂停，打开“变量”视图。
2. 找到类型为 `refcursor` 或 `sys_refcursor` 的变量。服务端提供可识别的状态时，其值显示摘要，例如 `(ROWCOUNT=1, ISOPEN=true, FOUND=true, NOTFOUND=false)`。
3. 展开游标变量，查看只读子项 `%ISOPEN`（是否打开）、`%FOUND`（上次是否取到行）、`%NOTFOUND`（上次是否未取到行）和 `%ROWCOUNT`（服务端计数）。返回了游标名称时还会显示 `NAME`；包内游标还会显示 `PACKAGE`，用于区分不同包的同名游标。缺少的属性不会被补成 `false` 或 `0`；明确的空值显示 `NULL`。
4. 在“表达式”视图添加游标变量名（例如 `cur`）可查看整个状态；添加 `cur%ROWCOUNT` 或 `cur%ISOPEN` 可监视单项属性。游标名称区分大小写，属性名不区分大小写；只支持变量名和上述属性，不执行任意表达式。若所选帧有多个包的同名游标，未限定作用域的属性监视会提示名称有歧义，此时在“变量”视图展开对应 `PACKAGE` 的游标查看。
5. 单步执行，再查看下一次暂停时的值；切换调用栈帧后，显示所选帧的状态。保持“表达式”页签打开时，单步暂停不会强制切走到“断点”页签。

游标本身与状态子项均只读。对无法识别、存在冲突或无法唯一归属的服务端数据，保留原始值或独立变量行，不猜测状态归属。客户端只解析 `info_locals()` 已返回的数据，不额外执行 `FETCH`，不重新执行原查询，也不设置新的私有会话参数。**这里显示的是游标状态，不是游标结果集；暂停期间尚不提供结果行、原 SQL 或列结构预览，需服务端新增接口后再适配。**

![单步和变量](./imgs/debug-step-variables.png)

### 6.3 调用堆栈与事务处理

“调用堆栈”视图显示当前多层调用关系。选择不同栈帧时，源码位置和变量视图会随之刷新；双击栈帧可导航到对应过程或函数。

![调用堆栈](./imgs/call-stack.png)

调试结束时，对话框默认选择“回滚剩余事务并结束”，只处理目标连接中尚未完成的剩余事务。若过程或函数内部已经执行 `COMMIT`，这些已提交的数据无法由结束时的“回滚”撤销；之后产生且仍未提交的修改才由本次选择处理。这里的“提交／回滚”处理数据库数据，不负责保存编辑器中的源码；源码修改应先在对象编辑器中保存并编译。

![调试事务选择](./imgs/debug-transaction-choice.png)

### 6.4 选择包内过程或函数

Package 内的成员不属于 Schema 下的独立“存储过程／函数”列表。新建调试配置时，选择 DBeaver 类型及目标连接，再在“调试对象”选择器展开：模式 → 目标 Schema → 包 → 目标包 → 存储过程 → 目标成员。选择包内函数时，展开同一包的“函数”分支。无输入参数的成员，其参数表为空正常。

包内成员调试需要事务级 `SET LOCAL search_path`。阅读配置页显示的参数及作用范围后，可以勾选仅为本次调试允许设置；未勾选时，点击“调试”会弹出确认框，列出连接、数据库、包内成员和参数说明。选择“否”会取消本次启动。一次确认使用后，再次点击工具栏调试或重新打开已保存的配置，需要为新的启动重新确认；客户端重启后也不会沿用上次确认。

已保存配置没有修改时，“应用”按钮置灰正常。“调试”按钮根据连接、例程及输入参数是否有效决定是否可用；仅未勾选参数确认不会使有效配置的“调试”按钮置灰，启动时仍会要求明确确认。

### 6.5 断点列表和源码页签

“断点”视图保存整个工作区已配置的断点，结束调试或重启客户端后仍会保留；这里不是本次执行的断点命中记录。同一连接可以有多个数据库、过程和代码行，因此连接标识相同不代表重复。只有同一连接、数据库、例程 OID 和行号相同的多条记录才属于重复。

断点标签显示连接标识，包括使用自定义标签的断点。对同一代码行切换断点时，会清除全部匹配的重复记录，并保留其他连接的断点。客户端不会自动清空已保存的断点；不再使用的断点可以在“断点”视图中选中后删除，或取消勾选以禁用。

在“断点”视图中，单击条目只选中断点，双击才打开源码并定位到断点行；仅切换到“断点”等视图页签不会自动打开源码。初次打开或加载较慢时，会等待源码文档加载完成，再定位执行行和执行箭头。关闭源码页签或切换到其他视图后，过期的异步源码加载结果会被忽略，避免源码页签再次打开或抢回焦点。

### 6.6 修改并保存存储过程源码

先结束本轮调试并处理剩余事务，再从导航树展开 **连接 → 数据库 → 模式 → 目标 Schema → 存储过程**，双击具体过程，在对象编辑器选择 **属性 → 源**。修改完整的 `CREATE OR REPLACE` 定义后按 **Ctrl+S**，检查保存 SQL 并确认。保存成功后重新启动调试；暂停中的代码不支持热替换。

![普通存储过程源码入口：红框标出对象与“源”](./imgs/routine-source-entry.png)

## 7. Package 编译和错误定位

1. 在支持 Package 的数据库中展开模式下的“包”。
2. 右键目标 Package。
3. 根据需要选择“编译包”“编译包规格”或“编译包体”。
4. 查看编译结果和错误列表。
5. 双击带行号的错误，跳转到对应源码位置。

![Package 编译入口](./imgs/package-compile-menu.png)

![Package 错误列表](./imgs/package-errors.png)

![Package 错误定位](./imgs/package-error-location.png)

可以在数据库导航器中多选 Package 后执行删除。执行前会显示对象清单及确认对话框，便于复核批量操作范围。

![Package 批量删除确认](./imgs/package-delete-confirm.png)

分布式版本若不支持强制创建无效包体或编译错误系统视图，客户端会显示服务端直接返回的编译错误，不会把该路径报告为“错误定位成功”。

## 8. 查看分区表和子分区

1. 在数据库导航器展开 **连接 → 数据库 → 模式 → 目标 Schema → 表**，双击目标分区表。
2. 在 **属性** 页查看 **分区依据**，例如 `RANGE (id)`、`LIST (region)`、`HASH (id)` 或 `INTERVAL (event_date)`。
3. 在属性页左侧选择 **分区**，右侧列表显示一级分区名称及 **分区表达式**。也可以在导航树展开该表下的 **分区** 文件夹。
4. 对二级分区表，继续展开 **分区 → 一级分区 → 子分区**。双击一级分区，在 **属性 → 子分区** 中查看二级分区列表及边界；一级分区自身的边界和下一级的分区依据会分别显示。
5. 在数据库中增删分区后，选中对应的父表或父分区，按 **F5** 刷新，再检查导航树和已打开的列表。叶子分区没有下一级时，不显示空的“子分区”入口。

例如，下图中 `orders_nested` 按 `id` 做 RANGE 分区，一级分区 `p_low` 的边界是 `VALUES LESS THAN (100)`；其下按 `region` 做 LIST 子分区，列表中显示 `VALUES ('CN')` 和 `VALUES (DEFAULT)`。RANGE 的无上界分区显示 `MAXVALUE`。这些是读取到的元数据，查看时不会修改分区定义。

窗口较窄时先最大化，必要时关闭右侧 Chat 页签，以便同时看到名称、分区依据和分区表达式列。

麒麟 V10 x86_64 容器中的实际客户端界面：

![x86_64：展开一级分区、子分区，并查看边界](./imgs/partition-x86_64-expanded.png)

麒麟 V10 ARM64 容器中的相同操作：

![ARM64：展开一级分区、子分区，并查看边界](./imgs/partition-aarch64-expanded.png)

## 9. 验证结果

### 9.1 2026-12-04 发布验证

- 应用构建 `26.1.5.202611270250` 的 210 个 Tycho 产品模块构建成功；GaussDB 调试 OSGi 测试共 **669 项：492 通过、177 按条件跳过、0 失败、0 错误**。
- 43 项跨平台打包检查全部通过。Linux x86_64 和 ARM64 产品清单各包含 1202 项，Windows x86_64 产品清单包含 1302 项；Release 为每份清单和二进制提供独立 SHA-256。
- Windows 与 Linux 中四个 GaussDB bundle 及共享 PostgreSQL、导航和调试 bundle 的版本与字节摘要一致；干净产品不包含测试插件或测试注册。
- 在真实 GaussDB 507 集中式 ORA 隔离账号上，先用旧包复现“基础 `gs_package` 可读但可选 `pg_object` 被拒绝时 Package 节点为空”，再用当前 Linux x86_64 包验证回退后能展开同一 Package；Linux ARM64 包也验证到 Package 成员。
- 调试完成结果在 507 ORA 隔离过程上验证了 `IN`、`INOUT`、普通 `OUT` 和游标 `OUT` 的显示，并分别验证剩余事务回滚与提交路径。
- Windows ZIP 在 Windows 11 ARM64 的 x64 仿真环境中完成来宾侧 SHA-256、解压及内置 Temurin `21.0.12.1+1-LTS` 启动冒烟；该结果不等同于原生 x86_64 Windows 的完整 GUI、安装或数据库验收。

第 8 节中的分区和连接截图来自既有 R3 图形验收，继续用于说明操作位置；它们不是本轮重新拍摄的结果。本轮 Linux GUI 新增验收聚焦低权限 Package 导航，既有分区验证结论不因此扩大。

## 10. 当前边界

- 本 Release 提供 Linux x86_64、Linux ARM64/aarch64，以及未签名的 Windows x86_64 ZIP 和当前用户安装包；不提供 Windows ARM64 原生包或 macOS 包。
- Windows 当前只完成归档、清单、内置 Java 和跨平台 bundle 一致性检查；未完成 Setup EXE 安装/卸载、交互式 GUI 和数据库连接验收。Windows 11 ARM 的 x64 仿真冒烟不能替代原生 x86_64 Windows 或客户环境准入。
- 对象参数操作限于上述复合类型样例，不声明所有用户定义对象、数组或 domain 类型均已图形验收。本轮 ARM 验证范围见第 9.1 节；两种容器结果均不替代客户物理机、原生麒麟内核或桌面云准入验收。
- 包内本地重建的 Linux 原生库未进行数字签名，请以本页公布的 SHA-256 和产品文件清单校验完整性。
- GaussDB JDBC 驱动、`gs_dump`、`gs_restore` 等数据库原生工具不随客户端分发。
- PL/SQL 调试依赖服务端调试接口、兼容模式、例程语言和用户权限。
- Package 错误定位依赖目标版本提供相应的 Package 和编译诊断能力。
- 暂停调试中的局部游标仅支持服务端返回的状态；结果行、原 SQL 和列结构预览仍依赖后续内核接口。不同服务器版本的返回格式和权限需在目标环境确认。
- 首次用于目标环境时，应按照组织的软件准入流程核对摘要，并完成连接、调试、事务和 Package 场景验收。

## 11. 从交付源码构建

完整源码归档包含相邻的 `dbeaver/` 与 `dbeaver-common/`。`dbeaver-common` 固定为官方提交 `2df03e58480c6325732f476e8355e375cec5405e`，不要替换为以后变化的最新分支；源码修订和上游地址见[组件记录](./SOURCE-REVISIONS.json)与归档内 `SOURCE-MANIFEST.json`。

在安装 JDK 21 或更高版本、Maven 3.9.x 的构建机上，解压归档，进入其中的 `dbeaver` 目录后执行。将下面的 JDK 路径替换为本机实际路径，并通过 `mvn -v` 确认它使用 Java 21+：

```bash
export JAVA_HOME=/absolute/path/to/jdk-21
export PATH="$JAVA_HOME/bin:$PATH"
java -version
mvn -v
mvn -f product/aggregate/pom.xml -Pproduct-dbeaver-ce package \
  -DskipTests=true -Dskip-checkstyle=true -Dspotless.check.skip=true \
  -DforceContextQualifier=202611270250 \
  -Dbuild-timestamp=202611270250
```

本次应用构建限定符为 `202611270250`，Release 标签为 `dbeaver-gaussdb-26.1.5-20261204`。`-DskipTests=true` 仅用于打包，不表示执行了测试。构建需要 Maven/P2 依赖可访问，或事先准备齐全并匹配的离线依赖缓存；只下载源码不能保证完全离线自动构建。

该命令生成 Java/Eclipse 产品。复现 Linux 归档还需要匹配架构的原生库、固定版本的 SWT／Equinox 源码、JRE、Node.js 22+ 及组装工具；Windows x86_64 还需要匹配的 Temurin JRE 和 NSIS。具体见源码内 `product/community/kylin/README.zh-CN.md`、`product/community/windows/README.md` 和 `THIRD-PARTY-SOURCES.md`。源码可复核与目标平台构建验证不等于重新构建文件必然逐字节相同。客户日常操作以本页链接的 V1.12 操作手册为准；客户端归档内的旧发布链接仅是构建时快照，当前包下载、校验文件和源码附件以本页第 3 节为准。

## 12. 许可证

DBeaver Community 源码及本增强版本遵循其适用的 Apache License 2.0。第三方组件继续遵循各自许可证；包内保留许可证和第三方源码获取说明。
