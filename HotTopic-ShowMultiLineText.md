**当节点含有较多文本时，如何允许自动换行，并以多行显示文本**

**回答**

jsMind在样式中设置到节点的最大宽度，如果越宽，该节点内的文本将会被截断，并在末尾添加“...”，如果希望jsMind不进行此处理，可通过修改jsmind的样式表进行处理。

**示例**

```css
/*将 jsmind.css 里的内容修改成下面这样*/
/* 16行 */
jmnodes{position:absolute;z-index:2;background-color:rgba(0,0,0,0);min-width:420px;}
/* 17行 */
jmnode{position:absolute;cursor:default;max-width:400px;}
```