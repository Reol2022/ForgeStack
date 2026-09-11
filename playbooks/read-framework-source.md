# Read Framework Source

目标是理解关键调用链、核心抽象与设计边界，而不是“读完源码”。

`Documentation / Demo → Define Question → Locate Entry Point → Trace One Call Chain → Find Core Data Structure → Run Minimal Example → Debug / Breakpoint → Draw Architecture → Extract Pattern → Write Source Reading Note`

先从官方文档或可运行 Demo 定义一个具体问题，例如“请求如何到达验证器”。从入口追踪一条真实链路，找到承载状态的核心数据结构；通过最小样例和断点验证理解。最后使用 [Source Reading Template](../templates/source-reading-template.md) 写下证据、边界和可复用 Pattern。

