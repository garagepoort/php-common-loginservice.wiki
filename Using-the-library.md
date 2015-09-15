# Using the library

### Create your own login page and include the libraries login-form

    @extends('main')

    @section('content')
        <div class="loginPanel">
            <div class="page-header"><h2>Login</h2></div>
            @include('bendani/php-common/login-service::login-form')
        </div>
    @stop

### Create own controller extending the libraries LoginController

    <?php

    use Bendani\PhpCommon\LoginService\Controllers\LoginController;

    class DefaultLoginController extends LoginController {

        public function getLoginPage()
        {
            return View::make('login')->with(array('title' => 'Login'));
        }

        public function redirectAfterLogin()
        {
            if(Agent::isMobile() || Agent::isTablet()){
                return Redirect::to('getBooksList');
            }else{
                return Redirect::to('getBooks');
            }
        }
    }

### Adding the routes
*Accessible by all*

    Route::get('login', 'DefaultLoginController@getLoginPage');
    Route::post('login', 'DefaultLoginController@doLogin');

*Accessible after logged in*

    Route::get('logOut', 'DefaultLoginController@logOut');