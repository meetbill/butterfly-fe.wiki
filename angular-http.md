## angularjs http
<!-- vim-markdown-toc GFM -->

* [1 教程](#1-教程)
* [2 使用](#2-使用)
    * [2.1 请求方法](#21-请求方法)
    * [2.2 传递参数](#22-传递参数)

<!-- vim-markdown-toc -->

## 1 教程
[angularjs http 菜鸟教程](https://www.runoob.com/angularjs/angularjs-http.html)

## 2 使用

### 2.1 请求方法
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
data: 服务器的响应数据
status: 响应状态码
headers: 响应头
config: 请求的 config 对象
statusText: 响应的状态文本
```

### 2.2 传递参数

> $http.get 请求数据的格式
```javascript
$http.get(URL,{
    params: {
        "id":id
    }
})
```
> $http.post 请求数据的格式
```javascript
$http.post(URL,{
    "id":id
})
```
