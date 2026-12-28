# Philosopher_2
とりあえず実装バージョン。

## 課題について（追記）

42Tokyo の Philosophers 課題の別実装（作り直し版）。設計先行だった Philosophers リポジトリに対し、こちらは実装を `philo/` に集約している。

### 構成

- `philo/srcs/` — 本体（初期化、哲学者ルーチン、監視ルーチン、フォーク取得・解放、状態出力など）
- `philo/inc/` — ヘッダ（`ph_dining.h`, `ph_action.h`, `ph_mutex.h` など）
- `philo/Makefile` — `philo` をビルドする（`test` ターゲットあり）
- `test_args.sh` — 引数パターンのテストスクリプト

### 使い方

```sh
cd philo && make
./philo <number_of_philosophers> <time_to_die> <time_to_eat> <time_to_sleep> [number_of_times_each_philosopher_must_eat]
```

### 解説

食事する哲学者の問題をスレッドと mutex で解く。各哲学者をスレッド化し、両隣のフォークを mutex で管理する。監視スレッドが死亡判定と全員の食事完了判定を行い、状態変化の出力が競合しないよう制御する。

## 解説資料

- [解説資料（docs/guide）](docs/guide/README.md)
