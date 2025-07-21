## 1. clip: true的作用
* 内容裁剪：确保子项目不会绘制在ListView的边界之外
* 性能优化：只渲染可见区域内的内容
* 视觉整洁：避免内容溢出造成的视觉混乱

> 示例代码：

```
ListView {
    id: managementRuleListView
    anchors.fill: parent
    anchors.margins: 8
    model: dataDiscoveryEngine.getScanRules()
    currentIndex: -1
    clip: true
    ...
}
```

> 样式预览

![示例](https://github.com/user-attachments/assets/813924c3-e0ba-4ad8-a5d8-d5777ffb0569)


## 2. 自动延伸列表

Layout.preferredHeight: Math.max(x, y)  //返回max中x和y的最大值

> 示例代码
```
Rectangle {
    Layout.fillWidth: true
    Layout.preferredHeight: Math.max(200, assessmentListView.contentHeight + 16)
    border.color: Qt.color("#ddd")
    radius: 4

    ListView {
        id: assessmentListView
        anchors.fill: parent
        anchors.margins: 8
        ...
    }
}
```
 
> ### 2.2扩展

> Math所有方法：
> * max(x, y)，返回 x 和 y 中的最大值。
> * min(x, y)，返回 x 和 y 中的最小值。
> * abs(x)，返回数的绝对值。
> * sqrt(x),返回数的平方根。
> * pow(x, y)，返回 x 的 y 次幕。
> * random()，返回 0〜1 之间的随机数。
> * sin(x)，返回数的正弦值。
> * asin(x)，返回数的反正弦值。
> * exp(x)，返回 e 的指数。
> * log(x)，返回数的自然对数（底为 e)。
> * valueOf()，返回 Math 对象的原始值。

