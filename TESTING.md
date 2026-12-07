# 验证

自动化测试固定使用虚构文本与合成图片；源码隐私、私有预设隔离和打包清单由 `scripts/package_release.py --check` 与 `tests/test_package_release.py` 强制检查。

```sh
python3 scripts/package_release.py --check
python3 -W error::ResourceWarning -m unittest discover -s tests -v
cd web && pnpm install --frozen-lockfile && pnpm build && pnpm test && pnpm test:browser
```

- 浏览器测试：`CAPTURE_BROWSER_CHANNEL=chrome` 用本机 Chrome，默认用 Playwright Chromium。
- 原生预览（不注册热键/不读真实任务）：`CodexCapture --preview-input`、`--preview-loading`、`--preview-recovery`、`--preview-capture`。
- 本机固定签名互验：

```sh
CODEX_CAPTURE_TEST_SIGNING_STATE="$HOME/.local/share/codex-capture/signing" \
  python3 -W error::ResourceWarning -m unittest discover -s tests -p 'test_native_signing.py' -v
```

## 真实账户验收

1. 用真实截图和明确描述从 `code-capture submit` 或 Option+S 发起测试（写权限用自动清理临时文件，结束后归档测试 chat）。
2. 只读核对同一 job ID 的 `state.json`（`classifierModel`、`nativeProjectId`、`inputTypes`、两轮状态、`followupAttempts`），并在桌面 chat 核对原文原图、项目归属与事件数量；不可用 fixture 截图或深链调用成功替代。
3. 桌面重启后的屏幕录制/AX 权限与系统截屏交互须在授权后人工验证。
