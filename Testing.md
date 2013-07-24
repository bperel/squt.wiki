Tests on squt allow to check its correct behavior when handling several types of queries. In practice, a series of [sample queries](../blob/master/front-end/querysamples) is processed. A query is considered to be correctly processed if :
* Its parsing doesn't throw any error nor warning
* Its parsing output is identical to the expected one
* Its rendering as a graph doesn't throw any JavaScript error

The tests are made using [qunit](https://github.com/jquery/qunit).

## Manual testing

You can launch squt's tests manually by visiting the [test.html](../blob/master/front-end/test/test.html) page, accessible through [[http://localhost/squt/front-end/test/test.html]] once squt has been installed on your local server.

## Auto testing

squt has been made to allow easy automatic testing from continuous integration servers. The following steps apply for [Jenkins](http://jenkins-ci.org), but similar results can be achieved with other CI tools : 

1. Download and install [PhantomJS](http://phantomjs.org/download.html), a headless Webkit browser.

2. Now, create a new, empty job on Jenkins. What we want here is :
 * Run our test suite, get the Qunit test results and store them in a JUnit-style XML.
 * Make Jenkins read these test results.

In your file system, get into the directory $JENKINS_HOME/jobs/<your new job> and replace the existing config.xml by the one in [front-end/test/ci/config.xml](../blob/master/front-end/test/ci/config.xml) ; then edit it :
* Change the path to squt if necessary in /project/customWorkspace
* In the command which allows to run the tests (in /project/builders/hudson.tasks.Shell/command), adapt the path to PhantomJS, and once again the installation directory of squt if necessary.

That's it ! You can now run the tests for Jenkins ! Adapt the job configuration if you wish, for instance, to run the tests each time a change is pushed on squt's GitHub repository.