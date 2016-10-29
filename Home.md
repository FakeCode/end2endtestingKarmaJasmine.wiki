# Welcome to the End to End testing with Karma and Jasmine wiki!
## Jasmine: test framework
## Karma: test runner
.. run unit test in all browser
## Grunt: task runner 
.. easy to maintain and configure for more task

## Install dependent module
npm install --save-dev jasmine karma kamar-jasmine karma-firefox-launcher grunt-cli grunt-karma

##Configure Protractor and Web driver
* Web driver will be driving web browser
* protractor is library that allow to interact web browser for angular application
* npm install --save-dev protractor webdriver-manager angular-dev-server
* node node_modules\webdriver-manager\bin\webdriver-manager update //to make sure webdriver manager is upto date
* node node_modules\webdriver-manager\bin\webdriver-manager start//start webserver
//note: to start server, java need to be install; to run selenium-server-standalone-2.53.1.jar 
//may need to downgrade firefox version to 47.0.1

##once everything done run listed below command separate windows:
* node node_modules\webdriver-manager\bin\webdriver-manager start //start webdriver
* node node_modules\angular-dev-server start
* node node_modules\protractor\bin\protractor protractor.confg.js //execute end2end angular test