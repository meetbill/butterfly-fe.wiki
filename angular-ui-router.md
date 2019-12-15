# angular ui router （嵌套路由）


<!-- vim-markdown-toc GFM -->

* [1 使用 ui router](#1-使用-ui-router)
    * [1.1 如何引用依赖 angular-ui-router](#11-如何引用依赖-angular-ui-router)
* [2 ui router 模块](#2-ui-router-模块)
    * [2.1 $stateProvider](#21-stateprovider)
        * [使用](#使用)
        * [抽象 state](#抽象-state)
    * [2.2 $urlRouteProvider](#22-urlrouteprovider)
    * [2.3 $state.go](#23-statego)
    * [2.4 ui-sref](#24-ui-sref)

<!-- vim-markdown-toc -->

# 1 使用 ui router

## 1.1 如何引用依赖 angular-ui-router

```
angular.module('app',["ui.router"])
.config(function($stateProvider){
$stateProvider.state(stateName, stateCofig);
})
```

# 2 ui router 模块
## 2.1 $stateProvider

### 使用

> $stateProvider.state(stateName, stateConfig)
```
stateName 是 string 类型
stateConfig 是 object 类型

//statConfig 可以为空对象
$stateProvider.state("home",{});
//state 可以有子父级
$stateProvider.state("home",{});
$stateProvider.state("home.child",{})
//state 可以是链式的
$stateProvider.state("home",{}).state("about",{}).state("photos",{});

stateConfig 包含的字段：template, templateUrl, templateProvider, controller, controllerProvider, resolve, url, params, views, abstract, onEnter, onExit, reloadOnSearch, data
```


[Angular——$stateProvider 路由](https://blog.csdn.net/qq_42314621/article/details/88396931)

```
.state('app', {
    abstract: true,
    url: '/app',
    templateUrl: layout
})
.state('app.dashboard-v1', {
    url: '/xxx',
    templateUrl: 'static/tpl/app_dashboard_v1.html',
    resolve: load(['static/js/controllers/chart.js'])
})
```
> * 通过 ui-sref 来使每个 a 标签对应到不同的路由
> * 通过 app.dashboard-v1 来标识 /xxx 是 /app 的子页面，即浏览器是访问 /app/xxx
> * 父页面要给子页面留存放子页面容器，也就是 ui-view , 如下就是 app 父页面将顶部导航栏及左侧导航栏设置完毕，然后子页面在 content 部分填充
```
!-- navbar -->
<div data-ng-include=" 'static/tpl/blocks/header.html' " class="app-header navbar">
</div>
<!-- / navbar -->

<!-- menu -->
<div data-ng-include=" 'static/tpl/blocks/aside.html' " class="app-aside hidden-xs __app.settings.asideColor__">
</div>
<!-- / menu -->

<!-- content -->
<div class="app-content">
    <div ui-butterbar></div>
        <a href class="off-screen-toggle hide" ui-toggle-class="off-screen" data-target=".app-aside" ></a>
    <div class="app-content-body fade-in-up" ui-view></div>
</div>
<!-- /content -->

<!-- footer -->
<div class="app-footer wrapper b-t bg-light">
    <span class="pull-right">__app.version__ <a href ui-scroll-to="app" class="m-l-sm text-muted"><i class="fa fa-long-arrow-up"></i></a></span>
    Meetbill-Pine &copy; 2019 Copyright.
</div>
<!-- / footer -->

<div data-ng-include=" 'static/tpl/blocks/settings.html' " class="settings panel panel-default">
</div>
```

###  抽象 state

如果一个 state, 没有通过链接找到它，那就可以把这个 state 设置为 abstract:true
```
.state('app', {
    abstract: true,
    url: '/app',
    templateUrl: layout
})
```
那么，当一个 state 设置为抽象，如果通过 ui-sref 或路由导航到该 state 会出现什么结果呢？

--- 会导航到默认路由上
```
$urlRouterProvider.otherwise('/app/xxx');
```
## 2.2 $urlRouteProvider
```
$urlRouteProvider.when(whenPath, toPath)
$urlRouterProvider.otherwise(path)
$urlRouteProvider.rule(handler)
```

## 2.3 $state.go
> $state.go(to, [,toParams],[,options])
```
形参to是string类型，必须，使用"^"或"."表示相对路径；
形参toParams可空，类型是对象；
形参options可空，类型是对象，字段包括：location为bool类型默认true,inherit为bool类型默认true, relative为对象默认$state.$current,notify为bool类型默认为true, reload为bool类型默认为false

$state.go('photos.detail')
$state.go('^')到上一级,比如从photo.detail到photo
$state.go('^.list')到相邻state,比如从photo.detail到photo.list
$state.go('^.detail.comment')到孙子级state，比如从photo.detail到photo.detial.comment
```
## 2.4 ui-sref
```
ui-sref='stateName'
ui-sref='stateName({param:value, param:value})'
```

