# Git Process

## 01. Fork the repository.

Click the 'fork' button.

![fork](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/04-process/01-fork.png)

Then you will find that you have a personal forked project

![personal-forked](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/04-process/02-person-forked.png)

## 02. Clone your project to local

![clone](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/04-process/03-clone.png)

```bash
$ git clone https://github.com/luoyan35714/TrainingBackend.git
Cloning into 'TrainingBackend'...
remote: Counting objects: 141, done.
remote: Compressing objects: 100% (79/79), done.
remote: Total 141 (delta 25), reused 134 (delta 23), pack-reused 0
Receiving objects: 100% (141/141), 64.26 KiB | 0 bytes/s, done.
Resolving deltas: 100% (25/25), done.
```

## 03. Pull the origin code from center repository's develop branch 

```bash
$ cd TrainingBackend/
$ git remote -v
origin  https://github.com/luoyan35714/TrainingBackend.git (fetch)
origin  https://github.com/luoyan35714/TrainingBackend.git (push)
$ git remote add up_stream https://github.com/AC-MicroServiceClub/TrainingBackend.git
$ git remote -v
origin  https://github.com/luoyan35714/TrainingBackend.git (fetch)
origin  https://github.com/luoyan35714/TrainingBackend.git (push)
up_stream       https://github.com/AC-MicroServiceClub/TrainingBackend.git (fetch)
up_stream       https://github.com/AC-MicroServiceClub/TrainingBackend.git (push)
$ git pull up_stream master
From https://github.com/AC-MicroServiceClub/TrainingBackend
 * branch            master     -> FETCH_HEAD
 * [new branch]      master     -> up_stream/master
Already up-to-date.
```

## 04. Create a new branch named with the feature

```bash
$ git checkout -b feature/showcase-example
Switched to a new branch 'feature/showcase-example'
```

## 05. Do some changes

Changing the content in file system or IDE

## 06. Commit your changes 

```bash
$ git add .
$ git commit -a -m "input your comments here"
[feature/showcase-example 9c46232] input your comments here
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 showcase.md
```

## 07. Pull the origin code from center repository's develop branch and merge to current branch

```bash
$ git pull up_stream master
From https://github.com/AC-MicroServiceClub/TrainingBackend
 * branch            master     -> FETCH_HEAD
Already up-to-date.
$ git merge master
Already up-to-date.
```

## 08. Push the feature branch to remote repository

```bash
$ git push origin feature/showcase-example
fatal: HttpRequestException encountered.
   An error occurred while sending the request.
Username for 'https://github.com': your_user_name
Counting objects: 3, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 284 bytes | 0 bytes/s, done.
Total 3 (delta 1), reused 1 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/luoyan35714/TrainingBackend.git
 * [new branch]      feature/showcase-example -> feature/showcase-example
```

## 09. Create a pull request to merge your branch to center repository's develop branch

Create a pull request.

![create pull request](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/04-process/09-create-pull-request_01.png)

Select the branch which you want to merge at the right side, the branch which you want to merge into at the left side.

![pull request](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/04-process/09-pull-request_02.png)

Add some comments on your pull request to let the reviewer know what you have done.

![pull request comments](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/04-process/09-pull-request_comments_03.png)

## 10. Waiting for administrator review and merge your pull request

Then buy yourself a coffee and waiting for the administrator review and merge your pull request.

![waiting merge](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/04-process/10-waiting_merge.png)

## 11. Done and repeat 03-10 if you have another task.


# How to use git

+ Official document : [《Git pro》](https://git-scm.com/book/en/v2)

+ Online tutorial : [Git教程](https://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)

+ Video Tutorial : (链接: [https://pan.baidu.com/s/16fTDLXgo_B6wg7p5kR5vrQ](https://pan.baidu.com/s/16fTDLXgo_B6wg7p5kR5vrQ) 密码: c14y)

