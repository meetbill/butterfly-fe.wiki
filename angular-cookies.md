# angular-cookies
首先要引用 angular-cookies.js
```
var myApp = angular.module("myApp", ["ngCookies"]);

myApp.controller("NavCtr", ["$cookieStore", function NavCtr($cookieStore) {
    $cookieStore.put("AngularJs", "xcccc");
    var xx = $cookieStore.get("AngularJs");
    console.info(xx);
}]);
```

$cookieStore  有三个方法 ：

> * 1:get(key)     获取cookie
> * 2:put(key,value)   设置cookie
> * 3:remove(key)    移除cookie