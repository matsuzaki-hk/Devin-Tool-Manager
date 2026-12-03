# PROJECT_CONTEXT.md — Devin-Tool-Manager

## 現在の状態 (2026-12-03 復旧完了・Devin再起動後の動作確認済み)
Devin 1.141.2 更新で消去された DTM の復旧 + ルート移設 v0.5.1 完了。
コミット 6287500 push済み、リリース v0.5.1 作成済み (3資産)。

## 確定事実
- 新ルート: `%LOCALAPPDATA%\Programs\DevinToolManager` (Devin 管理外)
- 拡張 0.5.1 インストール済み — **Devin 再起動後に有効化される** (旧0.5.0が読込中のため)
- mcp_config.json 復元済み、管理化: windows-mcp/flaui-mcp/rea/excel-mcp-forFILES (probe-mcp 全件成功: tools=18/12/209/64)
- serena は uv-tool 委譲のため管理化不可 (正しい挙動、直接起動で動作)
- 登録済み: dtm自己/serena/windows-mcp/flaui-mcp/rea/excel-mcp両方/pdf-reader/plantuml/semble/context7/mcp-playwright/memory/mobile-mcp/xlcom/rtk

## 残作業 (優先度低)
- plantuml の git-build レシピ再設定 (登録のみ済み、直接起動で動作中)
- rea/npm の世代シード未作成 (現行は原本 `C:\work
ea` 直接起動で動作、次回 prepare 時に世代化)
- 旧パスのアンインストール登録残骸 (表示上のみ)
- MariaDB_Official_MCP/github-mcp-server はリモートMCPで登録対象外

## 規約
大きな修正完了時は GitHub リリース作成 (AGENTS.md 参照)
