# Adreno650

OnePlus 8T（kebab / Qualcomm SM8250）A650 内核 GPU 驱动与主机测试代码。

本仓库是 P33 16K（XNU 8796.141.3 / iOS 16.7.16 20H392）设备仓库
[`yecw/kebab-ios16-gpu`](https://github.com/yecw/kebab-ios16-gpu) 中
`drivers/Adreno650/` 的独立镜像，来源为 P33 `kebab-ios16-gpu` 的
`orig-display-migration` 分支；上游参考基线为
[`FFT-infra/Adreno650`](https://github.com/FFT-infra/Adreno650)（本地引用
`refs/Adreno650`，`84f4b44`）。

> 说明：仓库由 A740 驱动骨架移植而来，部分历史标识/说明仍保留 `A740` 字样；
> 本仓库实际承载的是 **kebab / SM8250 / A650** 的 16K 内核侧 GPU 代码。

## 适用范围与当前状态

- 目标：kebab（SM8250）A650 内核 GPU 驱动，配套原版 iOS 16.7.16（20H392）用户态。
- 相对 `refs/Adreno650`，本导入快照包含 16K 相关改动：
  - `NativeAdrenoCpu.cpp`
  - `NativeAdrenoMemory.cpp` / `NativeAdrenoMemory.h`
  其余文件集合与上游参考基线一致。
- 本仓库是**驱动代码与主机测试快照**，不包含 iOS/内核构建产物或镜像。
- **尚未完成**：
  - 尚未接入原版 `IOGPUFamily` / `IOAcceleratorES` 的启动发布链；
  - 尚未把 A650 GPU 提交、GMU/SMMU 与 Metal 发现接到原版
    `IOMobileFramebufferLegacy` / `NativeLegacyDisplay` 显示栈；
  - 因此当前分支不能宣称 Metal、CoreAnimation GPU 合成或桌面 GPU 加速已验收。
- 安全边界：不伪造 GPU/文档完成记录，不绕过真实 MACF/ACL/watchdog；PAS13/`PIPAGPU`
  单次授权已用完，**禁止再次触发**。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `NativeAdrenoService.cpp` / `NativeAdrenoPublish.cpp` | 驱动服务与运行时发布/观测 |
| `NativeAdrenoGmu*` | GMU 配置、上下文、内存、平台与服务 |
| `NativeAdrenoSmmu*` | SMMU 上下文、内存与服务 |
| `NativeAdrenoGpu*` / `NativeAdrenoClient*` | GPU 对象、客户端与用户态 ABI |
| `NativeAdrenoMemory*` / `NativeAdrenoVm*` | 内存、VM 与别名映射 |
| `NativeAdrenoRing*` / `NativeAdrenoSubmit*` / `NativeAdrenoCpInit*` | 命令环、提交与 CP 初始化 |
| `NativeAdrenoIrq*` / `NativeAdrenoTimer*` / `NativeAdrenoPreempt*` | 中断、定时器与抢占 |
| `NativeAdrenoAccelerator.cpp` | `AGXAccelerator : IOAcceleratorES` 发现入口 |
| `NativeAdrenoUserClient*` | 用户客户端 |
| `NativeGpuPerfCounters*` / `NativeGpuTrace*` | 性能计数与 trace |
| `tests/` | 主机侧单元/契约测试与 kernel shim |
| `LICENSE` | MIT |

## 构建与测试

- 在 P33 16K 设备树中，GPU 归档由
  [`kebab-ios16-gpu/scripts/build-gpu-pipa-16k.py`](https://github.com/yecw/kebab-ios16-gpu/blob/orig-display-migration/scripts/build-gpu-pipa-16k.py)
  编译（对应 devices 仓库 `board.toml` 的 `archives`）。
- 主机测试位于 `tests/`，需按对应 P33/UniXNU 构建环境编译运行；本快照不附带预编译产物。
- 与显示栈、镜像和实机状态的完整上下文见设备仓库交接文档：
  - [`HANDOFF-ORIG-DISPLAY-MIGRATION.md`](https://github.com/yecw/kebab-ios16-gpu/blob/orig-display-migration/HANDOFF-ORIG-DISPLAY-MIGRATION.md)
  - 本地工作区：`/Users/luminzhi/UniXNU/HANDOFF-16K-P33-DISPLAY-MIGRATION.md`

## 已知限制

- 本仓库不包含板级 ADT、GOP/显示、触摸、电源或内核预链接配置；这些在设备仓库中维护。
- A650 的实机 GPU 资格（命令执行、ZAP/PAS、离屏绘制等）应引用设备仓库的具体资格记录；
  本 README 不重复声明未经当前分支验证的能力。
- Metal/Shader/GMEM/GPU 桌面呈现仍是后续工作，当前显示栈为原版 IOSurface +
  IOMobileGraphicsFamily 与 GOP/legacy CPU 呈现路径。

## License

MIT；见 [LICENSE](LICENSE)。
