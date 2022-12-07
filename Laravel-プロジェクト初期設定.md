## .env の作成
- アプリケーション名の変更
- DB情報の追記（デフォルトを MySQL の設定としています）
- ログをログをコンテナログから確認
- session の時間変更変更
    
.env.example をコピーして .env とファイル名をを変更する

.env の内容を下記に変更する

```diff
- APP_NAME=laravel 
+ APP_NAME=アプリケーション名
  
- LOG_CHANNEL=stack
+ LOG_CHANNEL=stderr
+ LOG_STDERR_FORMATTER=Monolog\Formatter\JsonFormatter
    
- DB_DATABASE=laravel
- DB_USERNAME=root
- DB_PASSWORD=AP
+ DB_DATABASE=laravel_local
+ DB_USERNAME=phper
+ DB_PASSWORD=secret
    
- SESSION_LIFETIME=120
+ SESSION_LIFETIME=10080
```
    
## config/app.php のタイムゾーン＆言語設定
   
```diff
return [
    // アプリケーションデフォルトのタイムゾーンを設定できます。
    // PHPの日付および日時関数を使用する際にこの設定を参照します。
-     'timezone' => 'UTC',
+     'timezone' => 'Asia/Tokyo',

    // 翻訳サービスプロバイダーが使用するデフォルトのロケールを設定します。
-     'locale' => 'en',
+     'locale' => 'ja',
    
    // フォールバックロケールは、指定したロケールが使用できない場合に使用するロケールを決定します。
-     'fallback_locale' => 'en',
+     'fallback_locale' => 'ja',
    
    // FakerPHPライブラリがデータを生成する際に使用されます。
-     'faker_locale' => 'en_US',
+     'faker_locale' => 'ja_JP',
],
```
    
## config/database.php のデータベースの文字コード、照合順序の設定（デフォルトを MySQL の設定としています）
    
```diff
return [
    'connections' => [
        'mysql' => [
	// 省略
-             'charset' => 'utf8mb4',
-             'collation' => 'utf8mb4_unicode_ci',
+             'charset' => 'utf8mb4',
+             'collation' => 'utf8mb4_ja_0900_as_cs_ks',
	// 省略
        ],
    ],
];
```

## 日本語翻訳ファイルの取得

```zsh
# docker コンテナ内に入る
make app

curl --create-dirs -sSo lang/ja.json https://raw.githubusercontent.com/Laravel-Lang/lang/main/locales/ja/ja.json
curl --create-dirs -sSo lang/ja/auth.php https://raw.githubusercontent.com/Laravel-Lang/lang/main/locales/ja/auth.php
curl --create-dirs -sSo lang/ja/pagination.php https://raw.githubusercontent.com/Laravel-Lang/lang/main/locales/ja/pagination.php
curl --create-dirs -sSo lang/ja/passwords.php https://raw.githubusercontent.com/Laravel-Lang/lang/main/locales/ja/passwords.php
curl --create-dirs -sSo lang/ja/validation.php https://raw.githubusercontent.com/Laravel-Lang/lang/main/locales/ja/validation.php
```

## composer.json 基本情報

```zsh
{
    "name": "your-vendor-name/your-project-name",
    "type": "project",
    "description": "プロジェクトの説明",
    "license": "proprietary",
}
```

- name: プロジェクト名
- description: プロジェクトの説明
- license: 社内のプライベートな開発であれば `proprietary` と明示


### composer.json のPHPのバージョン指定

```zsh
{
    "require": {
        "php": "^8.1",
        ...
    },
    ...
}
```





