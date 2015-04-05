Deployer need Composer for work. If you do not have Composer yet, you may install it by following the instructions [here](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx).

There is two way for install deployer.

## Install via composer
You can install Deployer with composer:
```sh
composer require mougrim/deployer:~0.2
```
Then to use Deployer you may run the following command:
```sh
vendor/bin/mougrim-deployer.php
```

## Install from Source Code

If you want build Deployer from source code, clone the project from GitHub:
```sh
cd ~/                                                            # For example, install into ~/php-mougrim-deployer
git clone git@github.com:mougrim/php-mougrim-deployer.git        # Clone php-mougrim-deployer
cd php-mougrim-deployer
composer.phar install                                            # Resolve dependencies
export PATH=$PATH:~/php-mougrim-deployer/bin                     # Add bin directory to PATH
echo 'export PATH=$PATH:~/php-mougrim-deployer/bin' >> ~/.bashrc # Add bin directory to PATH permanently
```
Then to use Deployer you may run the following command:
```sh
mougrim-deployer.php
```
