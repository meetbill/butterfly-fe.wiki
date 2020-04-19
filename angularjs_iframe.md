## angularjs 中的 iframe 标签 ng-src 路径

如果直接写路径到 iframe 标签里的ng-src中会出现报错；

解决方法：

ng 里面有个属性是专门用来解决跨域问题的 $sce。

用法：
> js
```
$scope.someUrl = $sce.trustAsResourceUrl('路径');
```
> html
```
<iframe ng-src="__someUrl__" height="100%" width="100%"></iframe> 

备注:
这里的 ng-src 里需要用 `__变量__` 来标识，否则会请求本网站的 '/someUrl'
```