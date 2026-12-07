# 本地开发交付

- 验证：`python3 scripts/package_release.py --check`、`python3 -W error::ResourceWarning -m unittest discover -s tests -v`、`cd web && pnpm build && pnpm test && pnpm test:browser`；macOS 原生改动另编译并跑 `--self-test`。
- 改动 Option+S、截图浮层、菜单栏等原生助手后，按 `~/.local/state/codex-capture/installation.json` 的 `installMode` 从仓库根目录重跑 `./install.sh --editable` 或 `./install.sh`（`cached`）。
- 交付前核对 `~/.local/state/codex-capture/hotkey-status.json` 的 `state == "ready"` 且 `hotkeyRegistered == true`；未验证真实界面或安装受阻时明确说明。
