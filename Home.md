Git: The stupid content tracker!

References
	* Training

		* Pro Git教程：https://git-scm.com/book/en/v2（有epub/pdf等在OneDrive） [20190306] @iYangyang
		* Learning Git Branching游戏：https://learngitbranching.js.org/（@YDJ）
	* Reference

		* Git Documentation: https://git-scm.com/docs/
		* Quick Reference：https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf
		* Git Cheat Sheet：https://github.com/flyhigher139/Git-Cheat-Sheet（很好用！中文版！）

Basic Concepts 基本概念
	* master vs origin/master：【20180828-02】

		* master is a local branch
		* origin/master is a remote branch (which is a local copy of the branch named "master" on the remote named "origin")
		* origin is a remote
	* Git分支：分支是用来将特性开发feature dev绝缘开来的。在你创建仓库的时候，master 是“默认的”分支。在其他分支上进行开发，完成后再将它们合并到主分支上。

		* 
	* Git文件结构：本地3 trees: working tree, index/stage, HEAD

		* [20190305_173828]
		* 工作区（Working Tree/ Working Directory）：实际文件；
		* 暂存区（Index/Stage）：临时保存改动，通常在.git/index；

			* 理解 [20190305@NeeraYu] 在Index看来，没有添加到index的文件就是HEAD的样子。
		* HEAD：指向最后一次提交的结果；
		* 版本库（Repository）：
		* 对象库（objects）：通常在.git/objects，当对工作区修改（或新增）的文件执行 "git add" 命令时，暂存区的目录树被更新，同时工作区修改（或新增）的文件内容被写入到对象库中的一个新的对象中，而该对象的ID被记录在暂存区的文件索引中【20180828-00】；
	* Working Repo v.s. Bare Repo: http://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/

Git Repo 创建
	* git clone <source_git_repo_path> <target_path>（从已有的 Git Repo 克隆）

		* --depth <depth_num>：只clone<depth_num>个commit（即只能查看最新的<depth_num>个commit，且所有文件的历史版本只支持<depth_num>个commit）。用depth选项clone叫shallow clone，否则为full clone。

git clone --depth 1 file://<source_git_repo_path> <target_path>


			* local clone（不是网络的）会忽略depth选项（warning会在命令行出现），需要用file://<source_git_repo_path>强行要求。
			* 目前git已经支持在shallow clone repo里进行commit/push等操作，git documentation写的限制从Git 1.9/2.0已经不存在了。[20190321_140103]
			* 本来有parents但是parents不在这个shallow clone里的commit后面会显示"(grafted)"[20190321_174428]
		* shallow clone 可以 commit/push/pull吗：https://stackoverflow.com/questions/6941889/is-it-safe-to-shallow-clone-with-depth-1-create-commits-and-pull-updates-aga
		* "file://" as path name prefix: 见下Pro Git书里Git on the Server-The Protocols-Local Protocol

If you just specify the path, Git tries to use hardlinks or directly copy the files it needs.If you specify file://, Git fires up the processes that it normally uses to transfer data over a network, which is generally much less efficient.The main reason to specify the file:// prefix is if you want a clean copy of the repository with extraneous references or objects left out — generally after an import from another VCS or something similar (see Git Internals for maintenance tasks).


			* [20190321@NeeraYu] 所以用不用"file://"来做local的full clone（不用"file://"做不了local的shallow clone）的两种情况，clone出来的repo不一样大！- -
	* git init：从零开始鼓捣一个 Git Repo。

Git 配置
	* git config

		* 读取位置（默认为 --local）

			* --system：系统
			* --global：当前用户
			* --local：当前repo
			* --file <filename>：特定文件

git config --global http.proxy:XXXXXXgit config --global --unset http.proxy

		* core.autocrlf：true / input / false [20200410@江江]

			* 
		* core.editor

			* vim
			* Code：VSCode

Git 查看 Repo / File 版本 / 状态
	* 文件管理

		* .gitignore：故意让Git忽略、不track的文件

			* .gitignore的Template：https://github.com/github/gitignore；【20180829-00-自定义Git-忽略特殊文件】
			* 规则：[Git忽略提交规则 - .gitignore配置运维总结 - 散尽浮华 - 博客园](https://www.cnblogs.com/kevingrace/p/5690241.html)
		* git ls-files：查看哪些文件在版本管理之下。
	* git reflog: 查看 local repo git操作

		* git reflog -1查看最新的一条，-2查看最新的2条，依此类推
	* git whatchanged：查看每个 commit 涉及到的文件
	* git log：查看commit

		* 查看某个文件的commit

git log <file_name>

		* 查看某个文件具体的commit内容

git log -p <file_name>
	* git blame

		* 查看<file_name>文件每句话都是从哪个commit来的。

git blame <file_namen>
	* git diff：各种不同的对比（"--cached" = "--staged"）[20190305_105758]

		* 
		* 查看从某个commit到HEAD的文件区别 [20190524] @iJing

git diff <commit_id>..HEAD <file_name>

		* 查看从某个 commit 到另一个 commit 修改了哪些文件 [20191014[获取Git修改的文件列表 - Jeremy__Liu的博客 - CSDN博客](https://blog.csdn.net/liujiong63/article/details/73067305)]

git diff --name-only <commit-1> <commit-2>

		* 同时查看 staged 的 diff
		* 可用于生成 patch 指令用的 patch

git diff -b -B --diff-filter=ACMRTUXB path1/ path2/ > a.patch #查找 path1, path2 下所有不同的文件git diff --diff-filter=M -u -w path1/ path2/ > a.patch #对本身的diffGit Commit 提交 / 拉
	* git stash：保存工作区文件入栈，以最后的Commit替代目前的工作区；

		* 此功能在使用决策上有争议（http://www.cppblog.com/deercoder/archive/2011/11/13/160007.html）
		* @江江 [20191218] 一般用在开发一半，不想 commit 但想 pull 或者 reset 的情况下。

			* git stash（git stash --include-untracked 可包含 untracked files，git stash --all 进一步包含 .gitignore 的文件 [https://codenong.com/835501/] ）
			* git pull <repo_to_pull_from> / git reset --hard <commit_to_reset_to> 等操作
			* git stash pop 或 git stash apply，其中 pop 等于 apply 并删除这条 stash 记录
			* 可能需要 merge conflict
		* 查看/移出 stash 记录

			* git stash list：查看有哪些 stash
			* git stash drop stash@{1}（可以选择移除哪一个）/ git stash clear（移除所有 stash 记录）[20200507]
			* git stash clean：删除所有缓存的
		* 查看详细的 stash 内容

			* git stash show <stash_name> 查看具体改了什么文件（-p option 可以查看具体改什么文件的什么地方）。[20200511]
	* git add：从working tree提交文件到index（即 stage，stage 是个动词），参数*则将提交所有（除了gitignore的）。

		* git add *：git status 里显示的 modified+new file 全都提交 [20200820]
		* git add -u：git status 里显示的 modified 全都提交（u=updated）[20200820]
		* 撤销git add（不会修改working tree的文件）：git reset HEAD <file>
		* git add某个文件的一部分

			* 法1：git add -e <file_path>

				* 会 pop 出这个 file 的 git diff，让用户在此基础上编辑，编辑完毕保存即进行 stage；编辑规则 [https://www.imooc.com/wenda/detail/572863]

新增内容：添加的内容由以“+”开头的行表示。可以通过删除任何加法行来防止它们暂存。删除内容：删除的内容由以“-”开头的行表示。您可以通过将“-”转换为“(空格)来防止它们移除。修改内容：修改后的内容由“-”行(删除旧内容)和“+”行(添加替换内容)表示。您可以通过将“-”行转换为“并删除”+“行来防止修改。请注意，只修改这对的一半可能会给索引带来令人困惑的变化。


			* 法2：git add -p <file_path>

				* 会 pop 出 git diff 中第一个 hunk（hunk 是一段连续的修改），并问你 Stage this hunk [y,n,q,a,d,/,e,?]?
				* 要 stage 就 y，不要 stage 就 n；如果有 hunk 不想整体处理，就选 e 然后进入前一个方法的状态编辑完这个 hunk。
				* 以此类推走过所有 hunk。
		* 交互式 git add（interactive）：git add -i [20200706]
	* git commit：从index提交文件到HEAD

		* tips：分开提交不同类型的修改（如Bug、Feature）；【20180830-00-入门篇-修改记录的提交】
		* git status：查看更改的文件

			* -uno：不查看 untracked files（git commit 也可用此参数），适用于没有新加文件需要 add 而且 repo 很大一次 status 要用很久的情况。[20191202]
		* git commit -m "short description!"
		* git commit不带参数跳出vim来写commit，第一行是short description，空一行之后的一切是optional extended description。
	* git push：将 HEAD push 到 remote
	* git fetch

		* git fetch --unshallow：将 shallow clone 变成 full clone [20190321_174728]
	* git pull：从 remote 拉回新的改动。

Git 各种进度管理 / 回退
	* <commit_id>

		* 除直接用 <commit_id> 外，如何表示 <commit_id> 相对 HEAD 的位置：HEAD^（HEAD 的上一个 commit）， HEAD~n（HEAD 之前 n 个 commit，n=1 为上一个 commit）。
	* git checkout：检出，文件操作最好加“--”用于区分分支操作（[20190305@NeeraYu] 但加不加都work）。

		* git checkout -- <file>：用Index<file>代替Working Tree<file>

			* p.s. HEAD指向的branch和commit不变
		* git checkout <commit_id/HEAD> -- <file/paths>：用<commit_id><file>代替Working Tree<file>和Index<file>。

			* p.s. 故若<commit_id><file>和HEAD<file>不同，则<commit_id><file>也会出现在Index。
			* p.s. HEAD指向的branch和commit不变。
			* p.s. 后可用git diff --cached/staged来查看从当前HEAD的状态到<commit_id>状态变化是什么。
	* git reset [20200212_141045]

		* git reset --soft <commit_id> (<file>)：撤销 <commit_id> 以上的 commit 到 index。
		* git reset (--mixed) <commit_id> (<file>)：撤销 <commit_id> 以上的 commit 到 index，再撤销 index 到 working tree（其中 --mixed 是默认参数）。

			* git reset HEAD (<file>)：撤销 index 到 working tree（即从Index移除<file>，"unstage"）
		* git reset --hard <commit_id> (<file>) : 撤销 <commit_id> 以上的 commit 到 index，再撤销 index 到 working tree，再撤销 working tree 的修改。（工作区也会被更改）

Git Repo / File 改动
	* git mv：移动

		* 文件 / 文件和文件夹重命名

			* what it actually does：mv <old> <new>, git add <new>, git remove <old> [20190701_134856]
	* git format-patch：生成 git 格式的 patch，但直接 git diff > file 也可用于 git apply。

git format-patch -1 <commit_id> #生成单个 commit 的 patch 在当前文件夹git format-patch HEAD^ #生成最近一次 commit 的 patch 在当前文件夹git format-patch <commit_id> <commit_id1> #生成 <commit_id> <commit_id1> 之间所有 commit 的 patch 在当前文件夹
	* git apply：将一个 git 格式的 patch 打进 repo。[https://www.devroom.io/2009/10/26/how-to-create-and-apply-a-patch-with-git/]

		* git apply --stat <patch_file>：查看<patch_file>会改掉此 repo 的哪些文件。
		* git apply --check <patch_file>：进行一个 dry run，查看git apply 这个 <patch_file>会出现什么 Error。
		* git apply <patch_file>：如果要将改动提交到一个 commit 可用 git am --signoff < <patch_file>
		* git apply --reject <patch_file>：如果有 patch 失败的文件，会在文件路径下生成一个 <file_name>.rej 文件。
	* git clean：删除 untracked files / dirs（https://blog.csdn.net/u013536313/article/details/92578694）

		* -f：删除 untracked files（不包含 gitignore 的）
		* -d：删除 dirs（不包含 gitignore 的）
		* -n：dry run——list 出来到底有哪些会被删掉。
		* -x：将 gitignore 的也一起删掉
		* i.e. git clean -fdx：将 repo 回退至刚被 clone 下来的样子。

Git Operations 操作
	* 冲突处理 Conflict

		* Case 1: git pull（用remote更新本地repo）和 git merge <branch>（合并分支）步骤中，若git自动合并（auto merge）改动失败（出现conflict）

			* 先 git commit 掉自己目前的修改 [20191203@iZheng]
			* git add -u（add 所有被更新了的文件）再 commit 掉写上 merge。
	* 推荐为软件发布创建标签。【20180828-01】

git tag 1.0.0 1b2e1d63ff

		* （1b2e1d63ff 是你想要标记的提交 ID 的前 10 位字符，或不到10位也可，只要唯一）。
	* 回退（git reset --hard HEAD^）的后悔药

		* git reflog查看未来的commit id；
	* 还原 repo 为某个版本的 clean 状态

		* git reset --hard <commit_id>
		* git clean -fdx（可先 git clean -nfdx 看看什么会被删掉）
	* 注意事项和好习惯

		* commit好的分开fix和add <feature>
		* @iJing 修改比较多的时候，将比较isolate的修改在local repo里分成单独的commit先提交掉。做一个大的feature时，确认修改不影响其他部分之后，可以先turn in（push）好使的部分，在之后慢慢添加功能。

HowTos
	* 如何对remote进行更改？

		* git status, git add, git commit, git push
	* 如何改变文件的读写权限？[20200303]

		* 查看当前文件夹里所有文件的权限 mode：git ls-tree HEAD
		* 给文件加上执行权限：git update-index --chmod=+x <file_name>
		* 给文件去除执行权限：git add --chmod=-x <file_name>
	* 如何git repo里导出单个文件/目录？[20190328_123301]

		* git archive --remote=<git_repo> <file_to_be_exported>：可以redirect到文件里。
	* 如何将单个文件在工作区还原成 commit_id 的版本？（通过 git diff 能显示从现在版本到 commit_id 版本的修改）

		* git checkout <commit_id> -- <file>
		* git reset HEAD -- <file>
	* 如何查看两个commit之间修改了什么文件？[20210125]

		* git diff --name-only <commit_1> <commit_2>
	* 如何处理 pull / merge <branch> / push 等操作造成的冲突 conflict？[20191203]

		* 先 git commit（将修改放进 HEAD）/ git stash（将修改暂存起来）当前的修改。
		* 进行可能造成冲突的操作：git pull / git pull/reset + git stash pop / git merge 等。
		* 挨个手动修改未自动合并成功的文件

			* <<<<<<<HEAD 和 |||||| 之间是 local 最新的 commit 状态
			* |||||| 和 ==== 是 remote 和 local 共同的根部状态
			* ===== 和 <<<<<commit_ID> 是 remote 最新的 commit 状态
		* 合并前用 git diff <source_branch> <target_branch> 预览差异【20180828-01】
		* 如果冲突内容是 commit 里的内容，在任何其他 git 操作之前必须完成手动 merge。挨个改完 git add + commit 即可；如果冲突内容是 working tree 里的内容，挨个改即可，不着急。
	* 如何从一个 git repo 取 commit 到另一个 git repo？

		1. 生成 patch 再 apply [20200529_184858]

			* git format-patch <r1>..<r2>    #生成两个commit间的修改的patch（包含两个commit. <r1>和<r2>都是具体的commit号，也可以是「HEAD」)
			* git apply --check <patch_file> #检查 patch 有什么 error，可以看到第一个 error，<patch_file>也可以是多个文件，用 ./path/*.patch 即可
			* git am <patch_file> #打 patch，am 和 apply 的区别在于 apply 只改文件，am 会将 commit 信息也写进 git repo
			* git am --continue #如果 am 有 error，修了文件后，git add，即可 continue。此命令与 git am --resolved 作用相同。
			* git am --abort #回到没有打 patch 的状态
			* 如果遇到 error 怎么办？

				1. （推荐）用 git apply --rejecct <patch_file> 单独 patch 相应文件（未发生冲突的部分会打上 patch），再根据 .rej 文件编辑 patch 文件，git am --abort，git am <patch_file> 重新打 patch。
				2. 用 git apply --rejecct <patch_file> 单独 patch 相应文件（未发生冲突的部分会打上 patch），再根据 .rej 文件编辑 code 本身，将 patch 涉及到的所有文件（不仅冲突文件）git add，git am --abort，git am --continue 继续打 patch。此方法无法确认冲突是不是真的被解决了，需要人工核实。故推荐第一种。
		2. 在要修改的 git repo 里新建分支将要被取 commit 的 git repo 内容导入，再 cherry-pick

			* [20200529_185147] [git合并不同仓库的修改_git_CoDiNg LiFe-CSDN博客](https://blog.csdn.net/trailbrazer/article/details/81118348)
	* 如何查看 local 未 push 的 commits？[20200819]

		* 查看 git commit ID：git cherry [Reference]
		* 查看 git commit ID + message：git cherry -v [Reference]
		* 查看 git log [Reference]

			* git log origin/master..HEAD

				* git diff 也可以这么用
			* git log --branches --not --remotes

				* git show 和 git whatchanged 也可以这么用
	* 如何使用 Branch 进行开发？[20201208 Git分支管理策略及简单操作 - 知乎 (zhihu.com)， git merge完branch之后要delete一个branch吗？_五味鱼头的博客-CSDN博客]

		* 新建分支

			* git checkout -b <new_branch_name> <branch_name_to_base_on>（不指定就是 master)
		* 合并分支（--no-ff：不用 fast-forward，就不会在删除分支后丢失分支信息）

			* git checkout <branch_name_to_base_on>
			* git merge --no-ff <new_branch_name>
		* 删除分支

			* git branch -d <new_branch_name>
			* git branch -r -d origin/<new_branch_name>
			* git push origin :<new_branch_name>
			* git branch -a 查看

参考：
	* 【20180830-00】Git教程：http://www.runoob.com/git/git-tutorial.html

		* [20190305_173828] Git 工作区、暂存区和版本库 http://www.runoob.com/git/git-workspace-index-repo.html
	* 【20180828-01】Git简明指南：http://www.runoob.com/manual/git-guide/
	* 【20180828-02】In Git, what is the difference between origin/master vs origin master?：https://stackoverflow.com/questions/18137175/in-git-what-is-the-difference-between-origin-master-vs-origin-master
	* 【20180829-00】Git教程（廖雪峰的网站）：https://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000
	* 【20180830-00】猴子都能懂的Git入门-入门篇：https://backlog.com/git-tutorial/cn/intro/intro1_1.html
	* [20190305_105758] How do I show the changes which have been staged? https://stackoverflow.com/questions/1587846/how-do-i-show-the-changes-which-have-been-staged
	* [20190321_140103] Is it safe to shallow clone with --depth 1, create commits, and pull updates again? https://stackoverflow.com/questions/6941889/is-it-safe-to-shallow-clone-with-depth-1-create-commits-and-pull-updates-aga/21217267#21217267
	* [20190321_174428] What exactly is a “grafted” commit in a shallow clone? https://stackoverflow.com/questions/27296188/what-exactly-is-a-grafted-commit-in-a-shallow-clone
	* [20190321_174728] How to convert a Git shallow clone to a full clone? https://stackoverflow.com/questions/6802145/how-to-convert-a-git-shallow-clone-to-a-full-clone
	* [20190328_123301] Retrieve a single file from a repository https://stackoverflow.com/questions/1125476/retrieve-a-single-file-from-a-repository
	* [20190701_134856] Rename files and folders with git https://www.patrick-wied.at/blog/rename-files-and-folders-with-git
	* [][20190321_181520] https://stackoverflow.com/questions/38683512/why-git-shallow-clone-can-have-more-commits-than-depth 待看！！！
	* [x][20200529_184858] [如何用git命令生成Patch和打Patch - 青山牧云人 - 博客园](https://www.cnblogs.com/ArsenalfanInECNU/p/8931377.html)