## Magpie 不起作用

首先，请确保你的使用方法正确。如果确实是 Magpie 的 bug 请查看 Issues 或 Discussions ，或者提交新的 issue。

## 如何自定义缩放效果（比如改变 FSR 的锐度）？

请查阅[自定义缩放](https://github.com/Blinue/Magpie/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E7%BC%A9%E6%94%BE)。

## 屏幕上有两个光标

v0.6.1 之后不应遇到此问题。如果你在最新版本上遇到了这个错误，请提交 issue。

## 双重监控

使用性能计数器屏显时，例如RTSS(Rivatuner Statistics Server)，magpie缩放后可能产生两个OSD计数显示层，
这是由于 v0.7.0 使用d3d的捕获方式呈现画面，它也会被RTSS捕捉，添加到黑名单解决。

## 错误代码
### 0x88990027
图像尺寸不被你的GPU支持，可以尝试降低显示器分辨率。

### 0x80070057
你没有提前禁用该程序的 [系统缩放](https://github.com/Blinue/Magpie#%E4%BD%BF%E7%94%A8%E6%8F%90%E7%A4%BA)

## 使用 WinRT Capture 出错

此模式只支持 v1909 及之后的 Windows 版本，此外也有部分游戏不支持此模式。

## 快捷键不起作用，但可以使用 `5秒后缩放`

你需要让 Magpie 拥有与源窗口相同或更高的权限，尝试以管理员身份运行 Magpie。

## 是否支持多屏？

目前不支持，Magpie 只能识别主屏幕。

## 卡顿/延迟

Magpie 在 GPU 上执行缩放运算，确保你有一个主流的 GPU，否则请提交 issue。

## 我想对 Magpie 做一些喜闻乐见的事情，需要获得许可吗？

不需要，但你要遵守它的 [LICENSE](https://github.com/Blinue/Magpie/blob/master/LICENSE)。

## 在多人游戏中使用 Magpie 会被认定为作弊吗？

v0.6.1 及之后的版本可以在多人游戏中使用。