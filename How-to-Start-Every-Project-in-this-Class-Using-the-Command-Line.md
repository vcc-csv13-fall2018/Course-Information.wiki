## Using the Command Line to Start a Project

The following works in any shell on either Linux or Mac OS X. Start by opening a terminal and then create a directory for your project to live. For example, I commonly use my GitHub user name as the name of a folder to held all cloned repositories.

Follow each of the directions in each of the sections below, in order, to set up an assignment and start working on it.

### Create the home directory for all your repositories

To create a directory issue the following command in the terminal:

```bash
$ mkdir githubusername
$ cd githubusername
```

You only need to complete this section for the first project. The directions in the following sections should be completed to set up all subsequent projects

### Clone the repository from GitHub

First, copy the URL for the repository of the forked repository you created in your GitHub account. If you don't remember how to do this, see the directions in HowToStartEveryProject wiki page.

Once you've got that URL in the clipboard, issue the following commands in the terminal. The first command should be issued in the directory you created in the section above.

```bash
$ git clone https://github.com/<githubusername>/cs140-ex01-helloworld.git
Cloning into 'cs140-ex01-helloworld'...
remote: Counting objects: 262, done.
remote: Compressing objects: 100% (166/166), done.
remote: Total 262 (delta 104), reused 232 (delta 81), pack-reused 0
Receiving objects: 100% (262/262), 2.67 MiB | 3.77 MiB/s, done.
Resolving deltas: 100% (104/104), done.
```
After the repository is cloned, you'll also need to initialize and clone the submodules of the assignment. Don't worry about what that means, just issue the following command:

```base
$ cd cs140-ex01-helloworld/
$ git submodule update --init --recursive
Submodule 'cs140' (https://github.com/sbcc-cs140-fall2018/cs140-support-lib.git) registered for path 'cs140'
Submodule 'githooks' (https://github.com/sbcc-cs140-fall2018/githooks.git) registered for path 'githooks'
Cloning into '/Users/allkni/xormasters/cs140-ex01-helloworld/cs140'...
Cloning into '/Users/allkni/xormasters/cs140-ex01-helloworld/githooks'...
Submodule path 'cs140': checked out '38203b65eb0e7c82a64d36666a8d1a66586ca1c2'
Submodule path 'githooks': checked out 'e3465eb6fe388efce6c51e97287bcd30cc7eee4d'
```

### Setting up the project for CLion

Next, you'll want to set up the project files for CLion to read before opening it in CLion. Issue the following command:

```bash
$ cmake . CMakeLists.txt
-- The C compiler identification is AppleClang 9.0.0.9000039
-- The CXX compiler identification is AppleClang 9.0.0.9000039
-- Check for working C compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/cc
-- Check for working C compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working CXX compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++
-- Check for working CXX compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Configuring done
CMake Error at cs140/CMakeLists.txt:14 (add_library):
  No SOURCES given to target: HelloWorldObj
Call Stack (most recent call first):
  CMakeLists.txt:10 (include)


CMake Error at cs140/CMakeLists.txt:11 (add_executable):
  No SOURCES given to target: HelloWorld
Call Stack (most recent call first):
  CMakeLists.txt:10 (include)


-- Build files have been written to: /Users/allkni/xormasters/cs140-ex01-helloworld
```

Don't worry about the errors toward the end. Those are normal, and will be ameliorated in the next section after the project is opened in CLion

### Opening the project in CLion

Finally, from the CLion welcome screen click **Open** and then navigate to the directory where you cloned the project and click the **Open** button. You should then see the project. Follow the rest of the directions for the assignment to add the files to the project. Once you've added these files right-click on the top of the project and select **Reload CMake Project**.