    composer create-project laravel/laravel your-project-name --prefer-dist
    cd your-project-name
    #configure database in .env
    composer require "askedio/laravelcp:dev-master"
    #append to providers array - Askedio\Laravelcp\Providers\LaravelcpServiceProvider::class,
    php artisan vendor:publish 
    composer dump-autoload
    php artisan db:seed --class=UserTableSeeder
