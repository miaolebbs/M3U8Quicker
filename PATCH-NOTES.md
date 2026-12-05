# M3U8Quicker 1.3.1 个人增强分支说明（Patch Notes）

本仓库是 [Liubsyy/M3U8Quicker](https://github.com/Liubsyy/M3U8Quicker) 的个人 fork，基于官方 tag **1.3.1**（commit `47e0c90`）在分支 `patched-1.3.1` 上做了三处功能性改动 + 一个构建工作流。全部改动都在前端（React/TS）与 CI，**没有改 Rust 侧代码**，因此不需要改动官方数据目录结构，也不会影响已有任务与设置文件。

> 这是个人使用的非官方构建，不是上游代码，请勿把本分支直接当作上游 PR 提交。

---

## 一、改动总览

与上游 `1.3.1` 相比，共 7 个文件、7 个提交：

| 文件 | 变更量 | 作用 |
| --- | --- | --- |
| `src/App.tsx` | +39 / -7 | 深链协议尾斜杠兼容；新增"是否自动开始下载"状态并接入设置面板 |
| `src/components/NewDownloadModal.tsx` | +16 / -1 | 「新建下载」弹窗支持自动提交（自动开始下载的执行端） |
| `src/components/SettingsModal.tsx` | +17 / -0 | 「设置 → 下载设置」新增开关 UI |
| `src/types/settings.ts` | +20 / -0 | 开关的读写与默认值（localStorage） |
| `src/i18n/locales/en.json` | +3 / -0 | 新增 3 条英文文案 |
| `src/i18n/locales/zh-CN.json` | +3 / -0 | 新增 3 条中文文案 |
| `.github/workflows/build-windows.yml` | +56 / -0 | 手动触发的 Windows 云端构建，产出 exe artifact |

---

## 二、改动 1：修复 Windows 深链尾斜杠导致"点扩展没反应"

**问题现象**：官方 1.3.1 在 Windows 上通过浏览器扩展点击下载时，应用被唤起但不弹窗、不建任务，静默失败；手动在应用里新建下载则一切正常。

**根因**：Windows 把深链交给 exe 时，会把它规范化成带尾斜杠的形态（例如 `m3u8quicker://new-task/`、`m3u8quicker:///new-task/`）。原代码对 action 只做了小写化、没处理尾斜杠：

```ts
const action = (parsed.hostname || parsed.pathname.replace(/^\/+/, "")).toLowerCase();
if (action !== "new-task") return null;
```

只要走 `pathname` 分支（host 为空），`action` 就会取到 `"new-task/"`，与 `"new-task"` 严格比较不相等 → 直接 `return null`，整条深链被静默丢弃，表现就是"应用被唤起但什么都不发生"。

**修复**：在 5 个深链解析函数（`parseDownloadDraft`、`parseNewLiveRecordDraft`、`parsePreviewDraft`、`parseBatchTransferLink`、`parseBatchDownloadDraft`）里统一追加去尾斜杠：

```ts
const action = (parsed.hostname || parsed.pathname.replace(/^\/+/, ""))
  .toLowerCase()
  .replace(/\/+$/, "");
```

**效果**：`m3u8quicker://new-task?...`、`m3u8quicker:///new-task?...`、`m3u8quicker://new-task/?...` 三种写法都能正确识别；顺带修好了录制 / 预览 / 批量深链的同类问题。

---

## 三、改动 2 + 3：从浏览器扩展点下载后自动开始（不弹确认）

**原版行为**：扩展唤起应用 → 弹出「新建下载」窗口并预填 URL/文件名 → 需要手动点「开始下载」。

**改动 2（`NewDownloadModal.tsx`）**：新增可选属性 `autoSubmit?: boolean`，并在组件内新增一段提交 effect：

```tsx
const autoSubmitKeyRef = useRef<number | null>(null);
useEffect(() => {
  if (!isOpen || !autoSubmit) return;
  const key = resetKey ?? 0;
  if (autoSubmitKeyRef.current === key) return;   // 同一个任务只自动提交一次
  autoSubmitKeyRef.current = key;
  const timer = setTimeout(() => { void handleSubmit(); }, 600);
  return () => clearTimeout(timer);
}, [autoSubmit, isOpen, resetKey]);
```

600 ms 延迟是为了让弹窗完成 HLS/直链探测与表单回填，避免空提交；`resetKey` 去重防止重复建任务。

**改动 3（`App.tsx`）**：新增 `autoSubmitDownload` 状态，深链命中单任务时置为"是否自动开始下载"的当前值，并作为 `autoSubmit` 传给弹窗；在 `onClose` / `onSubmit` 里复位，保证下一次手动新建下载不会被误自动提交。

**效果**：开关开启时，扩展点下载 → 应用直接建任务并开始下载（实测 66,978,180 字节 HLS 流约 23 秒完成，5~7 MB/s）；开关关闭时恢复官方原版行为。

---

## 四、改动 4：新增「设置 → 下载设置 → 自动开始下载」开关

这是本分支相对最初"一律自动开始"的进一步完善——把行为做成可配置项。

**`src/types/settings.ts`**：新增存储键与读写函数，默认值 `true`（保持自动开始）：

```ts
export const AUTO_START_DOWNLOAD_STORAGE_KEY = "m3u8quicker.autoStartDownload";

export function readAutoStartDownloadSetting(): boolean {
  try {
    const raw = localStorage.getItem(AUTO_START_DOWNLOAD_STORAGE_KEY);
    return raw === null ? true : raw !== "false";
  } catch { return true; }
}

export function writeAutoStartDownloadSetting(value: boolean): void {
  try { localStorage.setItem(AUTO_START_DOWNLOAD_STORAGE_KEY, value ? "true" : "false"); } catch {}
}
```

**`src/App.tsx`**：用 `useState(() => readAutoStartDownloadSetting())` 初始化，并用 `useRef` 镜像最新值——因为深链监听的 `useEffect` 依赖数组为空，闭包只会捕获首次渲染的值，直接在 effect 里读 state 会拿到过期值。

**`src/components/SettingsModal.tsx`**：新增两个可选属性 `autoStartDownload` / `onAutoStartDownloadChange`，并在 `download` 标签页顶部渲染标题 + Switch + 说明文字。

**`src/i18n/locales/*.json`**：`en` 与 `zh-CN` 各新增 3 条 key（`autoStartDownload`、`enableAutoStartDownload`、`autoStartDownloadDescription`）。`t()` 是 `keyof typeof en` 的强类型函数，缺 key 会编译失败，所以必须同步；其余语言走 `fallbackLng: "en"`。

**效果与边界**：

- 默认开启；关闭后重启应用仍保持关闭（偏好存 localStorage，和主题、缩放同一机制）。
- 只影响浏览器扩展触发的**单任务**下载；批量下载、直播录制、视频预览等深链行为不变。
- 该偏好不写入 `settings.json`（Rust 侧设置），清理 WebView 数据 / 重装 / 换 Windows 用户后回到默认"开启"。如果希望进 `settings.json`，需要改 Rust 侧 `models.rs` + `commands.rs` 并重新编译。

---

## 五、改动 5：`.github/workflows/build-windows.yml`

官方仓库只发布安装包，没有可手动触发的 Windows 构建。这个工作流用于在没有本地 Rust/MSVC 工具链的机器上产出 exe：

- 触发方式：Actions → `build-windows` → Run workflow（`workflow_dispatch`）；
- 环境：`windows-latest` + Node LTS + `dtolnay/rust-toolchain@stable` + cargo 缓存；
- 步骤：`npm ci` → `npm run build` → `npx tauri build --no-bundle --config src-tauri/tauri.windows.conf.json`；
- 产物：`m3u8quicker-exe` artifact（单个 `m3u8quicker.exe`，约 6.7 MB）。

`--no-bundle` 只出裸 exe，不出 MSI/NSIS；直接用新 exe 覆盖安装目录里的同名文件即可升级，替换前建议备份。

---

## 六、行为对比

| 场景 | 官方 1.3.1 | 本分支 |
| --- | --- | --- |
| 扩展点下载（Windows，URL 被补尾斜杠） | 唤起应用但静默丢弃，无弹窗 | 正常弹窗 / 正常建任务 |
| 扩展点下载（开关开启，默认） | 弹窗 + 手动点「开始下载」 | 弹窗后约 0.6 s 自动开始下载 |
| 扩展点下载（开关关闭） | — | 与官方一致：弹窗预填，等手动确认 |
| 单任务 HLS / 直链 URL | 正常 | 正常（未改下载内核） |
| 批量、直播录制、预览深链 | 尾斜杠同样会失效 | 尾斜杠兼容已修复 |
| 设置项数量 | — | 下载设置页多一个「自动开始下载」 |

---

## 七、构建与验证记录

- 构建：GitHub Actions `build-windows`，成功 run 例：`47529113971`、`47526387192`，单轮约 6 分钟；产物 exe 6,739,968 / 6,740,992 字节。
- 功能实测（Windows 10/11 桌面，本地 SOCKS5 代理）：
  - 开关开启：深链 `m3u8quicker://new-task?...` → 自动建任务并下载完成（66,978,180 字节，64 段，约 23 秒）；短文件 788,493 字节 1 秒内完成。
  - 开关关闭：深链只弹出预填窗口，任务数保持 0；手动点「开始下载」后正常完成。
  - 持久化：关闭开关 → 结束进程 → 重启 exe → 开关仍为关闭。
- 未改动：Rust 后端、下载内核、扩展源码、设置文件格式。

---

## 八、升级 / 回滚

1. 备份当前 `m3u8quicker.exe`；
2. 用 Actions 产物（或本分支自行构建）的 exe 覆盖安装目录同名文件；
3. 回滚即把备份文件改回原名。

---

## 九、注意事项

- 本项目仅为个人构建，代码风格与文案未按上游规范整理，**不建议直接向上游提 PR**；如需上游采纳，建议拆分：① 尾斜杠兼容（纯 bugfix）；② 自动开始下载（需产品决策）。
- 自动开始依赖扩展先唤起应用；若系统未注册 `m3u8quicker://` 协议，扩展点击仍不会生效（需运行过一次安装版应用完成注册）。
- 扩展侧若手动把深链改成三斜杠 `m3u8quicker:///new-task`，本分支与官方 1.3.1（未打补丁）行为不同：官方会失效，本分支可用。仓库内扩展源码未改动。

---

## 十、补丁化构建：`patches/` + `build-from-tag`（升级推荐）

除了"改好的分支源码"，本仓库还提供一份标准补丁和一条按 tag 构建的工作流，方便跟随上游版本。

**补丁文件**：`patches/m3u8quicker-1.3.1-src.patch`

- 由 `1.3.1 → patched-1.3.1` 的 diff 生成，只包含 `src/` 下 6 个文件（App、NewDownloadModal、SettingsModal、types/settings、en.json、zh-CN.json），排除 README、文档与工作流；
- 12,538 字节，LF 行尾，可用 `git apply -p1` 直接套到官方 1.3.1 源码上。

**工作流**：`.github/workflows/build-from-tag.yml`（与 `build-windows.yml` 并存，后者用于直接构建分支）

参数：

| 输入 | 默认值 | 说明 |
| --- | --- | --- |
| `upstream_ref` | `1.3.1` | 要编译的上游 tag，升级时就填新 tag，如 `1.3.2` |
| `patch_path` | `patches/m3u8quicker-1.3.1-src.patch` | 任意补丁路径，可为空则构建原版 |

步骤：checkout 本仓库取补丁 → 下载 `codeload` 上游 tag 源码包 → `git init` 建立基线 commit → 归一化并 `git apply` → `npm ci` → `npm run build` → `tauri build --no-bundle` → 上传 `m3u8quicker-exe-<tag>` artifact。

**关键坑（已内置处理）**：Windows 上 `actions/checkout` 会把文本文件（含 `.patch`）转成 CRLF，补丁从 12,538 字节变成 12,826 字节，`git apply` 的上下文随之失配。工作流里先把补丁归一化为 LF 再应用，否则会报 `patch does not apply`。

**验证记录**：run `47540028044`（`upstream_ref=1.3.1`）构建成功，产物 6,738,432 字节；替换后可观察到「下载设置 → 自动开始下载」开关默认开启，深链自动建任务并下载完成（788,493 字节）。

**升级流程**：Actions → `build-from-tag` → Run workflow，把 `upstream_ref` 改成新 tag 即可。若上游自己已修复尾斜杠问题，先在补丁里删掉对应的 5 个 hunk（否则会冲突），再构建。

---

## 十一、本机一键升级脚本 `upgrade.ps1`

云端构建解决了本机没有 Rust/MSVC 工具链的问题，但每次仍要手动"跑 Actions → 下载 artifact → 关进程 → 备份 → 覆盖 → 验开关"。`upgrade.ps1` 把这一串全部串成一条命令，脚本放在安装目录下，**不需要本机安装 node / rust / git**。

用法：

```powershell
# 跟随最新 tag（默认行为）
.\upgrade.ps1 -Token ghp_xxxxxxxx

# 指定 tag
.\upgrade.ps1 -Tag 1.3.2 -Token ghp_xxxxxxxx

# 复用已有构建，只做"下载 + 替换 + 验收"（改脚本调试时最省时间）
.\upgrade.ps1 -RunId 47542034374 -Token ghp_xxxxxxxx -FullTest

# 换一份补丁（例如上游已修复尾斜杠、只需自动开始下载）
.\upgrade.ps1 -Tag 1.3.2 -PatchPath patches/m3u8quicker-1.3.1-src.patch -Token ghp_xxxxxxxx
```

参数：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `-Tag` | `latest` | 上游 tag；解析不到 release 时回退到 tag 列表（会出现 `ffmpeg-2026-11-01` 这类非版本 tag，建议显式传 `-Tag`） |
| `-Token` | 必填 | classic token（需要 `repo` + `workflow` 权限），脚本不落盘 |
| `-PatchPath` | `patches/m3u8quicker-1.3.1-src.patch` | 传给 `build-from-tag` 的补丁路径 |
| `-RunId` | `0` | 复用已有的成功构建，跳过新建 run |
| `-InstallDir` / `-ExeName` | `G:\迅雷下载\down\M3U8Quicker` / `m3u8quicker.exe` | 安装位置 |
| `-FullTest` | 关 | 额外做深链自动下载验收 |
| `-SkipSmoke` | 关 | 跳过 UI 冒烟（只替换文件） |

流程：预检查（目录/exe/令牌）→ 解析 tag → `workflow_dispatch` 触发 `build-from-tag` 并轮询 → 下载 artifact（走 302，用 `HttpClient` 拿 `Location` 再匿名下载）→ 关进程 → 备份 `m3u8quicker.exe.bak-<时间戳>`（只保留最近 6 个）→ 覆盖 → 启动 → UIA 打开「设置 → 下载设置」读开关状态 → 深链测试 → 清理测试任务并重启。

验收记录（run `47542034374`）：

```text
[OK] 当前 exe: 6738432 字节
[OK] 已备份: m3u8quicker.exe.bak-20261206-004659
[OK] 「自动开始下载」开关存在，当前状态: On
  下载目录: G:\迅雷下载
  第 1 次未触发（应用启动后首次 URI 激活可能被系统丢弃），3 秒后重试
[OK] 自动下载成功: 788493 字节
[OK] 测试任务与文件已清理，应用已重启
```

### 已知限制（脚本内已规避）

- ~~应用启动后首次 URI 激活可能被 Windows 丢掉~~ **已在 2026-12-06 修复**：真正的根因不是协议激活，而是自动提交用了弹窗首帧的旧闭包（`downloadMode` 仍是默认 `hls`），把 mp4 直链按 m3u8 去解析并报错，界面上表现为「点了没反应」，进程启动后的第一次必定踩中。详见文末「修复记录」。脚本的重试逻辑保留作为兜底。
- ~~弹窗已打开时不会二次自动提交~~ 同上，是同一处旧闭包导致：提交走了错误分支后弹窗停在原地，后续深链看起来只刷新表单。修复后已复测通过。
- **清理只删 `UPGRADETEST*` 前缀**：测试任务名带时间戳（如 `UPGRADETEST-004659`），清理时只移除该前缀的历史记录、任务文件和下载文件，不动用户已有记录。
- `-Tag latest` 可能解析到 `ffmpeg-*` 这类非版本 tag，正式升级请显式传 `-Tag`。

### 修复记录：自动提交读到了旧闭包（2026-12-06）

现象：进程刚启动后的**第一次**从扩展点下载毫无反应（无弹窗、无任务、无历史），第二次起正常；软件未运行时点链接（冷启动）会弹出预填的「新建下载」但不自动开始。

根因：`NewDownloadModal` 里自动提交的 `setTimeout(() => handleSubmit(), 700)` 捕获的是本次渲染的 `handleSubmit`，而深链打开弹窗的那一帧 `downloadMode` 还是组件默认值 `hls`（真正切到 `direct` 的 `setDownloadMode` 在同一个 commit 里才执行）。于是自动提交按 HLS 去 `inspectHlsTracks` 一个 mp4 地址，报 `链接内容不是有效的 M3U8 播放列表`，弹窗留在原地。第二次点击时状态里已是 `direct`，所以正常——这就是"第一次没反应、第二次可以"的来源。

修法：用 ref 持有最新一次渲染的 `handleSubmit`，定时器里调 `submitRef.current()`；顺带把延时 600 ms → 700 ms。

验证（run `47545677689`，产物 6,738,432 字节）：

| 场景 | 修复前 | 修复后 |
| --- | --- | --- |
| 软件未运行，点链接冷启动 | 弹窗预填、不自动开始 | 直接建任务，Completed 788,493 字节 |
| 重启软件后第一条链接 | 6/6 失败 | 3/3 成功 |
| 运行中连续点击 | 6/6 成功 | 成功 |
| 开关关闭 | 只弹窗不下载 | 只弹窗不下载（未变） |
| HLS 主播放列表（多轨） | 弹「选择下载轨道」等人工确认 | 同上（上游既有行为，自动提交刻意停在这一步） |
