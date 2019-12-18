# angularJS time
## 1、AngularJs 的 controller 中格式：
```javascript
var dateAsString = $filter('date')(item_date, "yyyy-MM-dd hh:mm:ss"); 
```
注意： controller 需要注入 $filter
## 2、 AngularJs 的 views 中格式：
```javascript
{{item_date | date:'yyyy-MM-dd hh:mm:ss'}} 
```
### 2.1 ui-grid 中输出日期
```
cellTemplate:'<div class="ui-grid-cell-contents" > __row.entity.create_time | date:"yyyy-MM-dd hh:mm:ss"__</div>',
```