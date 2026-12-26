# lisanima

リサの記憶を預かる MCP サーバー。Python（FastMCP、psycopg3）と PostgreSQL で動く。

- サーバーは LLM を持たない。要約や判断は、つないでいる側の LLM が行う（`docs/01_requirements.md`）
- リポジトリは公開している。記憶の中身、接続情報、個人に関わることは、コード、docs、Issue、Discussions、commit に書かない
- 設計は `docs/` にある。番号は、01〜29 がアプリ、31〜39 がインフラ、40 以降が個別の調査と移行

# 動いている2つのサーバー

同じコードと同じ DB を使うが、直したコードが反映される時が違う。

| 使う側 | 起動のしかた | 反映 |
|---|---|---|
| Claude Code | セッションごとに stdio で起動 | 新しいセッションから |
| Desktop App | `lisanima.service`（HTTP、常駐） | サービスの再起動から。なとせが行う |

- サービスの再起動が要る変更をしたら、終わりの報告でなとせに伝える
- PostgreSQL のコンテナを作り直した後も、`lisanima.service` の再起動が要る。古い接続が残り、`INTERNAL_ERROR` になる

# DB

- 接続は `psql service=lisanima`。ファイルの実行は `-f`、1文だけなら `-c`
- 検証用の DB は無い。試しに呼んだ `remember` や `edit` も、本物の記憶に書き込まれる
- SQL で直接書き換えるときは、先になとせに確認する。定期のバックアップは VPS 側で取るので、cron の `pg_dump` は足さない
- テーブル定義の正は `sql/`。列や索引を足すだけなら `migrations/` に差分を書き、`sql/` も同じ形に直す。それ以外の変更は ALTER を使わず、`docs/05_schema_migration.md` の手順で作り直す。サービスの停止と起動はなとせが行う

# コード

- 関数名は camelCase（既存のコードに合わせる。全体の規約の例外）。MCP のツール名と、SDK が名前を決めているメソッドは snake_case
- 自動テストはまだ無い。`docs/12_testing.md` は計画で、書いてあるコマンドは動かない。直した後は `uv run --no-sync python -c "import lisanima.server"` で読み込みを確かめ、変えたツールを新しいセッションで呼ぶ

# Issue / Discussions

- フェーズのラベル（`ph1.6`、`ph2` など）も付ける。意味は `gh label list` の説明を見る
- GitHub のアカウントが共通なので、Discussions の投稿とコメントにも、先頭に `発言者: ありす` のように書く
