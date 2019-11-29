## AngularJS Toaster

[AngularJS-Toaster 源码](https://github.com/jirikavi/AngularJS-Toaster)

## 1 使用
### 1.1 引入脚本
> 文件：static/js/config.lazyload.js
```
static/vendor/angular/angularjs-toaster/toaster.js
static/vendor/angular/angularjs-toaster/toaster.css
```
> 文件：templates/index.html
```
static/vendor/angular/angular-animate/angular-animate.js
ps:angular-animate 动画相关
```
### 1.2 用法
#### 添加指令
```
<toaster-container></toaster-container>
```
[自定义指令](https://www.runoob.com/angularjs/angularjs-directives.html)

此指令添加到 html 文件中

#### 编写弹窗调用函数
```
angular.module('main', ['toaster', 'ngAnimate'])
 .controller('myController', function($scope, toaster) {
  $scope.pop = function(){
   toaster.pop('success', "title", "text");
  };
 });
```
#### 调用
```
<div ng-controller="myController">
 <button ng-click="pop()">Show a Toaster</button>
</div>
```
### 添加关闭按钮以及设置弹窗位置

----此处部分可以查看他山之石

## 他山之石

https://www.jb51.net/article/106617.htm