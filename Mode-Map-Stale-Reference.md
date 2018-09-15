
item  | new instance | Container | Facade  |  other objects | service providers | middlewares |controllers
------------ | ------------ | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- 
request | $this-><br>createLaravelRequest($request) |  √ <br> $this->app->instance('request', $request); | √ <br> Facade::<br>clearResolvedInstance('request'); | √ <br> 1. url.request: RoutingServiceProvider::requestRebinder | - | - | - 
url | clone $this->make('url')) | √ <br> $this->instance('url', clone $this->make('url'));  | √ <br> Facade::<br>clearResolvedInstance('url'); | -  | - | - | - 
routes  |clone static::<br>$corDict[WORKER_COROUTINE_ID]['routes']; <br>(when !LARAVELFLY_SERVICES['routes']) | √ <br> $this->container->instance('routes', $newRoutes); | - | √ <br> 1. router.routes: static::$corDict[$cid]['routes'] = $newRoutes; <br>2. url.routes: $app['url']->setRoutes($routes); | - | - | - 
drivers in hash | $this->drivers[$name] = <br>clone $drive; <br>(when !LARAVELFLY_SERVICES['hash']) |  -  | - | -  | - | - | - 
