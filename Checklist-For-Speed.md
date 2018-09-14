

- [ ] put `Third_Party/ServiceProvider::class => [],` in 'providers_on_worker' in config/laravelfly.php
- [ ] find out singleton services in that service provider, and decide to make the services to be CLONE SERVICE or WORKER SERVICE.

# CLONE SERVICE 

- [ ] put `Third_Party/ServiceProvider::class => [ 'service_name' => 'clone', ],`
- [ ] If other CLONE SERVICEs or WORKER SERVVICEs have ref to this service, update the ref in `update_on_request` in config/laravelfly.php
- [ ] If its Facade alias maybe used before any requests, put it in 'clean_Facade_on_work' in config/laravelfly.php

# WORKER SERVICE

- [ ] ensure the service can be WORKER SERVICE, read [WORKER SERVICE and WORKER OBJECT](https://github.com/scil/LaravelFly/wiki/WORKER-SERVICE-and-WORKER-OBJECT). If refactor by extending 3rd party service provider, replace third-party service provider with new service provider.
- [ ] put `Third_Party/ServiceProvider::class => [ 'service_name' => true, ],`

# CLONE SERVICE or WORKER SERVICE/OBJECT

- [ ] If it has ref to other CLONE SERVICEs like app('routes'), update the ref in `update_on_request` in config/laravelfly.php
- [ ] If it has ref to app('request'), update the ref in `update_on_request` in config/laravelfly.php


