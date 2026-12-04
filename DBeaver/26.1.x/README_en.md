# DBeaver 26.1.5 GaussDB Enhanced Edition Guide

Application build: `26.1.5.202611270250`; ecosystem release tag: `dbeaver-gaussdb-26.1.5-20261204`; updated on 2026-12-04. Assets retain the accepted archives' `20261130-package-list` filenames and provide Linux x86_64, Linux ARM64/aarch64, a portable Windows x86_64 ZIP, and a per-user Windows installer.

## 1. Overview

This edition is based on the official DBeaver 26.1.5 source tree and its GaussDB core plug-in. It extends DBeaver for GaussDB application development, stored routine debugging, and Package management.

It reuses the official DBeaver object model, SQL editor, Eclipse RCP platform, and generic debug framework, and adds:

- GaussDB compatibility-mode detection and capability-based feature gating.
- Breakpoint debugging for stored procedures and functions.
- Step Into (F7), Step Over (F8), Step Return (Shift+F7), Resume (F9), and Terminate (F10).
- Breakpoint creation, enable/disable, deletion, and centralized management.
- Local variable inspection and modification, watches, call stacks, and source navigation.
- `refcursor` / `sys_refcursor` state summaries, read-only attributes, and attribute watches.
- Commit or rollback selection when a debug session finishes.
- Package specification, body, and full compilation, compile-error navigation, and batch deletion.
- Partitioning strategy and keys, physical partitions and subpartitions, boundaries, and refresh.
- Package discovery that falls back to the base `gs_package` catalog when a low-privilege account cannot read the optional `pg_object` catalog, instead of showing an empty Package node.
- A completed-debug result view that retains `IN` / `INOUT` inputs and `OUT` / `INOUT` outputs; cursor outputs show the cursor name returned by JDBC.
- A GaussDB DDM entry for M-protocol endpoints, logical-table metadata and paged queries, plus GaussDB signed-128-bit `LARGE SEQUENCE` properties and DDL.

Source baselines:

- [Complete enhanced source in this ecosystem release](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-gaussdb-enhanced-source-20261204.tar.gz)
- The source archive uses `5065375f8143f2e2d651a106bcfe332b759fb3c8` as its base and explicitly records the 46 working-tree changes delivered in the build. See [SOURCE-REVISIONS.json](./SOURCE-REVISIONS.json) for components and the archive's `SOURCE-MANIFEST.json` for per-file digests.
- [Independent test project](https://github.com/jarrenL/gaussdb-dbeaver-tests)

- [Existing R3 illustrated GUI guide (Chinese, historical screenshots)](./GAUSSDB_GUI_OPERATION_MANUAL.md)
- [Current connection, debugging, Package, and DDM manual (V1.12, Chinese Word download)](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/GaussDB_DBeaver_Debug_and_Package_Manual_20261121.docx)
- [Source components and revisions](./SOURCE-REVISIONS.json)

## 2. Scope

| Item | Current release scope |
| --- | --- |
| Client version | DBeaver 26.1.5 GaussDB Enhanced Edition |
| Client platform | Linux x86_64, Linux ARM64/aarch64, and Windows x86_64; there is no native Windows ARM64 package |
| Validated database | Real GaussDB 507 A/M connections; partition and refresh checks use centralized 507 ORA. See section 9 for scope |
| Compatibility modes | Detects ORA/A, MYSQL/B, TD/C, PG, and M; features are enabled according to server capabilities |
| PL/SQL debugging | Enabled when the server provides the required `DBE_PLDEBUGGER` signatures and the current user has permission |
| Package management | Full capability is intended for Package-capable centralized ORA deployments; other deployments use capability-based fallback behavior |

M compatibility mode supports connections, object browsing, and basic SQL operations. This release does not claim PL/SQL debugging support for M mode. The client checks compatibility mode, routine language, debug API signatures, and permissions before starting a session and displays an explicit reason when a requirement is not met.

## 3. Download and integrity verification

This ecosystem release provides four client binaries, three product manifests, complete enhanced source, and a standalone Word manual. Run `uname -m` on Linux; this round provides Windows x86_64 only:

| Platform | Client download | Product manifest |
| --- | --- | --- |
| Linux `x86_64` | [Linux x86_64 client](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-linux-x86_64-20261130-package-list.tar.gz) | [Linux x86_64 manifest](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-linux-x86_64-20261130-package-list.PRODUCT-MANIFEST.json) |
| Linux `aarch64` | [Linux ARM64 client](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-linux-aarch64-20261130-package-list.tar.gz) | [Linux ARM64 manifest](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-linux-aarch64-20261130-package-list.PRODUCT-MANIFEST.json) |
| Windows x86_64 portable | [ZIP](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list.zip) | [Windows x86_64 manifest](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list.PRODUCT-MANIFEST.json) |
| Windows x86_64 per-user installer | [Setup EXE](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list-setup.exe) | [Same Windows x86_64 manifest](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list.PRODUCT-MANIFEST.json) |

- [Release page](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/tag/dbeaver-gaussdb-26.1.5-20261204)
- [SHA256SUMS](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/SHA256SUMS)
- [Complete enhanced source, including matching dbeaver-common](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/dbeaver-gaussdb-enhanced-source-20261204.tar.gz)
- [Current V1.12 connection, debugging, Package, and DDM manual (Chinese Word)](https://github.com/huaweicloud-samples/database-gaussdb-ecosystem/releases/download/dbeaver-gaussdb-26.1.5-20261204/GaussDB_DBeaver_Debug_and_Package_Manual_20261121.docx)

The standalone Word asset has an ASCII filename for download compatibility and Chinese content; client archives retain a Chinese filename. The current V1.12 attachment covers the unified connection flow, driver and JDBC settings, debugging, Package, partitioning, and DDM. Section 8 retains existing R3 screenshots as an operation reference; it does not imply that every image was recaptured in this round. Older release links embedded in unchanged client archives are build-time snapshots; this section is canonical for current packages, checksums, and source attachments.

For installation, download the appropriate client and use the online or Word guide. Download the complete source archive when building or reviewing the implementation.

The default **Source code (zip/tar.gz)** links on the GitHub Release page archive the ecosystem documentation repository. For the enhanced DBeaver source, use the explicitly named `dbeaver-gaussdb-enhanced-source-20261204.tar.gz` above. It contains complete `dbeaver/` and matching `dbeaver-common/` trees plus a file-hash `SOURCE-MANIFEST.json`.

Place the selected client and `SHA256SUMS` in the same directory. Each downloaded file must report `OK`; `--ignore-missing` skips other architectures and assets that were not downloaded. Expected digests are provided by this release's `SHA256SUMS`.

```bash
uname -m
sha256sum --ignore-missing -c SHA256SUMS
```

On Windows, PowerShell can verify a downloaded ZIP or EXE against `SHA256SUMS` (set `$asset` to the actual filename):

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

## 4. Installation and startup

All clients include a Java 21 runtime. Extract or install into a new directory instead of overwriting an active installation.

On x86_64:

```bash
mkdir dbeaver-gaussdb-linux-x86_64
tar -xzf dbeaver-ce-26.1.5-gaussdb-linux-x86_64-20261130-package-list.tar.gz -C dbeaver-gaussdb-linux-x86_64
cd dbeaver-gaussdb-linux-x86_64
./dbeaver/dbeaver
```

On ARM64/aarch64, use the other archive:

```bash
mkdir dbeaver-gaussdb-linux-aarch64
tar -xzf dbeaver-ce-26.1.5-gaussdb-linux-aarch64-20261130-package-list.tar.gz -C dbeaver-gaussdb-linux-aarch64
cd dbeaver-gaussdb-linux-aarch64
./dbeaver/dbeaver
```

If the launcher is not executable:

```bash
chmod +x dbeaver/dbeaver
./dbeaver/dbeaver
```

To force Simplified Chinese at startup:

```bash
./dbeaver/dbeaver -nl zh
```

The Windows ZIP has a top-level `dbeaver/` directory. Extract it into a new destination and use a separate workspace:

```powershell
$destination = "$env:LOCALAPPDATA\GaussDBClient-20261204"
Expand-Archive .\dbeaver-ce-26.1.5-gaussdb-windows-x86_64-20261130-package-list.zip -DestinationPath $destination
& "$destination\dbeaver\dbeaver.exe" -data "$env:LOCALAPPDATA\DBeaver-GaussDB\workspace"
```

The Setup EXE installs for the current user without requesting elevation and refuses to overwrite an existing version directory. Uninstall removes only files recorded in the installation manifest; it does not recursively delete the workspace or files added later. Windows packages are unsigned and may be blocked by SmartScreen or enterprise endpoint policy. Verify SHA-256 and follow the organization's software-approval process instead of disabling system protection.

![Simplified Chinese configuration](./imgs/language-config.png)

After the main window closes, background processes may need several seconds to save and release the workspace. Wait for the previous process to exit before starting another instance, or DBeaver may report `Can't lock workspace`.

## 5. Create the first connection and configure JDBC

Complete the connection before starting routine or Package debugging. See the [online illustrated manual](./GAUSSDB_GUI_OPERATION_MANUAL.md) for full-window screenshots and annotations, or download the Word manual for offline use.

1. Obtain the reachable server host, port, database name, account, and compatibility mode from the database administrator. The host is a database endpoint, not the client extraction directory.
2. Open **Database → New Database Connection**, or the new-connection toolbar action, and select the single **GaussDB** entry for both O/A/ORA and M databases. Add the matching JDBC JAR as described below.
3. Enter the connection details. For M databases, select **M compatibility: mCompatible=true, yearIsDateType=true**; leave it cleared for A/O databases. This sets JDBC properties for this connection and does not change the database compatibility mode. Omit `mCompatible` and `yearIsDateType` from URL query strings; the page reports a conflict and prevents connecting until they are removed. Run **Test Connection**, finish the wizard, and confirm that the connection expands in **Database Navigator**.
4. Expand the database and schema, check the tables and supported routines or packages, then follow sections 6 and 7 for debugging and compilation.


The distribution does not bundle a GaussDB JDBC driver. Use an organization-approved driver that matches the target database version:

1. Start DBeaver and select **Database** > **Driver Manager**.
2. Select **GaussDB** and choose **Edit**, or use **Edit Driver Settings** in the new-connection wizard.
3. Add the GaussDB JDBC JAR on the **Libraries** page.
4. The default configuration for commonly used `gsjdbc4.jar` is `org.postgresql.Driver` with `jdbc:postgresql:`. If the official JAR actually provides `com.huawei.gaussdb.jdbc.Driver`, configure it with `jdbc:gaussdb:` in the driver editor. Match the actual class and protocol; do not infer them from the filename or require a different JAR solely because the database is in O mode. Avoid conflicting driver versions.
5. Create a connection and enter the host, port, database, user, and password.
6. Run **Test Connection** and finish the wizard after it succeeds. Use SQL to query `version()`, `current_database()`, `current_user`, and `pg_settings.sql_compatibility` to confirm the actual target; the success dialog does not replace these queries.

The client does not silently alter private session parameters. If a server capability requires an additional parameter, the capability check or server error reports it explicitly so that a user or database administrator can review and set it deliberately.

Built-in GaussDB drivers disable “Thread safe driver” by default, serializing statements and result reading on each connection to avoid driver concurrency failures during multi-schema refresh. Separate connections remain parallel. If an old workspace or custom driver explicitly enables this option, disable it in Database → Driver Manager → Edit and reconnect. This is a client setting and does not alter database session parameters.

R3 exposes one **GaussDB** entry in the new-connection picker. The three previous driver definitions remain internally available for saved connections, and Driver Manager can still edit their configuration. The unified entry was tested with a matching `gsjdbc4.jar` on both architectures: real GaussDB 507 A/M connections, detected modes and saved/reopened M options passed. Separate JDBC checks covered temporary-table DDL, bound Unicode/SQL NULL and rollback. This does not establish acceptance of every driver version or M data type.

The unified new-connection picker, with legacy definitions retained for saved connections:

![The new-connection picker shows one GaussDB entry](./imgs/new-connection-gaussdb.png)

Select the explicit M option on the main connection page for M databases; leave it cleared for A/O databases:

![Explicit M compatibility options on the main connection page](./imgs/connection-m-options.png)

Choose **Edit Driver Settings** to verify the driver class. In host mode, return to the main page to confirm the generated JDBC URL:

![Driver class and URL template](./imgs/connection-driver-class.png)

The connection's **Driver properties** page shows the effective JDBC options; `mCompatible=true` corresponds to the selected M checkbox:

![JDBC properties for this connection](./imgs/connection-driver-properties.png)

## 6. Debug a stored procedure or function

### 6.1 Start a debug session

1. In **Database Navigator**, expand the database, schema, and **Procedures** or **Functions** node.
2. Open the routine and save its source.
3. Double-click the editor ruler beside an executable line to add a breakpoint.
4. Open **Database** > **Database Debug...**, or the debug (bug) toolbar drop-down > **Database Debug Configurations...**, then create a database debug configuration. **Debug As** on a specific routine is another entry point.
5. Select the data source and routine, then provide values for all `IN` and `INOUT` parameters.
6. Choose **Debug**.

Enter composite arguments using the database type's text format, for example `(1,张三)`. Quote a field containing a comma with double quotes, for example `(2,"Alice, Jr.")`; do not wrap the whole input in SQL single quotes. The debugger resolves each parameter's actual type OID and qualifies user-defined type names with their owning schema, including when the routine and type are in different schemas. Built-in numeric and text arguments retain their existing call format.

To pass SQL NULL for the entire parameter, select SQL NULL in the input-mode column rather than supplying a string value. Composite objects still use text input; a field-by-field object editor is not provided.

![Composite argument fields after suspension](./imgs/object-parameter-debug.png)

The generic **Run** > **Run Configurations...** menu remains available for other launch types; the database debug type is offered only in **Debug Configurations**. Execute ordinary SQL in the SQL editor.

![Debug source and breakpoint](./imgs/debug-source.png)

### 6.2 Execution control and variables

| Action | Shortcut | Description |
| --- | --- | --- |
| Step Into | F7 | Enter the procedure or function called by the current line |
| Step Over | F8 | Execute the current line without entering the callee |
| Step Return | Shift+F7 | Continue until the current call frame returns |
| Resume | F9 | Continue to the next breakpoint or completion |
| Terminate | F10 | Terminate the current debug session |

The **Variables** view displays local variables and permits supported values to be changed. The watch view accepts variable names. Server-rejected types, constants, and invalid values are displayed as errors and are never reported as successful updates.

Inspect cursor state:

1. Pause at a line after `OPEN`, `FETCH`, or `CLOSE` and open **Variables**.
2. Find the `refcursor` or `sys_refcursor` variable. When the server supplies recognized state data, its value shows a summary such as `(ROWCOUNT=1, ISOPEN=true, FOUND=true, NOTFOUND=false)`.
3. Expand the cursor to inspect the read-only `%ISOPEN`, `%FOUND`, `%NOTFOUND`, and `%ROWCOUNT` children. `NAME` is also shown when the server provides a portal name; Package cursors also expose `PACKAGE` to distinguish equal names from different packages. Missing attributes are never replaced with `false` or `0`; an explicit null is shown as `NULL`.
4. In **Expressions**, add the cursor variable name, such as `cur`, to inspect its complete state, or `cur%ROWCOUNT` / `cur%ISOPEN` to watch one attribute. Cursor names are case-sensitive; attribute names are case-insensitive. Only variable names and these attributes are supported; arbitrary expressions are not executed. If several packages expose the same cursor name in the selected frame, an unqualified attribute watch reports an ambiguous name. Expand the cursor with the matching `PACKAGE` in Variables instead.
5. Step and inspect the value at the next suspension. Selecting a different call frame displays that frame's state. Stepping no longer forces the visible **Expressions** tab to switch to **Breakpoints**.

The cursor and its state children are read-only. Unrecognized, conflicting, or ambiguous data remains visible as the original value or separate variable rows. The client only interprets data already returned by `info_locals()`; it does not issue an additional `FETCH`, rerun the original query, or set new private session parameters. **This is cursor-state inspection, not a cursor result grid. Result rows, original SQL, and column structure are not available during a pause and require a future server interface.**

![Steps and variables](./imgs/debug-step-variables.png)

### 6.3 Call stack and transaction result

The **Call Stack** view displays nested routine calls. Selecting another frame refreshes source navigation and variables; double-clicking a frame opens the corresponding routine.

![Call stack](./imgs/call-stack.png)

The completion dialog defaults to Rollback and applies only to the remaining open transaction on the target connection. A `COMMIT` already executed inside the routine cannot be undone by this final rollback; the choice applies to later changes that remain uncommitted. Commit/Rollback handles database data and does not save editor source. Save and compile source changes in the object editor before debugging.

![Debug transaction choice](./imgs/debug-transaction-choice.png)

### 6.4 Selecting Package members

Package members are separate from standalone procedures/functions under a schema. In a new DBeaver debug configuration, select the connection, then expand Schema → target schema → Packages → target package → Procedures → target member in the routine chooser. Package functions are under the same package's Functions folder. For a member with no input parameters, an empty parameter table is expected.

Package member debugging requires a transaction-scoped `SET LOCAL search_path`. Review the setting and its scope on the configuration page, then optionally acknowledge it for this launch. Without that checkbox, choosing **Debug** opens a confirmation showing the connection, database, Package member and setting. Choosing **No** cancels the launch. Once an acknowledgement has been used, repeating the launch from the toolbar or a saved configuration requires a new acknowledgement. Restarting the client does not retain the previous acknowledgement.

**Apply** being disabled is normal when a saved configuration has no changes. **Debug** availability depends on a valid connection, routine and input parameters. Leaving the setting acknowledgement unchecked does not disable **Debug** for an otherwise valid configuration; confirmation is still required at launch.

### 6.5 Breakpoints and source tabs

The **Breakpoints** view retains configured breakpoints for the entire workspace after a session ends or the client restarts. It is not a log of breakpoint hits in the current execution. One connection can contain different databases, routines and lines, so identical connection labels do not by themselves indicate duplicates. Multiple records with the same connection, database, routine OID and line are duplicates.

Breakpoint labels include the connection identity, including when a custom label is used. Toggling a breakpoint at the same source line removes all matching duplicate records while preserving other connections. The client does not clear saved breakpoints automatically. Select unused breakpoints in the **Breakpoints** view to remove them, or uncheck them to disable them.

In **Breakpoints**, a single click selects a breakpoint; double-click to open its source and navigate to the breakpoint line. Merely switching to the Breakpoints or another view tab does not open source automatically. On initial or slow loading, execution-line and instruction-pointer positioning waits until the source document has loaded. After a source tab is closed or another view is selected, outdated asynchronous source results are ignored so the tab is not reopened and focus is not taken back.

### 6.6 Edit and save a stored procedure

Finish the current debug session and resolve the remaining transaction first. In Database Navigator, expand **connection → database → schema → target schema → Procedures**, double-click the routine, then select **Properties → Source**. Edit the complete `CREATE OR REPLACE` definition, press **Ctrl+S**, review the save SQL and confirm. Start a new debug session after saving; suspended code cannot be hot-replaced.

![Normal source editor: red boxes mark the routine and Source](./imgs/routine-source-entry.png)

## 7. Package compilation and error navigation

1. Expand **Packages** under a schema in a Package-capable database.
2. Right-click a Package.
3. Select full Package, specification-only, or body-only compilation.
4. Review the compilation result and error list.
5. Double-click an error with a line number to navigate to the matching source line.

![Package compilation](./imgs/package-compile-menu.png)

![Package errors](./imgs/package-errors.png)

![Package error navigation](./imgs/package-error-location.png)

Multiple Packages can be selected in Database Navigator for batch deletion. The client displays the object list and asks for confirmation before execution.

![Package batch deletion](./imgs/package-delete-confirm.png)

If a distributed server does not support forced invalid Package bodies or compilation diagnostic views, the client displays the direct server error and does not report compile-error navigation as successful.

## 8. Inspect partitions and subpartitions

1. In Database Navigator, expand **connection → database → schemas → target schema → Tables** and double-click the partitioned table.
2. On **Properties**, inspect **Partition key**, for example `RANGE (id)`, `LIST (region)`, `HASH (id)`, or `INTERVAL (event_date)`.
3. Select **Partitions** in the Properties sidebar to see first-level names and **Partition expression** boundaries. The table's **Partitions** folder in the navigator provides another entry point.
4. For a two-level table, expand **Partitions → first-level partition → Subpartitions**. Double-click the first-level partition and select **Properties → Subpartitions** to view child names and boundaries. Its own boundary and its children's partitioning key are displayed separately.
5. After a database-side partition change, select the parent table or partition and press **F5**. Check both the tree and the open list. A leaf without children does not expose an empty Subpartitions folder.

In these screenshots, `orders_nested` uses RANGE partitioning on `id`. Its `p_low` partition has boundary `VALUES LESS THAN (100)` and uses LIST subpartitioning on `region`; the child boundaries are `VALUES ('CN')` and `VALUES (DEFAULT)`. An unbounded RANGE partition displays `MAXVALUE`. Inspecting this metadata does not modify partition definitions.

Maximize the window and, when needed, close the right-hand Chat tab to make room for the name, partition key, and partition expression columns.

Actual client in the Kylin V10 x86_64 container:

![x86_64: expanded partitions, subpartitions, and boundaries](./imgs/partition-x86_64-expanded.png)

The same operation in the Kylin V10 ARM64 container:

![ARM64: expanded partitions, subpartitions, and boundaries](./imgs/partition-aarch64-expanded.png)

## 9. Validation results

### 9.1 2026-12-04 release validation

- All 210 Tycho product modules for application build `26.1.5.202611270250` built successfully. GaussDB debugger OSGi tests ran **669 cases: 492 passed, 177 conditionally skipped, zero failures or errors**.
- All 43 cross-platform packaging checks passed. The Linux x86_64 and ARM64 product manifests contain 1,202 entries each; the Windows x86_64 product manifest contains 1,302 entries. The Release provides a separate SHA-256 for every manifest and binary.
- Four GaussDB bundles and the shared PostgreSQL, navigator, and debugger bundles have matching versions and byte digests on Windows and Linux. Clean products contain no test plug-ins or test registrations.
- Against a real centralized GaussDB 507 ORA database, an isolated account first reproduced the old empty Package node while base `gs_package` remained readable and optional `pg_object` was denied. The current Linux x86_64 client then expanded the same Package through the fallback; the Linux ARM64 client also displayed the Package member.
- A 507 ORA isolated procedure verified completed-debug display of `IN`, `INOUT`, ordinary `OUT`, and cursor `OUT` values, along with separate remaining-transaction rollback and commit paths.
- The Windows ZIP passed guest-side SHA-256, extraction, and bundled Temurin `21.0.12.1+1-LTS` startup under Windows 11 ARM64 x64 emulation. This is not native x86_64 Windows acceptance of the full GUI, installer, or database workflow.

Partition and connection screenshots in section 8 are retained from the existing R3 GUI acceptance to explain control locations; they were not recaptured in this round. New Linux GUI acceptance for this release focused on low-privilege Package navigation and does not expand the historical partition scope.

## 10. Current boundaries

- This release provides Linux x86_64, Linux ARM64/aarch64, an unsigned Windows x86_64 ZIP, and an unsigned per-user Windows installer. It does not provide a native Windows ARM64 or macOS package.
- Windows coverage is currently limited to archive, manifest, bundled-Java, and cross-platform bundle-consistency checks. Setup EXE installation/uninstallation, the interactive GUI, and database connectivity were not accepted. A Windows 11 ARM x64-emulation smoke test does not replace native x86_64 Windows or customer-environment acceptance.
- Object-parameter guidance covers the composite examples above; it does not establish acceptance for every object, array or domain type. ARM coverage in this round is listed in section 9.1. Neither container comparison replaces acceptance on customer hardware, a native Kylin kernel or a virtual desktop.
- Locally rebuilt Linux native libraries in the package are not digitally signed. Verify integrity with the published SHA-256 digest and product manifest.
- GaussDB JDBC, `gs_dump`, `gs_restore`, and other native database tools are not distributed with the client.
- PL/SQL debugging depends on server debug APIs, compatibility mode, routine language, and user permissions.
- Package error navigation depends on Package and compilation-diagnostic capabilities in the target server version.
- Paused local cursors expose server-supplied state only. Result rows, original SQL, and column-structure previews require a future server interface. Confirm the returned format and required permissions on the target server version.
- Before first use in a target environment, verify the digest and run organization-specific connection, debugging, transaction, and Package acceptance tests.

## 11. Build from the delivered source

The complete source archive contains sibling `dbeaver/` and `dbeaver-common/` directories. The latter is pinned to official commit `2df03e58480c6325732f476e8355e375cec5405e`; do not replace it with a moving branch. See the [component record](./SOURCE-REVISIONS.json) and the archive's `SOURCE-MANIFEST.json` for revisions and origins.

Install JDK 21+ and Maven 3.9.x, extract the source archive, and enter its `dbeaver` directory. Replace the JDK path below with the actual installation path and confirm that `mvn -v` uses Java 21+:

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

The application qualifier is `202611270250`, and the Release tag is `dbeaver-gaussdb-26.1.5-20261204`. `-DskipTests=true` packages the product without executing tests. Maven/P2 dependencies must be reachable or available in a complete, matching offline cache; downloading the source alone does not guarantee an automatic offline build.

The command builds the Java/Eclipse product. Recreating Linux archives additionally requires architecture-matched native libraries, pinned SWT/Equinox sources, a JRE, Node.js 22+, and assembly tools. Windows x86_64 also requires a matching Temurin JRE and NSIS. See `product/community/kylin/README.zh-CN.md`, `product/community/windows/README.md`, and `THIRD-PARTY-SOURCES.md` in the source. Auditable source and platform build validation do not imply byte-identical rebuilds. Use the linked V1.12 manual for customer operations. Older links embedded in unchanged client archives are build-time snapshots; section 3 of this page is canonical for current package downloads, checksums, and source attachments.

## 12. Licensing

DBeaver Community source and these enhancements are provided under the applicable Apache License 2.0 terms. Bundled third-party components remain under their respective licenses; third-party source and license information is included in the package.

For the unified entry, omit `mCompatible` and `yearIsDateType` from URL query strings. The connection page rejects these conflicting URL parameters; use the explicit M option or the Driver properties page.
