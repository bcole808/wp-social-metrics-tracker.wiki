# Setup

In order to run tests on your local machine, you need these things:

1. PHPUnit 
2. A test database
3. A local WordPress test installation
4. XDEBUG for generating coverage reports (Optional)


## 0. Install Grunt
Install node.js
Run `npm install -g grunt-cli` to install the Grunt CLI globally. 
Run `npm install` to load all necessary dependancies for this project. 

## 1. Install PHPUnit
Follow the directions on this page: https://phpunit.de/manual/current/en/installation.html

## 2. Setup Test Database
Create a MySQL database on the same local server you are using for development. Save the credentials as they will be entered on the next step. 

## 3. Create the test WordPress installation
Run this command:
```
bash tests/bin/install-wp-tests.sh DB_NAME DB_USER DB_PASS DB_SERVER WP_VERSION
```
Example:
```
bash tests/bin/install-wp-tests.sh wp_test wp_test wp_test 127.0.0.1:8889 latest
```