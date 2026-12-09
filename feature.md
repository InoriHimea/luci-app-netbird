# 特性与外部请求

> 提议、搁置、在途的特性及对其他团队/上游的请求；交付并验证后整节迁入 `feature-m.md`，附设计要点（契约、决策、约束）。执行类事项写 `TODO.md`。

## [提议] 请求OpenWrt 24.10/25.12 backport ucode fd修复（2026-11-26）

- 内容：ucode上游提交1dd1f88c81（2026-10-16，source: close the file of a source after its compilation）修复已编译源文件fd常驻；OpenWrt main（ucode 2026-10-28）已含，24.10（2025-07-18）、25.12（2026-07-09）未含。
- 价值：rpcd每次HUP重载都会继承上一代全部.uc fd；插件侧v0.2.2-r3已改用rpcd restart规避，但其他包和固件自带的rpcd reload仍会累积。
- 12-09核实（只读）：上游已在准备bump（PR#25169评论区jow- 2026-09-14），现main已到2026-10-28（dfc64d41）含1dd1f88c81；fd关闭修复已随上游新版本进入main。已有社区PR：#25071（base openwrt-24.10，backport f2d62f82源文件去重，2026-09-14后无更新、未合）与#25169（base main，同主旨；评论区指出缓存复用有off/lineinfo不重置的缺陷）。即：①24.10有一条同类PR待社区推进，不必另开重复PR；②25.12无针对PR；③现main方案（直接bump版本携带1dd1f88c81）优于旧backport。后续跟进24.10#25071进展、25.12等待bump，如两周无进展再由本人名义提评论催办（提交不含现网信息）。
- 状态：已核实上游与社区现状，暂不提交新PR；待办为跟进#25071。
