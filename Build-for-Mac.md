## A. Create Laravel Project
Laravel プロジェクトを新規に構築のとき

```zsh:
$ git clone git@github.com:ucan-lab/docker-laravel.git
$ cd docker-laravel
$ make create-project
```

[http://localhost/](http://localhost/)


## B. Clone and Install
Laravel がすでにインストールされているとき

```zsh:
$ git clone git@github.com:ucan-lab/docker-laravel.git
$ cd docker-laravel

# Git clone your Laravel project to the docker-laravel/backend directory
$ git clone git@github.com:laravel/laravel.git docker-laravel/backend

$ make init
```

[http://localhost/](http://localhost/)