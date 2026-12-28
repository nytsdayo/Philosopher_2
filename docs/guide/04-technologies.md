# 04. 技術一覧 — Philosopher_2

| 技術 | 使われ方 |
|---|---|
| pthread | 哲学者スレッド N 本＋監視スレッド 1 本（`ph_dining.c` の `pthread_create` / join） |
| mutex（細粒度ロック） | フォーク、哲学者ごとの状態・食事回数、テーブル状態、開始時刻、出力、と対象ごとに分けて保持（`ph_mutex.h`） |
| 監視スレッド | 100μs ポーリングで全員の状態を読み、死亡・全員完食を判定（`ph_monitor_routine.c`） |
| デッドロック回避の前提設計 | 両フォークを取る処理を `ph_take_forks` に集約し、取得・解放の対称性を保つ |
| 開始ゲート | 開始時刻 mutex をロックしたままスレッドを生成し、解錠で一斉開始（`ph_wait_start.c`） |
| 精密スリープ | 目標時刻まで短い `usleep` で刻む `ph_act_usleep` / `ph_ms_sleep`。食事・睡眠中の死亡検知遅れを抑える |
| 状態機械 | 哲学者の状態を列挙型で持ち、読み書きは必ず mutex 経由の getter/setter 相当関数を通す（`ph_status.h`, `ph_get_philo_state.c`） |
| タイムスタンプ出力 | 開始時刻からの経過 ms を付け、出力 mutex で行単位に直列化（`ph_print_action.c`） |
