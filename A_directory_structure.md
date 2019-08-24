
<!-- vim-markdown-toc GFM -->

* [1 整体结构](#1-整体结构)
* [2 内部代码](#2-内部代码)
    * [2.1 配置](#21-配置)
    * [2.2 路由](#22-路由)

<!-- vim-markdown-toc -->
## 1 整体结构
```
static
├── api
├── css
│   ├── app.css  # 应用主样式
│   ├── app.rtl.css
│   ├── font.css
│   ├── less
│   ├── material-design-icons.css
│   └── md.css
├── fonts
├── img 图片
├── js
│   ├── app  # 功能模块控制器
│   ├── app.js
│   ├── app.material.js
│   ├── config.js
│   ├── config.lazyload.js
│   ├── config.router.js  # 路由
│   ├── controllers  # 组件控制器
│   ├── directives
│   ├── filters
│   ├── main.js
│   └── services
├── l10n
│   ├── de_DE.js
│   ├── en.js
│   ├── it_IT.js
│   └── zh_CN.js
├── logo
├── tpl # 网页模板
└── vendor
    ├── angular # Angular 插件
    ├── assets  # Angulr 插件
    └── jquery  # jQuery 插件
```

## 2 内部代码
### 2.1 配置

> static/js/main.js
```
$scope.app
配置了 app 名称（name）、版本（version）以及颜色（color） 和界面配置（settings）

$scope.langs
配置了语言（langs） 
```
### 2.2 路由

Angulr 使用 [UI-Router](https://github.com/angular-ui/ui-router)  实现路由

> static/js/config.router.js

