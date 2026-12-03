# PROJECT_CONTEXT.md — Devin-Tool-Manager

## 現在の目的
復旧完了 (v0.5.1)。次: コミット push・リリース作成・plantuml レシピ等の細部再設定

## 確定済みの事実
- 原因: DTM ルートが `%LOCALAPPDATA%\Programs\Devin Next\DevinToolManager` (Devin 自身のインストール内) にあり、12/2 の Inno updater 更新で全消去された
- 新ルート: `%LOCALAPPDATA%\Programs\DevinToolManager` (Devin 管理外)
- 修正済みコミット対象: paths.rs / main.rs (default_devin_exe 絶対パス化+dirs依存) / extension.js (新パス優先+旧パスfallback) / setup.iss / 版0.5.1 — ビルド・テスト・fmt 全グリーン、未コミット
- 新ルートへ dtm.exe 0.5.1 配備済み、`dtm init` で自己登録済み (DTM自己管理: 登録)
- mcp_config.json: serena/windows-mcp/flaui-mcp/rea を元コマンドへ復元済み (`.pre-dtm-restore-*.bak` あり)。serena=`C:\Users\avalo\.local\bin\serena.exe`、windows-mcp=`Sbroenne.WindowsMcp`、flaui-mcp=`C:\work\FlaUI-MCP\FlaUI.Mcp.exe`、rea=`node C:\work\rea\scripts\rea.mjs mcp`
- 4件 register-mcp 済み: serena id `c90e89a2f52edee9c80a32255d6ba0f0` (旧とは異なる)、windows-mcp `6634701dce2ce25ef26617acac2eee4c`、flaui-mcp `8e9f6fc69ee73ea7737d5082ca08e9d4`、rea `a02a4a18077a10e5bf35db93b5733915` (後3件は旧と同一)
- 全件 provider 未設定 — 次にレシピ再設定が必要

## 次の作業 (この順)
1. レシピ再設定: serena=package-manager uv-tool serena-agent、windows-mcp=github sbroenne/mcp-windows `windows-mcp-server*win-x64.zip`、flaui-mcp=github shanselman/FlaUI-MCP `FlaUI-MCP-win-x64*self*.zip`、rea=npm-registry (/tmp/rea-recipe.json または会話内のレシピJSON: rea-agents/tar-gz/rootPattern=package/entrypoint=scripts/rea.mjs/installCommands=npm install --omit=dev --no-audit --no-fund/verify node {entrypoint} --version)
2. `manage` ×4 (serena/windows-mcp/flaui-mcp/rea) — mcpkey は決定論的で旧と同じ値が再生されるはず
3. 残りツール再登録: rtk (add-cli fixed-path, github rtk-ai/rtk exact rtk-x86_64-pc-windows-msvc.zip)、excel-mcp-forFILES (github matsuzaki-hk/excel-mcp-japanese-support `ExcelMcp-MCP-Server*ja.*windows.zip` entrypoint mcp-excel.exe root C:\work\ExcelMcp-MCP-Server)、plantuml (git-build junqing258/plantuml-mcp)、pdf-reader/memory/context7/mcp-playwright/mobile-mcp/excel-mcp-forVBA/semble は package-manager 委譲 (登録のみ、レシピは npm/uv パッケージ名は会話履歴のレジストリダンプ参照)
4. 起動/probe 検証、拡張 0.5.1 インストール
5. AGENTS.md 更新・コミット push・v0.5.1 リリース (build.ps1 + zip手動梱包、運用ルール: 大きな変更完了時はリリース作成)

## 旧レジストリ情報の所在
会話履歴 (2026-10-21 分) に全インストールのレジストリダンプあり。消失 state の復元は不可、再登録で再構築する方針。
