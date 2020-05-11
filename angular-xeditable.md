## angular-xeditable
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
> * 【类型】editable-text       # 数据类型，后面的 "key" 为 `__key__`,即编辑模式的时候的显示值
> * 【属性】e-readonly="true"   # 表示此字段只读，有些时候有些字段不需要人为编辑时，很有用
> * 【属性】e-name="key"        # 表示编辑模式时字段的名称，生成数据时为 `{'key': xxx}`
> * 【属性】e-form="rowform"    # 用于和按钮关联，进行联动