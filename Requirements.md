There are two options to run this back-end application, in any case following applications are required:

## Docker

Thanks to [Laradock](https://laradock.io/), it is very easy to run laravel and all services it requires in containers.
The only requirement for this is to have [Docker](https://www.docker.com/) installed on your system.

Not that there are some issue with running npm commands from the docker containers. Therefore it might be a good idea to go ahead and install npm v6.\* on your system and to run the npm commands locally instead of in the container. We will monitor this and update this page if the issue does not occur anymore.

## Manual

The other option is manual installation of all services, the requirements to run this back-end are the following (they mostly follow from the Laravel-requirements):

* PHP >= 7.2.5\
	With following extensions (from the [Laravel Docs page](https://laravel.com/docs/7.x)):
	* BCMath PHP Extension
	* Ctype PHP Extension
	* Fileinfo PHP Extension
	* JSON PHP Extension
	* Mbstring PHP Extension
	* OpenSSL PHP Extension
	* PDO PHP Extension
	* Tokenizer PHP Extension
	* XML PHP Extension

	For testing (files) make sure that the GD2 PHP Extension is enabled.\
	For making code coverage reports make sure that the Xdebug PHP Extension is installed and enabled (Get instructions [here](https://xdebug.org/wizard.php))
* MySQL >= 8.0.17\
	InnoDB supports spatial indexes, which we use.
* Redis (v4.0.9 and up)
* Composer (v1.9.* preferred)
* npm (v6.\*)
