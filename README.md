# iOS TextField Demo

## 简介

本 Demo 展示 UITextField 的用法，包括文本输入、代理处理和键盘交互。UITextField 是 iOS 中用于单行文本输入的控件。

## 基本原理

UITextField 是 UIKit 框架中用于接收用户单行文本输入的控件，其核心机制包括：

1. **占位符**：显示提示文字，指导用户输入内容
2. **边框样式**：多种预设的边框样式可选
3. **代理模式**：通过代理处理输入完成、返回键等事件
4. **键盘管理**：控制键盘类型、返回键类型，输入完成后收起键盘

## 教程

### 1. 创建文本框

```swift
let textField = UITextField()
textField.placeholder = "请输入内容"
textField.borderStyle = .roundedRect
```

### 2. 常用属性

```swift
// 占位符
textField.placeholder = "请输入用户名"

// 边框样式
textField.borderStyle = .none        // 无边框
textField.borderStyle = .line        // 线条边框
textField.borderStyle = .roundedRect // 圆角矩形（常用）
textField.borderStyle = .bezel      // 边框凹陷效果

// 字体
textField.font = .systemFont(ofSize: 16)

// 自动纠错
textField.autocorrectionType = .no  // 关闭自动纠错

// 返回键类型
textField.returnKeyType = .done     // 完成
textField.returnKeyType = .go       // 前往
textField.returnKeyType = .search   // 搜索
textField.returnKeyType = .next     // 下一个

// 密码输入
textField.isSecureTextEntry = true
```

### 3. 代理处理

```swift
textField.delegate = self

// 实现 UITextFieldDelegate
extension ViewController: UITextFieldDelegate {
    func textFieldShouldReturn(_ textField: UITextField) -> Bool {
        textField.resignFirstResponder()  // 收起键盘
        return true
    }
}
```

## 关键代码详解

本 Demo 的核心代码：

### 初始化文本框
```swift
textField.placeholder = "请输入内容"
textField.borderStyle = .roundedRect
textField.font = .systemFont(ofSize: 16)
textField.autocorrectionType = .no
textField.returnKeyType = .done
textField.delegate = self
```

**代码解析**：
- `placeholder`：输入为空时显示的灰色提示文字
- `borderStyle`：设置圆角矩形边框样式
- `font`：设置输入文字的字体大小
- `autocorrectionType = .no`：关闭自动纠错，适合用户名等场景
- `returnKeyType = .done`：将返回键显示为"完成"
- `delegate`：设置代理以处理键盘事件

### 代理方法实现
```swift
extension ViewController: UITextFieldDelegate {
    func textFieldShouldReturn(_ textField: UITextField) -> Bool {
        textField.resignFirstResponder()
        getInput()
        return true
    }
}
```

**关键点说明**：
- `textFieldShouldReturn`：用户点击键盘返回键时调用
- `resignFirstResponder()`：收起键盘，结束文本输入状态
- 返回 `true` 表示允许执行默认行为

### 获取输入内容
```swift
@objc private func getInput() {
    resultLabel.text = "输入内容: \(textField.text ?? "无")"
}
```
- 使用 `??` 操作符处理可选值，当 text 为 nil 时使用默认值 "无"

### Auto Layout 约束
```swift
NSLayoutConstraint.activate([
    textField.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor, constant: 50),
    textField.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 20),
    textField.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -20),
    textField.heightAnchor.constraint(equalToConstant: 44)
])
```
- 固定高度为 44pt，符合 iOS 控件标准高度

## 运行效果

1. 屏幕上显示一个圆角文本框，提示"请输入内容"
2. 点击文本框会弹出键盘，点击"完成"键收起键盘
3. 点击"获取输入"按钮，下方显示输入的内容
4. 支持在文本框内直接按返回键获取输入
