# Hanasaka / 花びらの小径

[🌸 GitHub Pages で遊ぶ / Play on GitHub Pages](https://sejiseji.github.io/Hanasaka/)

ページを開くとPyxelのゲームが始まります。タップで灰をまいて花を咲かせ、散った花びらで得点します。満開になったあとも、タップで花吹雪を楽しめます。左右にスワイプ（PCではドラッグ）して見回すか、右下の `AUTO` で自動回転。右上の `RESET` でやり直せます。

Open the page to start. Tap to scatter ash and grow blossoms. Falling petals earn points, and tapping after full bloom brings another petal shower. Swipe or drag to look around, or use `AUTO` in the lower right. `RESET` in the upper right starts over.

- **撮影**: Blenderで1°刻みの360方向を撮影。1枚128×128、足元の基準点は固定。書き出し時にPyxel標準16色へ合わせ、背景の透過を保持。
- **ゲーム**: Pyxelで角度に合った画像を描画。ゲーム画面全体も標準16色。ブラウザ版はWebAssemblyで動作。
- **ソース / Source**: [基本ファイル / base archive](./Hanabira360-Standard-Pyxel-Pages.zip) と各差分を [Pagesワークフロー / Pages workflow](./.github/workflows/pages.yml) に記載の順序で適用します。依存ライブラリのライセンスは基本ファイルに同梱しています。
