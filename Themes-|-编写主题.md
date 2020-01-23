> 若要查看中文文档，请点击[这里](https://github.com/BigCoke233/noter/wiki/Themes-%7C-%E7%BC%96%E5%86%99%E4%B8%BB%E9%A2%98#%E6%96%87%E4%BB%B6%E7%BB%93%E6%9E%84)
> You'll learn how to make a theme for Noter in this page. If you can't program in JavaScript and know little about Fron-end. You'd better not continue to read.

# File Structure
You'll see this structure in the Default theme folder.
```
css
  |-- style.css
img
  |-- banner.jpg
config.js
theme.js
```
Among them, the `config.js` and `theme.js` are **necessary**.
- `config.js`: The settings of the theme.
- `theme.js`: The script to nest.

# Config.js
The `<script>` tag of `config.js` is alway in front of the one of `theme.js`.  
View the `config.js` of Default theme, you'll see a js object in it like the one in `config.js` of Noter.
```javascript
var theme_config = {
    //Navigation Title
    nav_title: 'Eltrac\'s Note'
}
```

You can use the option like this.
```javascript
theme_config['attr'];
theme_config.attr;
```

# Theme.js
It's the main JavaScript file of a theme. Let's view the one in Default theme.
## Information
You can see the annotation that include the information about this theme. It's not necessary. But it's useful so that you'd better write one first.
```javascript
/**
 *  Default
 *  The default theme of Noter.
 *
 *  #Author:  Eltrac
 *  #License: MIT
 */
```

## Content
We set varriables to keep the content of every part in the page.
```javascript
/**
 *  Content
 */
/* script tags in head */
var theme_header_js = '<script src="https://cdnjs.cloudflare.com/ajax/libs/mdui/0.4.3/js/mdui.min.js" integrity="sha256-czQNy3ygtVNeyJKT2CrwVzzDBa9VfksAad4F6y2oad4=" crossorigin="anonymous"></script>';

/* link tag for css in head */
var theme_header_css = '<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/mdui/0.4.3/css/mdui.min.css" integrity="sha256-6qmBnKuMpat5q87DddBqPCow5gfT/seDX7MMCqcF23g=" crossorigin="anonymous" /><link rel="stylesheet" href="themes/default/css/style.css"><link href="https://fonts.googleapis.com/css?family=Noto+Sans+SC:300&display=swap" rel="stylesheet">';

/* header */
var header_content = '<div class="mdui-toolbar mdui-color-theme nav"><a href="javascript:;" onclick="mdui.snackbar(\'A useless button.\')" class="mdui-btn mdui-btn-icon"><i class="mdui-icon material-icons">menu</i></a><span class="mdui-typo-title"><a href="#/" class="nav-title" style="color:#000;text-decoration:none;">Noter</a></span><div class="mdui-toolbar-spacer"></div><a href="javascript:;" onclick="location.reload();" class="mdui-btn mdui-btn-icon"><i class="mdui-icon material-icons">refresh</i></a></div><div class="banner"><div class="banner-mask banner-content"><h1 class="banner-title">Noter</h1><p class="banner-des">To be a noter.</p></div></div>';

/* Post list */
var listTpl_content = '{{#posts}}<div class="mdui-col-sm-6"><div class="mdui-card post-item mdui-hoverable"><div class="mdui-card-content"><div class="mdui-card-primary post-title"><div class="mdui-card-primary-title"><a href="#post/{{number}}">{{title}}</a></div><div class="mdui-card-primary-subtitle"><a href="{{user.html_url}}">{{user.login}}</a> | <span class="datetime">{{formatTime(created_at)}}</span></div></div><div class="mdui-card-content post-excerpt">{{{markdown2HTML(body)}}}</div><div class="mdui-card-actions"><a href="#post/{{number}}" class="mdui-float-right mdui-btn mdui-ripple">Read more</a></div></div></div></div>{{/posts}}{{#prev}}<a href="#p{{page-1}}" class="prev">&lt;</a>{{/prev}}{{#next}}<a href="#p{{page+1}}" class="next">&gt;</a>{{/next}}';

/* Post content */
var detailTpl_content = '{{#post}}<main class="mdui-container"><div class="mdui-card post-body"><div class="mdui-card-content"><div class="mdui-typo post-content"><h1 class="post-heading">{{title}}</h1><span class="create_at"><a href="{{user.html_url}}">{{user.login}}</a> Created at {{formatTime(created_at)}}</span><div class="mdui-divider"></div><div class="content">{{{markdown2HTML(body)}}}</div></div></div></div></main>{{/post}}';

/* Footer */
var footer_info = '<p class="mdui-typo">&copy; 2019 <span class="footer-name">Eltrac\'s Note</span> | Under <a href="https://creativecommons.org/licenses/by/4.0/deed.zh">CC BY 4.0</a> License<br>Powered by <a href="https://github.com/BigCoke233/noter">Noter</a> made by <a href="https://guhub.cn">Eltrac</a></a></p>';

/* Loading Anmation */
var loading_animation = '<center class="center"><div class="loader"><div class="outer"></div><div class="middle"></div><div class="inner"></div></center>';
```

### Script and css in `<head>`
The two varriables is used for keeping Link tags for css and script tags for JavaScript. Then them will output in the `<head>` tag.

```
/* script tags in head */
var theme_header_js = 'Script Tags';

/* link tags for css in head */
var theme_header_css = 'CSS Link Tags';
```

They will output in `<!-- theme_header_css -->` and `<!-- theme_header_js -->`.
```html
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
    <title>加载中...</title>
    <!-- css -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/gitalk@1/dist/gitalk.css">
    <div id="header-css"><!-- theme_header_css --></div>
    <!-- script -->
    <script src="https://cdn.bootcss.com/jquery/3.4.1/jquery.min.js"></script>
    <script src="https://unpkg.com/embed-js@5.0.4/umd/embed.js"></script>
    <script src="assets/director.min.js"></script>   
    <script src="assets/ractive.min.js"></script>    
    <script src="assets/marked.min.js"></script>   
    <script src="config.js"></script>
    <div id="header-js"><!-- theme_header_js --></div>
  </head>
```

### Header & Footer
These two varriables is used for keeping the content of header and footer.
```javascript
var header_content = 'Header Content';
var footer_info = 'Footer Content';
```

They shows here.
```html
<body>
  <!-- Header  -->
  <header id="header-content"><!-- header_content  --></header>
  <!-- ...... -->
  <!-- Footer -->
  <footer class="footer" id="footer-info"><!-- footer_content  --></footer>
  <!-- ... some script tags ... -->
</body>
```

### Post list and post content
`var listTpl_content` keeps the structure of post list. Let's have break the text string and have a look.
```
{{#posts}}
<div class="mdui-col-sm-6">
  <div class="mdui-card post-item mdui-hoverable">
    <div class="mdui-card-content">
      <div class="mdui-card-primary post-title">
        <div class="mdui-card-primary-title"><a href="#post/{{number}}">{{title}}</a></div>
        <div class="mdui-card-primary-subtitle"><a href="{{user.html_url}}">{{user.login}}</a> | 
        <span class="datetime">{{formatTime(created_at)}}</span>
      </div>
    </div>
    <div class="mdui-card-content post-excerpt">{{{markdown2HTML(body)}}}</div>
    <div class="mdui-card-actions">
      <a href="#post/{{number}}" class="mdui-float-right mdui-btn mdui-ripple">Read more</a>
    </div>
  </div>
  </div>
</div>
{{/posts}}

{{#prev}}<a href="#p{{page-1}}" class="prev">Previous</a>{{/prev}}
{{#next}}<a href="#p{{page+1}}" class="next">Next</a>{{/next}}
```

Between `{{#posts}}` and `{{#posts}}`, there's the structure of the post list. And you can see many varriables like `{{number}}` in it. You can use them when you write.
- `{{number}}`: The only ID of article，#post/{{number}} is the path(permalink) of the article。
- `{{user.login}}`: The name(GitHub account name) of the author.
- `{{user.html_url}}`: The GitHub personal page of the author.
- `{{formatTime(created_at)}}`: The creating date of the article.
- `{{{markdown2HTML(body)}}`: The content of the article (in HTML).
- `{{page-1}}`和`{{page+1}}`: The ID of the previous page and the next page，`#p{{page-1}}` and `#p{{page+1}}` are the path(permalink) of these pages.

`var detailTpl_content` is used for keeping the structure of post content. Like `var listTpl_content`, you must start it with `{{#posts}}` and end it with `{{#posts}}`. And the varriables above is still workable in `var detailTpl_content`.

The post list and post content would output in the place of `<!-- Posts Output -->`.
```html
<!-- Header  -->
<header id="header-content"><!-- ... ---></header>
<!-- Main(Posts) -->
<div id="container"><div id="container-inner">
  <!-- Posts Output -->
</div></div>
```

### Loading Animation
Before Noter finish requesting data from GitHub API and show it in the page, it'll show an animation to let users know the page is still loading.
```javascript
var loading_animation = '';
```
Write HTML in this varriable, and you'd better use CSS to do the animation instead of JavaScript.

## Functions
These functions are necessary even if you don't need to use them. You must write them into the `theme.js`.
```javascript
var afterLoading = function() {
    //after finishing loading pages
    //after loding animation
};
var afterPost = function() {
    //after finishing loading the post content page
}
var beforePost = function() {
    //before finishing loading the post content page
}
/* load options */
var loadOptions = function() {
    //load the options
    $('.banner-title').text(_config['blog_name']);
    $('.banner-des').text(_config['blog_des']);
    $('.footer-name').text(_config['blog_name']);
    $('.nav-title').text(theme_config['nav_title']);
}
```

## Nest
You just need to copy and paste.
```
/**
 *  Include
 */
//js
$("#header-js").prepend(theme_header_js);
//css
$("#header-css").append(theme_header_css);
//header
$("#header-content").html(header_content);
//post list
$("#listTpl").html(listTpl_content);
//post content
$("#detailTpl").html(detailTpl_content);
//footer
$("#footer-info").html(footer_info);
//loading animation
$("#loader").html(loading_animation);
```

# ID list
You've just finished making your theme. If you want more function, the following list may help you.

- #header-css：where `var header_css` output.
- #header-js：where `var header_js` output.
- #header-content：Header, follwing the `<body>`.
- #container：Where post list, post content and loading animation output.
- #comment：Where Gitalk output.
- #footer-info：Footer.
- #listTpl：The script tag to set the structure of post list
- #detailTpl：The script tag to set the structure of post content


---
> The following is in Chinese. [Back to the English doc.](https://github.com/BigCoke233/noter/wiki/Themes-%7C-%E7%BC%96%E5%86%99%E4%B8%BB%E9%A2%98#%E6%96%87%E4%BB%B6%E7%BB%93%E6%9E%84)
> 如果你对前端（HTML+CSS+JavaScript）不了解，建议你先去学习再尝试编写主题。
# 文件结构
打开 Default 主题，你会看到这样的目录结构。
```
css
  |-- style.css
img
  |-- banner.jpg
config.js
theme.js
```
其中，`config.js`和`theme.js`是必须的。
- `config.js`：储存主题的配置
- `theme.js`：进行嵌套工作、书写脚本

# Config.js
Noter 在嵌套主题时，会先引入`config.js`，所以你不必担心浏览器会找不到配置项。  
现在我们打开 Default 主题的 `config.js`，你会看到一个名为`theme_config`的对象：
```javascript
var theme_config = {
	//导航标题
	nav_title: 'Eltrac\'s Note'
}
```
你也可以把这个对象命名成其他的内容，只要遵循变量命名的规范，不过我还是建议你将它命名为`theme_config`，我们不确定未来版本 Noter 是否会调用主题的设置。

如果要使用这些这些设置项，你有两种方法。
```javascript
theme_config['属性名'];
theme_config.属性名;
```

# theme.js
这个文件就是主题进行嵌套的主要文件了，这里我们仍以 Default 主题的`theme.js`为例。  

## 主题信息
首先映入眼帘的就是表示主题信息的注释，这不是必须的，但我还是建议写一下。
```javascript
/**
 *  Default
 *  写作程序 Noter 的默认主题
 *
 *  #Author:  Eltrac
 *  #License: MIT
 */
```

## 内容
然后是内容，把主题各个部分的内容储存在变量中，方便调用和修改。
```javascript
/**
 *  Content
 *  内容
 */
/* 头部输出 js */
var theme_header_js = '<script src="https://cdnjs.cloudflare.com/ajax/libs/mdui/0.4.3/js/mdui.min.js" integrity="sha256-czQNy3ygtVNeyJKT2CrwVzzDBa9VfksAad4F6y2oad4=" crossorigin="anonymous"></script>';

/* 头部输出 css */
var theme_header_css = '<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/mdui/0.4.3/css/mdui.min.css" integrity="sha256-6qmBnKuMpat5q87DddBqPCow5gfT/seDX7MMCqcF23g=" crossorigin="anonymous" /><link rel="stylesheet" href="themes/default/css/style.css"><link href="https://fonts.googleapis.com/css?family=Noto+Sans+SC:300&display=swap" rel="stylesheet">';

/* 页眉 */
var header_content = '<div class="mdui-toolbar mdui-color-theme nav"><a href="javascript:;" onclick="mdui.snackbar(\'我只是占位的 _(:з」∠)_...\')" class="mdui-btn mdui-btn-icon"><i class="mdui-icon material-icons">menu</i></a><span class="mdui-typo-title"><a href="#/" class="nav-title" style="color:#000;text-decoration:none;">Noter</a></span><div class="mdui-toolbar-spacer"></div><a href="javascript:;" onclick="location.reload();" class="mdui-btn mdui-btn-icon"><i class="mdui-icon material-icons">refresh</i></a></div><div class="banner"><div class="banner-mask banner-content"><h1 class="banner-title">Noter</h1><p class="banner-des">To be a noter.</p></div></div>';

/* 文章列表 */
var listTpl_content = '{{#posts}}<div class="mdui-col-sm-6"><div class="mdui-card post-item mdui-hoverable"><div class="mdui-card-content"><div class="mdui-card-primary post-title"><div class="mdui-card-primary-title"><a href="#post/{{number}}">{{title}}</a></div><div class="mdui-card-primary-subtitle"><a href="{{user.html_url}}">{{user.login}}</a> | <span class="datetime">{{formatTime(created_at)}}</span></div></div><div class="mdui-card-content post-excerpt">{{{markdown2HTML(body)}}}</div><div class="mdui-card-actions"><a href="#post/{{number}}" class="mdui-float-right mdui-btn mdui-ripple">开始阅读</a></div></div></div></div>{{/posts}}{{#prev}}<a href="#p{{page-1}}" class="prev">上一页</a>{{/prev}}{{#next}}<a href="#p{{page+1}}" class="next">下一页</a>{{/next}}';

/* 文章内容 */
var detailTpl_content = '{{#post}}<main class="mdui-container"><div class="mdui-card post-body"><div class="mdui-card-content"><div class="mdui-typo post-content"><h1 class="post-heading">{{title}}</h1><span class="create_at"><a href="{{user.html_url}}">{{user.login}}</a> 发表于 {{formatTime(created_at)}}</span><div class="mdui-divider"></div><div class="content">{{{markdown2HTML(body)}}}</div></div></div></div></main>{{/post}}';

/* 页脚 */
var footer_info = '<p class="mdui-typo">&copy; 2019 <span class="footer-name">Eltrac\'s Note</span> | Under <a href="https://creativecommons.org/licenses/by/4.0/deed.zh">CC BY 4.0</a> License<br>Powered by <a href="https://github.com/BigCoke233/noter">Noter</a> made by <a href="https://guhub.cn">Eltrac</a></a></p>';

/* 加载动画 */
var loading_animation = '<center class="center"><div class="loader"><div class="outer"></div><div class="middle"></div><div class="inner"></div></center>';
```

### 头部输出 js & css
前两个变量用于在`<head>`标签中输出 css 和 js，`var theme_header_js`会输出在自带 js 脚本之后，而`var theme_header_css`则输出在这些脚本之前，自带 css 的 link 标签之后。
```javascript
/* 头部输出 js */
var theme_header_js = 'Script Tags';

/* 头部输出 css */
var theme_header_css = 'CSS Link Tags';
```
如果你清楚这两个变量所储存的内容具体会输出在哪，那么可以看看`index`有关这部分的内容。
```html
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
    <title>加载中...</title>
    <!-- css -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/gitalk@1/dist/gitalk.css">
    <div id="header-css"><!-- theme_header_css --></div>
    <!-- script -->
    <script src="https://cdn.bootcss.com/jquery/3.4.1/jquery.min.js"></script>
    <script src="https://unpkg.com/embed-js@5.0.4/umd/embed.js"></script>
    <script src="assets/director.min.js"></script>   
    <script src="assets/ractive.min.js"></script>    
    <script src="assets/marked.min.js"></script>   
    <script src="config.js"></script>
    <div id="header-js"><!-- theme_header_js --></div>
  </head>
```

### 页眉
`var header_content`用于储存输出在页眉（紧跟在 body 开始标签之后）的内容。
```javascript
var header_content = 'Header Content';
```
它会被输出在这个位置。
```html
<body>
  <!-- Header  -->
  <header id="header-content"><!-- header_content  --></header>
  <!-- ...... -->
</body>
```

## 页脚
`var footer_info`用于储存输出在页脚（紧跟在自带的 script 标签之前）的内容。
```javascript
var footer_info = 'Footer Content';
```

## 文章列表和内容
`var listTpl_content`用于定义文章列表，虽然 js 变量的文本必须在一行，但我们可以先把它拆开来。
```
{{#posts}}
<div class="mdui-col-sm-6">
  <div class="mdui-card post-item mdui-hoverable">
    <div class="mdui-card-content">
      <div class="mdui-card-primary post-title">
        <div class="mdui-card-primary-title"><a href="#post/{{number}}">{{title}}</a></div>
        <div class="mdui-card-primary-subtitle"><a href="{{user.html_url}}">{{user.login}}</a> | 
        <span class="datetime">{{formatTime(created_at)}}</span>
      </div>
    </div>
    <div class="mdui-card-content post-excerpt">{{{markdown2HTML(body)}}}</div>
    <div class="mdui-card-actions">
      <a href="#post/{{number}}" class="mdui-float-right mdui-btn mdui-ripple">开始阅读</a>
    </div>
  </div>
  </div>
</div>
{{/posts}}

{{#prev}}<a href="#p{{page-1}}" class="prev">上一页</a>{{/prev}}
{{#next}}<a href="#p{{page+1}}" class="next">下一页</a>{{/next}}
```
在这部分，`{{#posts}}`和`{{/posts}}`用于标记一个文章项目的开始和结束。简单的来说，在`{{#posts}}`和`{{/posts}}`之间的内容就是每一个文章项目的 html 结构。而在`{{#prev}}{{/prev}}`和`{{#next}}{{/next}}`中的就是文章分页中的上一页和下一页。
在这之中，你还能看到一些变量，你可以在书写文章结构的时候使用他们。
- `{{number}}`：文章的唯一 id，`#post/{{number}}`就是文章的路径。
- `{{user.login}}`：文章作者的名字
- `{{user.html_url}}`：文章作者的 GitHub 主页链接
- `{{formatTime(created_at)}}`：文章的创建时间
- `{{{markdown2HTML(body)}}}`：文章的内容（html）
- `{{page-1}}`和`{{page+1}}`：上一页和下一页的页面 id，`#p{{page-1}}`和`#p{{page+1}}`则是上一页和下一页的路径

`var detailTpl_content`用于定义文章内页，与文章列表类似，你需要用`{{#posts}}`和`{{/posts}}`把 html 结构包裹起来，在文章列表中能使用的变量，在文章内容中也同样适用。
```
{{#post}}
<main class="mdui-container">
  <div class="mdui-card post-body">
    <div class="mdui-card-content">
      <div class="mdui-typo post-content">
        <h1 class="post-heading">{{title}}</h1>
        <span class="create_at"><a href="{{user.html_url}}">{{user.login}}</a> 
        发表于 {{formatTime(created_at)}}</span>
        <div class="mdui-divider"></div>
        <div class="content">{{{markdown2HTML(body)}}}</div>
      </div>
    </div>
  </div>
</main>
{{/post}}
```

文章列表和文章内容会被输出在这个地方。
```html
<!-- Header  -->
<header id="header-content"><!-- ... ---></header>
<!-- Main(Posts) -->
<div id="container"><div id="container-inner">
  <!-- Posts -->
</div></div>
```

### 加载动画
在 Noter 将从 GitHub API 的内容获取过来并呈现给用户之前，会显示一个加载动画。在这之后它会被文章内容给覆盖。
```
var loading_animation = '';
```
我建议你书写 html 结构后，用 css 实现动画效果，而不是使用 js 脚本。

## 函数
这些函数是必须的，即使你不需要他们，也要将他们书写在`theme.js`内。他们的作用注释写得很清楚。
```javascript
var afterLoading = function() {
    //页面加载完成后（包括文章页面）
    //即加载动画播放完毕之后
};
var afterPost = function() {
    //仅文章加载完毕后
}
var beforePost = function() {
    //文章加载完毕前
}
/* 加载设置 */
var loadOptions = function() {
    //加载设置项，包括 Noter 自带设置和主题设置
    $('.banner-title').text(_config['blog_name']);
    $('.banner-des').text(_config['blog_des']);
    $('.footer-name').text(_config['blog_name']);
    $('.nav-title').text(theme_config['nav_title']);
}
```

## 嵌套
接下来要完成主题的嵌套，如果你是完全按照我之前的方法，将内容储存在变量中的话，那么直接复制这段就好。
```javascript
/**
 *  Include
 *  嵌套
 */
//输出 js
$("#header-js").prepend(theme_header_js);
//输出 css
$("#header-css").append(theme_header_css);
//页眉
$("#header-content").html(header_content);
//嵌套文章列表
$("#listTpl").html(listTpl_content);
//嵌套文章内容
$("#detailTpl").html(detailTpl_content);
//页脚
$("#footer-info").html(footer_info);
//加载动画
$("#loader").html(loading_animation);
```

到此，基本的主题嵌套就完成了。

---

# 拓展
有些不太常用的内容在上面没有介绍到，这里我们给 Noter 自带的 id 和 class 列一个表，方便你对这些元素进行操作。

## id
- #header-css：`var header_css`输出的地方，位于自带的 link 标签之后，script 标签之前
- #header-js：`var header_js`输出的地方，位于`<head>`标签内的 script 之后
- #header-content：页眉，紧跟在`<body>`开始标签之后
- #container：文章列表、内容以及加载动画输出的地方
- #comment：Gitalk 评论输出的地方，位于`#container`之后
- #footer-info：页脚，位于`</body>`前的 script 标签之前
- #listTpl：定义文章列表的 script 标签
- #detailTpl：定义文章内容的 script 标签

## class
- .footer：页脚，和`#footer-info`是同一个元素，以后可能被移除，不推荐使用