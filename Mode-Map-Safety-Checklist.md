# on Base Items

item   | Data Pollution  |  note | Memory Leak| note| config
------------ | ------------ | ------------- | ------------- | ------------- | ------------- 
Application   | √  |   | | | -
Kernel   | 🔧  |     | 🔧 | Kernel::pushMiddleware or prependMiddleware? No worry, because there's a check: ` if (array_search($middleware, $this->middleware) === false)` | LARAVELFLY_SERVICES['kernel'], config('laravelfly.BaseServices')[\Illuminate\Contracts\Http\Kernel::class]
ServiceProvider  | 🖏  | __'publishes', 'publishGroups'__ are used mainly in php artisan   | √ | props are associate arrays | 
events | √  |  Dict   | √| Dict | 
router | 🖏 | 🕅 | | | 
routes |  🔧 |  clone👀  | √ | props are associate arrays.|  LARAVELFLY_SERVICES['routes']
url(UrlGenerator) | 🖏  |  🕅; clone👀 [1],closure props 'sessionResolver','keyResolver', 'formatHostUsing','formatPathUsing' are not cloned but harmless. | √ | | 
redirect(Redirector) | 🖏 |  🕅 | | | 
Facade | √  |  Dict   | | | 
config | 🔧  |  Dict | 🔧 | Methods set/push/prepend. | LARAVELFLY_SERVICES['config']
PHP Config | 🖏  | should not changed in any requests | NA |  | 
 
#  on None-Base Items (allowing them to boot before any requests)

Objects here can boot on worker.If you boot some of them before any requests, this table is useful.

item   | Data Pollution  |  note | Memory Leak| note| config
------------ | ------------ | ------------- | ------------- | ------------- | ------------- 
auth  | 🖏| Dict, **customCreators** with same name should keep same | √ | | 
GateContract::class | √ | Dict| √ | afterCallbacks and beforeCallbacks can append |
cookie(CookieJar) | 🔧  |  Dict. | √ | |  LARAVELFLY_SERVICES['cookie']
Pagination | 🖏  |  **static props like currentPathResolver, ...** in Pagination\AbstractPaginator should keep same. | √ | | 
hash | 🔧 | clone | √ | |  
log | √  |  | √ | |  
view.finder | √  |  Dict   | √ | addNamespace offen called by loadViewsFrom of ServiceProviders such as PaginationServiceProvider.|  

***

- [1]: Props routes and request of url would update (registerUrlGenerator) and also routeGenerator when setRequest.


*** 

- 🔧: configurable
- 🖏: works well in most cases, except basic config different in different requests. for example, UrlGenerator::$formatHostUsing is a callback/closure and keep same in most projects.But if your project has different formatHostUsing, plus hack work is needed.
- 🔧🖏: configurable, and works well in most cases after configration.
- NA: not applicable
- 🕅: __macros__ with same name should keep same.In Mode Map, Laravel Macros are not supported to avoid data pollution, because in most situations macros are always same.

***

##  clone👀 and Stale Reference

`clone` creates new objects. Give an object X1, and another object Y holding a ref to X1, in a new request X1 is cloned to produce a new object X2, but object Y is still holding X1, not X2. So developers and users should pay some attention to this kind of relations.

The second problem is that by default `clone` does not clone props of type closure or object. 

The third problem is that clone maybe sometimes destroy the method `rebinding` in Laravel container.

Objects url and routes have ref in Laravel offical objects , but rarely have ref in your code. So `clone` is used. While other objects, such as event, are used widely in your code, so `clone` is not used, trait `Dict` is used.

clone👀 means LaravelFly has handled the Stale Reference problems in Laravel Official objects.


## Items that may eat memory but under control

- hack: Router::middlewareStable and static $cacheByRoute in method gatherRouteMiddleware  (file: src/fly/Router.php)
- hack: static $cacheForObj in method gatherRouteMiddleware  (file: src/fly/Router.php)
- every route binds an instance of controller: Route::getController() and $this->controller 