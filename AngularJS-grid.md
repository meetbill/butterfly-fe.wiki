## ng-grid 和 ui-grid


<!-- vim-markdown-toc GFM -->

* [1 ng-grid](#1-ng-grid)
* [2 Module name has changed from nggrid to ui.grid](#2-module-name-has-changed-from-nggrid-to-uigrid)
    * [2.1 A string value in options.columnDefs is no longer supported.](#21-a-string-value-in-optionscolumndefs-is-no-longer-supported)
    * [2.2 All columns within columnDefs must have a name or a field.](#22-all-columns-within-columndefs-must-have-a-name-or-a-field)
    * [2.3 ui-grid uses an isolate scope](#23-ui-grid-uses-an-isolate-scope)
    * [2.4 Some features previously included in the base are now plugins.](#24-some-features-previously-included-in-the-base-are-now-plugins)
* [3 ng-grid option](#3-ng-grid-option)
    * [3.1 Grid Options](#31-grid-options)
* [4 tips](#4-tips)
    * [4.1 使用 ng-class 动态变换样式](#41-使用-ng-class-动态变换样式)
    * [4.2 ng-grid 中按钮设置和 cell 一样宽度](#42-ng-grid-中按钮设置和-cell-一样宽度)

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
row.entity 会获取到此行的对象，,,,, 添加按钮的时候非常有用的对象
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

### 3.1 Grid Options

$scope.gridOptions

> pagingOptions
```
{
    pageSizes        : 页面大小列表
    pageSize         : 当前选定的页面大小
    currentPage      : 当前页
}
```
> totalServerItems
```
num: 总数
```
> filterOptions
```
{
    filterText: '',
    useExternalFilter: false
}
```
> data
```
[]: 在网格中显示的数据。数组中的每个项都映射到要显示的行。

Ps:data: 'myData'
```
> enablePaging
```
true: 是否启用服务器端分页功能

Ps: 如果设置为 ture ，则会显示分页及切换的按钮
源码： 
<div class="ngPagerContainer" style="float: right; margin-top: 10px;" ng-show="enablePaging" ng-class="{'ngNoMultiSelect': !multiSelect}">
    <div style="float:left; margin-right: 10px;" class="ngRowCountPicker">"
        <span style="float: left; margin-top: 3px;" class="ngLabel">__i18n.ngPageSizeLabel__</span>
            <select style="float: left;height: 27px; width: 100px" ng-model="pagingOptions.pageSize" >
                <option ng-repeat="size in pagingOptions.pageSizes">__size__</option>
            </select>
    </div>
    <div style="float:left; margin-right: 10px; line-height:25px;" class="ngPagerControl" style="float: left; min-width: 135px;">
        // 跳到第一页
        <button type="button" class="ngPagerButton" ng-click="pageToFirst()" ng-disabled="cantPageBackward()" title="__i18n.ngPagerFirstTitle__"><div class="ngPagerFirstTriangle"><div class="ngPagerFirstBar"></div></div></button>
        // 上一页
        <button type="button" class="ngPagerButton" ng-click="pageBackward()" ng-disabled="cantPageBackward()" title="__i18n.ngPagerPrevTitle__"><div class="ngPagerFirstTriangle ngPagerPrevTriangle"></div></button>
        <input class="ngPagerCurrent" min="1" max="__currentMaxPages__" type="number" style="width:50px; height: 24px; margin-top: 1px; padding: 0 4px;" ng-model="pagingOptions.currentPage"/>
        <span class="ngGridMaxPagesNumber" ng-show="maxPages() > 0"> __maxPages()__</span>
        // 下一页
        <button type="button" class="ngPagerButton" ng-click="pageForward()" ng-disabled="cantPageForward()" title="__i18n.ngPagerNextTitle__"><div class="ngPagerLastTriangle ngPagerNextTriangle"></div></button>
        // 最后一页
        <button type="button" class="ngPagerButton" ng-click="pageToLast()" ng-disabled="cantPageToLast()" title="__i18n.ngPagerLastTitle__"><div class="ngPagerLastTriangle"><div class="ngPagerLastBar"></div></div></button>
    </div>
</div>
```
> showFooter
```
true: 显示或隐藏页脚，默认情况下页脚被禁用
```
> rowHeight
```
36: 网格行高
```
> headerRowHeight
```
36: 表头行高
```
> enableRowSelection
```
false：行选择是否可用，默认为 true;
```
## 4 tips

### 4.1 使用 ng-class 动态变换样式

> demo
```javascript
<div ng-class="row.entity[col.field] == 'success' ? 'successClass' : 'errorClass'">{{row.entity[col.field]}}</div>
```

需要注意的是 `ng-class="'successClass'"` ，value 是需要有单引号的,切记

### 4.2 ng-grid 中按钮设置和 cell 一样宽度

> `width: __col.width__px`
```
<button class="btn btn-success" style="width: __col.width__px" ng-click="open(row.entity.id)">详情</button>
```


