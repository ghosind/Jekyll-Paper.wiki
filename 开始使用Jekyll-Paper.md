# 关于Jekyll Paper

![Jekyll-Paper](https://github.com/ghosind/Jekyll-Paper/blob/master/favicon.ico)

Jekyll Paper是一个依照纸质书籍排版设计的Jekyll主题，它旨在于帮助你以最方便最快捷的方式创建自己的博客。Jekyll Paper的设计风格以简洁为主，仿照书本的排版设计，使读者能专注于文章的阅读。

Jekyll Paper具有Github Pages版本，可查看[Jekyll Paper for Github](https://github.com/ghosind/Jekyll-Paper-Github)项目。

# 特色

- 响应式设计
- 分页
- RSS
- Sitemap
- 自定义404页面
- 目录显示
- SASS
- 可配置菜单栏
- 多语言支持
- 分类索引页
- SEO优化
- 评论支持

# 如何使用

Jekyll Paper的使用方法十分简单，只需要简单的几步即可创建自己的博客：

1. `~ $ gem install bundler jekyll`
2. `~ $ git clone git@github.com:ghosind/Jekyll-Paper.git`
3. `~ $ cd Jekyll-Paper`
4. `Jekyll-Paper $ bundle install`
5. `Jekyll-Paper $ bundle exec jekyll serve`

# 发布新的文章

在拥有一个Jekyll博客后，随时可以发布新的文章以及进行修改、删除等操作。发布新的文章只需要进入`_posts`文件夹，以类似于`2018-03-21-xxx.md`的命名风格创建一个新的文件即可。文章内容需要使用Markdown进行编写，且在头部需要设置部分信息，具体可参考`_posts`文件夹中现有文件或参考Wiki中其它文档。

# 设置导航栏

你可以在`_data/menus.yml`文件中增加或修改导航栏内容，导航栏每个链接配置需要包括名称与URL，具体配置可参照下方。

## 导航栏配置示例

```yml
- title: "Index"
  url:   ""

- title: "About"
  url:   "about"
```

# 支持的语言列表

- 简体中文
- 繁體中文
- English (英语)
- Español (西班牙语)
- Français (法语)
- Deutsche (德语)
- 日本語 (日语)
- Português (葡萄牙语)

# 参与项目

如果您想参与Jekyll Paper的开发，可以在Fork后提交新的PR。若您有任何建议或者意见，可在[Jekyll Paper Issues](https://github.com/ghosind/Jekyll-Paper/issues)发布或是直接联系[我](mailto:i@ghosind.com)。