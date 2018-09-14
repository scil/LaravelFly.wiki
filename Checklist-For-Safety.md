- [ ] size of `GET` request's header is smaller than `8KB`, restricted by `Swoole`, the big `Cookie` will lead to parse `$_COOKIE` fail.

# non-allowed functions

- [ ] ~~exit()~~
- [ ] ~~die()~~

- [ ] ~~header()~~ , use Laravel API: $response->header
- [ ] ~~setcookie()~~, use Laravel API: $response->cookie
- [ ] ~~session_start/session_create_id~~ ... , so Symfony\Component\HttpFoundation\Session\Storage\NativeSessionStorage is not allowed. use Laravel API.
- [ ] ~~http_response_code()~~, use Laravel API like setStatusCode(404); or abort(404);


# non-allowed functions in some cases

- [ ] ~~flush()/ob_flush()/ob_end_flush()/ob_implicit_flush()~~ for Laravel response, only use Laravel API
- [ ] ~~include_once/require_once~~ when including php code files which are not about class/interface/trait/function, see [include_once/require_once](To include the files about class/interface/trait/function)

# if you do not use coroutine

something needs to restore if it changed in a request

- [ ] `const LARAVELFLY_COROUTINE = false;` in fly.conf.php
- [ ] restore php ini if `ini_set()` is used in a request
- [ ] a constant should restore if it is changed in a requests.
- [ ] restore needed for static props of any [WORKER SERVICE or WORKER OBJECT](https://github.com/scil/LaravelFly/wiki/WORKER-SERVICE-and-WORKER-OBJECT) if changes take place.

# if you use coroutine

- [ ] `const LARAVELFLY_COROUTINE = true;` in fly.conf.php
- [ ] do not use $_GET or $_POST
- [ ] $_SERVER can only be used to fetch server info, not client info
- [ ] `ini_set()` can be only used on worker (before any requests), not in any requests.
- [ ] constants should keep same in all requests.
- [ ] static props of any [WORKER SERVICE or WORKER OBJECT](https://github.com/scil/LaravelFly/wiki/WORKER-SERVICE-and-WORKER-OBJECT) should keep same.

# third-party or you own service providers

## for across service providers

by default, a third-party service provider would be treated as an across ps, registered on worker and booted in each request.

- [ ] if your routes defined in web.php or api.php use third-party service, ensure `App\Providers\RouteServiceProvider::class => 'across', `  in 'providers_on_worker' in config/laravelfly.php.
- [ ] ensure `App\Providers\EventServiceProvider::class => 'across',` if this service provider uses third-party service in method `boot()`. set 'request' instead of 'across` if method `register()` uses third-party service.
- [ ] same rules for other providers like `AuthServiceProvider` , `AppServiceProvider` and so on.

## to be worker service providers for speed

Like to a service provider registered and booted before any request, see [checklist for speed](https://github.com/scil/LaravelFly/wiki/Checklist-for-speed)

# Other

- [ ] Ref in controllers must be WORKER SERVICE. see [controller and Stale Reference](https://github.com/scil/LaravelFly/wiki/Coding-Requirement#3-controller-and-stale-reference)
