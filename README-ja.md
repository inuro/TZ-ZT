# TZ-ZT

**これは Muse Charm 専用のスペース（Space）のリポジトリです。**

TZ-ZT は、タイムゾーン換算スペースです。上下2段に同じ瞬間を2つのタイムゾーンで表示し、スワイプで時刻と日付を動かします。スマホや PC のブラウザ向けではなく、Meta の Muse Charm の小さな正方形画面で使うために作られています。

[English README](README.md)

![Muse Charm上のTZ-ZT](photo.jpg)

## Web版

同じ `index.html` を、スマホ用Webアプリとしても公開しています：https://timezone.inuro.dev — スマホで開いてホーム画面に追加すると、アプリのように使えます。

## 再現方法

自分の Muse に「このリポジトリの通りに作って」と頼めば、このスペースを再現できます。

- 仕様の正本は [SPEC.md](SPEC.md)、実装は同梱の `index.html`（単一ファイル）です。Muse はまず SPEC.md を読み、両方に一致するようにスペース（Space）として作成してください。
- 対象は Muse Charm の画面です。通常の Web ページやスマホ向けに作り替えないでください。

## Charm での開き方

スペースは、会話の中に表示されたスペースのカードを Charm の画面でタップ（「Open」ボタン）すると全画面で開きます。声で「開いて」と頼むだけでは開きません。作った Muse に「スペースのカードを出して」と頼み、Charm 側でカードの Open をタップしてください。

## 実機検証

2026-12-06、Muse で作成し、Muse Charm 実機で表示と操作（スワイプ・慣性・タイムゾーン選択・長押しコピー）を確認済み（上の写真）。

## ライセンス

MIT — [LICENSE](LICENSE) を参照。

---

Unofficial project. Not affiliated with Meta. Muse Charm is a product of Meta.
