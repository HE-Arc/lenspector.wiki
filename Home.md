# Welcome in lenspector's wiki page

Lenspector is a Web application allowing to manage products such as intraocular lenses. This web app is a fork from a previous project which was not using a PHP famework.

Our initial user interface ideas can be found in our [Interface Mockup](https://github.com/HE-Arc/lenspector/wiki/Interface-mockup) page. These are screenshots of our previous project.

See our [Kanban](https://github.com/HE-Arc/lenspector/projects/1) if you are interested in our tasks planning.

## Create a migration

To create a migration, refer to the steps described here : https://www.laravel.com/docs/5.3/migrations.
In case you named wrong your migration file and did not apply it :
* Delete de migration file wrong named
* composer `dump-autoload`

## Recreate the database

This includes destroying and rebuilding all the tables, and seed them.
* `php artisan migrate:refresh --seed`

In case of obscurs troubles like class UsersTableSeeder doesn't exists, try :
* `composer dump-autoload`

## `Error Class 'Barryvdh\Debugbar\ServiceProvider' not found`

This error may happens when you try to launch php artisan server.

To solve it, do : 
`composer update`

You may have some troubles like : 
`laravel/framework v5.3.0 requires ext-mbstring * -> the requested PHP extension mbstring is missing from your system.`

In that you should uncomment the following line in your php.ini : 
`extension=php_mbstring.dll`

Then launch `composer dump-autoload` and it should works.

## GroupBy with ORM doesn't work

As seen [here](http://stackoverflow.com/questions/39344897/group-by-not-working-after-upgrading-to-laravel-5-3), with Laravel 5.3, you must set the flag `strict=false` in the `./config/database.php` file.

## Presentation

If you just want to see the slideshow, install [`pandoc`](http://pandoc.org/) if it is not already installed on your system and add it to your `PATH`. This software is needed to generate the slideshow in `HTML` or whatever file format. Then just go to the `doc/slides` directory and launch `make html`. It will generate a HTML slideshow file which can be opened with you browser.

### Windows users

As Windows system doesn't have a make command. You need to install [`MinGW`](http://www.mingw.org/) and then add its `bin` directory to you `PATH`. You can then use `mingw32-make` instead of `make` to generate the slideshow.

### Launch the slideshow on stage

If you need a tool allowing you to visualize notes and next slide (stage situation):
* Just clone [this repository](https://github.com/paulrouget/dzslides).
* Open the `onstage.html` file in the `shells` directory using your favourite web browser.
* Follow the instructions and voilà!

### References for some other features

* [Autocompletion example with Typeahead and Bloodhound](http://jsfiddle.net/Fresh/1hrk0qso/)