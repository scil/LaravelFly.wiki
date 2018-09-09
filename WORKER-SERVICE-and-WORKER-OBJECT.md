# WORKER SERVICE

This type of service is also called COROUTINE-FRIENDLY SERVICE, as LaravelFly uses coroutine in Mode Map.

A COROUTINE-FRIENDLY SERVICE that must satisfy folling conditions:

1. singleton. A singleton service is made by by Illuminate\Containe\Application::singleton() or Illuminate\Containe\Application::instance()

2. its vars will not change in any requests

3. if it has ref attibutes, like app['events'] has an attribubte `container`, the container must be also A COROUTINE-FRIENDLY SERVICE

If a singleton service does not satisfy the second condition, you can try refactor. 

There are two Traits `LaravelFly\Map\Util\Dict` and `LaravelFly\Map\Util\StaticDic` used by LaravelFly to make a service to be a COROUTINE-FRIENDLY SERVICE.  The first trait handles non-static vars, while the second static vars.

There two simple examples which make Laravel's official service  coroutine-friendly.

service| official | refactor
----|----|-----
app['event'] | [Illuminate\Events\Dispatcher](https://github.com/laravel/framework/blob/5.7/src/Illuminate/Events/Dispatcher.php) | [LaravelFly\Map\IlluminateBase\Dispatcher](https://github.com/scil/LaravelFly/blob/master/src/LaravelFly/Map/IlluminateBase/Dispatcher.php)
app['translator'] | [Illuminate\Translation\Translator](https://github.com/laravel/framework/blob/5.7/src/Illuminate/Translation/Translator.php)  | [LaravelFly\Map\Illuminate\Translation\Translator](https://github.com/scil/LaravelFly/blob/master/src/LaravelFly/Map/Illuminate/Translation/Translator.php)

 
# WORKER OBJECT

Any other objects can be COROUTINE-FRIENDLY if they work like a WORKER SERVICE.


