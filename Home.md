# Get started

## Requirements

    - PHP >= 5.5.9
    - OpenSSL PHP Extension
    - Mbstring PHP Extension
    - Tokenizer PHP Extension
    - Composer
    - node / npm / bower
    - phpunit (dev)

## Install

    - cp .env.example .env
    - For a dev env you need to set `APP_ENV` to `local` and `ASSETS_CONCAT` to `false`
    - composer install
    - php artisan migrate --seed
    - php artisan assets:update
    - php artisan assets:build
    - create a vhost to /public folder or type `php artisan serve` to run php build in server

## Install in a subfolder

/!\ NOT Working yet

If you can't install elude at the root of a domain or a subdomain:
In the `env` file uncomment `SUBFOLDER_INSTALLATION` config and specify the right path. 

Example: Elude is accessible via http://irlandais.ncy/<Elude root folder>, `SUBFOLDER_INSTALLATION` must be set a `/<Elude root folder>/public`
Do not forget the initial `/


You need to rebuild assets after changing `SUBFOLDER_INSTALLATION` config.