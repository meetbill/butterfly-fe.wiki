# angular ui router （嵌套路由）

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
> * 父页面要给子页面留存放子页面容器，也就是 ui-view ,如下就是 app 父页面将顶部导航栏及左侧导航栏设置完毕，然后子页面在 content 部分填充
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
