# 0. 准备工作
先装好这两个：VS Code 和 Git ，[参考这篇](https://github.com/dotnetcore/aspnetcore-doc-cn/wiki/%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A8%8B) ，这里就不细说了。

# 1. 复刻翻译项目
1. 注册并登陆GitHub（略）。
2. 来到咱们的总项目（你好像已经来了）：https://github.com/dotnetcore/aspnetcore-doc-cn
3. 先点一下星星，再按一下 Fork 按钮，如图：
  ![](https://img.alicdn.com/imgextra/i3/154567857/TB2lJAlqpXXXXc_XXXXXXXXXXXX_!!154567857.png)
  
4. _如果提示让你选头像，选择自己就行了_

![](https://img.alicdn.com/imgextra/i3/154567857/TB2paMsqpXXXXcoXXXXXXXXXXXX_!!154567857.png)

5. 这就复刻完成了，注意观察一下，和上游项目页面的不同。

![](https://img.alicdn.com/imgextra/i3/154567857/TB2rBj0qpXXXXcdXpXXXXXXXXXX_!!154567857.png)

# 2. 把翻译项目克隆到本地

1.在你硬盘里找一片空地，比如 `d:\docs`

2.打开命令行，cd 到这个文件

3.去自己的项目页面上获取自己的项目git地址，注意是**自己的**项目地址，如图：

![](https://img.alicdn.com/imgextra/i3/154567857/TB2_7k2qpXXXXXbXXXXXXXXXXXX_!!154567857.png)

 我的地址就是：`https://github.com/YaoaY/aspnetcore-doc-cn.git`

4.执行 `git clone https://github.com/YaoaY/aspnetcore-doc-cn.git` ，稍等片刻，如图：
![](https://img.alicdn.com/imgextra/i2/154567857/TB2pyItqpXXXXcuXXXXXXXXXXXX_!!154567857.png)

5.好了，这样项目就克隆到我们本地了。要用VS Code打开项目进行编辑，建议采用以下步骤：
  * 资源管理器直接切换到项目文件夹下，即本例中的 `D:\Docs\aspnetcore-doc-cn`
  * 在该文件下，按住Shift的同时，在空白处点击右键，这样弹出的菜单，会有‘在此处打开命令窗口’的选项，选择它就打开了命令行窗口。

![](https://img.alicdn.com/imgextra/i2/154567857/TB2MWssqpXXXXcLXXXXXXXXXXXX_!!154567857.png)


  * 注意这样打开的命令行窗口直接就定位在项目文件夹上的，所以可以直接通过执行 `code .`（不要忘了这个点） 启动VS Code并加载该文件夹。

![](https://img.alicdn.com/imgextra/i2/154567857/TB2fbT5qpXXXXbWXpXXXXXXXXXX_!!154567857.png)

现在VS Code已经启动并且打开了我们的项目文件夹：

![](https://img.alicdn.com/imgextra/i3/154567857/TB2qUowqpXXXXb7XXXXXXXXXXXX_!!154567857.png)


点击左边的Git图标，可以看到当前的文件更改状态（图上还没有修改文件，所以没有）；注意左下角的分支信息，显示的'dev' 当然就指的是当前分支是dev了：

![](https://img.alicdn.com/imgextra/i2/154567857/TB2l6ckqpXXXXXOXpXXXXXXXXXX_!!154567857.png)


这里还得啰嗦强调一下，启动VS Code的位置很重要，一定要在项目文件夹下启动，当然你熟习以后可以手动在VS Code中打开项目文件夹，但是为了方便起见，还是推荐用 `code .`启动，所以一定不要搞错位置，搞错位置就会这样：

![](https://img.alicdn.com/imgextra/i4/154567857/TB2ofPVqpXXXXcpXpXXXXXXXXXX_!!154567857.png)

其实这样也没什么，关了重新打开就行了，我贴上面这个图，是想让你心里有个数，万一遇到这情况，知道是怎么回事就行了，哈哈

先别着急开始干活，还有个事。

# 3.同步项目仓库

在你开始翻译一篇文章之前，应该先为这篇文章创建一个分支；在创建分支之前，应该先把本地项目和上游项目同步一下。
**上游项目**说的是咱们的总项目，不是你复刻的项目。因为你复刻的项目一般情况下只有你自己在修改，而上游项目可能每天都会有很多改动，所以应该尽量保持我们复刻的项目和上游项目是同步的。没有必要完全同步，但是尽量同步。
这个同步的流程大概是这样的： 直接从上游dev分支拉取最新的内容-->合并到本地dev-->再推送到github上自己的的fork项目。

1. 还是在项目位置打开命令行窗口。 `D:\Docs\aspnetcore-doc-cn>`
2. 执行 `git remote -v` ，查看一下远程仓库，非必须。
3. 去上游项目页面，获取git地址，注意这次不是自己的，是总项目了。其实就是这个：`https://github.com/dotnetcore/aspnetcore-doc-cn.git`
4. 执行 `git remote add dotnetcore https://github.com/dotnetcore/aspnetcore-doc-cn.git` ，这条指令把上游仓库加进来，并起个名字叫dotnetcore ，这个名字你可以自己选。
5. 执行 `git checkout dev`，确保在dev分支下继续其他操作。目前执行情况如图：
![](https://img.alicdn.com/imgextra/i4/154567857/TB2mAEsqpXXXXc8XXXXXXXXXXXX_!!154567857.png)

_接下来要准备同步了啊。_
6. 执行 `git fetch dotnetcore` ，还记得刚才加的叫 dotnetcore 的总项目地址不。现在就是要拉取它的最新内容。
![](https://img.alicdn.com/imgextra/i3/154567857/TB29q70qpXXXXXIXXXXXXXXXXXX_!!154567857.png)
7. 已经拉取成功了，但是还没合并到我们本地的分支里，所以在当前dev分支下，执行 `git merge dotnetcore/dev` ，就会把刚才拉取的仓库的dev分支合并到我们本地的dev分支上了。
8. 此时你可以观察VS Code左下角，dev旁边的数字，这些数字代表了dev分支发生了更改。因为我们刚才合并新内容了啊！
![](https://img.alicdn.com/imgextra/i3/154567857/TB2HNoKqpXXXXbaXXXXXXXXXXXX_!!154567857.png)
9. 最后，要把本地最新的内容，推送回github上我们自己复刻的仓库里，执行 `git push`就可以了，其实你可以点击VS Code左下角的数字，它也会给你推送的。推送完成，左下角的数字变回0了：
![](https://img.alicdn.com/imgextra/i2/154567857/TB2u8MDqpXXXXbJXXXXXXXXXXXX_!!154567857.png)

# 4.新建分支，开始翻译

为每篇翻译工作新建一个分支，有利于后续的工作。

