Base router

```php
// project/routes/web.php

/**
 * @var $r \Vanilla\Routing\RouteCollector
 */
$r->get("/", function($request) {
    return 'hello vanilla';
});
$r->get("/", 'App\\Controllers\IndexController@index');
$r->get("/", ['uses' => 'App\\Controllers\IndexController@index', 'middleware' => 'auth']);
$r->get("/", [
    'uses' => function($request) {
        return 'hello vanilla';
    }, 
    'middleware' => 'auth']);
```

Groups
```php
// Base groups
$r->addGroup('/api/v2', function($r) {
    $r->get("/", function($request) {
        return 'hello vanilla';
    });
});

// Groups with `prefix` and `middleware`
$r->addGroup(['prefix' => '/api/v2', 'middleware' => 'auth'], function($r) {
    $r->get("/", function($request) {
        return 'hello vanilla';
    });
    $r->get("/", 'App\\Controllers\IndexController@index');
    $r->get("/", ['uses' => 'App\\Controllers\IndexController@index', 'middleware' => 'auth']);
})
```

Middleware
```php
// Defined in the current file
$r->addGroup([
'prefix' => '/api/v2',
'middleware' => function($request, $next) {
    return $next($request);
}], function($r) {
    $r->get("/", function($request) {
        return 'hello vanilla';
    });
    $r->get("/", 'App\\Controllers\IndexController@index');
    $r->get("/", ['uses' => 'App\\Controllers\IndexController@index', 'middleware' => 'auth']);
})

// Defined in the config file
// project/config/middleware.php

return [
    'auth' => function($request, $next) { return $next($request);},
    'csrf' => App\Middleware\CsrfMiddleware::class,
]

// project/app/Middleware/CsrfMiddleware.php

class CsrfMiddleware {

    public function handle($request, $next) {
        return $next($request);
    }
}


// Response middleware
class JosnMiddleware {

    public function handle($request, $next) {
       $response = $next($request);
       return json_encode($response->getBody());
    }
}
```

OMG
```php
middleware => 'string'
middleware => callable
middleware => ['string', callable]
```

