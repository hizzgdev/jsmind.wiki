**如何在节点里显示图片、表格、超链接等数据元素**

其它类似问题：

* 如何在jsMind里显示状态图标
* 如何显示freemind里节点的attribute

**回答**

jsMind 里每一个节点是一个 Node，Node 有一个 Topic 字段，该字段的内容就是思维导图上该节点上的内容。

Topic 字段不仅可存储普通文本，还可以存储 html 代码。如果需要在节点上显示复杂数据格式，只需按照 html 方式组织数据，并存储到 Topic 字段中，jsMind 将会以 html 的方式显示这些内容。

**示例**

```javascript
node_topic = '3月份人员出勤率<br/>';
node_topic += '<table>';
node_topic += '<tr><td>市场部</td><td>84%</td></tr>';
node_topic += '<tr><td>工程部</td><td>93%</td></tr>';
node_topic += '<tr><td>运营部</td><td>95%</td></tr>';
node_topic += '</table>';

mind.add_node(..., node_topic, ...);
mind.update_node(..., node_topic, ...);
```

**注意事项**

此方法可广泛用于各类复杂数据格式的显示，但是却不便于在界面上修改，如果需要对这种复杂格式的数据进行修改，还需要定制单独的编辑器，就相对比较复杂一些。