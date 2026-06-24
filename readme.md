## 应用加固

# App加固工具 (App Jiagu)

Android APK 安全加固工具，提供8大安全保护能力：

| 功能 | 说明 | 模块 | 状态 |
|------|------|------|------|
| **DEX文件加密** | AES-256-CBC + zlib压缩 → 运行时Native层解密加载 | `dex_encrypt.py` + `dex_loader.cpp` | ✅ 生效 |
| **防二次打包** | DEX SHA256校验 (解密后比对) + APK完整性 | `dex_encrypt.py`(checksums) + `dex_loader.cpp`(verify) | ✅ 生效 |
| **APK大小优化** | DEX zlib压缩 (体积缩小至30-40%)、移除META-INF旧签名 | `dex_encrypt.py` + `apk_optimizer.py` | ✅ 生效 |
| **防DEX内存截取** | ptrace反调试、Frida/Xposed检测、异常内存映射检测 | `anti_dump.cpp` | ✅ 生效 |
| **终端环境检测** | Root检测(13个路径)、模拟器检测(8种特征)、Magisk/Hook框架 | `env_check.cpp` | ✅ 生效 |
| **X86全平台** | arm64/armeabi/x86_64/x86 四架构 .so | NDK CMake + 4 ABI | ✅ 生效 |
| **签名校验** | 加固时注入keystore证书SHA256 → 运行时PackageManager校验 | `packer.py`(注入) + `sign_verify.cpp`(校验) | ✅ 生效 |
| **风险环境监测** | 后台线程周期性检测调试器/内存/进程/端口/SELinux | `risk_monitor.cpp` | ✅ 生效 |


密钥：T5XNKKJR377N