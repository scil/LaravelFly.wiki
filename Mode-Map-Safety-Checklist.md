# Stale Reference in Mode Map

item  | new instance | Container | Facade  |  other objects | service providers | middlewares |controllers
------------ | ------------ | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- 
request | $this-><br>createLaravelRequest($request) |  √ <br> $this->app->instance('request', $request); | √ <br> Facade::<br>clearResolvedInstance('request'); | √ <br> 1. url.request: $app['url']->setRequest($request);.| - | - | - 
url | clone $this->make('url')) | √ <br> $this->instance('url', clone $this->make('url'));  | √ <br> Facade::<br>clearResolvedInstance('url'); | -  | - | - | - 
routes  |clone static::<br>$corDict[WORKER_COROUTINE_ID]['routes']; <br>(when !LARAVELFLY_SERVICES['routes']) | √ <br> $this->container->instance('routes', $newRoutes); | - | √ <br> 1. router.routes: static::$corDict[$cid]['routes'] = $newRoutes; <br>2. url.routes: $app['url']->setRoutes($routes); | - | - | - 
drivers in hash | $this->drivers[$name] = <br>clone $drive; <br>(when !LARAVELFLY_SERVICES['hash']) |  -  | - | -  | - | - | - 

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
translator | 🖏  |  Dict. **fallback** should keep same.  | √ | |  LARAVELFLY_SERVICES['translator']
translation.loader | 🖏  |  Dict. <br>1. **path** should keep same. <br>2. **jsonPaths**. same key should always be found in the same file, this consistent requirement is like LARAVELFLY_SERVICES['view.finder'].| √ | if (!\in_array($path, $this->jsonPaths, true)) |  LARAVELFLY_SERVICES['translator']

***

- [1]: Props routes and request of url would update (registerUrlGenerator) and also routeGenerator when setRequest.


*** 

- 🔧: configurable

- 🖏: works well in most cases, except basic config different in different requests. for example, UrlGenerator::$formatHostUsing is a callback/closure and keep same in most projects.But if your project has different formatHostUsing, plus hack work is needed.

- 🔧🖏: configurable, and works well in most cases after configration.

- NA: not applicable

- 🕅: __macros__ with same name should keep same.In Mode Map, Laravel Macros are not supported to avoid data pollution, because in most situations macros are always same.

- clone👀 means LaravelFly has handled the [Stale Reference](https://github.com/scil/LaravelFly/wiki/clone-and-Stale-Reference) problems in Laravel Official objects.



## Items that may eat memory but under control

- hack: Router::middlewareStable and static $cacheByRoute in method gatherRouteMiddleware  (file: src/fly/Router.php)
- hack: static $cacheForObj in method gatherRouteMiddleware  (file: src/fly/Router.php)
- every route binds an instance of controller: Route::getController() and $this->controller 