## angular-xeditable
<!-- vim-markdown-toc GFM -->

* [前言](#前言)
* [使用](#使用)
* [常见问题](#常见问题)
    * [点击添加行按钮时，如何同时出现编辑按钮](#点击添加行按钮时如何同时出现编辑按钮)

<!-- vim-markdown-toc -->

## 前言
[https://github.com/vitalets/angular-xeditable](https://github.com/vitalets/angular-xeditable)

Angular-xeditable 是 AngularJS 指令绑定，允许创建（可编辑元素） editable elements，这种技术被称之为 click-to-edit 或 edit-in-place。

[官方手册](http://vitalets.github.io/angular-xeditable/)

angular-xeditable 是基于 [x-editable](https://github.com/vitalets/x-editable) 开发的，但是是使用 AngularJS，支持复杂的表单和可编辑的网格。

## 使用
```
<span editable-text="key"  e-readonly="true" e-name="key" e-form="rowform">
__ key __
</span>
```
> 属性解释
```
【类型】editable-text       // 数据类型，后面的 "key" 为 `__key__`,即编辑模式的时候的显示值
【属性】e-readonly="true"   // 表示此字段只读，有些时候有些字段不需要人为编辑时，很有用
【属性】e-name="key"        // 表示编辑模式时字段的名称，生成数据时为 `{'key': xxx}`
【属性】e-form="rowform"    // 用于和按钮关联，进行联动
```

使用 x-editable 后，新增和更新在后端是同一个接口，因为新增行后的保存按钮和对原来的配置保存的按钮的功能是一样的

> ps: 可以在前端保存函数中区分下是否是刚新增的配置, 如果是新增的配置，则触发后端新增接口，否则触发更新接口
```

```

## 常见问题
### 点击添加行按钮时，如何同时出现编辑按钮

> shown="inserted == job" 起着非常重要的作用
```
<td style="white-space: nowrap">
    <!-- form -->
    <form editable-form name="rowform" onbeforesave="saveJob($data)" ng-show="rowform.$visible" class="form-buttons form-inline" shown="inserted == job">
        <button type="submit" ng-disabled="rowform.$waiting" class="btn btn-sm btn-info">
            保存
        </button>
        <button type="button" ng-disabled="rowform.$waiting" ng-click="rowform.$cancel()" class="btn btn-sm btn-default">
            取消
        </button>
    </form>
    <div class="buttons" ng-show="!rowform.$visible">
        <button class="btn btn-sm btn-info" ng-click="rowform.$show()">编辑</button>
        <button class="btn btn-sm btn-danger" ng-click="removeJob(job.name)">删除</button>
    </div>
</td>
```