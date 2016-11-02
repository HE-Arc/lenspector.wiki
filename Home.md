# Welcome in lenspector's wiki page

Lenspector is a Web application allowing to manage products such as intraocular lenses. This web app is a fork from a previous project which was not using a PHP famework.

Our initial user interface ideas can be found in our [Interface Mockup](https://github.com/HE-Arc/lenspector/wiki/Interface-mockup) page. These are screenshots of our previous project.

See our [Kanban](https://github.com/HE-Arc/lenspector/projects/1) if you are interested in our tasks planning.

## Create a migration

To create a migration, refer to the steps described here : https://www.laravel.com/docs/5.3/migrations.
In case you named wrong your migration file and did not apply it :
* Delete de migration file wrong named
* composer dump-autoload 

## Recreate the database

This includes destroying and rebuilding all the tables, and seed them.
* php artisan migrate:refresh --seed

In case of obscurs troubles like class UsersTableSeeder doesn't exists, try :
* composer dump-autoload

