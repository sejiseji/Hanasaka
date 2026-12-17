# 桜シミュレーション / Hanabira 360

[🌸 GitHub Pages で遊ぶ / Play on GitHub Pages](https://sejiseji.github.io/sakura-simulation/)

満開の桜を一周しながら、舞う花びらを8枚集めるPyxelのミニゲームです。左右ボタンを長押しするか、矢印キーで移動します。時間制限はありません。

Walk around the cherry tree and collect eight petals. Hold the on-screen direction buttons or use the arrow keys. There is no time limit.

- **撮影**: Blenderで1°刻みの360方向を撮影。1枚128×128、足元の基準点は固定。Blenderの書き出し処理でPyxel標準16色に合わせ、背景の透過を保持。
- **ゲーム**: Pyxelで角度に合った画像を切り替え。ゲーム画面全体も標準16色。ブラウザ版はWebAssemblyで動作。
- **ソース / Source**: [編集用ZIPをダウンロード](./Hanabira360-Standard-Pyxel-Pages.zip)。Blender再生成用の素材とスクリプト、Pyxelのゲームコード、公開用のWeb一式、日英README、検査コードを同梱しています。展開後の README.md に再現手順と同梱ライブラリのライセンスを記載しています。
