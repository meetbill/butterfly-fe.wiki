## 动态控制侧边栏菜单

动态控制侧边栏菜单主要就是根据用户的角色自动更新 static/tpl/blocks/nav.html 文件

> static/tpl/blocks/nav.html 静态菜单
```
<!-- list -->
<ul class="nav">
    <!-- 导航 -->
    <li class="hidden-folded padder m-t m-b-sm text-muted text-xs">
        <span translate="aside.nav.HEADER">Navigation</span></li>
    <!--/导航 -->
    <li>
        <!-- 一级菜单 -->
        <a href class="auto">
            <span class="pull-right text-muted">
                <i class="fa fa-fw fa-angle-right text"></i>
                <i class="fa fa-fw fa-angle-down text-active"></i>
            </span>
            <i class="glyphicon glyphicon-stats icon text-primary-dker"></i>
            <span class="font-bold" translate="aside.nav.DASHBOARD">Dashboard</span></a>
        <!--/一级菜单 -->
        <!-- 二级菜单 -->
        <ul class="nav nav-sub dk">
            <li ui-sref-active="active">
                <a ui-sref="app.dashboard-v1">
                    <span>仪表盘 v1</span></a>
            </li>
            <li ui-sref-active="active">
                <a ui-sref="app.dashboard-v2">
                    <b class="label bg-info pull-right">N</b>
                    <span>仪表盘 v2</span></a>
            </li>
        </ul>
        <!-- /二级菜单 -->
    </li>
</ul>
<!-- / list -->
```