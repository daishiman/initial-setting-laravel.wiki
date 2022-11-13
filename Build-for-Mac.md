## A. Create Laravel Project
Laravel プロジェクトを新規に構築のとき

https://github.com/daishiman/initial-setting-laravel/tree/feature/%E5%88%9D%E6%9C%9F%E3%82%AF%E3%83%AD%E3%83%BC%E3%83%B3%E7%94%A8%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81

```zsh:
$ git clone git@github.com:daishiman/initial-setting-laravel.git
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