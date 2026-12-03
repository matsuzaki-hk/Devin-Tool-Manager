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

## 2026-12-03 REA 7.0.0 更新記録
- REA 6.7.0 → 7.0.0 更新完了 (tools=274, probe verified)。世代=7.0.0-20261203033333
- REA 7.x は Node.js >=22.23.4/24.22.1/26.12.1+ を要求。システム Node を v24.14.0 → v24.23.0 へ zip 配布+昇格コピーで更新 (MSI は停滞・中断したため)
- 中断 MSI が RemoveExistingProducts で nodejs ディレクトリを消去するインシデントあり → zip から再配置で復旧。MSI 登録は不整合のため将来の MSI 更新時は要クリーンインストール
- 残置: node.exe.old-*/npm.old-* (node.exe.old は実行中プロセスが使用中、Devin 再起動後に削除可)
- 環境メモ: git-bash で `#!/usr/bin/env bash` シバンのスクリプト (npm 等) が実行不可 (#!/bin/bash なら動作)。cmd/PowerShell からの npm は正常
