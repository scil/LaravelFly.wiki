# non-allowed functions

- [ ] ~~exit()~~
- [ ] ~~die()~~

- [ ] ~~header()~~ , use Laravel API: $response->header
- [ ] ~~setcookie()~~, use Laravel API: $response->cookie
- [ ] ~~http_response_code()~~, use Laravel API like setStatusCode(404); or abort(404);


# non-allowed functions in some cases

- [ ] for Laravel response, ~~flush()/ob_flush()/ob_end_flush()/ob_implicit_flush()~~ , only use Laravel API
- [ ] When including php code files which are not about class/interface/trait/function, ~~include_once/require_once~~, see [include_once/require_once](To include the files about class/interface/trait/function)

# if you do not use coroutine

something needs to restore if it changed in a request

- [ ] restore php ini if `ini_set()` is used in a request
- [ ] a constant should restore if it is changed in a requests.
- [ ] static props of any [WORKER SERVICE or WORKER OBJECT](https://github.com/scil/LaravelFly/wiki/WORKER-SERVICE-and-WORKER-OBJECT) should keep same.

# if you use coroutine like coroutine mysql client or go()

- [ ] ~~$_GET/$_POST~~
- [ ] ~~$_SERVER~~ can only be used to fetch server info, not client info
- [ ] ~~`ini_set()`~~
- [ ] constants should keep same in all requests.
- [ ] static props of any [WORKER SERVICE or WORKER OBJECT](https://github.com/scil/LaravelFly/wiki/WORKER-SERVICE-and-WORKER-OBJECT) should keep same.

# for across service providers

by default, a third-party service provider would be treated as an across ps, registered on worker and booted in each request.

- [ ] 



