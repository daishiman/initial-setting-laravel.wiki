- [x]  .env と .env.example の修正
    - [x]  アプリケーション名の変更
    - [x]  DB情報の追記
    - [x]  ログをログをコンテナログから確認
    - [x]  session の時間変更変更
    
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
    
- [x]  config/app.php のタイムゾーン＆言語設定
    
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
    
- [x]  config/database.php の****データベースの文字コード、照合順序の設定****
    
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
    
- [x]  日本語翻訳ファイルの取得