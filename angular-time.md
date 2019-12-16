# angularJS time
## 1、AngularJs 的 controller 中格式：
```javascript
var dateAsString = $filter('date')(item_date, "yyyy-MM-dd hh:mm:ss"); 
```
注意： controller需要注入$filter
## 2、 AngularJs的views中格式：
```javascript
{{item_date | date:'yyyy-MM-dd hh:mm:ss'}} 
```