## ng-grid 和 ui-grid


<!-- vim-markdown-toc GFM -->

* [1 ng-grid](#1-ng-grid)
* [2 Module name has changed from nggrid to ui.grid](#2-module-name-has-changed-from-nggrid-to-uigrid)
    * [2.1 A string value in options.columnDefs is no longer supported.](#21-a-string-value-in-optionscolumndefs-is-no-longer-supported)
    * [2.2 All columns within columnDefs must have a name or a field.](#22-all-columns-within-columndefs-must-have-a-name-or-a-field)
    * [2.3 ui-grid uses an isolate scope](#23-ui-grid-uses-an-isolate-scope)
    * [2.4 Some features previously included in the base are now plugins.](#24-some-features-previously-included-in-the-base-are-now-plugins)
* [3 ng-grid option](#3-ng-grid-option)

<!-- vim-markdown-toc -->

[ng-grid 和 ui-grid 区别](https://www.weiyeying.com/ask/4591192)

ng-grid 是实现了基本的表格样式需求，ui-grid 要更加强大，里面封装了很多指令，实现表格换行、拖拽等更高级的表格功能

## 1 ng-grid
日常使用时使用 [ng-grid](https://github.com/angular-ui/ng-grid-legacy) 就够了

[测试 ng-grid](http://plnkr.co/edit/YeBqa8d6aD61in6YEiW5?p=preview)

Upgrading from ng-grid 2.0.x to ui-grid 3.0

## 2 Module name has changed from nggrid to ui.grid

Directive name has changed from ng-grid to ui-grid.

Before:
```html
<div ng-grid="{ data: data }"></div>
```
```javascript
angular.module('yourModule', ['ngGrid'];
```

After:
```html
<div ui-grid="{ data: data }"></div>
```
```javascript
angular.module('yourModule', ['ui.grid'];
```

### 2.1 A string value in options.columnDefs is no longer supported.

ColumnDefs are now always watched via $watchCollection.

Before:
```javascript
$scope.myColDefs = {[...]};
$scope.gridOptions.columnDefs = 'myColDefs'
```

After:
```javascript
$scope.gridOptions.columnDefs = $scope.myColDefs = [...];
or
$scope.gridOptions.columnDefs = [...];
```

### 2.2 All columns within columnDefs must have a name or a field.

Before:
```javascript
$scope.gridOptions = {
  columnDefs: [
    { displayName: 'Edit' }
  ],
  data: myData
};
```

After:
```javascript
$scope.gridOptions = {
  columnDefs: [
    { name: 'edit', displayName: 'Edit' }
  ],
  data: myData
};
```

### 2.3 ui-grid uses an isolate scope
You can no longer access data or functions directly on the parent scope.  You must use grid.appScope to get a reference to the parent scope

Before:
```javascript
$scope.gridOptions = {
  columnDefs = [
    { name: 'edit', displayName: 'Edit', cellTemplate: '<button ng-click="edit(row.entity)" >Edit</button>' }
  ],
  data: myData
};

$scope.edit = function( entity ) {
  ...some custom function using entity...
};
```

```html
<div ng-grid="gridOptions" ></div>
```

After:
```javascript
$scope.gridScope = $scope;
$scope.gridOptions = {
  columnDefs = [
    { name: 'edit', displayName: 'Edit', cellTemplate: '<button ng-click="grid.appScope.edit(row.entity)" >Edit</button>' }
  ],
  data: myData
};

$scope.edit = function( entity ) {
  ...some custom function using entity...
};
```

> row.entity
```
row.entity 会获取到此行的对象,,,,,添加按钮的时候非常有用的对象
```

### 2.4 Some features previously included in the base are now plugins.

Refer to the tutorials and API documentation at http://ui-grid.info/docs/ for more detail, an example provided below is column resizing.  The plugins are available in the base javascript, using them requires only including the appropriate directive in the grid declaration:

After:
```html
<div ui-grid="gridOptions" ui-grid-resize-columns ></div>
```

## 3 ng-grid option

[ng-grid option](https://blog.csdn.net/lylliu/article/details/44962679)

ng-grid 的 option 包括 Grid Options 和 ColumnDefs Options
