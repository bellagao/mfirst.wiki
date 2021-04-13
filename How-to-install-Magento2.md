## ENV: Windows, PHP7.4, MySQL8, ElasticSearch7.12
## Referance: https://docs.phpcomposer.com/00-intro.html

### Composer install: 
`curl -sS https://getcomposer.org/installer | /d/env/php-7.4.13-nts-Win32-vc15-x64/php.exe`

### Check Composer version:
`/d/env/php-7.4.13-nts-Win32-vc15-x64/php.exe composer.phar -V`

### Use Composer install Magento2:
`/d/env/php-7.4.13-nts-Win32-vc15-x64/php.exe composer.phar create-project --repository=https://repo.magento.com/ magento/project-community-edition magento2/`

### Username & password for Magento2:
https://marketplace.magento.com/customer/accessKeys/

### Switch to magento project direciton，DB->mysql5.7 or mysql8
`php.exe bin/magento setup:install --base-url="http://magento.ebd.bella.eyebuy.direct/" --db-host="localhost" --db-name="magento" --db-user="root" --db-password="123456" --admin-firstname="bella" --admin-lastname="gao" --admin-email="bella@example.com" --admin-user="admin" --admin-password="admin123" --language="en_US" --currency="USD" --timezone="America/Chicago" --use-rewrites="1" --backend-frontname="admin"`

## Faced Error:
### Error1：https://mage2.pro/t/topic/6177
_Unable to apply data patch Magento\Theme\Setup\Patch\Data\RegisterThemes for module Magento_Theme» in Magento_
Update code in the file: _/magento/vendor/magento/framework/Image/Adapter/Gd2.php_
`if ($url && isset($url['scheme']) && !in_array($url['scheme'], $allowed_schemes)) {`
to
`if ($url && isset($url['scheme']) && !in_array($url['scheme'], $allowed_schemes) && !file_exists($filename)) {`

### Error 2：
_This is not implemented, as it is not possible to implement Argon2i with acceptable performance in pure-PHP_
Add php `extension=sodium`
