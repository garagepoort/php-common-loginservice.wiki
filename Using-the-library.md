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

### Create your own login page and include the libraries login-form

    @extends('main')

    @section('content')
        <div class="loginPanel">
            <div class="page-header"><h2>Login</h2></div>
            @include('bendani/php-common/login-service::login-form')
        </div>
    @stop