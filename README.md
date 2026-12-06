# DAYLOG v173 — 全体模様設定リリース

- 「塗り模様を省略」設定を分析設定から全体設定へ移動。
- オン時はタイムライン、カレンダー、日別の内訳・時間帯分布、記録履歴、分析グラフなど、ラベル色を使う表示の塗り模様を省略。色・固有の形状記号・折れ線の線種は維持。
- オフ時は従来のラベル別ドット・斜線・縦横線・格子などを復元。
- 初期値はオン。v172以前の `daylog.analysis.v1` に保存された `patternlessFills` は、初回起動時に `data.settings.patternlessDisplay` へ移行。既存の明示的なオン／オフは引き継ぐ。
- 以後の設定は一般設定とJSONバックアップに含まれ、端末間のデータ移行でも維持。分析設定から重複した設定項目は削除。
- データ形式v6、`daylog.data.v3`、`daylog.analysis.v1` は維持（分析設定キーには分析条件のみ保存）。
- PWA cache: `daylog-global-pattern-display-all-views-v173`。v172 cacheを既知の旧キャッシュとして追加。
- HTML単体版とPWA `DAYLOG/index.html` はバイト単位で一致。
