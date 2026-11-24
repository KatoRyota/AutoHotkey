# AGENTS.md

## プロジェクト概要と制約 (Constraints and Overview)

*   **目的:** Windows環境向けに設計された、AutoHotkey v2.0ベースのカスタマイズキーバインド/ツールランチャー集。
*   **対象環境:** Windows 10/11。
*   **使用言語/環境:** AutoHotkey v2.0。
*   **注意点:** このリポジトリの動作は、OSレベルのキーイベントとIME状態に強く依存するため、環境依存の動作確認が必須です。

## アーキテクチャとファイル境界 (Architecture and File Boundaries)

このプロジェクトは複数のモジュールファイルに分かれています。エージェントが機能を探す際は、それぞれのファイルの役割を理解することが重要です。

*   **メインエントリーポイント:** `KeyBindings.ahk`
    *   スクリプトの実行開始点です。
*   **基本機能:** `CoreKeyBindings.ahk`
    *   CapsLockやSpaceキーの修飾キー設定、F13～F24の基本キー割り当てを扱います。
*   **カスタム機能:** `CustomKeyBindings.ahk`
    *   翻訳ツール起動、IME切替、高度なマウス操作など、ユーザーが定義するカスタムアクションを配置します。
*   **環境管理:** `Environment.ahk`
    *   マウスやポップアップウィンドウの状態といったグローバルな環境変数を管理します。
*   **IME制御:** `IME.ahk` / `IMEv2.ahk`
    *   IMEのオン/オフ、入力モード切り替えのロジックを担います。
*   **外部連携:** `Translation.ahk`
    *   Google翻訳、DeepL、Microsoft Translatorなどの外部翻訳ツールの起動を処理します。
*   **ユーティリティ:** `Mouse.ahk` / `Utility.ahk`
    *   マウス設定の取得/変更 (`Mouse.ahk`) や、一般的な補助関数を提供します。

## 実行と調査の指針 (Execution and Investigation Guide)

*   **実行方法:** スクリプトの起動には、メインファイルである `KeyBindings.ahk` をダブルクリックして実行してください。
*   **カスタマイズの優先順位:**
    1.  キーバインドの変更や追加は `CustomKeyBindings.ahk` で行います。
    2.  初期動作や環境の調整は `Environment.ahk` を確認します。
*   **真実の源泉 (Source of Truth):** AHKスクリプト本体のコードが、READMEなどのプロ―ゼドキュメントよりも優先されます。

## エージェントへの警告 (Agent Warnings)
（特段、言語やフレームワークの慣習から逸脱した特有の「落とし穴」は見当たりませんでした。実装は主にAHKスクリプトの制御フローに従います。）