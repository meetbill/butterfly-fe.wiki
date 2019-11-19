## angularjs http

[angularjs http 菜鸟教程](https://www.runoob.com/angularjs/angularjs-http.html)

```
$http.get('/someUrl', config).then(successCallback, errorCallback);
$http.post('/someUrl', data, config).then(successCallback, errorCallback);
```
这的 successCallback, errorCallback 都是函数，如
```
function successCallback(response) {$scope.jobs = response.data;},
```
两个回调函数都支持一个 response 参数，该参数有如下属性
```
data:服务器的响应数据
status:响应状态码
headers:响应头
config:请求的 config 对象
statusText:响应的状态文本
```