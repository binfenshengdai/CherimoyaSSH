# Ctrl+V 粘贴实现方案

> **实施结果**：方案 A1 实测失败（WebView2 中 Ctrl+V 不派发 paste 事件，粘贴无任何内容），
> 已按方案 B 落地：安装 `@tauri-apps/plugin-clipboard-manager`，keydown 拦截 Ctrl+V →
> `readText()` → 多行用 `ask()` 确认 → `terminal.paste()`。
> 改动文件：`TerminalPane.vue`、`lib.rs`、`capabilities/default.json`、`Cargo.toml`、`package.json`。

## 背景

`TerminalPane.vue` 已用 `attachCustomKeyEventHandler` 实现 Ctrl+C（有选中→复制，无选中→发 `\x03`）。
现补 Ctrl+V。项目未安装任何剪贴板插件（`package.json` / `Cargo.toml` 均无），
`capabilities/default.json` 也没有剪贴板权限。

## 关键结论

**xterm 自带粘贴链路，正常情况下不需要写代码。** 焦点在 xterm 隐藏 textarea 上时，
webview 会自行派发 `paste` 事件 → xterm 触发 `onPaste` → 内容作为**单个字符串**走 `onData`
→ 现有的 `send(currentConnectionId, data)` 直接发出。Ctrl+V 的 keydown 在现有处理器里
落到 `return true`（非 `c` 键），不会被拦截。

所以方案 A = 只加「多行粘贴确认」，其余什么都不做。

## 方案 A（推荐，零依赖）

### A1 先验证通路

`npm run tauri dev` → 终端里按 Ctrl+V 粘一段文本。
Windows WebView2 会派发 paste 事件，预期直接可用。

### A2 多行粘贴确认（终端客户端的标准做法）

多行粘贴 = 一次性把若干命令打进 shell 自动执行，误操作代价高，需二次确认。
xterm 的 `paste` 事件在 `attachCustomKeyEventHandler` 之前触发，所以拦截点在 `onPaste`，
用 `terminal.paste()` 回灌确认过的内容：

```ts
// initTerminal() 内，onData 之后
terminal.onPaste((text) => {
  if (!text.includes("\n")) return;            // 单行：xterm 已自行发往 onData，无需处理
  const lines = text.replace(/\r\n|\r/g, "\n").split("\n").filter((l) => l.length > 0).length;
  const ok = window.confirm(`粘贴 ${lines} 行内容？这将直接执行。`);
  if (!ok) return;
  // onPaste 返回后 xterm 还会发一次原始内容，需抑制——见 A3
});
```

`onPaste` 不能阻止 xterm 后续的 `onData`，因此确认框要改成异步 + 标志位，或直接走 A3。
**注意**：Artifact/webview 环境里 `confirm` 可能无效，但 Tauri 桌面 webview 原生 `window.confirm`
可用；若实测不行，改用 `@tauri-apps/plugin-dialog`（已安装）的 `ask()`。

### A3 若要可靠地拦下粘贴（仍零新依赖）

在 keydown 阶段接管，自己读剪贴板：

```ts
t.attachCustomKeyEventHandler((e) => {
  if (e.type !== "keydown") return true;
  if (e.ctrlKey && !e.shiftKey && e.key === "c") { /* 现有复制逻辑 */ }
  if (e.ctrlKey && !e.shiftKey && e.key === "v") {
    e.preventDefault();
    void pasteFromClipboard(t);   // 见方案 B 的 pasteFromClipboard
    return false;
  }
  return true;
});
```

## 方案 B：显式读剪贴板（需要新插件）

只在 A1 实测失败（webview 不派发 paste）、或需要支持右键粘贴/菜单粘贴时才做。

1. `npm i @tauri-apps/plugin-clipboard-manager`
2. `src-tauri/Cargo.toml` 加 `tauri-plugin-clipboard-manager = "2"`
3. `src-tauri/lib.rs` 加 `.plugin(tauri_plugin_clipboard_manager::init())`
4. `capabilities/default.json` 的 `permissions` 加 `"clipboard-manager:allow-read-text"`
5. 前端：

```ts
import { readText } from "@tauri-apps/plugin-clipboard-manager";

async function pasteFromClipboard(t: Terminal) {
  let text = "";
  try {
    text = await readText();
  } catch {
    return;                       // 剪贴板不可读/非文本，静默忽略
  }
  if (!text) return;
  if (text.includes("\n") && !(await ask(`粘贴 ${...} 行内容？`))) return;
  t.paste(text);                  // 走 xterm 粘贴路径（含 bracketed paste）
}
```

`t.paste()` 而非 `send()`：保留 xterm 的换行归一化与 bracketed paste 语义（vim 等程序靠它区分粘贴与手打）。

## 关于 bracketed paste

xterm 默认 `windowsPty`/bracketed-paste 关闭。开启后粘贴的 `\r` 不会被 shell 当回车执行，
多行粘贴更安全。若要开：`new Terminal({ allowProposedApi: true })` +
`terminal.paste()` 路径依赖服务端声明 `?2004h`，xterm 自动处理，无需额外代码。

## 建议

先跑 A1。能粘贴 → 只做多行确认（A2/A3）。不能粘贴 → 上方案 B。
Ctrl+C 的复制走的是 `navigator.clipboard.writeText`，若 A1 中发现写入也被 webview 拦，
一并换成 clipboard-manager 的 `writeText`（需 `clipboard-manager:allow-write-text` 权限）。
