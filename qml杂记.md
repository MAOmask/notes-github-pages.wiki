## 1. clip: true的作用
* 内容裁剪：确保子项目不会绘制在ListView的边界之外
* 性能优化：只渲染可见区域内的内容
* 视觉整洁：避免内容溢出造成的视觉混乱

示例代码：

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

## 2. 