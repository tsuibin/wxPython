# wxPython / wxWidgets for Loongnix Server (loongarch64)

wxPython 4.2.4（Phoenix）与内置 wxWidgets 3.2.8 的源码、Loongnix Server 23.3 loongarch64
原生编译产物与构建记录。Beremiz IDE 依赖 wxPython（Loongnix 官方源无此包）。

- 上游：[wxWidgets/Phoenix](https://github.com/wxWidgets/Phoenix)（wxPython 4.2.4 sdist）
- 本仓库聚焦：源码 + loongarch64 二进制 + 可复现的源码构建脚本/补丁记录

## 文件

- `wxPython-4.2.4.tar.gz` — 上游 sdist（含 `ext/wxWidgets` 3.2.8）
- `wxPython-4.2.4-loongarch64-bin.tar.gz` — 编译好的 wxPython Python 模块（`wx/` 包，31 个 `.so`）
- `wxWidgets-3.2.8-loongarch64-bin.tar.gz` — 编译好的 wxWidgets 动态库（42 个 `libwx_*`）
- `SHA256SUMS` — 校验和
- `docs/BUILD-REPORT.md` — 源码编译全过程与踩坑
- `scripts/` — 构建脚本与最终 `setup.h` 配置

## 校验与使用

```bash
sha256sum -c SHA256SUMS
tar xzf wxPython-4.2.4-loongarch64-bin.tar.gz      # 得到 usr/lib64/python3.11/site-packages/wx/
tar xzf wxWidgets-3.2.8-loongarch64-bin.tar.gz     # 得到 usr/lib64/libwx_*、bin/wx-config
```

在 Loongnix 上验证：

```bash
export LD_LIBRARY_PATH=/path/to/wxinst/lib:/usr/lib64
export PYTHONPATH=/path/to/wxpyinst/usr/lib64/python3.11/site-packages
python3 -c 'import wx; print(wx.VERSION)'   # 应输出 (4, 2, 4, '')
```

验收状态：wxPython 4.2.4 在 loongarch64 上 `import wx` 成功，Frame/App 可用；
本产物已集成进 `tsuibin/beremiz-loongnix` 的 RPM。

## 从源码构建

见 `docs/BUILD-REPORT.md`。概要：

- 非 root：sysroot gcc/g++ 12.3 + GTK3/X11 全套 dev RPM（`dnf download` + `rpm2cpio`）
- wxWidgets：build.py build_wx，GTK3；修 configure 误判（gettimeofday/socklen）、
  补缺头文件/运行库软链、调 setup.h 开关（GRAPHICS_CONTEXT/PROTOCOL/URL/FS_INET 打开，
  URL_NATIVE/GLCANVAS 关闭）、`-fpermissive`
- wxPython：build.py sip build_py，编译 939 个 SIP C++ 文件（约 21 分钟）
- 全程非 root，工具链 sysroot 见 `tsuibin/beremiz` 构建报告

二进制均为原生 LoongArch ELF，并已 strip。
