User authentication is based on OAuth 2 for web and api. 
For the moment only oauth2 password with refresh token token is implemented.

If you need more information about OAuth please rtfm: https://tools.ietf.org/html/rfc6749

## Authentication

## Middleware

Before using middleware please rtfm: http://lumen.laravel.com/docs/middleware

### Web
    
If you want to protect a route/group from visitor you need to add the middleware `auth` to your route.
  
        Route::get('protected-resource', ['middleware' => 'auth', function() {
            // return the protected resource
        }]);
    
### Api

If you want to protect a route/group from visitor you need to add the middleware `oauth` to your route.

    Route::get('protected-resource', ['middleware' => 'oauth', function() {
        // return the protected resource
    }]);

## Clients

The application come with 2 production oauth clients; one for the web and one for the api.
Please check the file app/config/oauth2.php to get client_id and client_secret.

PS: those tokens must be changes in production

If you seed your database `php artisan db:seed` in a non production environnement a third client is added with those tokens:

    - client_id versusmind
    - client_secret versusmind

## Scopes

If you want to protect a route/group with a/many scope(s) you need to use this synthax: `oauth:scope1+scope2`

    Route::get('protected-resource', ['middleware' => 'oauth:scope1+scope2', function() {
        // return the protected resource
    }]);
