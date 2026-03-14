# iOS TextField Demo

## 简介

展示 UITextField 的用法：文本输入、代理处理。

## 启动和使用

在 Xcode 中打开 `ios-textfield-demo.xcodeproj`，运行即可。

## 教程

### 创建文本框

```swift
let textField = UITextField()
textField.placeholder = "请输入内容"
textField.borderStyle = .roundedRect
textField.delegate = self
```

### 常用属性

- `placeholder`: 占位符
- `borderStyle`: 边框样式
- `returnKeyType`: 返回键类型
- `secureTextEntry`: 密码输入模式
