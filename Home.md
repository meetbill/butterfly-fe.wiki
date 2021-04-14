Welcome to the butterfly_fe(butterfly 前端) wiki!

<details>
<summary>版本信息</summary>

```
AngularJS v1.5.8
Bootstrap v3.3.4
jQuery v2.2.4
baidu echarts v4.6.0
ngStorage v0.3.11
反转风格：Bootstrap v3 (https://github.com/morteza/bootstrap-rtl) --rtl 是 right-to-left 缩写，也就是右对齐

静态资源公共库：https://www.bootcdn.cn/
标记(markup)：即双大括号{{x}}/__x__ ，在 ng-开头或者 ui-sref 等 Angularjs 的指令中，是不需要加的，加了的话，有可能会有问题，因为会在变量中查询两次
```

> AngularJS 与 jQuery 区别
```
在 web 应用开发模式上有着完全不同的思路：

jQuery： 通过显示操作浏览器中的 DOM 来创建应用程序（适合回合式应用）
AngularJS：将浏览器吸收为应用程序的基础（适合单页应用）
```
</details>

> 禁止 favicon.ico 请求
```
可以在页面的 <head> 区域，加上如下代码实现屏蔽：
<link rel="icon" href="data:image/ico;base64,aWNv">
```

> * Bootstrap 基础
>   * [Bootstrap 栅栏布局](https://github.com/meetbill/butterfly-fe/wiki/bootstrap_grid)
>   * [Bootstrap table](https://github.com/meetbill/butterfly-fe/wiki/bootstrap_table)
>   * [css 属性](https://www.runoob.com/cssref/css3-pr-word-wrap.html)
> * JS 基础
>   * [js](https://github.com/meetbill/butterfly-fe/wiki/js) ---[菜鸟教程](https://www.runoob.com/js/js-tutorial.html)
>   * [js-time](https://github.com/meetbill/butterfly-fe/wiki/js-time)
>   * [angularjs](https://github.com/meetbill/butterfly-fe/wiki/angularjs)
>     * [angular-http 及自定义 factory 之 Request](https://github.com/meetbill/butterfly-fe/wiki/angular-http)
>     * [angular-service](https://github.com/meetbill/butterfly-fe/wiki/angular-service)
>     * [angular-module](https://github.com/meetbill/butterfly-fe/wiki/angular-module)
>     * [angular-template](https://github.com/meetbill/butterfly-fe/wiki/angular-template)
>     * [angularJS 时间戳处理](https://github.com/meetbill/butterfly-fe/wiki/angular-time)
>     * [angularJS 使用 ng-repeat-start 指令简单合并单元格](https://github.com/meetbill/butterfly-fe/wiki/angular-ng-repeat-start)
>   * [AngularJS tips]
>     * [前端输出格式化 json 数据](https://github.com/meetbill/butterfly-fe/wiki/angular-json)
>     * [AngularJS 例子](https://www.runoob.com/angularjs/angularjs-examples.html)
>     * [url 上添加随机数防止缓存](https://www.jianshu.com/p/c40d6f5aef40)
>     * [angularjs 中的 iframe 标签 ng-src 路径](https://github.com/meetbill/butterfly-fe/wiki/angularjs_iframe)
>     * [angularjs 中回车键触发某一事件的方法](https://github.com/meetbill/butterfly-fe/wiki/angularjs_myKeyup)
>     * [angularjs ng-if 多个条件](https://www.itranslater.com/qa/details/2129250027112498176)
> * Angulr
>   * [Angulr demo](https://github.com/meetbill/butterfly-fe/wiki/Angulr_demo)
>   * [Angulr 首页](https://github.com/meetbill/butterfly-fe/wiki/Angulr_index)
>   * [项目目录结构](https://github.com/meetbill/butterfly-fe/wiki/A_directory_structure)
>   * [语言设置](https://github.com/meetbill/butterfly-fe/wiki/A_lang)
> * Angulr 组件
>   * 菜单
>     * [动态控制侧边栏菜单](https://github.com/meetbill/butterfly-fe/wiki/angular-menu)
>   * 路由(导航)
>     * [angular-ui-router 及惰性加载](https://github.com/meetbill/butterfly-fe/wiki/angular-ui-router)
>     * [url 参数，stateprovider](https://github.com/meetbill/butterfly-fe/wiki/angular-ui-router-stateprovider)
>   * 表格(分页，搜索，编辑)---后端实现分页和搜索，前端实现编辑
>     * [ ] 外部链接: [Jquery 表格 DataTables](https://github.com/DataTables/DataTables) --- 6.4k star(官方编辑功能需要收费)
>     * [X] 【推荐】[AngularJs-grid(ng-grid 和 ui-grid) 可配置的表格(涉及部分 ng-class 使用)](https://github.com/meetbill/butterfly-fe/wiki/AngularJS-grid)---[中文 API](https://blog.csdn.net/vesong87/category_6839381.html) --- 5.3k star
>     * [ ] 外部链接: [Smart-Table](https://github.com/lorenzofox3/Smart-Table) --- 1.8k star
>     * [ ] 外部链接: [ng-table](http://esvit.github.io/ng-table/#/) --- 2.8k star (bfe 使用) 客户端分页
>     * [X] [Angular-xeditable](https://github.com/meetbill/butterfly-fe/wiki/angular-xeditable) --- 2k star
>     * [X] 外部链接: [ui.bootstrap](https://angular-ui.github.io/bootstrap/) 默认已导入(分页可直接使用)
>       * [文档](https://www.cnblogs.com/pilixiami/p/5634405.html)
>     * [ ] 外部链接: [bootstrap-table](https://github.com/wenzhixin/bootstrap-table) --- 10.3k star
>   * 表单
>     * [Angular-xeditable](https://github.com/meetbill/butterfly-fe/wiki/angular-xeditable)
>     * [modal](https://github.com/meetbill/butterfly-fe/wiki/modal)
>   * 认证
>     * [angularJwt 认证及鉴权](https://github.com/meetbill/butterfly-fe/wiki/angular-auth)
>   * 持久化
>     * [angular-cookies](https://github.com/meetbill/butterfly-fe/wiki/angular-cookies)
>     * [ngstorage 及持久化信息](https://github.com/meetbill/butterfly-fe/wiki/ngstorage)
>   * 通知
>     * [AngularJS-Toaster 通知提示框插件](https://github.com/meetbill/butterfly-fe/wiki/AngularJS-Toaster)
>     * [对话框](https://github.com/meetbill/butterfly-fe/wiki/dialog)
>   * 图表
>     * [JointJS 流程图](https://github.com/meetbill/butterfly-fe/wiki/JointJS)-------已作废
>     * [angular-echarts](https://github.com/meetbill/angular-echarts) 百度 echarts
>   * 时间选择
>     * [dangrossman/daterangepicker](https://github.com/dangrossman/daterangepicker)
> * [更新日志](https://github.com/meetbill/butterfly-fe/wiki/CHANGELOG)
> * 牛刀小试
>   * [操作步骤](https://github.com/meetbill/butterfly-fe/wiki/A_start)

## 传送门

> * [AngularJS 核心概念(必读)](https://docs.angularjs.org/guide/concepts)
> * [最佳实践(目录规范)](https://scotch.io/tutorials/angularjs-best-practices-directory-structure)
> * [styleguide](https://github.com/johnpapa/angular-styleguide/blob/master/a1/i18n/zh-CN.md)
> * UI
>   * https://material.angularjs.org/#/demo/material.components.slider
>   * http://angular-ui.github.io/bootstrap/#/collapse
> * github 上其他使用了 Angulr 的项目
>   * https://github.com/mantiswang/admin/tree/master/src/main/resources/static
> * [Html 格式化](http://tool.chinaz.com/Tools/jsformat.aspx)

## 他山之石
### 其他前端框架
> * [百度前端低代码框架 baidu/amis](https://github.com/baidu/amis)
> * 基于 vue.js 的 [baidu/NoahV](https://github.com/baidu/NoahV)
> * [vmware/clarity](https://github.com/vmware/clarity)--------HTML5 + CSS3 + Angular2 合集
### 百度前端代码规范
> * https://github.com/ecomfe/fecs/wiki/HowToFix
> * https://github.com/ecomfe/fecs/wiki/FAQ
> * https://github.com/ecomfe/spec 【此处为代码规范详细内容】
### 百度前端代码检查工具
> * http://fecs.baidu.com/demo
### todo

> angular-breadcrumb, 从路由器的用户界面状态生成面包屑
> 提供一个 Python 脚本，用于生成一个新的应用
