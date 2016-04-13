Welcome to the SeleniumDriverFramework wiki!


Running a test suite:

`C:\>mvn verify -DtestSuite=**/mercurytours/*.java -Dselenium_browser=CH`

Running a single test:

`C:\>mvn verify -DtestSuite=**/mercurytours/CHK001_RegisterUser.java -Dselenium_browser=CH`


Jenkins Configuration:

`verify -DtestSuite=**/mercurytours/*.java -Dselenium_browser=CH -Djenkins_server=true`

With browserStack and different environment

`verify -DtestSuite=**/docusign/*.java -Dselenium_browser=BS -Dselenium_os=Windows -Dselenium_osversion=7 -Dbrowserstack_browser=chrome -Dselenium_browerversion=latest -Dtest_environment=Pentalog.Test -Djenkins_server=true`