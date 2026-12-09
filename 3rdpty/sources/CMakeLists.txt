# Android 外部 CMake 工程必须继承完整 NDK、ABI、API 和 STL，不能只传系统名。
set(ICE_ANDROID_CMAKE_ARGS "")
# 外部工程不会自动继承父项目缓存，只传编译器路径可能退回 NDK 默认 ARMv7。 显式列表与桌面公共参数分离，避免污染 Windows SDK 与
# macOS 部署设置。 列表只包含平台属性，不传播业务 PGO 或链接时优化。
if(ANDROID)
  list(
    APPEND
    ICE_ANDROID_CMAKE_ARGS
    "-DCMAKE_TOOLCHAIN_FILE=${CMAKE_TOOLCHAIN_FILE}"
    "-DANDROID_ABI=${ANDROID_ABI}"
    "-DANDROID_PLATFORM=${ANDROID_PLATFORM}"
    "-DANDROID_STL=${ANDROID_STL}"
    "-DCMAKE_SYSTEM_VERSION=${CMAKE_SYSTEM_VERSION}")
endif()

# iOS 外部构建不会自动继承 Apple SDK 参数。统一传递平台、架构和部署下限。 模拟器与真机可同时是 arm64，但绝不能使用同一个 Clang
# triple。 CMake 子工程用 CMAKE_OSX_* 参数识别目标系统与标准库。 Autotools、Meson 和 FFmpeg
# 由宿主直接运行，需要一份等效的 Clang 参数串。 两份参数同源，归档之间不会因不同构建系统而出现 arm64 平台混用。 APPLE
# 的宿主默认工具不能区分 iPhoneOS 与 iPhoneSimulator。 分别限定 SDK 还可防止头文件探测混用桌面框架。
# 这些设置仅传入外部依赖，不修改整个工程的编译器环境。 外部编解码探针也使用目标平台，不能通过宿主运行结果来决定归档能力。
# 桌面构建中两份参数保持为空，不覆盖已有工具链选项。
set(ICE_IOS_CMAKE_ARGS "")
set(ICE_IOS_TARGET_FLAGS "")
if(IOS)
  # CMake 已按交叉编译主机选好 sysroot，所有外部项目都使用这个绝对 SDK 路径。
  # 归档只在当前构建树重用，真机和模拟器依赖不会覆盖同一个私有安装根。
  set(_ice_ios_triple
      "${CMAKE_OSX_ARCHITECTURES}-apple-ios${CMAKE_OSX_DEPLOYMENT_TARGET}")
  if(CMAKE_OSX_SYSROOT MATCHES "[Ii][Pp]hone[Ss]imulator")
    string(APPEND _ice_ios_triple "-simulator")
  endif()
  set(ICE_IOS_TARGET_FLAGS
      "-target ${_ice_ios_triple} -isysroot ${CMAKE_OSX_SYSROOT}")
  set(ICE_IOS_CMAKE_ARGS
      "-DCMAKE_OSX_SYSROOT=${CMAKE_OSX_SYSROOT}"
      "-DCMAKE_OSX_ARCHITECTURES=${CMAKE_OSX_ARCHITECTURES}"
      "-DCMAKE_OSX_DEPLOYMENT_TARGET=${CMAKE_OSX_DEPLOYMENT_TARGET}")
endif()

# 3rdpty/sources/CMakeLists.txt

# 仅由上层 SOURCES_BUILD=ON 分支进入；预编译模式不会用缺包作为进入此处的理由。
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

# 先生成 FFmpeg 使用的目标架构和 OS 参数，随后各库脚本创建明确的消费目标。
include(arch-probe)
# 压缩与 MP3 编码目标必须先于 FFmpeg 建立，供其配置和最终链接闭包引用。
include(Buildzlib)
include(Buildlame)
# 三个平台使用同一组 Xiph 静态编码依赖，避免预编译消费与源码构建能力分叉。
if(CMAKE_SYSTEM_NAME STREQUAL "Linux"
   OR WIN32
   OR APPLE)
  include(Buildxiphcodecs)
endif()
include(Buildffmpeg)
# Rubber Band 依赖 FFTW 和采样率转换，前两者的目标须先完成配置。
include(Buildfftw)
include(Buildlibsamplerate)
include(Buildrubberband)
# spdlog 使用外部 fmt；包含顺序保证上游配置日志库时能找到同一格式化目标。
include(Buildfmt)
include(Buildspdlog)
# 输出后端在此只加入构建，不初始化声卡；设备资源由引擎运行期管理。
include(Buildopenal)
include(Buildsdl)
