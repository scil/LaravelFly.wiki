

- [ ] put `Third_Party/ServiceProvider::class => [],` in 'providers_on_worker' in config/laravelfly.php
- [ ] find out singleton services in that service provider, and decide to make the services to be CLONE SERVICE or WORKER SERVICE (former is simpler but requires more care when using the service).

# CLONE SERVICE 

- [ ] put `Third_Party/ServiceProvider::class => [ 'service_name' => 'clone', ],`

- [ ] If its Facade alias maybe used before any requests, put it in 'clean_Facade_on_work' in config/laravelfly.php

- [ ] If other CLONE SERVICEs or WORKER SERVVCEs have ref to this service, update the ref in `update_on_request` in config/laravelfly.php. 

  * By default, amoung Laravel offical services, only app('url') is cloned. If you CLONE SERVICE has an ref to app('url'), you have to update it.

- [ ] There is no ref to this service in your controllers, see [controller and stale reference](https://github.com/scil/LaravelFly/wiki/Coding-Requirement#3-controller-and-stale-reference).

- [ ] [more](#clone-service-or-worker-serviceobject)

# WORKER SERVICE

- [ ] ensure the service can be WORKER SERVICE, read [WORKER SERVICE and WORKER OBJECT](https://github.com/scil/LaravelFly/wiki/WORKER-SERVICE-and-WORKER-OBJECT). If refactor by extending 3rd party service provider, replace third-party service provider with new service provider.

- [ ] put `Third_Party/ServiceProvider::class => [ 'service_name' => true, ],`

- [ ] [more](#clone-service-or-worker-serviceobject)

# WORKER SERVICE and using coroutine

- [ ] `const LARAVELFLY_COROUTINE = true;` in fly.conf.php

- [ ] static props of each WORKER SERVICE/OBJECT should keep consistent. Refactor not made for flowing static props of laravel offical services, so enure they are always same:
  - [ ] Illuminate\Pagination\Paginator:: currentPathResolver,currentPageResolver,viewFactoryResolver,defaultView,defaultSimpleView
  - [ ] Illuminate\Database\Eloquent\Model::globalScopes ( [Global Scopes](https://laravel.com/docs/5.6/eloquent#global-scopes) ) is an associated array, its values on the same key should always be same.
  - [ ] If you use [Laravel Macros](https://tighten.co/blog/the-magic-of-laravel-macros), an object's [Macros](https://tighten.co/blog/the-magic-of-laravel-macros/) with same name should always be same if the object is made on worker, like addGlobalScope.


# CLONE SERVICE or WORKER SERVICE/OBJECT

- [ ] If it has ref to other CLONE SERVICEs like app('routes'), update the ref in `update_on_request` in config/laravelfly.php

- [ ] If the service has an ref to app('request'), like ([mcamara/laravel-localization](https://github.com/mcamara/laravel-localization/blob/master/src/Mcamara/LaravelLocalization/LaravelLocalization.php#L50) it should be updated like this
```
    'update_on_request' => [

        [
            'this' => 'laravellocalization',
            'closure' => function () {
                app()->rebinding('request', function () {
                    $this->request = app('request');
                });
            }
        ],

    ],
```

