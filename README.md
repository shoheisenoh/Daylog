# DAYLOG v176 — 周期タスクの達成状態を明示

- 周期タスクにも毎日タスクと同じく、状態チップと行のアクセントを追加。
- ストックが1回以上（既存の周期成功ラインを維持）なら「✓ 達成中」、0回なら「未達成」と表示。
- 閉じた周期タスクの行にも状態を表示し、詳細を開かなくても判別可能。
- 詳細を開いた場合も同じ状態を表示し、従来のストック・残り時間・連続記録・操作ボタンは維持。
- 毎日タスクと周期タスクの未達成は別々に表示し、周期タスクを毎日のチェック未完了件数へ混在させない。
- データ形式v6、ストック期限計算、周期達成判定、JSONバックアップ形式は変更なし。
- ライト／ダーク用の暖色／緑系表示を使用。
- PWA cache: `daylog-cycle-task-achievement-state-v176`; v175 is added to the exact legacy cache allowlist.
- Standalone HTML and PWA `DAYLOG/index.html` are byte-identical.
