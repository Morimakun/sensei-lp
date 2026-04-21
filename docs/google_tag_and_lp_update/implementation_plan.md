# さくらVPSへの修正版デプロイ計画

ユーザーから指摘された「Googleタグが検出されない」問題を解決するため、ローカルで修正済みのファイルをさくらVPS（49.212.212.200）の本番環境へデプロイします。

## ユーザーレビューが必要な事項

> [!IMPORTANT]
> - 本番環境の `/var/www/html/kadou-compass/` ディレクトリ内のファイルを上書きします。
> - デプロイ後、再度Googleタグの検出テストを実行いただく必要があります。

## 変更内容

### さくらVPSへのデプロイ

#### [MODIFY] [index.html](file:///C:/Users/maris/.gemini/antigravity/scratch/sensei_lp/index.html) -> `/var/www/html/kadou-compass/index.html`
- Googleタグ設置済みのローカルファイルをサーバへ転送します。

#### [MODIFY] [manual.html](file:///C:/Users/maris/.gemini/antigravity/scratch/sensei_lp/manual.html) -> `/var/www/html/kadou-compass/manual.html`
- Googleタグ設置済みのローカルファイルをサーバへ転送します。

#### [MODIFY] [style.css](file:///C:/Users/maris/.gemini/antigravity/scratch/sensei_lp/style.css) -> `/var/www/html/kadou-compass/style.css`
- 最新のスタイル定義をサーバへ転送します。

## デプロイ手順
1. 新しいデプロイ用スクリプト `deploy_kadou_compass.py` を作成し、正しいパス（`sensei_lp` -> `/var/www/html/kadou-compass`）を設定します。
2. スクリプトを実行し、ファイルを `/tmp` 経由で `sudo mv` し、所有権を `www-data` に設定します。
3. Nginxの再起動（reload）を行い、反映を確認します。

## 検証計画

### 自動テスト
- `check_server_v2.py` を再度実行し、サーバ上の `index.html` および `manual.html` にタグが含まれていることを文字入力ベースで確認します。

### 手動確認
- ブラウザツールを使用し、実際のURL（`http://49.212.212.200/kadou-compass/`）でソースコードにタグが含まれていることを最終確認します。
