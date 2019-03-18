### 1.在HTML中引用js文件，js文件中有中文时
```
<script type="text/javascript" src="./JavaScript.js" charset="UTF-8"></script>
```
type 和 charset两者必不可少，不然中文显示乱码。

### 2.模板字符串
ES6新增了一种模板字符串，表示方法和上面的多行字符串一样，但是它会自动替换字符串中的变量。使用的是 *`*，键盘上tab键上面的那个。
```
var name = '小明';
var age = 20;
var message = `你好, ${name}, 你今年${age}岁了!`;
alert(message);
```
多行字符串也是以 *`* 开头
