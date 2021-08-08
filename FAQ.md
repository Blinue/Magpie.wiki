## Magpie 不起作用

首先，请确保你的使用方法正确。如果确实是 Magpie 的 bug 请查看 Issues 或 Discussions ，或者提交新的 issue。

## 如何自定义缩放效果（比如改变 FSR 的锐度）？

请查阅[自定义缩放](https://github.com/Blinue/Magpie/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E7%BC%A9%E6%94%BE)。

## 屏幕上有两个光标

首先尝试将“注入模式”设为“运行时注入”，如果这不起作用，将它设为“启动时注入”，如果依然不起作用，请提交 issue。

## 出现 0x88990027 错误

你的屏幕分辨率不被你的GPU支持，见 [#17](https://github.com/Blinue/Magpie/issues/17)

## 使用 WinRT Capture 抓取模式崩溃

如果你的系统是v1903或v1909，请查看 [#29](https://github.com/Blinue/Magpie/issues/29)，否则请提交 issue。

## 是否支持多屏？

目前不支持，Magpie 只能识别主屏幕。

## 卡顿/延迟

Magpie 在 GPU 上执行缩放运算，确保你有一个主流的 GPU，否则请提交 issue。

## 我想对 Magpie 做一些喜闻乐见的事情，需要获得许可吗？

不需要，但你要遵守它的 [LICENSE](https://github.com/Blinue/Magpie/blob/master/LICENSE)。

## 在多人游戏中使用 Magpie 会被认定为作弊吗？

我无法给出确定的答复，见 [#28](https://github.com/Blinue/Magpie/issues/28)。