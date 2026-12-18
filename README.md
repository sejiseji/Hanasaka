# 桜シミュレーション / Hanabira 360

[🌸 GitHub Pages で遊ぶ / Play on GitHub Pages](https://sejiseji.github.io/sakura-simulation/?v=coast-r4)

ページを開くとPyxelのゲームが始まります。左右にスワイプ（PCではドラッグ）して桜を見回し、光る花びらを8枚集めます。速く払うと指を離したあと少し回り、触り直すと止まります。右上を押すとやり直せます。時間制限はありません。

Open the page to start. Swipe or drag to walk around the cherry tree and collect eight petals. A quick flick coasts briefly; touch again to stop. Tap the top-right counter to reset. There is no time limit.

- **撮影**: Blenderで1°刻みの360方向を撮影。1枚128×128、足元の基準点は固定。書き出し時にPyxel標準16色へ合わせ、背景の透過を保持。
- **ゲーム**: Pyxelで角度に合った画像を描画。ゲーム画面全体も標準16色。ブラウザ版はWebAssemblyで動作。
- **ソース / Source**: [基本ファイル](./Hanabira360-Standard-Pyxel-Pages.zip) を展開し、[スワイプ差分](./Hanabira360-Swipe-Only-R3-overlay.zip)、[直接起動と慣性の差分](./Hanabira360-Autostart-Coast-R4-overlay.zip) の順で重ねます。再現手順と依存ライブラリのライセンスは展開後の README.md にあります。
