# non-allowed functions

- [ ] ~~exit()~~
- [ ] ~~die()~~

- [ ] ~~header()~~ , use Laravel API: $response->header
- [ ] ~~setcookie()~~, use Laravel API: $response->cookie
- [ ] ~~http_response_code()~~, use Laravel API like setStatusCode(404); or abort(404);


# non-allowed functions in some cases

- [ ] ~~flush()/ob_flush()/ob_end_flush()/ob_implicit_flush()~~ for Laravel response, only use Laravel API
- [ ] ~~include_once/require_once~~ when including php code files which are not about class/interface/trait/function, see [include_once/require_once](To include the files about class/interface/trait/function)

# if you do not use coroutine

something needs to restore if it changed in a request

- [ ] restore php ini if `ini_set()` is used in a request
- [ ] a constant should restore if it is changed in a requests.
- [ ] restore needed for static props of any [WORKER SERVICE or WORKER OBJECT](https://github.com/scil/LaravelFly/wiki/WORKER-SERVICE-and-WORKER-OBJECT) if changes take place.

# if you use coroutine like coroutine mysql client or go()

- [ ] ~~$_GET/$_POST~~
- [ ] ~~$_SERVER~~ can only be used to fetch server info, not client info
- [ ] ~~`ini_set()`~~
- [ ] constants should keep same in all requests.
- [ ] static props of any [WORKER SERVICE or WORKER OBJECT](https://github.com/scil/LaravelFly/wiki/WORKER-SERVICE-and-WORKER-OBJECT) should keep same.

# third-party service providers

## for across service providers

by default, a third-party service provider would be treated as an across ps, registered on worker and booted in each request.

- [ ] if your routes defined in web.php or api.php use third-party service, ensure `App\Providers\RouteServiceProvider::class => 'across', `  in 'providers_on_worker' in config/laravelfly.php.
- [ ] ensure `App\Providers\EventServiceProvider::class => 'across',` if this service provider uses third-party service in method `boot()`. set 'request' instead of 'across` if method `register()` uses third-party service.
- [ ] same rules for other providers like `AuthServiceProvider` , `AppServiceProvider` and so on.

## to be worker service providers for speed

- [ ] put `Third_Party/ServiceProvider::class => [],` in 'providers_on_worker' in config/laravelfly.php
- [ ] find out singleton services in that service provider, and decide to make the services to be CLONE SERVICE or WORKER SERVICE.

### CLONE SERVICE 

- [ ] put `Third_Party/ServiceProvider::class => [ 'service_name' => 'clone', ],`
- [ ] If other singleton services has ref to this service, update the ref in `update_on_request` in config/laravelfly.php

### WORKER SERVICE

- [ ] ensure the service can be WORKER SERVICE, read [WORKER SERVICE and WORKER OBJECT](https://github.com/scil/LaravelFly/wiki/WORKER-SERVICE-and-WORKER-OBJECT). If refactor by extending 3rd party service provider, replace third-party service provider with new service provider.
- [ ] put `Third_Party/ServiceProvider::class => [ 'service_name' => true, ],`

### CLONE SERVICE or WORKER SERVICE/OBJECT

- [ ] If it has ref to other CLONE SERVICEs like app('routes'), update the ref in `update_on_request` in config/laravelfly.php
- [ ] If it has ref to app('request'), update the ref in `update_on_request` in config/laravelfly.php



