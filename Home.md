#Execution of tests
Tests can be run either directly from IntelliJ:

`resources -> all_tests_suite.xml ->Run`

or via console (Windows):

`mvn clean test`

#Reports-Allure
Allure reports can be generated after running

`mvn clean test`

via

`mvn allure:report`

The report will be generated in your project file in target\site\allure-maven-plugin location as an idex.html file.``