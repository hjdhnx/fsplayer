# Android ByteVC2（bv2C）软解构建说明

> 2026-12-18 · 用于 DsPlayer 的 FS 内核插件（`ext/plugin_fs` 1.0.1）arm64 bv2C 支持。

## 改动清单

1. `ijkmedia/wrapper/android/fsplayer/src/main/cpp/CMakeLists.txt`
   —— 把 `libbyteVC2dec.so`（`FFToolChain/.../universal/bytevc2/bytevc2-${ARCH}/lib/`）
   并进 `target_link_libraries` 的 `-Wl,--start-group ... -Wl,--end-group` 链接组，
   产物存在时才加，缺失则退化为无 bv2C 版本（arm32 / 未打补丁的 FFmpeg）。
2. `tools/bytevc2/` —— bytevc2 补丁全套（`apply.py` + `bytevc2dec.c` / `bytevc2_api.h` /
   `bytevc2_nal.c` / `bytevc2_nal.h` + `libbyteVC2dec.so`），与
   `hjdhnx/libmpv-android-video-build` 的 `buildscripts/bytevc2/` 同内容。
3. `ijkmedia/wrapper/android/fsplayer/src/main/jniLibs/arm64-v8a/libbyteVC2dec.so`
   —— 运行时解码库（arm64 only，md5 `3e8abd2b99ec5297fe0105b757090451`）。
   AAR 打包时会自动带上（`lib/arm64-v8a/`）；`libfsplayer.so` 的
   `DT_NEEDED` 里有它，缺库会导致加载失败。arm32 不提供（`libfsplayer.so`
   v7a 版也不依赖它）。

FFmpeg 本身**不改上游源文件**，而是用 `tools/bytevc2/apply.py` 打补丁后重新编
arm64 静态库：

- `libavcodec/bytevc2dec.c` / `bytevc2_api.h` / `bytevc2_nal.c` / `bytevc2_nal.h`
- `codec_id.h`: `AV_CODEC_ID_BYTEVC2 = 0x21004`
- `codec_desc.c` / `allcodecs.c` / `Makefile` / `isom_tags.c`（`bv2C` fourcc）
- `mov.c`: `mov_read_bv2c`（HEVC → BYTEVC2 codec_id 切换）

## 复现步骤（Windows + NDK 29，2026-12-18 实测）

1. **FFmpeg 8.1.2 源码 + FFToolChain 29 补丁 + bytevc2 补丁**
   - 解压 `ffmpeg-8.1.2.tar.gz`，应用 FFToolChain（`debugly/MRFFToolChainBuildShell`
     的 `patches/ffmpeg-n8.1.2/*`，29 个文件）；
   - `python3 tools/bytevc2/apply.py <ffmpeg 树>`（脚本幂等）；
   - 依赖静态库来自上游 FFToolChain CI 的 `ffmpeg8.zip`/`ass.zip`/`yuv.zip`
     解压后的 `universal/*/*-arm64/lib`（bytevc2 目录用 `tools/bytevc2/libbyteVC2dec.so`
     补到 `universal/bytevc2/bytevc2-arm64/lib/`）。
2. **configure**（照官方 AAR 的 `config.h` 361 项参数 + `--enable-decoder=bytevc2`，
   `--pkg-config` 指向自写 shim，`--host-cc` 复用 NDK clang，`--enable-jni`）
   - `ffbuild/library.mak` 的 `echo $^ > $@.objs` 在 Windows 命令行过长，
     改为 `$(Q)$(file >$@.objs,$^)`（仅 Windows 构建所需，不入上游）；
   - `make -j20` 出 7 个 `.a`。
3. **重编 `libfsplayer.so`（arm64）**
   - 把 7 个 `.a` 与头文件（保持 `include/libavcodec/...` 子目录结构，否则
     会遮蔽 NDK `jni.h`）拷回 `FFToolChain/build/product/android/universal/ffmpeg/ffmpeg-arm64/`；
   - cmake（NDK 29.0.14206865 toolchain，`ANDROID_ABI=arm64-v8a`，
     `ANDROID_PLATFORM=android-21`，Ninja）+ 编译 + `llvm-strip`。
4. 产物验收：
   - `llvm-readelf -d`：`NEEDED libbyteVC2dec.so`，LOAD 段 `0x4000` 对齐；
   - `llvm-nm -D`：`byteVC2dec_*` 20 个未解析符号 + 导出符号集与原 AAR 一致；
   - 放 `ext/plugin_fs/app/src/main/jniLibs/arm64-v8a/{libfsplayer.so,libbyteVC2dec.so}`
     （`pickFirsts` 覆盖 AAR 同名 so），arm32 仍用 AAR 原版（无 bv2C）。

## 已知限制

- `FSTrackInfo` 轨道索引仍是「meta 数组位置」而非真实 stream 下标（上游 #114
  修复在 1.1.5 才进）；有章节/外挂字幕时内嵌字幕轨选择可能错位——升级到基于
  1.1.5 的 AAR 并重编 so 后可消解。
