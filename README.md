# 桜シミュレーション / Hanabira 360

[🌸 GitHub Pages で遊ぶ / Play on GitHub Pages](https://sejiseji.github.io/sakura-simulation/?v=swipe-r3)

満開の桜を一周しながら、舞う花びらを8枚集めるPyxelのミニゲームです。ゲーム画面を左右にスワイプ（PCではドラッグ）します。時間制限はありません。右上を押すとやり直せます。

Swipe or drag horizontally to walk around the cherry tree and collect eight petals. There is no time limit. Tap the top-right counter to reset.

- **撮影**: Blenderで1°刻みの360方向を撮影。1枚128×128、足元の基準点は固定。Blenderの書き出し処理でPyxel標準16色に合わせ、背景の透過を保持。
- **ゲーム**: Pyxelで角度に合った画像を切り替え。ゲーム画面全体も標準16色。ブラウザ版はWebAssemblyで動作。
- **ソース / Source**: [編集用ZIP](./Hanabira360-Standard-Pyxel-Pages.zip) を展開し、[最新のスワイプ差分](./Hanabira360-Swipe-Only-R3-overlay.zip) を重ねます。Blender再生成用の素材とスクリプト、Pyxelのゲームコード、公開用のWeb一式、日英README、検査コードを同梱。展開後の README.md に再現手順と同梱ライブラリのライセンスを記載しています。
