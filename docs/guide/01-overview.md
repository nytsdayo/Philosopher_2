# 01. 概要 — Philosopher_2

## 目的

食事する哲学者の問題を、実際に動くスレッド実装として完成させること。Philosophers リポジトリで設計だけ先行していた監視スレッド方式を、ここではコードとして実装している。

## 要件（この実装が満たすもの）

- 実行形式: `./philo <number_of_philosophers> <time_to_die> <time_to_eat> <time_to_sleep> [number_of_times_each_philosopher_must_eat]`
- 引数は数値であることを検証する（`ph_argument_check.c`、`ph_isnum` / `ph_atoi`）
- 哲学者は両隣のフォークを取れたときだけ食べ、食べ終わったら寝て、起きたら考える。各状態変化をタイムスタンプ（開始からの ms）付きで出力する
- 最後に食べてから `time_to_die` を超えた哲学者は死亡し（`ph_isdead`）、シミュレーションは終了する
- 第 5 引数がある場合、全員がその回数を食べ終えたら正常終了する（監視スレッドが完食数を数える）

## 提出物

- `philo/Makefile` — 実行ファイル `philo` をビルド（`test` ターゲットあり）
- `philo/srcs/` — 本体。初期化、哲学者ルーチン、監視ルーチン、フォーク操作、状態出力、`utils/` の小物群
- `philo/inc/` — `ph_dining.h`, `ph_action.h`, `ph_mutex.h`, `ph_status.h`, `ph_utils.h`
- `test_args.sh` — 引数パターンのテストスクリプト

## 使い方

```sh
cd philo && make
./philo 5 800 200 200          # 誰も死なない想定の例
./philo 4 310 200 100          # 死亡が出る想定の例
./philo 5 800 200 200 7        # 全員 7 回食べたら終了
```

出力は `<ms> <哲学者番号> <has taken a fork / is eating / is sleeping / is thinking / died>` の形式で流れる。
