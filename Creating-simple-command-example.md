#Creating simple command example

Let's take a look at simple example how it works and say that we need a view extension, that would handle security and security-user functions from view. So we need to have access to laravel's `Illuminate\Auth\Guard` and account model, defined in `auth.php` config file. Since our command will  delegates calls to account model we will use `LaravelCommode\Bladed\Commands\ADelegateBladedCommand`. Here's our class:
    ```php
    <?php
        namespace MyApplication\BladedCommands\Security;

        use LaravelCommode\Bladed\Commands\ADelegateBladedCommand;
        use Illuminate\Foundation\Application;
        use Illuminate\Auth\Guard;

        class Security extends ADelegateBladedCommand
        {
            /**
            * @var Illuminate\Auth\Guard
            */
            private $authGuard;

            public function __construct(Application $app)
            {
                parent::__construct($app);
                $this->authGuard = $app->make('auth');
            }

            public function guest()
            {
                return $this->authGuard->guest();
            }

            public function check()
            {
                return $this->authGuard->check();
            }

            public function viaRemember()
            {
                return $this->authGuard->viaRemember();
            }

            public function getDelegate()
            {
                return $this->authGuard->user();
            } 
        }
    ```
Now let's create a service provider that would handle all our command registrations


