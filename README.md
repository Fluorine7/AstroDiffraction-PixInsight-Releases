# AstroDiffraction for PixInsight

© Fluorine Zhu 2026

## 中文

AstroDiffraction 用于为 PixInsight 图像添加衍射星芒。当前 macOS 和 Windows 版本均为 **1.9.0.0013**，适用于 **PixInsight 1.9.5 及以上版本**。模块和更新索引均使用 **Fluorine7 CPD 开发者身份**签名。

**请在完成色彩平衡和 BXT 后、拉伸之前使用，图像须保持线性。**

| 平台 | 安装包 |
| --- | --- |
| macOS 14 及以上，Apple Silicon | [下载 macOS 版](AstroDiffraction-1.9.0.0013-macos-arm64.zip) |
| Windows x64 | [下载 Windows 版](AstroDiffraction-1.9.0.0013-windows-x64.zip) |

暂不提供 Linux 或 Intel Mac 安装包。

### 安装

1. 打开 **Resources → Updates → Manage Repositories**，添加以下地址，保留末尾的 `/`：

   ```text
   https://raw.githubusercontent.com/Fluorine7/AstroDiffraction-PixInsight-Releases/main/
   ```

2. 运行 **Resources → Updates → Check for Updates**，安装后重启 PixInsight。
3. 从 **Process → Convolution → AstroDiffraction** 打开模块。

手动安装：完整解压对应平台的 ZIP，在 **Process → Modules → Install Modules** 中搜索解压包的 `bin/`。请保留模块旁的 `.xsgn` 签名文件和 `doc/tools/AstroDiffraction/` 文档目录。内置预设无需另行下载。

### 最近更新

**1.9.0.0013 (macOS / Windows x64)** 加快星点检测、测光和星芒叠加。单图生成时，若图像、检测灵敏度和完整星表均未变化，工作台会复用测光结果，调整强度后再次生成更快。大幅面远场计算减少了内存占用和临时文件写入。Windows 版从 0008 升级后，内存紧张时也可将 RGB 远场衍射核分通道暂存到磁盘。光学采样和 L/RGB 标定保持不变，现有预设可继续使用。

**1.9.0.0011 r2 (macOS)** 修复首次发布的 0011 安装后可能出现的 `Permission denied` 错误。已遇到该错误的用户请检查更新，安装最新版本后重启 PixInsight。模块、签名内容和星芒效果保持不变。

**1.9.0.0011 (macOS)** 星点检测、测光和首次远场 FFT 更快，调整星芒强度后再次生成也更快。FFT 网格、波长采样、星芒长度和 L/RGB 标定保持不变，可沿用现有预设。

**1.9.0.0009 (macOS)** 内存紧张时，程序会将 RGB 远场衍射核分通道暂存到系统临时目录，保留原有光学采样和星芒长度。磁盘读写可能延长生成时间。进程控制台会显示内存或临时磁盘空间不足的具体原因。

**1.9.0.0008** 加快长星芒的首次生成。优化了远场计算中的传感器像素积分，并在直接叠加大尺寸衍射核时按行并行处理。FFT 网格、波长采样数量和每个像素的累加顺序保持不变。

**1.9.0.0007** 将共同恒星测光与全图线性拟合进行比较。两者增益相差超过 10% 时，控制台会提示。星芒层只按增益换算，不叠加背景偏移。两张图上的星核都过曝时，无论选择哪张参考图，都使用 L 估算星核通量，并从 RGB 星翼获取可靠的颜色。

**V1.9.0** 支持 L/RGB 联动输出，改善了亮星星芒向外渐隐的效果。亮星增宽默认为 0.30。单片、双片和 JWST 的默认强度分别为 3.00、1.00 和 0.50。切换光学结构时，如果强度仍为上一种结构的默认值，程序会自动切换到新默认值。

可见门槛先筛选星点，数量上限再限制渲染颗数，设为 0 表示不限。双片、JWST 或大像素尺寸下，少数亮星也可能触发耗时的远场计算。试调时可选“轻量 · 30 颗短芒”，跳过远场扩展。

- **V1.7.4**：在界面上增加常驻的使用时机提示。
- **V1.7.3**：修复“撤回星芒”后的历史记录；再次生成时不再累积旧的 AD 步骤。
- **V1.7.2**：提高大核和远场采样精度，加快首次计算。

旧版安装包、模块及签名保存在 [archive/](archive/)，PixInsight 更新不会下载这些归档。

### 联网与隐私

“使用已解析的坐标（需要联网）”默认启用。检测星点时，模块会通过 HTTPS 查询 CDS/VizieR 的 Bright Star、Tycho-2 和补充 Gaia DR3 星表。请求包含天区坐标、范围和星等条件等检索信息，**不上传图像、文件名或本机路径，也没有遥测或使用跟踪**。服务及代理可见来源 IP 等常规连接信息。关闭该选项后使用本地图像检测；打开界面本身不会发起查询。

查询可能访问以下镜像地址。`vizier.cds.unistra.fr`, `vizier.idia.ac.za`, `vizier.cfa.harvard.edu`。模块检查 HTTPS 证书、主机名和返回表格的内容。动态查询结果没有独立的发布方校验和。

星表数据仅缓存在内存中，Gaia 缓存最多保留十分钟。用户预设保存在 Windows 的 `%LOCALAPPDATA%\AstroDiffraction` 或 macOS 的 `~/Library/Application Support/AstroDiffraction`。大型 FFT 按需使用系统临时目录，完成或取消后清理。模块不启动外部程序、不自行安装其他软件，也不请求管理员权限。

使用与隐私说明、第三方声明和许可证随安装包提供，位于 `doc/tools/AstroDiffraction/`。打开其中的 `AstroDiffraction.html` 即可离线阅读。

## English

AstroDiffraction adds diffraction spikes to images in PixInsight. The current version for macOS and Windows is **1.9.0.0013**. Both require **PixInsight 1.9.5 or later**. Modules and the update index are signed with the **Fluorine7 CPD identity**.

**Use it after color balance and BXT, before stretching, while the image is still linear.**

| Platform | Package |
| --- | --- |
| macOS 14 or later, Apple Silicon | [Download for macOS](AstroDiffraction-1.9.0.0013-macos-arm64.zip) |
| Windows x64 | [Download for Windows](AstroDiffraction-1.9.0.0013-windows-x64.zip) |

Linux and Intel Mac packages are not available.

### Installation

1. Open **Resources → Updates → Manage Repositories** and add this URL, including the final `/`:

   ```text
   https://raw.githubusercontent.com/Fluorine7/AstroDiffraction-PixInsight-Releases/main/
   ```

2. Run **Resources → Updates → Check for Updates**, install, then restart PixInsight.
3. Open **Process → Convolution → AstroDiffraction**.

For manual installation, extract the entire ZIP and search its `bin/` directory under **Process → Modules → Install Modules**. Keep the module's `.xsgn` signature file and the `doc/tools/AstroDiffraction/` directory. Built-in presets need no separate download.

### Recent updates

**1.9.0.0013 (macOS / Windows x64)** Faster star detection, photometry and spike rendering. When the image, sensitivity and complete star list match, the workbench reuses photometry for single-image renders. This also speeds up strength adjustments. Large far-field calculations use less memory and write less temporary data. Windows users upgrading from 0008 can now use disk storage for individual RGB far-field channels when memory is limited. Optical sampling and L/RGB calibration are unchanged. Existing presets still work.

**1.9.0.0011 r2 (macOS)** Fixes a `Permission denied` error when reading the module signature after installing the first 0011 package. If you saw this error, check for updates, install the latest version and restart PixInsight. The module, its signature and rendering results are unchanged.

**1.9.0.0011 (macOS)** Star detection, photometry and the first far-field FFT run faster. Changing spike strength and rendering again also takes less time. The FFT grid, wavelength sampling, spike length and L/RGB calibration are unchanged. Existing presets work as before.

**1.9.0.0009 (macOS)** When memory is limited, AstroDiffraction can store RGB far-field kernels one channel at a time in the system temporary directory. This preserves optical sampling and spike length but can increase rendering time. The Process Console now reports details of memory and temporary disk space errors.

**1.9.0.0008** speeds up the first render of long diffraction spikes. Far-field sensor integration is faster, and large diffraction kernels are applied directly across multiple rows in parallel. The FFT grid, wavelength sampling and per-pixel addition order are unchanged.

**1.9.0.0007** compares stellar photometry with a linear fit across the frame. The console warns when the gains differ by more than 10%. Spike layers use the gain alone, leaving the background offset untouched. If both cores are saturated, either reference uses L for flux recovery and RGB wings for colour when reliable.

**V1.9.0** adds linked L/RGB output and smoother fading along bright-star spikes. Bright-star widening defaults to 0.30. Single vanes, double vanes and JWST use strengths of 3.00, 1.00 and 0.50 respectively. Switching optics adopts the new default if the strength still matches the previous default.

The visibility threshold filters stars first. The count limit then caps the number rendered (0 means unlimited). With double vanes, JWST or large pixels, even a few bright stars can trigger costly far-field calculations. For quick trials, the 30-star short-spike preset skips far-field extension.

- **V1.7.4**: adds a permanent reminder of when to use the process.
- **V1.7.3**: fixes history handling when retracting spikes, so generating again does not accumulate old AD steps.
- **V1.7.2**: improves large-kernel and far-field sampling accuracy and speeds up the first calculation.

Older packages, modules and signatures are kept in [archive/](archive/). PixInsight's updater does not download the archive.

### Network and privacy

The solved-coordinate option is enabled by default. During star detection, the module queries the Bright Star, Tycho-2 and supplementary Gaia DR3 catalogs through CDS/VizieR over HTTPS. Requests contain field coordinates, search limits and magnitude filters. **Images, filenames and local paths are not uploaded. There is no telemetry or usage tracking.** The service and any proxy can see ordinary connection metadata, such as the source IP. Disable this option to use local image detection. Opening the interface alone does not make a query.

Queries may use these mirrors — `vizier.cds.unistra.fr`, `vizier.idia.ac.za`, `vizier.cfa.harvard.edu`. The module checks HTTPS certificates, hostnames and returned table contents. Dynamic results have no independent publisher checksum.

Catalog data stays in memory; the Gaia cache lasts up to ten minutes. User presets are stored in `%LOCALAPPDATA%\AstroDiffraction` on Windows or `~/Library/Application Support/AstroDiffraction` on macOS. Large FFTs may use the system temporary directory, with cleanup after completion or cancellation. The module launches no external programs, installs no other software and requests no elevated privileges.

User documentation, privacy information, third-party notices and licenses are included under `doc/tools/AstroDiffraction/`. Open `AstroDiffraction.html` there to read them offline.

## Acknowledgments and licenses

This product is based on software from the PixInsight project, developed by Pleiades Astrophoto and its contributors (https://pixinsight.com/).

Both packages include `THIRD-PARTY-NOTICES.txt` and complete license texts under `doc/tools/AstroDiffraction/`.
A CPD signature identifies the developer and verifies integrity; it is not Pleiades Astrophoto product approval or an endorsement.
