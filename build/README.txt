# Microsoft365 File Manager（Python版）

## 概要
大学授業などで扱うWord・Excel・PowerPointファイルを整理・管理するために作成したアプリです。  
PythonでGUIを構築し、ユーザーが保存先を自由に設定できるようにしています。

## 主な機能
- Officeファイル（.docx / .xlsx / .pptx）の一括管理
- ファイルの検索・起動
- ドラッグ＆ドロップ登録
- 新規Word/Excel/PPT作成
- 保存先をユーザーが選択可能（config.txtに保存）

## 実行ファイル
- `dist/MS365Manager.exe` をダブルクリックで起動
- 初回起動時に保存フォルダを選択します（`config.txt`に記録）

## ソースコード実行
```bash
git clone https://github.com/yourname/Microsoft365Manager.git
cd Microsoft365Manager/src
pip install -r ../requirements.txt
python MS365Manager.py

上記のコードを、コマンドプロンプトまたはターミナルで実行してください。

##セットアップ
pip install -r requirements.txt