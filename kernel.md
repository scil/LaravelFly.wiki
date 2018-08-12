If your server needs big concurrency, read [linux kernel](https://wiki.swoole.com/wiki/page/p-server/sysctl.html), and edit fly.conf.php:

```

    'max_conn' => 128, // put a bigger number

```