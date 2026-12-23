# irodori ロール

日本語の音声合成モデル Irodori-TTS を CPU だけで動かす [irodori-cpu](https://github.com/nyosegawa/irodori-cpu) の `serve` をデプロイするロール。

## 概要

`irodori-cpu serve` を Docker Compose で起動し、Traefik 経由で `irodori.internal.kagiyama.net`（`irodori_traefik_host`）に公開する。API は OpenAI 互換の `POST /v1/audio/speech` で、iPhone のショートカット（「URL の内容を取得」→「サウンドを再生」）から呼ぶことを想定している。
site.yml のタグは `irodori`。CD（`.github/workflows/deploy.yml` の `ALLOWED_ROLES`）の対象であり、`ansible/roles/irodori/` の変更が main にマージされると自動デプロイされる。
Vault は使わない。API キーと voice file は Git に入れず、サーバへ手で置く（「事前準備」）。置いていないとデプロイの最初で止まる。

## コンテナ構成

| コンテナ名 | イメージ | 内部ポート | 役割 |
| --- | --- | --- | --- |
| `irodori-cpu` | `irodori-cpu`（VM 上でビルド） | 8080（`irodori_port`） | 音声合成 API。Traefik 配下で公開 |

公式のコンテナイメージが無いため、`files/Dockerfile` で VM 上でソースからビルドする。irodori-cpu の版は `defaults/main.yml` の `irodori_version` と `irodori_commit` で固定し、clone した commit がタグの指す先と違えばビルドを止める。ベースイメージは上流の CI と同じ Ubuntu 22.04 をダイジェストまで固定している（glibc 2.34 以上が要るため Alpine は使えない）。
ネットワークは Traefik 公開用（`traefik_network_name`／外部ネットワーク）のみ。
ログインユーザーの uid/gid で動かし、`cap_drop: ALL` ＋ `no-new-privileges` ＋ ルートファイルシステム読み取り専用（`/tmp` のみ tmpfs）で起動する。

## 配置ファイル

| 配置先 | 生成元 | パーミッション |
| --- | --- | --- |
| `/opt/irodori/build/Dockerfile` | `files/Dockerfile` | 0644 |
| `/opt/irodori/docker-compose.yml` | `templates/docker-compose.yml.j2` | 0600 |
| `/opt/irodori/models/` | （モデルのキャッシュ。初回起動時に取得） | 0755 |
| `/opt/irodori/voices/` | **手で置く** voice file（コンテナには読み取り専用） | 0755 |
| `/opt/irodori/secrets/api-key` | **手で置く** API キー | 0600（ディレクトリは 0700） |

`/opt/irodori`（`irodori_install_dir`）はログインユーザー所有で setup ロールが作成済みであることが前提。

## 主要変数

| 変数 | 説明 |
| --- | --- |
| `irodori_version` / `irodori_commit` | ビルドする irodori-cpu の版とその commit。**必ず 2 つを揃えて変える** |
| `irodori_model` | 読み込むモデル。既定は速い MF 版 |
| `irodori_voices` | 起動時に登録する声の一覧（`name` がリクエストの `voice`、`file` が `irodori_voices_dir` 内のファイル名） |
| `irodori_api_key_file` / `irodori_voices_dir` | 手で置くファイルの場所 |
| `irodori_cpus` / `irodori_threads` / `irodori_mem_limit` | リソース上限。Immich と CPU を分け合うため上限を付けている。`irodori_threads` は `irodori_cpus` に揃える |

値は `defaults/main.yml` を参照。

## 事前準備（初回のみ、サーバ上で手で行う）

**main へマージする前に済ませること**（このロールの追加は `group_vars` の変更を含むので、マージで全ロールの CD が走り、ファイルが無いと irodori の段で失敗する）。

1. `/opt/irodori` を作る。setup ロールの担当だが、setup は CD の対象外で、マージ前の main にはまだこの行が無いので、初回は手で作る（あとで `make setup` を流しても同じ状態に収まる）。

   ```bash
   sudo install -d -o "$USER" -g "$USER" -m 0755 /opt/irodori
   ```
2. API キーを作って置く。キーは空白を含まない印字可能 ASCII で 1 行（`openssl rand -hex 32` の出力など）。

   ```bash
   install -d -m 0700 /opt/irodori/secrets
   (umask 077; openssl rand -hex 32 > /opt/irodori/secrets/api-key)
   ```

   キーはパスワードマネージャにも控える。iPhone のショートカットに同じ値を入れる。
3. voice file を置く。`irodori_voices` の `file`（既定は `hiroki.voice.gguf`）と同じ名前にする。

   ```bash
   install -d -m 0755 /opt/irodori/voices
   # 開発機から: scp hiroki.voice.gguf internal.kagiyama.net:/opt/irodori/voices/
   ```

voice file は `irodori-cpu voice 録音.wav 名前.voice.gguf` で作る（作り方は irodori-cpu の README）。

## デプロイ

| 実行場所 | コマンド |
| --- | --- |
| サーバ上 | `make irodori` |
| 開発機 | `make deploy-irodori` |

Vault パスワードも sudo パスワードも不要。
初回はイメージのビルドがあり、起動後にモデル（約 1.7 GB）を Hugging Face から取得するため、応答するまで時間がかかる（healthcheck の `start_period` は 10 分）。取得の進み具合は `docker logs -f irodori-cpu` で見る。
`irodori_version` を変えるとイメージのタグが変わり、無いタグなのでビルドし直す。版を変えずに `files/Dockerfile` だけを変えたときも、配置タスクの差分を見てビルドし直す。古いイメージは残るので、気になれば `docker image prune` で消す。

## 使い方

```bash
printf 'Authorization: Bearer %s\n' "$(cat /opt/irodori/secrets/api-key)" \
  | curl --fail-with-body -sS -H @- https://irodori.internal.kagiyama.net/v1/audio/speech \
      -H 'Content-Type: application/json' \
      -d '{"input":"おはようございます。","voice":"hiroki"}' -o hello.mp3
```

`response_format` の既定は `mp3`。ほかの形式とリクエストのオプションは irodori-cpu の `docs/serve.md` を参照。

### iPhone のショートカット

1. 「URL の内容を取得」: URL に `https://irodori.internal.kagiyama.net/v1/audio/speech`、方法は `POST`。ヘッダーに `Authorization` = `Bearer <API キー>` と `Content-Type` = `application/json`。本文は JSON で `input`（読ませる文）と `voice` = `hiroki`
2. 「サウンドを再生」: 1 の結果（mp3）を渡す

`irodori.internal.kagiyama.net` は CoreDNS だけが答える内部名なので、iPhone がこのサーバの CoreDNS で名前を引ける状態（LAN 内か、Tailscale の DNS 設定で CoreDNS へ向いている状態）でないと届かない。

### 速さの計測

サーバ上で、WAVE で受け取って音声の長さと所要時間を比べる（WAVE は 48 kHz・16 ビット・モノラル）。

```bash
printf 'Authorization: Bearer %s\n' "$(cat /opt/irodori/secrets/api-key)" \
  | curl --fail-with-body -sS -H @- https://irodori.internal.kagiyama.net/v1/audio/speech \
      -H 'Content-Type: application/json' -w 'total=%{time_total}s\n' \
      -d '{"input":"今日はいい天気ですね。午後から少し風が強くなるそうです。","voice":"hiroki","response_format":"wav"}' \
      -o /tmp/irodori-bench.wav
echo "audio=$(( ($(stat -c %s /tmp/irodori-bench.wav) - 44) / 96000 ))s"
```

mp3 は最初の文ができたところから返るので、`-w '%{time_starttransfer}'` で最初の音声が届くまでの時間も見られる。合成中の CPU は `docker stats irodori-cpu` で見る。Immich の機械学習が動いている時間帯と、そうでない時間帯の両方で測ること。

## 運用上の注意

- **API キーは `/health` にも要る**（`--api-key-file` を付けると全リクエストが `Authorization: Bearer` を求める）。healthcheck はキーをコマンドの引数に出さないよう、ヘッダーを標準入力から `curl -H @-` に渡している
- **キーと voice file が無いと止める**。無いまま起動すると `serve` が終了して再起動を繰り返すため、タスクの最初で存在（キーは 0600 も）を確かめて止める。キーを替えたらコンテナを再起動する（`docker restart irodori-cpu`）。キーはファイルとしてマウントしているだけなので、ファイルを替えても配置タスクは差分を出さない
- **コンテナはログインユーザーの uid/gid で動かす**。0600 の API キーを読むため（`cap_drop: ALL` の root は他ユーザーの 0600 を読めない）。モデルのキャッシュもログインユーザー所有になる
- **スレッド数は明示している**（`irodori_threads`）。irodori-cpu はコンテナの CPU 上限に合わせて減らすとされているが、検証環境では `cpus` を絞っても物理コア数で動いたため、`irodori_cpus` と同じ値を渡している
- **合成は 1 件ずつ順番に行う**。同時に複数の端末から呼ぶと後のリクエストは待つ
- **イメージは VM 上でビルドする**ので、レジストリからは pull しない（起動タスクは `pull: never`）。ベースイメージだけはビルドが取得する
- **監視（`observability_alert_containers`）には入れていない**。個人の読み上げ用で止まっても影響が小さく、初回のモデル取得中は再起動を繰り返しうるため。必要になったら追加する
- **バックアップ対象外**（[backup ロール README](../backup/README.md) の対象外表）。モデルは再取得でき、voice file と API キーは手元に元がある
- Irodori-TTS には倫理上の制限がある。本人の同意なく声をまねることは禁じられている

## 関連ドキュメント

- [ansible/README.md](../../README.md) — ロール構成
- [README.md](../../../README.md) — システム全体構成とデプロイ手順
- [traefik ロール](../traefik/README.md) — リバースプロキシと TLS 終端
- [coredns ロール](../coredns/README.md) — 内部 DNS レコード
