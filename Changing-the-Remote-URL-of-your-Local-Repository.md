## Get the URL of Your Repository

Go to your GitHub account and navigate to the project your are working on. 

1. Select "Clone or download" 
2. Click the clipboard icon

The image below should be helpful:

![Your GitHub Repository](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/your_github_repository.png)

## In CLion

In CLion, go to **VCS -> Git -> Remotes...** and you should see the following screen:

![Remote URL before changing](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/remotes_before_changing.png)

Next click the entry, `origin`, and then press the edit icon. It looks like a pencil. You should see the following dialog:

![Define Remote](https://github.com/vcc-csv13-fall2018/Course-Information/wiki/images/define_remote.png)

Paste the URL you copied from your project and click OK. Click OK again and you should have properly updated your remote URL.

## In a terminal

In a terminal issue the following command in any directory of the project. The first command sets the URL of the remote. The second command merely prints out the result of the previous command, and, while informative, is not required.

```bash
$ git remote set-url origin http://github.com/<your-github-username>/<your-repository-name>.git
$ git remote -v
origin	https://github.com/<your-github-username>/<your-repository-name>.git (fetch)
origin	https://github.com/<your-github-username>/<your-repository-name>.git (push)
```