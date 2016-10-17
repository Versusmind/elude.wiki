## Install PHPUnit

If you don't have PHPUnit installed on your computer, start by doing it:
```
wget https://phar.phpunit.de/phpunit.phar
chmod +x phpunit.phar
sudo mv phpunit.phar /usr/local/bin/phpunit
phpunit --version
```

or check https://phpunit.de/getting-started.html for more informations.

## Run tests
    
Open a terminal at the root of Elude and run `phpunit`. 

## Tests groups

Some group of tests are defined:
    - critical : critical feature as login, register...
    - quality : all code quality tools

Example:

    phpunit --groups=critical

Previous command wil only run critical tests.

## Tests only parts of your app

To test only a portion of your app (and be more effective ;)), use this syntax:

```
phpunit tests/Web/Auth
```  
this command will only launch tests for 'tests/Web/Auth'