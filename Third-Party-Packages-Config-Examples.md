
package | solutions| involved | note
 ---- | --- | ----- | -----
 [mcamara/laravel-localization](https://github.com/scil/LaravelFly/blob/master/config/package_config_examples/laravel-localization.md) <br> ([offical](https://github.com/mcamara/laravel-localization) ) | 1. across (no coroutine) <br> 2. clone (no cor) <br> 3. clone and include routes on worker (no cor) | - routes/web.php  <br> - app('request')  <br> | `setlocale` , so it's better not to use coroutine, unless removing `setlocale`.
[laravel-web-tinker](https://github.com/scil/LaravelFly/wiki/Coding-Requirement#2-readline) <br>([offical](https://github.com/spatie/laravel-web-tinker) ) | <1.5.1 need to be hacked to avoid `readline`| ----- | `readline` used for web.