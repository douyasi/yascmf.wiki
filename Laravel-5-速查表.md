###`Composer` 相关

安装 [`Composer`](https://getcomposer.org/) 方法请参阅官方相关文档，也可参阅其[中文社区网](http://www.phpcomposer.com/) ，这里不赘述。

* 初始化安装(解决和下载依赖)：
```bash
composer install
```

* 更新依赖：
```bash
composer update
```

* 更新某个特定的库：
```
composer update foo/bar  
```

* 更新自动加载：
```bash
composer dump-autoload
```

* 申明依赖：
```bash
composer require monolog/monolog
composer require vendor/package:2.* 
```

* `composer` 自身更新：
```bash
composer self-update
```

* 更多 `composer` 命令请参阅 `Composer` 官方或中文社区文档。

###`Artisan` 相关

* 列出 `Artisan` 所有支持的命令：
```bash
php artisan list
```

* 生成 `Laravel` 应用密钥：
```bash
php artisan key:generate
```

* 修改 `Laravel 5` 应用命名空间：

>    在安装 Laravel 后，你可以「命名」你的应用程序。默认情况下，`app` 的目录是在 `App` 的命名空间 下，通过 `Composer` 使用 `PSR-4` 自动载入规范 自动加载。不过，你可以轻松地通过 `Artisan` 命令 `app:name` 来修改命名空间，以配合你的应用程序名称。
```bash
php artisan app:name Douyasi
```

* 配置缓存：

>    为了让你的的应用程序提升一些速度，你可以使用 `Artisan` 命令 `config:cache` 将所有的配置文件缓存到单一文件。通过命令会将所有的配置选项合并成一个文件，让框架能够快速加载。
```bash
php artisan config:cache
```

* 维护模式：

>   当你的应用程序处于维护模式时，所有的路由都会指向一个自定的视图。当你要更新或维护网站时，「关闭」整个网站是很简单的。维护模式会检查包含在应用程序的默认中间件堆栈。如果应用程序处于维护模式，`HttpException` 会抛出 `503` 的状态码。
启用维护模式，只需要执行 `Artisan` 命令 `down`：
```bash
php artisan down
```
关闭维护模式，请使用 `Artisan` 命令 `up`：
```bash
php artisan up
```
维护模式响应的默认模板放在 `resources/views/errors/503.blade.php` 。 

* 获取特定 `Artisan` 命令帮助：

>    每个命令都包含一个显示并描述这个命令能够接受哪些参数和选项的「帮助画面」。要浏览帮助画面，只需要在命令名称前面加上 help 即可，如要获取 `migrate` 命令帮助：
```bash
php artisan help migrate
```

* 生成控制器：
```bash
php artisan make:controller BlogController --plain
```

* 生成请求( `Request` ):
```bash
php artisan make:request ArticleRequest
```

* 生成服务提供者( `ServiceProvider` )
```bash
php artisan make:porovider ViewComposerServiceProvider
```

* 发布第三方配置
```bash
php artisan vendor:publish
```

* 建立中间件
```bash
php artisan make:middleware AdministrateMiddleware
```

* 更多 `Artisan` 命令请参阅 `Laravel` 官方或中文社区相关文档。

