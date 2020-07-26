Following are the steps for the project-setup (all commands are run from the root directory):

This document will go over:
* Docker installation
    * Basics
    * Using VS Code
    * Using docker stand-alone
* Manual Installation
* Troubleshooting

# Docker installation

## Basics

* Clone the repo: `git clone https://www.github.com/iw-dbti-2016/columbo-backend.git`.
* Navigate into the project-directory: `cd ./columbo-backend`.
* Clone [Laradock](https://laradock.io/) submodule: `git submodule init && git submodule update`.
* Copy the `.env.laradock` into the `./laradock` folder: `cp .env.laradock ./laradock/.env`. This is the file that includes all configurations necessary to run the required containers.
* Create a `.env` file in the root directory and configure the required keys for this application (redis, mysql credentials). The `.env.example` can be used as an example to fill in the required keys. Make sure to keep the mysql host and redis host in `./.env` set to the values in `./.env.example`.
* [Optionally] For testing add a `.env.testing` with the required keys. Preferably create a new database for testing, because the `RefreshDatabase` trait is used in the PHPUnit tests.
* Depending on your environment, continue under 'Using VS Code' or 'Using docker stand-alone.'

## Using VS Code

**Every time:**
* Click the `><` button at the lower left corner and select the 'Reopen in container' option. The container will now start.

**First time only:**
* Append the `./.env.laradock` configuration to the `./.env` configuration you just created.
* Open the terminal `View > Terminal`
* Run `composer install`.
* Run `yarn install`.
* Run `yarn run dev`.
* Run `php artisan key:generate`.
* Run `php artisan storage:link`.
* Run `php artisan migrate`.
* Run `php artisan db:seed`.
* Run `php artisan telescope:publish`.

**After every pull:**
* Open the terminal `View > Terminal`
* Run `composer install`.
* Run `yarn install`.
* Run `yarn run dev`.

**You are now ready to go!**

## Using docker stand-alone

**Every time:**
* Navigate into the [Laradock](https://laradock.io/) folder: `cd ./laradock`.
* Run `docker-compose up -d nginx mysql phpmyadmin redis workspace`.

**First time only:**
* Run `docker-compose exec workspace bash` to open the workspace shell (you might need `winpty docker-compose exec workspace bash` on windows).
* In the workspace shell, run `composer install`.
* In the workspace shell, run `yarn install`.
* In the workspace shell, run `yarn run dev`.
* In the workspace shell, run `php artisan key:generate`.
* In the workspace shell, run `php artisan storage:link`.
* Navigate to `localhost:4040` in your browser and log in with server: `mysql`, username and password both `root`.
* Create a database with the name as defined in your .env-file, default is `columbo`.
* In the workspace shell, run `php artisan migrate`.
* In the workspace shell, run `php artisan db:seed`.
* In the workspace shell, run `php artisan telescope:publish`.
* In the workspace shell, run `exit` to leave the shell.

**After every pull:**
* Run `docker-compose exec workspace bash` to open the workspace shell (you might need `winpty docker-compose exec workspace bash` on windows).
* In the workspace shell, run `composer install`.
* In the workspace shell, run `yarn install`.
* In the workspace shell, run `yarn run dev`.

**Always usable:**
* All other artisan commands can be run from within the workspace shell: `docker-compose exec workspace bash` (or `winpty docker-compose exec workspace bash`), use `exit` to leave the shell.
* Run `docker-compose stop` to stop the containers before shutting down your machine or when you want the server down.

**You are now ready to go!**

# Manual installation

First of all, make sure Composer, NPM, PHP (don't forget to enable the required extensions), MySQL and Redis are installed on your system. Look at the [Requirements](./Requirements). A Google search can help you, [this guide](https://redislabs.com/blog/redis-on-windows-10/) can help for Redis on windows 10.

* Clone this repo: `git clone https://www.github.com/iw-dbti-2016/columbo-backend.git`.
* Navigate into the project directory: `cd ./columbo-backend`.
* Create a `.env` file in the root directory and configure the required keys for this application (redis, mysql credentials). The `.env.example` can be used as an example to fill in the required keys.
* [Optionally] For testing add a `.env.testing` with the required keys. Preferably create a new database for testing, because the `RefreshDatabase` trait is used in the PHPUnit tests. More on tests below.
* Run `composer install`.
* Run `npm install`.
* Run `npm run dev`.
* Run `php artisan key:generate` to create a unique key for the application.
* Run `php artisan storage:link`.
* Create a database with the name as defined in your .env-file, default is `columbo`.
* Run `php artisan migrate`.
* Run `php artisan db:seed`.
* Run `php artisan telescope:publish`.
* Run `php artisan serve`.
* Go to the browser, this application is now live on you machine.
* [Optionally] You can run `npm run watch` when making changes to the resource-files (js/css).

For a production environment one would obviously run `npm run production`. Note that Laravel mix automatically adds versioning to the resource-files and uses purgeCSS to decrease the final css-file even further! Autoprefixer is always used, also in development. Thus no need to worry about this.

Following are the steps for running the tests:

* Make sure you have a `.env.testing`-file in the root directory (next to the `.env`-file). This file can be identical to `.env` with the distinction that there should be a different database for running the tests. Our PHPUnit-tests use the `RefreshDatabase` trait extensively. This will refresh the database after each test. Refreshing the application database is not desirable, hence the seperate database.
* From the root directory, run `./vendor/phpunit/phpunit/phpunit`. This will run all tests. To filter to specific tests or files, use the `--filter` option.

# Troubleshooting

