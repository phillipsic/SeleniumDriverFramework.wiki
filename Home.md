Welcome to the SeleniumDriverFramework wiki!


Running a test suite:

`C:\>mvn verify -DtestSuite=**/google/**/*.java -Dselenium_browser=CH`

Running a single test:

`C:\>mvn verify -DtestSuite=**/google/search/CHK001_GoogleSearch.java -Dselenium_browser=CH`