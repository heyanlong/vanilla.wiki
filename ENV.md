## Support multiple env files
`redis` `.env` `.env.xx`

## Sort by priority

`redis` > `.env` > `.env.xx`

**If opening .env.local needs to be configured in php.ini**

php.ini
```
[vanilla]
vanilla.env = local
```

## example
.env
```
REDIS_ENV_SUPPORT=enable
REDIS_ENV_URI=tcp://127.0.0.1:26379?timeout=1,tcp://127.0.0.1:26379?timeout=1
REDIS_ENV_TYPE=sentinel
REDIS_ENV_MASTER_NAME=mymaster
REDIS_ENV_PATH=/you/redis/path
REDIS_ENV_PASS=
HELLO=beijing
```

.env.local
```
HELLO=world
```

```php
env('HELLO')
// output world
// .env.local > .env
```