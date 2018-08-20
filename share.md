# share integer vars

1. add a new integer var

\LaravelFly\Fly::getServer->addIntegerMemory(name, swoole_atomic)

2. set value

\LaravelFly\Fly::getServer->setIntegerMemory(name, value, when = null)

arg when is used for [swoole_atomic->cmpset](http://php.net/manual/en/swoole-atomic.cmpset.php)

3. get value

\LaravelFly\Fly::getServer->getIntegerMemory(name)