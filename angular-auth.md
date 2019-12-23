## AngularJWT 认证
<!-- vim-markdown-toc GFM -->

* [1 认证](#1-认证)
    * [1.1 Angular-jwt](#11-angular-jwt)
        * [1.1.1 使用](#111-使用)
* [2 源码解读](#2-源码解读)
    * [2.1 authManager](#21-authmanager)
    * [2.2 发布、订阅](#22-发布订阅)
    * [2.3 如何获取认证失败后的响应](#23-如何获取认证失败后的响应)
* [3 鉴权](#3-鉴权)
    * [3.1 个人想的处理方式](#31-个人想的处理方式)
* [4 他山之石](#4-他山之石)
* [5 传送门](#5-传送门)

<!-- vim-markdown-toc -->
## 1 认证
### 1.1 Angular-jwt

[angular-jwt](https://github.com/auth0/angular-jwt)

#### 1.1.1 使用

> (1) 加载 js 文件，默认已加载
```
文件：templates/index.html

<!-- jwt -->
<script src="static/vendor/angular/angularJwt/services/authManager.js"></script>
<script src="static/vendor/angular/angularJwt/services/interceptor.js"></script>
<script src="static/vendor/angular/angularJwt/services/jwt.js"></script>
<script src="static/vendor/angular/angularJwt/services/jwtOptions.js"></script>
<script src="static/vendor/angular/angularJwt/services/urlUtils.js"></script>
<script src="static/vendor/angular/angularJwt/angularJwt.js"></script>
```
> (2) 依赖注入，默认已注入
```
文件：static/js/app.js

angular.module('app', [
    '...',
    'angular-jwt'
]);
```
> (3) 使用，默认未打开
:kissing_heart: ----------- 操作的话，主要看这哈
```
文件：config.js

.config(['$httpProvider','jwtOptionsProvider',function($httpProvider, jwtOptionsProvider) {
    // Please note we're annotating the function so that the $injector works when the file is minified
    jwtOptionsProvider.config({
        tokenGetter: ['$localStorage',function($localStorage) {
            return $localStorage.jwt;
        }],
        unauthenticatedRedirector: ['$state', function($state) {
            $state.go('access.signin');
        }],
        authPrefix: 'Bearer: '
    });

    $httpProvider.interceptors.push('jwtInterceptor');
}])

文件：config.router.js

angular.module('app')
  .run(
    [          '$rootScope', '$state', '$stateParams', 'authManager',
      function ($rootScope,   $state,   $stateParams,  authManager) {
          $rootScope.$state = $state;
          $rootScope.$stateParams = $stateParams;

          // 如下为新增内容
          authManager.checkAuthOnRefresh();
          authManager.redirectWhenUnauthenticated()
      }
    ]
  )
```

## 2 源码解读

### 2.1 authManager
使用 authManager 管理身份验证状态的

> authmanager
```
{
    authenticate: authenticate,                                  // 设置 $rootScope.isAuthenticated = true;
    unauthenticate: unauthenticate,                              // 设置 $rootScope.isAuthenticated = false;
    getToken: function(){ return invokeToken(config.tokenGetter); },  // 获取 token
    redirect: function() { return invokeRedirector(config.unauthenticatedRedirector); }, // 重定向位置
    checkAuthOnRefresh: checkAuthOnRefresh,                      // 在页面刷新时获取身份验证状态
    redirectWhenUnauthenticated: redirectWhenUnauthenticated,    // 如果有接口返回 401 ，重定向到登录页面
    isAuthenticated: isAuthenticated                             // 获取 $rootScope.isAuthenticated 状态
}
```
### 2.2 发布、订阅
> 发布 ----- 注册拦截器 angularJwt/services/interceptor.js
```javascript
angular.module('angular-jwt.interceptor', [])
.provider('jwtInterceptor', function() {
    return {
        request: function(config) {
            // do something on request success
            // 此处将所有请求添加了 jwt header
        },
        requestError: function(rejection) {
            // do something on request error
        },
        response: function(response) {
            // do something on response success
        },
        responseError: function(rejection) {
            // do something on response error , 这的 $broadcast 就是进行发布事件
            // 例子：$scope.$broadcast('EVENT_NAME', 'Data to send');
            if (response !== undefined && response.status === 401) {
                $rootScope.$broadcast('unauthenticated', response);
              }
              return $q.reject(response);
        }
    };
```
> 订阅之开启：config.router.js
```javascript
angular.module('app')
  .run(
    [          '$rootScope', '$state', '$stateParams', 'authManager',
      function ($rootScope,   $state,   $stateParams,  authManager) {
          $rootScope.$state = $state;
          $rootScope.$stateParams = $stateParams;

          // 如下为新增内容
          // 检查是否 jwt token 是否已过期
          authManager.checkAuthOnRefresh();
          // 监听 'unauthenticated' ，然后决定是否进行跳转等操作
          authManager.redirectWhenUnauthenticated()
      }
    ]
  )
```
> 订阅之事件处理

```javascript
function redirectWhenUnauthenticated() {
    $rootScope.$on('unauthenticated', function () {
        invokeRedirector(config.unauthenticatedRedirector);
        unauthenticate();
    });
}
```

### 2.3 如何获取认证失败后的响应

拦截器检查响应的 HTTP 响应码为 401 时，则将 response 发送给了子 controller

子 controller 可以通过如下方式获取 response

```javascript
function redirectWhenUnauthenticated() {
    $rootScope.$on('unauthenticated', function (event,data) {
        console.log(data) // 这的 data 就是完整的 response 响应
        invokeRedirector(config.unauthenticatedRedirector);
        unauthenticate();
    });
}
```

## 3 鉴权

权限的设计中比较常见的就是 RBAC 基于角色的访问控制，基本思想是，对系统操作的各种权限不是直接授予具体的用户，而是在用户集合与权限集合之间建立一个角色集合。每一种角色对应一组相应的权限。

在 Angular 构建的单页面应用中，要实现这样的架构我们需要额外多做一些事。从整体项目上来讲，大约有 3 处地方，前端工程师需要进行处理。

```
(1) UI 处理（根据用户拥有的权限，判断页面上的一些内容是否显示）
(2) 路由处理（当用户访问一个它没有权限访问的 url 时，跳转到一个错误提示的页面）
(3) HTTP 请求处理（当我们发送一个数据请求，如果返回的 status 是 401 或者 401, 则通常重定向到一个错误提示的页面）
```
> 对应 Angulr
```
UI 处理 ------------> static/tpl/blocks/nav.html 根据角色展示不同的页面
HTTP 请求处理 ------> angular-jwt 认证部分
```
### 3.1 个人想的处理方式
> UI 处理
```
角色与导航关系存储在前端
用户认证成功后，后端返回给前端此用户的角色
前端根据此用户的角色更新 static/tpl/blocks/nav.html
```
## 4 他山之石
> https://github.com/userapp-io/userapp-angular

> https://github.com/auth0-blog/angularjs-jwt-authentication-tutorial
```
这个 angularjs-jwt-authentication-tutorial 使用的是旧版本的 angular-jwt ，Provider 和 变量等都改过名字，所以仅供参考下

https://github.com/thuslako/Portfolio-/blob/92d017a035363b690120d6a2ebbf45ff6a16116f/public/libs/angular-jwt/README.md
```

## 5 传送门

[angularjs 的 $on、$emit、$broadcast](https://www.cnblogs.com/yuzhongwusan/p/4938816.html)
