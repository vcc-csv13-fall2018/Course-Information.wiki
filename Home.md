## How to Start Every Project in this Class

### Purpose of This Document

This document will show you how to start every exercise or project for this course.

### Fork the Project on GitHub

Before starting any project you must first fork it from GitHub. Go to the class [GitHub Repository](https://github.com/vcc-csv13-fall2018) and find the repository for the assignment you are starting. There should also be a link to it on the Canvas page for each assignment.

Follow this sequence to fork the project and copy the URL for your forked version of the project to import into CLion:

![Assignment Page](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/01_assignment_page.png)
 
Click the **Fork** icon in the upper right to fork the assignment to your own personal repository.

![Fork to your repository](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/02_fork_assignment.png)
 
When asked "Where should we fork this repository?" select your profile.

If all went well, your cloned repository should look like this:

![Forked repository](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/03_forked_assignment.png)

Notice in the upper left hand corner that under the name of your new, forked, repository you'll see `forked from...` and the name of the original assignment repository.

Now, you should copy the clone URL for your forked repository. Click on the **Clone or download** button on the right side, as in the image below:

![Clone your repository](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/04_clone_or_download.png)

Copy this URL into the clipboard by either pressing the highlighted button, or pressing Ctrl-C (Cmd-C on Mac) with the URL selected.

### Import Project from GitHub into CLion

First, start the CLion IDE. If you have did not previously have a project open, you will see the following dialog box.

![Welcome to CLion](https://github.com/https://github.com/vcc-csv13-fall2018/Course-Information.wiki.git-fall2018/Course-Information/wiki/images/welcome_to_clion.png)

To start a project in CLion you import it from GitHub. From the CLion welcome dialog, click "Check out from Version Control" and the select Git.

If you have not already logged into GitHub from this screen click on the logon button in the lower left and logon. Once you've logged on you can type in the name of the project, and CLion will auto-complete the repository name for you. You can also paste the URL from the steps above. Once you have selected the proper repository, click on the **Clone** button.

Next, CLion will ask if you would like to open CMakeLists.txt. You should see something like:

![Checkout from version control](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/05_checkout_from_version_control.png)

Select **Yes**, and you should then see your project opened in CLion. If everything is correct it should look like this:

![Your project in CLion](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/06_CLion_with_project.png)

Next, click on the triangle next to the assignment name (ex01-helloworld in the image above) to expand the project and see its contents.

![Contents of new project](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/07_CLion_project_expanded.png)

Finally, to complete the cloning process and start your work, run the `submodule-init | Debug` run configuration in the upper right of CLion. You will then see the following dialog:

![submodule-init Dialog box](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/08_edit_configuration_dialog.png)

The error at the bottom `Error: Executable is not specified` is completely normal and expected. Press the **Run** button. Next you will see the following dialog box:

![Change Configuration Settings](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/09_change_configurtion_settings.png)

Again, the error message in the dialog is expected and normal. Be sure to select **Continue Anyway** to complete the process.

If everything went as expected you should see text like this in the **Build** tab at the bottom of CLion:

```bash
/Applications/CLion.app/Contents/bin/cmake/bin/cmake --build /Users/allkni/xormasters/ex01-helloworld/cmake-build-debug --target submodule-init -- -j 2
Scanning dependencies of target submodule-init
Submodule 'csv13-lib' (https://github.com/vcc-csv13-fall2018/csv13-lib.git) registered for path 'csv13-lib'
Submodule 'githooks' (https://github.com/vcc-csv13-fall2018/githooks.git) registered for path 'githooks'
Cloning into '/Users/allkni/xormasters/ex01-helloworld/csv13-lib'...
Cloning into '/Users/allkni/xormasters/ex01-helloworld/githooks'...
Submodule path 'csv13-lib': checked out '38203b65eb0e7c82a64d36666a8d1a66586ca1c2'
Submodule path 'githooks': checked out 'e3465eb6fe388efce6c51e97287bcd30cc7eee4d'
Built target submodule-init
```
This process may take a moment to complete, so be patient. When you see the text `Build target submodule-init` the process is complete and all the files necessary to complete the project are downloaded.

You're ready! Now on to the fun! Go back to your forked project page in GitHub and complete the instructions there to finish the assignment