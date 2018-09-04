# How To Turn In Every Project In This Class

### Purpose of This Document

This document will demonstrate how to turn in assignments that you have forked into your own repository for this class.

### How to turn in every exercise

The first step of turning in your code is to commit your code to GitHub. In CLion, select **VCS -> Git -> Commit Directory...**
or right-click on the project and select **Git -> Commit Directory...**. You should then see a dialog box that looks similar to this: 

![Commit Directory](https://www.github.com/sbcc-cs140-fall2018/Course-information/wiki/images/HowToTurnInEveryProject/01-commit-directory.png)

Along the right side of this dialog box, make sure _Perform code analysis_ and _Check TODO_ are not checked. It doesn't hurt anything
if you don't uncheck them, but it makes the process take longer and doesn't give any useful feedback.

In the _Commit Message_ box, fill in some text that describes the contents of this commit. For example, if you're turning
in the assignment, the your commit message could be `Turning in assignment`. It is **required** that you put some text in this
box.

Once you've entered the commit message, press the **Commit** button on the bottom of the dialog box. If all goes well, you should 
see something like the following, in the _Version Control_ view at the bottom of CLion under the _Console_ tab you should see
text similar to the following:

```sh
10:52:33.500: [ex01-helloworld] git -c core.quotepath=false -c log.showSignature=false commit --only -F /tmp/git-commit-msg-.txt -- src/main.cc
[master 036f08b] Updated header to include my info
 1 file changed, 2 insertions(+), 2 deletions(-)
```

The final step to turning in your code, is to push these changes up to GitHub. Once again click either **File -> VCS -> Git -> Repository -> Push...** or
right-click the project name and select **Git -> Repository -> Push...**. You should see a dialog that looks similar to:

![Push dialog](https://www.github.com/sbcc-cs140-fall2018/Course-information/wiki/images/HowToTurnInEveryProject/02-push-dialog.png)

Make sure that _Run Git hook_ checkbox is checked before pressing the **Push** buttom at the bottom to push your code to GitHub.

If all goes well, then you should see the following in the _Console_ tab of the _Version Control_ view at the bottom: 

```sh
Put something here
```

Once you've completed this step your code will be in the cloud on GitHub in your repository, not the repository for the class. This will allow you to use all your projects later as a portfolio.

#### What can go wrong when you Push

There are a couple of common issues that can occur when doing the push process. 

1. First, you might have copied the wrong URL to clone when importing to CLion. This is a common mistake that is easily fixable. 
Also, the Git hook for push checks if this is the case and won't let you push if it detects this situation. If this has occurred
then you'll see in the _Console_ tab of the _Version Control_ view an error message and link similar to:

```sh
You are trying to push to the assignment's original URL. Please see https://github.com/vcc-csv13-fall2018/Course-Information/wiki/Changing-the-Remote-URL-of-your-Local-Repository for directions on correcting this in eclipse
```

Follow the directions [here](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/Changing-the-Remote-URL-of-your-Local-Repository) at the URL given in the error message to fix the problem. 

2. Second, you might not have set up your Git information yet to allow the Git hook associate your usernames with the code your pushing.
If this happens you can check for a message in the _Console_ tab of _Version Control_ view that looks similar to:

```sh
You need to set your user.email config properly in git. Please see https://github.com/vcc-csv13-fall2018/Course-Information/wiki/Setting-Your-Email-Address-for-Git-Github
```

Again, just follow the [directions](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/Setting-Your-Email-Address-for-Git-Github) given at the link in the message. You should be able to click the link directly from the _Console_ tab.

### Getting the Results

As part of the push Git hook, a build is created on a server out in the cloud and your code is compiled and the GTest target is run
to determine your score for the assignment, sans any points I might assign for style and correctness. You will be emailed the
results to your pipeline email account. The email should look similar to the following, if all goes well:

```
CSV13-EX01-XorMasters-aknight - Build # 1 - Successful:

Started by remote host 184.187.180.241
Building in workspace /var/lib/jenkins/workspace/CSV13-EX01-XorMasters-ahknight
[WS-CLEANUP] Deleting project workspace...
[WS-CLEANUP] Done
Cloning the remote Git repository
Cloning repository https://github.com/XorMasters/ex01-helloworld.git
 > git init /var/lib/jenkins/workspace/CSV13-EX01-XorMasters-ahknight # timeout=10
Fetching upstream changes from https://github.com/XorMasters/ex01-helloworld.git
 > git --version # timeout=10
using GIT_ASKPASS to set credentials 
 > git fetch --tags --progress https://github.com/XorMasters/ex01-helloworld.git +refs/heads/*:refs/remotes/origin/*
 > git config remote.origin.url https://github.com/XorMasters/ex01-helloworld.git # timeout=10
 > git config --add remote.origin.fetch +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git config remote.origin.url https://github.com/XorMasters/ex01-helloworld.git # timeout=10
Fetching upstream changes from https://github.com/XorMasters/ex01-helloworld.git
using GIT_ASKPASS to set credentials 
 > git fetch --tags --progress https://github.com/XorMasters/ex01-helloworld.git +refs/heads/*:refs/remotes/origin/*
 > git rev-parse refs/remotes/origin/master^{commit} # timeout=10
 > git rev-parse refs/remotes/origin/origin/master^{commit} # timeout=10
Checking out Revision 9ee39042de0ee6edcdec94fc67a6b7aa5579459e (refs/remotes/origin/master)
 > git config core.sparsecheckout # timeout=10
 > git checkout -f 9ee39042de0ee6edcdec94fc67a6b7aa5579459e
Commit message: "Updated header info"
First time build. Skipping changelog.
 > git remote # timeout=10
 > git submodule init # timeout=10
 > git submodule sync # timeout=10
 > git config --get remote.origin.url # timeout=10
 > git submodule init # timeout=10
 > git config -f .gitmodules --get-regexp ^submodule\.(.+)\.url # timeout=10
 > git config --get submodule.cs140.url # timeout=10
 > git remote # timeout=10
 > git config --get remote.origin.url # timeout=10
 > git config -f .gitmodules --get submodule.cs140.path # timeout=10
using GIT_ASKPASS to set credentials 
 > git submodule update --init --recursive cs140
 > git config --get submodule.githooks.url # timeout=10
 > git remote # timeout=10
 > git config --get remote.origin.url # timeout=10
 > git config -f .gitmodules --get submodule.githooks.path # timeout=10
using GIT_ASKPASS to set credentials 
 > git submodule update --init --recursive githooks
No emails were triggered.
[CS140-EX01-XorMasters-ahknight] $ /bin/sh -xe /tmp/jenkins6148337080825611997.sh
+ mkdir cmake-build-debug
+ cd cmake-build-debug
+ cmake -DCMAKE_BUILD_TYPE=Debug -G CodeBlocks - Unix Makefiles ../
-- The C compiler identification is GNU 5.4.0
-- The CXX compiler identification is GNU 5.4.0
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Configuring done
-- Generating done
-- Build files have been written to: /var/lib/jenkins/workspace/CSV13-EX01-XorMasters-ahknight/cmake-build-debug
+ cd ../
+ cmake --build cmake-build-debug --target HelloWorld -- -j 2
Scanning dependencies of target project-config
Scanning dependencies of target pre-push-script
[ 40%] Generating ../.git/hooks/pre-push
[ 40%] Generating ../.git/hooks/project.py
[ 40%] Built target pre-push-script
[ 40%] Built target project-config
Scanning dependencies of target pre-commit-script
[ 60%] Generating ../.git/hooks/pre-commit
[ 60%] Built target pre-commit-script
Scanning dependencies of target HelloWorld
[ 80%] Building CXX object CMakeFiles/HelloWorld.dir/src/main.cc.o
[100%] Linking CXX executable bin/HelloWorld
[100%] Built target HelloWorld
+ cmake --build cmake-build-debug --target HelloWorld_GTest -- -j 2
[ 40%] Built target project-config
[ 40%] Built target pre-push-script
[ 60%] Built target pre-commit-script
Scanning dependencies of target HelloWorld_GTest
[ 80%] Building CXX object CMakeFiles/HelloWorld_GTest.dir/src/helloworld_unittest.cc.o
[100%] Linking CXX executable bin/HelloWorld_GTest
[100%] Built target HelloWorld_GTest
+ cd cmake-build-debug/bin/
+ ./HelloWorld_GTest --gtest_output=xml:../../output/results.xml
Running main() from gtest_main.cc
[==========] Running 1 test from 1 test case.
[----------] Global test environment set-up.
[----------] 1 test from HelloWorldTest
[ RUN      ] HelloWorldTest.Positive
[       OK ] HelloWorldTest.Positive (2 ms)

Your unit test score is 20 out of 20
The assignment is worth a total of 25 where the remainder of 5 points
comes from grading related to documentation, algorithms, and other
criteria.

[----------] 1 test from HelloWorldTest (2 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test case ran. (2 ms total)
[  PASSED  ] 1 test.
Recording test results
Performing Post build task...
Match found for :Your unit test score is (\d+) out of (\d+) : True
Logical operation result is TRUE
Running script  : post-build-task.sh ${BUILD_URL}
[CSV13-EX01-XorMasters-ahknight] $ /bin/sh -xe /tmp/jenkins1082413052638530753.sh
+ post-build-task.sh http://ahknight-105.cs.sbcc.edu:8080/job/CSV13-EX01-XorMasters-ahknight/1/
{"_index":"cs140","_type":"builds","_id":"a964RGUBWoVi3XbsgUEC","_version":1,"result":"created","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":1,"_primary_term":1}POST BUILD TASK : SUCCESS
END OF POST BUILD TASK : 0
Email was triggered for: Success
Sending email for trigger: Success
```

If the build failed, or not all tests passed, then the email would contain the console output that should indicate what went wrong. 
If you have any questions about the output, you can email me or direct message me on slack.

You can turn in the assighment as many times as you want. Everytime you push your code, the build will run again and you should
receive an email with the results.

**NOTE** You do not need to anything on Canvas to turn-in your assignment, but your grade will be posted on there so that you can track your progress throughout the term.



