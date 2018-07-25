1. Edit server conf file fly.conf.php. Try your best to make all of the items in LARAVELFLY_SERVICES to be true. ( Exception: 'redis' 'filesystem.cloud' and 'broadcast' to be true when they are used.)

2. All of event listeners，especially  wildcard event listeners , are registered on worker (before any requests), then event listeners cache are helpful.

