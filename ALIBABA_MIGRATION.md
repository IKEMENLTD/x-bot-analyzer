# Render → Alibaba Cloud（apps.ikemen.ltd）移行メモ

正本の手順は `IKEMENLTD/render-migration` の HANDOVER.md。ここはこのリポジトリ固有の事情だけ。

## いまの状態（2026-12-17）

- Render の `x-bot-analyzer`（無料・oregon）は **直近7日の外からのアクセスが0件**、`/health` も応答しなかった。
- 画面（`script.js`）の呼び先は **Fly.io（`https://x-bot-analyzer.fly.dev`）** で、こちらは稼働中。
  Fly.io 版の `/health` は `nitter_scraper` を返し、**この main とは別のコード**が動いている。
- つまり Render 版は使われていない複製。箱へ移すのは「Render を無くす」ためで、Fly.io 版には触らない。

## 足した物

| 物 | 中身 |
|---|---|
| `ikemen-app.toml` | name=`x-bot-analyzer`・memory=`768m`・health=`/`・health_timeout=180 |
| `.github/workflows/ci.yml` | 雛形から写し、試験の段を `py_compile` に変えた（試験が無いため） |
| `.gitattributes` | `* text=auto eol=lf` |
| `Dockerfile` | **既存のまま**（Fly.io 用に元からある。8080・BuildKit 構文なし） |

- 具合の道を `/health` にしない理由：`scraper.is_ready()` が呼ばれるたびに Chrome を起こす（しかも headless 指定なし）。
  `/` は固定の JSON を返すだけで外を呼ばない。
- 既存の Dockerfile は root で動く（Chrome の `--no-sandbox` 前提）。非 root 化は Chrome の動作確認と一緒にやる。

## 環境変数（名前だけ）

| 名前 | 箱に入れるか |
|---|---|
| `GEMINI_API_KEY` | 入れる（Render から写す） |
| `CHROME_BIN` / `CHROMEDRIVER_PATH` / `PYTHON_VERSION` | **入れない**。Render の Python 実行環境用。像の中では Chrome は既定の場所にある |
| `CLAUDE_API_KEY` | コードは読むが Render には無い（Gemini だけで動いている） |

## 切り替え・切り戻し

- 時間が来たら勝手に動く処理：**無い**（二重実行の心配なし）。DB も使わない。
- `onrender.com` の直書き：`config.sample.js` の例だけ（動作には関係なし）。
- 並行稼働してよい。箱で `/analyze` を1回試してから Render を止める。
- 切り戻しは Render を再開するだけ（設定は残っている）。

## 注意（移行とは別件）

このリポジトリに `loki-secrets-dump-1769807813` という枝がある（2026-01-31・手動実行で環境変数と GITHUB_TOKEN を表示する workflow）。
同じ枝が IKEMENLTD の約20リポジトリにある。**この PR では触っていない。** 扱いは別途判断。
