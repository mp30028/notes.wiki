1. Setting up Laravel using composer `composer create-project --prefer-dist --ignore-platform-req=ext-fileinfo laravel/laravel simple-php-laravel`

2. Once the generated project is deployed you should be able to get to the [Welocome Page](http://localhost/php-laravel/public/) at `http://localhost/php-laravel/public/`

3. Laravel caches everything. So sometimes it's necessary to clear out the cache with `php artisan cache:clear` or to clear routes `php artisan route:clear`. [See this](https://tinkerwell.app/blog/laravel-caches-and-all-ways-to-clear-them) for more details on this. To clear the cache completely `php artisan optimize:clear`. 

4. Adding new routes to web.php did not work. So had to enable the apache2 re-write module with `a2enmod rewrite`

5. After enabling the re-write module made a change to `/etc/apache2/apache2.conf`

![apache2_conf_change](https://user-images.githubusercontent.com/78896340/216940585-e835fefb-acb9-4dbc-8757-bc45749790bf.png)

6. The new route can be accessed via [this url](http://localhost/php-laravel/public/tryagain)

7. To see routes `php artisan route:list`
