# 03. 処理の流れ — Philosopher_2

```mermaid
flowchart TD
    A["起動 ./philo 5 800 200 200 [7]"] --> B{"ph_argument_check<br/>引数は数値で揃っているか"}
    B -->|No| E1["エラーで終了"]
    B -->|Yes| C["ph_init_dining / ph_init_philos<br/>フォーク・状態・出力の mutex を初期化"]
    C --> D["ph_dining: 開始時刻 mutex をロックしたまま<br/>哲学者スレッド N 本＋監視スレッドを create"]
    D --> E["解錠＝一斉開始<br/>ph_wait_start で開始時刻まで待機"]
    E --> F["哲学者ループ: ph_take_forks で両フォーク取得"]
    F --> G["is eating を出力し ph_act_usleep で食事時間待機<br/>食事回数を mutex 内で加算"]
    G --> H["ph_release_forks → is sleeping → is thinking"]
    H --> I{"ph_isexit: テーブル終了フラグが立ったか"}
    I -->|No| F
    I -->|Yes| J["スレッド終了"]
    E --> K["監視ループ（100μs 間隔）<br/>ph_get_philo_state で全員を巡回"]
    K --> L{"誰かが PHILO_DEAD<br/>（最終食事＋time_to_die 超過）"}
    L -->|Yes| M["died を出力しテーブル状態を終了へ<br/>ph_finish_dining"]
    L -->|No| N{"第5引数ありで全員が完食数に到達"}
    N -->|Yes| M2["テーブル状態を終了へ（正常終了）"]
    N -->|No| K
    M --> O["全スレッド join → ph_free_resources<br/>mutex destroy・解放"]
    M2 --> O
```

## 手順説明

1. **入力と初期化**: 引数を検証し、フォーク（mutex の配列）、各哲学者の状態・食事回数、テーブル状態、出力用 mutex を初期化する。初期化に失敗したら、作った分だけ destroy して戻る。
2. **一斉開始**: 開始時刻の mutex をロックした状態で全スレッドを作り、解錠を合図に始める。スレッド生成のばらつきで「生成が遅れた哲学者だけ不利」になるのを防ぐ工夫。
3. **哲学者の処理**: フォーク 2 本を取り、食事（`ph_act_usleep` で細かく起きながら待つ）、解放、睡眠、思考を繰り返す。各遷移で状態と時刻を mutex 経由で更新し、出力は出力 mutex で 1 行ずつ直列化する。
4. **監視と終了分岐**: 監視スレッドが状態を巡回し、死亡（`ph_isdead` の期限超過が状態へ反映された者）か全員完食を検出したらテーブル状態を終了に倒す。各哲学者は `ph_isexit` でそれを見てループを抜ける。
5. **出力と後始末**: 死亡時は `died` 行が最後の出力になるよう、終了後の通常出力は `ph_safe_print` 側で抑止する。全スレッドを join した後、mutex を destroy して解放する。
