# 週間お掃除スケジュール

- **スラグ**: 61-cleaning-schedule-weekly
- **カテゴリ**: B:lifestyle / バケット: practical
- **スコア**: F10 N6 V9 FUN5 R1 = 8.5

## 機能要旨
週間掃除タスクテンプレ（リビング/キッチン/バス/トイレ等・編集可）を曜日ごとに割当て、担当者と完了チェックを管理する。完遂率をプログレスバーで可視化し、「履歴へ保存」で週次サマリを localStorage に蓄積。

## 使い方
1. 既定 7 タスク（曜日別）が初期表示される
2. 「タスク追加」フォームでカスタムタスクを追加（場所/曜日/担当者）
3. チェックを入れると波紋アニメーションが発生し、完遂率と進捗バーが更新
4. 週末に「履歴へ保存」を押すと完遂率がスタンプされチェックがリセットされる

## localStorage キー
- `cleaning-schedule-weekly:tasks`
- `cleaning-schedule-weekly:weekLogs`

## ビジュアル要件
- 配色: sky-900 / cyan-300（清潔感のあるブルートーン）
- 背景: 斜めグラデーション（sky-900 → cyan-300）
- アニメ: チェック時の波紋（ripple）+ pop スケール

## a11y
- 全 input/button に `aria-label`
- 曜日グリッドは `aria-live="polite"`
- キーボード Tab で順次フォーカス・スペースでチェック切替

## 外部依存
- Tailwind CDN のみ

## 起動方法
`index.html` をブラウザで開く（オフライン動作可・サーバ不要）
