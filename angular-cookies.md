# angular-cookies
首先要引用 angular-cookies.js
```
var myApp = angular.module("myApp", ["ngCookies"]);

myApp.controller("NavCtr", ["$cookies", function NavCtr($cookies) {
    $cookies.put("AngularJs", "xcccc");
    var xx = $cookies.get("AngularJs");
    console.info(xx);
}]);
```

$cookies  有三个方法 ：

> * 1:get(key)     获取cookie
> * 2:put(key,value)   设置cookie
> * 3:remove(key)    移除cookie