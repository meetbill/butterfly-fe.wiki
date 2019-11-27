## Angular auth
<!-- vim-markdown-toc GFM -->

* [1 Angular-jwt](#1-angular-jwt)
    * [1.1 使用](#11-使用)
    * [1.2 源码解读](#12-源码解读)
* [2 他山之石](#2-他山之石)

<!-- vim-markdown-toc -->

## 1 Angular-jwt

[angular-jwt](https://github.com/auth0/angular-jwt)

### 1.1 使用

> (1) 加载 js 文件
```
文件:templates/index.html

<!-- jwt -->
<script src="static/vendor/angular/angularJwt/services/authManager.js"></script>
<script src="static/vendor/angular/angularJwt/services/interceptor.js"></script>
<script src="static/vendor/angular/angularJwt/services/jwt.js"></script>
<script src="static/vendor/angular/angularJwt/services/jwtOptions.js"></script>
<script src="static/vendor/angular/angularJwt/services/urlUtils.js"></script>
<script src="static/vendor/angular/angularJwt/angularJwt.js"></script>
```
> (2) 依赖注入
```
文件:static/js/app.js

angular.module('app', [
    '...',
    'angular-jwt'
]);
```
> (3) 使用
```
文件:config.js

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

文件:config.router.js

angular.module('app')
  .run(
    [          '$rootScope', '$state', '$stateParams', 'authManager',
      function ($rootScope,   $state,   $stateParams,  authManager) {
          $rootScope.$state = $state;
          $rootScope.$stateParams = $stateParams;

          //如下为新增内容
          authManager.checkAuthOnRefresh();
          authManager.redirectWhenUnauthenticated()
      }
    ]
  )
```

### 1.2 源码解读

使用 authManager 管理身份验证状态的

> authmanager
```
{
    authenticate: authenticate,  
    unauthenticate: unauthenticate,
    getToken: function(){ return invokeToken(config.tokenGetter); },
    redirect: function() { return invokeRedirector(config.unauthenticatedRedirector); },
    checkAuthOnRefresh: checkAuthOnRefresh,                      //在页面刷新时获取身份验证状态
    redirectWhenUnauthenticated: redirectWhenUnauthenticated,    //如果有接口返回 401 ，重定向到登录页面
    isAuthenticated: isAuthenticated
}
```

## 2 他山之石
> https://github.com/userapp-io/userapp-angular

> https://github.com/auth0-blog/angularjs-jwt-authentication-tutorial 
```
这个 angularjs-jwt-authentication-tutorial 使用的是旧版本的 angular-jwt ，Provider 和 变量等都改过名字，所以仅供参考下

https://github.com/thuslako/Portfolio-/blob/92d017a035363b690120d6a2ebbf45ff6a16116f/public/libs/angular-jwt/README.md
```
