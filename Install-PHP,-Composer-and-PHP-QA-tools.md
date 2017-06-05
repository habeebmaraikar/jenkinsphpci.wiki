Install PHP.
- `apt install php php-pear php-mbstring php-xdebug php7.0-intl php7.0-mcrypt php7.0-xsl php7.0-zip php7.0-cgi php7.0-curl`

Install Composer.
- `curl -sS https://getcomposer.org/installer -o composer-setup.php`
- `php -r "if (hash_file('SHA384', 'composer-setup.php') === '669656bab3166a7aff8a7506b8cb2d1c292f042046c5a994c43155c0be6190fa0355160742ab2e1c88d40d5be660b410') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"`
- `php composer-setup.php --install-dir=/usr/local/bin --filename=composer`

Install required PHP QA Tools using composer packages globally(not as root).
- `composer global require phpunit/phpunit`
- `composer global require 'phploc/phploc=*'`
- `composer global require 'phpmd/phpmd=*'`
- `composer global require 'squizlabs/php_codesniffer=*'`
- `composer global require 'sebastian/phpcpd=*'`
- `composer global require pdepend/pdepend`
- `composer global require --dev theseer/phpdox`
- `composer global require --dev phpunit/dbunit`
- `composer global require --dev phpunit/php-invoker`
- `composer global require phing/phing`
- `composer global require phpunit/php-file-iterator`
- `composer global require phpunit/php-code-coverage`
- `composer global require phpunit/php-text-template`
- `composer global require phpunit/php-timer`
- `composer global require phpunit/php-token-stream`
- `composer global require phpunit/phpunit-mock-objects`
- `composer global require nikic/php-parser`
- `composer global require phpmetrics/phpmetrics`

##### Update composer packages from github etc manually.
- 1st download the the zip file:
 - `wget https://github.com/theseer/phpdox/archive/master.zip`
- unzip it:
 - `unzip master.zip`
- Copy the files to the respective package dir:
 - `cp -r phpdox-master/* ~/.config/composer/vendor/theseer/phpdox`

##### Remove composer packages.
- `composer global remove sebastian/git`

Update composer packages.
- `cd /home/jenkinsci/.config/composer`
- `composer update`

Composer global packages.
- `/home/jenkinsci/.config/composer`

Composer installation path.
- `/usr/local/bin/composer`

Env variable for jenkins in manage jenkins -> configure System -> global properties.
- name
 - `PATH`
- value
 - `$PATH:vendor/bin:/home/jenkinsci/.config/composer/vendor/bin`
