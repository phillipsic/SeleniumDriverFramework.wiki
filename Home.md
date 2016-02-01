Welcome to the SeleniumDriverFramework wiki!


Running a test suite:

`C:\>mvn verify -DtestSuite=**/mercurytours/*.java -Dselenium_browser=CH`

Running a single test:

`C:\>mvn verify -DtestSuite=**/mercurytours/CHK001_RegisterUser.java -Dselenium_browser=CH`


Jenkins Configuration:

`verify -DtestSuite=**/mercurytours/*.java -Dselenium_browser=CH -Djenkins_server=true`