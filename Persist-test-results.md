GitHub has a feature called [GitHubPages](https://pages.github.com) using which we can host any web pages. 

Any HTML pages pushed to "gh-pages" branch of a GitHub repository can be accessed using the URL - **http://\<Git UserName\>.github.io/\<Repository Name\>** (Eg: [http://ravikalla.github.io/online-bank](http://ravikalla.github.io/online-bank/extent-report.html))

Application build happens in [TravisCI](https://travis-ci.org/ravikalla/online-bank) ![Build Status](https://travis-ci.org/ravikalla/online-bank.svg?branch=master) and the test reports are generated in the same TravisCI server before the build.

These test reports are uploaded to "[gh-pages](https://github.com/ravikalla/online-bank/tree/gh-pages)" branch in [Online-Bank](https://github.com/ravikalla/online-bank) project.

<img src="https://github.com/ravikalla/images/blob/master/online-bank/gh-pages-branch.png" width="30%" height="30%">

In the file [.travis.yml](https://github.com/ravikalla/online-bank/blob/master/.travis.yml#L14), it is configured to push the test reports to "[gh-pages](https://github.com/ravikalla/online-bank/tree/gh-pages)" branch.

So, you can access test reports generated in TravisCI server using below links -

1. Extent Report that has Cucumber Test Results - [https://ravikalla.github.io/online-bank/extent-report.html](https://ravikalla.github.io/online-bank/extent-report.html)

<img src="https://github.com/ravikalla/images/blob/master/online-bank/ExtentReport1.png" width="50%" height="50%">

<img src="https://github.com/ravikalla/images/blob/master/online-bank/ExtentReport2.png" width="50%" height="50%">

<img src="https://github.com/ravikalla/images/blob/master/online-bank/ExtentReport3.png" width="50%" height="50%">

2. Cucumber Native Test Results - [https://ravikalla.github.io/online-bank/cucumber/cucumber-html-report](https://ravikalla.github.io/online-bank/cucumber/cucumber-html-report)

<img src="https://github.com/ravikalla/images/blob/master/online-bank/CucumberReport.png" width="50%" height="50%">

3. JaCoCo Report for code coverage - [https://ravikalla.github.io/online-bank/site/jacoco](https://ravikalla.github.io/online-bank/site/jacoco)

<img src="https://github.com/ravikalla/images/blob/master/online-bank/JaCoCoReport.png" width="80%" height="80%">