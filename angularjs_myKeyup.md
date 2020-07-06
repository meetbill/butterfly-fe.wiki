# angularjs 中回车键触发某一事件的方法
## 需求
在输入框中输入值以后，按回车键触发某一事件的执行
## 实现
> js
```
<input id="input" name="input" ng-model="querykdUser.page.pageSize" ng-keyup="myKeyup($event)" class="form-control" style="width:60px;">
```
> html
```
$scope.myKeyup = function (e) {
    //IE 编码包含在window.event.keyCode中，Firefox或Safari 包含在event.which中
    var keycode = window.event ? e.keyCode : e.which; 
    if (keycode === 13){
    $scope.search();
    }
};
```
## 备注

> * 回车键：13
> * 左箭头键：37
> * 右箭头键：39