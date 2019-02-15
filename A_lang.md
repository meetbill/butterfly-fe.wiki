## 设置语言

文件:static/js/main.js

```
$scope.langs = {en:'English', de_DE:'German', it_IT:'Italian', zh_CN:'简体中文'};
```

可以设置显示哪几种语言

如下配置时只显示中文和英文：
```
 $scope.langs = {en:'English', zh_CN:'简体中文'};
```