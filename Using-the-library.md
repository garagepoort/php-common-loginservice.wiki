# Using the library

### Add dependency in your composer.json.

    "require": {
       ...
       "bendani/php-common/login-service": "dev-master"
    },
    "repositories": [
       {
         "type": "vcs",
         "url": "https://github.com/garagepoort/php-common-loginservice.git"
       }
    ]

### Add the service provider in the app.php file under the providers array

    'providers' => array(
        ...
        'Bendani\PhpCommon\LoginService\Providers\LoginServiceProvider'
    ),