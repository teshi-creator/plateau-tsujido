# 辻堂エリア PLATEAU LOD2（テクスチャ付き）タイル

国土交通省 Project PLATEAU 藤沢市（2025年度）の3D Tiles（建築物 LOD2・テクスチャ付き）から、
辻堂周辺エリア分だけを切り出したサブセットです（葉タイル31個、約78MB）。

## GitHub Pages で公開する手順
1. GitHubで新規リポジトリ `plateau-tsujido` を作成（Public）
2. このフォルダの中身（tileset.json / data/ フォルダ / index.html）をリポジトリ直下にアップロード
3. Settings → Pages → Branch: main / (root) を選んで保存
4. 数分後に https://teshi-creator.github.io/plateau-tsujido/ で表示できます
   （index.html が Cesium ビューアとしてそのまま動きます）

## 中身
- tileset.json … 切り出し済みタイルセット定義
- data/*.b3dm … 建物タイル（屋根形状＋航空写真テクスチャ、属性つき）
- index.html … CesiumJS ビューア（地理院タイル背景）

出典：国土交通省 Project PLATEAU 藤沢市 3D都市モデル（2025年度）を加工して作成（CC BY 4.0）
