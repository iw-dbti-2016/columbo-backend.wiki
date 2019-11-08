The requirements to run this back-end are the following (they mostly follow from the Laravel-requirements):

* PHP >= 7.1.3\
	With following extensions (from the [Laravel Docs page](https://laravel.com/docs/5.8)):
	* BCMath PHP Extension
	* Ctype PHP Extension
	* JSON PHP Extension
	* Mbstring PHP Extension
	* OpenSSL PHP Extension
	* PDO PHP Extension
	* Tokenizer PHP Extension
	* XML PHP Extension

	For testing (files) make sure that the GD2 PHP Extension is enabled.\
	For making code coverage reports make sure that the Xdebug PHP Extension is installed and enabled (Get instructions [here](https://xdebug.org/wizard.php))
* MySQL >= 8.0.17\
	InnoDB supports spatial indexes, which is something we eventually want to use.
* Redis (v4.0.9 and up)
* Composer (v1.9.* preferred)
* npm (v6.\*)
