# Installation

To install this package, firstly, require it in using composer:

````
composer require joshharington/Tsugi-Laravel-Package
````

Once that has pulled it in, add the service provider to your `config/app.php` file:

````
\Tsugi\TsugiServiceProvider::class,
````

Now to see it in use:

````
Route::any('/', function (\Illuminate\Http\Request $request) {
    dd(tsugi()->laravelSetup($request));
});
````

Open up the project in Tsugi and you should see the following:

![Tsugi using Laravel](https://github.com/joshharington/Tsugi-Laravel-Package/blob/master/_files/tsugi-laravel.png)