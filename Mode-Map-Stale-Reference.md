
# All of Safety Checklist

* Mode Map
  * [Stale Reference](https://github.com/scil/LaravelFly/wiki/Mode-Map-Stale-Reference)
  * [Base Items](https://github.com/scil/LaravelFly/wiki/Mode-Map-Base-Items)
  * [None-Base Items](https://github.com/scil/LaravelFly/wiki/Mode-Map-None-Base-Items)
  * [Memory Increase Under Control](https://github.com/scil/LaravelFly/wiki/Memory-Increase-Under-Control)
* [Mode Backup Safety Checklist](https://github.com/scil/LaravelFly/wiki/Mode-Backup-Safety-Checklist)

# Mode Map Stale Reference


item  | new instance | Container | Facade  |  other objects | service providers | middlewares |controllers
------------ | ------------ | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- 
request | $this-><br>createLaravelRequest($request) |  √ <br> $this->app->instance('request', $request); | √ <br> Facade::<br>clearResolvedInstance('request'); | √ <br> 1. url.request: RoutingServiceProvider::requestRebinder | - | - | - 
url | clone $this->make('url')) | √ <br> $this->instance('url', clone $this->make('url'));  | √ <br> Facade::<br>clearResolvedInstance('url'); | -  | - | - | - 
routes  |clone static::<br>$corDict[WORKER_COROUTINE_ID]['routes']; <br>(when !LARAVELFLY_SERVICES['routes']) | √ <br> $this->container->instance('routes', $newRoutes); | - | √ <br> 1. router.routes: static::$corDict[$cid]['routes'] = $newRoutes; <br>2. url.routes: $app['url']->setRoutes($routes); | - | - | - 
drivers in hash | $this->drivers[$name] = <br>clone $drive; <br>(when !LARAVELFLY_SERVICES['hash']) |  -  | - | -  | - | - | - 
