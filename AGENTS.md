# AGENTS.md

仅支持 Windows 的 Electron 应用（无打包器、无前端框架），用于下载 HLS/M3U8 流并将 TS 分片合并为 MP4。界面文案和代码注释均为中文——保持中文。

## 命令

- `npm install`
- `npm run dev` — 以 `--data-dir=./.appdata` 启动 Electron（项目内数据目录，已 gitignore）
- `npm start` — 正常启动（数据在 `%AppData%/M3u8Down`）
- `npm run dist` — 在 `dist/` 生成 NSIS + x64 便携版；`npm run dist:dir` 只构建 `win-unpacked`（更快）
- `npm run icon` — 由根目录 `图标.png` 重新生成 `build/icon.ico`
- `npm run release` — `scripts/release.js`：按 `package.json` 版本创建/更新 GitHub Release 并上传 `dist/*.exe`
- **没有**测试、lint、类型检查或 CI。用 `npm run dev` 手动验证。

## 架构

- `main.js`（主进程）：窗口、所有 IPC 处理、自动合并调度。`preload.js` 暴露 `window.api`（`contextIsolation: true`、`nodeIntegration: false`）。渲染层是普通 HTML/CSS/JS，通过 `loadFile` 加载（无 dev server）。
- `src/downloadManager.js` — M3U8 解析（master playlist 选最高带宽）、并发下载分片、AES-128/192/256-CBC 解密、断点续传、TS 校验。单任务状态存 `<workDir>/task.json`；任务索引存 `settings.json`。
- `src/merger.js` — FFmpeg 查找、TS 校验、合并与预览。`src/store.js` — `userData` 下的 `settings.json`。`src/protocols.js` — 本地播放用 `seg://` 协议。
- `build.files` 只打包 `main.js`、`preload.js`、`src/**`、`renderer/**`、`package.json`。`scripts/` 和 `make-icon.js` 仅开发用。

## 容易踩的坑

- **FFmpeg 内置路径依赖 `@ffmpeg-installer/ffmpeg`（不是 `ffmpeg-static`）。** 三处必须保持一致：`package.json` 依赖 `@ffmpeg-installer/ffmpeg`；`build.asarUnpack` / `extraResources` 指向 `node_modules/@ffmpeg-installer/**` 与 `node_modules/@ffmpeg-installer/win32-x64/ffmpeg.exe`（打包到 `resources/bin/ffmpeg.exe`）；`merger.js#_findFfmpeg()` 用 `require('@ffmpeg-installer/ffmpeg').path`。查找顺序：打包后的 `resources/bin/ffmpeg.exe` → installer 的 `path` → 相对兜底 → PATH 上的 `ffmpeg`；任何包含 `app.asar` 的路径都不可执行，必须跳过。
- **合并进度**由 `-progress pipe:1`（`out_time_us`）除以 `_probeSegDurations` 得到的总时长驱动（用批量 `ffmpeg -i` 读取头部信息）。不要重新引入解析 stderr 中 `Opening '...ts'` 的做法：该行只在 `-loglevel debug` 输出，这正是进度曾从 0 直接跳到 100 的原因。
- **最终合并会重新编码**（`libx264`，做 PTS/fps/音频归一化）以避免 HLS 分片边界的音画不同步。预览播放用 `-c copy` 提速。不要"优化"最终合并为 copy。
- 不打包 `ffprobe`。`_probeFps` 和 `_probeSegDurations` 靠解析 `ffmpeg -i` 的 stderr 实现。
- `--data-dir=<path>` 会覆盖 `userData`；`npm run dev` 依赖此参数。
- `.gitignore` 忽略 `dist/`、`node_modules/`、`.appdata/`、`_smoke.js`、`*.log`。

## 发布 / git

- 分支 `main`，远程 `soultt/M3u8Down`。提交信息用中文，前缀 `feat:`/`fix:`/`docs:`/`chore:`。
- 发布流程：`npm version patch --no-git-tag-version` → 提交 → 推送 → `npm run dist` → `npm run release`（创建 tag `v<version>`）。另存在一个遗留 tag `1.0.0`（无 `v`）。
- `scripts/release.js` 刻意用 `curl` 而非 Node `fetch`：本环境会拦截 TLS（`fetch` 报 `UNABLE_TO_VERIFY_LEAF_SIGNATURE`），且 PowerShell 会把中文 JSON 变成 `?`。保留"UTF-8 文件 + `curl --data-binary`"的方式（Windows 上加 `--ssl-no-revoke`）。重复运行是幂等的；除非传 `--notes`，否则保留已有 Release 正文。
