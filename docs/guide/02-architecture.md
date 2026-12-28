# 02. 構成 — Philosopher_2

```mermaid
graph TD
    MAIN["philo/srcs/main.c<br/>main → ph_argument_check"] --> DINING["philo/srcs/ph_dining.c<br/>ph_dining: スレッド生成と join"]
    DINING --> INITD["ph_init_dining.c<br/>テーブル・フォーク・mutex 初期化"]
    DINING --> INITP["ph_init_philos.c<br/>哲学者ごとの状態と mutex 初期化"]
    INITD --> ROUTINE["ph_philo_routine.c<br/>哲学者スレッド × N"]
    INITD --> MONITOR["ph_monitor_routine.c<br/>監視スレッド × 1"]
    ROUTINE --> TAKE["ph_take_forks.c / ph_release_forks.c"]
    ROUTINE --> EAT["ph_philo_act_eat.c<br/>ph_isdead で自己の期限も確認"]
    ROUTINE --> PRINT["ph_print_action.c / utils/ph_safe_print.c<br/>出力 mutex で直列化"]
    MONITOR --> STATE["utils/ph_get_philo_state.c<br/>状態を mutex 経由で読む"]
    MONITOR --> TSTAT["utils/ph_get_table_status.c<br/>終了フラグの読み書き"]
    ROUTINE --> TIME["utils/ph_get_now_time.c / ph_ms_sleep.c<br/>ph_act_usleep.c"]
    DINING --> FREE["utils/ph_free_resources.c<br/>mutex destroy と解放"]
    HDR["philo/inc/<br/>ph_dining.h / ph_action.h / ph_mutex.h<br/>ph_status.h / ph_utils.h"] -.-> DINING
```

## 構成要素とファイルの役割

| 領域 | ファイル | 役割 |
|---|---|---|
| 起動 | `philo/srcs/main.c`, `ph_argument_check.c` | 引数検証後、`t_dining_data` を作って `ph_dining` へ |
| 統括 | `philo/srcs/ph_dining.c` の `ph_dining` | 開始時刻 mutex をロックしたまま哲学者スレッド群と監視スレッドを `pthread_create` し、解錠で一斉開始、最後に join |
| 初期化 | `ph_init_dining.c` | フォーク配列・開始時刻・テーブル状態・出力の各 mutex を `pthread_mutex_init`。失敗時は初期化済み分を destroy して戻る |
| 初期化 | `ph_init_philos.c` | 哲学者ごとの状態・食事回数 mutex、左右フォークへの参照を設定 |
| 哲学者 | `ph_philo_routine.c` | 取る→食べる→寝る→考えるのループ。`ph_isexit` で終了判定 |
| 哲学者 | `ph_take_forks.c`, `ph_release_forks.c`, `ph_philo_act_eat.c` | フォーク 2 本の取得・解放、食事中の待機と食事回数の加算（mutex 内） |
| 監視 | `ph_monitor_routine.c` | 100μs 間隔で全員の状態を読み、死亡者がいれば終了処理、全員完食なら正常終了（`ph_is_finish_dining`） |
| 判定 | `ph_isdead.c`, `utils/ph_is_full.c`, `utils/ph_isexit.c` | 死亡判定、完食判定、テーブル終了フラグの参照 |
| 出力 | `ph_print_action.c`, `utils/ph_safe_print.c` | タイムスタンプ付き状態出力。出力 mutex で行の混ざりを防ぎ、終了後は出力しない |
| 時刻 | `utils/ph_get_now_time.c`, `ph_ms_sleep.c`, `ph_act_usleep.c`, `ph_wait_start.c` | 現在時刻 ms、精密スリープ、開始ゲートでの待機 |
| 後始末 | `utils/ph_free_resources.c` | mutex の destroy とメモリ解放 |
