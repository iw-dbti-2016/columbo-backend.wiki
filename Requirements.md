There are two options to run this back-end application, in any case following applications are required:

## Docker

For docker, this project uses Laravel Sail. It is very easy to run Laravel and all services it requires in containers.
The only requirement for this is to have [Docker](https://www.docker.com/) installed on your system. 
Windows users have to run docker with WSL2 and clone the repo inside their WSL distro due to [filesystem issues](https://github.com/microsoft/WSL/issues/4197) when using the windows FS in WSL. Be sure to enable WSL in the Docker Dashboard and under Settings > Resources > WSL Integration enable your WSL distro.

### VS Code

If you are developing in [Visual Studio Code](https://code.visualstudio.com/), you can run everything in WSL right from the editor using the [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) extension.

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
