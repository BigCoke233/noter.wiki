> 若要查看中文文档，请点击[这里](https://github.com/BigCoke233/noter/wiki/Installing-%7C-%E5%AE%89%E8%A3%85%E7%A8%8B%E5%BA%8F#%E8%8E%B7%E5%8F%96%E6%BA%90%E6%96%87%E4%BB%B6)
# Get Noter
You can download the repository or use command-line to get the files.
```git
$ git clone https://github.com/BigCoke233/noter
```
Then you get the developing version of Noter. But you'd better not use this version because there may be some bugs.

I advise you to download the latest release in the [Realeases](https://github.com/BigCoke233/noter/releases) page. Releases are usually compressed and have less bugs.

# Build
Noter is static so that you do not need to put it into a special enviroment. Just upload it to your server or build it with GitHub Pages.  
After uploading, try visiting your website. And you'll see the content of my blog on your site if nothing's wrong.

# Settings
To let Noter show the content you want to see, you need to change the options in the `config.js`.
```javascript
var _config = {
    //Information
    blog_name       : 'Eltrac\'s Note',//The name of your site.
    blog_des        : 'I program to make the world full of love.',//Description
    //GitHub Api
    owner           : 'BigCoke233',//You GitHub account name
    repo            : 'codePost',//The repository for recording posts on GitHub
    access_token    : 'token_part_1'+'token_part_2',//Personal access token
    //Reading
    per_page        : '6',//The number of posts that shows on one page.
    //theme
    theme           : 'default',//The name of theme that you're using.
    //gitalk
    gitalk_repo     : 'codeComment',//The repository for recording comments on GitHub
    clientID        : 'String',
    clientSecret    : 'String'
}
```
If you can understand these options by the annotation, you can jump to the next part.
> The annotation of the raw file is in Chinese, I changed it into English.

## Information
Set the information about your site. I think they're easy for you so that there's no need for me to explain them one by one.
```
    blog_name       : 'Eltrac\'s Note',
    blog_des        : 'I program to make the world full of love.',
```

## GitHub API
Set the `owner` to your GitHub account name and the `repo` to your repository for keeping the content of the articles(posts).
```
    owner           : 'BigCoke233',
    repo            : 'codePost',
```

## Token
If Noter requests data from GitHub API too many times in a short time. GitHub would prevent Noter from requesting. Then Noter can't show the content. So we need a Personal access token to let GitHub not to prevent requesting data. If you don't have one, click [here](https://github.com/settings/tokens) to get one.
```
    access_token    : 'token_part_1'+'token_part_2',//Personal access token
```

## Reading
There couldn't be too many articles in one page. So you must set a number to limit.
```
    per_page        : '6',
```

## Theme
Set the name of theme to let Noter knows which theme you're using so that it can include correct JavaScript file. If the theme you set can't be found in the `themes` folder, Noter can't show the content.
```
    theme           : 'default',
```

## Gitalk
We use Gitalk as the comment system for Noter. It also need a repository to keep comments and [OAuth Apps](https://github.com/settings/developers) to get access to let users log in by their GitHub account. OAuth Apps would provide `ClientID` and `ClientSecret`.
```
    gitalk_repo     : 'codeComment',
    clientID        : 'String',
    clientSecret    : 'String'
```

## Theme Options
The themes for Noter always have a `config.js` in it. You'd better change the options in it.

# Afterword
Now, you've installed Noter and finished the options of it.

---

> The following is in Chinese. [Back to the English doc](https://github.com/BigCoke233/noter/wiki/Installing-%7C-%E5%AE%89%E8%A3%85%E7%A8%8B%E5%BA%8F#get-noter)
# 获取源文件
你可以直接下载仓库，或者使用命令行克隆仓库。
```git
$ git clone https://github.com/BigCoke233/noter
```

这样你得到的就是开发版的 Noter，内容是最新的，但我并不能保证它没有问题。  

所以我建议你下载 [Releases](https://github.com/BigCoke233/noter/releases) 页面的最新发行版。发行版通常都经过了压缩，体积更小，并且 Bug 会更少，比较稳定。

# 搭建
Noter 本身是~~一揽子~~静态文件，后台数据依托 GitHub issues，所以不需要任何环境，直接丢进你的服务器就好。当然你也可以选择使用 GitHub Pages 搭建，创建一个仓库，将源文件上传至仓库，或者直接 Fork，再启用 GitHub Pages 就好。  
现在尝试访问你的域名，看到的将会是我的博客。

# 配置
为了让 Noter 呈现我们想要的内容，你需要修改根目录下的`config.js`文件。
```javascript
var _config = {
    //基础设置
    blog_name       : 'Eltrac\'s Note',
    blog_des        : '写代码是热爱，写到世界充满爱',
    //GitHub Api
    owner           : 'BigCoke233',
    repo            : 'codePost',
    access_token    : 'token_part_1'+'token_part_2',
    //Reading
    per_page        : '6',
    //theme
    theme           : 'default',
    //gitalk 评论
    gitalk_repo     : 'codeComment',
    clientID: 'String',
    clientSecret: 'String'
}
```

源文件里每个设置项都有关于它的注释，如果你能够理解，就可以跳过接下来的部分。

## 基础配置
这两个设置项分别是**博客名称**和**博客简介**。（注意，如果有特殊字符出现，需要用`\`进行转义，比如`'`就需要写成`\'`）
```
    blog_name       : 'Eltrac\'s Note',
    blog_des        : '写代码是热爱，写到世界充满爱',
```

## GitHub Api
这两个设置项用于配置`GitHub API`，来指定储存文章的仓库。`owner`写上你的 GitHub 用户名，`repo`写上你用来储存文章 issues 的仓库（没有就新建一个）。
```
    owner           : 'BigCoke233',
    repo            : 'codePost',
```

## Token
如果短时间内向 GitHub API 请求的次数超过一定程度，则会阻止程序继续请求内容，这时我们就需要一个`token`来使 GitHub API 对我们不做限制。你可以到[这里](https://github.com/settings/tokens)创建一个`token`。  
注意，填写`token`的时候需要将其拆成两部分，从中间任意位置分开，分别填写在 `token_part_1` 和 `token_part_2` 的位置。
```
    access_token    : 'token_part_1'+'token_part_2',
```

## Reading
目前阅读设置就只有一个`per_page`设置项，用来声明每页显示的文章数量。
```
    per_page        : '6',
```

## Theme
这个设置项用来指定你正在使用的主题的目录名，默认是`default`，如果`/themes`目录下没有指定的主题，则会发生错误。
```
    theme           : 'default',
```

## Gitalk
Noter 的评论基于 [Gitalk](https://github.com/gitalk/gitalk) ，你需要再指定一个用来储存评论的仓库`gitalk_repo`（注意：储存文章的仓库和评论仓库不能是同一个）。同时你还需要到[这里](https://github.com/settings/developers)申请 `ClientID` 和 `ClientSecret`。
```
    gitalk_repo     : 'codeComment',
    clientID        : 'String',
    clientSecret    : 'String'
```

## 主题设置
每一个主题都会有一个独立的 `config.js`，你需要根据主题的注释对主题进行配置。

# 最后
到这里，你已经完成了 Noter 的安装和配置了，现在打开你的博客看看8。