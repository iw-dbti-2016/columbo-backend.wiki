Following are the steps for the project-setup (all commands are run from the root directory):

## Docker installation

### Basics

* Clone the repo: `git clone https://www.github.com/iw-dbti-2016/columbo-backend.git`.
* Navigate in the project-directory: `cd ./columbo-backend`.
* Clone [Laradock](https://laradock.io/) submodule: `git submodule init && git submodule update`.
* Copy the `.env.laradock` into the `./laradock` folder: `cp .end.laradock ./laradock/.env`.
	This is the file that includes all configurations necessary to run the required containers.
* Create a `.env` file in the root directory and configure the required keys for this application (pusher, redis, mysql credentials). The `.env.example` can be used as an example to fill in the required keys. Make sure to keep the mysql host and redis host in `./.env` set to the values in `./.env.example`.
* [Optionally] For testing add a `.env.testing` with the required keys. Preferably create a new database for testing, because the `RefreshDatabase` trait is used in the PHPUnit tests. More on tests below.

### Getting up and running

* Run `cd ./laradock && docker-compose up -d nginx mysql phpmyadmin redis workspace`.

*First time only:*
* Run `docker-compose exec workspace bash` to open the workspace shell.
* In the workspace shell, run `composer install`.

*Optional for now, problems arise: consider installing npm on your system outside docker to run these commands*
* In the workspace shell, run `npm install`, not required for now.
* Only if you receive errors on the npm installation: try running `npm config set user 0` or opening the shell as `docker-compose exec --user=laradock workspace bash` and installing again.
* In the workspace shell, run `npm run dev`, not required for now.

* In the workspace shell, run `php artisan key:generate`.
* In the workspace shell, run `php artisan storage:link`.
* In the workspace shell, run `php artisan migrate`.
* In the workspace shell, run `php artisan db:seed`.
* In the workspace shell, run `exit` to leave the shell.

*Always usable:*
* All other artisan commands can be run from within the workspace shell: `docker-compose exec workspace bash`, use `exit` to leave the shell.

* You are ready to go!
* (Run `docker-compose stop` to stop the containers).

## Manual

First of all, make sure Composer, NPM, PHP (don't forget to enable the required extensions), MySQL and Redis are installed on your system. Look at the [Requirements](./Requirements). A Google search can help you, [this guide](https://redislabs.com/blog/redis-on-windows-10/) can help for Redis on windows 10.

* Clone this repo onto you local machine and cd into it's directory: `git clone https://www.github.com/iw-dbti-2016/columbo-backend.git`.
* Create a `.env` file in the root directory and configure the required keys for this application (pusher, redis queue, mysql credentials). The `.env.example` can be used as an example to fill in the required keys.
* [Optionally] For testing add a `.env.testing` with the required keys. Preferably create a new database for testing, because the `RefreshDatabase` trait is used in the PHPUnit tests. More on tests below.
* Run `composer install`
* Run `npm install`
* Run `php artisan key:generate` to create a unique key for the application
* Run `php artisan storage:link`
* Run `php artisan migrate`
* Run `npm run dev`
* Run `php artisan serve`
* Go to the browser, this application is now live on you machine.
* [Optionally] You can run `npm run watch` when making changes to the resource-files (js/css).

For a production environment one would obviously run `npm run production`. Note that Laravel mix automatically adds versioning to the resource-files and uses purgeCSS to decrease the final css-file even further! Autoprefixer is always used, also in development. Thus no need to worry about this.

Following are the steps for running the tests:

* Make sure you have a `.env.testing`-file in the root directory (next to the `.env`-file). This file can be identical to `.env` with the distinction that there should be a different database for running the tests. Our PHPUnit-tests use the `RefreshDatabase` trait extensively. This will refresh the database after each test. Refreshing the application database is not desirable, hence the seperate database.
* From the root directory, run `./vendor/phpunit/phpunit/phpunit`. This will run all tests. To filter to specific tests or files, use the `--filter` option.
