# AGENTS.md

分割キーボード LalaPadmini 向けの ZMK ファームウェア設定である。左右どちらも Seeed XIAO nRF52840 (`seeeduino_xiao_ble`) を使用しており、右手側には Cirque トラックパッドが搭載されており、ZMK Studio に対応しているのも右手側である。

## コマンド

### ビルド

Docker を使ってローカルでビルドする。CI の完了を待つと時間がかかるため、ローカルビルドをデフォルトとする。ホストには `west` がインストールされておらず、CI と同じイメージ内で実行する。west のワークスペース (ZMK、Zephyr、モジュール) は Docker ボリューム `zmk-lalapadmini` に保持され、`.uf2` ファイルは `~/.cache/zmk-lalapadmini` に書き出される。

コマンドはリポジトリのルートから実行する。

```bash
# 初回、または config/west.yml 変更後
docker run --rm -v zmk-lalapadmini:/zmk -v "$PWD/config:/zmk/config:ro" -w /zmk \
  zmkfirmware/zmk-build-arm:stable \
  sh -c '[ -d .west ] || west init -l config; west update --fetch-opt=--filter=tree:0'

# 1 つのターゲットをビルド
docker run --rm -v zmk-lalapadmini:/zmk -v "$PWD/config:/zmk/config:ro" -v "$PWD:/repo:ro" \
  -v "$HOME/.cache/zmk-lalapadmini:/out" -w /zmk zmkfirmware/zmk-build-arm:stable \
  sh -c 'west zephyr-export >/dev/null &&
    west build -s zmk/app -d build/right -b seeeduino_xiao_ble -S studio-rpc-usb-uart -- \
      -DZMK_CONFIG=/zmk/config -DSHIELD="lalapadmini_right rgbled_adapter" -DZMK_EXTRA_MODULES=/repo &&
    cp build/right/zephyr/zmk.uf2 /out/right.uf2'
```

上のコマンドは右手側をビルドするものである。他のターゲットをビルドする場合は、ビルドディレクトリと出力名 (`right`)、`SHIELD` の値、`-S` オプションを以下のように置き換える。ターゲットは `build.yaml` と同じである。

| 出力名 | `SHIELD` | `-S` |
| --- | --- | --- |
| `right` | `lalapadmini_right rgbled_adapter` | `-S studio-rpc-usb-uart` |
| `left` | `lalapadmini_left rgbled_adapter` | なし |
| `settings_reset` | `settings_reset` | なし |

### CI

GitHub Actions でも `master` への push ごとにビルドが実行され (`.github/workflows/build.yml`)、`.uf2` ファイルが `firmware` アーティファクトとしてアップロードされる。結果を確認するには `gh run list -R 708u/zmk-config-LalaPadmini` を使用する。

### 書き込み

片方ずつ書き込む。

1. ユーザーにどちら側を接続するか確認し、USB で接続してリセットボタンを 2 回押してもらう
2. `/Volumes/XIAO-SENSE` がマウントされるまで待つ (中に `INFO_UF2.TXT` がある)
3. 該当する側の `.uf2` をコピーする: `cp ~/.cache/zmk-lalapadmini/right.uf2 /Volumes/XIAO-SENSE/`
4. ボリュームがアンマウントされたら書き込みが完了し、再起動している
5. もう片方でも同じ手順を繰り返す

## ルール

1. **`config/west.yml` と `.github/workflows/build.yml` で ZMK のバージョンを一致させる** — ワークフローの ref が CI のビルド環境を決め、`west.yml` が ZMK のソースを決める。バージョンを変更するときは、ローカルビルドにもそのバージョンのワークフローが使うビルドイメージを使用する
2. **`config/west.yml` の `zmk-rgbled-widget` は使用中の ZMK バージョンに対応したタグに固定する (ZMK `v0.3.0` なら `v0.3`)** — `main` ブランチは ZMK の `main` に追従しているため、リリースされた ZMK では `zmk/split/central.h: No such file or directory` でビルドが失敗する
3. **`.uf2` をコピーする前に、どちら側がブートローダーに入っているか確認する** — 左右でファイルが異なるため、誤ったファイルを書き込んだ場合は書き直して復旧する必要がある

## 注意点

- **`gh` が upstream リポジトリを参照する**: このリポジトリには `upstream` リモート (ShiniNet) が設定されており、`-R` なしで `gh` を実行すると upstream リポジトリの実行履歴が表示される。必ず `-R 708u/zmk-config-LalaPadmini` を指定する
- **`cp -X` が失敗する**: このマシンの `cp` は GNU coreutils であり、macOS 専用の `-X` オプションを受け付けない。オプションなしで `cp` を使用する
- **バージョン更新は upstream から取り込まれる**: このリポジトリは ShiniNet/zmk-config-LalaPadmini のフォークである。依存関係の変更後にビルドが失敗するようになった場合は、自分で修正を書く前に `git log master..upstream/master` で修正がないか確認する
- **keymap-editor が `master` に直接コミットする**: キーマップは keymap-editor でも編集されており、コミットが `master` に push される。`config/lalapadmini.keymap` を編集する前に `git pull` を実行する
