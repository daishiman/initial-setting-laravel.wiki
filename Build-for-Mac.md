## A. Create Laravel Project
Laravel プロジェクトを新規に構築のとき

### Laravel v9.11 がインストール済みのリポジトリをクローンする時

```zsh:
$ git clone　-b git@github.com:daishiman/initial-setting-laravel.git
$ cd docker-laravel
$ make create-project
```

### Laravel がインストールされていないリポジトリをクローンする時

```zsh:
$ git clone git@github.com:daishiman/initial-setting-laravel.git feature/初期クローン用ブランチ
$ cd docker-laravel
$ make create-project
```


[http://localhost/](http://localhost/)


## B. Clone and Install
Laravel がすでにインストールされているとき

```zsh:
$ git clone git@github.com:daishiman/initial-setting-laravel.git
$ cd docker-laravel

# Git clone your Laravel project to the docker-laravel/backend directory
$ git clone git@github.com:laravel/laravel.git docker-laravel/backend

$ make init
```

[http://localhost/](http://localhost/)