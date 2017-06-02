Welcome to the hello-word wiki!
# Readme Github
issues（特别重要或大众关注的） 类似于email的问题跟踪系统;
Wiki 知识文库。
Pull 推送。
Gist 粘贴数据的工具。（保持了一定的数据，可以用于嵌入其他网页代码）

# 开通Wiki

[GitHub](https://github.com/juengs/hello-word.git)
> https://github.com/juengs/hello-word.git

[[https://github.com/juengs/hello-word/wiki]]

下面的内容可无视，用GitHub在线编辑功能就足够了。下载用GitHub Desktop(仓库，分枝，同步，提交，评论)足够。

    pull拉(主动请求) push推(服务器推送)

git pull会将本地库更新至远程库的最新状态
git fetch只会将本地库所关联的远程库的commit id更新至最新
![pull](http://img.blog.csdn.net/20150104153019820?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvYTE5ODgxMDI5/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)
***
git 以 commit 为基础，不以文件或目录为基础，即使你修改了两个不同路径的文件，后一次修改也依赖于前一次。

所以在每次 push 之前必须 pull.
***
* 建立分支 一个d盘文件分支(d) 一个e盘文件分支(e) 一个原有的master分支
* 先pull master分支
* merge d into master
* merge e into master
* push
* commit
***
merge 融入 origin 根源
***


![](http://www.yangzhiping.com/images/tech/gollum/github_wiki.png)

（问题：无法clone）
     \> [https://github.com/juengs/hello-word.wiki.git]  not
***

## 关键步骤
  gollum. 
打开命令提示符，git clone下相应维基的git地址，请格外注意，地址是在你的个人博客的git地址之前加上wiki：

    `cd ~/dev/learn
    git clone git@github.com:https://github.com/juengs/hello-word/wiki wiki`

clone成功之后，进入wiki相应目录，上述Git Clone的网址也可以在开通Wiki之后的Git Access栏目查看。

    `cd wiki`
新建Gemfile文件，内容如下：

    `source "http://rubygems.org"
    gem 'redcarpet'
    gem "grit", '~> 2.5.0', git: 'https://github.com/gitlabhq/grit.git', ref:'42297cdcee16284d2e4eff23d41377f52fc28b9d'
    gem 'gollum',git: 'https://github.com/gollum/gollum.git'`

运行：
    `bundle install `

即已安装成功gollum等。然后运行：
     `gollum`
就可以在本地启动成功维基。打开网址：'    [http://0.0.0.0:4567/]'，如下图所示：

![](http://www.yangzhiping.com/images/tech/gollum/gollum.png)

##云端备份

现在，可以在wiki目录下面，像任何一个git库操作一样，正常提交本地对维基内容的修改。一切将自动保存在你的Github上的个人博客网站的wiki目录下面。如：

     `cd ~/dev/learn/wiki
     git add .
     git commit -am"维基的一些变更“
     git push`

##配置随机启动
安装pow之后，即可配置随机启动。在根目录下创建config.ru文件，填入以下内容：

    `#!/usr/bin/ruby
    require 'rubygems'
    require 'gollum/app'
 
    gollum_path = '/Users/ouyang/dev/github/ouyang/wiki'
 
    disable :run
 
    configure :development, :staging, :production do
     set :raise_errors, true
     set :show_exceptions, true
     set :dump_errors, true
     set :clean_trace, true
    end
 
    $path = gollum_path
    Precious::App.set(:gollum_path, gollum_path)
    Precious::App.set(:wiki_options, {})
    run Precious::App`

请记住，将gollum_path 改为你的wiki所在目录。更多配置参见：gist5693143

然后使用pow链接到该wiki目录。就可以使用类似于wiki.dev网址打开维基。