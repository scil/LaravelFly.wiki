# share integer vars

see: [swoole atomic](http://php.net/manual/en/class.swoole-atomic.php)

1. create a new integer var

\LaravelFly\Fly::getServer->newIntegerMemory(name, swoole_atomic)

2. set value

\LaravelFly\Fly::getServer->setIntegerMemory(name, value, when = null)

arg when is used for [swoole_atomic->cmpset](http://php.net/manual/en/swoole-atomic.cmpset.php)

3. add/plus

\LaravelFly\Fly::getServer->addIntegerMemory(name, value)

\LaravelFly\Fly::getServer->subIntegerMemory(name, value)

4. get value

\LaravelFly\Fly::getServer->getIntegerMemory(name)