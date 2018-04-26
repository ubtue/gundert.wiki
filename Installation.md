* Install prerequisites
  * Webserver (e.g. apache)
  * PHP (tested with 7.1)
  * composer
* Download the repository (e.g. by using git clone)
* Use composer to install external libraries
  * change into to downloaded directory
  * `composer install`
* Configure your web server
  * use `public` as root directory
  * (if your web server does not run as root, check write permissions on `public\cache`)
* [Configure git hooks](https://github.com/ubtue/gundert/tree/master/git-config/hooks)

done!