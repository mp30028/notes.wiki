1. Setting up Laravel using composer `composer create-project --prefer-dist --ignore-platform-req=ext-fileinfo laravel/laravel simple-php-laravel`

2. Once the generated project is deployed you should be able to get to the [Welocome Page](http://localhost/php-laravel/public/) at `http://localhost/php-laravel/public/`

3. Laravel caches everything. So sometimes it's necessary to clear out the cache with `php artisan cache:clear` or to clear routes `php artisan route:clear`. [See this](https://tinkerwell.app/blog/laravel-caches-and-all-ways-to-clear-them) for more details on this. 

