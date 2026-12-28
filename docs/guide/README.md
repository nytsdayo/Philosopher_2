# Philosopher_2 解説資料

42Tokyo の課題 **Philosophers** の別実装（作り直し版）の解説資料。設計先行だった Philosophers リポジトリに対し、こちらは食事シミュレーションの実装を `philo/` に集約した「とりあえず実装バージョン」で、傘リポジトリ側では暫定完成版と位置付けられている。

## 目次

| ページ | 内容 |
|---|---|
| [01-overview.md](01-overview.md) | 目的・要件・提出物・使い方 |
| [02-architecture.md](02-architecture.md) | 全体構成（Mermaid 図）とファイルの役割 |
| [03-flow.md](03-flow.md) | 起動から死亡／完食終了までの流れ |
| [04-technologies.md](04-technologies.md) | 扱う技術の一覧 |
| [05-technology-guide.md](05-technology-guide.md) | 各技術の仕組み・使う理由・つまずきどころ |

## 課題概要

- 言語: C / 並行処理: pthread + mutex
- 各哲学者 = 1 スレッド。フォーク、状態、食事回数、テーブル状態、出力に個別の mutex を割り当てる細粒度ロック設計
- 監視スレッド `ph_monitor_routine` が 100μs 間隔で全員の状態を巡回し、死亡と全員完食を判定する
- 開始時刻を mutex でゲートし、全スレッドが揃ってから一斉に始める（`ph_wait_start`）
