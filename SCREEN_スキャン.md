# スキャン画面画面設計書

## レイアウト
### 通常画面
<div align="center"><img src="https://github.com/taikis/MiNERVA/wiki/img/screen-scan.drawio.png" alt="画面遷移図" width="300px"></div>

### ダイアログ
<div align="center"><img src="https://github.com/taikis/MiNERVA/wiki/img/screen-scan-dialog.drawio.png" alt="画面遷移図" width="300px"></div>

## 使用する部品

| 識別ID | ラベル     | 画面部品の種類 | 説明                                                       |
| ------ | ---------- | -------------- | ---------------------------------------------------------- |
| ①      | カメラ映像 | video          | カメラ映像が入る。映像はJSで取得                           |
| ②      | 分類選択   | label          | 場所名を大まかにまとめた分類名をドロップダウンで選択できる |
| ③      | 場所名選択 | label          | 場所名をドロップダウンで選択できる                         |
| ④      | 戻るボタン | botton         | ホーム画面に戻る                                           |
| ⑤      | ダイアログ | popup          | スキャン成功、失敗等を記述する                             |

## 使用方法

1. カメラでQRコードを読み取り
1. ダイアログに沿って登録を行う

## 処理

1. カメラ映像を取得し、画面に映す
1. カメラフレームを取得し、jsQRで解析
1. 取得できしだいダイアログを表示
1. QRコードの内容をサーバーに送信