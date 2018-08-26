## The Problem

While pushing your code back to your forked repository, you might see the following error message:

```sh
You need to set your user.email config properly in git. Please see https://github.com/vcc-csv13-fall2018/Course-Information/wiki/Setting-Your-Email-Address-for-Git-Github
```

This is caused by your email address not being set for Git. You should have set this configuration valued during EX00-SetupAccounts, but if you move to a computer system that you have not used before, this configuration will need to be set again. Luckily, the solution is quite simple.

## The Solution

In a terminal on the system where the above error is occurring, issue the following command:

```sh
$ git config user.email your-vcccd-username@vcccd.edu
```

Please be sure to set your email address to your pipeline email address. I use this email address to be able to map your assignment submissions back to you while grading. The process of pushing the submission checks specifically that your email address ends with pipeline.sbcc.edu.

## Checking Which Email Address You're Using

If you're not sure and want to check what email address you are currently configured for, issue the following command:

```sh
$ git config --get user.email
```
