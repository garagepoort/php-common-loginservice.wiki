# Using the library

### Add dependency in your composer.json.

    "require": {
       "laravel/framework": "4.2.*",
       ...
       "php-common/login-service": "dev-master"
    },
    "repositories": [
       {
         "type": "vcs",
         "url": "https://github.com/garagepoort/php-common-loginservice.git"
       }
    ]

### Add the service provider in the app.php file under the providers array

    'providers' => array(
        'Illuminate\Foundation\Providers\ArtisanServiceProvider',
        'Illuminate\Auth\AuthServiceProvider',
        ...
        'com\bendani\phpcommon\loginservice\Providers\LoginServiceProvider'
    ),