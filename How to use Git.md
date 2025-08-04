# 1.Git 是什么

Linus花了两周时间自己用C写了一个==分布式==版本控制系统，这就是Git！

**集中式版本控制器：CVS及SVN**

CVS作为最早的开源而且免费的集中式版本控制系统，直到现在还有不少人在用。由于CVS自身设计的问题，会造成提交文件不完整，版本库莫名其妙损坏的情况。同样是开源而且免费的SVN修正了CVS的一些稳定性问题，是目前用得最多的集中式版本库控制系统。

<img src="./How to use Git.assets/image-20250727161820126.png" alt="image-20250727161820126" style="zoom:50%;" />

集中式版本控制系统，版本库是集中存放在中央服务器的，而干活的时候，用的都是自己的电脑，所以要先从中央服务器取得最新的版本，然后开始干活，干完活了，再把自己的活推送给中央服务器。中央服务器就好比是一个图书馆，你要改一本书，必须先从图书馆借出来，然后回到家自己改，改完了，再放回图书馆。最大的毛病就是必须联网才能工作，受到网速制约，且如果中央服务器要是出了问题，所有人都没法干活了。

**分布式版本控制器：Git**

Git有强大的分支管理

<img src="./How to use Git.assets/image-20250720194815328.png" alt="image-20250720194815328" style="zoom:50%;" />

分布式版本控制系统没有“中央服务器”，每个人的电脑上都是一个完整的版本库，这样，你工作的时候，就不需要联网了，因为版本库就在你自己的电脑上。既然每个人电脑上都有一个完整的版本库，那多个人如何协作呢？比方说你在自己电脑上改了文件A，你的同事也在他的电脑上改了文件A，这时，你们俩之间只需把各自的修改推送给对方，就可以互相看到对方的修改了。相比之下，其安全性要更高，因为每个人电脑里都有完整的版本库，某一个人的电脑坏掉了不要紧，随便从其他人那里复制一个就可以了。

在实际使用分布式版本控制系统的时候，其实很少在两人之间的电脑上推送版本库的修改，因为可能你们俩不在一个局域网内，两台电脑互相访问不了，也可能今天你的同事病了，他的电脑压根没有开机。因此，分布式版本控制系统通常也有一台充当“中央服务器”的电脑，但这个服务器的作用仅仅是用来方便“交换”大家的修改，没有它大家也一样干活，只是交换修改不方便而已。

------



# 2.安装Git

## 2.1在Linux上安装Git

首先，你可以试着输入`git`，看看系统有没有安装Git：

```plain
$ git
The program 'git' is currently not installed. You can install it by typing:
$ sudo apt-get install git
```

如果是其他Linux版本，请参考发行版说明，例如，RedHat Linux可以通过命令`sudo yum install git`安装。没有包管理器的发行版可以自行[下载源码](https://github.com/git/git)编译安装，仅适合老鸟。

## 2.2 在macOS上安装Git

如果你正在使用Mac做开发，有两种安装Git的方法。

一是先安装包管理器[Homebrew](https://brew.sh/)，然后通过Homebrew安装Git（推荐）：

```plain
$ brew install git
```



第二种方法更简单，但需要下载一个巨大的XCode。直接从AppStore安装Xcode，Xcode集成了Git，不过默认没有安装，你需要运行Xcode，选择菜单“Xcode”->“Preferences”，在弹出窗口中找到“Downloads”，选择“Command Line Tools”，点“Install”就可以完成安装了。

![install-git-by-xcode](./How to use Git.assets/xcode.jpg)

## 2.3 在Windows上安装Git

在Windows上使用Git，也有两种安装方法。

第一种是直接从Git官网直接[下载安装程序](https://git-scm.com/downloads/win)，然后按默认选项安装即可。安装完成后，在开始菜单里找到“Git”->“Git Bash”，蹦出一个类似命令行窗口的东西，就说明Git安装成功。

![install-git-on-windows](./How to use Git.assets/win.jpg)

第二种是先安装一个包管理器，推荐[Scoop](https://scoop.sh/)，然后在PowerShell中通过以下命令安装Git：

```plain
C:\> scoop install git
```

安装完成后，在PowerShell下运行命令`git -v`显示Git版本

使用包管理器安装Git只需一条命令，且升级非常方便。Debian/Ubuntu Linux的APT、macOS的Homebrew、Windows的Scoop在命令行下的安装、升级、卸载命令都是类似的，例如，升级Git，三种包管理器对应的命令分别是：

- `sudo apt update git`
- `brew update git`
- `scoop update git`

可以说熟悉一种包管理器的用法后，在其他平台也可迅速上手，推荐使用。

## 2.4 配置Git

安装好Git后，还需要最后一步设置，在命令行输入：

```plain
$ git config --global user.name "Your Name"
$ git config --global user.email "email@example.com"
```

因为Git是分布式版本控制系统，所以，每个机器都必须自报家门：你的名字和Email地址。

注意`git config`命令的`--global`参数，用了这个参数，表示你这台机器上所有的Git仓库都会使用这个配置，当然也可以对某个仓库指定不同的用户名和Email地址。

------



# 3. 创建版本库

版本库又名仓库（Repository），你可以简单理解成一个目录，这个目录里面的所有文件都可以被Git管理起来，每个文件的修改、删除，Git都能跟踪，以便任何时刻都可以追踪历史，或者在将来某个时刻可以“还原”。

> - 所有的版本控制系统，其实只能跟踪文本文件的改动，比如TXT文件，网页，所有的程序代码等等
> - 而图片、视频这些二进制文件，虽然也能由版本控制系统管理，但没法跟踪文件的变化，只能把二进制文件每次改动串起来，也就是只知道图片从100KB改成了120KB，但到底改了啥，版本控制系统不知道，也没法知道。
> - Microsoft的Word格式是二进制格式，因此，版本控制系统是没法跟踪Word文件的改动的
> - 因为文本是有编码的，比如中文有常用的GBK编码，日文有Shift_JIS编码，如果没有历史遗留问题，强烈建议使用标准的`UTF-8`编码，所有语言使用同一种编码，既没有冲突，又被所有平台所支持。
> - 使用Windows的童鞋要特别注意：千万不要使用Windows自带的**记事本**编辑任何文本文件。原因是Microsoft开发记事本的团队使用了一个非常弱智的行为来保存UTF-8编码的文件，他们自作聪明地在每个文件开头添加了0xefbbbf（十六进制）的字符，你会遇到很多不可思议的问题，比如，网页第一行可能会显示一个“?”，明明正确的程序一编译就报语法错误，等等，都是由记事本的弱智行为带来的。建议你下载[Visual Studio Code](https://code.visualstudio.com/)代替记事本，不但功能强大，而且免费！

创建方法如下：

1.  合适地方创建文件夹

   ```bash
   $ mkdir learngit
   $ cd learngit 
   $ pwd # 命令用于显示当前目录
   /Users/michael/learngit
   ```

   ※注意：如果你使用Windows系统，为了避免遇到各种莫名其妙的问题，请确保目录名（包括父目录）不包含中文。

2. `init`初始化仓库

   ```bash
   $ git init
   Initialized empty Git repository in /Users/michael/learngit/.git/
   ```

   目录下多了一个`.git`的目录，这个目录是Git来跟踪管理版本库的，没事千万不要手动修改这个目录里面的文件，不然改乱了，就把Git仓库给破坏了。如果你没有看到`.git`目录，那是因为这个目录默认是隐藏的，用`ls -ah`命令就可以看见。

3. 把文件添加到版本库

   ```bash
   git add <file name> # 需要带文件格式后缀
   # git add . # 将所有改动过的文件放入暂存区
   git commit -m "wrote a file" #-m后面输入的是本次提交的说明，可以输入任意内容，当然最好是有意义的，这样你就能从历史记录里方便地找到改动记录
   ```

------



# 4. 时光穿梭机

Git的版本回退速度非常快，因为Git在内部有个指向当前版本的`HEAD`指针，当你回退版本的时候,指针更改指向就要好了。

`git status`命令可以让我们时刻掌握仓库当前的状态,如当前处于哪个分支，工作区的什么文件被修改了，暂存区有没有内容等待提交等。

`git diff <filename>`顾名思义就是查看difference，可以查看某个文件发生了什么改动。

| 命令                          | 比较的对象                      | 使用场景                        |
| ----------------------------- | ------------------------------- | ------------------------------- |
| `git diff readme.txt`         | 工作区 vs 暂存区                | 查看还没 `add` 的更改           |
| `git diff HEAD -- readme.txt` | 工作区 vs 最近一次提交 (`HEAD`) | 查看全部更改（包括已 `add` 的） |

## 4.1 版本回退

`git log`命令显示从最近到最远的提交日志，如果嫌输出信息太多，看得眼花缭乱的，可以试试加上`--pretty=oneline`参数。其中的`commit id`（版本号），和SVN不一样，Git的`commit id`不是1，2，3……递增的数字，而是一个SHA1计算出来的一个非常大的数字，用十六进制表示。



要想回退Git必须知道当前版本是哪个版本，在Git中，用`HEAD`表示当前版本，上一个版本就是`HEAD^`，上上一个版本就是`HEAD^^`，当然往上100个版本写100个`^`比较容易数不过来，所以写成`HEAD~100`。

要把版本回退到上一个版本，用`reset`:

```bash
$ git reset --hard HEAD^
```

`--hard`会回退到上个版本的已提交(commit)状态，而`--soft`会回退到上个版本的未提交状态，`--mixed`会回退到上个版本已添加但未提交的状态。

当回退版本后，`git log`会查看不到回退前的最新那个提交了，想再回去，只要命令行窗口还没有被关掉，可以顺着找到那个版本的commit id后执行：`git reset --hard <commit id>`.版本号没必要写全，前几位就可以了，Git会自动去找。当然也不能只写前一两位，因为Git可能会找到多个版本号，就无法确定是哪一个了。

如果命令行窗口也关了，可以用命令`git reflog`（每一次命令的记录）找到当时最新版本的`commit id`。

## 4.2 工作区和暂存区

Git和其他版本控制系统如SVN的一个不同之处就是有暂存区的概念

- **工作区（Working Directory）**

  一个文件夹或者目录，通常是有`.git`文件维护的文件夹

- **版本库（Repository）**

  工作区一个隐藏目录`.git`。Git的版本库里存了很多东西，其中最重要的就是称为stage（或者叫index）的暂存区，还有Git为我们自动创建的第一个分支`master`，以及指向`master`的一个指针叫`HEAD`。

  ![git-repo](./How to use Git.assets/repo.png)

  第一步是用`git add`把文件添加进去，实际上就是把文件修改添加到暂存区；

  第二步是用`git commit`提交更改，实际上就是把暂存区的所有内容提交到当前分支。

  一旦提交后，如果你又没有对工作区做任何修改，那么工作区就是“干净”的。(此时暂存区为空)

  ```bash
  $ git status
  On branch master
  nothing to commit, working tree clean
  ```

  

## 4.3 管理修改

为什么Git比其他版本控制系统设计得优秀，因为Git**跟踪并管理的是修改，而非文件**。每次修改，如果不用`git add`到暂存区，那就不会加入到`commit`中。

## 4.4 撤销修改

tips: `git status`查看状态时也会给出一些命令的提示

```bash
$ git checkout -- <filename> # git checkout -- file命令中的--很重要，没有--，就变成了“切换到另一个分支”的命令
```

- 将文件在**工作区的修改全**部撤销。

  - 如果修改后还没被放到暂存区，那么撤销当前工作区修改会让文件回到与上一个提交的版本库一样的状态。

  - 如果修改已经添加到暂存区，然后又对工作区做了修改，那么工作区撤销修改后会回到添加暂存区后的状态。

    总之，就是让这个文件**回到最近一次`git commit`或`git add`时的状态**。

```bash
$ git reset HEAD <filename>
```

- 可以**将暂存区的修改撤销掉（unstage）**，重新放回工作区。撤销后暂存区是干净的，工作区有修改。然后再像上面那样撤销工作区的修改。`git reset`命令既可以回退版本，也可以把暂存区的修改回退到工作区。`HEAD`表示最新的版本。

- 假设不仅add到了暂存区还commit到了版本库，那么只能参考[版本回退](##版本回退)了。

  

## 4.5 删除文件

与`git add`逻辑类似，当工作区进行了文件的添加或删除，都要告诉版本库以进行同步。当执行了如`rm <filename>`的删除工作区文件的操作后，Git知道你删除了文件，因此，工作区和版本库就不一致了，`git status`命令会立刻告诉你哪些文件被删除了。要将版本库的进行同步：

```bash
$ git rm <filename> # 注意有个git
$ git commit -m "remove file"
```

> - 先手动删除文件，然后使用`git rm <file>`和`git add<file>`效果是一样的。
> - 如果文件是意外误删，因为版本库中有记录，可以`git checkout -- <filename>`恢复
> - `git checkout`其实是用版本库里的版本替换工作区的版本，无论工作区是修改还是删除，都可以“一键还原”。但是从来没有被添加进版本库就被删除的文件是无法恢复的。
> - 只能恢复到版本库中的版本，如果最近一次提交后还有改动，那么这些改动无法被找回。

------



# 5. 远程仓库

本地Git仓库和GitHub仓库之间的传输是通过SSH加密的，所以，需要一点设置：

1. 创建SSH Key。在用户主目录下，看看有没有`.ssh`目录，如果有，再看看这个目录下有没有`id_rsa`和`id_rsa.pub`这两个文件，如果已经有了，可直接跳到下一步。如果没有，打开Shell（Windows下打开Git Bash），创建SSH Key：

   ```bash
   $ ssh-keygen -t rsa -C "youremail@example.com"
   ```

   你需要把邮件地址换成你自己的邮件地址，然后一路回车，使用默认值即可，由于这个Key也不是用于军事目的，所以也无需设置密码。如果一切顺利的话，可以在用户主目录里找到`.ssh`目录，里面有`id_rsa`和`id_rsa.pub`两个文件，这两个就是SSH Key的秘钥对，`id_rsa`是私钥，不能泄露出去，`id_rsa.pub`是公钥，可以放心地告诉任何人。

2. 登陆GitHub，打开“Account settings”，“SSH Keys”页面：

   点“Add SSH Key”，填上任意Title，在Key文本框里粘贴`id_rsa.pub`文件的内容：

   ![github-addkey-1](./How to use Git.assets/add-key.png)

为什么GitHub需要SSH Key呢？因为GitHub需要识别出你推送的提交确实是你推送的，而不是别人冒充的，而Git支持SSH协议，所以，GitHub只要知道了你的公钥，就可以确认只有你自己才能推送。

当然，GitHub**允许你添加多个Key**。假定你有若干电脑，你一会儿在公司提交，一会儿在家里提交，只要把每台电脑的Key都添加到GitHub，就可以在每台电脑上往GitHub推送了。

最后友情提示，在GitHub上免费托管的Git仓库，任何人都可以看到喔（但只有你自己才能改）。所以，不要把敏感信息放进去。

如果你不想让别人看到Git库，有两个办法，一个是交点保护费，让GitHub把公开的仓库变成私有的，这样别人就看不见了（不可读更不可写）。另一个办法是自己动手，搭一个Git服务器，因为是你自己的Git服务器，所以别人也是看不见的。这个方法我们后面会讲到的，相当简单，公司内部开发必备。

## 5.1 添加远程库

已经在本地创建了一个Git仓库后，又想在GitHub创建一个Git仓库，并且让这两个仓库进行**远程同步**，这样，GitHub上的仓库既可以作为**备份**，又可以让其他人通过该仓库来**协作**。

首先在Github上“Create a new repo”然后“Create repository”创建**远程仓库**。

要当前**工作区关联远程仓库**，cd到工作区目录下执行：

```bash
$ git remote add origin git@github.com:<usr_name>/<repo_name>.git # repo_name 可以包含/，但是开头和结尾不能是/
```

- `<usr_name>`是Github用户名，即使填错了关联其他人的仓库也没有问题，因为SSH Key公钥不在人家的账户列表中，是无法推送的。
- 添加后，远程库的名字就是`origin`，这是Git默认的叫法，也可以改成别的，但是`origin`这个名字一看就知道是远程库。

下一步，就可以把**本地库的所有内容推送到远程库**上：

```bash
$ git push -u origin master # 有的主分支名为main
```

- 由于远程库是空的，我们第一次推送`master`分支时，加上了`-u`参数，Git不但会把本地的`master`分支内容推送的远程新的`master`分支，还会把本地的`master`分支和远程的`master`分支关联起来。在推送一次后，命令可以直接用`$ git push origin master`即可。

> ### SSH警告
>
> 当你第一次使用Git的`clone`或者`push`命令连接GitHub时，会得到一个警告：
>
> ```bash
> The authenticity of host 'github.com (xx.xx.xx.xx)' can't be established.
> RSA key fingerprint is xx.xx.xx.xx.xx.
> Are you sure you want to continue connecting (yes/no)?
> ```
>
> 
>
> 这是因为Git使用SSH连接，而SSH连接在第一次验证GitHub服务器的Key时，需要你确认GitHub的Key的指纹信息是否真的来自GitHub的服务器，输入`yes`回车即可。
>
> Git会输出一个警告，告诉你已经把GitHub的Key添加到本机的一个信任列表里了：
>
> ```plain
> Warning: Permanently added 'github.com' (RSA) to the list of known hosts.
> ```
>
> 
>
> 这个警告只会出现一次，后面的操作就不会有任何警告了。
>
> 如果你实在担心有人冒充GitHub服务器，输入`yes`前可以对照[GitHub的RSA Key的指纹信息](https://help.github.com/articles/what-are-github-s-ssh-key-fingerprints/)是否与SSH连接给出的一致。

## 5.2 删除远程库

如果添加的时候地址写错了，或者就是想删除远程库，可以用`git remote rm <name>`命令。使用前，建议先用`git remote -v`查看远程库信息：

```bash
$ git remote -v
origin  git@github.com:<usr_name>/<repo_name>.git (fetch)
origin  git@github.com:<usr_name>/<repo_name>.git (push)
# 然后，根据名字删除，比如删除origin：
$ git remote rm origin
```

此处的“删除”其实是**解除了本地和远程的绑定关系，并不是物理上删除了远程库**。远程库本身并没有任何改动。要真正删除远程库，需要登录到GitHub，在后台页面找到删除按钮再删除。

## 5.3从远程库克隆

前面是先有本地库，后有远程库去关联远程库。假设我们从零开发，那么最好的方式是先创建远程库，然后，从远程库克隆。

```bash
$ git clone git@github.com:<usr_name>/<repo_name>.git # ssh
```

GitHub给出的地址不止一个，还可以用`https://github.com/<usr_name>/<repo_name>.git`这样的地址。实际上，Git支持多种协议，默认的`git://`使用`ssh`（速度快），但也可以使用`https`等其他协议。

使用`https`除了速度慢以外，还有个最大的麻烦是每次推送都必须输入口令，但是在某些只开放`http`端口的公司内部就无法使用`ssh`协议而只能用`https`。

------



# 6. 分支管理

分支在实际中有什么用呢？假设你准备开发一个新功能，但是需要两周才能完成，第一周你写了50%的代码，如果立刻提交，由于代码还没写完，不完整的代码库会导致别人不能干活了。如果等代码全部写完再一次提交，又存在丢失每天进度的巨大风险。

现在有了分支，就不用怕了。你创建了一个属于你自己的分支，别人看不到，还继续在原来的分支上正常工作，而你在自己的分支上干活，想提交就提交，直到开发完毕后，再一次性合并到原来的分支上，这样，既安全，又不影响别人工作。

## 6.1 创建与合并分支

> 查看分支：`git branch` 默认本地分支，可选-r查看远程分支，-a 查看所有分支（远程+本地）
>
> 创建分支：`git branch <branch_name>`
>
> 切换分支：`git checkout <branch_name>`或者`git switch <branch_name>`
>
> 创建+切换分支：`git checkout -b <branch_name>`或者`git switch -c <branch_name>`
>
> 合并某分支到当前分支：`git merge <branch_name>`
>
> 删除分支：`git branch -d <name>`



每次提交，Git都把它们串成一条时间线，这条时间线就是一个分支。截止到目前，只有一条时间线，在Git里，这个分支叫主分支，即`master`分支。`HEAD`严格来说不是指向提交，而是指向`master`，`master`才是指向提交的，所以，`HEAD`指向的就是当前分支。

一般开始时，`master`分支是一条线，Git用`master`指向最新的提交，再用`HEAD`指向`master`，就能确定当前分支，以及当前分支的提交点：

<img src="./How to use Git.assets/image-20250731211604426.png" alt="image-20250731211604426" style="zoom:50%;" />

每次提交会使`master`向前移动，分支线也会越来越长。

当创建新分支如`dev`，Git会创建一个叫dev的指针，指向与master相同的提交，再将HEAD指向dev，就表示当前分支在dev上。

<img src="./How to use Git.assets/image-20250731213854512.png" alt="image-20250731213854512" style="zoom: 50%;" />

不过，从现在开始，对工作区的修改和提交就是针对`dev`分支了，比如新提交一次后，`dev`指针往前移动一步，而`master`指针不变：

<img src="./How to use Git.assets/image-20250731220425435.png" alt="image-20250731220425435" style="zoom:50%;" />

假如我们在`dev`上的工作完成了，就可以把`dev`合并到`master`上。Git怎么合并呢？最简单的方法，就是直接把`master`指向`dev`的当前提交，就完成了合并：

<img src="./How to use Git.assets/image-20250731220638266.png" alt="image-20250731220638266" style="zoom:50%;" />

合并完分支后，甚至可以删除`dev`分支。删除`dev`分支就是把`dev`指针给删掉，删掉后，我们就剩下了一条`master`分支：

<img src="./How to use Git.assets/image-20250731220901946.png" alt="image-20250731220901946" style="zoom:50%;" />

实际操作时：

1. 创建`dev`分支，然后切换到`dev`分支

   ```bash
   $ git checkout -b dev
   # git checkout命令加上-b参数表示创建并切换，
   # 相当于以下两条命令：
   $ git branch dev
   $ git checkout dev
   ```

2. 在dev分支做一些修改后的提交（git add, git commit）

3. `dev`分支的工作完成，我们就可以切换回`master`分支：

   ```bash
   $ git checkout master
   ```

   切换回`master`分支后，再查看一个刚在dev上做的修改，会发现修改内容不见了。因为那个提交是在`dev`分支上，而`master`分支此刻的提交点并没有变：

   <img src="./How to use Git.assets/image-20250731224205518.png" alt="image-20250731224205518" style="zoom:50%;" />

   > 注意到切换分支使用`git checkout <branch>`，而前面讲过的撤销修改则是`git checkout -- <file>`，同一个命令，有两种作用，确实有点令人迷惑。
   >
   > 实际上，切换分支这个动作，用`switch`更科学。因此，最新版本的Git提供了新的`git switch`命令来切换分支：
   >
   > ```bash
   > $ git switch -c dev # -c 即 --create 
   > ```
   >
   > 创建并切换到新的`dev`分支，可以使用：
   >
   > ```bash
   > $ git switch master
   > ```
   >
   > **※切换分支的前提：当前工作区是「干净的」，即没有未提交的修改（或它能成功自动合并）。**

4. 把`dev`分支的工作成果合并到`master`分支上：

   ```bash
   $ git merge dev # 将dev分支合并到当前分支
   Updating d46f35e..b17d20e
   Fast-forward
   ```

   注意到上面的`Fast-forward`信息，Git告诉我们，这次合并是“快进模式”，也就是直接把`master`指向`dev`的当前提交，所以合并速度非常快。当然，也不是每次合并都能`Fast-forward`，我们后面会讲其他方式的合并。

5. 合并完成后，就可以放心地删除`dev`分支了：

   ```bash
   $ git branch -d dev
   Deleted branch dev (was b17d20e).
   ```

## 6.2 解决冲突

如果分别在`master`和`dev`分支上有不同的提交：
<img src="./How to use Git.assets/image-20250801104107648.png" alt="image-20250801104107648" style="zoom:50%;" />



这种情况下，Git无法执行`merge`的“快速合并”，只能试图把各自的修改合并起来，但这种合并就可能会有冲突，如两个分支的新增内容不同。这时需要**手动解决冲突后再提交**（在当前分支选择如何保留来自两个分支的信息，合并时的分支指向master，因此修改的是master分支的内容，dev中的保持不变，如dev也想要同步master的更改，可以切换到dev分支再做一次merge），`git status`也可以告诉我们冲突的文件。Git用`<<<<<<<`，`=======`，`>>>>>>>`标记出不同分支的内容，如：

```bash
Git is a distributed version control system.
Git is free software distributed under the GPL.
Git has a mutable index called stage.
Git tracks changes of files.
<<<<<<< HEAD # 当前指向master分支
Creating a new branch is quick & simple.
=======
Creating a new branch is quick AND simple.
>>>>>>> dev
```

解决冲突后无需重新`merge`，直接`add`+`commit`即可。然后分支情况为：

<img src="./How to use Git.assets/image-20250801113319951.png" alt="image-20250801113319951" style="zoom:50%;" />

用带参数的`git log`也可以看到分支的合并情况(这个情况下由于没有执行到fast forward模式，因此会保留分支的合并信息)，如：

```bash
$ git log --graph --pretty=oneline --abbrev-commit
*   cf810e4 (HEAD -> master) conflict fixed
|\  
| * 14096d0 (dev) AND simple
* | 5dc6824 & simple
|/  
* b17d20e branch test
* d46f35e (origin/master) remove test.txt

```

最后完成合并了，删除dev分支：`$ git branch -d dev`

## 6.3 分支管理策略

合并分支时，默认情况下Git会用`Fast forward`模式，但这种模式下，删除分支后，会丢掉分支信息。

强制禁用`Fast forward`模式，Git就会在merge时生成一个新的commit，这样，从分支历史上就可以看出分支信息。

```bash
$ git merge --no-ff -m "merge with no-ff" dev # --no-ff参数，表示禁用Fast forward
```

因为本次合并会创建一个新的commit，所以加上`-m`参数，把commit描述写进去。

### Fast-Forward 模式合并

该模式是默认行为，如果你当前分支落后于另一个分支，Git 可以简单地把当前分支“快进”到目标分支的位置，无需创建新提交。

```bash
# 初始状态
A---B---C  (master)
           \
            D---E  (dev)

# master 尚未前进，dev 基于 master 开发

# 切换到 master 并执行：
git merge dev

# 如果 master 没有额外提交，Git 会快进 master 到 dev 的位置：
A---B---C---D---E  (master, dev)

```

###  Non-Fast-Forward模式合并

```bash
# 初始状态
A---B---C  (master)
           \
            D---E  (dev)

# 执行：
git merge --no-ff dev

# 会创建一个新的合并提交 M
A---B---C-----------M  (master)
           \       /
            D-----E  (dev)
# 此时即使删去dev分支，记录里也会有这种树状结构提示有过分支合并
```

| 模式               | 是否创建新提交 | 历史线性 | 是否保留分支结构   | 推荐场景                           |
| ------------------ | -------------- | -------- | ------------------ | ---------------------------------- |
| Fast-Forward       | 否             | 是       | 否（看不出来合并） | 小型变更、单人开发                 |
| Non-FF (`--no-ff`) | ✅ 是           | 否       | ✅ 是               | 多人协作、大项目，清晰记录功能合并 |

| 情况                       | 是否 FF 合并 | 是否会有冲突 | 是否有合并提交 |
| -------------------------- | ------------ | ------------ | -------------- |
| master 落后于 feature      | ✅ 是         | ❌ 否         | ❌ 否           |
| master 和 feature 都有提交 | ❌ 否         | ✅ 有可能     | ✅ 会有         |

### 分支策略

在实际开发中，我们应该按照几个基本原则进行分支管理：

首先，`master`分支应该是非常稳定的，也就是仅用来发布新版本，平时不能在上面干活；

干活都在`dev`分支上，也就是说，`dev`分支是不稳定的，到某个时候，比如1.0版本发布时，再把`dev`分支合并到`master`上，在`master`分支发布1.0版本；

你和你的小伙伴们每个人都在`dev`分支上干活，每个人都有自己的分支，时不时地往`dev`分支上合并就可以了。

所以，团队合作的分支看起来就像这样：

![git-br-policy](./How to use Git.assets/branches.png)

## 6.4 Bug分支

软件开发中，bug就像家常便饭一样。有了bug就需要修复，在Git中，由于分支是如此的强大，每个bug都可以通过一个新的临时分支来修复，修复后，合并分支，然后将临时分支删除。

当接到一个修复一个代号101的bug的任务时，很自然地，你想创建一个分支`issue-101`来修复它，但是，等等，当前正在`dev`上进行的工作还没有提交：

```bash
$ git status
On branch dev
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   hello.py

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   readme.txt
```

并不是你不想提交，而是工作只进行到一半，还没法提交，预计完成还需1天时间。但是，必须在两个小时内修复该bug，而切换分支的前提是工作区干净无未提交的修改，怎么办？

1. 幸好，Git还提供了一个`stash`功能，可以把当前工作现场“储藏”起来，等以后恢复现场后继续工作

   ```bash
   $ git stash
   Saved working directory and index state WIP on dev: f52c633 add merge
   ```

   现在，用`git status`查看工作区，就是干净的（除非有没有被Git管理的文件），因此可以放心地创建分支来修复bug。

2. 然后确定要在哪个分支上修复bug，假定需要在`master`分支上修复，就从`master`创建临时分支：

   ```bash
   $ git switch master
   Switched to branch 'master'
   Your branch is ahead of 'origin/master' by 6 commits. # 本地版本库比远程库多6个提交
     (use "git push" to publish your local commits)
   
   $ git switch -c issue-101
   Switched to a new branch 'issue-101'
   ```

3. 修复bug后`add`+`commit`

4. 修完后切换到`master`分支，并完成合并，最后删除`issue-101`分支

   ```bash
   $ git switch master
   $ git merge --no-ff -m "merged bug fix 101" issue-101
   Merge made by the 'recursive' strategy.
   $ git branch -d issue-101
   ```

5. 接着回`dev`分支恢复现场继续干活

   ```bash
   $ git switch dev
   Switched to branch 'dev'
   
   $ git status
   On branch dev
   nothing to commit, working tree clean
   ```

   工作区是干净的，刚才的工作现场存到哪去了？用`git stash list`命令看看：

   ```bash
   $ git stash list
   stash@{0}: WIP on dev: f52c633 add merge
   ```

   工作现场还在，Git把`stash`内容存在某个地方了，但是需要恢复一下，有两个办法：

   - 用`git stash apply`恢复，但是恢复后，`stash`内容并不删除，需要用`git stash drop`来删除

   - 用`git stash pop`，恢复的同时把`stash`内容也删了

     ```bash
     $ git stash pop
     On branch dev
     Changes to be committed:
       (use "git reset HEAD <file>..." to unstage)
     
     	new file:   hello.py
     
     Changes not staged for commit:
       (use "git add <file>..." to update what will be committed)
       (use "git checkout -- <file>..." to discard changes in working directory)
     
     	modified:   readme.txt
     
     Dropped refs/stash@{0} (5d677e2ee266f39ea296182fb2354265b91b3b2a)
     ```

   再用`$ git stash list`查看就看不到任何内容了。且可以多次`stash`(如在修复101bug时又来一个更紧急的)，恢复的时候，先用`git stash list`查看，然后恢复指定的`stash`，用命令：

   ```bash
   $ git stash pop stash@{0}
   ```

> 在`master`分支上修复了bug后，要想一想，`dev`分支是早期从`master`分支分出来的，所以，这个bug其实在当前`dev`分支上也存在。
>
> 那怎么在`dev`分支上修复同样的bug？重复操作一次，提交不就行了？其实有更简便的方法：
>
> 同样的bug，要在`dev`上修复，我们只需要把`4c805e2 fix bug 101`这个提交所做的修改“复制”到`dev`分支。注意：我们只想复制`4c805e2 fix bug 101`这个提交所做的修改，并不是把整个`master`分支merge过来。
>
> 为了方便操作，Git专门提供了一个`git cherry-pick <commit_id>`命令，让我们能**复制一个特定的提交到当前分支**：
>
> ```bash
> $ git branch # 查看当前分支确定为dev
> * dev
>   master
> $ git cherry-pick 4c805e2 # commit id
> [master 1d4b803] fix bug 101
>  1 file changed, 1 insertion(+), 1 deletion(-)
> ```
>
> Git自动给`dev`分支做了一次提交，注意这次提交的commit是并不同于`master`的`4c805e2`，因为这两个commit只是改动相同，但确实是两个不同的commit。用`git cherry-pick`，我们就不需要在`dev`分支上手动再把修bug的过程重复一遍。
>
> **※**有些聪明的童鞋会想了，既然可以在`master`分支上修复bug后，在`dev`分支上可以“重放”这个修复过程，那么直接在`dev`分支上修复bug，然后在`master`分支上“重放”行不行？当然可以，不过你仍然需要`git stash`命令保存现场，才能从`dev`分支切换到`master`分支。

## 6.5 Feature分支

软件开发中，总有无穷无尽的新的功能要不断添加进来。添加一个新功能时，肯定不希望因为一些实验性质的代码，把主分支搞乱了，所以，**每添加一个新功能，最好新建一个feature分支**，在上面**开发**，完成后，**合并**（合并到dev或master分支），最后，**删除**该feature分支。

如果功能在开发时临时取消了，如果利用`git branch -d feature`进行删除会提示分支还没有被合并，如果删除，将丢失掉修改，如果要强行删除，需要使用大写的`-D`参数：`$ git branch -D feature`

## 6.6 多人协作

当你从远程仓库克隆时，实际上Git自动把本地的`master`分支和远程的`master`分支对应起来了，并且，远程仓库的默认名称是`origin`。

查看远程库的信息，用`git remote`：

```bash
$ git remote
origin
# 或者，用git remote -v显示更详细的信息
$ git remote -v
origin  git@github.com:<usr_name>/<repo_name>.git (fetch)
origin  git@github.com:<usr_name>/<repo_name>.git (push)
```

上面显示了可以抓取和推送的`origin`的地址。如果没有推送权限，就看不到push的地址。

### 推送分支

就是把该分支上的所有本地提交推送到远程库。推送时，要指定**本地分支**，这样，Git就会把该分支推送到远程库对应的远程分支上：

```bash
$ git push origin master # 将本地master分支推到origin远程库的master分支上
# 如果要推送其他分支，那么将master改为其他分支的名字，如dev
```

但是，并不是一定要把本地分支往远程推送，那么，哪些分支需要推送，哪些不需要呢？

- `master`分支是主分支，因此要时刻与远程同步；
- `dev`分支是开发分支，团队所有成员都需要在上面工作，所以也需要与远程同步；
- bug分支只用于在本地修复bug，就没必要推到远程了，除非老板要看看你每周到底修复了几个bug；
- feature分支是否推到远程，取决于你是否和你的小伙伴合作在上面开发。

### 抓取分支

多人协作时，大家都会往`master`和`dev`分支上推送各自的修改。

**本地新建的分支如果不推送到远程，对其他人就是不可见的**：当你的小伙伴从远程库clone时，默认情况下，你的小伙伴只能看到`master`分支：

```plain
$ git branch
* master
```

现在，你的小伙伴要在`dev`分支上开发，就必须创建远程`origin`的`dev`分支到本地，于是他用这个命令创建本地`dev`分支：

```bash
$ git switch -c dev origin/dev # 基于远程库的dev去创建本地dev分支（会自动跟踪本地的dev和远程的dev分支），本地和远程分支的名称最好一致
```

现在，他就可以在`dev`上继续修改，然后，时不时地把`dev`分支`push`到远程：

```bash
$ git add <filename>
$ git commit -m "add file"
$ git push origin dev
```

### 协作步骤

1. 可以尝试用`git push origin <branch-name>`推送自己的修改

2. 如果小伙伴已经向`origin/dev`分支推送了他的提交，而碰巧你也对同样的文件作了修改，并试图推送，会推送失败，因为你的小伙伴的最新提交和你试图推送的提交有冲突，解决办法也很简单，Git会提示我们，先用`git pull`把最新的提交从`origin/dev`抓下来，然后，在本地合并，解决冲突，再推送：

   ```bash
   $ git pull # 相当于 fetch+merge
   There is no tracking information for the current branch.
   Please specify which branch you want to merge with.
   See git-pull(1) for details.
   
       git pull <remote> <branch> # 如果当前没有追踪关系，需要指定拉取什么分支到当前的本地分支上
   							   # 有追踪关系则拉取名字相应的分支
   If you wish to set tracking information for this branch you can do so with:
   
       git branch --set-upstream-to=origin/<branch> dev 
   ```

   `git pull`也失败了，提示`no tracking information`，原因是没有指定本地`dev`分支与远程`origin/dev`分支的链接，根据提示，设置`dev`和`origin/dev`的链接：

   ```bash
   $ git branch --set-upstream-to=origin/dev dev
   Branch 'dev' set up to track remote branch 'dev' from 'origin'.
   ```

3. 如果pull时提示合并有冲突，需要手动解决（合并自己和伙伴的代码），解决的方法和分支管理中的[解决冲突](##解决冲突)完全一样。

   ```bash
   $ git pull
   Auto-merging xxx.txt
   CONFLICT (add/add): Merge conflict in xxx.txt
   Automatic merge failed; fix conflicts and then commit the result.
   ```

   解决后再`add`+`commit`

## 6.7 Rebase

> **！！！**：变基有风险，变基操作的实质是丢弃一些现有的提交，然后相应地新建一些内容一样但实际上不同的提交，而他人可能基于被丢弃的提交进行开发，这样就会造成混乱：他人如果将自己本地的又推送上去，你会发现已经抛弃的提交又被找回，而他人合并你变基后的代码会发现出现两个提交的作者、日期、日志是一样的情况，因为变基后的提交实际上和merge合并的提交内容一致（虽然哈希不同）。
>
> > [!TIP]
> >
> > **如果提交存在于你的仓库之外，而别人可能基于这些提交进行开发，那么不要执行变基。**
> >
> > 只有尚未推送到公共仓库，或确保没有其他协作者基于此分支开发时，才对该分支执行 rebase。
> >
> > 如果确实不幸团队中的某人强制推送并覆盖了一些你所基于的提交，可以先`git fetch origin`后`git rebase origin/master`或直接`git pull --rebase origin master`，Git会先检查哪些提交是我们的分支上独有的，然后剔除其中合并操作的结果，再检查其中哪些提交是在对方覆盖更新时并没有被纳入目标分支的（如某个在rebase时被抛弃的提交是已经被纳入的），最后把把筛到的这些提交应用在 `origin/master` 分支上面.

> [!NOTE]
>
> 通常rebase的workflow如下：
>
> 1. git push产生冲突，说明有人先你一步同步了他的本地代码到远程
>
> 2. 需要先拉取代码，
>
>    - 可以使用`git pull` , 该命令会将远程的提交和你本地的提交merge，如果有冲突需要手动解决并提交，会产生merge的记录
>
>    - 或使用`git pull -- rebase` 该命令会把你的提交“放置”在远程拉取的提交之后，即改变基础（变基），如果有冲突解决所有冲突的文件，`git add <冲突文件>`+`git rebase --continue`

在 Git 中整合来自不同分支的修改主要有两种方法：`merge` 以及 `rebase`。

### 6.7.1 merge

合并时会把两个分支的最新快照（`C4` 和 `C5`）以及二者最近的共同祖先（`C3`）进行三方合并，合并的结果是生成一个新的快照（并提交）。

![image-20250802210150815](./How to use Git.assets/image-20250802210150815.png)

### 6.7.2 rebase

而为何称变基？因为每个分支都是基于某个提交（基底）之上继续开发的。`rebase` 就是把一系列提交“摘下来”，并“贴到”另一个基底之上。

```bash
$ git switch dev # 先转到dev分支
$ git rebase master # 将dev分支基于c3的修改贴到目标基底分支的后面
# ※也可以git rebase <basebranch> <topicbranch>，直接将topicbranch变基到basebranch上，省去切换分支的麻烦※ 
# git rebase master dev
```

原理是首先找到这两个分支（即当前分支 `dev`、变基操作的目标基底分支 `master`） 的最近共同祖先 `C3`，然后对比当前分支(dev)相对于该祖先的历次提交，提取相应的修改并存为临时文件， 然后将当前分支指向目标基底 `C4`, 最后依次将之前另存为临时文件的修改依序应用。

![image-20250802214058132](./How to use Git.assets/image-20250802214058132.png)

这里rebase后是`c5'`而不是c5是因为c5中可能会有和c4冲突的修改，需要解决冲突后才接上去。此时master分支会落后于dev：

```bash
$ git switch master
$ git merge dev
```

这样就进行了一次快速模式的合并（冲突已解决）：

<img src="./How to use Git.assets/image-20250802235728525.png" alt="image-20250802235728525" style="zoom:50%;" />

此时，`C5'` 指向的快照就和 [merge](###merge) 中 `C6` 指向的快照一模一样了。 这两种整合方法的最终结果没有任何区别，但是变基使得提交历史更加整洁。 

对两个分支进行变基时，所生成的“重放”并不一定要在当前分支的基底分支上应用，你也可以指定另外的一个分支进行应用。比如创建了一个topic branch  `dev`，为其添加了一些功能，提交了 `C3` 和 `C4`。 然后从 `C3` 上创建了另一个topic branch  `sub_dev`，为其添加了一些功能，提交了 `C7` 和 `C8`。 最后，你回到 `dev` 分支，又提交了 `C9`。假设你希望将 `sub_dev` 中的修改合并到主分支并发布，但暂时并不想合并 `dev` 中的修改， 因为它们还需要经过更全面的测试:

1. ```bash
   $ git rebase --onto master dev sub_dev
   ```

   取出 `sub_dev` 分支，找出它从 `dev` 分支分歧之后的补丁（`c7`,`c8`）， 然后把这些补丁在 `master` 分支上重放一遍，让 `sub_dev` 看起来像直接基于 `master` 修改一样

2. ```bash
   $ git switch master
   $ git merge sub_sev
   ```

   变基时解决冲突文件并变基后，`master`可以直接快进合并`dev`分支.

3. 如果接下来决定将 `dev` 分支中的修改也整合进来：

   ```bash
   $ git rebase master dev
   ```

4. 再快进合并，然后删除dev、sub_dev分支，最终会得到一个线性的历史

![image-20250803130811543](./How to use Git.assets/image-20250803130811543.png)

多人在同一个分支上协作时，很容易出现冲突。即使没有冲突，后push的童鞋不得不先pull，在本地合并，然后才能push成功。

## 6.8 Squash

> [!WARNING]
>
> 与rebase类似：**只应在本地分支操作**
>
> - 永远不要对已经推送到远程的公共分支进行 squash
>
> - 这会改变 Git 历史，影响其他协作者
>
> - squash前备份：
>
>   ```bash
>   # 操作前创建备份分支
>   git branch backup-feature-branch
>   ```

在 Git 交互式 rebase (`git rebase -i`) 或合并时，**squash** 操作就是**把多个连续的提交“压扁”为一个提交**。它能够将**零散的小提交**合并成一个**语义清晰、易于审查**的逻辑提交。

### 交互式rebase 方式（最常用）

```bash
# 查看最近的5个提交历史
git log --oneline -5 # --oneline使其简洁易读

# 对最近4个提交进行交互式rebase
git rebase -i HEAD~4
```

在打开的编辑器中，会看到类似这样的内容：

```bash
pick abc1234 添加用户登录功能
pick def5678 修复登录验证bug
pick ghi9012 优化登录界面
pick jkl3456 修复拼写错误
```

将除第一个外的其他提交的 `pick` 改为 `squash` 或 `s`：

```
pick abc1234 添加用户登录功能
squash def5678 修复登录验证bug
squash ghi9012 优化登录界面
squash jkl3456 修复拼写错误
```

保存后，Git 会打开另一个编辑器让你编辑最终的提交信息。

### 合并时squash方式

```bash
# 创建功能分支
git switch -c feature

# 进行多次提交
git commit -m "初始登录功能"
git commit -m "添加密码验证"
git commit -m "修复bug"

# 切换到主分支
git switch main

# 使用squash合并，将整个分支压缩成一个提交
git merge --squash feature #### 会压缩整个分支的所有提交（分支点后的所有），无法选择性地只压缩其中几个提交
# 如遇到冲突时，手动解决后 git add . + git rebase --continue
# 若操作出错，可以撤销： git rebase --abort
git commit -m "完整的用户认证功能"
```

### 软重置方式

```bash
# 软重置到3个提交之前，保留工作区更改
git reset --soft HEAD~3

# 重新提交所有更改
git commit -m "完整功能提交"
```

------



# 7. 标签管理

发布一个版本时，我们通常先在版本库中打一个`标签（tag）`，这样，就唯一确定了打标签时刻的版本。将来无论什么时候，取某个标签的版本，就是把那个打标签的时刻的历史版本取出来。所以，标签也是版本库的一个快照。

Git的标签虽然是版本库的快照，但其实它就是`指向某个commit的指针`（跟分支很像对不对？但是分支可以移动，`标签不能移动`），所以，创建和删除标签都是瞬间完成的。

Git有commit，为什么还要引入tag？

“请把上周一的那个版本打包发布，commit号是6a5819e...”

“一串乱七八糟的数字不好找！”

如果换一个办法：

“请把上周一的那个版本打包发布，版本号是v1.2”

“好的，按照tag v1.2查找commit就行！”

所以，tag就是一个让人容易记住的有意义的名字，它跟某个commit绑在一起。

## 7. 1创建标签

首先，切换到需要打标签的分支上：

```bash
$ git branch
* dev
  master
$ git switch master
Switched to branch 'master'
```

然后执行`git tag <tag_name>`

```
$ git tag v1.0
```

可以用命令`git tag`查看所有标签：

```bash
$ git tag
v1.0、
```

**默认**标签是打在**最新提交**的commit上的。想要给更久之前的commit打标签要找到历史提交的`commit id`：

```bash
$ git log --pretty=oneline --abbrev-commit
$ git tag <tag_name> <commit id>
```

注意，标签不是按时间顺序列出，而是**按字母排序**的。可以用`git show <tagname>`查看标签信息：

```bash
$ git show v0.9
commit f52c63349bc3c1593499807e5c8e972b82c8f286 (tag: v0.9)
Author: Michael Liao <askxuefeng@gmail.com>
Date:   Fri May 18 21:56:54 2018 +0800

    add merge

diff --git a/readme.txt b/readme.txt
...

```

可以创建带有说明的标签，用`-a`指定标签名，`-m`指定说明文字：

```bash
$ git tag -a v0.1 -m "version 0.1 released" <commit id>
```

再用命令`git show <tagname>`可以看到说明文字：

```bash
$ git show v0.1
tag v0.1
Tagger: Michael Liao <askxuefeng@gmail.com>
Date:   Fri May 18 22:48:43 2018 +0800

version 0.1 released

commit 1094adb7b9b3807259d8cb349e7df1d4d6477073 (tag: v0.1)
Author: Michael Liao <askxuefeng@gmail.com>
Date:   Fri May 18 21:06:15 2018 +0800

    append GPL

diff --git a/readme.txt b/readme.txt
...
```

> [!WARNING]
>
> 标签总是和某个commit挂钩。如果这个commit既出现在master分支，又出现在dev分支，那么在这两个分支上都可以看到这个标签。

## 7.2 操作标签

如果标签打错了，也可以**删除**：

```bash
$ git tag -d <tag_name>
```

因为创建的标签都**只存储在本地**，不会自动推送到远程。所以，打错的标签可以在本地安全删除。

如果要**推送某个标签到远程**，使用命令`git push origin <tag_name>`

或者，一次性**推送全部尚未推送到远程的本地标签**：

```bash
$ git push origin --tags
```

如果标签**已经推送到远程**，要删除远程标签就麻烦一点，**先从本地删除**：

```bash
$ git tag -d <tag_name>
```

然后，**从远程删除**。删除命令也是push，但是格式如下：

```bash
$ git push origin :refs/tags/<tag_name>
```

要看看是否真的从远程库删除了标签，可以登陆GitHub查看。

------



# 8. Fork开源项目

访问项目主页，点Fork就在自己的账号下克隆了一个同名的仓库，但是是在自己的仓库中。然后，从自己的账号下clone：

```bash
$ git clone git@github.com:<usr_name>/<repo_name>.git
```

一定要从自己的账号下clone仓库，这样你才能推送修改。如果从原作者的仓库地址克隆，因为没有权限，将不能推送修改。官方仓库`author/repo_name`、Github上fork下来的仓库`my/repo_name`、自己克隆到本地电脑的仓库`local/repo_name`之间的关系如下：

<img src="./How to use Git.assets/image-20250803201520602.png" alt="image-20250803201520602" style="zoom:50%;" />

做完开发先push到自己的`my/repo_name`，再向原作者的仓库发起`pull request`。

------



# 9. 使用Gitee

使用GitHub时，国内的用户经常遇到的问题是访问速度太慢，有时候还会出现无法连接的情况，可以考虑国内的Git托管服务——[Gitee](https://gitee.com/?utm_source=blog_lxf)。（5人以下小团队免费）

> [!NOTE]
>
> Gitee的免费版本也提供私有库功能，只是有5人的成员上限。

使用Gitee和使用GitHub类似，我们在Gitee上注册账号并登录后，需要先上传自己的SSH公钥。选择右上角用户头像 -> 菜单“设置”，然后在左侧菜单选择“SSH公钥”，填写一个便于识别的标题，然后把用户主目录下的`.ssh/id_rsa.pub`文件的内容粘贴进去：

<img src="./How to use Git.assets/image-20250803204543971.png" alt="image-20250803204543971" style="zoom:50%;" />

点击“确定”即可完成并看到刚才添加的Key：

<img src="./How to use Git.assets/image-20250803204618168.png" alt="image-20250803204618168" style="zoom:50%;" />

如果我们已经有了一个本地的git仓库（例如，一个名为learngit的本地库），如何把它关联到Gitee的远程库上呢？

首先，我们在Gitee上创建一个新的项目，选择右上角用户头像旁的加号，然后点击“新建仓库”，项目名称最好与本地库保持一致：

<img src="./How to use Git.assets/image-20250803204704720.png" alt="image-20250803204704720" style="zoom:50%;" />

然后，在本地库上使用命令`git remote add`把它和Gitee的远程库关联：

```bash
$ git remote add origin git@gitee.com:<usr_name>/learngit.git
```

之后，就可以正常地用`git push`和`git pull`推送了！

如果在使用命令`git remote add`时报错：

```plain
git remote add origin git@gitee.com:liaoxuefeng/learngit.git
fatal: remote origin already exists.
```

这说明本地库已经关联了一个名叫`origin`的远程库，此时，可以先用`git remote -v`查看远程库信息：

```bash
git remote -v
origin	git@github.com:<usr_name>/learngit.git (fetch)
origin	git@github.com:<usr_name>/learngit.git (push)
```

可以看到，本地库已经关联了`origin`的远程库，并且，该远程库指向GitHub。可以删除已有的GitHub远程库：

```bash
git remote rm origin
```

再关联Gitee的远程库（注意路径中需要填写正确的用户名）：

```bash
git remote add origin git@gitee.com:<usr_name>/learngit.git
```

此时，我们再查看远程库信息：

```bash
git remote -v
origin	git@gitee.com:<usr_name>/learngit.git (fetch)
origin	git@gitee.com:<usr_name>/learngit.git (push)
```

现在可以看到，origin已经被关联到Gitee的远程库了。通过`git push`命令就可以把本地库推送到Gitee上。

**那么一个本地库能不能既关联GitHub，又关联Gitee呢？**

答案是肯定的，因为git本身是分布式版本控制系统，可以同步到另外一个远程库，当然也可以同步到另外两个远程库。使用多个远程库时，我们要注意，git给远程库起的默认名称是`origin`，如果有多个远程库，我们需要用不同的名称来标识不同的远程库。

仍然以`learngit`本地库为例，先删除已关联的名为`origin`的远程库：

```bash
git remote rm origin
```

然后，先关联GitHub的远程库：

```bash
git remote add github git@github.com:<usr_name>/learngit.git
```

注意，远程库的名称叫`github`，不叫`origin`了。

接着，再关联Gitee的远程库：

```bash
git remote add gitee git@gitee.com:<usr_name>/learngit.git
```

同样注意，远程库的名称叫`gitee`，不叫`origin`。

推送：

```bash
git push github master # 推送到GitHub
git push gitee master # 推送到Gitee
```

这样一来，我们的本地库就可以同时与多个远程库互相同步：

```bash
┌─────────┐ ┌─────────┐
│    GitHub     │ │     Gitee     │
└─────────┘ └─────────┘
      ▲                   ▲
      │                   │
      └─────┬─────┘
                │
    ┌─────────────┐
    │      Local Repo      │
    └─────────────┘
```

------



# 10. 自定义Git

在[安装Git](# 2.安装Git)一节中，我们已经配置了`user.name`和`user.email`，实际上，Git还有很多可配置项。

比如，让Git显示颜色，会让命令输出看起来更醒目：

```plain
$ git config --global color.ui true
```

这样，Git会适当地显示不同的颜色，比如`git status`命令：

![git-color](./How to use Git.assets/color.png)

文件名就会标上颜色。

## 10.1 忽略特殊文件

有些时候，你必须把某些文件放到Git工作目录中，但又不能提交它们，比如保存了数据库密码的配置文件等等，每次`git status`都会显示`Untracked files ...`

解决：在Git工作区的根目录下创建一个特殊的`.gitignore`文件，然后把要忽略的文件名填进去，Git就会自动忽略这些文件。

> [!NOTE]
>
>  `.gitignore`文件应该提交给Git管理，这样可以确保所有人在同一项目下都使用相同的`.gitignore`文件。

需要从头写`.gitignore`文件，GitHub已经为我们准备了各种配置文件，只需要组合一下就可以使用了。所有配置文件可以直接在线浏览：[GitHub/gitignore](https://github.com/github/gitignore)

> 忽略文件的原则是：
>
> 1. 忽略操作系统自动生成的文件，比如缩略图等；
> 2. 忽略编译生成的中间文件、可执行文件等，也就是如果一个文件是通过另一个文件自动生成的，那自动生成的文件就没必要放进版本库，比如Java编译产生的`.class`文件；
> 3. 忽略你自己的带有敏感信息的配置文件，比如存放口令的配置文件。

举个例子：

假设你在Windows下进行Python开发，Windows会自动在有图片的目录下生成隐藏的缩略图文件，如果有自定义目录，目录下就会有`Desktop.ini`文件，因此你需要忽略Windows自动生成的垃圾文件：

```bash
# Windows:
Thumbs.db
ehthumbs.db
Desktop.ini
```

然后，继续忽略Python编译产生的`.pyc`、`.pyo`、`dist`等文件或目录：

```bash
# Python:
*.py[cod]
*.so
*.egg
*.egg-info
dist
build
```

加上你自己定义的文件，最终得到一个完整的`.gitignore`文件，内容如下：

```bash
# Windows:
Thumbs.db
ehthumbs.db
Desktop.ini

# Python:
*.py[cod]
*.so
*.egg
*.egg-info
dist
build

# My configurations:
db.ini
deploy_key_rsa
```

最后一步就是把`.gitignore`也提交到Git，就完成了！当然检验`.gitignore`的标准是`git status`命令是不是说`working directory clean`。

> [!TIP]
>
> 使用Windows的童鞋注意了，如果你在资源管理器里新建一个`.gitignore`文件，它会非常弱智地提示你必须输入文件名，但是在文本编辑器里“保存”或者“另存为”就可以把文件保存为`.gitignore`了。

有些时候，你想添加一个文件到Git，但发现添加不了，原因是这个文件被`.gitignore`忽略了：

```plain
$ git add App.class
The following paths are ignored by one of your .gitignore files:
App.class
Use -f if you really want to add them.
```

如果你确实想添加该文件，可以用`-f`强制添加到Git：

```bash
$ git add -f App.class
```

或者你发现，可能是`.gitignore`写得有问题，需要找出来到底哪个规则写错了，可以用`git check-ignore`命令检查：

```bash
$ git check-ignore -v App.class
.gitignore:3:*.class	App.class
```

Git会告诉我们，`.gitignore`的第3行规则忽略了该文件，于是我们就可以知道应该修订哪个规则。

还有些时候，当我们编写了规则排除了部分文件时：

```bash
# 排除所有.开头的隐藏文件:
.*
# 排除所有.class文件:
*.class
```

但是我们发现`.*`这个规则把`.gitignore`也排除了，并且`App.class`需要被添加到版本库，但是被`*.class`规则排除了。虽然可以用`git add -f`强制添加进去，但如果还是希望不要破坏`.gitignore`规则，这个时候，可以添加两条例外规则：

```bash
# 排除所有.开头的隐藏文件:
.*
# 排除所有.class文件:
*.class

# 不排除.gitignore和App.class:
!.gitignore
!App.class
```

把指定文件排除在`.gitignore`规则外的写法就是`!`+文件名，所以，只需把例外文件添加进去即可。

可以通过[GitIgnore Online Generator](https://michaelliao.github.io/gitignore-online-generator/)在线生成`.gitignore`文件并直接下载。

最后一个问题：`.gitignore`文件放哪？答案是放Git仓库根目录下，但其实一个Git仓库也可以有多个`.gitignore`文件，`.gitignore`文件放在哪个目录下，就对哪个目录（包括子目录）起作用。

```
myproject          <- Git仓库根目录
├── .gitigore      <- 针对整个仓库生效的.gitignore
├── LICENSE
├── README.md
├── docs
│   └── .gitigore  <- 仅针对docs目录生效的.gitignore
└── source
```

## 10.2 配置别名

```bash
$ git config --global alias.st status # 用st 代表 status: git status -> git st # 参数没有空格，可以不用引号
$ git config --global alias.co checkout # 同理
$ git config --global alias.ci commit
$ git config --global alias.br branch
# --global参数是全局参数，也就是这些命令在这台电脑的所有Git仓库下都有用。
```

在[撤销修改](# 4.4 撤销修改)一节中，我们知道，命令`git reset HEAD file`可以把暂存区的修改撤销掉（unstage），重新放回工作区。既然是一个unstage操作，就可以配置一个`unstage`别名：

```bash
$ git config --global alias.unstage 'reset HEAD' # -> git unstage file # 参数有空格，就必须加引号（单双皆可）
```

配置一个`git last`，让其显示最后一次提交信息：

```bash
$ git config --global alias.last 'log -1'
# 这样，用`git last`就能显示最近一次的提交：
$ git last
commit adca45d317e6d8a4b23f9811c3d7b7f0f180bfe2
Merge: bd6ae48 291bea8
Author: Michael Liao <askxuefeng@gmail.com>
Date:   Thu Aug 22 22:49:22 2013 +0800

    merge & fix hello.py
```

甚至还有人丧心病狂地把`lg`配置成了：

```bash
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit" # 参数中有单引号，只能外层用双引号，反之亦然
```

来看看`git lg`的效果：

![git-lg](./How to use Git.assets/lg.png)

**配置文件**

配置Git的时候，加上`--global`是针对**当前用户**起作用的，如果不加，那只针对当前的仓库起作用(默认`--local`)。

配置文件放哪了？每个仓库的Git配置文件都放在`.git/config`文件中：

```bash
$ cat .git/config 
[core]
    repositoryformatversion = 0
    filemode = true
    bare = false
    logallrefupdates = true
    ignorecase = true
    precomposeunicode = true
[remote "origin"]
    url = git@github.com:<usr_name>/learngit.git
    fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
    remote = origin
    merge = refs/heads/master
[alias]
    last = log -1
```

别名就在`[alias]`后面，要删除别名，直接把对应的行删掉即可。

而当前用户的Git配置文件放在用户主目录下的一个隐藏文件`.gitconfig`中：

```bash
$ cat .gitconfig
[alias]
    co = checkout
    ci = commit
    br = branch
    st = status
[user]
    name = Your Name
    email = your@email.com
```

配置别名也可以直接修改这个文件，如果改错了，可以删掉文件重新通过命令配置，或者直接删掉配置文件错误的那一行

 Git Alias 还支持将多个 Git 命令合并为一个 Alias：

```bash
git config --local alias.sync "! command 1 && command 2 && command 3"
```

## 10.3 搭建Git服务器

GitHub就是一个免费托管开源代码的远程仓库，实际上和本地仓库没啥不同，纯粹为了7x24小时开机并交换大家的修改。但是对于某些视源代码如生命的商业公司来说，既不想公开源代码，又舍不得给GitHub交保护费，那就只能自己搭建一台Git服务器作为私有仓库使用。

### 服务器搭建

搭建Git服务器需要准备一台运行Linux的机器，强烈推荐用Ubuntu或Debian，这样，通过几条简单的`apt`命令就可以完成安装。假设你已经有`sudo`权限的用户账号，可以开始正式开始安装：

1. 第一步，安装`git`：

   ```bash
   $ sudo apt install git
   ```

2. 创建一个`git`用户，用来运行`git`服务：

   ```bash
   $ sudo adduser git
   ```

3. 创建证书登录：

   收集所有需要登录的用户的公钥，就是他们自己的`id_rsa.pub`文件，把所有公钥导入到`/home/git/.ssh/authorized_keys`文件里，一行一个。

4. 初始化Git仓库：

   先选定一个目录作为Git仓库，假定是`/srv/sample.git`，在`/srv`目录下输入命令：

   ```bash
   $ sudo git init --bare sample.git
   ```

   Git就会创建一个裸仓库，裸仓库没有工作区，因为服务器上的Git仓库纯粹是为了共享，所以不让用户直接登录到服务器上去改工作区，并且服务器上的Git仓库通常都以`.git`结尾。然后，把owner改为`git`：

   ```bash
   $ sudo chown -R git:git sample.git
   ```

5. 禁用shell登录：

   出于安全考虑，第二步创建的git用户不允许登录shell，这可以通过编辑`/etc/passwd`文件完成。找到类似下面的一行：

   ```bash
   git:x:1001:1001:,,,:/home/git:/bin/bash
   ```

   改为：

   ```bash
   git:x:1001:1001:,,,:/home/git:/usr/bin/git-shell
   ```

   这样，`git`用户可以正常通过ssh使用git，但无法登录shell，因为我们为`git`用户指定的`git-shell`每次一登录就自动退出。

6. 克隆远程仓库：

   现在，可以通过`git clone`命令克隆远程仓库了，在各自的电脑上运行：

   ```bash
   $ git clone git@server:/srv/sample.git
   Cloning into 'sample'...
   warning: You appear to have cloned an empty repository.
   ```

   剩下的推送就简单了。

### 管理公钥

如果团队很小，把每个人的公钥收集起来放到服务器的`/home/git/.ssh/authorized_keys`文件里就是可行的。如果团队有几百号人，就没法这么玩了，这时，可以用[Gitosis](https://github.com/res0nat0r/gitosis)来管理公钥。

这里我们不介绍怎么玩[Gitosis](https://github.com/res0nat0r/gitosis)了，几百号人的团队基本都在500强了，相信找个高水平的Linux管理员问题不大。

### 管理权限

有很多不但视源代码如生命，而且视员工为窃贼的公司，会在版本控制系统里设置一套完善的权限控制，每个人是否有读写权限会精确到每个分支甚至每个目录下。因为Git是为Linux源代码托管而开发的，所以Git也继承了开源社区的精神，不支持权限控制。不过，因为Git支持钩子（hook），所以，可以在服务器端编写一系列脚本来控制提交等操作，达到权限控制的目的。[Gitolite](https://github.com/sitaramc/gitolite)就是这个工具。

这里我们也不介绍[Gitolite](https://github.com/sitaramc/gitolite)了，不要把有限的生命浪费到权限斗争中。

------

# 11. 使用SourceTree

当我们对Git的提交、分支已经非常熟悉，可以熟练使用命令操作Git后，再使用GUI工具，就可以更高效。

Git有很多图形界面工具，这里推荐[SourceTree](https://www.sourcetreeapp.com/)，它是由[Atlassian](https://www.atlassian.com/)开发的免费Git图形界面工具，可以操作任何Git库。

首先从[官网](https://www.sourcetreeapp.com/)下载SourceTree并安装，然后直接运行SourceTree。

第一次运行SourceTree时，SourceTree并不知道我们的Git库在哪。如果本地已经有了Git库，直接从资源管理器把文件夹拖拽到SourceTree上，就添加了一个本地Git库：

<img src="./How to use Git.assets/image-20250804121314781.png" alt="image-20250804121314781" style="zoom:50%;" />

也可以选择“New”-“Clone from URL”直接从远程克隆到本地。

> [!WARNING]
>
> SourceTree 默认使用自带的 SSH 客户端（PuTTY/Pageant）
>
> 某些 SourceTree 版本默认使用自带的 SSH 客户端（PuTTY 的 plink.exe 或 Pageant），而不是 OpenSSH。此时：
>
> - 现有的 OpenSSH 密钥（id_rsa）**不会被识别**
> - 你需要将其 **转换为 PuTTY 格式的 `.ppk` 文件**，然后在 SourceTree 中手动指定
>
> #### 👉 检查/修改方法：
>
> 在 SourceTree 菜单中：
>
> > `Tools` → `Options` → `Genneral` → 找到 “SSH Client Configuration”
>
> 将其改为：
>
> - ✅ “OpenSSH”（推荐，能直接使用你设置的系统密钥）
> - ❌ “PuTTY/Plink”（需要你手动转换密钥）

## 11.1 提交

我们双击`any2any_data`这个本地库，SourceTree会打开另一个窗口，展示这个Git库的当前所有分支以及文件状态。选择左侧面板的“WORKSPACE”-“File status”，右侧会列出当前已修改的文件（Unstaged files）：

![image-20250804124103676](./How to use Git.assets/image-20250804124103676.png)

## 11.2 分支

在左侧面板的“BRANCHES”下，列出了当前本地库的所有分支。当前分支会加粗并用○标记。要切换分支，我们只需要选择该分支，例如`main`，然后点击右键，在弹出菜单中选择“Checkout main”，实际上是执行命令`git checkout main`：

<img src="./How to use Git.assets/image-20250804125051293.png" alt="image-20250804125051293" style="zoom:50%;" />

## 11.3 推送

在SourceTree的工具栏上，分别有`Pull`和`Push`，分别对应命令`git pull`和`git push`，只需注意本地和远程分支的名称要对应起来，使用时十分简单。

![image-20250804130059126](./How to use Git.assets/image-20250804130059126.png)

注意到使用SourceTree时，我们只是省下了敲命令的麻烦，SourceTree本身还是通过Git命令来执行任何操作。如果操作失败，SourceTree会自动显示执行的Git命令以及错误信息，我们可以通过Git返回的错误信息知道出错的原因。

------



# 12. 稀疏检出	

当想拉取的仓库太大时，只希望拉取部分子目录并上传新文件，可以采用稀疏检出的方法。

## 12.1 Cone模式



```bash
# ① 部分克隆（不检出、只下载空树结构） # blob: binary large object
git clone --no-checkout --filter=blob:none --sparse https://github.com/<usranme>/<repo>.git

# 如果已经有完整仓库了，可以直接从这里开始执行把工作区“瘦身”成只包含你想要的目录
cd <repo>

# ② 初始化 cone 模式的 sparse-checkout
git sparse-checkout init --cone

# ③ 设置只拉取例如社科目录(这里只能是顶级目录)(set会覆盖旧的include-list配置)
git sparse-checkout set social_science/
# git sparse-checkout add <path> # 可追加顶级目录或者更深层级的目录 如add parent/child/

# ④ 检出 main 分支
git checkout main

# ⑤ 然后按照正常的上传方式即可，建议开新分支再合并比较稳妥
git checkout -b dev # 创建并切换到新分支
git add . # 将有所改动的内容传至暂存区
git commit -m "add files" # 提交至本地仓库
git push origin dev # 将本地dev分支推到origin所代表的远程仓库
# 然后在github对应仓库上compare并merge即可
# 或者拉取到本地合并后再merge
```

执行完后，`social_science/` 目录及其子目录、文件会出现在工作区，其他目录不会被拉取。

## 12.2 传统非Cone模式

```bash
# 1. 在本地新建空文件夹并进入
mkdir project && cd project

# 2. 初始化 Git 仓库并关联远程
git init
git remote add origin https://github.com/you/your_repo.git

# 3. 启用传统 Sparse‑Checkout
git config core.sparseCheckout true

# 4. 配置要拉取的路径
#    注意：这里的路径相对于仓库根目录，末尾需带斜杠“/”表示目录
echo "social_science/" > .git/info/sparse-checkout

# 5. 拉取远程 main 分支并检出工作区
git pull origin main

# —— 到此，工作区只会出现 social_science/ 目录及其内容 —— #

# 要增加新的拉取路径，修改 .git/info/sparse‑checkout（追加新行），然后跑
git read-tree -mu HEAD # -merge –update-working-tree
```

**cone与传统方法对比：**

用 Cone 模式时，你通常不用手动跑 `read-tree`；而在传统模式（`core.sparseCheckout=true`）下，则靠 `git read-tree -mu HEAD` 让工作区和索引生效。

| 操作                     | 命令                                  | 效果                                 |
| ------------------------ | ------------------------------------- | ------------------------------------ |
| 启用 Cone 模式           | `git sparse-checkout init --cone`     | 简化配置，只需指定顶级目录           |
| 设置检出路径（Cone）     | `git sparse-checkout set dir1/ dir2/` | 自动包含这些顶级目录及其所有子内容   |
| 设置检出路径（传统模式） | 修改 `.git/info/sparse-checkout` 文件 | 需精确写出所有你想保留的路径         |
| 同步工作区（传统模式）   | `git read-tree -mu HEAD`              | 根据 sparse 配置合并索引并更新工作区 |

## 12.3恢复全量模式

**恢复全量**：若要取消稀疏检出，执行：

```bash
# 非 cone 模式
git config core.sparseCheckout false
rm .git/info/sparse-checkout
git read-tree -mu HEAD

# 或 cone 模式
git sparse-checkout disable
```

------



# Appendix

## Git Cheat Sheet

### Git Basics

| Command                       | 中文说明                                                     | English Description                                          |
| ----------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `git init <directory>`        | 在指定的目录下创建一个空的 git repo。不带参数将在当前目录下创建一个 git repo。 | Create empty Git repo in specified directory. Run with no arguments to initialize the current directory as a git repository. |
| `git clone <repo>`            | 克隆一个指定 repo 到本地。指定的 repo 可以是本地文件系统或者由 HTTP 或 SSH 指定的远程路径。 | Clone repo located at `<repo>` onto local machine. Original repo can be located on the local filesystem or on a remote machine via HTTP or SSH. |
| `git config user.name <name>` | 针对当前 repo 配置用户名。使用 `--global` 参数将配置全局用户名。 | Define author name to be used for all commits in current repo. Developers commonly use `--global` flag to set config options for the current user. |
| `git add <directory>`         | 将指定目录的所有修改加入到下一次 commit 中。把 `<directory>` 替换成 `<file>` 将添加指定文件的修改。 | Stage all changes in `<directory>` for the next commit. Replace `<directory>` with a `<file>` to change a specific file. |
| `git commit -m "<message>"`   | 提交暂存区的修改，使用指定的 `<message>` 作为提交信息，而不是打开文本编辑器输入提交信息。 | Commit the staged snapshot, but instead of launching a text editor, use `<message>` as the commit message. |
| `git status`                  | 显示哪些文件已被 staged、未被 staged 以及未跟踪 (untracked)。 | List which files are staged, unstaged, and untracked.        |
| `git log`                     | 以缺省格式显示全部 commit 历史。更多自定义参数请参考后续部分。 | Display the entire commit history using the default format. See additional options below. |

### Git Diff（查看差异）

| Command             | 中文说明                             | English Description                                          |
| ------------------- | ------------------------------------ | ------------------------------------------------------------ |
| `git diff`          | 比较工作区和暂存区的修改。           | Show unstaged changes between your index and working directory. |
| `git diff HEAD`     | 比较工作区和上一次 commit 后的修改。 | Show difference between working directory and last commit.   |
| `git diff --cached` | 比较暂存区和上一次 commit 后的修改。 | Show difference between staged changes and last commit.      |

### Undoing Changes（撤销更改）

| Command               | 中文说明                                                     | English Description                                          |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `git revert <commit>` | 对指定 `<commit>` 创建一个 undo 的 commit，并应用到当前分支。 | Create new commit that undoes all of the changes made in `<commit>`, then apply it to the current branch. |
| `git reset <file>`    | 将 `<file>` 从暂存区移除，但保持工作区不变。此操作不会修改任何文件。 | Remove `<file>` from the staging area, but leave the working directory unchanged. This unstages a file without overwriting any changes. |

### Rewriting Git History（改写提交历史）

| Command                           | 中文说明                                                     | English Description                                          |
| --------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `git commit -m <message> --amend` | 将当前 staged 修改合并到最近一次的 commit 中。               | Replace the last commit with the staged changes and last commit combined. |
| `git rebase <base>`               | 基于 `<base>` 对当前分支进行 rebase。`<base>` 可以是 commit、分支名称、tag 或相对于 HEAD 的 commit。 | Rebase the current branch onto `<base>`. `<base>` can be a commit ID, branch name, a tag, or a relative reference to HEAD. |
| `git reflog`                      | 显示本地 repo 的所有 commit 日志。                           | Show a log of changes to the local repository’s HEAD.        |

### Git Branches（分支管理）

| Command                  | 中文说明                                                     | English Description                                          |
| ------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `git branch`             | 显示本地 repo 的所有分支。                                   | List all of the branches in your repo.                       |
| `git switch -c <branch>` | 创建并切换到一个新的名为 `<branch>` 的分支。去掉 `-c` 参数将切换到一个已有分支。 | Create and switch to a new branch named `<branch>`. Drop the `-c` flag to switch to an existing branch. |
| `git merge <branch>`     | 将指定 `<branch>` 分支合并到当前分支。                       | Merge `<branch>` into the current branch.                    |

### Remote Repositories（远程仓库）

| Command                       | 中文说明                                                     | English Description                                          |
| ----------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `git remote add <name> <url>` | 添加一个新的远程连接。添加后可使用 `<name>` 作为指定 `<url>` 远程连接的名称。 | Create a new connection to a remote repo. After adding a remote, you can use `<name>` as a shortcut for `<url>` in other commands. |
| `git fetch <remote> <branch>` | 从指定 `<remote>` 抓取指定 `<branch>` 的所有 commit 到本地 repo。去掉 `<branch>` 将抓取远程所有分支的修改。 | Fetches a specific `<branch>` from the repo. Leave off `<branch>` to fetch all remote refs. |
| `git pull <remote>`           | 从指定 `<remote>` 抓取所有分支的 commit 并立刻合并到本地 repo。 | Fetch the specified remote’s copy of current branch and immediately merge it into the local copy. |
| `git push <remote> <branch>`  | 将本地指定 `<branch>` 推送到指定远程 `<remote>`。如果远程没有对应的分支，将自动在远程创建此分支。 | Push the branch to `<remote>`, along with necessary commits and objects. Creates the named branch in the remote repo if it doesn’t exist. |

### Git Config（配置项）

| Command                                                | 中文说明                                                     | English Description                                          |
| ------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `git config --global user.name <name>`                 | 配置当前用户名，使用 `--global` 参数将针对当前系统登录用户生效。 | Define the author name to be used for all commits by the current user. |
| `git config --global user.email <email>`               | 配置当前用户 Email。                                         | Define the author email to be used for all commits by the current user. |
| `git config --global alias.<alias-name> <git‑command>` | 配置一个 git 命令的快捷方式。例如：配置 `alias.glog log --graph --oneline` 使 `git glog` 相当于 `git log --graph --oneline`。 | Create a shortcut for a Git command. E.g. using `alias.glog "log --graph --oneline"` will make `git glog` equivalent to `git log --graph --oneline`. |
| `git config --system core.editor <editor>`             | 配置文本编辑器，例如 vi，在必要时自动打开此文本编辑器。      | Set text editor used by commands for all users on the machine. `<editor>` arg should be the command that launches the desired editor (e.g., vi). |
| `git config --global --edit`                           | 打开当前用户的 git 全局配置并编辑。                          | Open the global configuration file in a text editor for manual editing. |

### Git Log（查看历史记录）

| Command                        | 中文说明                                                     | English Description                                          |
| ------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `git log -<limit>`             | 限制 log 的显示数量。例如：“git log -5” 仅显示最新 5 条 commit。 | Limit number of commits by `<limit>`. e.g. `git log -5` will limit to 5 commits. |
| `git log --oneline`            | 每行显示一条 commit。                                        | Condense each commit to a single line.                       |
| `git log --author="<pattern>"` | 按提交者名字搜索并显示 commit。                              | Search for commits by a particular author.                   |
| `git log --grep="<pattern>"`   | 按指定内容搜索并显示 commit。                                | Search for commits with a commit message that matches `<pattern>`. |
| `git log <since>..<until>`     | 显示指定范围的 commit。范围参数可以是 commit ID、分支名称、HEAD 或任意相对位置。 | Show commits that occur between `<since>` and `<until>`. Args can be a commit ID, branch name, HEAD, or any other kind of revision reference. |
| `git log -- <file>`            | 仅显示包含指定文件修改的 commit。                            | Only display commits that have the specified file.           |
| `git log --graph`              | 使用 `--graph` 参数显示图形化的 branch 信息。                | `--graph` flag draws a text based graph of commits on left side of commit messages. |

### Git Reset（重置）

| Command                     | 中文说明                                                     | English Description                                          |
| --------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `git reset`                 | 移除所有暂存区的修改，但不会修改工作区。                     | Reset staging area to match most recent commit, but leave the working directory unchanged. |
| `git reset --hard`          | 移除所有暂存区的修改，并强制删除所有工作区的修改。           | Reset staging area and working directory to match most recent commit and overwrite all changes. |
| `git reset <commit>`        | 将当前分支回滚到指定 `<commit>`，清除暂存区的修改，但保持工作区状态不变。 | Move the current branch tip backward to `<commit>`, reset the staging area to match, but leave the working directory alone. |
| `git reset --hard <commit>` | 将当前分支回滚到指定 `<commit>`，清除暂存区的修改，并强制删除所有工作区的修改。 | Same as previous, but resets both staging area & working directory to match. Deletes uncommitted changes, and all commits after `<commit>`. |

### Git Rebase

| Command                | 中文说明                        | English Description                                          |
| ---------------------- | ------------------------------- | ------------------------------------------------------------ |
| `git rebase -i <base>` | 以交互模式对当前分支做 rebase。 | Interactively rebase current branch onto `<base>`. Launches editor to enter commands for how each commit will be transferred to the new base. |

### Git Pull & Push

| Command                      | 中文说明                                                     | English Description                                          |
| ---------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `git pull --rebase <remote>` | 抓取所有远程分支，并以 rebase 模式并入本地 repo 而不是 merge。 | Fetch the remote’s copy of current branch and rebase it into the local copy. Uses rebase instead of merge to integrate the branches. |
| `git push <remote> --force`  | 将本地分支推送到远程。不要使用 `--force` 参数，除非你完全明白此操作后果。 | Forces the git push even if it results in a non‑fast‑forward merge. Do not use the `--force` flag unless you’re absolutely sure you know what you’re doing. |
| `git push <remote> --tags`   | 使用 push 命令并不会自动将本地 tag 推送到远程。加上 `--tags` 参数会将所有本地 tag 推送到远程。 | Tags aren’t automatically pushed when you push a branch or use the `--all` flag. The `--tags` flag sends all of your local tags to the remote repo. |

------

## Git 命令图解

<img src="./How to use Git.assets/image-20250804131731006.png" alt="image-20250804131731006" style="zoom: 50%;" />









































