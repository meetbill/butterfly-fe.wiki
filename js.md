## javascript 基础

<!-- vim-markdown-toc GFM -->

* [javascript 的三种对话框 alert()、confirm()、prompt() 的区别和联系：](#javascript-的三种对话框-alertconfirmprompt-的区别和联系)
    * [警告框 alert()](#警告框-alert)
    * [确认框 confirm()](#确认框-confirm)
    * [提示框 prompt()](#提示框-prompt)
* [JavaScript splice() 方法在循环中只删除一部分解决方法](#javascript-splice-方法在循环中只删除一部分解决方法)
* [数字与字符串比较](#数字与字符串比较)
* [js 属性对象的 hasOwnProperty 方法](#js-属性对象的-hasownproperty-方法)

<!-- vim-markdown-toc -->

## javascript 的三种对话框 alert()、confirm()、prompt() 的区别和联系：

```
//====================== JS 最常用三种弹出对话框 ========================

    // 弹出对话框并输出一段提示信息
    function ale() {
        // 弹出一个对话框
        alert("提示信息！");

    }

    // 弹出一个询问框，有确定和取消按钮
    function firm() {
        // 利用对话框返回的值 （true 或者 false）
        if (confirm("你确定提交吗？")) {
            alert("点击了确定");
        }
        else {
            alert("点击了取消");
        }

    }

    // 弹出一个输入框，输入一段文字，可以提交
    function prom() {
        var name = prompt("请输入您的名字", ""); // 将输入的内容赋给变量 name ，

        // 这里需要注意的是，prompt 有两个参数，前面是提示的话，后面是当对话框出来后，在对话框里的默认值
        if (name)// 如果返回的有内容
        {
            alert("欢迎您：" + name)
        }

    }
```
### 警告框 alert()

alert 是警告框，只有一个按钮“确定”无返回值，警告框经常用于确保用户可以得到某些信息。当警告框出现后，用户需要点击确定按钮才能继续进行操作。语法：alert("文本")。

### 确认框 confirm()

confirm 是确认框，两个按钮，确定或者取消，返回 true 或 false。确认框用于使用户可以验证或者接受某些信息。当确认框出现后，用户需要点击确定或者取消按钮才能继续进行操作。如果用户点击确认，那么返回值为 true。如果用户点击取消，那么返回值为 false。语法：confirm("文本")

### 提示框 prompt()

prompt 是提示框，返回输入的消息，或者其默认值提示框经常用于提示用户在进入页面前输入某个值。当提示框出现后，用户需要输入某个值，然后点击确认或取消按钮才能继续操纵。如果用户点击确认，那么返回值为输入的值。如果用户点击取消，那么返回值为 null。语法：prompt("文本","默认值")

## JavaScript splice() 方法在循环中只删除一部分解决方法

[Link](https://blog.csdn.net/csdnlinyongsheng/article/details/99958866)

解决方法 --- 倒序循环法

## 数字与字符串比较

[js 字符串与数字之间的比较](https://www.cnblogs.com/xiaotianrui/p/8213425.html)

## js 属性对象的 hasOwnProperty 方法

可以通过 hasOwnProperty 判断对象是否包含特定的自身（非继承）属性。Object 的 hasOwnProperty() 方法返回一个布尔值
```
 // update
$scope.save = function(data) {
    // appid 从 URL 中进行获取
    data["appid"] = $stateParams.appid
    if ($scope.groupData.hasOwnProperty(data.key))
    {
        // update
        Request.post('/wuxing/group_update', data ,
        function (res) {
            $scope.get_list();
        });
    }
    else
    {
        // create
        Request.post('/wuxing/group_create', data ,
        function (res) {
            $scope.get_list();
        });
    }

};
```
