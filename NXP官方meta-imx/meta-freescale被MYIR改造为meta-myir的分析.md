# NXP官方meta-imx/meta-freescale被MYIR改造为meta-myir的分析

以 MYIR i.MX93（myd-lmx9x-11x11）和 meta-myir 6.12.49-2.2.0 为例

## 目录

- 文档目的
- 一、先建立正确的心智模型
- 二、官方基线：meta-imx 与 meta-freescale 由哪些部分组成
- 三、MYIR 改造的总路线
- 四、第 1 步：复制官方 meta-imx 并改名
- 五、第 2 步：改造 setup 脚本和 EULA
- 六、第 3 步：machine 配置移植
- 七、第 4 步：U-Boot 和 Kernel 源码切换（概览）
- 八、第 5 步：镜像 recipe 移植
- 九、第 6 步：MYIR 私有 recipe 的组织
- 十、第 7 步：系统集成修改
- 十一、第 8 步：安全启动
- 十二、第 9 步：SWUpdate 和 A/B OTA
- 十三、第 10 步：编译和验证
- 十四、38 个 commit 逐提交分析台账
- 十五、关键文件逐 hunk 详细分析
- 十六、附录 A：INIT..HEAD 140 文件完整差异总表（含官方对应位置）
- 十七、维护、升级、排查时如何看这些差异
- 十八、附录 B：官方参考文件地图
- 十九、附录 C：关键变量速查
- 二十、总结


## 文档目的

本文是分析/对照文档，详细说明：

1. NXP 官方 meta-imx / meta-freescale 是怎么被 MYIR 改造成 meta-myir 的；
2. MYIR 每一步参照了哪些官方 meta 仓库的 layer、machine、distro、image
   和 recipe；
3. 哪些改动属于“机械复制改名”，哪些属于“板级适配”，哪些属于“产品化”，
   哪些只是开发期临时写法或误提交噪音；
4. 后续维护、升级和排查时应该怎么看这些差异。

本文只分析 meta layer、machine、distro、image、系统集成、安全启动和
OTA 的组织方式与差异。本文是学习/分析文档，不包含也不执行任何
eFuse/OTP 烧写操作；量产阶段的密钥替换和 fuse 配置另章单独说明。
U-Boot 和 Kernel 源码内部的板级移植，见后续文档：

    uboot与kernel移植参考指南.txt

本文的配套操作文档是：

    NXP官方meta-imx/meta-freescale的-learn分支同步MYIR meta-myir的修改参考指南.md

配套文档讲“如何不 fork meta-myir，而把有效修改同步到官方 meta-imx /
meta-freescale 的 -learn 分支”。本文不展开建分支、分阶段改文件的操作
步骤；本文把这些改动为什么发生、参照了什么、属于哪类、差异怎么看讲清楚。

本文基于当前工作区：

    ~/project/imx/sources/meta-myir
    meta-myir HEAD = 922e0f02a31ea47dc81743ee6e25f87294d26677
    官方基线      = NXP rel_imx_6.12.49_2.2.0
                    (= meta-imx commit 1cfbbb8f9ce1d6071775ea6083b79d98597c8206)
    meta-freescale = manifest revision 3d2781ad200846183ee3f3391f49512d0ef1b529
    manifest      = imx-6.12.49-2.2.0_dev.xml

注意：meta-myir 的 machine 配置当前有一个未提交修改：

    UBOOT_CONFIG ??= "sd_1g"  被改成了  "sd_2g"

这个改动用于选择 2G 内存版本的 U-Boot defconfig，后文会解释；分析时
需要区分“仓库 HEAD 状态”和“当前工作区状态”。

工作区说明：

    本文分析基于旧工作区 ~/project/imx 的历史快照（MYIR 源码及官方基线）。
    实际按 -learn 分支同步时的两阶段工作区流程——先在 hub 创建/推送 -learn 分支、
    修改并推送 manifest，之后 ~/project/learn 作为唯一后续工作区——见配套
    B 文档 2.0 节；本文出现的旧工作区路径只用于对照分析。

阅读顺序建议：

    1. 先看第 1~3 章：建立心智模型、官方基线、改造总路线与分类；
    2. 看第 4~12 章：按 MYIR 的改造步骤分析每一步改了什么、参照了什么；
    3. 需要逐提交/逐文件细节时查第 14、15、16 章：
         第 14 章：38 个 commit 逐提交分析台账
         第 15 章：关键文件逐 hunk 分析
         第 16 章：140 个文件净差异总表
    4. 维护/升级时看第 17 章；查官方参考文件和变量用第 18、19 章。

全文结构速览：

    一~三章   心智模型、官方基线（meta-imx + meta-freescale）、
              改造总路线与改动分类
    四章      INIT 复制/改名：707 文件、10 个内容差异、口径区分
    五章      setup 脚本与 EULA 分析
    六章      machine 配置分析
    七章      U-Boot/Kernel 源码切换（layer 层分析）
    八章      镜像 recipe 分析
    九章      MYIR 私有 recipe 组织与参照分析
    十章      系统集成修改分析（systemd/udev/psplash/busybox 等）
    十一章    安全启动分析
    十二章    SWUpdate 与 A/B OTA 分析
    十三章    编译、验证与常见问题分析
    十四章    38 个 commit 逐提交分析台账
    十五章    关键文件逐 hunk 详细分析
    十六章    140 文件完整净差异总表（附录 A）
    十七章    维护、升级、排查时如何看这些差异
    十八章    官方参考文件地图（附录 B）
    十九章    关键变量速查（附录 C）
    二十章    总结

## 一、先建立正确的心智模型


### 1.1 meta-myir 不是 meta-imx 的叠加层


很多人第一次看到 manifest 里同时有 meta-imx 和 meta-myir，会以为：

    meta-imx 提供 NXP 通用 BSP
    meta-myir 在它上面追加 MYIR 板级配置

实际不是。

当前 build-lmx9x/conf/bblayers.conf 中只有：

    sources/meta-myir/meta-myir-bsp
    sources/meta-myir/meta-myir-sdk
    sources/meta-myir/meta-myir-ml
    sources/meta-myir/meta-myir-v2x

没有：

    sources/meta-imx/meta-imx-bsp
    sources/meta-imx/meta-imx-sdk
    sources/meta-imx/meta-imx-ml
    sources/meta-imx/meta-imx-v2x

所以：

    meta-myir 是 NXP meta-imx 的整体 fork / 替代品，
    不是叠加在 meta-imx 之上的独立板级 layer。

官方 meta-imx 仍然被 repo 同步下来，主要作用是：

    - 作为上游基线
    - 作为 diff 对照
    - 作为以后升级 NXP BSP 的参考
    - 保留官方 README、LICENSE、SBOM、SCR 等资料

不要同时把 meta-imx-bsp 和 meta-myir-bsp 加入 BBLAYERS。两者都声明了
同名 BBFILE_COLLECTIONS（fsl-bsp-release），同时存在会发生 collection
重复、recipe 覆盖顺序混乱甚至 bitbake 报错。

对你的学习方案来说，目标不是再复制一个 meta-myir，而是：

    - 保留官方 meta-imx / meta-freescale 的 git 历史和分支结构；
    - 在 hub 下从官方对应版本创建 -learn 分支；
    - 只在 -learn 分支上叠加 MYIR 真正有功能的改动；
    - 以后通过 git rebase / merge 官方新 tag 来同步更新。

（以上说明分析目的；把有效修改同步到官方 -learn 分支的具体操作见
配套的 B 文档。本文后续重点分析 37 个功能提交对应了哪些官方文件、
哪些是有效改动、哪些是噪音。）

### 1.2 正确的层次关系


可以把整个构建理解成下面这样：

    poky
      |
    meta-openembedded
      |
    meta-freescale
      |  提供 i.MX 通用 machine include、imx-base.inc、tune 文件、
      |  Freescale 通用 bbclass 和基础 recipe
      |
    meta-myir
      |  提供 MYIR 板级 machine、MYIR 的 distro 副本、MYIR 镜像、
      |  MYIR 私有 recipe、对 NXP recipe 的 bbappend
      |
    meta-swupdate
    meta-swupdate-imx
         提供 SWUpdate 和 OTA 相关 recipe

meta-myir 内部又分成 5 个子 layer：

    meta-myir-bsp      板级 BSP、machine、驱动相关 recipe、私有 recipe
    meta-myir-sdk      distro 配置、镜像 recipe、SDK 相关
    meta-myir-ml       机器学习相关 recipe
    meta-myir-v2x      V2X 相关 recipe
    meta-myir-cockpit  eCockpit 相关 recipe

当前 myir-setup-release.sh 只把前四个挂进 BBLAYERS，cockpit 没有挂入。
这和官方 imx-setup-release.sh 的行为一致。

### 1.3 构建入口


init.sh 中实际使用的命令是：

    EULA=1 \
    DISTRO=fsl-imx-xwayland \
    MACHINE=myd-lmx9x-11x11 \
    source ./myir-setup-release.sh -b build-lmx9x

    bitbake myir-image-emmc

三个变量分别决定：

    MACHINE=myd-lmx9x-11x11
        -> sources/meta-myir/meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf

    DISTRO=fsl-imx-xwayland
        -> sources/meta-myir/meta-myir-sdk/conf/distro/fsl-imx-xwayland.conf

    myir-image-emmc
        -> sources/meta-myir/meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

EULA=1 会被 base/setup-environment 读取，并写入 local.conf：

    ACCEPT_FSL_EULA = "1"

myir-setup-release.sh 还会把 FSL_EULA_FILE 指向：

    sources/meta-myir/LICENSE.txt


## 二、官方基线：meta-imx 与 meta-freescale 由哪些部分组成


### 2.1 官方 meta-imx 的子 layer


NXP 的 meta-imx 不是单层，而是一个包含多个子层的仓库：

    meta-imx-bsp
        - NXP 板级 machine 配置
        - U-Boot、Kernel、ATF、imx-boot、firmware 等 recipe
        - 图形、多媒体、安全、连接性相关 recipe
        - NXP 通用 BSP 的 bbclass

    meta-imx-sdk
        - fsl-imx-* distro 配置
        - imx-image-core、imx-image-multimedia 等镜像
        - SDK 相关动态 layer

    meta-imx-ml
        - TensorFlow Lite、ONNX Runtime、NNStreamer 等机器学习 recipe

    meta-imx-v2x
        - V2X 相关 recipe

    meta-imx-cockpit
        - eCockpit 相关 recipe 和 machine

### 2.2 官方关键配置文件


后续对照时最常用的是这些文件：

    meta-freescale/conf/machine/include/imx-base.inc
        i.MX 通用 machine 基础配置。定义 SOC 系列、默认 bootloader、
        kernel、image 类型、firmware、MACHINEOVERRIDES 扩展等。

    meta-freescale/conf/machine/include/imx93-evk.inc
        i.MX93 EVK 的通用 machine include。MYIR 的
        myir-lmx9x-evk.inc 就是以它为模板裁剪出来的。

    meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf
        NXP i.MX93 11x11 LPDDR4X EVK 的 machine 配置。
        MYIR 的 myd-lmx9x-11x11.conf 结构上参照了它。

    meta-freescale/conf/machine/include/arm/armv8-2a/tune-cortexa55.inc
        Cortex-A55 tune 配置。

    meta-imx/meta-imx-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb
        imx-boot 打包 recipe。MYIR 在这里加入安全启动签名流程。

    meta-imx/meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
        U-Boot 源码地址、分支、SRCREV 的公共 include。

    meta-imx/meta-imx-bsp/recipes-kernel/linux/linux-imx_6.12.bb
        Linux 内核 recipe。

    meta-imx/meta-imx-sdk/conf/distro/fsl-imx-xwayland.conf
        X11 + Wayland 的 NXP distro。

    meta-imx/meta-imx-sdk/conf/distro/include/fsl-imx-base.inc
        NXP distro 的公共基础配置。

    meta-imx/meta-imx-sdk/recipes-fsl/images/imx-image-core.bb
        NXP 的基础测试镜像。MYIR 的 myir-image-emmc 以它为模板。

    meta-arm/meta-arm/recipes-security/optee/optee-examples.inc
        OP-TEE examples 的公共 include。MYIR 增加了 4.8.0 版本 recipe。

    meta-swupdate
        SWUpdate 上游 layer。

    meta-swupdate-imx
        NXP 提供的 SWUpdate 集成 layer，包含 systemd 服务、Web 页面、
        U-Boot 环境变量和 fw_env.config 等。

### 2.3 官方 meta-imx 的 setup 脚本


官方脚本：

    meta-imx/tools/imx-setup-release.sh
    meta-imx/tools/setup-utils.sh

它们负责：

    - 选择 MACHINE 和 DISTRO
    - 设置 FSL_EULA_FILE
    - 调用 sources/base/setup-environment
    - 把 meta-imx-bsp、meta-imx-sdk、meta-imx-ml、meta-imx-v2x
      挂到 bblayers.conf
    - 挂入 meta-nxp-demo-experience、meta-nxp-connectivity 等
    - 追加 package_deb 和 package-management 配置

MYIR 的 myir-setup-release.sh 是在这个脚本上改路径得到的。


### 2.4 官方 meta-freescale 的边界及和 MYIR 的关系


meta-freescale 是社区维护的通用 i.MX layer，和 NXP 的 meta-imx 是两个
独立仓库：

    仓库：https://github.com/Freescale/meta-freescale.git
    分支：walnascar
    manifest revision：3d2781ad200846183ee3f3391f49512d0ef1b529
    collection：freescale-layer
    priority：5

meta-freescale 提供：

    conf/machine/include/imx-base.inc       i.MX 通用 machine 基础
    conf/machine/include/imx93-evk.inc      i.MX93 EVK 公共 include
    conf/machine/imx93-11x11-lpddr4x-evk.conf  官方专用板 machine
    conf/machine/include/arm/armv8-2a/tune-cortexa55.inc
    classes/、recipes-bsp/、libubootenv bbappend 等
    machine 相关的通用配置/修复

MYIR 的改造与它的关系：

    - MYIR 没有 fork meta-freescale；meta-myir 仓库只是复制了 meta-imx，
      然后改名成 meta-myir-*；meta-freescale 仍以官方 layer 形式参与构建；
    - MYIR 的 myir-lmx9x-evk.inc 是在 meta-myir-bsp/conf/machine/include/
      下新建的，参照 meta-freescale 的 imx93-evk.inc 裁剪；
    - MYIR 的 myd-lmx9x-11x11.conf 参照官方 imx93-11x11-lpddr4x-evk.conf，
      放在 meta-myir-bsp/conf/machine/；
    - 官方 meta-freescale 中已有的 libubootenv_%.bbappend 等文件仍然生效，
      会和 MYIR 在 meta-imx-bsp 新增的 bbappend 叠加；
    - MYIR 没有修改 meta-freescale 的 imx-base.inc、imx93-evk.inc、
      tune-cortexa55.inc 等文件。

这一节的分析意义：

    - 分析 MYIR 改造时，必须把 meta-freescale 的通用配置作为对照基线；
      MYIR 的 include 不是原创 SoC 支持，而是对 imx93-evk.inc 的裁剪；
    - MYIR 的机器适配集中在 meta-myir-bsp 的两个新文件，meta-freescale
      本身零修改，这解释了为什么 MYIR 只需要 fork meta-imx；
    - 因为两边 collection 不同（fsl-bsp-release / freescale-layer），
      构建时它们可以共存；但 meta-myir-bsp 与官方 meta-imx-bsp 不能共存；
    - 升级或同步时要成对考虑 meta-imx 与 meta-freescale 两个官方基线，
      具体操作见配套 B 文档。


## 三、MYIR 改造的总路线


meta-myir 的 git 历史非常清楚地展示了改造顺序。第一条提交是：

    b7ebc3e3bb INIT:copy meta-imx to meta-myir with imx/walnascar-6.12.49-2.2.

也就是说，MYIR 不是从零写 layer，而是：

    第 1 步：整体复制 NXP meta-imx
    第 2 步：把子 layer 改名
    第 3 步：改 setup 脚本和 layer 路径
    第 4 步：删掉不需要的 NXP machine，增加 MYIR machine
    第 5 步：复制 imx-image-core，改成 MYIR 镜像
    第 6 步：增加 MYIR 私有 recipe
    第 7 步：做系统集成（看门狗、NTP、触摸屏、自动挂载、logo）
    第 8 步：加安全启动
    第 9 步：加 SWUpdate / A-B OTA
    第 10 步：把 U-Boot/Kernel 源切到 MYIR 仓库

可以用下面的命令看完整历史：

    cd ~/project/imx/sources
    git -C meta-myir log --reverse --oneline

    git -C meta-myir log --reverse --format='COMMIT %h %s' --name-status

主要提交和目的：

    b7ebc3e3bb  INIT：整体复制官方 meta-imx
    6061194346  FEAT：增加 myd-lmx9x machine
    dc3062a4d9  FEAT：增加 myd-lmx9x-11x11 machine
    0ab6860308  FEAT：增加 myir-image-core
    ae1f7cba65  FIX：移除 connman
    d6ded9302e  FEAT：增加 libubootenv，支持 fw_setenv/fw_printenv
    517ccece96  FEAT：psplash 换成 MYIR logo
    46baff4da5  FEAT：时区改为 Asia/Shanghai
    55da5976e3  FEAT：myir-image-core 改名为 myir-image-emmc
    90cc72ff5f  FEAT：触摸屏创建 /dev/input/touchscreen0
    0f2bc6d5ff  FEAT：看门狗参数
    a63ff6e580  FEAT：增加 tslib、iperf3、alsa、serialcheck、libdrm-tests、sqlite3
    2829900627  FEAT：增加 ppp 和 ppp-quectel
    1371ccb530  FEAT：设置网络 metric
    0a2252ecef  FEAT：增加 ifup_wifi_sta / ifup_wifi_ap
    7c900e172e  FEAT：增加开机启动服务
    2950ed887a  FEAT：增加 NTP 服务
    03837e82a1  FEAT：增加 ppp 相关配置
    9eac16b3ab  FEAT：增加 myir-test-function
    3205e85461  FEAT：增加 myir-image-burn
    eb10420cd5  FEAT：增加 HDMI DTB
    1bd36c6e44  FIX：psplash 背景改黑
    59cdc86de3  FIX：burn 镜像增加 mmc-utils，双分区改为 A/B 四分区
    8c22911f8a  FEAT：myir-image-emmc 增加 SWUpdate
    db3cb7b1c5  FEAT：SWU 包签名校验
    ee83d9bbfe  FEAT：增加 secure-boot distro feature 和 ext4
    e115137304  FIX：UBOOT_SIGN_ENABLE 控制编译依赖
    b7de25d6c5  FEAT：增加 myir_lvgl demo
    39457ea7f7  FEAT：增加 myir-tools
    de0d81c955  FIX：默认关闭 secure-boot
    33dd334c27  FEAT：更新 kernel 和 uboot 的 SRC_URI
    b099f9ef62  FIX：修复 srktools 编译错误
    f0b711ad11  FIX：增加 SIGALG_RAWRSA 和 DOWNLOAD_SSL
    6306e66387  FEAT：增加 board-info，检查 fw_env.config
    e7c63ecf70  FEAT：根据 bootslot 控制 eMMC 分区自动挂载
    7ae0dfb139  FIX：使用 MYIR 公钥，支持 HTTP OTA
    78ba402379  FEAT：更新 kernel commit，支持 DM crypto
    922e0f02a3  FIX：修正公钥、私钥、配置文件的替换方式

从这些提交可以看出，MYIR 的改造不是一次性大改，而是按“先能启动、再能烧录、
再能联网、再加 OTA、再加安全启动”的顺序逐步叠加。

注意：上面只是提交标题的中文摘要，个别标题与实际内容略有出入（例如
59cdc86de3 没有把 KERNEL_DTB_SIZE 改成 200，那是 ee83d9bbfe 做的；
b099f9ef62 修的是旧版 cst recipe 的 openssl 依赖，最终 922e 重写后
已不需要）。完整的逐提交文件清单、关键 hunk、对应关系和坑点见第 14、15 章。

### 3.2 改动分类总览


把 MYIR 的全部改动按“性质”归类，比按提交时间看更容易抓住重点。

A. 机械复制/改名（不是功能改动）

    - 707 个文件从 meta-imx 原样复制到 meta-myir；
    - 5 个子层目录改名：meta-imx-* -> meta-myir-*；
    - README.md、SCR-6.12.49-2.2.0.txt、imx-seco patch 注释、
      imx-gpu-viv overrides 注释：meta-imx -> meta-myir 文本替换；
    - cockpit README/conf/layer.conf、v2x README/conf/layer.conf：
      路径示例、collection（cockpit -> meta-myir-cockpit）、BBMASK 路径；
    - tools/imx-setup-release.sh -> tools/myir-setup-release.sh
      （4 个路径/层名 hunk；后续 8c22911f8a 的 8 行 SWUpdate 追加
      属于功能补充，不算改名）；
    - tools/setup-utils.sh：注释示例路径。

分类结论：这一部分对功能无影响，分析时不应算作 MYIR 的产品化改造。

B. 板级适配（把 NXP EVK 配置改成 MYIR i.MX93 板）

    - 新增/裁剪 machine 文件：
        conf/machine/include/myir-lmx9x-evk.inc（参照 meta-freescale 的
            imx93-evk.inc）；
        conf/machine/myd-lmx9x-11x11.conf（参照 meta-freescale 的
            imx93-11x11-lpddr4x-evk.conf）；
    - DTB 列表改为 myir/myd-lmx9x-11x11{,-hdmi,-lvds,-rgb}.dtb；
    - IMAGE_BOOT_FILES：加入 3 个 M33 demo，去掉 2 个其他 demo；
    - UBOOT_CONFIG[sd_1g]/[sd_2g] 和 IMXBOOT_TARGETS 条件裁剪；
    - linux-imx_6.12.bb 的 IMX_KERNEL_CONFIG_AARCH32/AARCH64 改为 ?=；
    - U-Boot/Kernel SRC_URI 切换到 MYIR 仓库，固定最终 SRCREV
      （U-Boot fa63cd5b...，Kernel 6d0e8cd9...）；
    - DEFAULT_TIMEZONE=Asia/Shanghai、IMAGE_FSTYPES 追加 ext4；
    - secure-boot 相关 machine 变量（UBOOT_SIGN_ENABLE、
      KERNEL_CONTAINER_TARGETS、SECURE_BOOT_FILES）和默认关闭的
      DISTRO_FEATURES 注释；
    - 删除 63 个官方其他板 machine（属于仓库精简，不是板级功能）。

C. 产品化功能（MYIR 自己的镜像、用户态、OTA、安全启动）

    - 镜像：myir-image-emmc、myir-image-burn、myir-fac-burn（单/双分区
      烧录脚本、service、factory 打包）；
    - 私有用户态 recipe：auto-wifi、ppp-quectel、autorun-script、
      myir-test-function、myir-tools、myir-lvgl、board-info、uboot-env；
    - 系统集成：systemd（看门狗、触摸屏 symlink、NTP）、
      udev-extraconf/mount.sh（按 bootslot 过滤分区）、
      psplash（MYIR logo + 黑底 patch）、busybox simple.script
      （udhcpc metric 10/20/30）、packagegroup 移除 connman、
      libubootenv 默认 env 文件 patch；
    - 安全启动：imx-boot 签名流程、u-boot-imx_%.bbappend + ahab.cfg、
      cst-signing-tools（最终本地 files 部署）、optee-examples 4.8.0；
    - SWUpdate/OTA：swupdate_%.bbappend/defconfig/swupdate.cfg/
      swu_public.pem、board-info 的 myir-swupdate.sh 和 service、
      A/B 分区脚本与 mount.sh 配合；
    - setup 脚本末尾追加 8 行，把 meta-swupdate-imx/meta-swupdate 加入
      BBLAYERS；
    - 镜像里的大量调试/测试包（tslib、iperf3、alsa-utils 等）和测试脚本。

D. 开发期临时写法/误提交/噪音

    - 6061194346 把 U-Boot/Kernel SRCREV 改为 ${AUTOREV}；
    - dc3062a4d9 临时把 Linux 源改成 bgithub.xyz 镜像；
    - ee83d9bbfe 在仓库根目录误提交的
      0001-FEAT-add-DISTRO_FEATURES-for-secure-boot-and-add-ext.patch
      （后来 b7de25d6c5 删除）；
    - 多处文件 100644 -> 100755 的模式变化；
    - b099f9ef62 对首版 cst recipe 的 openssl-native 依赖
      （最终 922 重写后已不再需要）；
    - 中间被重写的实现：myir-image-core 改名 emmc、3 分区 dual 脚本
      改 4 分区、KERNEL_DTB_SIZE 100->200、首版 cst（git 拉代码+生成
      密钥）-> 最终本地 files、首版 myir-swupdate.sh（直接 fw_setenv 和
      运行 swupdate）-> 最终写 conf.d；
    - 63 个官方 machine 删除（仓库精简，不是产品功能）。

分类时的一个简化判断表：

    看到 INIT 的 707 文件、README/SCR/注释/setup 改名  -> A 机械改名
    看到 machine/include、DTB、UBOOT_CONFIG、SRC_URI/SRCREV -> B 板级适配
    看到新镜像/新 recipe/系统集成/SWUpdate/cst/board-info -> C 产品化
    看到 AUTOREV/bgithub/根目录 patch/mode 755/被重写的中间版 -> D 噪音或中间态

提醒：一个提交可能同时跨多类（例如 ee83d9bbfe 同时包含 secure-boot
产品化功能、烧录分区大小调整、误提交根目录 patch），要按具体文件/hunk
分类，而不是只看 commit 标题。


## 四、第 1 步：复制官方 meta-imx 并改名


### 4.1 复制的基线、提交和时间


这一章先回答三个最基本的问题：

    1. MYIR 到底是基于哪个官方版本复制的？
    2. 复制了哪些文件、多少个文件、文件类型是什么？
    3. 复制后第一版（INIT）和官方相比，究竟改了哪些内容？

官方基线是 NXP 的 meta-imx 仓库：

    仓库：https://github.com/nxp-imx/meta-imx
    tag：rel_imx_6.12.49_2.2.0
    commit：1cfbbb8f9ce1d6071775ea6083b79d98597c8206
    上游分支名：walnascar-6.12.49-2.2.0
    manifest 中的写法：
        <project name="meta-imx" remote="imx" path="sources/meta-imx"
                 revision="refs/tags/rel_imx_6.12.49_2.2.0"
                 upstream="walnascar-6.12.49-2.2.0" />

MYIR 仓库的关键提交：

    仓库：~/project/imx/sources/meta-myir
    INIT commit：b7ebc3e3bb8f78100ff56a91c22bfbc9b1b7d6ab
    INIT 提交时间：2026-03-06 02:21:04 +0000
    INIT 提交者：duxy <568988005@qq.com>
    INIT 提交说明：
        INIT:copy meta-imx to meta-myir with imx/walnascar-6.12.49-2.2.
    INIT 没有父提交，是 meta-myir 仓库的根提交（root commit）
    HEAD：922e0f02a31ea47dc81743ee6e25f87294d26677
    HEAD 提交时间：2026-04-30 14:20:59 +0800
    INIT 之后到 HEAD 的提交数：37 个
    连同 INIT，总历史：38 个提交

这里有一个必须牢牢记住的事实：

    meta-myir 的 git 历史不是从官方 meta-imx 历史克隆下来的，
    INIT 是一个全新的根提交，没有保留 NXP 的提交历史。

因此不能这样同步官方更新：

    git -C meta-myir merge <新版本官方 meta-imx>

也不能简单地：

    git -C meta-myir cherry-pick <NXP 的提交>

因为两边没有共同祖先。MYIR 实际采用的是“整仓复制 + 重新初始化历史 +
在副本上继续提交”的方式。正因如此，MYIR 无法直接 merge/cherry-pick
NXP 更新，只能重新提取 vendor delta。要把有效改动同步到官方 -learn
分支的具体操作见配套 B 文档。

### 4.2 复制了哪些目录、多少个文件


先看官方 tag 和 MYIR INIT 的共同点：

    官方 tag 文件数（git ls-tree -r）：707
    MYIR INIT 文件数（git ls-tree -r）：707
    文件总数完全一致，没有新增或删除文件

INIT 顶层条目共有 11 个：

    文件（直接位于仓库根目录，4 个）：
        LICENSE.txt
        README.md
        SBOM-NXP.spdx.json
        SCR-6.12.49-2.2.0.txt

    目录（7 个）：
        .sourcegraph/
        meta-myir-bsp/
        meta-myir-cockpit/
        meta-myir-ml/
        meta-myir-sdk/
        meta-myir-v2x/
        tools/

注意：如果把“.sourcegraph/ignore”这个非 layer 文件也算进来，非 layer
文件路径共 5 个：

    LICENSE.txt
    README.md
    SBOM-NXP.spdx.json
    SCR-6.12.49-2.2.0.txt
    .sourcegraph/ignore

不要把它写成“根目录散文件 8 个”。8 是某些统计脚本按顶层目录/条目混算
出来的数，不是文件路径数。准确说法是：

    顶层条目 11 个 = 4 个根文件 + 7 个目录
    非 layer 文件 5 个 = 4 个根文件 + .sourcegraph/ignore

按 layer / 子目录统计 INIT 的 707 个文件：

    meta-myir-bsp                         413
      classes                               8
      conf                                 74
      dynamic-layers                       34
      recipes-bsp                          42
      recipes-connectivity                 17
      recipes-core                         22
      recipes-devtools                     32
      recipes-extended                      8
      recipes-fsl                           9
      recipes-gnome                         1
      recipes-graphics                     84
      recipes-kernel                       16
      recipes-multimedia                   38
      recipes-security                      6
      recipes-support                      21
      recipes-utils                         1

    meta-myir-sdk                         227
      classes                               1
      conf                                  6
      dynamic-layers                      127
      recipes-bsp                          23
      recipes-connectivity                  8
      recipes-core                          8
      recipes-extended                      5
      recipes-fsl                          25
      recipes-graphics                     11
      recipes-sato                           1
      recipes-security                      12

    meta-myir-ml                           40
    meta-myir-v2x                          11
    meta-myir-cockpit                       8
    tools                                   3

    非 layer 文件                            5
      .sourcegraph/ignore
      LICENSE.txt
      README.md
      SBOM-NXP.spdx.json
      SCR-6.12.49-2.2.0.txt

    合计：413 + 227 + 40 + 11 + 8 + 3 + 5 = 707

再核对 git 文件模式：

    100644  普通文件             697 个
    100755  可执行文件             8 个
    120000  symbolic link          2 个

8 个 100755 文件：

    meta-myir-bsp/recipes-connectivity/bluez5/files/0007-MLK-23858-profiles-audio-increased-the-MTU-size-to-M.patch
    meta-myir-bsp/recipes-core/sysvinit/sysvinit-inittab/imxgpu2d/rc_mxc.S
    meta-myir-bsp/recipes-graphics/wayland/weston-init/weston-start
    meta-myir-bsp/recipes-multimedia/gstreamer/gstreamer1.0/run-ptest
    meta-myir-sdk/dynamic-layers/openembedded-layer/recipes-multimedia/dvb-apps/dvb-apps/0001-test_dvr_play-changed-to-output-TS.patch
    meta-myir-sdk/recipes-extended/procps/procps/sysctl.conf
    meta-myir-sdk/recipes-fsl/fsl-rc-local/files/rc.local.etc
    tools/myir-setup-release.sh

2 个 symlink：

    meta-myir-bsp/recipes-core/psplash/files/mx7-generic-bsp
        -> mx6-generic-bsp

    meta-myir-sdk/dynamic-layers/qt6-layer/recipes-fsl/images/fsl-image-qt6-validation-imx.bb
        -> imx-image-full.bb

小提示：官方有、MYIR 也有的 707 个文件，模式和 blob 类型完全一致。
后面出现的“100644 变成 100755”都是后续提交带进来的噪音，不是 INIT
造成的，属于无功能意义的模式变化。

### 4.3 子目录和 layer collection 的改名


MYIR 把 5 个子 layer 目录改成了自己的名字：

    meta-imx-bsp      -> meta-myir-bsp
    meta-imx-cockpit  -> meta-myir-cockpit
    meta-imx-ml       -> meta-myir-ml
    meta-imx-sdk      -> meta-myir-sdk
    meta-imx-v2x      -> meta-myir-v2x

layer 的 collection 名和优先级：

    meta-myir-bsp/conf/layer.conf
        BBFILE_COLLECTIONS += "fsl-bsp-release"
        BBFILE_PRIORITY_fsl-bsp-release = "8"

    meta-myir-sdk/conf/layer.conf
        BBFILE_COLLECTIONS += "fsl-sdk-release"
        BBFILE_PRIORITY_fsl-sdk-release = "8"

    meta-myir-ml/conf/layer.conf
        BBFILE_COLLECTIONS += "imx-machine-learning"
        BBFILE_PRIORITY_imx-machine-learning = "9"

    meta-myir-v2x/conf/layer.conf
        BBFILE_COLLECTIONS += "v2x-imx"
        BBFILE_PRIORITY_v2x-imx = "9"

    meta-myir-cockpit/conf/layer.conf
        BBFILE_COLLECTIONS += "meta-myir-cockpit"
        BBFILE_PRIORITY_meta-myir-cockpit = "8"

为什么 bsp/sdk/ml/v2x 保留 NXP 的 collection 名？

因为 BBFILE_COLLECTIONS 是 Yocto 的全局 layer 标识，recipe、bbappend、
BBFILES_DYNAMIC、LAYERDEPENDS 都可能引用它。保留原名可以让 MYIR 的
recipe 逻辑尽量和 NXP 原版一致，迁移时不用改一堆变量。

为什么 cockpit 改成 meta-myir-cockpit？

因为 cockpit 没有挂进当前 BBLAYERS，改名不会影响构建；同时可以避免
和官方 meta-imx-cockpit 同名。

对应关系总结：

    官方 meta-imx-bsp 的 collection = fsl-bsp-release
    MYIR meta-myir-bsp 的 collection = fsl-bsp-release（同名！）

这意味着：

    meta-imx-bsp 和 meta-myir-bsp 绝不能同时加入 BBLAYERS。
    同时加入会出现 collection 重名，bitbake 直接报错或行为不可预测。

分析/构建时的约束：不要在同一个 BBLAYERS 里同时保留
meta-myir-bsp 和官方 meta-imx-bsp（无论是 sources 还是 hub 中的版本）。
两套 BSP 的 collection 同名，只能选一套。

### 4.4 INIT 相对官方 tag 的 10 个内容差异


把官方路径按如下规则映射到 MYIR 路径后：

    meta-imx-*          -> meta-myir-*
    tools/imx-setup-release.sh
                        -> tools/myir-setup-release.sh

再比较每一个 blob 的 SHA，结论是：

    707 个文件里只有 10 个 blob 内容不同；
    没有新增文件，没有删除文件，没有模式变化。

这 10 个文件是：

    1. README.md
    2. SCR-6.12.49-2.2.0.txt
    3. meta-myir-bsp/recipes-bsp/imx-seco/imx-seco-libs/
       0001-add-v2x_test-to-the-installed-binaries.patch
    4. meta-myir-bsp/recipes-graphics/imx-gpu-viv/
       imx-gpu-viv-6-overrides.inc
    5. meta-myir-cockpit/README
    6. meta-myir-cockpit/conf/layer.conf
    7. meta-myir-v2x/README
    8. meta-myir-v2x/conf/layer.conf
    9. tools/myir-setup-release.sh
   10. tools/setup-utils.sh

另外还有一个“文件名差异”：

    tools/imx-setup-release.sh -> tools/myir-setup-release.sh

注意不要把它和第 9 项混在一起说。严格地说：

    文件名变化：1 个（setup 脚本改名）
    内容变化：10 个（包括改名后的 setup 脚本）
    文件总数：两边都是 707

下面逐个文件说明 INIT 到底改了什么。

#### 4.4.1 README.md


只改了仓库名和 layer 名，把 NXP 的说明替换成 MYIR 的目录名：

    -https://github.com/nxp-imx/meta-imx
    +https://github.com/nxp-imx/meta-myir

    -| meta-imx-bsp     | BSP                   |
    -| meta-imx-cockpit | eCockpit              |
    -| meta-imx-ml      | Machine Learning      |
    -| meta-imx-sdk     | Distro                |
    -| meta-imx-v2x     | Vehicle-to-Everything |
    +| meta-myir-bsp     | BSP                   |
    +| meta-myir-cockpit | eCockpit              |
    +| meta-myir-ml      | Machine Learning      |
    +| meta-myir-sdk     | Distro                |
    +| meta-myir-v2x     | Vehicle-to-Everything |

没有任何功能影响。注意 URL 只是机械替换，MYIR 的实际仓库在
github.com/MYiR-Dev/meta-myir-imx，并不是 nxp-imx/meta-myir；
这也说明 INIT 只是做了文本替换，没有做文档校对。

#### 4.4.2 SCR-6.12.49-2.2.0.txt


Software Content Register 里有 3 处 Patch Location 前缀改名：

    meta-imx-bsp/recipes-core/systemd/systemd
    -> meta-myir-bsp/recipes-core/systemd/systemd

    meta-imx-bsp/recipes-multimedia/pulseaudio/pulseaudio
    -> meta-myir-bsp/recipes-multimedia/pulseaudio/pulseaudio

    meta-imx-sdk/recipes-graphics/vulkan/
    -> meta-myir-sdk/recipes-graphics/vulkan/

只是溯源文档的路径前缀变化，不影响编译。

#### 4.4.3 imx-seco 的 v2x patch 注释


文件：

    meta-myir-bsp/recipes-bsp/imx-seco/imx-seco-libs/
    0001-add-v2x_test-to-the-installed-binaries.patch

只改 patch 头部注释：

    -[regenerate the patch to be applied after meta-imx patches]
    +[regenerate the patch to be applied after meta-myir patches]

patch 的实际代码内容完全没变。

#### 4.4.4 imx-gpu-viv 的 overrides include


文件：

    meta-myir-bsp/recipes-graphics/imx-gpu-viv/
    imx-gpu-viv-6-overrides.inc

只改注释标题：

    -### Section 2: Changes to be kept in meta-imx ###
    +### Section 2: Changes to be kept in meta-myir ###

#### 4.4.5 meta-myir-cockpit/README


改了两行：

    -- Hook in the meta-imx-cockpit layer
    -$ hook_in_layer meta-imx/meta-imx-cockpit
    +- Hook in the meta-myir-cockpit layer
    +$ hook_in_layer meta-myir/meta-myir-cockpit

#### 4.4.6 meta-myir-cockpit/conf/layer.conf


把 cockpit 的 collection、pattern、priority 变量后缀和兼容系列
全部从 meta-imx-cockpit 改成 meta-myir-cockpit：

    -BBFILE_COLLECTIONS += "meta-imx-cockpit"
    -BBFILE_PATTERN_meta-imx-cockpit := "^${LAYERDIR}/"
    -BBFILE_PRIORITY_meta-imx-cockpit = "8"
    -LAYERSERIES_COMPAT_meta-imx-cockpit = "langdale ... walnascar"
    +BBFILE_COLLECTIONS += "meta-myir-cockpit"
    +BBFILE_PATTERN_meta-myir-cockpit := "^${LAYERDIR}/"
    +BBFILE_PRIORITY_meta-myir-cockpit = "8"
    +LAYERSERIES_COMPAT_meta-myir-cockpit = "langdale ... walnascar"

这是真正的 collection 改名，不是纯注释。

#### 4.4.7 meta-myir-v2x/README


替换了层路径和层名：

    -BBLAYERS += "${BSPDIR}/sources/meta-imx/meta-imx-v2x"
    +BBLAYERS += "${BSPDIR}/sources/meta-myir/meta-myir-v2x"

    -BBMASK:remove = "meta-imx-v2x/recipes-kernel/"
    +BBMASK:remove = "meta-myir-v2x/recipes-kernel/"

以及文档中把 meta-imx-bsp / meta-imx-sdk 替换成 meta-myir-bsp /
meta-myir-sdk。

#### 4.4.8 meta-myir-v2x/conf/layer.conf


只改了一行 BBMASK：

    -BBMASK += "meta-imx-v2x/recipes-kernel/"
    +BBMASK += "meta-myir-v2x/recipes-kernel/"

注意：BBMASK 是按路径字符串匹配的，目录改名后这一行必须同步改，
否则 mask 会失效。这是“改名不仅是改路径，还要同步所有引用旧目录名
的变量”的典型例子。

#### 4.4.9 tools/myir-setup-release.sh


这是唯一改了文件名的文件。内容修改见 4.5 节。核心只有：

    - 4 处 meta-imx 路径 -> meta-myir 路径
    - 4 个 hook_in_layer 的层名
    - FSL_EULA_FILE、META_FSL_BSP_RELEASE 等变量

INIT 时还没有后面的 SWUpdate layer 追加逻辑。

#### 4.4.10 tools/setup-utils.sh


只改注释中的示例路径：

    -#   hook_in_layer meta-imx/meta-imx-bsp
    +#   hook_in_layer meta-myir/meta-myir-bsp

函数实现完全未改。

#### 4.4.11 SBOM-NXP.spdx.json 和 LICENSE.txt


    SBOM-NXP.spdx.json：INIT 时完全没改（和官方 blob 相同）
    LICENSE.txt：INIT 时完全没改（和官方 blob 相同）

这一点在旧版附录 A.4/A.5 里写得不够清楚，容易让人误以为 SBOM 也改名了。
准确结论是：

    LICENSE.txt 原样保留；
    SBOM-NXP.spdx.json 原样保留；
    README.md、SCR 等只做文本前缀改名。

### 4.5 myir-setup-release.sh 的 INIT 逐 hunk 差异


官方文件：

    meta-imx/tools/imx-setup-release.sh

MYIR 文件：

    meta-myir/tools/myir-setup-release.sh

INIT 时相对官方有 4 个 hunk（全部是路径/层名替换）：

hunk 1：加载 setup-utils.sh 的路径

    -. sources/meta-imx/tools/setup-utils.sh
    +. sources/meta-myir/tools/setup-utils.sh

hunk 2：帮助信息里列出的 machine 目录和 distro 目录

    -sources/meta-imx/meta-imx-bsp/conf/machine/*.conf
    +sources/meta-myir/meta-myir-bsp/conf/machine/*.conf

    -sources/meta-imx/meta-imx-sdk/conf/distro/fsl-*.conf
    +sources/meta-myir/meta-myir-sdk/conf/distro/fsl-*.conf

小坑：这里列出的 “Supported machines” 用 egrep 过滤：

    egrep "/(imx6|imx7|imx8|imx9).*conf$"

而 MYIR 的 machine 名是 `myd-lmx9x-11x11.conf`，不以 imx 开头，
所以即使脚本执行成功，帮助信息也不会列出 MYIR 的板子。这是只影响
提示信息的瑕疵，不影响 `MACHINE=myd-lmx9x-11x11` 的解析。

hunk 3：EULA 文件路径

    -FSL_EULA_FILE=$CWD/sources/meta-imx/LICENSE.txt
    +FSL_EULA_FILE=$CWD/sources/meta-myir/LICENSE.txt

hunk 4：META_FSL_BSP_RELEASE 和 4 个 hook_in_layer

    -META_FSL_BSP_RELEASE="${CWD}/sources/meta-imx/meta-imx-bsp"
    +META_FSL_BSP_RELEASE="${CWD}/sources/meta-myir/meta-myir-bsp"

    -hook_in_layer meta-imx/meta-imx-bsp
    -hook_in_layer meta-imx/meta-imx-sdk
    -hook_in_layer meta-imx/meta-imx-ml
    -hook_in_layer meta-imx/meta-imx-v2x
    +hook_in_layer meta-myir/meta-myir-bsp
    +hook_in_layer meta-myir/meta-myir-sdk
    +hook_in_layer meta-myir/meta-myir-ml
    +hook_in_layer meta-myir/meta-myir-v2x

后续提交 8c22911f8a 又在脚本末尾追加了 8 行，用于在目录存在时把
meta-swupdate-imx 和 meta-swupdate 加入 BBLAYERS。当前工作区的
myir-setup-release.sh 相对官方因此是：

    INIT 的 4 个 hunk（改名）
    + 8c22911f8a 的 1 个 hunk（8 行 SWUpdate layer）

8 行内容为：

    if [ -d ../sources/meta-swupdate-imx ]; then
        echo -e "\n## Swupdate layers" >> $BUILD_DIR/conf/bblayers.conf
        echo "BBLAYERS += \"\${BSPDIR}/sources/meta-swupdate-imx\"" >> $BUILD_DIR/conf/bblayers.conf
    fi
    if [ -d ../sources/meta-swupdate ]; then
        echo -e "\n## Swupdate layers" >> $BUILD_DIR/conf/bblayers.conf
        echo "BBLAYERS += \"\${BSPDIR}/sources/meta-swupdate\"" >> $BUILD_DIR/conf/bblayers.conf
    fi

差异分析结论：

    - INIT 的 4 个 hunk 全部是路径/层名/变量前缀替换，属于机械改名；
    - 8c22911f8a 追加的 8 行才是 setup 脚本的功能性变化：条件把
      meta-swupdate-imx 和 meta-swupdate 加入 BBLAYERS；
    - 其余 README/SCR/SBOM 等改名不影响构建逻辑。

### 4.6 layer.conf 里必须理解的关键变量


以 meta-myir-bsp/conf/layer.conf 为例，INIT 时内容与官方完全相同，
但这些变量值得逐项理解：

    BBPATH .= ":${LAYERDIR}"
        把当前 layer 加入 BBPATH，使 conf/ 下的 machine.conf、
        layer.conf 等可以被找到。

    BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
                ${LAYERDIR}/recipes-*/*/*.bbappend"
        注意通配符是 recipes-*，所以 MYIR 新建的 recipes-myir/ 会被
        自动扫描；同理 recipes-core、recipes-bsp、recipes-myir 等目录
        都必须严格符合 recipes-*/*/*.bb 的两级结构。

    BBFILE_COLLECTIONS += "fsl-bsp-release"
    BBFILE_PATTERN_fsl-bsp-release := "^${LAYERDIR}/"
    BBFILE_PRIORITY_fsl-bsp-release = "8"
        collection 唯一标识、匹配本层路径的正则、层优先级。

    LAYERSERIES_COMPAT_fsl-bsp-release = "mickledore nanbield scarthgap styhead walnascar"
    LAYERDEPENDS_fsl-bsp-release = "freescale-layer"
        声明兼容的 Yocto 系列和依赖的 collection。

    MIRRORS += ...
    HOSTTOOLS_NONFATAL:append = " xxd cert-to-efi-sig-list"
        下载镜像、允许的 host 工具。

    FSL_EULA_FILE_MD5SUM_LA_OPT_NXP_SOFTWARE_LICENSE_V60/V62/V63
    FSL_EULA_FILE_MD5SUMS:append
    FSL_EULA_FILE = "${LAYERDIR}/../LICENSE.txt"
    FSL_EULA_FILE_MD5SUM = "..."
        NXP 二进制 EULA 的校验和与文件位置。MYIR 把 LICENSE.txt
        放在仓库根，因此是 `${LAYERDIR}/../LICENSE.txt`。

    HOSTTOOLS_NONFATAL、MACHINE_USES_VIVANTE_KERNEL_DRIVER_MODULE、
    SRC_URI:remove:pn-cryptodev-module、IMX_USE_LINUX_FIRMWARE_SDMA、
    UBOOT_MAKE_TARGET / UBOOT_SUFFIX 的 mx6/mx7/mx8 覆盖、
    MACHINE_FIRMWARE、MACHINE_EXTRA_RRECOMMENDS、
    MACHINE_GSTREAMER_1_0_PLUGIN、OPTEE_BOOT_IMAGE、
    IMAGE_INSTALL:append、MACHINE_FEATURES_IMX_REMOVALS、
    IMXBOOT_TARGETS:append、BBFILES_DYNAMIC 等
        这些是 NXP 保留的全局默认值和动态 layer 机制，INIT 时没有改。
        不要因为“只是复制改名”就忽略它们；layer.conf 实际上参与
        很多 recipe 的默认变量计算。

特别说明 BBFILES_DYNAMIC：

    BBFILES_DYNAMIC 的键是 collection 名（例如 meta-arm、
    openembedded-layer 等），值是对应动态目录里的 recipe 匹配规则。
    只有真正把对应 collection 加入 BBLAYERS 时，dynamic-layers 下的
    recipe 才会被解析。MYIR 新增的 optee-examples_4.8.0.bb 放在
    meta-myir-bsp/dynamic-layers/meta-arm/...，就是依赖 meta-arm
    collection 存在时才会加载。

### 4.7 文件名差异和符号链接


INIT 时除 setup 脚本改名外，没有其他路径差异。两个 symlink 是
官方仓库本来就有的：

    meta-myir-bsp/recipes-core/psplash/files/mx7-generic-bsp
        -> mx6-generic-bsp

    meta-myir-sdk/dynamic-layers/qt6-layer/recipes-fsl/images/
        fsl-image-qt6-validation-imx.bb
        -> imx-image-full.bb

前者让 mx7 复用 mx6 的 psplash 配置目录，后者让 qt6 校验镜像复用
imx-image-full。复制仓库时如果不用 `cp -a` 或 git，容易把 symlink
展开成普通文件，导致 recipe 行为变化。分析/同步时可用
`git ls-files -s` 确认这两个条目仍是 120000。

### 4.8 “两套口径”必须分开：INIT 对 tag，和 INIT..HEAD


旧版文档在这里容易混淆，所以这里明确分成三套口径：

口径一：INIT 相对官方 tag（复制后第一版做了什么）

    文件数：707 vs 707，无增删
    内容不同的文件：10 个
    文件名差异：1 个（tools/imx-setup-release.sh 改名）
    绝大多数差异是文本前缀替换、注释替换、collection 改名；
    没有 machine 删除，没有镜像新增，没有 recipe 新增。

口径二：INIT..HEAD（MYIR 在副本上后续做了哪些提交）

    git diff --find-renames b7ebc3e3bb HEAD --stat：
        140 files changed, 6650 insertions(+), 1940 deletions(-)
    状态统计：
        A = 70（新增）
        D = 63（删除）
        M = 7（修改）
    按层统计：
        meta-myir-bsp：68 A、63 D、6 M
        meta-myir-sdk：2 A
        tools：1 M
    7 个修改文件：
        meta-myir-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb
        meta-myir-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
        meta-myir-bsp/recipes-core/psplash/psplash_git.bbappend
        meta-myir-bsp/recipes-core/systemd/systemd_%.bbappend
        meta-myir-bsp/recipes-core/udev/udev-extraconf_%.bbappend
        meta-myir-bsp/recipes-kernel/linux/linux-imx_6.12.bb
        tools/myir-setup-release.sh

    63 个删除全部是 commit 6061194346 删掉的官方 machine conf；
    70 个新增则是各功能提交逐步增加的 machine、recipes-myir、
    两个 image、cst/swupdate/board-info 等文件；
    7 个修改是真正的“改官方已有文件”。

口径三：官方 tag -> MYIR HEAD（净结果）

    既包含 INIT 的 10 个前缀/改名差异，也包含后续 140 个文件差异。
    如果要研究 MYIR 的真实 vendor delta，应该以“INIT..HEAD 的 140 个
    文件 + INIT 的 10 个差异”来理解，而不是把 INIT 的 707 个复制文件
    全部当成 MYIR 的改造。

这就是旧版附录 A.2 的毛病：它把“INIT 相对 tag 的内容差异”和
“INIT..HEAD 的修改文件”混在同一张表里，导致看起来像“MYIR 只改了
8 个文件”。实际是：

    INIT 时改了 10 个 blob（其中 setup 脚本还改了名）；
    之后 37 个提交又动了 140 个文件路径（A70/D63/M7）。

### 4.9 对照官方 meta-freescale 的边界


meta-myir 只 fork 了 meta-imx，没有 fork meta-freescale。因此 MYIR
的 machine include 是在 meta-myir-bsp/conf/machine/include/ 下新建的，
而官方通用 machine include 仍在 meta-freescale：

    meta-freescale/conf/machine/include/imx-base.inc
    meta-freescale/conf/machine/include/imx93-evk.inc
    meta-freescale/conf/machine/include/arm/armv8-2a/tune-cortexa55.inc

对应地，官方 i.MX93 EVK 的板级 machine conf 在：

    meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf

而 meta-imx-bsp 只额外放了一个 consolidated machine：

    meta-imx/meta-imx-bsp/conf/machine/imx93evk.conf

分析结论：

    1) MYIR 参照了官方 meta-freescale 的 imx93-evk.inc 和
       imx93-11x11-lpddr4x-evk.conf，裁剪出：
           meta-myir-bsp/conf/machine/include/myir-lmx9x-evk.inc
           meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf
    2) 因为 meta-myir 只复制并改名了 meta-imx，没有自己的 meta-freescale
       副本，所以 MYIR 把这两个新文件放在 meta-myir-bsp 下，而不是修改
       官方 meta-freescale。
    3) 官方 meta-freescale 的 imx-base.inc、imx93-evk.inc、
       imx93-11x11-lpddr4x-evk.conf、tune-cortexa55.inc 等均未被 MYIR
       修改。
    4) 分析 MYIR machine 差异时，应该同时对照 meta-freescale 的
       imx93-evk.inc / imx93-11x11-lpddr4x-evk.conf，不能只看
       meta-myir-bsp；否则会误把官方 imx93 公共配置当成 MYIR 新增。
    5) 官方 meta-freescale 的 libubootenv_%.bbappend 等已有配置仍会与
       meta-myir-bsp 新增的 bbappend 叠加生效。

在官方 -learn 分支上具体把 machine/include 放在哪个目录，属于配套 B
文档的操作内容；从分析角度，只需记住这两个文件的“母本”是 meta-freescale。

### 4.10 第 1 步分析结论：哪些是机械复制改名


INIT 这一步可以概括为：

    1) 707 个文件从 meta-imx 原样复制到 meta-myir，文件数和模式一致；
    2) 5 个子层目录 meta-imx-* -> meta-myir-*，其中只有 cockpit 的
       collection 改成 meta-myir-cockpit；bsp/sdk/ml/v2x 保留 NXP 的
       collection 名；
    3) 10 个 blob 内容不同：
         - README.md：仓库名/layer 名替换；
         - SCR-6.12.49-2.2.0.txt：3 处 Patch Location 前缀；
         - imx-seco v2x patch：注释中的 patches 前缀；
         - imx-gpu-viv overrides：注释中的 meta-myir；
         - cockpit README/layer.conf：路径示例和 collection 改名；
         - v2x README/layer.conf：路径示例和 BBMASK 路径改名；
         - tools/myir-setup-release.sh：路径/层名/EULA 路径改名；
         - tools/setup-utils.sh：注释示例路径。
    4) 唯一文件名差异：tools/imx-setup-release.sh ->
       tools/myir-setup-release.sh；
    5) LICENSE.txt、SBOM-NXP.spdx.json 以及其他 697 个文件原样相同；
    6) 此时没有 machine 删除、没有新 recipe、没有 image。

也就是说：第 1 步全部是“机械复制/改名”，没有产品功能变化。真正的
功能改造从下一章 setup/SWUpdate 和后续 machine、镜像、recipe、系统
集成等提交才开始。

## 五、第 2 步：改造 setup 脚本和 EULA


### 5.1 myir-setup-release.sh 与官方脚本的差异


官方：

    meta-imx/tools/imx-setup-release.sh

MYIR：

    meta-myir/tools/myir-setup-release.sh

两者的 diff 主要是路径替换：

    - . sources/meta-imx/tools/setup-utils.sh
    + . sources/meta-myir/tools/setup-utils.sh

    - FSL_EULA_FILE=$CWD/sources/meta-imx/LICENSE.txt
    + FSL_EULA_FILE=$CWD/sources/meta-myir/LICENSE.txt

    - META_FSL_BSP_RELEASE="${CWD}/sources/meta-imx/meta-imx-bsp"
    + META_FSL_BSP_RELEASE="${CWD}/sources/meta-myir/meta-myir-bsp"

    - hook_in_layer meta-imx/meta-imx-bsp
    - hook_in_layer meta-imx/meta-imx-sdk
    - hook_in_layer meta-imx/meta-imx-ml
    - hook_in_layer meta-imx/meta-imx-v2x
    + hook_in_layer meta-myir/meta-myir-bsp
    + hook_in_layer meta-myir/meta-myir-sdk
    + hook_in_layer meta-myir/meta-myir-ml
    + hook_in_layer meta-myir/meta-myir-v2x

并新增（注意：这 8 行是后续提交 8c22911f8a 加入的，不是 INIT）：

    if [ -d ../sources/meta-swupdate-imx ]; then
        echo "BBLAYERS += \"\${BSPDIR}/sources/meta-swupdate-imx\"" >> conf/bblayers.conf
    fi
    if [ -d ../sources/meta-swupdate ]; then
        echo "BBLAYERS += \"\${BSPDIR}/sources/meta-swupdate\"" >> conf/bblayers.conf
    fi

也就是说，MYIR 在官方 setup 流程上增加了 SWUpdate 两个 layer。

### 5.2 setup-utils.sh 的 hook_in_layer 机制


meta-myir/tools/setup-utils.sh 和官方基本一致，只改了注释中的示例路径。
核心函数是：

    hook_in_layer LAYER-NAME [UPSTREAM-LAYER-NAME]...

它的行为是：

    1. 把 layer 追加到 conf/bblayers.conf；
    2. 如果指定了 upstream layer，就删除 upstream layer 中与当前 layer
       同名的 machine 文件、machine include 文件和 bbclass 文件。

如果不指定 upstream layer，默认使用 meta-freescale：

    upstream_layers="meta-freescale"

所以：

    hook_in_layer meta-myir/meta-myir-bsp

会做两件事：

    - 把 meta-myir/meta-myir-bsp 加入 BBLAYERS
    - 删除 meta-freescale 中与 meta-myir-bsp 同名的 machine 文件、
      machine include 文件和 bbclass 文件（如果有）

脚本会打印警告：

    WARNING: The file ... is replacing the upstream file ...
    Overrides by file replacement are error-prone and discouraged.

分析意义：

    - 这是 NXP 官方 setup 工具本来的机制，不是 MYIR 新发明的；
    - MYIR 只是把脚本中的 meta-imx 路径替换成 meta-myir，hook_in_layer
      的机制本身没有变；
    - 因为它会删除 meta-freescale 中同名的 machine/include/bbclass，
      执行 MYIR setup 后 sources/meta-freescale 可能出现“被删除”的
      git 状态；那是脚本副作用，不是 MYIR 对 meta-freescale 的修改；
    - 后续 8c22911f8a 在 MYIR setup 末尾追加 8 行把 meta-swupdate-imx /
      meta-swupdate 加入 BBLAYERS；这是对官方 setup 脚本的功能性补充，
      前面的 4 个 hunk 都是路径/层名改名。

### 5.3 EULA=1 的作用


base/setup-environment 会检查 local.conf 中是否已有：

    ACCEPT_FSL_EULA = "1"

如果没有，并且环境变量 EULA 非空，就写入：

    ACCEPT_FSL_EULA = "$EULA"

所以 init.sh 中的：

    EULA=1 ... source ./myir-setup-release.sh -b build-lmx9x

会让 local.conf 得到：

    ACCEPT_FSL_EULA = "1"

同时 myir-setup-release.sh 设置：

    FSL_EULA_FILE=$CWD/sources/meta-myir/LICENSE.txt

两者配合，构建系统才会接受 NXP 的二进制 EULA。

### 5.4 local.conf 和 bblayers.conf 会被重置


myir-setup-release.sh 中有：

    if [ ! -e $BUILD_DIR/conf/local.conf.org ]; then
        cp $BUILD_DIR/conf/local.conf $BUILD_DIR/conf/local.conf.org
    else
        cp $BUILD_DIR/conf/local.conf.org $BUILD_DIR/conf/local.conf
    fi

    if [ ! -e $BUILD_DIR/conf/bblayers.conf.org ]; then
        cp $BUILD_DIR/conf/bblayers.conf $BUILD_DIR/conf/bblayers.conf.org
    else
        cp $BUILD_DIR/conf/bblayers.conf.org $BUILD_DIR/conf/bblayers.conf
    fi

这意味着：

    第一次 source 脚本时，会生成 local.conf.org 和 bblayers.conf.org；
    以后再 source 脚本时，会先用 .org 覆盖当前 conf，再追加脚本内容。

所以如果你直接手改：

    build-lmx9x/conf/local.conf
    build-lmx9x/conf/bblayers.conf

再次 source myir-setup-release.sh 时，这些手改可能丢失。

由此产生的两个注意点：

    1. 分析构建差异时，先看 .org 文件和 setup 脚本，确认是不是被重置；
    2. 构建中实际生效的变量应以 `bitbake -e` 输出为准，不能只看
       当前 local.conf / bblayers.conf 的文本。

例如 init.sh 里追加的：

    BB_NUMBER_THREADS = "6"
    PARALLEL_MAKE = "-j 6"

如果只写在 build-lmx9x/conf/local.conf 末尾，下次 source 脚本会被
local.conf.org 覆盖。这是分析构建结果不一致时常见的环境原因。


## 六、第 3 步：machine 配置移植


### 6.1 MYIR machine 的参照对象


MYIR 新增了两个文件：

    meta-myir/meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf
    meta-myir/meta-myir-bsp/conf/machine/include/myir-lmx9x-evk.inc

它们主要参照：

    meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf
    meta-freescale/conf/machine/include/imx93-evk.inc
    meta-freescale/conf/machine/include/imx-base.inc
    meta-freescale/conf/machine/include/arm/armv8-2a/tune-cortexa55.inc

注意：NXP 官方专门板级 machine 在 meta-freescale 中，而 meta-imx-bsp 中
还有一个 consolidated 的 imx93evk.conf。MYIR 参照的是前者。

### 6.2 myd-lmx9x-11x11.conf 的结构


当前内容（节选）：

    require include/myir-lmx9x-evk.inc

    KERNEL_DEVICETREE_BASENAME = "myd-lmx9x-11x11"
    IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"

    KERNEL_DEVICETREE:append:use-nxp-bsp = " \
        myir/${KERNEL_DEVICETREE_BASENAME}.dtb \
        myir/${KERNEL_DEVICETREE_BASENAME}-hdmi.dtb \
        myir/${KERNEL_DEVICETREE_BASENAME}-lvds.dtb \
        myir/${KERNEL_DEVICETREE_BASENAME}-rgb.dtb \
    "

    UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"
    UBOOT_CONFIG ??= "sd_2g"

    UBOOT_CONFIG[sd_1g] = "${KERNEL_DEVICETREE_BASENAME}_1g_defconfig,sdcard"
    UBOOT_CONFIG[sd_2g] = "${KERNEL_DEVICETREE_BASENAME}_2g_defconfig,sdcard"

    DDR_FIRMWARE_NAME = " \
        lpddr4_dmem_1d_v202201.bin \
        lpddr4_dmem_2d_v202201.bin \
        lpddr4_imem_1d_v202201.bin \
        lpddr4_imem_2d_v202201.bin \
    "

    WKS_FILE_DEPENDS:append:imx-nxp-bsp = " imx-m33-demos"

    IMAGE_BOOT_FILES:append:imx-nxp-bsp = " \
        mcore-demos/imx93-11x11-evk_m33_TCM_rpmsg_lite_pingpong_rtos_linux_remote.bin \
        mcore-demos/imx93-11x11-evk_m33_TCM_rpmsg_lite_str_echo_rtos.bin \
        mcore-demos/imx93-11x11-evk_m33_TCM_sai_low_power_audio.bin \
    "

    DEFAULT_TIMEZONE = "Asia/Shanghai"

    IMAGE_FSTYPES:append = " ext4"

    #DISTRO_FEATURES:append = " secure-boot"

    UBOOT_SIGN_ENABLE = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '1', '0', d)}"
    KERNEL_CONTAINER_TARGETS = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '1', '0', d)}"

    SECURE_BOOT_FILES = " \
        os_cntr_signed.bin \
        os_cntr_signed_lvds.bin \
        os_cntr_signed_rgb.bin \
        os_cntr_signed_hdmi.bin \
    "

    IMAGE_BOOT_FILES:append:imx-nxp-bsp = " \
        ${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '${SECURE_BOOT_FILES}', '', d)} \
    "

逐项理解：

1) KERNEL_DEVICETREE_BASENAME
   定义板级设备树的基础名。MYIR 的 DTS 在内核仓库中是：
       arch/arm64/boot/dts/freescale/myir/myd-lmx9x-11x11*.dts
   所以这里写成 myir/ 前缀。

2) IMX_KERNEL_CONFIG_AARCH64
   指定内核 defconfig 为：
       myd-lmx9x-11x11_defconfig
   为了让 machine 能覆盖它，MYIR 把 linux-imx_6.12.bb 中的：
       IMX_KERNEL_CONFIG_AARCH64 = "imx_v8_defconfig"
   改成了：
       IMX_KERNEL_CONFIG_AARCH64 ?= "imx_v8_defconfig"
   否则 recipe 中的强赋值会覆盖 machine 配置。

3) UBOOT_CONFIG
   定义两种板级配置：
       sd_1g：1G 内存版本
       sd_2g：2G 内存版本
   每种都指定 U-Boot defconfig 和启动介质 sdcard。
   当前默认是 sd_2g，这就是工作区未提交修改的内容。

   如果你要切换回 1G：
       UBOOT_CONFIG ??= "sd_1g"

   也可以在 local.conf 或 distro/machine 配置中覆盖：
       UBOOT_CONFIG = "sd_1g"

4) DDR_FIRMWARE_NAME
   指定 imx-boot 打包时需要的 LPDDR4 训练固件。

5) WKS_FILE_DEPENDS / IMAGE_BOOT_FILES
   把 NXP i.MX93 的 M33 demo 二进制放进 boot 分区。
   这些 demo 仍来自 NXP 的 imx-m33-demos recipe。

6) DEFAULT_TIMEZONE
   默认时区改为中国时区。

7) IMAGE_FSTYPES:append = " ext4"
   确保生成 ext4 rootfs，供 myir-fac-burn 烧录使用。

8) secure-boot 变量
   UBOOT_SIGN_ENABLE 和 KERNEL_CONTAINER_TARGETS 都由 distro feature
   secure-boot 控制。默认 secure-boot 被注释掉，所以值为 0。

### 6.3 myir-lmx9x-evk.inc 与官方 imx93-evk.inc 的差异


MYIR 的 include 基本是官方 imx93-evk.inc 的裁剪版：

    MACHINEOVERRIDES =. "mx93:"
    require conf/machine/include/imx-base.inc
    require conf/machine/include/arm/armv8-2a/tune-cortexa55.inc

    MACHINE_FEATURES += "pci wifi "
    MACHINE_FEATURES:append:use-nxp-bsp = " optee jailhouse  dpdk "

    MACHINE_FIRMWARE:append:use-nxp-bsp = " "

    IMX_DEFAULT_BOOTLOADER:use-nxp-bsp = "u-boot-imx"
    IMX_DEFAULT_BOOTLOADER:use-mainline-bsp = "u-boot-fslc"

    LOADADDR = ""
    UBOOT_SUFFIX = "bin"
    UBOOT_MAKE_TARGET = ""
    SPL_BINARY = "spl/u-boot-spl.bin"

    ATF_PLATFORM = "imx93"

    IMXBOOT_TARGETS = ...
    IMXBOOT_TARGETS_SD = "flash_singleboot flash_singleboot_gdet flash_singleboot_gdet_auto"
    IMXBOOT_TARGETS_ECC = "flash_singleboot"
    IMXBOOT_TARGETS_FSPI = "flash_singleboot_flexspi"

    IMX_BOOT_SOC_TARGET = "iMX9"
    IMX_BOOT_SEEK = "32"

    SERIAL_CONSOLES = "115200;ttyLP0"

    IMX_DEFAULT_BSP = "nxp"

和官方 imx93-evk.inc 相比，主要删掉了：

    - bluetooth
    - nxpiw612-sdio
    - nxpwifi-all-sdio
    - ethos-u-firmware
    - 官方默认的 KERNEL_DEVICETREE
    - 官方 UBOOT_CONFIG[sd]/[ecc]/[fspi]

改成：

    - 只保留 pci wifi optee jailhouse dpdk
    - UBOOT_CONFIG 改为 sd_1g/sd_2g
    - IMXBOOT_TARGETS 的条件判断改为识别 sd_1g/sd_2g
    - 设备树由 myd-lmx9x-11x11.conf 自己定义

理解方式：

    官方 imx93-evk.inc 是 NXP EVK 的通用配置；
    MYIR 在自己的 include 中只保留 i.MX93 SoC 必需部分，
    把板级差异（DDR 容量、DTB、U-Boot defconfig）放到 machine conf。

### 6.4 MYIR machine 文件的参照来源与放置位置分析


MYIR 的两个 machine 文件与官方 meta-freescale 的对应关系：

    MYIR 文件                                              官方参照/母本
    -----------------------------------------------------  ------------------------------------------
    conf/machine/include/myir-lmx9x-evk.inc                meta-freescale/conf/machine/include/imx93-evk.inc
    conf/machine/myd-lmx9x-11x11.conf                      meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf

具体改动分析：

    myir-lmx9x-evk.inc 相对 imx93-evk.inc：
        - 裁剪 MACHINE_FEATURES（去掉 bluetooth、nxpiw612-sdio、
          nxpwifi-all-sdio 等）；
        - 去掉官方 KERNEL_DEVICETREE / UBOOT_DTB_NAME，改由 board
          machine 定义；
        - UBOOT_CONFIG 从 sd/ecc/fspi 改成 sd_1g/sd_2g（定义移到 board
          machine）；
        - IMXBOOT_TARGETS 条件只识别 sd/sd_1g/sd_2g；
        - 其余 imx93 SoC 级配置基本保留。

    myd-lmx9x-11x11.conf 相对 imx93-11x11-lpddr4x-evk.conf：
        - 换成 MYIR 板名/DTB 基础名；
        - KERNEL_DEVICETREE 路径从 freescale/ 改成 myir/，并列出 4 个 DTB；
        - UBOOT_CONFIG[sd_1g]/[sd_2g] 对应 MYIR 的 U-Boot defconfig；
        - 增加 DEFAULT_TIMEZONE、IMAGE_FSTYPES ext4、secure-boot 变量；
        - IMAGE_BOOT_FILES 保留 3 个 M33 demo。

放置位置分析：

    MYIR 没有 fork meta-freescale，因此这两个新文件没有放到
    meta-freescale/conf/machine 下，而是都放在 meta-myir-bsp/conf/machine/
    及 include/ 下。这使 meta-myir 的 machine 文件与官方 meta-freescale
    的公共配置分属两个 layer，构建时通过 BBPATH/require 联合生效。

    因此分析 MYIR machine 差异时，应把“MYIR 相对官方 meta-freescale
    的裁剪”作为板级适配的一部分单独列出，不要把 imx93-evk.inc 的
    公共内容算成 MYIR 原创。

## 七、第 4 步：U-Boot 和 Kernel 源码切换（概览）


这一部分只讲 layer 层面怎么接，具体驱动和 DTS 移植见后续文档。

### 7.1 U-Boot


官方：

    meta-imx/meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc

    UBOOT_SRC ?= "git://github.com/nxp-imx/uboot-imx.git;protocol=https"
    SRCBRANCH = "lf_v2025.04"
    SRCREV = "4ddbad60eff308a5b356fb9ab8734ac382ddd692"

MYIR：

    UBOOT_SRC ?= "git://github.com/MYiR-Dev/myir-imx-uboot.git;protocol=https"
    SRCBRANCH = "develop_v2025.04"
    SRCREV = "fa63cd5b1c5dd0e1a362842b22ddcc13a20cf1ee"

理解：

    - recipe 逻辑仍然是 NXP 的；
    - 源码仓库换成 MYIR fork；
    - 板级 defconfig、DTS、驱动改动在 MYIR 的 U-Boot 仓库里；
    - SRCREV 固定，保证可复现；
    - 注释掉的 AUTOREV 不建议在生产中使用。

### 7.2 Kernel


官方：

    meta-imx/meta-imx-bsp/recipes-kernel/linux/linux-imx_6.12.bb

    LINUX_IMX_SRC ?= "git://github.com/nxp-imx/linux-imx.git;protocol=https;branch=${SRCBRANCH}"
    SRCBRANCH = "lf-6.12.y"
    SRCREV = "df24f9428e38740256a410b983003a478e72a7c0"

MYIR：

    LINUX_IMX_SRC ?= "git://github.com/MYiR-Dev/myir-imx-linux.git;protocol=https;branch=${SRCBRANCH}"
    SRCBRANCH = "develop_6.12.49"
    SRCREV = "6d0e8cd9ab1d64e7b8c9ac124c9dd0c233f9642a"

同时把：

    IMX_KERNEL_CONFIG_AARCH32 = "imx_v7_defconfig"
    IMX_KERNEL_CONFIG_AARCH64 = "imx_v8_defconfig"

改成：

    IMX_KERNEL_CONFIG_AARCH32 ?= "imx_v7_defconfig"
    IMX_KERNEL_CONFIG_AARCH64 ?= "imx_v8_defconfig"

这样 machine 中的：

    IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"

才能生效。

### 7.3 为什么这一步不放在 meta 指南里展开


因为 U-Boot/Kernel 移植涉及：

    - defconfig 配置项
    - DTS/DTSI 文件
    - DDR 训练参数
    - PMIC、时钟、引脚复用
    - 显示、网络、Wi-Fi、USB、PCIe 等驱动
    - ATF、OP-TEE、imx-boot 打包关系
    - 安全启动和签名

这些内容应该单独写在：

    uboot与kernel移植参考指南.txt


## 八、第 5 步：镜像 recipe 移植


### 8.1 官方基础镜像


NXP 的：

    meta-imx/meta-imx-sdk/recipes-fsl/images/imx-image-core.bb

是一个“基础核心镜像 + 最小测试”的模板，包含：

    inherit core-image

    IMAGE_FEATURES += " \
        tools-profile \
        tools-sdk \
        package-management \
        splash \
        nfs-client \
        tools-debug \
        ssh-server-openssh \
        hwcodecs \
        allow-empty-password \
        allow-root-login \
        empty-root-password \
        post-install-logging \
        ${@bb.utils.contains('DISTRO_FEATURES', 'wayland', 'weston','', d)} \
    "

    IMAGE_INSTALL += " \
        ...
        imx-test \
        firmwared \
        packagegroup-imx-core-tools \
        packagegroup-imx-security \
        curl \
        ${CLINFO} \
        ${DOCKER} \
    "

    export IMAGE_BASENAME = "imx-image-core"

### 8.2 myir-image-emmc 的来源


MYIR 的：

    meta-myir/meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

基本就是复制 imx-image-core.bb 后修改：

    - Copyright 改为 MYIR
    - 去掉 IMAGE_FEATURES 中的 package-management
    - 增加 tools-testapps
    - 去掉 imx-test
    - 去掉 ${DOCKER}
    - 增加大量 MYIR 需要的包
    - 增加 SWUPDATE 和 OPTEE_TEST 变量
    - IMAGE_BASENAME 改为 myir-image-emmc

新增的包大致分几类：

    启动/环境：
        u-boot-imx-env
        libubootenv
        libubootenv-bin
        uboot-env

    调试/测试：
        v4l-utils
        tcpdump
        iperf3
        alsa-utils
        serialcheck
        libdrm-tests
        sqlite3
        tslib / tslib-calibrate / tslib-conf / tslib-uinput / tslib-tests

    网络/无线：
        auto-wifi
        hostapd
        ppp
        ppp-quectel

    MYIR 私有：
        autorun-script
        myir-test-function
        myir-lvgl
        myir-tools
        board-info

    OTA/安全：
        ${SWUPDATE}
        ${OPTEE_TEST}

其中：

    SWUPDATE ?= ""
    SWUPDATE:mx9-nxp-bsp = "lua swupdate swupdate-www swupdate-progress \
        swupdate-client swupdate-tools-ipc systemd-swusys json-c"

    OPTEE_TEST ?= ""
    OPTEE_TEST:mx9-nxp-bsp = "lvm2 optee-test python3-cryptography \
        optee-examples openssl"

注意：image recipe 中去掉了 package-management，但 myir-setup-release.sh 会向
local.conf 追加：

    EXTRA_IMAGE_FEATURES += "package-management"

所以最终镜像仍然带包管理功能。

### 8.3 myir-image-burn 的来源


    meta-myir/meta-myir-sdk/recipes-fsl/images/myir-image-burn.bb

也是从 imx-image-core 复制后裁剪：

    - 去掉 wayland/weston/x11 相关
    - 去掉 imx-test、firmwared、packagegroup 等
    - 增加 myir-fac-burn、mmc-utils、board-info
    - IMAGE_INSTALL:remove = "udev-extraconf"
    - IMAGE_BASENAME = "myir-image-burn"

为什么移除 udev-extraconf？

因为 burn 镜像启动后要自动执行烧录脚本，不希望 udev 自动挂载 eMMC 分区
干扰烧录流程。

### 8.4 myir-fac-burn 的依赖关系


myir-fac-burn.bb 关键内容：

    inherit systemd

    DUAL_ROOTFS ?= ""
    BURN_SCRIPT = "burn_emmc_${MACHINE}${DUAL_ROOTFS}.sh"
    ROOTFS_IMAGE ?= "myir-image-emmc"

    do_install[depends] += "${ROOTFS_IMAGE}:do_image_complete"
    do_install[depends] += "virtual/kernel:do_deploy"

    do_install() {
        install -d ${D}${ROOT_HOME}/mfgimage/kernel_dtb

        install -m 0644 ${DEPLOY_DIR_IMAGE}/imx-boot \
            ${D}${ROOT_HOME}/mfgimage/

        for i in ${IMAGE_BOOT_FILES}; do
            install -m 0644 ${DEPLOY_DIR_IMAGE}/${i} \
                ${D}${ROOT_HOME}/mfgimage/kernel_dtb/
        done

        install -m 0644 \
            ${DEPLOY_DIR_IMAGE}/${ROOTFS_IMAGE}-${MACHINE}.rootfs.ext4 \
            ${D}${ROOT_HOME}/mfgimage/rootfs-full.ext4
    }

    SYSTEMD_SERVICE:${PN} = "fac-burn-emmc.service"
    SYSTEMD_AUTO_ENABLE = "enable"

也就是说：

    构建 myir-image-burn 时，会依赖 myir-image-emmc 的 rootfs；
    然后把 imx-boot、kernel/dtb、rootfs-full.ext4 打包进 burn 镜像；
    开机后 fac-burn-emmc.service 执行 burn_emmc.sh。

### 8.5 单分区和双分区烧录


单分区脚本：

    myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11.sh

分区布局（当前 HEAD）：

    p1: 10M 起始，200M，FAT，放 kernel/dtb
    p2: 剩余空间，ext4，rootfs
    U-Boot: 写入 eMMC boot0 硬件分区

注意：200M 是 ee83d9bbfe 才改成的值（安全启动需要更多空间放
os_cntr_signed*.bin）；606/3205 初始的单分区脚本是 100M。分区公式、
mkfs/dd 命令和每一步的坑点见 15.6.1。

双分区脚本：

    myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11_dual.sh

分区布局：

    p1: 10M 起始，200M，FAT，bootA
    p2: 一半空间，ext4，rootfsA
    p3: 200M，FAT，bootB
    p4: 一半空间，ext4，rootfsB
    U-Boot: 写入 eMMC boot0

双分区脚本会计算 eMMC 总容量，把剩余空间平均分给 A/B 两个 rootfs：

    EMMC_SIZE = sysfs sectors * 512 / 1024 / 1024
    AVAILABLE = EMMC_SIZE - 10 - 2*200 - 50 - 8
    HALF_SIZE = AVAILABLE / 2
    p1: 10M 开始，200M，FAT32，BOOT_A
    p2: 210M 开始，HALF_SIZE，ext4，ROOT_A
    p3: 210M+HALF_SIZE 开始，200M，FAT32，BOOT_B
    p4: 210M+HALF_SIZE+200M 开始，HALF_SIZE，ext4，ROOT_B

（KERNEL_DTB_SIZE 在 59c 时是 100，ee83 才变成 200；RESERVED_SIZE=50、
ALIGN_FIX=8 是尾部安全余量。）最后执行：

    mmc bootpart enable 1 1 /dev/mmcblk0

启用 eMMC boot 分区。更详细的逐函数分析和坑点见 15.6.2。

### 8.6 DUAL_ROOTFS 变量


DUAL_ROOTFS 不是 Yocto 核心变量，而是 myir-fac-burn.bb 自己定义的：

    DUAL_ROOTFS ?= ""

它用于选择烧录脚本：

    DUAL_ROOTFS=""      -> burn_emmc_${MACHINE}.sh
    DUAL_ROOTFS="_dual" -> burn_emmc_${MACHINE}_dual.sh

init.sh 注释中提到：

    DUAL_ROOTFS="_dual"

添加后编译生成的 burn 镜像会使用 A/B 双分区布局，用于 OTA 升级。

注意：这个变量要放在能被 myir-fac-burn recipe 看到的地方，例如
local.conf、distro conf 或 machine conf 中。


## 九、第 6 步：MYIR 私有 recipe 的组织


MYIR 把所有私有 recipe 放在：

    meta-myir/meta-myir-bsp/recipes-myir/

这是一个自定义目录名。Yocto 的 layer.conf 使用：

    BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
                ${LAYERDIR}/recipes-*/*/*.bbappend"

所以 `recipes-myir` 会被自动匹配，不需要额外声明。

当前私有 recipe：

    autorun-script/autorun-script.bb
    auto-wifi/auto-wifi.bb
    board-info/board-info.bb
    cst-signing-tools/cst-signing-tools.bb
    myir-fac-burn/myir-fac-burn.bb
    myir-lvgl/myir-lvgl_1.0.bb
    myir-test-function/myir-test-function_1.0.bb
    myir-tools/myir-tools.bb
    ppp-quectel/ppp-quectel.bb
    swupdate/swupdate_%.bbappend

### 9.1 autorun-script


作用：

    开机执行 /usr/bin/autorun.sh。

实现：

    inherit systemd
    SYSTEMD_SERVICE:${PN} = "autorun.service"
    SYSTEMD_AUTO_ENABLE = "enable"

    autorun.service:
        After=psplash-quit.service
        ExecStart=/usr/bin/autorun.sh

这是典型的 systemd oneshot 服务。

### 9.2 auto-wifi


作用：

    提供 ifup_wifi_sta、ifup_wifi_ap 脚本和 hostapd/udhcpd 配置。

实现：

    PACKAGE_ARCH = "${MACHINE_ARCH}"
    do_install 安装脚本和配置
    FILES:${PN} += "/usr/bin/ifup_wifi_ap /usr/bin/ifup_wifi_sta ..."

这是板级用户态脚本，不涉及驱动编译。

### 9.3 board-info


作用：

    提供板级分区信息、硬件版本、软件版本和 SWUpdate 启动脚本。

安装内容：

    /etc/board_part_info.conf
    /etc/hwrevision
    /etc/sw-versions
    /etc/myir-swupdate.sh
    ${systemd_system_unitdir}/myir-swupdate.service（usrmerge 下通常是 /usr/lib/systemd/system/）

board_part_info.conf 当前内容：

    EMMC_DEV=2
    SD_DEV=1
    ROOTFS_A_PART=2
    ROOTFS_B_PART=4

sw-versions 当前内容：

    bootloader 1.0
    rootfs 1.0
    imx-boot 1.0

myir-swupdate.service 开机执行 /etc/myir-swupdate.sh。

### 9.4 cst-signing-tools


作用：

    提供 NXP CST 签名工具、证书、密钥和 CSF 配置文件。

实现：

    inherit deploy
    do_compile[noexec] = "1"
    do_install[noexec] = "1"

    do_deploy() {
        install -d ${DEPLOYDIR}/cst-signing
        cp -r ${S}/keys ${DEPLOYDIR}/cst-signing/
        cp -r ${S}/crts ${DEPLOYDIR}/cst-signing/
        cp -r ${S}/linux64 ${DEPLOYDIR}/cst-signing/
        for f in ${THISDIR}/files/*.txt; do
            install -m 0644 "$f" ${DEPLOYDIR}/cst-signing/
        done
    }

    addtask deploy after do_unpack before do_build

它不做编译，只把签名材料部署到 DEPLOY_DIR_IMAGE，供 imx-boot 使用。

### 9.5 myir-fac-burn


见第 8 章。它把烧录脚本、imx-boot、kernel/dtb、rootfs 打包进 burn 镜像。

### 9.6 myir-lvgl


作用：

    编译 MYIR 的 MEasyLVGL demo。

实现：

    SRC_URI = "gitsm://github.com/MYiR-Dev/MEasyLVGL.git;protocol=https;branch=lf-6.12.y-myd-lmx9x-11x11"
    SRCREV = "95ddc7da6a83eebe90ece565d307a59bd5f55f81"
    inherit cmake

    do_install 安装 myir_lvgl 和 lv_demos 资源

这是外部 git 源码 recipe，使用固定 SRCREV。

### 9.7 myir-test-function


作用：

    编译 uart_test 和 watchdog_test。

实现：

    SRC_URI = "file://uart_test.c file://watchdog.c file://Makefile"
    do_compile() { oe_runmake }
    do_install 安装到 ${bindir}

### 9.8 myir-tools


作用：

    安装音频/摄像头测试脚本和示例媒体。

实现：

    FILESEXTRAPATHS:prepend := "${THISDIR}/files/${MACHINE}:"
    SRC_URI 使用 file://etc/myir_test/... 和 file://usr/share/myir/...
    do_install 安装到 /etc/myir_test 和 /usr/share/myir/Music

注意它使用了 `${MACHINE}` 子目录，所以不同板子可以放不同资源。

### 9.9 ppp-quectel


作用：

    提供 Quectel EC20 4G 模块的 PPP 拨号脚本。

实现：

    RDEPENDS:${PN} = "ppp"
    安装到 /etc/ppp/peers 和 /etc/ppp/chatscripts

### 9.10 swupdate_%.bbappend


作用：

    给上游 swupdate recipe 追加 MYIR 配置。

实现：

    FILESEXTRAPATHS:prepend := "${THISDIR}/${BPN}:"
    SRC_URI += "file://defconfig"
    SRC_URI += "file://swu_public.pem"
    SRC_URI += "file://swupdate.cfg"
    DEPENDS:append = " gpgme"

这是典型的 bbappend：不复制整个 swupdate recipe，只追加配置和依赖。

### 9.11 MYIR 私有 recipe 的共性（理解用，不是新 recipe 模板）


从 MYIR 的 recipes-myir 可以总结出它常用的组织方式，读代码时按这些
特征看会更快：

    1) 大多数是“本地文件 recipe”：
       SRC_URI 里用 file://...;subdir=${BP}，没有外部编译步骤；
       do_install 直接把脚本/配置/二进制安装到 ${D}；
       FILES:${PN} 显式列出安装路径。
    2) 需要开机启动的包 inherit systemd：
       autorun-script、board-info、myir-fac-burn 都设置
       SYSTEMD_SERVICE / SYSTEMD_AUTO_ENABLE；服务文件装到
       ${systemd_system_unitdir}。
    3) 代码编译型 recipe：
       myir-test-function 用 oe_runmake 编译 uart_test/watchdog_test；
       myir-lvgl 用 gitsm + cmake 编译 MEasyLVGL demo。
    4) 外部源码 recipe 固定 SRCREV：
       myir-lvgl 固定了主仓库 SRCREV；注意 gitsm 子模块的版本固定方式。
    5) 机器相关数据：
       myir-tools 的 FILESEXTRAPATHS 用 files/${MACHINE}/；
       uboot-env 的 SRC_URI 用 fw_env.config.${MACHINE}。
       这类 recipe 要留意 PACKAGE_ARCH/COMPATIBLE_MACHINE 是否设置完整。
    6) 部分 recipe 有历史遗留问题：
       LICENSE 声明与文本不一致、文件模式 755、没有 RDEPENDS、
       使用 ${THISDIR} 直接安装等；学习分支先忠实复现，修正另起提交。

每个 recipe 的具体文件、行数、hunk 和落点见第 14、15 章；这里只归纳
共性，不提供新 recipe 模板。

## 十、第 7 步：系统集成修改


### 10.1 systemd：看门狗、触摸屏、NTP


文件：

    meta-myir/meta-myir-bsp/recipes-core/systemd/systemd_%.bbappend

内容要点（当前 HEAD 的实际逻辑，不是旧版简化示意）：

    WATCHDOG_RUNTIME_SEC ??= "30"

    do_install:append () {
        # 1) 看门狗：把 system.conf 中的 #RuntimeWatchdogSec=off
        #    替换为 RuntimeWatchdogSec=${WATCHDOG_RUNTIME_SEC}
        if [ -f "${D}${sysconfdir}/systemd/system.conf" ]; then
            sed -i -e 's/#RuntimeWatchdogSec=off/RuntimeWatchdogSec=${WATCHDOG_RUNTIME_SEC}/' \
                "${D}${sysconfdir}/systemd/system.conf" || bbwarn "Failed ..."
        else
            bbwarn "system.conf not found ..."
        fi

        # 2) 触摸屏：只有 touchscreen.rules 已存在时才追加规则
        if [ -e  ${D}${sysconfdir}/udev/rules.d/touchscreen.rules ]; then
            cat <<EOF >>${D}${sysconfdir}/udev/rules.d/touchscreen.rules
    SUBSYSTEM=="input", KERNEL=="event[0-9]*", ENV{ID_INPUT_TOUCHSCREEN}=="1", SYMLINK+="input/touchscreen0"
    EOF
        fi

        # 3) NTP：timesyncd.conf 不存在则先创建注释行和 [Time]；
        #    没有 ^NTP= 就追加，已有就 sed 整行替换为
        #    NTP=ntp.ntsc.ac.cn cn.ntp.org.cn；最后 chmod 0644
        if [ ! -f "${D}${sysconfdir}/systemd/timesyncd.conf" ]; then
            echo "# Custom NTP configuration" > ...
            echo "[Time]" >> ...
        fi
        if ! grep -q "^NTP=" ...; then
            echo "NTP=ntp.ntsc.ac.cn cn.ntp.org.cn" >> ...
        else
            sed -i 's/^NTP=.*/NTP=ntp.ntsc.ac.cn cn.ntp.org.cn/' ...
        fi
        chmod 0644 ...
    }

理解：

    - 看门狗由 systemd 统一喂狗，应用层不要再同时 open /dev/watchdog；
    - 触摸屏固定为 /dev/input/touchscreen0，方便 Qt/LVGL/应用固定设备路径；
      规则只匹配 ID_INPUT_TOUCHSCREEN=1 的 eventX，多触摸屏时会争用同一链接；
    - NTP 改成国内服务器，适合中国网络环境；但脚本不负责 enable
      systemd-timesyncd，且修改主配置而非 drop-in。

注意：这是直接修改 systemd 的安装结果，属于侵入式修改。升级 systemd 时要
检查 sed 匹配、system.conf 格式、touchscreen.rules 是否仍存在；逐行分析
和推荐改法见 15.7。

### 10.2 udev：按 bootslot 控制 eMMC 自动挂载


文件：

    meta-myir/meta-myir-bsp/recipes-core/udev/udev-extraconf_%.bbappend
    meta-myir/meta-myir-bsp/recipes-core/udev/udev-extraconf/mount.sh

bbappend 增加：

    SRC_URI += "file://mount.sh"

mount.sh 在官方 udev-extraconf 自动挂载脚本基础上增加了：

    should_ignore_mmcblk0_partition()

逻辑（当前 HEAD 的实际代码）：

    if command -v fw_printenv >/dev/null 2>&1; then
        bootslot=$(fw_printenv bootslot 2>/dev/null | cut -d '=' -f2)
    else
        logger "mount.sh: fw_printenv not found, cannot check bootslot"
        return 1
    fi

    part_num=$(echo "$dev" | sed 's/.*p//')

    case "$bootslot" in
        dualA)
            # part_num 为 3 或 4 时返回 0（忽略，不自动挂载）
            ;;
        dualB)
            # part_num 为 1 或 2 时返回 0（忽略，不自动挂载）
            ;;
        *)
            # 其他值不过滤，返回 1
            ;;
    esac

为什么需要？

A/B 双分区系统中，当前系统只应该使用当前 bootslot 对应的 boot/rootfs。
如果不忽略另一个槽的分区，udev 会自动把非当前 rootfs 挂到 /run/media，
既浪费空间，也可能导致误操作。

### 10.3 libubootenv：默认环境文件改名


文件：

    meta-myir/meta-myir-bsp/recipes-bsp/libubootenv/libubootenv_%.bbappend
    meta-myir/meta-myir-bsp/recipes-bsp/libubootenv/files/0001-FEAT-change-default-env-file-to-etc-u-boot-imx-initi.patch

补丁内容：

    -#define DEFAULT_ENV_FILE "/etc/u-boot-initial-env"
    +#define DEFAULT_ENV_FILE "/etc/u-boot-imx-initial-env"

原因：

    MYIR 的 U-Boot 生成的环境文件叫 u-boot-imx-initial-env，
    而 libubootenv 默认找 u-boot-initial-env。
    不改的话 fw_printenv 可能找不到默认环境。

### 10.4 uboot-env：安装 fw_env.config


文件：

    meta-myir/meta-myir-bsp/recipes-bsp/uboot-env/uboot-env.bb
    meta-myir/meta-myir-bsp/recipes-bsp/uboot-env/files/fw_env.config.myd-lmx9x-11x11

内容：

    /dev/mmcblk0    0x700000    0x4000
    /dev/mmcblk0    0x704000    0x4000

作用：

    告诉 fw_printenv/fw_setenv 去哪里读写 U-Boot 环境变量。
    eMMC 上使用两个 0x4000 大小的环境变量备份区。

recipe 安装：

    install -m 0644 ${S}/fw_env.config.${MACHINE} ${D}${sysconfdir}/fw_env.config

注意文件名带 MACHINE，所以不同板子可以有不同的偏移。

### 10.5 psplash：MYIR logo 和黑色背景


文件：

    meta-myir/meta-myir-bsp/recipes-core/psplash/psplash_git.bbappend
    meta-myir/meta-myir-bsp/recipes-core/psplash/files/myir_logo.png
    meta-myir/meta-myir-bsp/recipes-core/psplash/files/0001-FEAT-set-psplash-backgroup-black.patch

bbappend 增加：

    SPLASH_IMAGES = "file://myir_logo.png;outsuffix=default"
    SRC_URI += "file://0001-FEAT-set-psplash-backgroup-black.patch"

补丁把：

    PSPLASH_BACKGROUND_COLOR 0xec,0xec,0xe1

改成：

    PSPLASH_BACKGROUND_COLOR 0x0,0x0,0x0

这是纯品牌化修改。

### 10.6 connman 移除


文件：

    meta-myir/meta-myir-bsp/recipes-core/packagegroups/packagegroup-core-tools-testapps.bbappend

内容：

    RDEPENDS:${PN}:remove = "connman connman-tools connman-tests connman-client"

原因：

    提交说明只写了 remove connman；从 MYIR 同时引入 auto-wifi、ppp 等
    自管网络脚本看，目的是避免 connman 与这些网络配置/管理方式冲突。
    注意这只移除 packagegroup 的 RDEPENDS，不删除 connman recipe，
    也不保证镜像里没有任何其他路径再拉入 connman。

### 10.7 busybox 与 udhcpc 的 metric 覆盖


这里要纠正旧版文档的一处说法：busybox_%.bbappend 和 ftpget.cfg 在
官方 meta-imx-bsp 中本来就存在，MYIR 的 INIT 原样复制了它们，并没有
修改 ftpget 配置。真正新增的 busybox 相关文件只有一个：

    meta-myir/meta-myir-bsp/recipes-core/busybox/busybox/simple.script

它通过“同名文件覆盖”机制覆盖 poky 的 udhcpc 默认脚本
（busybox_%.bbappend 已有
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"，因此会优先找到本层
busybox/simple.script）。

新增的 metric 逻辑（renew|bound 分支）：

    metric=10
    case "$interface" in
        eth*)  metric=10 ;;
        wlan0) metric=20 ;;
        ppp0)  metric=30 ;;
    esac
    ip route add default via $i metric $metric dev $interface
    metric=$(($metric + 1))

效果：有线默认路由 metric 10、wlan0 为 20、ppp0 为 30；每多一个
DHCP 提供的 router 网关，metric 递增 1。它只影响使用这个脚本的
udhcpc，不影响 wpa_supplicant/pppd 自己维护的路由。详细分析见 15.14.3。

### 10.8 optee-examples


文件：

    meta-myir/meta-myir-bsp/dynamic-layers/meta-arm/recipes-security/optee/optee-examples_4.8.0.bb

内容：

    require recipes-security/optee/optee-examples.inc
    COMPATIBLE_MACHINE = "(mx93-nxp-bsp)"
    SRCREV = "378dc0db2d5dd279f58a3b6cb3f78ffd6b165035"

原因：

    meta-arm 中只有 4.3/4.4 的 optee-examples；
    MYIR 的 OP-TEE 是 4.8.0，需要补一个匹配版本的 recipe。
    COMPATIBLE_MACHINE 限定为 mx93-nxp-bsp。

### 10.9 只是注释改名的文件


以下文件虽然有 diff，但没有功能变化：

    recipes-bsp/imx-seco/imx-seco-libs/0001-add-v2x_test-to-the-installed-binaries.patch
        只改注释中的 meta-imx -> meta-myir

    recipes-graphics/imx-gpu-viv/imx-gpu-viv-6-overrides.inc
        只改注释中的 meta-imx -> meta-myir

看 diff 时不要把这类改动误认为功能修改。


## 十一、第 8 步：安全启动


### 11.1 总体流程


安全启动相关变量在 machine 中：

    #DISTRO_FEATURES:append = " secure-boot"

    UBOOT_SIGN_ENABLE = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '1', '0', d)}"
    KERNEL_CONTAINER_TARGETS = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '1', '0', d)}"

    SECURE_BOOT_FILES = " \
        os_cntr_signed.bin \
        os_cntr_signed_lvds.bin \
        os_cntr_signed_rgb.bin \
        os_cntr_signed_hdmi.bin \
    "

    IMAGE_BOOT_FILES:append:imx-nxp-bsp = " \
        ${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '${SECURE_BOOT_FILES}', '', d)} \
    "

默认 secure-boot 被注释掉，所以：

    UBOOT_SIGN_ENABLE = 0
    KERNEL_CONTAINER_TARGETS = 0
    SECURE_BOOT_FILES 不会加入 IMAGE_BOOT_FILES

启用后：

    UBOOT_SIGN_ENABLE = 1
    KERNEL_CONTAINER_TARGETS = 1

会触发 imx-boot 的签名流程。

### 11.2 cst-signing-tools


recipe：

    meta-myir/meta-myir-bsp/recipes-myir/cst-signing-tools/cst-signing-tools.bb

它部署（当前 HEAD，最终版；历史变更见 11.2.1）：

    ${DEPLOYDIR}/cst-signing/keys
    ${DEPLOYDIR}/cst-signing/crts
    ${DEPLOYDIR}/cst-signing/linux64/{bin/cst,bin/srktool,...}
    ${DEPLOYDIR}/cst-signing/csf_boot_image.txt
    ${DEPLOYDIR}/cst-signing/csf_uboot_atf.txt
    ${DEPLOYDIR}/cst-signing/csf_linux_img.txt
    ${DEPLOYDIR}/cst-signing/csf_linux_hdmi_img.txt
    ${DEPLOYDIR}/cst-signing/csf_linux_lvds_img.txt
    ${DEPLOYDIR}/cst-signing/csf_linux_rgb_img.txt
    ${DEPLOYDIR}/cst-signing/Release_Notes.txt
    ${DEPLOYDIR}/cst-signing/Software_Content_Register_CST.txt

这些是 CST 工具、证书、密钥（含私钥）和 CSF 描述文件。它们来自 recipe
files/ 下的 crts-key.tar.gz 等本地文件，不需要在构建时联网或生成密钥。

#### 11.2.1 cst-signing-tools 的三次变化


    1) ee83d9bbfe（2026-03-24）：首版 79 行 recipe，
       SRC_URI 从 git://github.com/MYiR-Dev/cst-tools.git 拉代码，
       在 do_generate_keys 里调用 ahab_pki_tree.sh 和 srktool 现场生成
       密钥与 SRK table；
    2) b099f9ef62（2026-04-01）：给 do_generate_keys 增加
       openssl-native:do_populate_sysroot 依赖；
    3) 922e0f02a3（2026-04-30）：完全重写为当前 40 行版本，改为本地
       crts-key.tar.gz（15.6MB，含 keys/crts/linux64）和本地 CSF 模板，
       do_compile/do_install noexec，do_deploy 直接复制到 DEPLOYDIR。
       不再联网、不再生成密钥；b099 的 openssl 依赖也随之作废。

重要安全提醒：crts-key.tar.gz 包含私钥和 key_pass.txt 等敏感文件，
而且已经进入 git 历史。量产必须生成自己的 PKI 并离线保管私钥；
任何公开仓库/分支都不应包含这些私钥材料。

### 11.3 U-Boot 的 AHAB 配置


文件：

    meta-myir/meta-myir-bsp/recipes-bsp/u-boot/u-boot-imx_%.bbappend
    meta-myir/meta-myir-bsp/recipes-bsp/u-boot/files/ahab.cfg

bbappend：

    SRC_URI += "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', 'file://ahab.cfg', '', d)}"
    UBOOT_CONFIG_FRAGMENT:append = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', ' ahab.cfg', '', d)}"

ahab.cfg：

    CONFIG_AHAB_BOOT=y

真正生效的机制要分清楚：

    - poky 的 u-boot-configure.inc 在 do_configure 中调用 find_cfgs(d)，
      它会收集 SRC_URI 中所有以 .cfg 结尾的本地文件，然后用
      merge_config.sh 合并到 .config，再 oldconfig。
      因此当 DISTRO_FEATURES 含 secure-boot 时，SRC_URI 里的
      file://ahab.cfg 会被自动合并，CONFIG_AHAB_BOOT=y 生效。
    - UBOOT_CONFIG_FRAGMENT 在当前 meta-imx / poky 树里没有任何代码
      读取（全仓 grep 只在 MYIR 这个 bbappend 出现），它是无效/遗留
      写法，不要把它当作生效机制。
    - 两个条件都由 DISTRO_FEATURES 的 secure-boot 控制；默认注释掉，
      所以默认不加载 ahab.cfg，也不打开 AHAB。
    - ahab.cfg 文件当前没有结尾换行，merge_config.sh 仍能读最后一行，
      但新分支建议补换行。

### 11.4 imx-boot 的签名流程


文件：

    meta-myir/meta-myir-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb

新增依赖：

    do_compile[depends] += "${@bb.utils.contains('UBOOT_SIGN_ENABLE', '1', 'cst-signing-tools:do_deploy', '', d)}"
    do_compile[depends] += "${@bb.utils.contains('KERNEL_CONTAINER_TARGETS', '1', 'virtual/kernel:do_deploy', '', d)}"

在 do_compile 中增加：

    1. 复制 Image 到 BOOT_STAGING；
    2. 对每个 DTB 生成 kernel container；
    3. 用 CST 对 u-boot-atf-container.img 签名；
    4. 重新生成 flash.bin；
    5. 用 CST 对 flash.bin 签名；
    6. 把 os_cntr_signed*.bin 安装到 DEPLOYDIR。

伪代码：

    if [ "${UBOOT_SIGN_ENABLE}" = "1" ]; then
        cp ${DEPLOY_DIR_IMAGE}/Image ${BOOT_STAGING}

        for dtb in ${KERNEL_DEVICETREE}; do
            cp ${DEPLOY_DIR_IMAGE}/$dtb ${BOOT_STAGING}/imx93-11x11-evk.dtb
            make SOC=${IMX_BOOT_SOC_TARGET} dtbs=imx93-11x11-evk.dtb flash_kernel
            mv ${BOOT_STAGING}/flash.bin ${BOOT_STAGING}/flash_os*.bin

            ${CST} -i ${CSF_PATH} -o ${S}/os_cntr_signed*.bin
        done

        ${CST} -i ${CSF_UBOOT_ATF} -o signed-u-boot-atf-container.img
        make ... flash_linux_m4
        ${CST} -i ${CSF_BOOT} -o signed-flash.bin
    fi

补充几个必须知道的细节：

    - KERNEL_CONTAINER_TARGETS 只用在 do_compile[depends] 条件里；
      实际 do_compile 中判断的是 UBOOT_SIGN_ENABLE。正常 machine 两者
      同步为 1/0，但如果你只改其中一个，会出现依赖不匹配。
    - kernel container 生成在 `for target in ${IMXBOOT_TARGETS}` 循环
      内部；IMXBOOT_TARGETS_SD 有 3 个 target，KERNEL_DEVICETREE 有
      4 个 dtb，所以会重复执行 12 次 cst/复制，并生成 flash_os*.bin
      中间文件；结果能工作但低效。
    - dtb 到 csf/输出名的映射规则：basename 去掉 .dtb 后，去掉
      ${MACHINE} 前缀和 "-"，主 dtb 用 csf_linux_img.txt ->
      os_cntr_signed.bin；-hdmi/-lvds/-rgb 分别用对应
      csf_linux_<suffix>_img.txt -> os_cntr_signed_<suffix>.bin。
    - 硬编码了 imx93-11x11-evk.dtb 和 flash_kernel 目标。
    - 如果 UBOOT_SIGN_ENABLE=1 但 cst 不可执行，第 345 行条件不成立，
      会走 else 分支直接安装未签名的 flash.bin 且不报错，这是危险的
      静默回退；新分支应改成 bbfatal。
    - do_deploy 在 target 循环内重复 install os_cntr_signed* 3 次。
    完整逐段分析见 15.9。

#### 11.4.1 为什么可以直接沿用 MYIR 的 CSF 和签名材料

这里是一个有意的取舍：不再继续追查 NXP CST User Guide 或 i.MX93 AHAB
专用文档，直接以 MYIR 的签名材料为准，但把原因和边界说清楚。

1) 本地资料中没有可直接替代 MYIR 的 i.MX93 AHAB CSF 官方模板

   - meta-imx / meta-freescale 本身没有 AHAB 签名 CSF 模板；
   - ~/project/doc/nxp/AN14902.pdf 是《HAB4 Command Sequence File
     (CSF) Definition》，明确只覆盖 HAB 4.x，讲的是 HAB4 的
     0xD4/0xBE/0xCA 等 tag/命令和 key slot；MYIR 的 CSF 开头是
     [Header] Target = AHAB，二者不是同一套格式，不能把 AN14902 的
     HAB4 字段直接套到 i.MX93 上；
   - ~/project/doc/nxp/AN14471.pdf 讲用 CST / SPSDK + HSM 做代码签名，
     能说明 CST 同时支持 HAB/AHAB、依赖 PKI/证书/私钥/CMS、私钥不能
     暴露，但示例平台是 i.MX RT1170，不是 i.MX93 AHAB 模板；
   - ~/project/doc/nxp/LF6.12.49_2.2.0-docs/RM00284_ELE_HSM_API.pdf
     是 ELE HSM 运行时 API/key store/签名服务，不是 CST 命令行或 CSF
     文件格式说明；
   - ~/project/doc/nxp/LF6.12.49_2.2.0-docs/UG10165_i.MX_Porting_Guide.pdf
     只在引导框图中提到 HAB/CSF，没有 i.MX93 的 CST/CSF 教程。

   所以 MYIR 的 6 个 csf_*.txt 是当前工作区里唯一一套与 i.MX93、
   imx-mkimage 输出和 MYIR U-Boot 流程配套的可用材料。

2) MYIR 最终版本身就是“离线自包含”的设计

   提交 922e0f02a3 把首版“构建时拉 cst-tools 并现场生成密钥”改成
   本地 crts-key.tar.gz + 本地 csf_*.txt：
       - crts/ 放 SRK table、4 个 SRK 证书和 SRK fuse 文件；
       - keys/ 放配对私钥、口令和 ahab_pki_tree.sh 等生成脚本；
       - linux64/bin/ 放 CST 4.0.1、srktool、verifier 等预编译工具；
       - csf_*.txt 描述每个容器怎么签。
   这样构建时不需要联网、不需要 openssl-native 现场生成，签名材料
   和 CSF 是一套固定配对，直接复用最不容易破坏一致性。

3) CSF 里的字段为什么能对上 i.MX93 的实际镜像

   以 MYIR 的 csf_boot_image.txt 为例：
       [Header] Target = AHAB / Version = 1.0
           选择 CST 的 AHAB 输出语法，区别于 AN14902 的 HAB4；
       [Install SRK] File = crts/SRK_1_2_3_4_table.bin
           srktool 由 4 个 SRK 证书生成的 SRK table，芯片用其中公钥
           验证签名，并与 crts/ 中的 SRK_1_2_3_4_fuse.bin 对应
           （学习流程只用该文件做对照，不执行 fuse/OTP 烧写）；
       Source / Source index = 0
           选 SRK1 证书和它在表中的索引 0；CST 在本地用 keys/ 中配对
           私钥签名；
       Source set = OEM / Revocations = 0x0
           CSF 声明使用 OEM 信任集、不吊销 SRK；学习流程只生成签名，
           不烧写 fuse/OTP；
       [Authenticate Data] File = flash.bin
           要签的输入容器，名字来自 imx-mkimage 在 BOOT_STAGING 的输出；
       Offsets = 0x400 0x490
           来自 imx-mkimage 源码 flatten_container_header() 打印的
           “CST: CONTAINER ... offset” 与 “Signature Block: offset”；
           boot 容器在 imx-boot 文件里从 0x400 开始，签名块头在 0x490。

   不同 CSF 的偏移差异对应不同容器布局：
       csf_boot_image.txt          flash.bin                  0x400  0x490
       csf_linux_*.txt             flash_os*.bin              0x0    0x110
       csf_uboot_atf.txt           u-boot-atf-container.img   0x0    0x190
   这些偏移是二进制层面的约定，不能靠猜；MYIR 的数值与 imx-mkimage
   生成逻辑一致。

4) 为什么签名要分多次做

   - flash.bin 顶层容器先构建，再由 append_container 追加
     u-boot-atf-container.img；后者是独立容器，必须先用
     csf_uboot_atf.txt 签名，再重新生成 flash.bin；
   - 最终 flash.bin 再用 csf_boot_image.txt 签一次，得到
     signed-flash.bin；只签其中一层，安全启动链就不完整；
   - 开启 secure-boot 后，每个 DTB 还会生成 Linux kernel+DTB 容器
     flash_os*.bin，用对应 csf_linux_*_img.txt 签成
     os_cntr_signed*.bin；U-Boot 打开 CONFIG_AHAB_BOOT 后启动 Linux
     前会校验它，所以 machine 的 SECURE_BOOT_FILES 才会把
     os_cntr_signed*.bin 加入 IMAGE_BOOT_FILES。

5) 代价和边界

   - 这意味着 4.9/4.12 的 CSF 字段没有经过 NXP i.MX93 AHAB 官方文档
     逐项复核，可信度来自“MYIR 参考材料 + imx-mkimage 输出 + 实际
     构建/签名验证”；以后升级 imx-mkimage、改容器类型或启用 AHAB v2
     新 flags 时，必须重新检查 CST 打印的 Offsets，不能默认 0x400/0x490
     永远不变；
   - crts-key.tar.gz 里是 MYIR 的开发/学习密钥，含私钥和口令，不能
     推到公开仓库；本文学习流程只在构建主机上生成签名镜像，不修改
     开发板 fuse/OTP。量产 PKI 替换和可能的 fuse 配置另章单独说明，
     不在本文执行；
   - learn 层只做构建适配（S/UNPACKDIR、部署目录 cst-signing-learn、
     dtb 后缀推导、cst 缺失直接报错），不改 CSF 的语义字段，也不在
     构建时重新生成密钥。

### 11.5 需要注意的地方


1) 硬编码 DTB 名称

当前脚本中有：

    cp ${DEPLOY_DIR_IMAGE}/$dtb_name ${BOOT_STAGING}/imx93-11x11-evk.dtb
    make ... dtbs=imx93-11x11-evk.dtb flash_kernel

这是为了适配 imx-mkimage 的 flash_kernel 目标，但名字是 NXP EVK 的。
如果以后更换 SoC 或 DTB 命名规则，需要修改。

2) 密钥材料

cst-signing-tools 的 crts-key.tar.gz 中包含 keys/（私钥、证书、脚本、
key_pass.txt）和 crts/（SRK table 等），其中私钥/口令已进入 git 历史。
量产必须替换成自己生成的密钥和证书，私钥离线保管；不要把该 tar 包
推到公开仓库。详见 15.12。

3) 默认关闭

提交 de0d81c955 明确把 secure-boot 默认关闭，避免普通用户编译时被
签名流程阻塞。

4) 与 OTA 的关系

安全启动要求 U-Boot、kernel container、flash.bin 都被正确签名；
OTA 包也需要签名校验（见下一章）。两者要一起规划。


## 十二、第 9 步：SWUpdate 和 A/B OTA


### 12.1 manifest 中新增的 layer


imx-6.12.49-2.2.0_dev.xml 新增：

    <project name="meta-swupdate"
             remote="fourworld_dev"
             path="sources/meta-swupdate"
             revision="4e78bedc00f59cf2e7c5a757f5638ea7fca9241e"
             upstream="walnascar" />

    <project name="meta-swupdate-imx"
             remote="imx-support"
             path="sources/meta-swupdate-imx"
             revision="420039ad64a8a6174452fd8d3853597a963705d6"
             upstream="walnascar_6.12.49" />

myir-setup-release.sh 在目录存在时把它们加入 BBLAYERS。

### 12.2 meta-swupdate 和 meta-swupdate-imx 的分工


meta-swupdate：

    - SWUpdate 上游 recipe
    - 提供 swupdate、swupdate-www 等包

meta-swupdate-imx：

    - NXP 的 SWUpdate 集成
    - systemd-swusys
    - swupdate 配置、公钥、Web 页面
    - U-Boot 环境变量相关补丁
    - fw_env.config 和 hwrevision 部署

layer collection：

    meta-swupdate/conf/layer.conf
        BBFILE_COLLECTIONS += "swupdate"
        BBFILE_PRIORITY_swupdate = "6"

    meta-swupdate-imx/conf/layer.conf
        BBFILE_COLLECTIONS += "meta-swupdate-ad"
        BBFILE_PRIORITY_meta-swupdate-ad = "7"

### 12.3 MYIR 的 swupdate 配置


文件：

    meta-myir/meta-myir-bsp/recipes-myir/swupdate/swupdate_%.bbappend
    meta-myir/meta-myir-bsp/recipes-myir/swupdate/swupdate/defconfig
    meta-myir/meta-myir-bsp/recipes-myir/swupdate/swupdate/swupdate.cfg
    meta-myir/meta-myir-bsp/recipes-myir/swupdate/swupdate/swu_public.pem

swupdate.cfg：

    globals :
    {
        public-key-file = "/etc/swu_public.pem";
        loglevel = 4;
        syslog = true;
        no-reinstalling = "1.0";
    };

defconfig 关键项：

    CONFIG_UBOOT=y
    CONFIG_UBOOT_FWENV="/etc/fw_env.config"
    CONFIG_UBOOT_DEFAULTENV="/etc/u-boot-imx-initial-env"
    CONFIG_SIGNED_IMAGES=y
    CONFIG_ENCRYPTED_IMAGES=y
    CONFIG_SIGALG_RAWRSA=y
    CONFIG_DOWNLOAD_SSL=y
    CONFIG_WEBSERVER=y
    CONFIG_MONGOOSE=y

理解：

    - SWUpdate 使用 /etc/fw_env.config 访问 U-Boot 环境；
    - 使用 /etc/swu_public.pem 校验签名；
    - 支持 HTTPS 下载；
    - 支持 raw RSA 签名；
    - 打开 Web 服务器和 mongoose。

#### 12.3.1 配置是怎么被安装进镜像的（关键，容易看漏）


MYIR 的 swupdate_%.bbappend 只有 5 行，没有写 do_install：

    FILESEXTRAPATHS:prepend := "${THISDIR}/${BPN}:"
    SRC_URI += "file://defconfig"
    SRC_URI += "file://swu_public.pem"
    SRC_URI += "file://swupdate.cfg"
    DEPENDS:append = " gpgme"

defconfig 被上游 swupdate.inc 的 CONFIG/default 流程使用；
swupdate.cfg 和 swu_public.pem 真正被安装到 /etc/ 的动作，来自
meta-swupdate-imx/recipes-support/swupdate/swupdate_%.bbappend：

    do_install:append() {
        install -m 644 ${WORKDIR}/sources-unpack/swupdate.cfg ${D}${sysconfdir}/swupdate.cfg
        install -m 644 ${WORKDIR}/sources-unpack/swu_public.pem ${D}${sysconfdir}/swu_public.pem
        ...
    }

三个 layer 的 collection 优先级：

    meta-myir-bsp (fsl-bsp-release)       = 8
    meta-swupdate-imx (meta-swupdate-ad)  = 7
    meta-swupdate (swupdate)              = 6

bbappend 按优先级从低到高应用；MYIR 的 FILESEXTRAPATHS 指向
recipes-myir/swupdate/swupdate/，且优先级最高，因此 SRC_URI 中重复的
file://swupdate.cfg 和 file://swu_public.pem 最终解析/解包成 MYIR 的
版本，meta-swupdate-imx 的 do_install:append 就把 MYIR 的配置安装进
镜像。这是“同名文件借壳安装”，能用但很依赖路径/layer 优先级/解包
顺序，是一种脆弱的实现方式；如果要修正，可改为不同文件名 +
显式 do_install（见 15.11.4）。

#### 12.3.2 defconfig 的中间变化（不要只看 HEAD）


    8c22911f8a：初始 defconfig 把 HASH_VERIFY / SIGNED_IMAGES /
                ENCRYPTED_IMAGES 三个选项写成 not set；
    db3cb7b1c5：把这三项改成 =y（开启签名/哈希/加密校验）；
    f0b711ad11：把 SIGALG_RAWRSA 改为 =y，并新增 DOWNLOAD_SSL=y；
    922e0f02a3：没有改 swupdate 配置，只改 cst。

因此当前 HEAD 是“开启校验”的状态；如果你只按中间某个提交复现，
会得到关闭校验的 SWUpdate。另需注意 defconfig 第 15 行仍是
`# CONFIG_CURL_SSL is not set`，而后面有 CONFIG_DOWNLOAD_SSL=y；
不同 SWUpdate 版本的 kconfig 依赖可能不同，构建后要检查生成的 .config。

### 12.4 board-info 与 OTA 状态


board-info 安装：

    /etc/board_part_info.conf
    /etc/hwrevision
    /etc/sw-versions
    /etc/myir-swupdate.sh
    ${systemd_system_unitdir}/myir-swupdate.service（usrmerge 下通常是 /usr/lib/systemd/system/）

myir-swupdate.sh 做三件事：

    1. 从 /proc/cmdline 解析当前 rootfs 分区；
    2. 根据当前 rootfs 设备修正 /etc/fw_env.config；
    3. 根据当前 rootfs 是 A 还是 B，生成
       /etc/swupdate/conf.d/99-myir-swupdate.conf。

伪代码：

    current_rootfs=$(sed -n 's/.*root=\([^ ]*\).*/\1/p' /proc/cmdline)

    if current_rootfs 是 /dev/mmcblkXpN:
        bootdev=/dev/mmcblkX
        修正 /etc/fw_env.config

    if part_num == ROOTFS_A_PART:
        SWUPDATE_ARGS="... -e stable,dualA_to_dualB"
    elif part_num == ROOTFS_B_PART:
        SWUPDATE_ARGS="... -e stable,dualB_to_dualA"

当前脚本中的 URL 是硬编码的示例：

    http://192.168.40.241/myir_1.0_LF_v6.12.49_2.1.0_singlecopy_emmc_image_20260415_sign.swu

实际项目必须改成自己的服务器地址、镜像名和版本。文件名里的
2.1.0 和本 BSP 的 2.2.0 不一致，说明这只是测试地址/测试包，不要原样
带到产品。

#### 12.4.1 服务启动和脚本细节（当前 HEAD）


    - myir-swupdate.service 的 ExecStart=/etc/myir-swupdate.sh，
      但没有 Type=oneshot，且只 After=systemd-journald.service；
    - swupdate.service 由 meta-swupdate 安装并默认 enable（上游
      SYSTEMD_AUTO_ENABLE 默认 enable），它启动 swupdate.sh，
      swupdate.sh 会依次 source /etc/swupdate/conf.d 下所有文件；
    - myir-swupdate.service 与 swupdate.service 之间没有 Before/After
      关系：如果 swupdate.service 先启动，就可能在 99-myir-swupdate.conf
      生成之前读到空的 SWUPDATE_ARGS，导致升级参数不对或不启动；
      建议加 Before=swupdate.service 或在 swupdate.service 上加 After；
    - myir-swupdate.sh 用 #!/bin/sh 但用了 [[ ... =~ ]]、local，属于
      bash 语法；镜像 /bin/sh 若是 busybox ash，可能运行失败；
    - 脚本只根据 /proc/cmdline 的 root= 判断分区号；若 root=PARTUUID=
      则 part_num 解析失败并 exit 1；
    - fw_env.config 修正函数里 grep -qF "/dev/mmcblk0" 是子串匹配，
      可能把 /dev/mmcblk0p2 误当成匹配；当前文件只写整设备名，通常
      没问题但不严谨；
    - sw-versions 当前三行 bootloader/rootfs/imx-boot 都是 1.0，
      swupdate.cfg 有 no-reinstalling = "1.0"，同版本重装会被拒绝；
    - myir-swupdate.sh 第 2 行 source /etc/board_part_info.conf，若
      board-info 未安装会报错并继续。

逐行分析见 15.13。

### 12.5 A/B 分区与 mount.sh 的配合


board_part_info.conf：

    EMMC_DEV=2
    SD_DEV=1
    ROOTFS_A_PART=2
    ROOTFS_B_PART=4

注意：EMMC_DEV/SD_DEV 目前只在 myir-swupdate.sh 里 echo，没有真正用于
拼设备路径；烧录脚本固定用 /dev/mmcblk0，mount.sh 也硬编码 mmcblk0
和 p1..p4，并没有读取 board_part_info.conf。如果设备号变化，要同步
四处（烧录脚本、mount.sh、myir-swupdate.sh、U-Boot 环境）。

分区布局：

    p1 bootA
    p2 rootfsA
    p3 bootB
    p4 rootfsB

U-Boot 环境变量 bootslot：

    dualA：当前从 A 槽启动
    dualB：当前从 B 槽启动

mount.sh：

    dualA 时忽略 p3、p4
    dualB 时忽略 p1、p2

这样 udev 不会把非当前槽的分区自动挂载。

### 12.6 fw_env.config 的偏移


    /dev/mmcblk0    0x700000    0x4000
    /dev/mmcblk0    0x704000    0x4000

两个环境变量备份区，大小各 0x4000。

注意：

    - 这些偏移必须和 U-Boot 的 ENV_OFFSET/ENV_SIZE 一致；
    - 如果分区表或 U-Boot 配置变了，这里也要改；
    - myir-swupdate.sh 会根据当前 rootfs 设备把 /dev/mmcblkX 改成正确的设备。

### 12.7 SWUpdate 镜像


meta-swupdate-imx 还提供：

    swupdate-image%.bbappend

它设置：

    IMAGE_INSTALL = "base-files base-passwd busybox mtd-utils ... swupdate swupdate-www ..."
    IMAGE_FSTYPES = "ext4.gz.u-boot ext4 cpio.gz.u-boot"

这是 SWUpdate 恢复镜像/升级镜像的模板，不是主 rootfs。

### 12.8 OTA 注意事项


    - swu_public.pem 是公钥，私钥不能放进镜像；
    - SWUpdate 的签名算法要和打包脚本一致；
    - A/B 切换依赖 U-Boot 的 bootslot、bootcount、upgrade_available 等变量；
    - mount.sh 只解决自动挂载问题，不负责切换 bootslot；
    - 固定 IP 和镜像名只是示例，必须参数化；
    - 量产后要处理回滚、电源掉电、升级失败重试。


## 十三、第 10 步：编译和验证


### 13.1 初始化环境


    cd ~/project/imx

    EULA=1 \
    DISTRO=fsl-imx-xwayland \
    MACHINE=myd-lmx9x-11x11 \
    source ./myir-setup-release.sh -b build-lmx9x

### 13.2 查看 layer 和 recipe


    bitbake-layers show-layers
    bitbake-layers show-recipes | grep -E "myir|imx-image|swupdate"
    bitbake-layers show-appends | grep -E "systemd|udev|psplash|swupdate"

### 13.3 查看变量


    bitbake -e myir-image-emmc | grep -E "^MACHINE=|^DISTRO=|^IMAGE_INSTALL=|^IMAGE_FEATURES="
    bitbake -e virtual/kernel | grep -E "^SRC_URI=|^SRCREV=|^KERNEL_DEVICETREE="
    bitbake -e u-boot-imx | grep -E "^SRC_URI=|^SRCREV=|^UBOOT_CONFIG="

### 13.4 编译


    bitbake myir-image-emmc

    # 只编译 bootloader
    bitbake imx-boot

    # 只编译内核
    bitbake virtual/kernel

    # 编译 burn 镜像
    bitbake myir-image-burn

### 13.5 查看产物


    ls -l tmp/deploy/images/myd-lmx9x-11x11/

重点文件：

    imx-boot
    myir-image-emmc-myd-lmx9x-11x11.rootfs.ext4
    myir-image-emmc-myd-lmx9x-11x11.rootfs.tar.bz2
    myir-image-burn-myd-lmx9x-11x11.rootfs.ext4
    myd-lmx9x-11x11*.dtb
    Image

### 13.6 上板检查


    # 查看机器型号
    cat /proc/device-tree/model

    # 查看分区
    lsblk
    cat /proc/cmdline

    # 查看 U-Boot 环境
    fw_printenv
    fw_printenv bootslot

    # 查看 systemd 看门狗
    systemctl show | grep -i watchdog

    # 查看 NTP
    timedatectl
    cat /etc/systemd/timesyncd.conf

    # 查看触摸屏
    ls -l /dev/input/touchscreen0

    # 查看 SWUpdate
    systemctl status myir-swupdate.service
    cat /etc/swupdate/conf.d/99-myir-swupdate.conf

### 13.7 常见问题


问题：bitbake 报 BBFILE_COLLECTIONS 重复
原因：同时加入了 meta-imx 和 meta-myir。
处理：只保留一套。

问题：MACHINE 找不到
原因：machine conf 不在已加入的 layer 中，或文件名拼错。
处理：bitbake-layers show-layers 检查路径。

问题：KERNEL_DEVICETREE 找不到
原因：kernel 仓库中没有对应 DTB，或路径前缀不对。
处理：检查 kernel 源码 arch/arm64/boot/dts/freescale/myir/。

问题：fw_printenv 找不到环境
原因：fw_env.config 偏移不对，或 libubootenv 默认环境文件不匹配。
处理：检查 /etc/fw_env.config 和 u-boot-imx-initial-env。

问题：secure-boot 打开后编译失败
原因：CST 工具、密钥、CSF 文件或 kernel container 依赖不完整。
处理：先 bitbake cst-signing-tools，再 bitbake imx-boot -c cleansstate。

问题：source setup 脚本后 local.conf 改动丢失
原因：脚本从 local.conf.org 恢复。
处理：检查 local.conf.org；如需长期保留配置，应放到 machine/distro
      conf、local.conf.org 或 site.conf。

问题：文件权限/模式出现大量 100644 -> 100755 差异
原因：MYIR 仓库历史中部分提交改了文件模式。
处理：分析时把这类 mode change 归为噪音；git diff --summary 可单独看。

## 十四、38 个 commit 逐提交分析台账


### 14.0 本章使用说明与统计口径


本章按时间顺序记录 meta-myir 的全部历史：

    第 1 个提交：b7ebc3e3bb（2026-03-06）INIT，根提交
    第 2~38 个提交：b7ebc3bb..922e0f02a3 之间的 37 个功能/修复提交

每个提交给出：
    1) 目的与背景；
    2) 文件清单（状态、增/删行数，删除文件会逐条列出）；
    3) 关键 hunk 与代码逻辑；
    4) 与官方仓库的对应关系/同步落点分析；
    5) 坑点和对后续的影响。

注意统计方法：

    - 文件状态按 `git diff-tree -r -M` 识别 rename：
      Rxxx 的文件不要重复计为 A + D；
    - 二进制文件 numstat 是 `-`，用 (binary) 标出；
    - 删除的 63 个官方 machine 在 6061194346 中逐条列出；
    - 本章（第 14 章）与第 16 章的 140 文件总表口径不同：
        第 14 章 = 每个提交自身改了什么；
        第 16 章 = INIT..HEAD 的最终净差异（A70/D63/M7）。

一个快速注意点：本章中经常出现 “meta-myir-bsp/...”，对应到官方仓库
时通常换算为 “meta-imx/meta-imx-bsp/...”；板级 machine/include 的
官方母本在 meta-freescale（见 4.9、6.4 节）。分析时不要把 meta-myir
的目录名直接当成官方目录名。


### 14.1 b7ebc3e3bb（2026-03-06）INIT:copy meta-imx to meta-myir with imx/walnascar-6.12.49-2.2.


目的与理解：
    把官方 meta-imx tag rel_imx_6.12.49_2.2.0（commit
    1cfbbb8f9ce1d6071775ea6083b79d98597c8206）整体复制为 meta-myir，
    路径 meta-imx-* -> meta-myir-*，README/SCR 等文本前缀同步改名，
    setup 脚本改名为 tools/myir-setup-release.sh。
    INIT 是新的根提交，没有保留 NXP 的 git 父提交。

文件清单：
    707 个文件全部标记为 A（相对空仓库），其中按层：
        meta-myir-bsp 413、meta-myir-sdk 227、meta-myir-ml 40、
        meta-myir-v2x 11、meta-myir-cockpit 8、tools 3、
        非 layer 文件 5（含 .sourcegraph/ignore）
    文件模式：697 个 100644、8 个 100755、2 个 120000(symlink)
    相对官方 tag 的内容差异：10 个 blob
    文件名差异：tools/imx-setup-release.sh -> tools/myir-setup-release.sh

关键 hunk（相对官方 tag）：
    1) README.md：仓库名、layer 名 meta-imx-* -> meta-myir-*
    2) SCR-6.12.49-2.2.0.txt：3 处 Patch Location 前缀改名
    3) imx-seco v2x patch：注释中的 patches 前缀
    4) imx-gpu-viv-6-overrides.inc：注释中的 meta-myir
    5) meta-myir-cockpit/README：hook_in_layer 示例路径
    6) meta-myir-cockpit/conf/layer.conf：collection 等改名
    7) meta-myir-v2x/README：BBLAYERS/BBMASK 示例路径
    8) meta-myir-v2x/conf/layer.conf：BBMASK 路径改名
    9) tools/myir-setup-release.sh：路径/层名/FSL_EULA_FILE 改名
   10) tools/setup-utils.sh：注释示例路径

与官方仓库的对应关系（分析）：
    INIT 的改名动作全部属于机械复制改名，不是功能改动；官方
    meta-imx 的目录名、collection、脚本名、EULA 路径都保持原样。
    唯一的后续功能性补充是 8c22911f8a 在官方
    tools/imx-setup-release.sh 末尾加的 8 行 SWUpdate layer。

坑点/影响：
    - 根提交切断了与官方 git 历史的联系，不能直接 merge NXP 更新；
    - 63 个官方 machine 删除在下一个提交 6061194346 才发生；
    - 10 个差异绝大多数是文本/注释/collection，不含功能；
    - LICENSE.txt 和 SBOM-NXP.spdx.json 在 INIT 时完全未改。


### 14.2 6061194346（2026-03-10）FEAT: add myd-lmx9x machine


commit：60611943469093810e85e442e7e0b9de7bd3bcd1

目的与背景：
    这是 INIT 之后的第一个功能提交。目的：把仓库从“官方 meta-imx 副本”
    改成 MYIR 的单板 BSP 仓库：删除 63 个官方 machine conf，新增 MYIR 的
    i.MX93 板级 include 和 machine conf，并先把 U-Boot/Kernel 的 SRCREV
    临时改为 ${AUTOREV}，以便开发时跟着上游分支拉取最新源码。

    新增的两个文件当时还叫：
        meta-myir-bsp/conf/machine/include/myir-imx93-evk.inc（57 行）
        meta-myir-bsp/conf/machine/myd-lmx9x.conf（30 行）

    它们不是从零写的，参照：
        meta-freescale/conf/machine/include/imx93-evk.inc
        meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf
        meta-freescale/conf/machine/include/imx-base.inc
        meta-freescale/conf/machine/include/arm/armv8-2a/tune-cortexa55.inc

文件清单（状态  增/删行  路径）：
  D     +0/-30  meta-myir-bsp/conf/machine/imx6dlsabresd.conf
  D     +0/-62  meta-myir-bsp/conf/machine/imx6qpdlsolox.conf
  D     +0/-26  meta-myir-bsp/conf/machine/imx6qpsabresd.conf
  D     +0/-29  meta-myir-bsp/conf/machine/imx6qsabresd.conf
  D     +0/-26  meta-myir-bsp/conf/machine/imx6solosabresd.conf
  D     +0/-89  meta-myir-bsp/conf/machine/imx6ul7d.conf
  D     +0/-25  meta-myir-bsp/conf/machine/imx6ul9x9evk.conf
  D     +0/-32  meta-myir-bsp/conf/machine/imx6ull14x14evk.conf
  D     +0/-26  meta-myir-bsp/conf/machine/imx6ull9x9evk.conf
  D     +0/-3  meta-myir-bsp/conf/machine/imx6ulz14x14evk.conf
  D     +0/-31  meta-myir-bsp/conf/machine/imx7d12x12lpddr3arm2.conf
  D     +0/-8  meta-myir-bsp/conf/machine/imx8dxla1-ddr3l-evk.conf
  D     +0/-8  meta-myir-bsp/conf/machine/imx8dxla1-lpddr4-evk.conf
  D     +0/-8  meta-myir-bsp/conf/machine/imx8dxlb0-ddr3l-evk.conf
  D     +0/-8  meta-myir-bsp/conf/machine/imx8dxlb0-fips-lpddr4-evk.conf
  D     +0/-8  meta-myir-bsp/conf/machine/imx8dxlb0-lpddr4-evk.conf
  D     +0/-11  meta-myir-bsp/conf/machine/imx8dxlevk.conf
  D     +0/-4  meta-myir-bsp/conf/machine/imx8dxmek.conf
  D     +0/-24  meta-myir-bsp/conf/machine/imx8mm-ddr4-ab2.conf
  D     +0/-22  meta-myir-bsp/conf/machine/imx8mm-lpddr4-ab2.conf
  D     +0/-29  meta-myir-bsp/conf/machine/imx8mmevk.conf
  D     +0/-19  meta-myir-bsp/conf/machine/imx8mn-ddr4-ab2.conf
  D     +0/-19  meta-myir-bsp/conf/machine/imx8mn-lpddr4-ab2.conf
  D     +0/-3  meta-myir-bsp/conf/machine/imx8mnddr3levk.conf
  D     +0/-30  meta-myir-bsp/conf/machine/imx8mnevk.conf
  D     +0/-17  meta-myir-bsp/conf/machine/imx8mnul-ddr3l-ab2.conf
  D     +0/-46  meta-myir-bsp/conf/machine/imx8mp-lpddr4-frdm.conf
  D     +0/-31  meta-myir-bsp/conf/machine/imx8mp-lpddr4-ndm.conf
  D     +0/-39  meta-myir-bsp/conf/machine/imx8mp-navq.conf
  D     +0/-31  meta-myir-bsp/conf/machine/imx8mpevk.conf
  D     +0/-48  meta-myir-bsp/conf/machine/imx8mpul-lpddr4-evk.conf
  D     +0/-14  meta-myir-bsp/conf/machine/imx8mqevk.conf
  D     +0/-41  meta-myir-bsp/conf/machine/imx8qmddr4arm2.conf
  D     +0/-47  meta-myir-bsp/conf/machine/imx8qmlpddr4arm2.conf
  D     +0/-22  meta-myir-bsp/conf/machine/imx8qmmek.conf
  D     +0/-11  meta-myir-bsp/conf/machine/imx8qxp-b0-mek.conf
  D     +0/-7  meta-myir-bsp/conf/machine/imx8qxpc0lpddr4arm2.conf
  D     +0/-30  meta-myir-bsp/conf/machine/imx8qxpc0mek.conf
  D     +0/-48  meta-myir-bsp/conf/machine/imx8qxplpddr4arm2.conf
  D     +0/-4  meta-myir-bsp/conf/machine/imx8qxpmek.conf
  D     +0/-25  meta-myir-bsp/conf/machine/imx8ulp-9x9-lpddr4x-evk.conf
  D     +0/-28  meta-myir-bsp/conf/machine/imx8ulpevk.conf
  D     +0/-38  meta-myir-bsp/conf/machine/imx91-11x11-lpddr4-evk.conf
  D     +0/-33  meta-myir-bsp/conf/machine/imx91-11x11-lpddr4-frdm-imx91s.conf
  D     +0/-27  meta-myir-bsp/conf/machine/imx91-11x11-lpddr4-frdm.conf
  D     +0/-36  meta-myir-bsp/conf/machine/imx91-9x9-lpddr4-qsb.conf
  D     +0/-41  meta-myir-bsp/conf/machine/imx91evk.conf
  D     +0/-29  meta-myir-bsp/conf/machine/imx93-11x11-lpddr4x-frdm.conf
  D     +0/-42  meta-myir-bsp/conf/machine/imx93-11x11-lpddr4x-pf0900-evk.conf
  D     +0/-76  meta-myir-bsp/conf/machine/imx93evk.conf
  D     +0/-23  meta-myir-bsp/conf/machine/imx943-15x15-lpddr4-evk.conf
  D     +0/-23  meta-myir-bsp/conf/machine/imx943-19x19-lpddr4-evk.conf
  D     +0/-23  meta-myir-bsp/conf/machine/imx943-19x19-lpddr5-evk.conf
  D     +0/-20  meta-myir-bsp/conf/machine/imx943evk.conf
  D     +0/-97  meta-myir-bsp/conf/machine/imx95-15x15-lpddr4x-evk.conf
  D     +0/-49  meta-myir-bsp/conf/machine/imx95-15x15-lpddr4x-frdm.conf
  D     +0/-106  meta-myir-bsp/conf/machine/imx95-19x19-lpddr5-evk.conf
  D     +0/-73  meta-myir-bsp/conf/machine/imx95-19x19-verdin.conf
  D     +0/-10  meta-myir-bsp/conf/machine/imx95-a1-15x15-lpddr4x-evk.conf
  D     +0/-10  meta-myir-bsp/conf/machine/imx95-a1-19x19-lpddr5-evk.conf
  D     +0/-10  meta-myir-bsp/conf/machine/imx95-a1-19x19-verdin.conf
  D     +0/-18  meta-myir-bsp/conf/machine/imx95a1evk.conf
  D     +0/-75  meta-myir-bsp/conf/machine/imx95evk.conf
  A     +57/-0  meta-myir-bsp/conf/machine/include/myir-imx93-evk.inc
  A     +30/-0  meta-myir-bsp/conf/machine/myd-lmx9x.conf
  M     +2/-1  meta-myir-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
  M     +2/-1  meta-myir-bsp/recipes-kernel/linux/linux-imx_6.12.bb

关键 hunk 与逻辑：
    1) 删除的 63 个文件全部位于 conf/machine/，涵盖 i.MX6/6UL/6ULL/7D/
       8DXL/8MM/8MN/8MP/8MQ/8QM/8QXP/8ULP/91/93/943/95，包括官方的
       imx93evk.conf 以及 imx93-11x11-lpddr4x-frdm.conf 等。完整列表见
       本节的“文件清单”。

    2) 新增 myir-imx93-evk.inc：
       - MACHINEOVERRIDES =. "mx93:"
       - require imx-base.inc 和 tune-cortexa55.inc
       - MACHINE_FEATURES += "pci wifi "
       - :append:use-nxp-bsp 加 " optee jailhouse  dpdk "
       - MACHINE_FIRMWARE:append:use-nxp-bsp = " "（仅追加空格，
         并不能删除 NXP 默认的 ethos-u-firmware；要用 :remove）
       - 保留 imx93 的 bootloader、UBOOT_SUFFIX、SPL_BINARY、ATF_PLATFORM
       - 定义 sd_1g/sd_2g 两个 UBOOT_CONFIG
       - IMXBOOT_TARGETS 条件识别 sd/sd_1g/sd_2g/ecc/fspi
       - IMXBOOT_TARGETS_SD/ECC/FSPI、IMX_BOOT_SOC_TARGET=iMX9、
         IMX_BOOT_SEEK=32、SERIAL_CONSOLES=115200;ttyLP0
       - IMX_DEFAULT_BSP = "nxp"

    3) 新增 myd-lmx9x.conf：
       - require include/myir-imx93-evk.inc
       - KERNEL_DEVICETREE_BASENAME = "myd-imx93-11x11"
       - 当时只追加 -rgb.dtb，KERNEL_DEVICETREE 主列表来自 include
       - UBOOT_DTB_NAME = "myd-lmx93x-11x11"
       - UBOOT_CONFIG ??= "sd_1g"
       - DDR_FIRMWARE_NAME 四个 lpddr4 训练固件
       - WKS_FILE_DEPENDS 加 imx-m33-demos
       - IMAGE_BOOT_FILES 加 5 个 mcore-demos 文件

    4) U-Boot/Kernel 临时改 AUTOREV：
       - u-boot-imx-common_2025.04.inc: 注释官方 SRCREV，改 ${AUTOREV}
       - linux-imx_6.12.bb: 注释官方 SRCREV，改 ${AUTOREV}
       这是开发期临时做法，后续会被固定的 MYIR commit 取代。

与官方仓库的对应关系（分析）：
    63 个 machine 删除属于 MYIR 精简仓库行为，不是功能改动，分析时
    不应算作板级适配。该提交真正新增的是两个板级文件：
        myir-lmx9x-evk.inc   —— 对应官方 meta-freescale 的 imx93-evk.inc；
        myd-lmx9x-11x11.conf —— 对应官方 imx93-11x11-lpddr4x-evk.conf。
    该提交把 U-Boot/Kernel 改为 ${AUTOREV} 只是开发期临时写法，后续
    33dd334c27 / 78ba402379 才固定为 MYIR 仓库的 SRCREV。

坑点/影响：
    - 删除其他板 machine 对你“跟随官方更新”的目标是有害的，会导致新板
      和官方 machine 修复缺失；
    - ${AUTOREV} 破坏可复现构建；
    - 新增 machine conf 和 include 的文件模式是 100755（从旧脚本带过来的
      可执行位），新分支应为 100644；
    - 文件名第一版还是 myd-lmx9x / myir-imx93-evk，下一提交马上又改名，
      如果逐提交复现会遇到一次无意义的 rename，可合并处理。

### 14.3 dc3062a4d9（2026-03-11）FEAT: add myd-lmx9x-11x11 machine


commit：dc3062a4d9a5db09d772ebde8695585a1c208e1b

目的与背景：
    把第一版临时名字定稿：myir-imx93-evk.inc 改名为 myir-lmx9x-evk.inc，
    myd-lmx9x.conf 改名为 myd-lmx9x-11x11.conf，并修正 machine/include
    的职责划分；同时修改 Kernel recipe 的 defconfig 变量和源地址。

    提交后 board 名称正式变成 myd-lmx9x-11x11，和后续所有镜像名、
    recipe 文件名、脚本名（burn_emmc_myd-lmx9x-11x11.sh）一致。

文件清单（状态  增/删行  路径）：
  R073  +3/-12  meta-myir-bsp/conf/machine/include/myir-imx93-evk.inc
                         -> meta-myir-bsp/conf/machine/include/myir-lmx9x-evk.inc
  R061  +10/-4  meta-myir-bsp/conf/machine/myd-lmx9x.conf
                         -> meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf
  M     +3/-3  meta-myir-bsp/recipes-kernel/linux/linux-imx_6.12.bb

关键 hunk 与逻辑：
    1) include 改名并瘦身（15 行变化）：
       - 删除 include 里的 KERNEL_DEVICETREE 和 UBOOT_DTB_NAME
         （改由 machine conf 定义，避免板级和 SoC 级重复）
       - 删除 include 里的 UBOOT_CONFIG[sd_1g]/[sd_2g] 定义
         （改由 machine conf 定义）
       - IMXBOOT_TARGETS 去掉 ecc/fspi 条件，只保留 sd/sd_1g/sd_2g

    2) machine 改名并补全（14 行变化）：
       - require include/myir-lmx9x-evk.inc
       - KERNEL_DEVICETREE_BASENAME = "myd-lmx9x-11x11"
       - 增加 IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"
       - KERNEL_DEVICETREE 追加 base.dtb 和 -lvds.dtb（此时还没有 -hdmi）
       - UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"
       - 定义 UBOOT_CONFIG[sd_1g]/[sd_2g] 为
         ${KERNEL_DEVICETREE_BASENAME}_1g_defconfig,sdcard 和 _2g_defconfig,sdcard
       - UBOOT_CONFIG ??= "sd_1g"

    3) linux-imx_6.12.bb（3 行变化）：
       - LINUX_IMX_SRC 临时从 github.com/nxp-imx/linux-imx.git 改成
         git://bgithub.xyz/nxp-imx/linux-imx.git（一个 GitHub 镜像/代理）
       - IMX_KERNEL_CONFIG_AARCH32/AARCH64 从 = 改成 ?=，
         让 machine 的 IMX_KERNEL_CONFIG_AARCH64 能生效

与官方仓库的对应关系（分析）：
    分析/对照时应以最终版的 include + machine 命名为准；
    关键功能点是：
      1) 把 meta-imx/meta-imx-bsp/recipes-kernel/linux/linux-imx_6.12.bb
         的 IMX_KERNEL_CONFIG_AARCH32/AARCH64 从 = 改成 ?=；
      2) 不要移植 bgithub.xyz 镜像；
      3) board conf 的 DTB 列表在后续 eb10420cd5 才补 -hdmi，
         按最终版直接写全或在对应提交再补均可。

坑点/影响：
    - bgithub.xyz 是临时代理地址，官方公开仓库仍是 github.com/nxp-imx；
    - 这个 commit 让两个文件保留了 100644->100644 没变（rename 不改模式），
      但之前 100755 的 machine/include 模式仍带过来；
    - `?=` 是条件赋值（变量在本行尚未定义才赋值，区别于 ??= 的延迟默认值），作用是给 machine
      留出覆盖机会。

### 14.4 0ab6860308（2026-03-13）FEAT: add myir-image-core


commit：0ab6860308638bcfca05a32cf9e9f547b7db0b09

目的与背景：
    新增 MYIR 主镜像 recipe 的第一版 myir-image-core.bb（49 行），
    以官方 imx-image-core.bb 为模板改造；同时从 machine 的
    IMAGE_BOOT_FILES 移除两个不再需要的 M33 demo。

    这是 MYIR 主 rootfs 的起点。后续提交不断往 IMAGE_INSTALL 里加包，
    并在 55da5976e3 改名为 myir-image-emmc.bb。

文件清单（状态  增/删行  路径）：
  M     +0/-2  meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf
  A     +49/-0  meta-myir-sdk/recipes-fsl/images/myir-image-core.bb

关键 hunk 与逻辑：
    1) 新增 myir-image-core.bb（相对官方 imx-image-core.bb）：
       - Copyright 改为 2018-2026 MYIR
       - IMAGE_FEATURES 删除 package-management，增加 tools-testapps
       - IMAGE_INSTALL 删除 imx-test、${DOCKER}
       - 新增 v4l-utils、tcpdump
       - 暂时保留 CLINFO/DOCKER 变量定义（DOCKER 虽定义但不再安装）
       - export IMAGE_BASENAME = "myir-image-core"
       - 没有加 myir 私有包，后续提交逐项增加

    2) machine 中的 IMAGE_BOOT_FILES 删除：
       - mcore-demos/imx93-11x11-evk_m33_TCM_low_power_wakeword.bin
       - mcore-demos/imx93-11x11-evk_m33_TCM_power_mode_switch.bin
       保留 rpmsg pingpong、str_echo、sai_low_power_audio 三个。

与官方仓库的对应关系（分析）：
    落点：meta-imx/meta-imx-sdk/recipes-fsl/images/myir-image-emmc.bb
    （按最终版；若坚持逐提交复现，可先建 myir-image-core.bb，
    在 55da 再 rename）。machine 中 IMAGE_BOOT_FILES 的最终内容是
    3 个 mcore-demos 文件，去掉两条。

坑点/影响：
    - 去掉 ${DOCKER} 但保留 DOCKER 变量定义，容易误以为镜像还会带 docker；
    - 去掉了 package-management feature，但官方 setup 脚本会在 local.conf
      里加 EXTRA_IMAGE_FEATURES += "package-management"，最终是否带包管理
      要同时看 local.conf；
    - 新文件模式是 100755，普通 .bb 应该是 100644。

### 14.5 ae1f7cba65（2026-03-13）FIX: remove connman


commit：ae1f7cba65277a593d7ea2c74a4283b893b1538d

目的与背景：
    通过 packagegroup-core-tools-testapps.bbappend，移除 testapps
    packagegroup 里的 connman、connman-tools、connman-tests、
    connman-client，避免和 MYIR 自己的网络管理方式冲突。

文件清单（状态  增/删行  路径）：
  A     +1/-0  meta-myir-bsp/recipes-core/packagegroups/packagegroup-core-tools-testapps.bbappend

关键 hunk 与逻辑：
    新增 1 行 bbappend（末尾没有换行）：

        RDEPENDS:${PN}:remove = "connman connman-tools connman-tests connman-client"

    注意 :remove 删除的是 RDEPENDS 里的包名，不是删除 recipe 文件；
    connman recipe 本身仍在 meta-openembedded 中，只是不会由这个
    packagegroup 拉进镜像。

与官方仓库的对应关系（分析）：
    落点：meta-imx/meta-imx-bsp/recipes-core/packagegroups/
    packagegroup-core-tools-testapps.bbappend。
    建议补一个结尾换行，并确认没有其他 packagegroup/image 仍直接
    RDEPENDS connman。

坑点/影响：
    - 只影响 packagegroup-core-tools-testapps；如果镜像通过其他方式
      （例如 IMAGE_INSTALL += "connman" 或 connman-conf）引入，仍会安装；
    - 没有删除 connman-conf 的配置，需另外检查是否残留 /etc 配置。

### 14.6 d6ded9302e（2026-03-16）FEAT: add libubootenv for fw_setenv and fw_printenv


commit：d6ded9302e31fdaeca62bab996f6b7fff81d7ddd

目的与背景：
    让镜像具备 fw_printenv/fw_setenv 及正确的 U-Boot 环境文件位置：
    1) 给 libubootenv 打 patch，把默认环境文件名改为 u-boot-imx-initial-env；
    2) 新建 uboot-env recipe，安装 /etc/fw_env.config（按 MACHINE 选文件）；
    3) 镜像安装 u-boot-imx-env、libubootenv、libubootenv-bin、uboot-env。

文件清单（状态  增/删行  路径）：
  A     +25/-0  meta-myir-bsp/recipes-bsp/libubootenv/files/0001-FEAT-change-default-env-file-to-etc-u-boot-imx-initi.patch
  A     +4/-0  meta-myir-bsp/recipes-bsp/libubootenv/libubootenv_%.bbappend
  A     +2/-0  meta-myir-bsp/recipes-bsp/uboot-env/files/fw_env.config.myd-lmx9x-11x11
  A     +20/-0  meta-myir-bsp/recipes-bsp/uboot-env/uboot-env.bb
  M     +4/-0  meta-myir-sdk/recipes-fsl/images/myir-image-core.bb

关键 hunk 与逻辑：
    1) libubootenv_%.bbappend（4 行）：
       FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
       SRC_URI += "file://0001-FEAT-change-default-env-file-to-etc-u-boot-imx-initi.patch"

    2) 补丁只改 src/fw_printenv.c 一行：
       -#define DEFAULT_ENV_FILE "/etc/u-boot-initial-env"
       +#define DEFAULT_ENV_FILE "/etc/u-boot-imx-initial-env"
       因为 u-boot-imx recipe 的 UBOOT_INITIAL_ENV 默认是
       ${PN}-initial-env = u-boot-imx-initial-env，而 libubootenv 默认找
       不带 imx 前缀的文件。

    3) uboot-env.bb（20 行）：
       - SUMMARY 写成 "Myir tools V1.0.0"（复制粘贴痕迹）
       - LICENSE = MIT，LIC_FILES_CHKSUM 用 COMMON_LICENSE_DIR/MIT
       - inherit allarch
       - SRC_URI = "file://fw_env.config.${MACHINE};subdir=${BP}"
       - do_install 安装 ${sysconfdir}/fw_env.config
       - FILES:${PN} += "${sysconfdir}/fw_env.config"

    4) fw_env.config.myd-lmx9x-11x11（2 行）：
       /dev/mmcblk0    0x700000    0x4000
       /dev/mmcblk0    0x704000    0x4000
       两段都是 eMMC 上的 U-Boot 环境备份区，各 0x4000 字节。

    5) 镜像增加 4 个包：
       u-boot-imx-env、libubootenv、libubootenv-bin、uboot-env

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-bsp/libubootenv/、
    recipes-bsp/uboot-env/，以及主镜像的 IMAGE_INSTALL。
    uboot-env 的路径带 ${MACHINE}，当前只针对 myd-lmx9x-11x11；
    若未来多板，需要补 COMPATIBLE_MACHINE，
    或者至少把 inherit allarch 去掉/改成 PACKAGE_ARCH = "${MACHINE_ARCH}"
    （见坑点）。

坑点/影响：
    - uboot-env 用了 inherit allarch，但内容由 ${MACHINE} 决定，属于
      机器相关包。allarch 会让 PACKAGE_ARCH=all，存在跨 machine 复用
      sstate 包的风险；更稳妥是 PACKAGE_ARCH = "${MACHINE_ARCH}"，
      或者保留 allarch 时确认签名/任务哈希会因 MACHINE 变化。
    - 0x700000/0x704000 必须和 U-Boot 的 ENV_OFFSET/ENV_SIZE 对齐，
      改分区表或 U-Boot 配置时必须同步。
    - libubootenv patch 只改 fw_printenv.c，但 fw_setenv 通常和它共享
      默认路径宏定义，需要编译后在目标上确认两个工具的默认文件一致。
    - SUMMARY/DESCRIPTION 是模板残留，建议写准确。

### 14.7 517ccece96（2026-03-17）FEAT: psplash replace myir logo


commit：517ccece96ef31a74ff0999b87266ee57293fbc6

目的与背景：
    把 psplash 启动 logo 换成 MYIR 的 myir_logo.png。

文件清单（状态  增/删行  路径）：
  A     (binary) +-/--  meta-myir-bsp/recipes-core/psplash/files/myir_logo.png
  M     +1/-0  meta-myir-bsp/recipes-core/psplash/psplash_git.bbappend

关键 hunk 与逻辑：
    1) 新增二进制文件：
       meta-myir-bsp/recipes-core/psplash/files/myir_logo.png（20,635 字节）
    2) psplash_git.bbappend 新增一行：
       SPLASH_IMAGES = "file://myir_logo.png;outsuffix=default"
       同时文件模式从 100644 变成 100755（无意义变化）。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-core/psplash/。
    logo 文件用 100644；bbappend 保持 100644；SPLASH_IMAGES 这一行
    要确认当前 psplash recipe 的变量名和 outsuffix 用法一致。

坑点/影响：
    - binary 文件在 git 中也要注意不要误加执行位；
    - 该行是强赋值 SPLASH_IMAGES = ...，如果别的 layer 也改了这个变量，
      顺序会决定谁生效；
    - 仅换 logo 不影响背景，背景在 1bd36c6e44 单独改。

### 14.8 46baff4da5（2026-03-17）FEAT: add Asia/Shanghai to timezone


commit：46baff4da5daa243ed9ab6968825a5ec8aa8f281

目的与背景：
    设置默认时区 Asia/Shanghai，并在主镜像安装 tzdata 包。

文件清单（状态  增/删行  路径）：
  M     +3/-0  meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf
  M     +1/-0  meta-myir-sdk/recipes-fsl/images/myir-image-core.bb

关键 hunk 与逻辑：
    1) machine 增加：

       # Set time zone
       DEFAULT_TIMEZONE = "Asia/Shanghai"

    2) myir-image-core.bb 的 IMAGE_INSTALL 增加 tzdata。

    DEFAULT_TIMEZONE 通常由 base-files/tzdata 的配置逻辑用来设置
    /etc/localtime；只加 tzdata 不改 DEFAULT_TIMEZONE 不会自动变成上海，
    反过来只改 DEFAULT_TIMEZONE 没装 tzdata 也可能缺少时区数据。

与官方仓库的对应关系（分析）：
    落点：board machine conf + meta-imx-sdk 主镜像 recipe。
    如果按官方结构把 machine 放到 meta-freescale，则 DEFAULT_TIMEZONE
    属于 meta-freescale/conf/machine/myd-lmx9x-11x11.conf。

坑点/影响：
    - 只给主镜像加了 tzdata，burn 镜像没有加（burn 镜像也不需要完整时区）；
    - 时区名必须是 tzdata 中真实存在的路径，写 Asia/Shanghai 不要写成
      Asia/China 或 GMT+8。

### 14.9 55da5976e3（2026-03-18）FEAT: rename myir-image-core to myir-image-emmc


commit：55da5976e3c54a6a52ed80fd46fbc031428f6485

目的与背景：
    把 myir-image-core.bb 改名为 myir-image-emmc.bb，并把 IMAGE_BASENAME
    从 myir-image-core 改成 myir-image-emmc。此时镜像内容没有任何变化。

文件清单（状态  增/删行  路径）：
  R096  +1/-1  meta-myir-sdk/recipes-fsl/images/myir-image-core.bb
                         -> meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

关键 hunk 与逻辑：
    rename（相似度 96%）：

        myir-image-core.bb -> myir-image-emmc.bb
        -export IMAGE_BASENAME = "myir-image-core"
        +export IMAGE_BASENAME = "myir-image-emmc"

    产物前缀从 myir-image-core-myd-lmx9x-11x11 变为
    myir-image-emmc-myd-lmx9x-11x11。后续 myir-fac-burn.bb 的
    ROOTFS_IMAGE ?= "myir-image-emmc" 依赖这个名字。

与官方仓库的对应关系（分析）：
    可以直接创建最终的 meta-imx-sdk/recipes-fsl/images/myir-image-emmc.bb，
    不必先创建 core 再 rename；若逐提交学习则保留该 rename 即可。

坑点/影响：
    - 镜像名变了，旧脚本/文档里引用 myir-image-core 的地方都要同步；
    - IMAGE_BASENAME 是 export 的变量，删掉或写错会导致产物名退回默认
      （可能变成 recipe 文件名），检查 tmp/deploy/images/<machine>/。

### 14.10 90cc72ff5f（2026-03-19）FEAT: create touch software link to touchscreen0


commit：90cc72ff5f63ae3ad02c157fc480d3c709daa8ec

目的与背景：
    给触摸屏创建固定设备节点 /dev/input/touchscreen0，方便 Qt/LVGL/
    应用使用固定路径，而不是每次依赖不确定的 eventX。

文件清单（状态  增/删行  路径）：
  M     +10/-0  meta-myir-bsp/recipes-core/systemd/systemd_%.bbappend

关键 hunk 与逻辑：
    systemd_%.bbappend 增加 do_install:append：

        do_install:append () {
            if [ -e  ${D}${sysconfdir}/udev/rules.d/touchscreen.rules ]; then
                cat <<EOF >>${D}${sysconfdir}/udev/rules.d/touchscreen.rules
        SUBSYSTEM=="input", KERNEL=="event[0-9]*", ENV{ID_INPUT_TOUCHSCREEN}=="1", SYMLINK+="input/touchscreen0"
        EOF
            fi
        }

    同时 systemd_%.bbappend 文件模式从 100644 变成 100755（噪音）。
    规则含义：匹配 input 子系统下名称 event0/event1... 且 udev 标记为
    ID_INPUT_TOUCHSCREEN=1 的设备，创建 input/touchscreen0 软链接。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-core/systemd/systemd_%.bbappend。
    文件模式保持 100644。建议把该规则放到 systemd-conf 或独立的
    udev-rules recipe，而不是继续在 systemd do_install 里追加。

坑点/影响：
    - 只在 touchscreen.rules 已存在时才追加；如果目标 systemd 版本默认
      不再安装该文件，规则就会静默不生效；
    - 该规则是追加到现有文件末尾，不会去重；重复构建/重装是否会重复？
      do_install 每次从 clean 状态生成，通常不会重复，但若文件已包含
      同样规则会重复；
    - 如果系统里同时接了两个触摸屏，多个 eventX 都会抢同一个
      touchscreen0 软链接，最后创建者生效；
    - 路径中的 `${D}${sysconfdir}` 没加引号，路径含空格时会出问题（构建
      路径一般无空格，但建议加引号）。

### 14.11 0f2bc6d5ff（2026-03-19）FEAT:Add watchdog feeding parameters


commit：0f2bc6d5ff8666cf633558502b36f06363eac58d

目的与背景：
    打开 systemd 的硬件看门狗自动喂狗，默认超时 30 秒。

文件清单（状态  增/删行  路径）：
  M     +10/-0  meta-myir-bsp/recipes-core/systemd/systemd_%.bbappend

关键 hunk 与逻辑：
    systemd_%.bbappend 增加：

        WATCHDOG_RUNTIME_SEC ??= "30"

        do_install:append () {
            if [ -f "${D}${sysconfdir}/systemd/system.conf" ]; then
                sed -i -e 's/#RuntimeWatchdogSec=off/RuntimeWatchdogSec=${WATCHDOG_RUNTIME_SEC}/' \
                        "${D}${sysconfdir}/systemd/system.conf" || bbwarn "Failed to set RuntimeWatchdogSec"
            else
                bbwarn "system.conf not found in do_install, RuntimeWatchdogSec not set"
            fi
            ...
        }

    sed 只匹配 systemd 默认注释行 `#RuntimeWatchdogSec=off`，把占位替换成
    `RuntimeWatchdogSec=30`。如果 systemd 版本改了默认注释文本或配置格式，
    sed 会静默匹配不到（不过有 `|| bbwarn`，失败会打印 warning）。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-core/systemd/systemd_%.bbappend。
    推荐改成创建 drop-in：
    /etc/systemd/system.conf.d/10-watchdog.conf 中写
    [Manager] + RuntimeWatchdogSec=30，避免依赖 sed 匹配上游文本。

坑点/影响：
    - 看门狗一旦由 systemd 接管，用户态程序如果也打开 /dev/watchdog
      可能会冲突（同一 watchdog 只能有一个喂狗者，或需要特定驱动支持）；
    - 30 秒是否合理取决于系统启动/负载时最长的阻塞时间；
    - 只有 system.conf 存在时才改；如果构建中 system.conf 路径变了会
      只打印 warning 而不报错，容易漏掉；
    - 变量 `??=` 可被 local.conf 覆盖，但必须在解析前设置。

### 14.12 a63ff6e580（2026-03-19）FEAT: Add ts_lib,iperf3,alsa,serialcheck,modetest,sqlite3


commit：a63ff6e580d588465784d7ef27a6e3ad8c41b9d3

目的与背景：
    往主镜像添加调试/测试工具：tslib 全套、iperf3、alsa-utils、
    serialcheck、libdrm-tests、sqlite3。

文件清单（状态  增/删行  路径）：
  M     +10/-0  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

关键 hunk 与逻辑：
    myir-image-emmc.bb 的 IMAGE_INSTALL 增加 10 个包：

        tslib
        tslib-calibrate
        tslib-conf
        tslib-uinput
        tslib-tests
        iperf3
        alsa-utils
        serialcheck
        libdrm-tests
        sqlite3

    提交 title 写的是 “ts_lib,iperf3,alsa,serialcheck,modetest,sqlite3”，
    其中 modetest 实际由 libdrm-tests 包提供（不同版本包名/内容可能
    不同，需在目标 rootfs 检查 which modetest）。

与官方仓库的对应关系（分析）：
    落点：meta-imx-sdk/recipes-fsl/images/myir-image-emmc.bb。
    如果产品要裁剪，建议把这些测试包拆到单独的 packagegroup 或
    debug image，而不是全部进量产 rootfs。

坑点/影响：
    - tslib-conf 会和系统里的触摸屏配置配合，需确认 /etc/ts.conf 内容；
    - libdrm-tests 体积较大，量产前确认是否需要；
    - 只加包，没有检查这些包的运行时依赖（例如 alsa-utils 的混音器
      配置、sqlite3 的命令行等）。

### 14.13 2829900627（2026-03-19）FEAT:Add ppp package and ppp-quectel configuration


commit：282990062753e69abd6e64401b74b77f7821329a

目的与背景：
    新增 ppp-quectel recipe 及 Quectel EC20 4G 模块的 PPP 配置脚本，
    但本提交还没有把 ppp/ppp-quectel 加进主镜像（到 03837e82a1 才加）。

文件清单（状态  增/删行  路径）：
  A     +1/-0  meta-myir-bsp/recipes-myir/ppp-quectel/files/LICENSE
  A     +20/-0  meta-myir-bsp/recipes-myir/ppp-quectel/files/quectel-chat-connect
  A     +8/-0  meta-myir-bsp/recipes-myir/ppp-quectel/files/quectel-chat-disconnect
  A     +66/-0  meta-myir-bsp/recipes-myir/ppp-quectel/files/quectel-dial
  A     +26/-0  meta-myir-bsp/recipes-myir/ppp-quectel/ppp-quectel.bb

关键 hunk 与逻辑：
    新增 5 个文件：
        recipes-myir/ppp-quectel/ppp-quectel.bb（26 行）
        files/LICENSE（1 行，但内容写的是 LGPLv2）
        files/quectel-chat-connect（20 行）
        files/quectel-chat-disconnect（8 行）
        files/quectel-dial（66 行）

    recipe 要点：
        LICENSE = "MIT"
        LIC_FILES_CHKSUM = "file://LICENSE;md5=012014e923710289dc42fed1dfa3a267"
        RDEPENDS:${PN} = "ppp"
        SRC_URI 引入 LICENSE、quectel-dial、quectel-chat-connect、
        quectel-chat-disconnect，并加 subdir=${BP}
        do_install 创建 /etc/ppp/peers 和 /etc/ppp/chatscripts，
        安装三个脚本（0755），FILES:${PN} += "${sysconfdir}/ppp"

    脚本行为：
        quectel-dial：设备默认 /dev/ttyUSB3 115200，user card/password card，
            connect 用 chat -f /etc/ppp/chatscripts/quectel-chat-connect，
            disconnect 对应 chat-disconnect，日志 /var/log/quectel-dial.log，
            noauth/debug/logfile。
        quectel-chat-connect：AT 初始化，AT+CGDCONT=1,"IP","3gnet"，
            ATDT*99#，CONNECT；APN 需按运营商改。
        quectel-chat-disconnect：发送 +++ 三次退出数据模式。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/ppp-quectel/。
    这是一个比较通用的 recipe，MYIR 把它放在 recipes-myir/ppp-quectel/。
    注意 LICENSE 不一致（见坑点）。

坑点/影响：
    - LICENSE = MIT 但 LICENSE 文件内容是 “provided under the LGPLv2
      license”，license 声明与文本不一致，应统一并重算 md5；
    - files/LICENSE 和脚本模式是 100755，文本文件应为 100644；
    - 设备路径 /dev/ttyUSB3、APN 3gnet、账号 card/card 只是默认值，
      换模块/运营商必须改，否则拨号失败；
    - 没有安装 pppd 的 ip-up/ip-down 脚本或默认路由配置，依赖 ppp
      包自身默认脚本。

### 14.14 1371ccb530（2026-03-19）FEAT: set metric eth* 10 wlan0 20 ppp0 30


commit：1371ccb5303f23449cae735850b07c08ff6161c0

目的与背景：
    通过覆盖 poky 的 busybox udhcpc 默认脚本 simple.script，给 DHCP
    添加默认路由时设置不同优先级（metric）：以太网 10、wlan0 20、
    ppp0 30，保证多网卡同时在线时走有线优先。

文件清单（状态  增/删行  路径）：
  A     +99/-0  meta-myir-bsp/recipes-core/busybox/busybox/simple.script

关键 hunk 与逻辑：
    新增文件：

        meta-myir-bsp/recipes-core/busybox/busybox/simple.script（99 行）

    本提交没有修改 busybox_%.bbappend；生效机制是：
        official busybox_%.bbappend 已有
            FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
        poky busybox recipe 的 SRC_URI 中有 file://simple.script
        本层新文件与 poky 中的 simple.script 同名，layer 优先级
        fsl-bsp-release=8 > poky 的优先级，因此找到并安装本层版本。

    关键逻辑在 renew|bound 分支：

        metric=10
        case "$interface" in
            eth*)  metric=10 ;;
            wlan0) metric=20 ;;
            ppp0)  metric=30 ;;
        esac
        for i in $router ; do
            ip route add default via $i metric $metric dev $interface
            metric=$(($metric + 1))
        done

    同时保留原脚本的 deconfig、root_is_nfs、resolv.conf、resolvconf 处理，
    以及 /SBIN_DIR/ip 优先于 ifconfig/route 的逻辑。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-core/busybox/busybox/simple.script。
    由于官方 meta-imx-bsp 已有 busybox_%.bbappend 且带相同的
    FILESEXTRAPATHS，新增这个文件即可覆盖；但建议在 bbappend 里加注释，
    说明这是有意覆盖 poky 的 simple.script，避免以后被清理掉。

坑点/影响：
    - 依赖“同名文件 + FILESPATH 优先级”覆盖，不使用 SRC_URI:remove，
      可读性差；如果 poky 改了 simple.script 文件名/路径，覆盖失效；
    - 只有 udhcpc 使用这个脚本；如果系统用 dhcpcd/NetworkManager/
      systemd-networkd，不生效；
    - `metric` 只对 `ip route add default` 生效，且每次 DHCP renew 时
      先删除该接口默认路由再按 metric 添加；多条默认路由的实际选路还
      取决于内核和具体目的地址；
    - `case "$interface"` 只精确匹配 wlan0/ppp0，其他 wlan1/ppp1 归为
      默认 metric=10（和 eth 相同），如需扩展要改 case；
    - 脚本中新加的部分继承了原脚本的 /SBIN_DIR 占位替换机制，不能直接
      当普通 shell 脚本在主机上执行。

### 14.15 0a2252ecef（2026-03-19）FEAT: add ifup_wifi_sta and ifup_wifi_ap


commit：0a2252ecef05df0c4beaf094a5b196e77903264a

目的与背景：
    新增 auto-wifi recipe，提供 Wi-Fi STA（连接路由器）和 AP（热点 +
    DHCP + NAT）两套脚本以及 hostapd/udhcpd 配置，并在主镜像中安装
    auto-wifi 和 hostapd。

文件清单（状态  增/删行  路径）：
  A     +35/-0  meta-myir-bsp/recipes-myir/auto-wifi/auto-wifi.bb
  A     +5/-0  meta-myir-bsp/recipes-myir/auto-wifi/files/COPYING
  A     +60/-0  meta-myir-bsp/recipes-myir/auto-wifi/files/ifup_wifi_ap
  A     +109/-0  meta-myir-bsp/recipes-myir/auto-wifi/files/ifup_wifi_sta
  A     +3047/-0  meta-myir-bsp/recipes-myir/auto-wifi/files/myir_hostapd.conf
  A     +12/-0  meta-myir-bsp/recipes-myir/auto-wifi/files/myir_udhcpd.conf
  M     +2/-0  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

关键 hunk 与逻辑：
    新增 6 个文件：
        auto-wifi/auto-wifi.bb（35 行）
        files/COPYING（5 行）
        files/ifup_wifi_ap（60 行）
        files/ifup_wifi_sta（109 行）
        files/myir_hostapd.conf（3047 行）
        files/myir_udhcpd.conf（12 行）
    主镜像增加 auto-wifi、hostapd。

    recipe 要点：
        LICENSE = MIT，LIC_FILES_CHKSUM 引用 files/COPYING
        FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
        SRC_URI 5 个 file:// 文件，均 subdir=${BP}
        PACKAGE_ARCH = "${MACHINE_ARCH}"
        do_install 安装脚本到 /usr/bin（0755）、配置到 /etc（0644）

    脚本要点：
        ifup_wifi_ap：
            ETH=eth0，WLAN=wlan0，WLAN_IP=192.168.10.1；
            clean_stage 杀 udhcpc/wpa_supplicant/hostapd/udhcpd；
            enable_wifi 在 /sys/class/rfkill/*/name 找 phy0，写 state 0/1；
            enable_sta_mode 给 wlan0 设 IP，开 ip_forward，iptables NAT
            MASQUERADE 到 eth0，udhcpd /etc/myir_udhcpd.conf，
            hostapd -B /etc/myir_hostapd.conf。
        ifup_wifi_sta：
            usage 支持 -ssid/-passwd/-driver/-h；
            clean_stage 同上；
            enable_wifi 同上；
            connect_wifi 写 /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
            （ctrl_interface/update_config + wpa_passphrase），
            wpa_supplicant -B -i wlan0 -c ... -D nl80211；
            obtain_dns 循环 10 秒用 wpa_cli status 等 COMPLETED，
            然后 udhcpc -i wlan0。
        myir_hostapd.conf：基于 hostapd 默认示例的长注释配置，
            interface=wlan0、ssid=test、hw_mode=g、channel=1 等。
        myir_udhcpd.conf：192.168.10.10-254，interface=wlan0，
            dns 8.8.8.8，router 192.168.10.1，lease 864000。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/auto-wifi/ + 主镜像
    IMAGE_INSTALL（auto-wifi、hostapd）。
    分析上要注意它缺少显式运行时依赖，且接口/IP 硬编码；后续修正应
    补齐依赖并参数化，而不是原样复制。

坑点/影响：
    - 脚本硬编码 eth0/wlan0、192.168.10.1、phy0、8.8.8.8；
    - 使用 killall、iptables、wpa_cli、wpa_supplicant、udhcpc、udhcpd、
      rfkill 等命令，但 auto-wifi recipe 没有声明 RDEPENDS，只靠镜像里
      其他包/hostapd 间接带入，容易漏包；
    - `ifup_wifi_ap` 的函数名叫 enable_sta_mode 但实际是 AP 模式，
      命名误导；
    - `myir_hostapd.conf` 默认 ssid=test、无密码（或默认开放），量产
      必须改安全配置；
    - 相同脚本里 `[ ${T_HCI} == ... ]` 在 /bin/sh（busybox ash）下
      `==` 不一定可移植，建议用 POSIX `=`；
    - 3047 行配置绝大部分是注释，可精简成有效配置。

### 14.16 7c900e172e（2026-03-19）FEAT:Add startup services


commit：7c900e172e6d3dee5a3662e20ae474d5781dbde0

目的与背景：
    新增开机启动服务 autorun-script：在 psplash 退出后执行
    /usr/bin/autorun.sh，并加入主镜像。

文件清单（状态  增/删行  路径）：
  A     +33/-0  meta-myir-bsp/recipes-myir/autorun-script/autorun-script.bb
  A     +11/-0  meta-myir-bsp/recipes-myir/autorun-script/files/autorun.service
  A     +4/-0  meta-myir-bsp/recipes-myir/autorun-script/files/autorun.sh
  A     +1/-0  meta-myir-bsp/recipes-myir/autorun-script/files/licenses/GPL-2
  M     +1/-0  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

关键 hunk 与逻辑：
    新增：
        autorun-script/autorun-script.bb（33 行）
        files/autorun.service（11 行）
        files/autorun.sh（4 行）
        files/licenses/GPL-2（1 行）
    主镜像增加 autorun-script。

    recipe 要点：
        LICENSE = GPL-2.0-or-later
        LIC_FILES_CHKSUM 引用 files/licenses/GPL-2
        inherit systemd
        do_install 安装 service 到 ${systemd_system_unitdir}（0644）、
        autorun.sh 到 ${bindir}（0755）
        FILES:${PN} 包含 service
        SYSTEMD_PACKAGES = "${PN}"
        SYSTEMD_SERVICE:${PN} = "autorun.service"
        SYSTEMD_AUTO_ENABLE = "enable"

    service：
        After=psplash-quit.service
        Type=oneshot
        ExecStart=/usr/bin/autorun.sh
        WantedBy=multi-user.target

    autorun.sh：
        #!/bin/sh
        export XDG_RUNTIME_DIR=/run/user/0
        export QT_QPA_PLATFORM=wayland
        echo "auto run"

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/autorun-script/ + 主镜像。
    这是给用户预留的“开机自动执行脚本”挂点；目前 autorun.sh 只
    echo 一行，实际没有执行用户程序，分析时应把它看作占位框架。

坑点/影响：
    - autorun.sh 里只有 echo "auto run"，实际没有执行任何用户程序；
    - service 只 After=psplash-quit.service，不是 Requires=，所以如果
      psplash-quit 不存在/失败，autorun 仍可能启动；如果业务依赖显示
      服务就绪，时序不够严格；
    - Type=oneshot 但脚本立即退出，没有 RemainAfterExit，服务最终是
      inactive (dead)，这通常没问题，但看 systemctl status 时别误以为
      服务失败；
    - export XDG_RUNTIME_DIR=/run/user/0 和 QT_QPA_PLATFORM=wayland 只
      对脚本自身及子进程有效，systemd 环境里是否已有这些变量需确认；
    - recipe 没有声明对 bash（脚本是 sh）、psplash-quit 的 RDEPENDS。

### 14.17 2950ed887a（2026-03-19）FEAT:add NTP ntsc service


commit：2950ed887a643e4b7113b81630b1e7c52da9a4c1

目的与背景：
    修改 systemd 的 timesyncd 配置，把 NTP 服务器改成
    ntp.ntsc.ac.cn 和 cn.ntp.org.cn。

文件清单（状态  增/删行  路径）：
  M     +15/-0  meta-myir-bsp/recipes-core/systemd/systemd_%.bbappend

关键 hunk 与逻辑：
    systemd_%.bbappend 增加 15 行：
        - 如果 ${D}${sysconfdir}/systemd/timesyncd.conf 不存在，
          创建它并写 "# Custom NTP configuration" 和 "[Time]"；
        - 如果文件中没有 ^NTP= 行，追加
          NTP=ntp.ntsc.ac.cn cn.ntp.org.cn；
        - 如果已有 ^NTP= 行，用 sed 替换成相同内容；
        - chmod 0644。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-core/systemd/systemd_%.bbappend。
    推荐使用 drop-in 或单独的 systemd-conf 文件，避免每次修改
    systemd 主配置；同时确保镜像启用了 systemd-timesyncd（或改用
    chrony/ntpdate）。

坑点/影响：
    - 如果 timesyncd.conf 不存在，脚本只写 `[Time]` 和 NTP 行，没有其他
      默认配置；如果文件存在但没有 `[Time]` section 而只有注释，追加的
      NTP 行可能落在错误 section；
    - 如果原文件已有被注释的 `#NTP=` 行，脚本不会删除它，会保留注释并
      追加一行新的 NTP=，依赖 systemd 解析规则；
    - 只改配置，不负责启动/使能 systemd-timesyncd 服务；镜像里如果没有
      该服务或服务被 disable，NTP 不会生效；
    - NTP 服务器是公网域名，内网/离线环境不适用。

### 14.18 03837e82a1（2026-03-19）FEAT:add ppp and ppp-quectel


commit：03837e82a197c7697a2fd4aa5ff416b2c5cb276f

目的与背景：
    把 ppp 和 ppp-quectel 两个包正式加入 myir-image-emmc 镜像。

文件清单（状态  增/删行  路径）：
  M     +2/-0  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

关键 hunk 与逻辑：
    myir-image-emmc.bb 的 IMAGE_INSTALL 增加两行：
        ppp
        ppp-quectel

    ppp-quectel recipe 已在 2829900627 添加，但当时没有进镜像；
    本提交只是补上安装。

与官方仓库的对应关系（分析）：
    落点：meta-imx-sdk/recipes-fsl/images/myir-image-emmc.bb。
    如果暂时不做 4G，可以不装 ppp-quectel；若装，注意 ppp-quectel
    的 LICENSE 声明问题（见 2829900627）。

坑点/影响：
    - 只加 ppp/ppp-quectel，没有安装 NetworkManager/ModemManager 之类
      的拨号管理，需要手动执行 pppd call quectel-dial 或自己的服务；
    - 没看到 /etc/ppp/ip-up 之类的自动路由脚本配置。

### 14.19 9eac16b3ab（2026-03-19）FEAT: add myir-test-function


commit：9eac16b3ab4bf15625f8be3f556abf2e11ad139a

目的与背景：
    新增 MYIR 测试程序 recipe myir-test-function，编译安装 UART/RS485
    测试程序 uart_test 和看门狗测试程序 watchdog_test，并加入主镜像。

文件清单（状态  增/删行  路径）：
  A     +18/-0  meta-myir-bsp/recipes-myir/myir-test-function/files/Makefile
  A     +246/-0  meta-myir-bsp/recipes-myir/myir-test-function/files/uart_test.c
  A     +54/-0  meta-myir-bsp/recipes-myir/myir-test-function/files/watchdog.c
  A     +30/-0  meta-myir-bsp/recipes-myir/myir-test-function/myir-test-function_1.0.bb
  M     +1/-0  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

关键 hunk 与逻辑：
    新增：
        myir-test-function/myir-test-function_1.0.bb（30 行）
        files/Makefile（18 行）
        files/uart_test.c（246 行）
        files/watchdog.c（54 行）
    主镜像增加 myir-test-function。

    recipe 要点：
        LICENSE = MIT，LIC_FILES_CHKSUM 用 COMMON_LICENSE_DIR/MIT
        SRC_URI 三个文件 subdir=${BP}
        PACKAGE_ARCH = "${MACHINE_ARCH}"
        do_compile 执行 oe_runmake
        do_install 安装 ${bindir}/uart_test 和 watchdog_test（0755）

    程序逻辑：
        uart_test.c：
            RS485_GPIO=524（RS485 DE/RE），通过 /sys/class/gpio 导出、
            写 direction=out/value；支持 -d 设备、-b 波特率、-m 模式
            （1=发送 0=接收）、-s 发送字符串；发送前拉高 GPIO，发完拉低。
        watchdog.c：
            open("/dev/watchdog0", O_WRONLY)；
            ioctl WDIOC_SETTIMEOUT / WDIOC_GETTIMEOUT；
            loop 中 test==0 用 WDIOC_KEEPALIVE，否则 write 1 字节喂狗。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/myir-test-function/ + 主镜像。
    测试工具建议留在 debug/test image，不进量产镜像。

坑点/影响：
    - uart_test 硬编码 GPIO 524，换板/换内核 gpio 编号要改；
    - watchdog.c 用 /dev/watchdog0，且永不退出（while(1)），测试时要
      能手动杀进程或断电；`help_info` 的 usage 写的是 wdt_driver_test，
      与实际二进制名 watchdog_test 不一致；
    - Makefile 的 `CC ?= gcc` 在 Yocto 下通常继承环境 CC，但最好显式
      使用 ${CC}；CFLAGS 只加了 -I.，没有使用系统传入的优化/安全 flags
      的完整集合（$(CFLAGS) 会被 oe_runmake 环境带入）；
    - 两个程序都没有 LICENSE 文件在源码中，靠 common license。

### 14.20 3205e85461（2026-03-19）FEAT: add myir-image-burn


commit：3205e85461fb4ba660b76aef071e8dae8eb50da0

目的与背景：
    新增工厂烧录包 myir-fac-burn 和烧录镜像 myir-image-burn：
    烧录镜像从 SD 启动，自动把 imx-boot、kernel/dtb、rootfs 写到 eMMC。

文件清单（状态  增/删行  路径）：
  A     +62/-0  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn.bb
  A     +11/-0  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/fac-burn-emmc.service
  A     +185/-0  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11.sh
  A     +210/-0  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11_dual.sh
  A     +340/-0  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/licenses/GPL-2
  A     +38/-0  meta-myir-sdk/recipes-fsl/images/myir-image-burn.bb

关键 hunk 与逻辑：
    新增 5 个烧录相关文件：
        recipes-myir/myir-fac-burn/myir-fac-burn.bb（62 行）
        myir-fac-burn/fac-burn-emmc.service（11 行）
        myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11.sh（185 行）
        myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11_dual.sh（210 行）
        myir-fac-burn/licenses/GPL-2（340 行）
    新增镜像 recipe：
        meta-myir-sdk/recipes-fsl/images/myir-image-burn.bb（38 行）

    recipe 要点：
        DUAL_ROOTFS ?=""，BURN_SCRIPT = burn_emmc_${MACHINE}${DUAL_ROOTFS}.sh
        ROOTFS_IMAGE ?= "myir-image-emmc"
        do_install[depends] += "${ROOTFS_IMAGE}:do_image_complete"
        do_install[depends] += "virtual/kernel:do_deploy"
        do_install 打包：
            ${systemd_system_unitdir}/fac-burn-emmc.service（usrmerge 下通常是 /usr/lib/systemd/system/）
            /root/burn_emmc.sh（脚本按 BURN_SCRIPT 选单/双分区版）
            /root/mfgimage/imx-boot
            /root/mfgimage/kernel_dtb/*（遍历 IMAGE_BOOT_FILES）
            /root/mfgimage/rootfs-full.ext4（来自 ROOTFS_IMAGE 产物）
        SYSTEMD_SERVICE = fac-burn-emmc.service，AUTO_ENABLE=enable
        RDEPENDS += "bash e2fsprogs-resize2fs util-linux"
        FILES += /root/burn_emmc.sh /root/mfgimage*
        INSANE_SKIP:${PN} += "buildpaths"

    镜像 myir-image-burn：
        基于 core-image，IMAGE_FEATURES 去掉 weston/wayland 等，保留
        tools-sdk/debug/ssh/root login 等；IMAGE_INSTALL 有 tcpdump、
        u-boot-imx-env、libubootenv、uboot-env、iperf3、myir-fac-burn；
        IMAGE_INSTALL:remove = "udev-extraconf"（防止自动挂载干扰烧录）；
        IMAGE_BASENAME = myir-image-burn。

    脚本初始版：
        单分区脚本 mksdcard 用 BOOT_ROM_SIZE=10、KERNEL_DTB_SIZE=100
        （后面 ee83 改 200），建 2 个分区：p1 FAT、p2 ext4 到末尾；
        burn_kernel_dtb 仅处理 p1；burn_rootfs_ext4 p2；dd 写 imx-boot 到
        /dev/mmcblk0boot0；resize2fs p2；check_rootfs 挂 p2 比较 hostname；
        mmc bootpart enable 1 1 /dev/mmcblk0。
        双分区脚本初始版只有 3 个分区（p1 boot、p2 rootA、p3 rootB），
        在 59cdc86de3 才改为 4 分区 A/B。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/myir-fac-burn/ +
    meta-imx-sdk/recipes-fsl/images/myir-image-burn.bb。
    分析上要以最终 HEAD 的 4 分区双烧录脚本为准，“3 分区”只是中间
    版本；需要注意 DUAL_ROOTFS 默认值为 ""（单分区），A/B 需要显式
    设 _dual。

坑点/影响：
    - 脚本默认 EMMC 设备 /dev/mmcblk0，没有从 board_part_info.conf 读取
      EMMC_DEV，硬件节点变化时要改；
    - 脚本会 dd 清空 eMMC 前 10MB 并重写分区表，只能用于工厂烧录，绝
      不能放到普通可启动镜像里误执行；
    - RDEPENDS 没显式列出 dosfstools、e2fsprogs-mke2fs、mmc-utils；
      mmc-utils 是在 59c 加到 myir-image-burn 的，不是 recipe 的依赖；
      依赖其他镜像/packagegroup 间接带入，容易在某次裁剪后缺命令；
    - `do_install` 直接依赖 `${ROOTFS_IMAGE}-${MACHINE}.rootfs.ext4`，
      如果 rootfs 产物类型/命名变化，安装会找不到；
    - `RDEPENDS` 使用 bash 但脚本 shebang 是 /bin/sh，实际不需要 bash；
    - `INSANE_SKIP:${PN} += "buildpaths"` 掩盖了构建路径问题，能理解
      原因但不应无条件复制。

### 14.21 eb10420cd5（2026-03-21）FEAT: add myd-lmx9x-11x11-hdmi.dtb


commit：eb10420cd57b1256fed1bab0b1bb2213b14263a5

目的与背景：
    在 machine 的 KERNEL_DEVICETREE 里增加 myd-lmx9x-11x11-hdmi.dtb。

文件清单（状态  增/删行  路径）：
  M     +1/-0  meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf

关键 hunk 与逻辑：
    myd-lmx9x-11x11.conf 的 KERNEL_DEVICETREE:append:use-nxp-bsp 增加一行：

        myir/${KERNEL_DEVICETREE_BASENAME}-hdmi.dtb

    最终 DTB 列表为：
        myir/myd-lmx9x-11x11.dtb
        myir/myd-lmx9x-11x11-hdmi.dtb
        myir/myd-lmx9x-11x11-lvds.dtb
        myir/myd-lmx9x-11x11-rgb.dtb

    这个顺序也影响 imx-boot 安全启动时生成 os_cntr_signed*.bin 的顺序。

与官方仓库的对应关系（分析）：
    落点：如果 machine 放在 meta-freescale，就改
    hub/meta-freescale/conf/machine/myd-lmx9x-11x11.conf；
    如果放 meta-imx-bsp 则改对应文件。DTB 必须在内核源码的
    arch/arm64/boot/dts/freescale/myir/ 下真实存在。

坑点/影响：
    - 加 DTB 只是让内核编译/打包包含它，display/HDMI 驱动、pinctrl、
      regulator 等仍需内核 DTS 和驱动支持（见后续 U-Boot/Kernel 文档）；
    - 安全启动开启时，SECURE_BOOT_FILES 中的 os_cntr_signed_hdmi.bin
      和这里的 -hdmi.dtb 必须一一对应。

### 14.22 1bd36c6e44（2026-03-21）FIX: set pspalsh backgroud color to black


commit：1bd36c6e44cd94d1d6fa58755a2139af085ef535

目的与背景：
    把 psplash 背景色从默认的米白色改成黑色，并加入自定义 patch。

文件清单（状态  增/删行  路径）：
  A     +25/-0  meta-myir-bsp/recipes-core/psplash/files/0001-FEAT-set-psplash-backgroup-black.patch
  M     +1/-1  meta-myir-bsp/recipes-core/psplash/psplash_git.bbappend

关键 hunk 与逻辑：
    新增 patch：
        recipes-core/psplash/files/0001-FEAT-set-psplash-backgroup-black.patch
        （25 行）

    内容：
        diff --git a/psplash-colors.h b/psplash-colors.h
        -#define PSPLASH_BACKGROUND_COLOR 0xec,0xec,0xe1
        +#define PSPLASH_BACKGROUND_COLOR 0x0,0x0,0x0

    psplash_git.bbappend 增加一行：
        SRC_URI += "file://0001-FEAT-set-psplash-backgroup-black.patch"

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-core/psplash/files/ + bbappend。
    patch 文件名里的 backgroup 是拼写错误（background），保持原文件名可以
    方便对照 MYIR，但新分支可重命名为 background；改文件名要同步 bbappend。

坑点/影响：
    - patch 依赖 psplash 源码的 psplash-colors.h 内容；如果官方 psplash
      升级改了颜色宏定义，patch 可能不适用；
    - 文件模式是 100755，patch 应为 100644；
    - 背景改黑后文字颜色仍是 PSPLASH_TEXT_COLOR 0x6d,0x6d,0x70，对比度
      是否足够要在屏幕上看。

### 14.23 59cdc86de3（2026-03-23）FIX: add mmc-utils to myir-image-burn and modify partition bootA rootA bootB rootfsB


commit：59cdc86de32d3a3fcb9b23788882ebad1164c482

目的与背景：
    把双分区烧录脚本从“3 分区（boot + 两份 rootfs）”重写成真正的 A/B 四分区
    （BOOT_A/ROOT_A/BOOT_B/ROOT_B），并给 myir-image-burn 添加 mmc-utils。

文件清单（状态  增/删行  路径）：
  M     +146/-141  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11_dual.sh
  M     +1/-0  meta-myir-sdk/recipes-fsl/images/myir-image-burn.bb

关键 hunk 与逻辑：
    1) 重写 burn_emmc_myd-lmx9x-11x11_dual.sh（146+/141-）：
       - mksdcard：
           BOOT_ROM_SIZE=10
           KERNEL_DTB_SIZE=100（注意：本提交仍是 100，ee83 才改 200）
           RESERVED_SIZE=50，ALIGN_FIX=8
           EMMC_SIZE=cat /sys/block/mmcblk0/size 换算为 MB
           AVAILABLE=EMMC_SIZE - BOOT_ROM_SIZE - 2*KERNEL_DTB_SIZE
                     - RESERVED_SIZE - ALIGN_FIX
           HALF_SIZE=AVAILABLE/2
           START1=10
           START2=10+KERNEL_DTB_SIZE
           START3=START2+HALF_SIZE
           START4=START3+KERNEL_DTB_SIZE
           sfdisk 生成 4 个分区：
               p1 FAT 0c 从 START1 开始，KERNEL_DTB_SIZE
               p2 ext4 83 从 START2 开始，HALF_SIZE
               p3 FAT 0c 从 START3 开始，KERNEL_DTB_SIZE
               p4 ext4 83 从 START4 开始，HALF_SIZE
           partx -u，等待 p4 节点出现最多 20*0.5s
       - burn_kernel_dtb：循环 index 1 3，mkfs.vfat、mount、cp、sync、umount
       - burn_rootfs_ext4：循环 2 4，mkfs.ext4、dd、sync
       - resize2fs_mmc：循环 2 4
       - check_rootfs：循环 2 4，挂载后打印 hostname，umount（只打印不比较）
       - burn_bootloader：dd imx-boot 到 boot0，cmd_check，sync，恢复 force_ro
       - enable_bootpart：mmc bootpart enable 1 1 /dev/mmcblk0

    2) myir-image-burn.bb 增加 mmc-utils（+1 行）。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/myir-fac-burn/.../burn_emmc...
    _dual.sh 和 meta-imx-sdk/.../myir-image-burn.bb。
    最终 HEAD 的 dual 脚本 KERNEL_DTB_SIZE=200（由 ee83 修改）；如果按
    最终状态落地，直接写 200，并保留相同的分区顺序/公式。

坑点/影响：
    - 这是本提交最容易记错的点：59cdc86de3 本身没有把 KERNEL_DTB_SIZE
      从 100 改成 200，改 200 是 ee83d9bbfe（安全启动需要更大的
      boot 分区容纳 kernel container）；看 patch 时不要只看函数名。
    - `cmd_check $?` 只检查紧跟的命令；mkfs.vfat/mkfs.ext4/mount/sfdisk/
      partx 的失败没有被检查，某些情况下脚本会继续执行造成误判；
    - mksdcard 先 dd count=10 清空前 10MB，然后分区从 10M 开始；如果
      eMMC 容量很小，AVAILABLE 可能是负数，脚本没有校验；
    - check_rootfs 双分区版只打印 hostname，没有像单分区版那样做
      hostname 比较；
    - 4 个分区分别挂载后都 umount，但 rootfs A/B 的数据是同一个
      rootfs-full.ext4 的两份拷贝，不是差异增量；
    - `mmc-utils` 只加进 myir-image-burn，没加到 myir-fac-burn 的
      RDEPENDS；换镜像裁剪时可能缺 mmc 命令。

### 14.24 8c22911f8a（2026-03-23）FEAT: add swupdate for myir-image-emmc


commit：8c22911f8ac61ba9e0c92f62c01957498b611092

目的与背景：
    把 SWUpdate 接入 myir-image-emmc：新增 swupdate bbappend 和
    自写 defconfig，主镜像安装 SWUPDATE 包集合，setup 脚本在目录存在时
    把 meta-swupdate-imx / meta-swupdate 加入 BBLAYERS。

文件清单（状态  增/删行  路径）：
  A     +100/-0  meta-myir-bsp/recipes-myir/swupdate/swupdate/defconfig
  A     +3/-0  meta-myir-bsp/recipes-myir/swupdate/swupdate_%.bbappend
  M     +4/-0  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb
  M     +8/-0  tools/myir-setup-release.sh

关键 hunk 与逻辑：
    1) 新增 swupdate_%.bbappend（3 行）：
       FILESEXTRAPATHS:prepend := "${THISDIR}/${BPN}:"
       SRC_URI += "file://defconfig"
       DEPENDS:append = " gpgme"

    2) 新增 swupdate/defconfig（100 行）：
       以 NXP meta-swupdate-imx 的 defconfig 为基础，关键配置：
           CONFIG_CURL=y
           CONFIG_DEFAULT_CONFIG_FILE="/etc/swupdate.cfg"
           CONFIG_SCRIPTS=y
           CONFIG_HW_COMPATIBILITY=y
           CONFIG_HW_COMPATIBILITY_FILE="/etc/hwrevision"
           CONFIG_SW_VERSIONS_FILE="/etc/sw-versions"
           CONFIG_UBOOT=y
           CONFIG_UBOOT_FWENV="/etc/fw_env.config"
           CONFIG_UBOOT_DEFAULTENV="/etc/u-boot-imx-initial-env"
           CONFIG_SSL_IMPL_OPENSSL=y
           CONFIG_DOWNLOAD=y
           CONFIG_CHANNEL_CURL=y
           CONFIG_SURICATTA=y / HAWKBIT=y
           CONFIG_WEBSERVER=y / MONGOOSE=y / MONGOOSESSL=y
           CONFIG_LIBCONFIG=y / JSON=y
           CONFIG_LUA=y / LUASCRIPTHANDLER=y / SHELLSCRIPTHANDLER=y
           CONFIG_BOOTLOADERHANDLER=y
       初始版本把：
           #CONFIG_HASH_VERIFY is not set
           #CONFIG_SIGNED_IMAGES is not set
           #CONFIG_ENCRYPTED_IMAGES is not set
       三个签名/加密校验项关闭，db3cb7b1c5 才改为 y；
       CONFIG_SIGALG_RAWRSA 在 f0b711ad11 才改为 y。

    3) myir-image-emmc.bb：
       增加 ${SWUPDATE} 到 IMAGE_INSTALL；
       定义：
           SWUPDATE ?= ""
           SWUPDATE:mx9-nxp-bsp = "lua swupdate swupdate-www swupdate-progress \
               swupdate-client swupdate-tools-ipc systemd-swusys json-c"
       注意 ${SWUPDATE} 只对 mx9 生效，其他机器为空。

    4) tools/myir-setup-release.sh 末尾追加 8 行：
       如果 ../sources/meta-swupdate-imx 存在则加入 BBLAYERS；
       如果 ../sources/meta-swupdate 存在则加入 BBLAYERS。
       各追加一个 "## Swupdate layers" 注释行。

与官方仓库的对应关系（分析）：
    落点：
      meta-imx-bsp/recipes-myir/swupdate/swupdate_%.bbappend
      meta-imx-bsp/recipes-myir/swupdate/swupdate/defconfig
      meta-imx-sdk/recipes-fsl/images/myir-image-emmc.bb
      meta-imx/tools/imx-setup-release.sh（只加末尾 8 行，不改名、不改路径）
    官方 setup 脚本仍是 imx-setup-release.sh，目录仍是
    sources/meta-swupdate-imx / sources/meta-swupdate（条件判断不变）。

坑点/影响：
    - 8 行追加用了 `[ -d ../sources/... ]`，相对路径依赖于从 sources
      目录执行 source 脚本；在别的目录 source 会判断失败。官方脚本本来
      也是按在 sources 下执行设计，但自己写 wrapper 时要注意 cwd。
    - SWUPDATE 包集合包含 meta-swupdate-imx 的 systemd-swusys；如果
      meta-swupdate-imx 没有加入 BBLAYERS，bitbake 会报找不到包；
    - 初始 defconfig 关闭签名校验，后续 db3 才打开；直接看 HEAD 会以为
      一开始就是开启的。

### 14.25 db3cb7b1c5（2026-03-24）FEAT: add swu package signed check


commit：db3cb7b1c54ab4be30ff0ca6d86352b9e535157a

目的与背景：
    启用 SWUpdate 的哈希/签名/加密镜像校验：把 defconfig 中三个
    Kconfig 项从 not set 改为 y。

文件清单（状态  增/删行  路径）：
  M     +3/-3  meta-myir-bsp/recipes-myir/swupdate/swupdate/defconfig

关键 hunk 与逻辑：
    swupdate/defconfig 三处 3+/3-：

        -#CONFIG_HASH_VERIFY is not set
        -#CONFIG_SIGNED_IMAGES is not set
        -#CONFIG_ENCRYPTED_IMAGES is not set
        +CONFIG_HASH_VERIFY=y
        +CONFIG_SIGNED_IMAGES=y
        +CONFIG_ENCRYPTED_IMAGES=y

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/swupdate/swupdate/defconfig。
    启用签名校验后，swupdate.cfg 的 public-key-file 和 swu_public.pem
    必须配套，且打包脚本必须用对应私钥签名；否则升级会被拒绝。

坑点/影响：
    - 只打开 CONFIG_SIGNED_IMAGES 不等于一定有可用签名算法；
      CONFIG_SIGALG_RAWRSA 在 f0b 才打开，中间提交的 defconfig 还不能
      完成 RSA 验签（取决于 openssl 后端/其他算法是否默认可用）；
    - CONFIG_ENCRYPTED_IMAGES=y 会增加镜像加密/解密要求，如果实际
      .swu 没有加密，需确认不造成兼容问题；
    - gpgme 依赖虽然在 bbappend 里加了，但 Kconfig 的 GPGME 项在最终
      defconfig 中仍是 `#CONFIG_SSL_IMPL_GPGME is not set`，两者关系要
      通过 swupdate 实际配置确认。

### 14.26 ee83d9bbfe（2026-03-24）FEAT: add DISTRO_FEATURES for secure boot and add ext4 to IMAGE_FSTYPE


commit：ee83d9bbfe9aa108bc896a94687835ef5f238309

目的与背景：
    这是安全启动功能的大提交：在 machine 打开 secure-boot 相关变量、
    加 ext4 镜像类型、新增 optee-examples 4.8.0、修改 imx-boot 加入
    CST 签名流程、新增 U-Boot ahab.cfg 和 bbappend、新增首版
    cst-signing-tools，以及把烧录脚本的 KERNEL_DTB_SIZE 从 100 改成 200。
    同时它误把一份 461 行的根目录 patch 提交进了仓库。

文件清单（状态  增/删行  路径）：
  A     +461/-0  0001-FEAT-add-DISTRO_FEATURES-for-secure-boot-and-add-ext.patch
  M     +19/-0  meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf
  A     +4/-0  meta-myir-bsp/dynamic-layers/meta-arm/recipes-security/optee/optee-examples_4.8.0.bb
  M     +121/-3  meta-myir-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb
  A     +1/-0  meta-myir-bsp/recipes-bsp/u-boot/files/ahab.cfg
  A     +5/-0  meta-myir-bsp/recipes-bsp/u-boot/u-boot-imx_%.bbappend
  A     +79/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/cst-signing-tools.bb
  M     +1/-1  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11.sh
  M     +1/-1  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11_dual.sh
  M     +5/-0  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

关键 hunk 与逻辑：
    1) 意外文件（后来 b7de25d6c5 删除）：
       0001-FEAT-add-DISTRO_FEATURES-for-secure-boot-and-add-ext.patch
       （461 行，位于仓库根目录）

    2) machine 增加 19 行：
       - IMAGE_FSTYPES:append = " ext4"
       - DISTRO_FEATURES:append = " secure-boot"（de0d 后来注释掉）
       - UBOOT_SIGN_ENABLE = ${@bb.utils.contains('DISTRO_FEATURES','secure-boot','1','0', d)}
       - KERNEL_CONTAINER_TARGETS 同上
       - SECURE_BOOT_FILES = os_cntr_signed.bin、_lvds、_rgb、_hdmi
       - IMAGE_BOOT_FILES:append:imx-nxp-bsp 条件追加 SECURE_BOOT_FILES

    3) optee-examples_4.8.0.bb（4 行）：
       require recipes-security/optee/optee-examples.inc
       COMPATIBLE_MACHINE = "(mx93-nxp-bsp)"
       SRCREV = "378dc0db2d5dd279f58a3b6cb3f78ffd6b165035"

    4) imx-boot_1.0.bb（+121/-3）：
       - do_compile[depends] 加 cst-signing-tools:do_deploy 和
         virtual/kernel:do_deploy（条件在 e115137304 修正）
       - 在 target 循环内：
           * 复制 ${DEPLOY_DIR_IMAGE}/Image 到 BOOT_STAGING
           * 对 KERNEL_DEVICETREE 中每个 dtb：
               - 把 dtb 复制为固定名 imx93-11x11-evk.dtb
               - make ... flash_kernel
               - 产物重命名为 flash_os*.bin
               - 用 cst -i csf_linux_*_img.txt -o ${S}/os_cntr_signed*.bin
                 生成 kernel container 签名
           * 对 u-boot-atf-container.img 用 csf_uboot_atf.txt 签名
           * 再做一次 make 重建 flash.bin
           * 用 csf_boot_image.txt 对最终 flash.bin 签名，输出
             ${BOOT_CONFIG_MACHINE_EXTRA}-${target}
           * 非 secure-boot 路径保持官方原逻辑
       - do_deploy 在 UBOOT_SIGN_ENABLE=1 时安装 ${S}/os_cntr_signed*
         到 DEPLOYDIR

    5) U-Boot：
       - 新增 files/ahab.cfg（CONFIG_AHAB_BOOT=y，文件无结尾换行）
       - 新增 u-boot-imx_%.bbappend：
           SRC_URI += 条件 file://ahab.cfg
           UBOOT_CONFIG_FRAGMENT:append 条件 " ahab.cfg"

    6) 首版 cst-signing-tools.bb（79 行）：
       - git://github.com/MYiR-Dev/cst-tools.git 分支
         lf-6.12.y-myd-lmx9x-11x11，SRCREV=7a8b5cab...
       - LICENSE=BSD-3-Clause，depends openssl-native/openssl
       - inherit deploy，do_configure/compile/install noexec，PACKAGES=""
       - do_generate_keys：若没有 keys/root_key.pem，运行 ahab_pki_tree.sh
         生成 ECC P-384 SHA-384 5 年有效期密钥；若没有 SRK table，运行
         srktool 生成 SRK_1_2_3_4_table.bin 和 fuse bin
       - do_deploy 复制 keys/crts、linux64/bin/cst、srktool、*.txt
       - addtask generate_keys after do_patch before do_deploy
       这版后来在 922e0f02a3 被完全重写成本地 files 部署。

    7) 两个烧录脚本 KERNEL_DTB_SIZE 100 -> 200（+1/-1 各）。

    8) myir-image-emmc.bb 增加 ${OPTEE_TEST} 和：
       OPTEE_TEST ?= ""
       OPTEE_TEST:mx9-nxp-bsp = "lvm2 optee-test python3-cryptography \
           optee-examples openssl"

与官方仓库的对应关系（分析）：
    这个提交实际包含多个独立主题，可拆分为：
      1) board machine 的 IMAGE_FSTYPES/ext4、secure-boot 变量；
      2) optee-examples_4.8.0.bb；
      3) imx-boot 签名逻辑（e115 的条件依赖也一起合并）；
      4) U-Boot ahab.cfg + bbappend；
      5) cst-signing-tools 直接用最终 922e 的版本，不重复首版 git 生成密钥；
      6) 烧录脚本 KERNEL_DTB_SIZE=200；
      7) 主镜像 OPTEE_TEST。
    注意：不要移植根目录误提交的 461 行 patch；不要把 secure-boot 默认
    打开（de0d81c955 会关掉）；最终 machine 里 DISTRO_FEATURES 是注释状态。

坑点/影响：
    - imx-boot 的 kernel container 生成在 for target 循环里，且
      IMXBOOT_TARGETS_SD 有三个 target、KERNEL_DEVICETREE 有四个 dtb，
      会重复执行 3*4 次签名/复制，耗时且中间产物 flash_os*.bin 留在
      BOOT_STAGING；功能上能用但效率/整洁度差；
    - 固定把 dtb 复制成 imx93-11x11-evk.dtb，硬编码 NXP EVK 名；换 SoC/
      mkimage 规则需要改；
    - do_deploy 的 `install -m 0644 ${S}/os_cntr_signed* ${DEPLOYDIR}`
      放在每个 target 循环内，会重复安装同一批文件；
    - 首版 cst-signing-tools 需要网络拉 github 并在构建时生成私钥，后续
      922e 改成本地 tar.gz，但私钥仍然进了 git（严重安全问题）；
    - UBOOT_CONFIG_FRAGMENT 在当前树里没有任何代码读取（poky/
      meta-freescale 的 u-boot-configure.inc 只通过 find_cfgs 找 SRC_URI
      中的 *.cfg），所以真正生效的是 SRC_URI += ahab.cfg，不是
      UBOOT_CONFIG_FRAGMENT；
    - 文件 100644->100755 模式变化是噪音。

### 14.27 e115137304（2026-03-25）FIX:add UBOOT_SIGN_ENABLE to control compile depends


commit：e115137304b394d46083ab8df2b842b89ed05218

目的与背景：
    修正 imx-boot 的构建依赖：cst-signing-tools 只在 UBOOT_SIGN_ENABLE=1
    时依赖；kernel deploy 只在 KERNEL_CONTAINER_TARGETS=1 时依赖，并且
    统一写成 bb.utils.contains 条件表达式，避免默认（未开 secure-boot）
    构建也强制依赖不存在/不需要的签名工具。

文件清单（状态  增/删行  路径）：
  M     +5/-3  meta-myir-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb

关键 hunk 与逻辑：
    imx-boot_1.0.bb（+5/-3）：

        -do_compile[depends] += "cst-signing-tools:do_deploy"
        -# Add kernel deploy dependency if kernel container target is used
        -do_compile[depends] += "${@'virtual/kernel:do_deploy' if bb.utils.contains('KERNEL_CONTAINER_TARGETS', '1', True, False, d) else ''}"
        +# Secure Boot signing dependencies
        +do_compile[depends] += "${@bb.utils.contains('UBOOT_SIGN_ENABLE', '1', 'cst-signing-tools:do_deploy', '', d)}"
        +
        +# Kernel container target dependency (optional, only when needed)
        +do_compile[depends] += "${@bb.utils.contains('KERNEL_CONTAINER_TARGETS', '1', 'virtual/kernel:do_deploy', '', d)}"

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb。
    最终 HEAD 就是这份条件依赖；分析时看它是从“无条件依赖”修正为
    受 UBOOT_SIGN_ENABLE/KERNEL_CONTAINER_TARGETS 控制。

坑点/影响：
    - 依赖变量 UBOOT_SIGN_ENABLE 和 KERNEL_CONTAINER_TARGETS 由 machine
      根据 DISTRO_FEATURES secure-boot 计算；如果只在一个地方改而不改
      另一个，会出现“要签名但没依赖 cst”或“没签名却依赖 cst”的不一致；
    - bb.utils.contains 参数顺序是 (变量名, 匹配值, 真值, 假值, d)，
      这里的 '1' 字符串匹配要求 machine 中确实设置成 '1'/'0'；
    - `${@...}` 若返回空字符串，`do_compile[depends] += ""` 是合法的。

### 14.28 b7de25d6c5（2026-03-26）FEAT: add myir_lvgl demo


commit：b7de25d6c5cc7ee5df7a5959953508a3537a3e0f

目的与背景：
    新增 myir-lvgl recipe（MEasyLVGL demo），并删除上一个提交误提交到
    仓库根目录的 461 行 patch；主镜像加入 myir-lvgl。

文件清单（状态  增/删行  路径）：
  D     +0/-461  0001-FEAT-add-DISTRO_FEATURES-for-secure-boot-and-add-ext.patch
  A     +39/-0  meta-myir-bsp/recipes-myir/myir-lvgl/myir-lvgl_1.0.bb
  M     +1/-0  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

关键 hunk 与逻辑：
    1) 删除：
       0001-FEAT-add-DISTRO_FEATURES-for-secure-boot-and-add-ext.patch
       （461 行，位于仓库根目录）

    2) 新增 myir-lvgl_1.0.bb（39 行）：
       - DESCRIPTION = "MEasyLVGL GUI Library"
       - LICENSE = "CLOSED"
       - SRC_URI = "gitsm://github.com/MYiR-Dev/MEasyLVGL.git;protocol=https;\
           branch=lf-6.12.y-myd-lmx9x-11x11"
       - SRCREV = "95ddc7da6a83eebe90ece565d307a59bd5f55f81"
       - S = "${WORKDIR}/git"，inherit cmake
       - EXTRA_OECMAKE += "-DCMAKE_BUILD_TYPE=Release"
       - do_install：
           安装 ${B}/myir_lvgl 到 ${bindir}
           若存在 lv_demos/src/high_res/slides 和 assets 目录，
           复制到 ${datadir}/myir/lv_demos/
       - FILES:${PN} 包含 myir_lvgl 和 lv_demos

    3) myir-image-emmc.bb 增加 myir-lvgl。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/myir-lvgl/ + 主镜像。
    如果你不希望镜像默认带大体积 GUI demo，可以像其他私有包一样
    放在单独的 image/packagegroup 中。

坑点/影响：
    - LICENSE = "CLOSED" 且没有 LIC_FILES_CHKSUM；如果公司合规要求
      源码 license 信息，需要向 MYIR 确认并补充；
    - gitsm 会拉取子模块，SRCREV 只固定了主仓库，gitsm 子模块提交是否
      固定取决于子模块 lock 方式，换网络/换版本前要确认；
    - 源码分支名 lf-6.12.y-myd-lmx9x-11x11 和内核分支命名相似，但不是
      内核；如果仓库迁移/改名，SRC_URI 要同步；
    - 没有 PACKAGE_ARCH = "${MACHINE_ARCH}"，但 demo 依赖的图形/输入
      环境可能具机器相关性，需要评估；
    - do_install 用 ${B}/myir_lvgl 假定 CMake 产物名/位置，cmake 版本
      变化或上游改 targets 可能失效。

### 14.29 39457ea7f7（2026-03-26）FEAT: add myir-tools for myd-lmx9x-11x11


commit：39457ea7f74f2be3f7eb96c20b83ee44897b7610

目的与背景：
    新增 myir-tools recipe，安装音频/摄像头测试脚本以及示例音频文件，
    并加入主镜像。

文件清单（状态  增/删行  路径）：
  A     +17/-0  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/etc/myir_test/myir_audio_play
  A     +22/-0  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/etc/myir_test/myir_camera_capture
  A     +22/-0  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/etc/myir_test/myir_camera_preview
  A     +1/-0  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/licenses/GPL-2
  A     (binary) +-/--  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/usr/share/myir/song.mp3
  A     (binary) +-/--  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/usr/share/myir/song.wav
  A     +37/-0  meta-myir-bsp/recipes-myir/myir-tools/myir-tools.bb
  M     +1/-0  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

关键 hunk 与逻辑：
    新增 7 个文件 + 镜像改 1 行：
        myir-tools/myir-tools.bb（37 行）
        files/myd-lmx9x-11x11/etc/myir_test/myir_audio_play（17 行）
        files/myd-lmx9x-11x11/etc/myir_test/myir_camera_capture（22 行）
        files/myd-lmx9x-11x11/etc/myir_test/myir_camera_preview（22 行）
        files/myd-lmx9x-11x11/licenses/GPL-2（1 行）
        files/myd-lmx9x-11x11/usr/share/myir/song.mp3（3.2MB）
        files/myd-lmx9x-11x11/usr/share/myir/song.wav（14MB）
        myir-image-emmc.bb 增加 myir-tools

    recipe 要点：
        LICENSE = GPL-2.0-only
        LIC_FILES_CHKSUM 指向 ${THISDIR}/files/${MACHINE}/licenses/GPL-2
        FILESEXTRAPATHS:prepend := "${THISDIR}/files/${MACHINE}:"
        SRC_URI 引入 etc/myir_test/、usr/share/myir/、licenses/GPL-2，
        均加 subdir=${BP}
        S = "${WORKDIR}/${BP}"
        do_install 创建 ${datadir}/myir/Music 和 /etc/myir_test；
        安装脚本 0755、音频 0644
        FILES:${PN} += "${datadir}/myir/Music/ /etc/myir_test/"

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/myir-tools/ + 主镜像。
    3.2MB MP3 + 14MB WAV 会让 git 仓库和镜像明显变大；量产建议换成
    用户自带媒体或独立 package，不要默认进 rootfs。

坑点/影响：
    - 音频文件 17MB 并且模式是 100755（可执行位），应改成 100644；
    - 源码路径包含 ${MACHINE}，但 recipe 没有 PACKAGE_ARCH =
      ${MACHINE_ARCH} 和 COMPATIBLE_MACHINE；换 machine 时 FILESEXTRAPATHS
      会找不到文件；
    - 摄像头脚本硬编码 media0、ov5640 0-003c、csidev-4ae00000.csi、
      mxc_isi.0、分辨率 1280x720/1920x1080；换 sensor/内核 media 拓扑
      就要改；
    - 脚本用 gst-launch-1.0、media-ctl，recipe 没有 RDEPENDS，依赖镜像里
      其他包间接带入；
    - `myir_audio_play` 用交互式 read，自动化测试/无 tty 时可能阻塞；
    - 3.2M+14M 二进制直接进 git，若多次替换历史会膨胀。

### 14.30 de0d81c955（2026-03-26）FIX: disable secure-boot default


commit：de0d81c955975829f67a3e4ea2d2f5f5965eee88

目的与背景：
    默认关闭 secure-boot：把 machine 里的
    DISTRO_FEATURES:append = " secure-boot" 注释掉。

文件清单（状态  增/删行  路径）：
  M     +1/-1  meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf

关键 hunk 与逻辑：
    myd-lmx9x-11x11.conf（+1/-1）：

        -DISTRO_FEATURES:append = " secure-boot"
        +#DISTRO_FEATURES:append = " secure-boot"

    保留的变量仍然根据 DISTRO_FEATURES 动态计算：
        UBOOT_SIGN_ENABLE = 0
        KERNEL_CONTAINER_TARGETS = 0
    因此默认构建不走 imx-boot 的 cst 签名路径，也不要求
    cst-signing-tools / kernel deploy 条件依赖。

与官方仓库的对应关系（分析）：
    落点：board machine conf。最终保持注释状态，避免默认构建变慢和
    依赖缺失。分析/测试时要启用可以在 local.conf 加
    DISTRO_FEATURES:append = " secure-boot"（或在 machine 临时取消注释），
    并准备好密钥、证书、CSF 模板；本学习流程只生成签名镜像，不包含
    也不执行任何 fuse/OTP 烧写。

坑点/影响：
    - 注释掉 DISTRO_FEATURES 后，SECURE_BOOT_FILES 仍在 IMAGE_BOOT_FILES
      的条件表达式里，但条件为假，不会加入 boot 分区；
    - 如果别的 distro/local.conf 又 append secure-boot，变量会重新变成
      1，所以“默认关闭”不是绝对关闭；
    - 打开 secure-boot 后 SWUpdate 还需要单独配置签名公钥，两者不是
      同一个开关。

### 14.31 33dd334c27（2026-03-26）FEAT: update kernel and uboot SRC_URI


commit：33dd334c2708389cbbb4590cc50c8d3fd83c0473

目的与背景：
    把 U-Boot 和 Kernel 源码从 NXP 官方/临时 bgithub 镜像切换到 MYIR
    自己的 GitHub 仓库，并固定 SRCREV；同时把两个文件模式改成 100755
    （噪音）。

文件清单（状态  增/删行  路径）：
  M     +4/-4  meta-myir-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
  M     +4/-4  meta-myir-bsp/recipes-kernel/linux/linux-imx_6.12.bb

关键 hunk 与逻辑：
    1) u-boot-imx-common_2025.04.inc（+4/-4）：
       -UBOOT_SRC ?= "git://github.com/nxp-imx/uboot-imx.git;protocol=https"
       +UBOOT_SRC ?= "git://github.com/MYiR-Dev/myir-imx-uboot.git;protocol=https"
       -SRCBRANCH = "lf_v2025.04"
       +SRCBRANCH = "develop_v2025.04"
       -#SRCREV = "4ddbad60eff308a5b356fb9ab8734ac382ddd692"
       -SRCREV = "${AUTOREV}"
       +SRCREV = "fa63cd5b1c5dd0e1a362842b22ddcc13a20cf1ee"
       +#SRCREV = "${AUTOREV}"

    2) linux-imx_6.12.bb（+4/-4）：
       -LINUX_IMX_SRC ?= "git://bgithub.xyz/nxp-imx/linux-imx.git;protocol=https;branch=${SRCBRANCH}"
       +LINUX_IMX_SRC ?= "git://github.com/MYiR-Dev/myir-imx-linux.git;protocol=https;branch=${SRCBRANCH}"
       -SRCBRANCH = "lf-6.12.y"
       +SRCBRANCH = "develop_6.12.49"
       -#SRCREV = "df24f9428e38740256a410b983003a478e72a7c0"
       -SRCREV = "${AUTOREV}"
       +SRCREV = "a5d4142d80bf2f27df5291ea799370062cfa6c91"
       +#SRCREV = "${AUTOREV}"

    3) 两个文件 old mode 100644 -> new mode 100755（纯噪音）。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
    和 meta-imx-bsp/recipes-kernel/linux/linux-imx_6.12.bb。
    只移植最终值：U-Boot 源分支 develop_v2025.04、SRCREV fa63cd5b...；
    Kernel 最终 SRCREV 还要等 78ba402379 变为 6d0e8cd9...。
    文件模式变化是噪音；bgithub.xyz 只是临时镜像地址。

坑点/影响：
    - MYIR 仓库可能被 force-push/删除，固定 SRCREV 仍依赖远端可达；
      建议在本地或内部镜像保留 tarball/mirror；
    - 本提交的 Kernel SRCREV 不是最终值（a5d4142d...）；
    - 注释掉的 AUTOREV 留在 recipe 中容易被人误取消注释；
    - 这两个文件在后续没有其他逻辑改动，主要是源地址/SRCREV。

### 14.32 b099f9ef62（2026-04-01）FIX: fix compile srktools error


commit：b099f9ef620bf1ec1f87c1d9ce49e04e195c247a

目的与背景：
    修复首版 cst-signing-tools 编译/生成密钥时找不到 openssl 的问题：
    给 do_generate_keys 加 openssl-native 依赖。

文件清单（状态  增/删行  路径）：
  M     +1/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/cst-signing-tools.bb

关键 hunk 与逻辑：
    cst-signing-tools.bb（+1）：

        do_generate_keys[depends] += "openssl-native:do_populate_sysroot"

    因为 do_generate_keys 会调用 keys/ahab_pki_tree.sh，而该脚本内部调用
    openssl 生成 RSA/ECC 密钥和证书，需要先有原生 openssl。

与官方仓库的对应关系（分析）：
    最终 922e0f02a3 已删除 do_generate_keys、也删除了 git 仓库和在构建时
    生成密钥的流程，因此这一行在最终版本中不需要；如果逐提交复现到
    922e 之前，才需要保留。

坑点/影响：
    - 这行依赖是任务级别 depends，不是 recipe 的 DEPENDS；前者只在
      do_generate_keys 执行前保证 openssl-native 已 populate sysroot；
    - 构建时生成私钥会让 sstate 不可复现且私钥留在工作目录，生产不推荐。

### 14.33 f0b711ad11（2026-04-01）FIX: add SIGALG_RAWRSA and DOWNLOAD_SSL


commit：f0b711ad11ce3f9181531bd394af453da08574dc

目的与背景：
    给 SWUpdate defconfig 增加 raw RSA 签名算法和 SSL 下载支持：
    CONFIG_SIGALG_RAWRSA=y、CONFIG_DOWNLOAD_SSL=y。

文件清单（状态  增/删行  路径）：
  M     +2/-1  meta-myir-bsp/recipes-myir/swupdate/swupdate/defconfig

关键 hunk 与逻辑：
    swupdate/defconfig（+2/-1）：

        -#CONFIG_SIGALG_RAWRSA is not set
        +CONFIG_SIGALG_RAWRSA=y
        +CONFIG_DOWNLOAD_SSL=y

    原来 SIGALG_RAWRSA 是 not set，开启后才能配合 swupdate.cfg 的
    public-key-file 做 RSA 签名校验；DOWNLOAD_SSL 让 curl 下载支持 https。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/swupdate/swupdate/defconfig。
    如果使用 HTTPS OTA，确认 CONFIG_CURL_SSL / OPENSSL 相关配置与实际
    使用的 swupdate 版本匹配；用 `bitbake -c menuconfig swupdate` 或
    检查生成的 .config 核对最终值。

坑点/影响：
    - defconfig 第 15 行仍有 `# CONFIG_CURL_SSL is not set`，而后面加的是
      `CONFIG_DOWNLOAD_SSL=y`；不同 swupdate 版本 kconfig 依赖不同，
      只看文件文本不够，必须看构建后的 .config 和实际下载测试；
    - 公钥 swu_public.pem 在 7ae 才加入，这个提交时签名配置还未闭环；
    - 打开 ENCRYPTED_IMAGES 后是否真的需要加密，取决于 .swu 打包流程，
      不要以为签名=加密。

### 14.34 6306e66387（2026-04-03）FEAT: add board-info for swupdate hw&software version and check fw_env.config part


commit：6306e66387eca6c5dac1cd370aaa847a8def7da4

目的与背景：
    新增 board-info recipe：安装板级信息（分区布局、hwrevision、
    sw-versions）、myir-swupdate.sh 和 myir-swupdate.service；同时把
    board-info 加入 myir-image-emmc 和 myir-image-burn。

文件清单（状态  增/删行  路径）：
  A     +51/-0  meta-myir-bsp/recipes-myir/board-info/board-info.bb
  A     +4/-0  meta-myir-bsp/recipes-myir/board-info/board-info/board_part_info.conf
  A     +0/-0  meta-myir-bsp/recipes-myir/board-info/board-info/hwrevision
  A     +1/-0  meta-myir-bsp/recipes-myir/board-info/board-info/licenses/GPL-2
  A     +10/-0  meta-myir-bsp/recipes-myir/board-info/board-info/myir-swupdate.service
  A     +81/-0  meta-myir-bsp/recipes-myir/board-info/board-info/myir-swupdate.sh
  A     +4/-0  meta-myir-bsp/recipes-myir/board-info/board-info/sw-versions
  M     +1/-0  meta-myir-sdk/recipes-fsl/images/myir-image-burn.bb
  M     +1/-0  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb

关键 hunk 与逻辑：
    新增 7 个文件：
        board-info/board-info.bb（51 行）
        board-info/board-info/board_part_info.conf（4 行）
        board-info/board-info/hwrevision（空文件）
        board-info/board-info/licenses/GPL-2（1 行）
        board-info/board-info/myir-swupdate.service（10 行）
        board-info/board-info/myir-swupdate.sh（81 行）
        board-info/board-info/sw-versions（4 行）
    两个镜像各增加 board-info（+1 行）。

    初始内容：
        board_part_info.conf：
            EMMC_DEV=2
            SD_DEV=1
            ROOTFS_A_PART=2
            ROOTFS_B_PART=3   （7ae 改成 4）
        sw-versions：
            bootloader 1.0
            kernel 1.0
            rootfs 1.0
            MEasyTest-TRM 1.0 （7ae 删除 kernel/MEasyTest-TRM，增加 imx-boot）
        hwrevision：源文件为空，do_install 时用
            echo "${MACHINE} ${HW_MAJOR}.${HW_MINOR}" > hwrevision
            生成内容，默认 HW_MAJOR=1、HW_MINOR=0
        myir-swupdate.service：
            Description=SWUpdate daemon
            After=systemd-journald.service
            ExecStart=/etc/myir-swupdate.sh
            KillMode=mixed
            WantedBy=multi-user.target
            （注意没有 Type=oneshot）
        myir-swupdate.sh 初始版：
            - 读取 /etc/board_part_info.conf
            - check_root_part_cmdline 从 /proc/cmdline 取 root=
            - check_need_replace_env 根据当前 mmcblkX 设备修正
              /etc/fw_env.config
            - function_on_different_part：
                rootfs A：fw_setenv swu_mode 0 / boot_limit 3 /
                          mmcbootpart 2 / mmcbootpart_back 3，
                          写 /etc/myir-swupdate.cfg，URL 指向
                          http://192.168.1.20/MYD-LMX9X-IMAGE/myd-lmx9x.swu
                rootfs B：类似，mmcbootpart 3 / back 2，-e stable,alt
            - 末尾 source /etc/myir-swupdate.cfg 后直接
              swupdate $SWUPDATE_ARGS
        board-info.bb：
            inherit systemd，SYSTEMD_SERVICE=myir-swupdate.service，
            AUTO_ENABLE=enable；do_install 安装上述文件并生成 hwrevision；
            SRC_URI 使用 subdir=${BP}；源码 S 先写 ${WORKDIR} 又写
            ${WORKDIR}/${BP}（后者生效）。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/board-info/ + 两个镜像。
    注意最终 HEAD 的 myir-swupdate.sh 已被 7ae 重写为写
    /etc/swupdate/conf.d/99-myir-swupdate.conf，不再直接调用 swupdate；
    分区 B 也改为 4。建议直接移植 HEAD 版本的分区布局和脚本，再按需
    修正脚本中的 bashism、URL 硬编码和服务顺序问题（见第 15 章）。

坑点/影响：
    - 初始版本 ROOTFS_B_PART=3 和真实四分区布局不匹配，7ae 修正为 4；
    - 脚本 shebang 是 #!/bin/sh，但用了 bash 的 [[ ... =~ ]] 和 local，
      在 busybox ash 下可能运行失败；
    - myir-swupdate.service 缺 Type=oneshot（脚本运行完就退出），且与
      swupdate.service 没有明确先后顺序，存在启动竞态；
    - sw-versions 必须和 .swu 里的版本/兼容性检查对应，初始的
      `MEasyTest-TRM 1.0` 看着像另一个产品线复制过来的残留；
    - 初始 myir-swupdate.sh 直接把 swupdate 放在 oneshot 脚本中执行，
      升级长时间运行会阻塞服务；7ae 改成写 conf.d 后由 swupdate.service
      启动，更合理；
    - do_install 用 echo 覆盖源 hwrevision，源空文件只是占位；
    - `DESCRIPTION` 文案复制粘贴错误（说 driver request firmware），
      不影响构建但应修正。

### 14.35 e7c63ecf70（2026-04-08）FEAT: control emmc mount part for swupdate


commit：e7c63ecf70f28526c91d8fbc4c365aab26cd103d

目的与背景：
    覆盖 poky udev-extraconf 的 mount.sh，增加按 U-Boot 环境变量
    bootslot 过滤 eMMC 分区的逻辑：dualA 不挂 p3/p4，dualB 不挂 p1/p2，
    避免 A/B 双分区系统把非当前槽自动挂载。

文件清单（状态  增/删行  路径）：
  A     +266/-0  meta-myir-bsp/recipes-core/udev/udev-extraconf/mount.sh
  M     +2/-0  meta-myir-bsp/recipes-core/udev/udev-extraconf_%.bbappend

关键 hunk 与逻辑：
    1) 新增 mount.sh（266 行）：
       以 poky/meta/recipes-core/udev/udev-extraconf/mount.sh 为底，
       新增 should_ignore_mmcblk0_partition()（约 42 行）和调用点（3 行）：
           - 只匹配 /dev/mmcblk0p*
           - 通过 fw_printenv bootslot 取当前槽（需 fw_printenv 可用）
           - bootslot=dualA 时 part_num 为 3 或 4 返回 0（忽略）
           - bootslot=dualB 时 part_num 为 1 或 2 返回 0（忽略）
           - 其他情况返回 1（正常走自动挂载）
       在 ACTION=add 且 DEVNAME 非空、ID_FS_TYPE 或 cdrom media 的入口处：
           if should_ignore_mmcblk0_partition "$DEVNAME"; then exit 0; fi

    2) udev-extraconf_%.bbappend 增加 2 行（1 行内容 + 空行？）：
           SRC_URI += "file://mount.sh"
       靠原有 FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:" 找到
       recipes-core/udev/udev-extraconf/mount.sh，并覆盖 poky 的同名文件。

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-core/udev/udev-extraconf/mount.sh +
    udev-extraconf_%.bbappend。MYIR 并没有替换官方整个 bbappend，
    只是在官方文件里增加一行 SRC_URI。

坑点/影响：
    - 只匹配 /dev/mmcblk0p*；如果系统从 SD（mmcblk1）启动或 eMMC 枚举
      为 mmcblk1，过滤不生效；
    - fw_printenv 不存在或读取 bootslot 失败时返回 1（允许挂载），这是
      安全退化但会挂上不该挂的分区；
    - 依赖 U-Boot 环境变量 bootslot 必须是 dualA/dualB 精确值，其他值
      （空、大小写不同、旧版 dual）不会过滤；
    - 没有处理 p1/p3 的 boot 分区被自动挂载以外的其他路径；
    - mount.sh 整文件覆盖，poky 升级 mount.sh 的修复不会自动继承，需要
      定期对比 poky 原版（可以用 diff 看除了新增函数外的 hunk）。

### 14.36 7ae0dfb139（2026-04-16）FIX: use myir publick key and support for http OTA


commit：7ae0dfb139075ca9de3a8e8d5f7acd464cfc7fe8

目的与背景：
    修正 OTA 配置：把 ROOTFS_B_PART 从 3 改为 4（匹配真实四分区）、
    重写 myir-swupdate.sh 改为写 /etc/swupdate/conf.d/99-myir-swupdate.conf
    （不再直接调用 swupdate/fw_setenv），精简 sw-versions 为 3 行，
    加入 MYIR 的 SWUpdate 公钥 swu_public.pem 和带日志/不重装策略的
    swupdate.cfg，并通过 bbappend 追加到 SWUpdate SRC_URI。

文件清单（状态  增/删行  路径）：
  M     +1/-1  meta-myir-bsp/recipes-myir/board-info/board-info/board_part_info.conf
  M     +18/-16  meta-myir-bsp/recipes-myir/board-info/board-info/myir-swupdate.sh
  M     +1/-2  meta-myir-bsp/recipes-myir/board-info/board-info/sw-versions
  A     +9/-0  meta-myir-bsp/recipes-myir/swupdate/swupdate/swu_public.pem
  A     +7/-0  meta-myir-bsp/recipes-myir/swupdate/swupdate/swupdate.cfg
  M     +3/-0  meta-myir-bsp/recipes-myir/swupdate/swupdate_%.bbappend

关键 hunk 与逻辑：
    1) board_part_info.conf：ROOTFS_B_PART 3 -> 4

    2) myir-swupdate.sh（+18/-16）：
       - check_root_part_cmdline 增加 echo current_rootfs
       - function_on_different_part 改为：
           part_num=${current_rootfs##*p}
           mkdir -p /etc/swupdate/conf.d
           case "$part_num" in
           ${ROOTFS_A_PART}) 写 99-myir-swupdate.conf：
               SWUPDATE_ARGS="-v -d -uhttp://192.168.40.241/\
               myir_1.0_LF_v6.12.49_2.1.0_singlecopy_emmc_image_20260415_sign.swu \
               -e stable,dualA_to_dualB"
               SWUPDATE_WEBSERVER_ARGS=""
           ${ROOTFS_B_PART}) 同上，但 -e stable,dualB_to_dualA
           *) echo con not distinguish part; exit 1
           esac
           cat 99-myir-swupdate.conf
       - 删除末尾 source /etc/myir-swupdate.cfg 和 swupdate $SWUPDATE_ARGS
         （不再在脚本里直接运行 swupdate）
       - 也不再调用 fw_setenv 写 swu_mode/boot_limit/mmcbootpart

    3) sw-versions：
       bootloader 1.0
       rootfs 1.0
       imx-boot 1.0
       （删除 kernel 1.0、MEasyTest-TRM 1.0）

    4) 新增 swupdate/swupdate/swu_public.pem（9 行 RSA 公钥）

    5) 新增 swupdate/swupdate/swupdate.cfg（7 行）：
       globals :
       {
               public-key-file = "/etc/swu_public.pem";
               loglevel = 4;
               syslog = true;
               no-reinstalling = "1.0";
       };

    6) swupdate_%.bbappend 增加 3 行：
       SRC_URI += "file://swu_public.pem"
       SRC_URI += "file://swupdate.cfg"
       （外加一个空行）

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/board-info/ 和
    meta-imx-bsp/recipes-myir/swupdate/。
    分析上要注意 URL、版本号、环境名（stable,dualA_to_dualB）
    做成可配置变量/生成脚本，不要把 192.168.40.241 和 2.1.0 镜像名
    硬编码；同时验证 swupdate.cfg 与公钥的覆盖顺序（见 15.11）。

坑点/影响：
    - swupd 公钥是真实验证公钥，私钥不在本仓库，但镜像 URL 是内网测试
      地址且文件名含 2.1.0，和 6.12.49-2.2.0 不一致，只是示例；
    - 脚本用 ${current_rootfs##*p} 取分区号，前提是 current_rootfs 形如
      mmcblk0p2；如果 root=PARTUUID=... 或 root=/dev/sda2 等会失败；
    - 写 conf.d 与 swupdate.service 启动之间没有 Before= 依赖，可能
      swupdate 先启动读到空参数；
    - no-reinstalling = "1.0" 会阻止相同版本 1.0 重装，升级版本时必须
      同步更新 sw-versions 和 swupdate.cfg，否则会被拒绝；
    - 删除了 fw_setenv 逻辑后，A/B 槽切换、bootcount/upgrade_available
      等由谁维护需要和 U-Boot/SWUpdate 打包配置一起确认，不能只看这个
      脚本。

### 14.37 78ba402379（2026-04-16）FEAT: update kernel commit for DM crypto


commit：78ba40237999f3d832347e437cfbf1ddfe618953

目的与背景：
    更新 Kernel SRCREV，以包含 DM crypto（设备映射 cryptodev/CAAM 相关）
    修复/支持。

文件清单（状态  增/删行  路径）：
  M     +1/-1  meta-myir-bsp/recipes-kernel/linux/linux-imx_6.12.bb

关键 hunk 与逻辑：
    linux-imx_6.12.bb（+1/-1）：

        -SRCREV = "a5d4142d80bf2f27df5291ea799370062cfa6c91"
        +SRCREV = "6d0e8cd9ab1d64e7b8c9ac124c9dd0c233f9642a"

    仓库和分支仍是：
        git://github.com/MYiR-Dev/myir-imx-linux.git
        SRCBRANCH = "develop_6.12.49"

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-kernel/linux/linux-imx_6.12.bb。
    最终 HEAD 直接使用 6d0e8cd9...；a5d4142d... 只是中间提交的版本。

坑点/影响：
    - 内核源码内容不在本指南范围，具体 DM crypto 驱动/DTS 改动见
      uboot与kernel移植参考指南；
    - 仅固定 SRCREV 不等于内核镜像更新，`bitbake virtual/kernel` 需
      cleansstate/shared state 感知 SRCREV 变化，必要时 -c cleansstate；
    - 如果内核仓库分支被重写，固定 SRCREV 对象可能无法拉取，最好保留
      归档/镜像。

### 14.38 922e0f02a3（2026-04-30）FIX:Fix the replacement method for public key, private key, and configuration files


commit：922e0f02a31ea47dc81743ee6e25f87294d26677

目的与背景：
    重写 cst-signing-tools：不再从 GitHub 拉 cst-tools、也不在构建时
    生成密钥，而是把 crts-key.tar.gz（包含 keys/crts/linux64 工具）以及
    CST 文档/CSF 模板直接放在 recipe 的 files/ 下，由 do_deploy 部署到
    DEPLOY_DIR_IMAGE/cst-signing。

文件清单（状态  增/删行  路径）：
  M     +26/-66  meta-myir-bsp/recipes-myir/cst-signing-tools/cst-signing-tools.bb
  A     +542/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/files/Release_Notes.txt
  A     +70/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/files/Software_Content_Register_CST.txt
  A     (binary) +-/--  meta-myir-bsp/recipes-myir/cst-signing-tools/files/crts-key.tar.gz
  A     +21/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_boot_image.txt
  A     +21/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_linux_hdmi_img.txt
  A     +21/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_linux_img.txt
  A     +21/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_linux_lvds_img.txt
  A     +21/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_linux_rgb_img.txt
  A     +21/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_uboot_atf.txt
  A     +1/-0  meta-myir-bsp/recipes-myir/cst-signing-tools/files/licenses/GPL-2

关键 hunk 与逻辑：
    1) cst-signing-tools.bb 79 行 -> 40 行（+26/-66）：
       - 删除 Description、git SRC_URI/SRCREV、DEPENDS、do_generate_keys、
         addtask generate_keys、PACKAGES=""
       - LICENSE 改为 GPL-2.0-only，LIC_FILES_CHKSUM 指向
         files/licenses/GPL-2
       - inherit deploy
       - FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
       - SRC_URI：
           file://crts-key.tar.gz
           file://licenses/GPL-2;subdir=${BP}
           file://csf_boot_image.txt
           file://csf_linux_img.txt
           file://csf_linux_hdmi_img.txt
           file://csf_linux_lvds_img.txt
           file://csf_linux_rgb_img.txt
           file://csf_uboot_atf.txt
           file://Release_Notes.txt
           file://Software_Content_Register_CST.txt
       - S = "${WORKDIR}/crts-key"
         （tar 包解压后顶层目录是 crts-key；base.bbclass 的兼容逻辑会把
          UNPACKDIR/crts-key 移到 WORKDIR/crts-key）
       - do_compile[noexec]="1"、do_install[noexec]="1"
       - do_deploy：
           install -d ${DEPLOYDIR}/cst-signing
           cp -r ${S}/keys ${DEPLOYDIR}/cst-signing/
           cp -r ${S}/crts ${DEPLOYDIR}/cst-signing/
           cp -r ${S}/linux64 ${DEPLOYDIR}/cst-signing/
           for f in ${THISDIR}/files/*.txt; do
               install -m 0644 "$f" ${DEPLOYDIR}/cst-signing/
           done
       - addtask deploy after do_unpack before do_build

    2) 新增 10 个文件：
       files/crts-key.tar.gz（15,599,522 字节，二进制）
       files/Release_Notes.txt（542 行）
       files/Software_Content_Register_CST.txt（70 行）
       files/csf_boot_image.txt（21 行）
       files/csf_linux_img.txt（21 行）
       files/csf_linux_hdmi_img.txt（21 行）
       files/csf_linux_lvds_img.txt（21 行）
       files/csf_linux_rgb_img.txt（21 行）
       files/csf_uboot_atf.txt（21 行）
       files/licenses/GPL-2（1 行）

与官方仓库的对应关系（分析）：
    落点：meta-imx-bsp/recipes-myir/cst-signing-tools/。
    分析与后续修正建议：
      - 若只是学习，可保留目录结构和脚本格式，但不要把真实私钥
        （keys/*.pem/key_pass.txt 等）提交到公共仓库；
      - 用 SRC_URI + ${UNPACKDIR} 代替 do_deploy 里直接读 ${THISDIR}；
      - 确认 cst 工具在 host x86_64 上可执行，以及 cst 模板内的路径/
        密钥文件名和 crts-key 里实际文件匹配；
      - 量产使用自己的 PKI，不沿用 MYIR tar 包里的密钥。

坑点/影响：
    - crts-key.tar.gz 含私钥/证书和密码文件（如 key_pass.txt），并且已经
      提交进 git；这是最严重的安全问题，学习分支不要把它推到公开仓库；
    - tar 包 15.6MB 进 git，仓库体积大；
    - do_deploy 直接遍历 ${THISDIR}/files/*.txt，绕过了 fetch/unpack，
      对 sstate/源码归档不友好，也把 Release_Notes/SCR 一起部署到
      DEPLOYDIR/cst-signing；
    - LICENSE = GPL-2.0-only 只针对 recipe/脚本？CST 工具和证书的实际
      license 要看 Release_Notes/SCR，不能简单套 GPL-2；
    - `addtask deploy after do_unpack before do_build` 没有显式
      `addtask deploy before do_build` 的 other deps；实际能部署是因为
      imx-boot do_compile 条件依赖了 cst-signing-tools:do_deploy；
      单独 bitbake cst-signing-tools 时也要确认 deploy 任务被触发；
    - 之前 b099f9ef62 的 openssl-native 依赖、do_generate_keys 相关逻辑
      在这个提交后全部作废，如果只按最终版落地就不会遇到它们。


## 十五、关键文件逐 hunk 详细分析


这一章不再按提交顺序讲，而是按“文件”讲：把 MYIR 真正改过或新增的
关键文件全文/关键 hunk 拿出来，逐行说明它做什么、为什么这么写、
与官方文件的对应关系、有哪些坑。

所有路径仍以 MYIR 仓库为基准；与官方仓库路径的大致对应为：

    meta-myir-bsp/... -> meta-imx/meta-imx-bsp/...
    meta-myir-sdk/... -> meta-imx/meta-imx-sdk/...
    tools/myir-setup-release.sh -> tools/imx-setup-release.sh

板级 machine/include 的官方母本在 meta-freescale（见 4.9 节、6.4 节）。

### 15.1 myd-lmx9x-11x11.conf（machine 主配置）


当前工作区全文（nl -ba 行号；第 16 行是未提交修改后的 sd_2g）：

     1
     2  require include/myir-lmx9x-evk.inc
     3
     4
     5
     6  KERNEL_DEVICETREE_BASENAME = "myd-lmx9x-11x11"
     7  IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"
     8  KERNEL_DEVICETREE:append:use-nxp-bsp = " \
     9   		myir/${KERNEL_DEVICETREE_BASENAME}.dtb \
    10   		myir/${KERNEL_DEVICETREE_BASENAME}-hdmi.dtb \
    11  		myir/${KERNEL_DEVICETREE_BASENAME}-lvds.dtb \
    12      myir/${KERNEL_DEVICETREE_BASENAME}-rgb.dtb \
    13   "
    14
    15  UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"
    16  UBOOT_CONFIG ??= "sd_2g"
    17
    18
    19  UBOOT_CONFIG[sd_1g]      = "${KERNEL_DEVICETREE_BASENAME}_1g_defconfig,sdcard"
    20  UBOOT_CONFIG[sd_2g]      = "${KERNEL_DEVICETREE_BASENAME}_2g_defconfig,sdcard"
    21
    22  DDR_FIRMWARE_NAME = " \
    23      lpddr4_dmem_1d_v202201.bin \
    24      lpddr4_dmem_2d_v202201.bin \
    25      lpddr4_imem_1d_v202201.bin \
    26      lpddr4_imem_2d_v202201.bin \
    27  "
    28
    29  WKS_FILE_DEPENDS:append:imx-nxp-bsp = " imx-m33-demos"
    30  IMAGE_BOOT_FILES:append:imx-nxp-bsp = " \
    31      mcore-demos/imx93-11x11-evk_m33_TCM_rpmsg_lite_pingpong_rtos_linux_remote.bin \
    32      mcore-demos/imx93-11x11-evk_m33_TCM_rpmsg_lite_str_echo_rtos.bin \
    33      mcore-demos/imx93-11x11-evk_m33_TCM_sai_low_power_audio.bin \
    34  "
    35
    36
    37  # Set time zone
    38  DEFAULT_TIMEZONE = "Asia/Shanghai"
    39
    40  IMAGE_FSTYPES:append = " ext4"
    41
    42  #DISTRO_FEATURES:append = " secure-boot"
    43
    44  UBOOT_SIGN_ENABLE = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '1', '0', d)}"
    45
    46  KERNEL_CONTAINER_TARGETS = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '1', '0', d)}"
    47
    48  SECURE_BOOT_FILES = " \
    49      os_cntr_signed.bin \
    50      os_cntr_signed_lvds.bin \
    51      os_cntr_signed_rgb.bin \
    52      os_cntr_signed_hdmi.bin \
    53  "
    54
    55  IMAGE_BOOT_FILES:append:imx-nxp-bsp = " \
    56   ${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '${SECURE_BOOT_FILES}', '', d)} \
    57  "

逐行/逐块解释：

    第 1~5 行：空行 + require include/myir-lmx9x-evk.inc。
        注意 require 是相对 conf/machine/ 的 include 路径；如果你把
        两个文件都放在 meta-freescale/conf/machine/，这里仍是
        `require include/myir-lmx9x-evk.inc`。如果把 include 放别的层，
        要改成 `require conf/machine/include/myir-lmx9x-evk.inc` 或
        确认 BBPATH 能找到。

    第 6 行：KERNEL_DEVICETREE_BASENAME = "myd-lmx9x-11x11"。
        板级 DTB 的基础名；后面的 DTB、U-Boot defconfig、脚本名都
        围绕它展开。换板时改这一处，并同步 U-Boot defconfig 和
        内核 DTS 文件名。

    第 7 行：IMX_KERNEL_CONFIG_AARCH64 = "${...}_defconfig"。
        在 machine 里指定内核 defconfig 为 myd-lmx9x-11x11_defconfig。
        这要求 linux-imx_6.12.bb 中对应变量是 ?= 而不是 =，否则
        recipe 的强赋值会覆盖这里；MYIR 在 dc3062a4d9 正是为此改
        了 linux-imx_6.12.bb。

    第 8~13 行：KERNEL_DEVICETREE:append:use-nxp-bsp。
        只有在 use-nxp-bsp override 生效（IMX_DEFAULT_BSP = "nxp"）
        时才追加 4 个 DTB：
            myir/myd-lmx9x-11x11.dtb
            myir/myd-lmx9x-11x11-hdmi.dtb
            myir/myd-lmx9x-11x11-lvds.dtb
            myir/myd-lmx9x-11x11-rgb.dtb
        注意这里是 :append，不是强赋值；如果官方 imx93-evk.inc 的
        KERNEL_DEVICETREE 仍然存在，会合并。MYIR 在 606 删除了
        include 中的 KERNEL_DEVICETREE，因此这里实际就是最终列表。
        `\` 续行和缩进不影响变量展开，但每行末尾必须有空格分隔。

    第 15 行：UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"。
        U-Boot 使用的 DTB 名。对应 U-Boot 源码里的 DTS/DTB 文件名，
        且 imx-mkimage 会用这个 dtb 打包进 flash.bin。
        它和 KERNEL_DEVICETREE 第一个 dtb 同名；如果未来 imx-boot
        逻辑改用 UBOOT_DTB_NAME 时要注意一致。

    第 16 行：UBOOT_CONFIG ??= "sd_2g"（当前工作区）。
        仓库 HEAD 里是 "sd_1g"；工作区未提交改动把它改成了 sd_2g。
        这决定默认用 2G 内存版本的 defconfig。用 ??= 是合适的：
        local.conf、distro conf 或别的 layer 可以覆盖。
        注意 `UBOOT_CONFIG` 的值是 key（sd_1g/sd_2g），实际 defconfig
        名字由第 19~20 行定义。

    第 19~20 行：UBOOT_CONFIG[key] = "defconfig,sdcard"。
        sd_1g -> myd-lmx9x-11x11_1g_defconfig,sdcard
        sd_2g -> myd-lmx9x-11x11_2g_defconfig,sdcard
        这些 defconfig 必须存在于 MYIR 的 U-Boot 仓库
        （configs/ 下）；如果不存在，编译 U-Boot 会失败。
        同一 key 还会被 include 的 IMXBOOT_TARGETS 条件判断引用。

    第 22~27 行：DDR_FIRMWARE_NAME。
        这是 imx-boot 打包 DDR 训练固件用的四个 lpddr4 bin 文件名。
        必须和 NXP firmware-imx / imx-boot 中实际提供的文件一致；
        换 DDR 类型/版本时要更新。

    第 29 行：WKS_FILE_DEPENDS:append:imx-nxp-bsp = " imx-m33-demos"。
        wic 生成镜像时依赖 imx-m33-demos recipe，这样 IMAGE_BOOT_FILES
        里引用的 M33 demo 才会先生成/deploy。

    第 30~34 行：IMAGE_BOOT_FILES:append:imx-nxp-bsp。
        把 3 个 M33 TCM demo 二进制放进 boot 分区：
            rpmsg_lite_pingpong_rtos_linux_remote.bin
            rpmsg_lite_str_echo_rtos.bin
            sai_low_power_audio.bin
        初始提交 606 还有 low_power_wakeword.bin 和 power_mode_switch.bin，
        0ab6860308 删掉了这两条（commit 说明是 add myir-image-core，
        实际也顺手精简了 machine 的 boot 文件）。注意这些路径前缀
        `mcore-demos/imx93-11x11-evk_...` 仍使用 NXP EVK 名称，
        因为 demo recipe 的产物名就是如此，不是 MYIR 板名。

    第 37~38 行：DEFAULT_TIMEZONE = "Asia/Shanghai"。
        设置默认时区。需要镜像安装 tzdata 并配合 /etc/localtime；
        MYIR 在主镜像中安装了 tzdata。burn 镜像未安装 tzdata。

    第 40 行：IMAGE_FSTYPES:append = " ext4"。
        在默认镜像类型基础上追加 ext4，保证生成
        myir-image-emmc-myd-lmx9x-11x11.rootfs.ext4，供 factory burn
        的 rootfs-full.ext4 打包使用。注意 `:append = " ext4"` 的
        前导空格不能丢。

    第 42 行：#DISTRO_FEATURES:append = " secure-boot"。
        默认注释，secure-boot 关闭。写入 DISTRO_FEATURES 后，第 44/46
        行的 bb.utils.contains 会返回 1。你也可以在 local.conf 中加
        DISTRO_FEATURES:append = " secure-boot" 来启用，但建议固定
        在配置中而不是临时手改。

    第 44 行：UBOOT_SIGN_ENABLE。
        用 bb.utils.contains('DISTRO_FEATURES','secure-boot','1','0',d)
        把 distro feature 转成字符串 1/0；imx-boot 的 do_compile 条件和
        U-Boot 签名逻辑会读取它。

    第 46 行：KERNEL_CONTAINER_TARGETS。
        同样由 secure-boot 控制，目前主要被 imx-boot 的
        do_compile[depends] 用来决定是否依赖 virtual/kernel:do_deploy。

    第 48~53 行：SECURE_BOOT_FILES。
        列出内核容器签名产物名：os_cntr_signed.bin（对应主 dtb）、
        os_cntr_signed_lvds.bin、os_cntr_signed_rgb.bin、
        os_cntr_signed_hdmi.bin。它们由 imx-boot 在 secure-boot 打开时
        用 CST 签名生成；顺序要和 KERNEL_DEVICETREE 的 4 个 dtb 对应。

    第 55~57 行：条件追加 IMAGE_BOOT_FILES。
        当 secure-boot 打开时，把 SECURE_BOOT_FILES 加入 boot 分区，
        这样 U-Boot/OTA 能拿到签名的 kernel container；关闭时为空。
        注意第 56 行字符串里 `'${SECURE_BOOT_FILES}'` 是在 BitBake
        解析时展开的，如果变量里有多行空格，追加结果也带换行；
        用 bitbake -e 检查最终 IMAGE_BOOT_FILES。

历史变更与对应关系分析：

    6061194346：新建 myd-lmx9x.conf（后来改名），有 base/rgb dtb、
                UBOOT_CONFIG sd_1g、5 个 M33 boot 文件。
    dc3062a4d9：改名 myd-lmx9x-11x11.conf；加 IMX_KERNEL_CONFIG_AARCH64、
                base/lvds dtb、UBOOT_CONFIG[sd_1g]/[sd_2g]。
    0ab6860308：删 2 个 M33 boot 文件。
    46baff4da5：加 DEFAULT_TIMEZONE。
    eb10420cd5：加 -hdmi.dtb。
    ee83d9bbfe：加 IMAGE_FSTYPES ext4、secure-boot 变量、SECURE_BOOT_FILES。
    de0d81c955：注释 DISTRO_FEATURES secure-boot。
    工作区未提交：UBOOT_CONFIG ??= "sd_1g" -> "sd_2g"。

    与官方仓库的对应关系：
        方案 1：hub/meta-freescale/conf/machine/myd-lmx9x-11x11.conf
        方案 2：hub/meta-imx/meta-imx-bsp/conf/machine/myd-lmx9x-11x11.conf
    两种都保持 `require include/myir-lmx9x-evk.inc` 和 include 同层
    （或修正 require 路径）。文件模式用 100644，不要复制 MYIR 仓库的
    100755。

### 15.2 myir-lmx9x-evk.inc（SoC 级 machine include）


当前全文（nl -ba）：

     1  MACHINEOVERRIDES =. "mx93:"
     2
     3  require conf/machine/include/imx-base.inc
     4  require conf/machine/include/arm/armv8-2a/tune-cortexa55.inc
     5
     6  MACHINE_FEATURES += "pci wifi "
     7  MACHINE_FEATURES:append:use-nxp-bsp = " optee jailhouse  dpdk "
     8
     9  MACHINE_FIRMWARE:append:use-nxp-bsp = " "
    10
    11
    12
    13
    14  IMX_DEFAULT_BOOTLOADER:use-nxp-bsp = "u-boot-imx"
    15  IMX_DEFAULT_BOOTLOADER:use-mainline-bsp = "u-boot-fslc"
    16
    17  LOADADDR = ""
    18  UBOOT_SUFFIX = "bin"
    19  UBOOT_MAKE_TARGET = ""
    20
    21  SPL_BINARY = "spl/u-boot-spl.bin"
    22
    23
    24  # Set ATF platform name
    25  ATF_PLATFORM = "imx93"
    26
    27
    28  IMXBOOT_TARGETS = \
    29      "${@bb.utils.contains('UBOOT_CONFIG',   'sd', '${IMXBOOT_TARGETS_SD}', \
    30      		bb.utils.contains('UBOOT_CONFIG',  'sd_1g', '${IMXBOOT_TARGETS_SD}', \
    31      		bb.utils.contains('UBOOT_CONFIG',  'sd_2g', '${IMXBOOT_TARGETS_SD}', \
    32                                                    'INVALID',d), d), d)}"
    33  # Note different SD targets for different Glitch Detection (GDET) modes:
    34  # | Target                     | Glitch Detection                                 |
    35  # | flash_singleboot           | None                                             |
    36  # | flash_singleboot_gdet      | Enabled                                          |
    37  # | flash_singleboot_gdet_auto | Enabled during EdgeLock Secure Enclave API calls |
    38  IMXBOOT_TARGETS_SD   = "flash_singleboot flash_singleboot_gdet flash_singleboot_gdet_auto"
    39  IMXBOOT_TARGETS_ECC  = "flash_singleboot"
    40  IMXBOOT_TARGETS_FSPI = "flash_singleboot_flexspi"
    41
    42  IMX_BOOT_SOC_TARGET = "iMX9"
    43  IMX_BOOT_SEEK = "32"
    44
    45  # We have to disable SERIAL_CONSOLE due to auto-serial-console
    46  SERIAL_CONSOLES = "115200;ttyLP0"
    47
    48  IMX_DEFAULT_BSP = "nxp"

逐行/逐块解释：

    第 1 行：MACHINEOVERRIDES =. "mx93:"。
        把 mx93 加入 overrides 前面，使 :mx93 / :mx93-nxp-bsp 等
        overrides 生效。注意 `=.` 是 prepend 语义，不是普通 +=。

    第 3~4 行：require imx-base.inc 和 tune-cortexa55.inc。
        imx-base.inc 在 meta-freescale/conf/machine/include/，
        tune 文件也在 meta-freescale；通过 BBPATH 找到。
        这两个文件提供 i.MX 的 SoC 通用默认值、架构 tune、默认
        bootloader/kernel/image 配置。

    第 6 行：MACHINE_FEATURES += "pci wifi "。
        声明本板支持 PCI 和 Wi-Fi；会影响 packagegroup、镜像功能包
        和某些 recipe 的 COMPATIBLE_MACHINE。尾部多一个空格无影响。

    第 7 行：MACHINE_FEATURES:append:use-nxp-bsp = " optee jailhouse  dpdk "。
        只在 NXP BSP 模式下追加 OP-TEE、Jailhouse、DPDK 特性。
        注意两个空格和尾随空格只是文本美观问题；但用 :append 时
        前导空格是必须的。

    第 9 行：MACHINE_FIRMWARE:append:use-nxp-bsp = " "。
        这行只是向 MACHINE_FIRMWARE 追加一个空格，并不能移除
        imx-base.inc / 其他 include 中已有的 firmware，也不会清空
        imx93-evk.inc 原来的 ethos-u-firmware。MYIR 可能是想通过
        覆盖/清空默认固件来减少打包内容，但 append 空格达不到这个
        目的；要删除已有项必须用：
            MACHINE_FIRMWARE:remove:use-nxp-bsp = " ethos-u-firmware"
        或者重新赋值。这是一个值得注意的写法；分析时先确认
        实际需要哪些 firmware，再判断这个空 append 是否是遗留。

    第 11~13 行：空行。这里原本在 606 中有 KERNEL_DEVICETREE 和
        UBOOT_DTB_NAME，在 dc3062a4d9 把这两项移到 machine conf 后
        留下空行，没有功能影响。

    第 14~15 行：IMX_DEFAULT_BOOTLOADER。
        use-nxp-bsp 用 u-boot-imx；use-mainline-bsp 用 u-boot-fslc。
        和 IMX_DEFAULT_BSP 配合决定实际 bootloader recipe。

    第 17~21 行：U-Boot/SPL 基础变量。
        LOADADDR = ""：i.MX93 的 U-Boot 打包不需要传统 loadaddr；
        UBOOT_SUFFIX = "bin"；
        UBOOT_MAKE_TARGET = ""（使用 recipe 默认目标）；
        SPL_BINARY = "spl/u-boot-spl.bin"（SPL 产物路径）。
        这些是 imx93-evk.inc 的通用设置，不是 MYIR 新发明。

    第 24~25 行：ATF_PLATFORM = "imx93"。
        告诉 imx-atf recipe 编译哪个平台；imx93 对应 Cortex-A55 +
        i.MX93 的 ATF 平台配置。

    第 28~32 行：IMXBOOT_TARGETS 条件选择。
        根据 UBOOT_CONFIG 的值：
            sd     -> IMXBOOT_TARGETS_SD
            sd_1g  -> IMXBOOT_TARGETS_SD
            sd_2g  -> IMXBOOT_TARGETS_SD
            其他   -> INVALID
        相比官方 imx93-evk.inc 的版本（识别 sd/ecc/fspi），MYIR 删除了
        ecc 和 fspi 两个分支，改成识别 sd_1g/sd_2g。因此：
        - 如果 UBOOT_CONFIG 写成 sd/ecc/fspi 会得到 INVALID（但
          sd 仍保留，兼容旧配置）；
        - 第 39~40 行 IMXBOOT_TARGETS_ECC/FSPI 虽保留但没有条件
          引用，属于未使用变量；
        - UBOOT_CONFIG 的 key 必须和这里一致，否则 make 的 target 为空
          或 INVALID。

    第 33~37 行：GDET 注释说明。
        三种 SD 打包目标：
            flash_singleboot：无 glitch detection
            flash_singleboot_gdet：开启 GDET
            flash_singleboot_gdet_auto：只在 ELE API 调用期间开启
        这些是 i.MX93 安全/防故障注入相关的 mkimage 目标。

    第 42~43 行：IMX_BOOT_SOC_TARGET = "iMX9"，IMX_BOOT_SEEK = "32"。
        imx-mkimage 的 SOC 参数是 iMX9（不是 iMX93），
        以及 flash.bin 中 U-Boot 偏移 32（单位由 mkimage 规则决定）。
        必须与 imx-boot_1.0.bb 中 BOOT_STAGING:mx93-generic-bsp =
        "${S}/iMX93" 及 mkimage 的 soc.mak 一致。

    第 45~46 行：SERIAL_CONSOLES = "115200;ttyLP0"。
        选择 LPUART0 115200 作为串口控制台。注释说“disable SERIAL_CONSOLE
        due to auto-serial-console”，实际是设置 SERIAL_CONSOLES 变量
        （systemd/getty 用）。换调试串口要改 ttyLPx 和波特率。

    第 48 行：IMX_DEFAULT_BSP = "nxp"。
        生成 use-nxp-bsp override，决定使用 NXP 的 bootloader/kernel/
        firmware 配置；如果改成 mainline，需要完整验证 mainline 路径。

和官方 imx93-evk.inc 的差异（逐项）：

    官方（meta-freescale/conf/machine/include/imx93-evk.inc）：
        MACHINE_FEATURES += "pci wifi bluetooth"
        MACHINE_FEATURES:append:use-nxp-bsp = " optee jailhouse nxpiw612-sdio dpdk nxpwifi-all-sdio"
        MACHINE_FIRMWARE:append:use-nxp-bsp = " ethos-u-firmware"
        KERNEL_DEVICETREE = "freescale/${KERNEL_DEVICETREE_BASENAME}.dtb"
        UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"
        UBOOT_CONFIG ??= "sd"
        UBOOT_CONFIG[sd]   = "${UBOOT_CONFIG_BASENAME}_defconfig,sdcard"
        UBOOT_CONFIG[ecc]  = "${UBOOT_CONFIG_BASENAME}_inline_ecc_defconfig"
        UBOOT_CONFIG[fspi] = "${UBOOT_CONFIG_BASENAME}_defconfig"
        IMXBOOT_TARGETS 判断 sd/ecc/fspi
        （其余 LOADADDR/UBOOT_SUFFIX/SPL/ATF/BOOT_SOC_TARGET/SEEK/
          SERIAL_CONSOLES 基本一致）

    MYIR：
        去掉 bluetooth、nxpiw612-sdio、nxpwifi-all-sdio、
        ethos-u-firmware（用空 append 代替 remove，见第 9 行）；
        删除 KERNEL_DEVICETREE/UBOOT_DTB_NAME（改由 board machine 定义）；
        删除 UBOOT_CONFIG sd/ecc/fspi 定义（改由 board machine 定义）；
        IMXBOOT_TARGETS 只认 sd/sd_1g/sd_2g；
        保留未使用的 IMXBOOT_TARGETS_ECC/FSPI。

    与官方仓库的对应关系（推荐方案 1）：
        hub/meta-freescale/conf/machine/include/myir-lmx9x-evk.inc
        这样和官方 imx93-evk.inc 同目录，board conf 也在
        hub/meta-freescale/conf/machine/myd-lmx9x-11x11.conf，
        结构完全同构。

坑点：

    - 第 9 行空 append 不能清空官方 MACHINE_FIRMWARE；要么显式
      remove ethos-u-firmware，要么确认保留它也能接受；
    - ECC/FSPI 变量保留但不被引用，容易让后续维护者误以为支持
      ECC/FSPI 启动；
    - UBOOT_CONFIG key 与 IMXBOOT_TARGETS 判断必须同步改；
    - include 中不再定义 KERNEL_DEVICETREE，单独使用该 include 的
      其他 machine 会缺少 DTB 配置（当前只有 MYIR board 使用它）；
    - 文件模式 100755 是噪音，应改为 100644。

### 15.3 myir-image-emmc.bb（主镜像）


全文（nl -ba）：

     1  # Copyright 2018-2026 MYIR
     2  # Released under the MIT license (see COPYING.MIT for the terms)
     3
     4  DESCRIPTION = "This is the basic core image with minimal tests"
     5
     6  inherit core-image
     7
     8  IMAGE_FEATURES += " \
     9      tools-profile \
    10      tools-sdk \
    11      splash \
    12      nfs-client \
    13      tools-debug \
    14      ssh-server-openssh \
    15      tools-testapps \
    16      hwcodecs \
    17      allow-empty-password \
    18      allow-root-login \
    19      empty-root-password \
    20      post-install-logging \
    21      ${@bb.utils.contains('DISTRO_FEATURES', 'wayland', 'weston','', d)} \
    22  "
    23
    24  SDKIMAGE_FEATURES:append = " \
    25      staticdev-pkgs \
    26  "
    27
    28  IMAGE_INSTALL += " \
    29      ${@bb.utils.contains('DISTRO_FEATURES', 'x11 wayland', 'weston-xwayland xterm', '', d)} \
    30      ${@bb.utils.contains('MACHINE_FEATURES', 'crrm', 'imx-secure-enclave-crrm', '', d)} \
    31      firmwared \
    32      packagegroup-imx-core-tools \
    33      packagegroup-imx-security \
    34      curl \
    35      ${CLINFO} \
    36      v4l-utils \
    37      tcpdump \
    38      u-boot-imx-env \
    39      libubootenv \
    40      libubootenv-bin \
    41      uboot-env \
    42      tzdata \
    43      tslib \
    44      tslib-calibrate \
    45      tslib-conf \
    46      tslib-uinput \
    47      tslib-tests \
    48      iperf3 \
    49      alsa-utils \
    50      serialcheck \
    51      libdrm-tests \
    52      sqlite3 \
    53      auto-wifi \
    54      hostapd \
    55      autorun-script \
    56      ppp \
    57      ppp-quectel \
    58      myir-test-function \
    59      ${SWUPDATE} \
    60      ${OPTEE_TEST} \
    61      myir-lvgl \
    62      myir-tools \
    63      board-info \
    64  "
    65
    66  CLINFO              ?= ""
    67  CLINFO:imxgpu        = "clinfo"
    68  CLINFO:mx8mm-nxp-bsp = ""
    69  CLINFO:mx7-nxp-bsp   = ""
    70
    71  DOCKER            ?= ""
    72  DOCKER:mx8-nxp-bsp = "docker"
    73  DOCKER:mx9-nxp-bsp = "docker"
    74
    75
    76  SWUPDATE          ?= ""
    77  SWUPDATE:mx9-nxp-bsp = "lua swupdate swupdate-www swupdate-progress swupdate-client swupdate-tools-ipc systemd-swusys json-c"
    78
    79  OPTEE_TEST          ?= ""
    80  OPTEE_TEST:mx9-nxp-bsp = "lvm2 optee-test python3-cryptography optee-examples openssl"
    81
    82  export IMAGE_BASENAME = "myir-image-emmc"

逐块解释（与官方 imx-image-core.bb 的 diff 对照）：

    第 1~4 行：版权改为 MYIR（2018-2026）；DESCRIPTION 原样保留
        "basic core image with minimal tests"，虽然实际上加了很多
        MYIR 私有包，描述已不准确。

    第 6 行：inherit core-image，继承 OE 核心镜像类，提供
        IMAGE_FEATURES/IMAGE_INSTALL/rootfs 生成逻辑。

    第 8~22 行：IMAGE_FEATURES：
        - 保留 tools-profile、tools-sdk、splash、nfs-client、
          tools-debug、ssh-server-openssh、hwcodecs、allow-empty-password、
          allow-root-login、empty-root-password、post-install-logging；
        - 删除了官方的 package-management；
        - 新增 tools-testapps；
        - wayland 条件加入 weston（依赖 DISTRO_FEATURES）。
        这些 feature 会显著影响 rootfs 大小和安全（允许空密码/root
        登录、ssh 服务等），量产需要重新评估。

    第 24~26 行：SDKIMAGE_FEATURES:append = " staticdev-pkgs"。
        生成 SDK 时附带静态库开发包；与官方相同。

    第 28~64 行：IMAGE_INSTALL 分类：
        官方保留项：
            firmwared、packagegroup-imx-core-tools、
            packagegroup-imx-security、curl、${CLINFO}、
            x11/wayland 条件包、crrm 条件包
        相对官方删除项：
            imx-test、${DOCKER}
        新增项按功能分类：
            启动/环境：u-boot-imx-env、libubootenv、libubootenv-bin、
                      uboot-env
            时区：tzdata
            触摸/调试：tslib 及 tslib-calibrate/conf/uinput/tests、
                      iperf3、alsa-utils、serialcheck、libdrm-tests、
                      sqlite3、v4l-utils、tcpdump
            网络/无线：auto-wifi、hostapd、ppp、ppp-quectel
            MYIR 私有：autorun-script、myir-test-function、myir-lvgl、
                      myir-tools、board-info
            OTA/安全：${SWUPDATE}、${OPTEE_TEST}
        注意这里没有直接写 swupdate-defconfig 等包；它们由
        swupdate bbappend 影响 swupdate 包的构建/安装。

    第 66~69 行：CLINFO 变量。
        为支持 GPU 的机器添加 clinfo，但 mx8mm/mx7 清空（与官方相同）。
        i.MX93 没有 Vivante GPU，实际不会装 clinfo。

    第 71~73 行：DOCKER 变量定义仍在，但 IMAGE_INSTALL 已经不使用
        ${DOCKER}；因此即使 mx9-nxp-bsp 把 DOCKER 设成 "docker"，
        也不会安装 docker。这是“删了引用但保留定义”的遗留，别误读。

    第 76~77 行：SWUPDATE 变量。
        SWUPDATE ?= "" 允许外部覆盖；
        SWUPDATE:mx9-nxp-bsp = "lua swupdate swupdate-www swupdate-progress
        swupdate-client swupdate-tools-ipc systemd-swusys json-c"
        这些包来自 meta-swupdate 和 meta-swupdate-imx；如果这两个 layer
        不在 BBLAYERS，bitbake 解析镜像会报找不到包。
        注意 IMAGE_INSTALL 里是 ${SWUPDATE}，不是 ${SWUPDATE_PKGS} 之类。

    第 79~80 行：OPTEE_TEST 变量。
        OPTEE_TEST:mx9-nxp-bsp = "lvm2 optee-test python3-cryptography
        optee-examples openssl"
        其中 optee-examples 是 606/ee83 新增 recipe（4.8.0），
        lvm2/optree-test 等用于 OP-TEE 测试；这些是测试包，量产可裁。

    第 82 行：export IMAGE_BASENAME = "myir-image-emmc"。
        输出文件名前缀；与 myir-fac-burn 的 ROOTFS_IMAGE 默认值
        和 burn 脚本无关（脚本只认 rootfs-full.ext4 文件名），但
        部署产物名依赖它。

与官方 diff 的 6 个 hunk 总结：

    hunk1 第 1 行：版权。
    hunk2 第 10~15 行：删 package-management，加 tools-testapps。
    hunk3 第 31~63 行：删 imx-test/${DOCKER}，加 31 行新包。
    hunk4 第 75~80 行：新增 SWUPDATE/OPTEE_TEST 变量定义。
    hunk5 第 82 行：IMAGE_BASENAME 改名。
    （并保持 wayland/weston、crrm、CLINFO 条件逻辑不变。）

坑点：

    - 官方 setup 脚本会在 local.conf 设置
      EXTRA_IMAGE_FEATURES += "package-management"，所以虽然本文件
      删了 package-management，最终 image 可能仍带包管理；
    - allow-empty-password/allow-root-login/empty-root-password/
      ssh-server-openssh 对量产有安全风险；
    - myir-lvgl、myir-tools、测试包会让镜像很大（内含 17MB 音频等）；
    - ${SWUPDATE} 只在 mx9 非空，其他机器的镜像不会带 swupdate；
    - DOCKER 变量仍定义但无引用，删除 ${DOCKER} 使 mx9 不再自动装
      docker，若需要应显式加回 IMAGE_INSTALL。
    - myir-image-emmc 与 myir-image-burn 有大量重复字段，后续修改
      建议抽 common include，但要注意 IMAGE_FEATURES/INSTALL 的差异。

### 15.4 myir-image-burn.bb（烧录镜像）


全文（nl -ba）：

     1  # Copyright 2018-2026 MYIR
     2  # Released under the MIT license (see COPYING.MIT for the terms)
     3
     4  DESCRIPTION = "This is the basic core image with minimal tests"
     5
     6  inherit core-image
     7
     8  IMAGE_FEATURES += " \
     9      tools-profile \
    10      tools-sdk \
    11      splash \
    12      nfs-client \
    13      tools-debug \
    14      ssh-server-openssh \
    15      tools-testapps \
    16      hwcodecs \
    17      allow-empty-password \
    18      allow-root-login \
    19      empty-root-password \
    20      post-install-logging \
    21  "
    22
    23  SDKIMAGE_FEATURES:append = " \
    24      staticdev-pkgs \
    25  "
    26
    27  IMAGE_INSTALL += " \
    28      tcpdump \
    29      u-boot-imx-env \
    30      libubootenv \
    31      libubootenv-bin \
    32      uboot-env \
    33      iperf3 \
    34      myir-fac-burn \
    35      mmc-utils \
    36      board-info \
    37  "
    38  IMAGE_INSTALL:remove = "udev-extraconf"
    39
    40  export IMAGE_BASENAME = "myir-image-burn"

逐块解释：

    第 1~4 行：同样复制了主镜像的版权和 DESCRIPTION（描述不准确）。

    第 6~25 行：与主镜像相比：
        - 没有 wayland 条件 weston；
        - 没有 package-management（主镜像原本也删了）；
        - 没有 x11/wayland、crrm 条件包；
        - 保留 tools-sdk/debug/ssh/testapps/root 登录等，方便工厂
          调试和烧录，但同样有量产安全风险；
        - 保留 SDKIMAGE_FEATURES staticdev-pkgs。

    第 27~37 行：IMAGE_INSTALL：
        tcpdump、u-boot-imx-env、libubootenv、libubootenv-bin、
        uboot-env、iperf3 用于调试/环境配置；
        myir-fac-burn 是烧录核心包（把脚本/镜像打包进 /root）；
        mmc-utils 提供 mmc 命令，烧录脚本 enable_bootpart 需要它
        （59cdc86de3 加入）；
        board-info 提供分区配置/版本信息（6306e66387 加入，虽然
        burn 镜像主要执行烧录而非 OTA，但脚本/服务可能共用）。
        注意：myir-fac-burn 的 RDEPENDS 里没有列出 mmc-utils、
        dosfstools、e2fsprogs-mke2fs，而是靠本 image 的显式安装和
        core-image 其他依赖带入。裁剪 image 时容易缺命令。

    第 38 行：IMAGE_INSTALL:remove = "udev-extraconf"。
        关键：burn 镜像从 SD 启动后要自动把 eMMC 整个重新分区/格式化，
        不能允许 udev-extraconf 的 mount.sh 自动挂载 eMMC 分区（否则
        可能 busy/占用，或干扰 burn 脚本检查）。移除 udev-extraconf
        也会一并移除其自动挂载规则；注意它不是移除 udev 本身。

    第 40 行：export IMAGE_BASENAME = "myir-image-burn"。

坑点：

    - myir-fac-burn 依赖的是 myir-image-emmc 的 rootfs（ROOTFS_IMAGE
      默认值），所以构建 myir-image-burn 会触发 myir-image-emmc 的
      do_image_complete；如果你只想要 burn 镜像而不想构建 emmc，需要
      通过 ROOTFS_IMAGE 指向别的 rootfs，并保证产物名匹配；
    - myir-fac-burn 打包 rootfs-full.ext4 进 burn 镜像，导致 burn 镜像
      自身非常大；
    - 移除 udev-extraconf 可能让 burn 镜像里某些依赖它的规则/包
      不完整，但烧录场景可以接受；
    - 量产 burn 镜像带 ssh root 登录/空密码，只能作为工厂内部工具，
      不要当正常产品镜像发布。

### 15.5 myir-fac-burn.bb 与 fac-burn-emmc.service


myir-fac-burn.bb 全文（nl -ba）：

     1  SUMMARY = "Factory eMMC burn package"
     2  DESCRIPTION = "Boot from SD and burn full image to eMMC automatically"
     3
     4  LICENSE = "GPL-2.0-only"
     5  LIC_FILES_CHKSUM = "file://licenses/GPL-2;md5=94d55d512a9ba36caa9b7df079bae19f"
     6
     7  inherit systemd
     8  DUAL_ROOTFS ?=""
     9  BURN_SCRIPT = "burn_emmc_${MACHINE}${DUAL_ROOTFS}.sh"
    10  ROOTFS_IMAGE ?= "myir-image-emmc"
    11
    12  SRC_URI = " \
    13      file://home/root/${BURN_SCRIPT};subdir=${BP} \
    14      file://fac-burn-emmc.service;subdir=${BP} \
    15      file://licenses/GPL-2;subdir=${BP} \
    16  "
    17
    18  do_install[depends] += "${ROOTFS_IMAGE}:do_image_complete"
    19  do_install[depends] += "virtual/kernel:do_deploy"
    20
    21  do_install() {
    22      install -d ${D}${systemd_system_unitdir}
    23      install -d ${D}${ROOT_HOME}/mfgimage/kernel_dtb
    24
    25      # service
    26      install -m 0644 ${S}/fac-burn-emmc.service \
    27          ${D}${systemd_system_unitdir}/
    28
    29      # script
    30      install -m 0755 ${S}/home/root/${BURN_SCRIPT} \
    31          ${D}${ROOT_HOME}/burn_emmc.sh
    32
    33      # bootloader
    34      install -m 0644 ${DEPLOY_DIR_IMAGE}/imx-boot \
    35          ${D}${ROOT_HOME}/mfgimage/
    36
    37      # kernel + dtb
    38      for i in ${IMAGE_BOOT_FILES}; do
    39          install -m 0644 ${DEPLOY_DIR_IMAGE}/${i} \
    40              ${D}${ROOT_HOME}/mfgimage/kernel_dtb/
    41      done
    42
    43      # rootfs
    44      install -m 0644 \
    45          ${DEPLOY_DIR_IMAGE}/${ROOTFS_IMAGE}-${MACHINE}.rootfs.ext4 \
    46          ${D}${ROOT_HOME}/mfgimage/rootfs-full.ext4
    47  }
    48
    49  SYSTEMD_PACKAGES = "${PN}"
    50  SYSTEMD_SERVICE:${PN} = "fac-burn-emmc.service"
    51  SYSTEMD_AUTO_ENABLE = "enable"
    52
    53  RDEPENDS:${PN} += "bash e2fsprogs-resize2fs util-linux"
    54
    55
    56  FILES:${PN} += " \
    57      ${ROOT_HOME}/burn_emmc.sh \
    58      ${ROOT_HOME}/mfgimage \
    59      ${ROOT_HOME}/mfgimage/* \
    60  "
    61
    62  INSANE_SKIP:${PN} += "buildpaths"

逐行/逐块解释：

    第 1~2 行：SUMMARY/DESCRIPTION 正确描述了用途：从 SD 启动，自动烧录
        完整镜像到 eMMC。

    第 4~5 行：GPL-2.0-only，校验和对应 files 下的 GPL-2 文本。

    第 7 行：inherit systemd，启用 SYSTEMD_* 变量处理和开机 enable。

    第 8 行：DUAL_ROOTFS ?= ""。
        这不是 Yocto 核心变量，是 recipe 自定义开关：
            空 -> burn_emmc_${MACHINE}.sh（单分区）
            "_dual" -> burn_emmc_${MACHINE}_dual.sh（A/B 双分区）
        把它写进 local.conf 或自定义 machine/distro conf 即可选择。
        注意 DUAL_ROOTFS 必须包含前导下划线（"_dual"），不是 "dual"。

    第 9 行：BURN_SCRIPT = "burn_emmc_${MACHINE}${DUAL_ROOTFS}.sh"。
        SRC_URI 会按这个文件名找文件；如果 DUAL_ROOTFS 写错，fetch
        阶段就会报找不到文件。

    第 10 行：ROOTFS_IMAGE ?= "myir-image-emmc"。
        指定要打包进 burn 镜像的 rootfs image recipe 名；
        默认依赖 myir-image-emmc 的 do_image_complete。

    第 12~16 行：SRC_URI。
        只把当前选中的烧录脚本、service、licenses/GPL-2 拉进 S；
        注意 `file://home/root/${BURN_SCRIPT}` 保留 home/root 子目录
        结构（因为 subdir=${BP} 后在 S/home/root/ 下）。
        S 默认是 ${WORKDIR}/${BP}（通过 base.bbclass 兼容搬移），
        所以 do_install 用 ${S}/home/root/${BURN_SCRIPT} 能找到。

    第 18~19 行：do_install[depends]。
        任务级依赖：
            ${ROOTFS_IMAGE}:do_image_complete
                保证 rootfs ext4 已生成在 DEPLOY_DIR_IMAGE
            virtual/kernel:do_deploy
                保证 Image 和 dtb 已部署
        同时 imx-boot 的部署是否也被保证？这里没有声明
        imx-boot:do_deploy，但 myir-image-emmc 本身依赖 imx-boot
        打包/部署（或 DEPLOY_DIR_IMAGE/imx-boot 由其他任务生成）。
        如果只编译 myir-fac-burn 不编译镜像，可能缺 imx-boot；
        严格来说可再加 imx-boot:do_deploy 依赖。

    第 21~47 行：do_install。
        第 22~23 行创建 service 目录和 /root/mfgimage/kernel_dtb；
        第 26~27 安装 fac-burn-emmc.service 到 systemd unit 目录；
        第 30~31 把选中的脚本安装为 /root/burn_emmc.sh（权限 0755）；
        第 34~35 安装 DEPLOY_DIR_IMAGE/imx-boot 到 /root/mfgimage/；
        第 38~41 遍历 IMAGE_BOOT_FILES，把每一项从 DEPLOY_DIR_IMAGE
            安装到 /root/mfgimage/kernel_dtb/。IMAGE_BOOT_FILES 在
            machine 中追加了 3 个 mcore demo，secure-boot 开启时还会
            追加 os_cntr_signed*.bin——这意味着安全启动时这些 kernel
            container 也会被塞进 kernel_dtb/，运行时烧录脚本会把它们
            一起复制到 FAT boot 分区（可能是有意的，也可能让目录变大）。
        第 44~46 把 ${ROOTFS_IMAGE}-${MACHINE}.rootfs.ext4 安装为
            /root/mfgimage/rootfs-full.ext4（覆盖文件名，烧录脚本
            只认这个固定名）。

    第 49~51 行：SYSTEMD_PACKAGES/SERVICE/AUTO_ENABLE。
        开机自动 enable fac-burn-emmc.service；服务文件见下。
        注意 SYSTEMD_AUTO_ENABLE 默认也是 enable，这里显式写更清楚。

    第 53 行：RDEPENDS。
        bash、e2fsprogs-resize2fs、util-linux（提供 sfdisk/partx）。
        缺少但脚本会用到的命令：
            mkfs.vfat（dosfstools）
            mkfs.ext4（e2fsprogs-mke2fs）
            mmc（mmc-utils，由 myir-image-burn 单独安装）
            dd/sync/mount/umount（coreutils/busybox/util-linux 提供）
        在独立使用 myir-fac-burn 时应补齐这些 RDEPENDS。

    第 56~60 行：FILES。
        把 /root/burn_emmc.sh、/root/mfgimage 目录及内容打入包。
        `mfgimage/*` 与 `mfgimage` 有重叠，不是错误但冗余。

    第 62 行：INSANE_SKIP:${PN} += "buildpaths"。
        因为包内包含 rootfs/内核/构建产物，QA 会检测到绝对路径/构建
        路径问题；这里直接跳过。要理解原因，不建议在自己的 recipe
        里无条件复制。

fac-burn-emmc.service 全文：

     1  [Unit]
     2  Description=auto run script after psplash-quit service
     3  After=psplash-quit.service
     4
     5  [Service]
     6  Type=oneshot
     7  ExecStart=/root/burn_emmc.sh
     8
     9
    10  [Install]
    11  WantedBy=multi-user.target

说明：

    - After=psplash-quit.service 只是启动顺序在 psplash 退出后，不是
      Requires=；如果 psplash-quit 不存在也不阻止本服务启动；
    - Type=oneshot：烧录脚本正常退出后服务进入 inactive/dead；
      烧录时间可能很长，没有设置 TimeoutStartSec，systemd 默认
      Type=oneshot 无 timeout（默认 TimeoutStartSec=infinity？实际
      systemd 默认 90s，oneshot 也可能受 DefaultTimeoutStartSec 影响，
      具体取决于 systemd 版本；烧录大 rootfs 可能超时，需验证）。
      更稳妥可设 TimeoutStartSec=0；
    - ExecStart=/root/burn_emmc.sh 固定路径，由 recipe 安装；
    - 服务没有设置 RemainAfterExit，烧录完后系统可能继续启动到
      multi-user，烧录期间应避免其他服务干扰；工厂模式通常可以接受。

### 15.6 单分区和双分区烧录脚本


#### 15.6.1 单分区脚本 burn_emmc_myd-lmx9x-11x11.sh


脚本关键部分（行号按当前 HEAD）：

     1  #!/bin/sh
     2  PART=0
     3  EMMC_NODE=/dev/mmcblk${PART}
     5  UBOOT_FILE=/root/mfgimage/imx-boot
     6  KERNEL_DTB_DIR=/root/mfgimage/kernel_dtb
     7  ROOTFS_FILE_EXT4=/root/mfgimage/rootfs-full.ext4
     9  MYD_NAME="myd-lmx9x-11x11"
    12  HOSTNAME=`cat /etc/hostname`
    14  led1=93x:led1
    15  led2=93x:led2
    19  ECHO_TTY="/dev/ttyLP0"

第 1~3 行：

    - shebang /bin/sh，但脚本无 bash 专属语法（这里还好）；
    - PART=0 -> EMMC_NODE=/dev/mmcblk0，固定 eMMC 设备，没有从
      board_part_info.conf 的 EMMC_DEV 读取；
    - MYD_NAME 定义但没使用。

第 22~56 行：LED 状态函数：

    burn_process()：
        两个 LED 触发 timer，delay_on=200/delay_off=200（约 2.5Hz
        闪烁），表示正在烧录；
    burn_sucesss()：
        delay_on=1/delay_off=0，常亮（函数名拼写 success 多了 s）；
    burn_fail()：
        delay_on=0/delay_off=1，反向闪烁/常灭；
    led1/led2 对应 93x:led1、93x:led2，需内核 LED 驱动创建
    /sys/class/leds/93x:led1 等节点。换板/换 LED 名要改。

第 62~66 行：echo_fun：

    echo_fun() {
        echo "***********************************************" >> ${ECHO_TTY}
        echo "********    $1 ***********" >> ${ECHO_TTY}
        echo "***********************************************" >> ${ECHO_TTY}
    }

    直接向 /dev/ttyLP0 写日志；如果 ttyLP0 不是控制台或不存在，
    重定向会报错；没有使用 logger/控制台 stdout。

第 68~77 行：cmd_check：

    cmd_check() {
        if [ $1 -ne 0 ]; then
            echo "$2 failed!" >> ${ECHO_TTY}   # 实际打印两次/三次
            burn_fail
            exit -1
        fi
    }

    只检查显式传入的 $?；exit -1 在 shell 中会变成 255。
    失败时点亮 fail LED 并退出，但不会尝试清理已写入的分区。

第 79~109 行：mksdcard，单分区布局：

    BOOT_ROM_SIZE=10
    KERNEL_DTB_SIZE=200   # 606 初始 100，ee83d9bbfe 改为 200
    dd if=/dev/zero of=${node} bs=1M count=10
    sfdisk --force ${node} <<EOF
        ${BOOT_ROM_SIZE}M,${KERNEL_DTB_SIZE}M,0c
        $(($KERNEL_DTB_SIZE + 10))M,,83
    EOF
    partx -u ${node}
    等待 ${node}p2 出现最多 20*0.5s

    分区表（HEAD，200M 版）：

        p1：起始 10M，大小 200M，类型 0c（FAT32 LBA），
            没有指定结束位置，实际长度 200M
        p2：起始 10+200=210M，大小到磁盘末尾，类型 83（Linux），
            实际 ext4 rootfs

    注意：

        - sfdisk 语法是 `start,size,type`；第二行起始是
          $(($KERNEL_DTB_SIZE + 10))M，这里 10 是硬编码的
          BOOT_ROM_SIZE，不是 ${BOOT_ROM_SIZE}，如果改 BOOT_ROM_SIZE
          忘了改这里就会错位；
        - 第一行从 10M 开始，前面 10M 留空；dd 先清空前 10M，
          但清 10M 不等于清整个旧分区表/GPT 备份（旧 GPT 备份在磁盘
          末尾），对已用盘重新分区时 sfdisk --force 可能仍需 wipe；
        - 没有检查参数为空/node 是否为块设备；
        - 没有检查 sfdisk/partx 返回值；
        - 等待循环超时后也不会报错，继续后续步骤。

第 111~125 行：enable_bootpart / burn_bootloader：

    enable_bootpart：
        mmc bootpart enable 1 1 /dev/mmcblk${PART}
        使能 eMMC boot0 分区为启动分区（mmc-utils 的 mmc 命令）；
    burn_bootloader：
        echo 0 > /sys/block/mmcblk0boot0/force_ro
        dd if=${UBOOT_FILE} of=/dev/mmcblk0boot0
        cmd_check $? "burn uboot faild"    # 拼写错误 faild
        sleep 1
        echo 1 > /sys/block/mmcblk0boot0/force_ro

    注意：

        - 这里写的是 /dev/mmcblk0boot0（eMMC boot0 硬件分区），
          不是 /dev/mmcblk0 用户区；imx-boot 应写入 boot0，且
          mmc bootpart enable 1 1 选择 boot0；
        - dd 没有 bs/count/conv=fsync，依赖默认块大小和后续 sync；
        - 如果 force_ro 已经是 0 或路径不存在会失败但未检查；
        - 没有检查最终 force_ro 恢复失败。

第 127~134 行：burn_kernel_dtb：

    mkfs.vfat  /dev/mmcblk0p1
    mkdir -p /mnt/mmcblk0p1
    mount -t vfat /dev/mmcblk0p1 /mnt/mmcblk0p1
    cp ${KERNEL_DTB_DIR}/* /mnt/mmcblk0p1
    cmd_check $? "burn kernel dtb faild"
    sync

    核心：格式化 p1 为 FAT，挂载，把 /root/mfgimage/kernel_dtb/
    下所有文件（Image、4 个 dtb、3 个 mcore demo，以及 secure-boot
    时的 os_cntr_signed*.bin）复制进去。注意：
        - 没有 umount，后续 burn_rootfs 也不再用 p1，但脚本结束后
          系统关机/重启会卸载；
        - 没有检查 mkfs/mount/mkdir；
        - 没有验证复制后的文件大小/完整性；
        - 如果 KERNEL_DTB_DIR 为空，cp 会失败（cmd_check 会捕获），
          但 mkfs 已经清空了 p1。

第 136~146 行：burn_rootfs_ext4：

    mkfs.ext4 /dev/mmcblk0p2 <<EOF
y
EOF
    dd if=${ROOTFS_FILE_EXT4} of=/dev/mmcblk0p2 bs=1M
    cmd_check $? "burn root faild"
    sync

    mkfs.ext4 提示确认，用 here-doc 回答 y；dd 以 1M 块写入整个
    rootfs 镜像文件。注意：
        - mkfs ext4 失败未检查；
        - dd 没有 conv=fsync，靠 sync；
        - dd 写入的是镜像文件大小，分区若小于 rootfs 会截断/报错；
          分区大于 image 的部分后面 resize2fs 扩展；
        - p2 分区从 210M 到磁盘末尾，足够大。

第 148~152 行：resize2fs_mmc：

    resize2fs /dev/mmcblk0p2
    cmd_check $? "reszie2fs mmc faild"
    sync

    把 ext4 文件系统扩展到整个 p2 分区大小。拼写错误 reszie。

第 154~165 行：check_rootfs：

    mkdir -p /mnt/mmcblk0p2
    mount /dev/mmcblk0p2 /mnt/mmcblk0p2
    rootfs_hostname=`cat /mnt/mmcblk0p2/etc/hostname`
    echo_fun "rootfs_hostname:$rootfs_hostname"
    if [ "x$rootfs_hostname" != "x$HOSTNAME" ]; then
        echo_fun "hostname mismatch"
        burn_fail
        exit 1
    fi

    把刚烧好的 rootfs 挂到 /mnt/mmcblk0p2，读取 /etc/hostname 与
    当前 burn 镜像自身的 /etc/hostname 比较。作用：防止写错镜像或
    分区；但如果 burn 镜像和 rootfs 镜像的 hostname 不同（例如
    burn 镜像由不同 MACHINE/配置生成），会误报失败。挂载后没有
    umount，脚本结束即退出。

第 167~180 行：执行顺序：

    burn_process           # LED 闪烁
    echo_fun start format mmc
    mksdcard ${EMMC_NODE}
    echo_fun start burn dtb and kernel
    burn_kernel_dtb
    echo_fun start burn rootfs
    burn_rootfs_ext4
    echo_fun start burn uboot
    burn_bootloader
    resize2fs_mmc
    check_rootfs
    enable_bootpart
    burn_sucesss

    注意顺序：先格式化/写 kernel/rootfs，再写 U-Boot，最后
    resize/check/enable_bootpart。如果中途失败，eMMC 可能处于半成品
    状态；factory 模式允许重试/重新烧录。enable_bootpart 放在最后，
    避免半成品被当作可启动盘。

#### 15.6.2 双分区脚本 burn_emmc_myd-lmx9x-11x11_dual.sh


当前 HEAD 与单分区脚本共享 LED/echo/cmd_check/bootloader 函数，
主要差异在分区布局、A/B 双份操作和校验。

(1) mksdcard（当前 HEAD 第 72~118 行）：

    BOOT_ROM_SIZE=10
    KERNEL_DTB_SIZE=200      # ee83d9bbfe 从 100 改为 200
    RESERVED_SIZE=50
    ALIGN_FIX=8

    EMMC_SIZE=`cat /sys/block/mmcblk0/size`
    EMMC_SIZE=$((${EMMC_SIZE} * 512 / 1024 / 1024))   # sectors -> MiB
    AVAILABLE_SIZE=$((EMMC_SIZE - BOOT_ROM_SIZE - KERNEL_DTB_SIZE*2
                       - RESERVED_SIZE - ALIGN_FIX))
    HALF_SIZE=$((AVAILABLE_SIZE / 2))

    START1=${BOOT_ROM_SIZE}
    START2=$((${BOOT_ROM_SIZE} + ${KERNEL_DTB_SIZE}))
    START3=$((${BOOT_ROM_SIZE} + ${KERNEL_DTB_SIZE} + ${HALF_SIZE}))
    START4=$((${BOOT_ROM_SIZE} + ${KERNEL_DTB_SIZE} + ${HALF_SIZE}
              + ${KERNEL_DTB_SIZE}))

    sfdisk --force ${node} <<EOF
        ${START1}M,${KERNEL_DTB_SIZE}M,0c
        ${START2}M,${HALF_SIZE}M,83
        ${START3}M,${KERNEL_DTB_SIZE}M,0c
        ${START4}M,${HALF_SIZE}M,83
    EOF

    partx -u ${node}
    等待 ${node}p4 出现最多 20*0.5s

    分区布局（HEAD）：

        p1：起始 10M，大小 200M，FAT32 LBA，BOOT_A
        p2：起始 210M，大小 HALF_SIZE，ext4，ROOT_A
        p3：起始 210M+HALF_SIZE，大小 200M，FAT32 LBA，BOOT_B
        p4：起始 210M+HALF_SIZE+200M，大小 HALF_SIZE，ext4，ROOT_B

    公式含义：

        EMMC_SIZE 为整盘 MiB（例如 8GB eMMC 名义 8GiB=8192MiB，
        实际 sysfs 可能略小）；
        BOOT_ROM_SIZE=10 是磁盘开头预留 10M（给分区表/对齐）；
        两个 boot 分区各 200M，共 400M；
        RESERVED_SIZE=50、ALIGN_FIX=8 是额外安全余量，防止
        末尾对齐/分区表四舍五入导致超出磁盘；
        AVAILABLE=总容量 - 10 - 400 - 50 - 8；
        HALF_SIZE=AVAILABLE/2（整除，向下取整）；
        四个分区总大小 < 总容量，末尾会剩 58M 左右余量。

    举例（假设 EMMC_SIZE=7456，仅示意公式）：
        AVAILABLE=7456-10-400-50-8=6988
        HALF=3494
        p1 10..210 (200M)
        p2 210..3704 (3494M)
        p3 3704..3904 (200M)
        p4 3904..7398 (3494M)
        末尾约 58M 未用。

    坑点：

        - EMMC_SIZE 读取和除法没有检查是否为 0/空；
        - 如果 EMMC 很小（AVAILABLE <= 0），HALF_SIZE 为负数，
          sfdisk 参数非法；
        - 所有大小单位为 M（MiB），sfdisk 的 M 后缀实际是 1024*1024，
          与 sysfs 换算一致；
        - 两个 ROOT_A/ROOT_B 都是同一个 rootfs-full.ext4 的完整拷贝，
          占双倍空间。

(2) burn_kernel_dtb（第 138~152 行）：

    for index in 1 3; do
        mkfs.vfat /dev/mmcblk0p${index}
        mkdir -p /mnt/mmcblk0p${index}
        mount -t vfat /dev/mmcblk0p${index} /mnt/mmcblk0p${index}
        cp ${KERNEL_DTB_DIR}/* /mnt/mmcblk0p${index}
        cmd_check $? "burn kernel/dtb failed"
        sync
        umount /mnt/mmcblk0p${index}
    done

    对 p1 和 p3 各做一次 FAT 格式化、挂载、复制 kernel_dtb 目录下
    所有文件（包含 secure-boot 开启时的 os_cntr_signed*.bin）。
    与单分区相比，多了 umount 和循环；仍没检查 mkfs/mount。

(3) burn_rootfs_ext4（第 157~167 行）：

    for index in 2 4; do
        mkfs.ext4 /dev/mmcblk0p${index} <<EOF
y
EOF
        dd if=${ROOTFS_FILE_EXT4} of=/dev/mmcblk0p${index} bs=1M
        cmd_check $? "burn rootfs failed"
        sync
    done

    对 p2 和 p4 各写一份相同 rootfs。

(4) resize2fs_mmc（第 169~176 行）：

    for index in 2 4; do
        resize2fs /dev/mmcblk0p${index}
        cmd_check $? "resize2fs failed"
        sync
    done

    两个 rootfs 都扩展到各自分区大小。

(5) check_rootfs（第 181~192 行）：

    for index in 2 4; do
        mkdir -p /mnt/mmcblk0p${index}
        mount /dev/mmcblk0p${index} /mnt/mmcblk0p${index}
        rootfs_hostname=`cat /mnt/mmcblk0p${index}/etc/hostname`
        echo_fun "p${index} hostname: $rootfs_hostname"
        umount /mnt/mmcblk0p${index}
    done

    注意：双分区版本只打印 hostname，没有像单分区那样比较
    `rootfs_hostname` 和当前 `$HOSTNAME`，也没有失败检查；这是
    两个脚本行为不一致的地方。

(6) burn_bootloader / enable_bootpart：

    与单分区相同，写 /dev/mmcblk0boot0，并用
    `mmc bootpart enable 1 1 /dev/mmcblk0` 启用 boot0。

(7) 执行顺序（第 197~215 行）：

    burn_process
    mksdcard
    burn_kernel_dtb      # p1, p3
    burn_rootfs_ext4     # p2, p4
    burn_bootloader
    resize2fs_mmc        # p2, p4
    check_rootfs         # p2, p4 打印
    enable_bootpart
    burn_sucesss

    与单分区一致：最后才 enable_bootpart。

双分区脚本与 U-Boot/OTA 的配合：

    p1 BOOT_A / p2 ROOT_A / p3 BOOT_B / p4 ROOT_B 的分区号必须和
    board-info 的 ROOTFS_A_PART=2 / ROOTFS_B_PART=4 一致；
    U-Boot 通过 bootslot=dualA/dualB 决定读哪一套；
    mount.sh 在 dualA 时忽略 p3/p4，在 dualB 时忽略 p1/p2；
    myir-swupdate.sh 根据当前 root 分区号写 dualA_to_dualB 或
    dualB_to_dualA 的 SWUPDATE_ARGS。

如果只改了烧录脚本的分区号而不同步 board-info/mount.sh/OTA 配置，
系统启动后会出现挂错盘、升级写错槽等问题。

#### 15.6.3 烧录脚本的分析结论与改进建议


    1. 用 shell 变量统一 BOOT_ROM_SIZE，不要在 sfdisk 第二行硬编码 10；
    2. 对 mkfs/mount/umount/sfdisk/partx/dd 每一步都检查返回值；
    3. 把 EMMC 设备、分区大小、LED 名、输出串口做成可配置（bbappend
       或环境变量/配置文件），不要硬编码；
    4. 修复 faild/faild/reszie 等拼写（不影响功能，但便于搜索日志）；
    5. 双分区 check_rootfs 增加 hostname 比较或删除单分区的比较，
       保持两个脚本一致；
    6. 给 myir-fac-burn 增加完整 RDEPENDS：dosfstools、e2fsprogs-mke2fs、
       mmc-utils、coreutils、util-linux；
    7. service 明确 TimeoutStartSec=0（如果烧录时间可能超过默认 90s）、
       Before=multi-user.target 或仅保留必要的 target 依赖；
    8. 量产烧录镜像移除 ssh 空密码/root 登录，或限制只在工厂网络。

### 15.7 systemd_%.bbappend（看门狗、触摸屏、NTP）


官方 meta-imx-bsp 原始文件只有 5 行：

    FILESEXTRAPATHS:prepend := "${THISDIR}/${BPN}:"

    SRC_URI += "file://0001-units-systemd-udevd-Set-PrivateMounts-to-no.patch"

    PACKAGECONFIG:append = " sysvinit"

MYIR 当前文件 40 行（nl -ba）：

     1  FILESEXTRAPATHS:prepend := "${THISDIR}/${BPN}:"
     2
     3  SRC_URI += "file://0001-units-systemd-udevd-Set-PrivateMounts-to-no.patch"
     4
     5  PACKAGECONFIG:append = " sysvinit"
     6
     7  WATCHDOG_RUNTIME_SEC ??= "30"
     8
     9  do_install:append () {
    10
    11  		# Enable watchdog
    12      if [ -f "${D}${sysconfdir}/systemd/system.conf" ]; then
    13          sed -i -e 's/#RuntimeWatchdogSec=off/RuntimeWatchdogSec=${WATCHDOG_RUNTIME_SEC}/' \
    14                  "${D}${sysconfdir}/systemd/system.conf" || bbwarn "Failed to set RuntimeWatchdogSec"
    15      else
    16          bbwarn "system.conf not found in do_install, RuntimeWatchdogSec not set"
    17      fi
    18
    19      # Add special touchscreen rules
    20      if [ -e  ${D}${sysconfdir}/udev/rules.d/touchscreen.rules ]; then
    21          cat <<EOF >>${D}${sysconfdir}/udev/rules.d/touchscreen.rules
    22  SUBSYSTEM=="input", KERNEL=="event[0-9]*", ENV{ID_INPUT_TOUCHSCREEN}=="1", SYMLINK+="input/touchscreen0"
    23  EOF
    24      fi
    25
    26
    27  		#This creates a drop-in config for timesyncd to set custom NTP servers
    28      if [ ! -f "${D}${sysconfdir}/systemd/timesyncd.conf" ]; then
    29          echo "# Custom NTP configuration" > "${D}${sysconfdir}/systemd/timesyncd.conf"
    30          echo "[Time]" >> "${D}${sysconfdir}/systemd/timesyncd.conf"
    31      fi
    32
    33      if ! grep -q "^NTP=" "${D}${sysconfdir}/systemd/timesyncd.conf"; then
    34          echo "NTP=ntp.ntsc.ac.cn cn.ntp.org.cn" >> "${D}${sysconfdir}/systemd/timesyncd.conf"
    35      else
    36          sed -i 's/^NTP=.*/NTP=ntp.ntsc.ac.cn cn.ntp.org.cn/' "${D}${sysconfdir}/systemd/timesyncd.conf"
    37      fi
    38
    39      chmod 0644 "${D}${sysconfdir}/systemd/timesyncd.conf"
    40  }

逐 hunk 的来源：

    - 第 1~5 行：官方原样保留；
    - 第 7、11~17 行：来自 0f2bc6d5ff（看门狗）；
    - 第 19~24 行：来自 90cc72ff5f（触摸屏软链接）；
    - 第 27~39 行：来自 2950ed887a（NTP）。

逐段解释：

    第 7 行 WATCHDOG_RUNTIME_SEC ??= "30"：
        弱默认值，允许 local.conf/distro 覆盖。被第 13 行 sed 替换进
        system.conf。实际 systemd 配置键是 Manager.RuntimeWatchdogSec，
        单位秒；0/off 表示禁用。

    第 12~17 行：
        检查 do_install 阶段 ${D}/etc/systemd/system.conf 是否存在。
        sed 模式 `#RuntimeWatchdogSec=off` 匹配 systemd 默认注释。
        如果文件不存在或 sed 失败，只 bbwarn 不 bbFatal，构建会继续。
        注意：sed 用的是单引号，${WATCHDOG_RUNTIME_SEC} 仍会在 BitBake
        展开阶段被替换（BitBake 在把 shell 函数写入 run.do_install 前
        已展开变量），所以替换后的 sed 命令是 RuntimeWatchdogSec=30。
        修改的是主配置文件，不是 drop-in；systemd 升级若默认文本变了，
        可能匹配不到。

    第 20~24 行：
        检查 `/etc/udev/rules.d/touchscreen.rules` 是否存在；存在才
        `>>` 追加一行 udev 规则。
        规则：SUBSYSTEM=="input"，KERNEL=="event[0-9]*"，
        ENV{ID_INPUT_TOUCHSCREEN}=="1"，SYMLINK+="input/touchscreen0"。
        注意 `[ -e  ${D}... ]` 未加引号，若路径含空格会出错（Yocto
        D 通常不含空格，但不严谨）。
        如果 touchscreen.rules 不存在，规则完全不会安装，也没有 warning
        或 fatal；换 systemd 版本要确认该文件仍由 recipe 安装。

    第 28~39 行：
        如果 timesyncd.conf 不存在，先创建两行：
            # Custom NTP configuration
            [Time]
        然后：
        - 若没有以 `NTP=` 开头的行，追加
          `NTP=ntp.ntsc.ac.cn cn.ntp.org.cn`；
        - 若已有 `NTP=` 行，用 sed 整行替换成同样内容；
        最后 chmod 0644。
        注意：
        - 如果文件存在但只有注释、缺少 [Time]，追加的 NTP= 会出现在
          错误 section（systemd 解析器可能忽略）；
        - 注释里的 `#NTP=` 不会被删除，会多出一行有效的 NTP=；
        - 该脚本没有 enable/start systemd-timesyncd；如果镜像中
          systemd-timesyncd 没装或被 mask，配置不会生效；
        - 这也不是 drop-in，虽然注释写着 “drop-in config”。

对分析/后续修正的启示：

    不要把这三个功能都堆在 systemd 的 do_install:append 里。可以：
        - 看门狗/ NTP 放到 systemd-conf 的 drop-in 文件或独立 recipe；
        - touchscreen 规则放到 udev-rules 相关 recipe 或 systemd-conf；
        - 如直接移植，至少保留相同的文件/路径，并补：
            * 把 `-e ${D}` 加引号；
            * 修正 “drop-in”注释与实际不一致；
            * 确认 timesyncd 包/服务启用；
            * 文件模式用 100644（MYIR 当前是 100755）。

### 15.8 udev-extraconf_%.bbappend 与 mount.sh


#### 15.8.1 udev-extraconf_%.bbappend 全文（22 行）


     1  # Freescale i.MX SOC extra configuration udev rules
     2  FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
     3
     4  SRC_URI:append:mx6-nxp-bsp = " file://blacklist.conf "
     5  SRC_URI:append:mx7-nxp-bsp = " file://blacklist.conf"
     6  SRC_URI:append:mx8-nxp-bsp = " file://blacklist.conf"
     7  SRC_URI:append:mx9-nxp-bsp = " file://blacklist.conf"
     8
     9  SRC_URI += "file://mount.sh"
    10
    11  do_install:prepend () {
    12      if [ -e "${UNPACKDIR}/blacklist.conf" ]; then
    13          install -d ${D}${sysconfdir}/modprobe.d
    14          install -m 0644 ${UNPACKDIR}/blacklist.conf ${D}${sysconfdir}/modprobe.d
    15      fi
    16  }
    17
    18
    19  FILES:${PN}:append = " ${sysconfdir}/modprobe.d"
    20
    21  PACKAGE_ARCH:mx6-nxp-bsp = "${MACHINE_SOCARCH}"
    22  PACKAGE_ARCH:mx7-nxp-bsp = "${MACHINE_SOCARCH}"

修改点只有第 9 行：

    SRC_URI += "file://mount.sh"

其余都是官方 meta-imx-bsp 的内容。关键机制：

    - 第 2 行 FILESEXTRAPATHS 指向本目录下的 udev-extraconf/；
    - 第 9 行使 recipe 拉取本层的 mount.sh；
    - 本层文件与 poky 的 udev-extraconf/mount.sh 同名，且本层优先级
      （fsl-bsp-release = 8）高于 poky（5），FILESPATH 找到本层版本；
    - 本层 mount.sh 会覆盖 poky 的同名脚本，安装到镜像里的
      udev-extraconf 包中；
    - 第 12~14 的 do_install:prepend 是官方处理 blacklist.conf 的逻辑，
      不要改动。

#### 15.8.2 mount.sh 新增函数与调用点


mount.sh 是在 poky 原版
poky/meta/recipes-core/udev/udev-extraconf/mount.sh 基础上增加两处：

新增函数（当前行号 39~79）：

    39  should_ignore_mmcblk0_partition() {
    40      local dev="$1"
    41
    42      case "$dev" in
    43          /dev/mmcblk0p*)
    44              ;;
    45          *)
    46              return 1
    47              ;;
    48      esac
    49
    50
    51      if command -v fw_printenv >/dev/null 2>&1; then
    52          bootslot=$(fw_printenv bootslot 2>/dev/null | cut -d '=' -f2)
    53      else
    54          logger "mount.sh: fw_printenv not found, cannot check bootslot"
    55          return 1
    56      fi
    57
    58
    59      part_num=$(echo "$dev" | sed 's/.*p//')
    60
    61      case "$bootslot" in
    62          dualA)
    63              if [ "$part_num" = "3" ] || [ "$part_num" = "4" ]; then
    64                  logger "mount.sh: ignoring $dev because bootslot=dualA and partition $part_num should not be mounted"
    65                  return 0
    66              fi
    67              ;;
    68          dualB)
    69              if [ "$part_num" = "1" ] || [ "$part_num" = "2" ]; then
    70                  logger "mount.sh: ignoring $dev because bootslot=dualB and partition $part_num should not be mounted"
    71                  return 0
    72              fi
    73              ;;
    74          *)
    75
    76              ;;
    77      esac
    78      return 1
    79  }

调用点（第 236~239 行）：

    236  if [ "$ACTION" = "add" ] && [ -n "$DEVNAME" ] && [ -n "$ID_FS_TYPE" -o "$media_type" = "cdrom" ]; then
    237      if should_ignore_mmcblk0_partition "$DEVNAME"; then
    238          exit 0
    239      fi
    ...

逐行解释：

    第 39~48 行：只看 /dev/mmcblk0p*；其他设备（SD 卡 mmcblk1p*、
        sda*、loop*）直接返回 1（不忽略）。这意味着它只保护 eMMC
        设备，插在 SD 卡上的分区仍会正常自动挂载。

    第 51~56 行：在 PATH 中找 fw_printenv；找不到则 logger 记录并
        返回 1（允许挂载）；找到则执行 `fw_printenv bootslot`，
        用 cut -d '=' -f2 取等号后的值。
        如果 bootslot 变量不存在，fw_printenv 可能输出错误到 stderr
        并返回非 0，cut 得到空字符串 -> case 走 `*` -> 返回 1。

    第 59 行：part_num 用 sed 删除最后一个 p 之前的内容：
        /dev/mmcblk0p3 -> 3。因为只匹配 mmcblk0p*，这里成立；
        若以后支持 mmcblk0boot0 等特殊名字要重新考虑。

    第 61~77 行：case bootslot：
        dualA：当前从 A 槽启动，p3/p4 是 B 槽，返回 0（忽略/不挂载）；
        dualB：当前从 B 槽启动，p1/p2 是 A 槽，返回 0（忽略）；
        其他值（空、unknown、大小写不同等）：返回 1（正常挂载）。

    第 78 行：其余情况返回 1。

    第 236~239 行：只在 udev ACTION=add、DEVNAME 非空、有 ID_FS_TYPE
        或 cdrom 的入口处调用；返回 0 时直接 exit 0，不挂载。
        注意不是“删除设备”，只是这个 mount.sh 不自动挂载它。

#### 15.8.3 与 poky 原版的差异


对 poky 的 mount.sh 做 diff，只有两个 hunk：

    hunk1：在 is_filesystem_supported 前插入 should_ignore... 函数（+42 行）
    hunk2：在 ACTION=add 入口插入 if ... exit 0（+3 行）

其他内容（automount、automount_systemd、环境变量处理等）完全相同。
因此可以直接用 diff 对照 poky 升级时是否带来新的修复：

    diff -u poky/meta/recipes-core/udev/udev-extraconf/mount.sh \
            meta-imx/meta-imx-bsp/recipes-core/udev/udev-extraconf/mount.sh

坑点：

    - 只针对 mmcblk0；若 eMMC 枚举成 mmcblk1 或从 SD 启动，过滤不生效；
    - bootslot 依赖 fw_printenv 能读取 U-Boot 环境，若 uboot-env 的
      /etc/fw_env.config 偏移不对，fw_printenv 返回失败，过滤退化为
      “不忽略”，会挂载非当前槽；
    - 只拦截 add 事件；如果分区已经被 mount 或 udev change 事件，
      不会处理；
    - udev-extraconf_%.bbappend 的 FILESEXTRAPATHS 指向
      ${THISDIR}/${PN} = recipes-core/udev/udev-extraconf，所以
      mount.sh 必须放在该目录下，不能放 files/ 子目录（否则 SRC_URI
      找不到），除非另改 FILESEXTRAPATHS；
    - 整文件覆盖 poky 的 mount.sh，版本升级时要合并 poky 修复；
    - 文件权限 100755 是必须的（mount.sh 是可执行脚本）。

### 15.9 imx-boot_1.0.bb（安全启动签名核心）


官方 meta-imx-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb 共约 459 行。
MYIR 版本增加到 579 行，相对官方只有 3 个功能 hunk（忽略空行/缩进）。

#### 15.9.1 hunk 1：依赖条件（当前约第 75~82 行）


    REV_OPTION ?= "REV=${IMX_SOC_REV_UPPER}"
    # Secure Boot signing dependencies
    do_compile[depends] += "${@bb.utils.contains('UBOOT_SIGN_ENABLE', '1', 'cst-signing-tools:do_deploy', '', d)}"

    # Kernel container target dependency (optional, only when needed)
    do_compile[depends] += "${@bb.utils.contains('KERNEL_CONTAINER_TARGETS', '1', 'virtual/kernel:do_deploy', '', d)}"

    # Define kernel container targets (can be overridden in machine config)

来源：

    ee83d9bbfe 最初写的是无条件 cst 依赖 + 另一种条件写法；
    e115137304 修正为现在的两个 bb.utils.contains 条件。

解释：

    - 当 UBOOT_SIGN_ENABLE=1，do_compile 前先执行
      cst-signing-tools:do_deploy，保证 ${DEPLOY_DIR_IMAGE}/cst-signing/
      下有 cst、keys、crts、CSF 模板；
    - 当 KERNEL_CONTAINER_TARGETS=1，do_compile 前先执行
      virtual/kernel:do_deploy，保证 ${DEPLOY_DIR_IMAGE}/Image 和
      各 dtb 存在；
    - 两个条件默认都是 0（secure-boot 关闭），所以默认构建不会触发
      额外依赖；
    - 变量值必须精确是字符串 '1'；machine 中用
      bb.utils.contains(..., '1', '0', d) 生成。

#### 15.9.2 hunk 2：do_compile 中的 kernel container 和签名（核心）


当前 do_compile 在 `for target in ${IMXBOOT_TARGETS}; do` 循环内，
先执行官方 `compile_${SOC_FAMILY}`，然后插入：

    if [ "${UBOOT_SIGN_ENABLE}" = "1" ];then
        # Kernel container handling
        if [ ! -f ${DEPLOY_DIR_IMAGE}/Image ]; then
            bbfatal "Kernel image 'Image' not found in ${DEPLOY_DIR_IMAGE}"
        fi
        cp ${DEPLOY_DIR_IMAGE}/Image ${BOOT_STAGING}

        dtb_files="${KERNEL_DEVICETREE}"
        for dtb in $dtb_files; do
            dtb_name=$(basename "$dtb")
            dtb_base=${dtb_name%.dtb}

            suffix=${dtb_base#${MACHINE}}
            if [ "$suffix" = "$dtb_base" ]; then
                suffix=""
            fi
            suffix_clean=${suffix#-}

            if [ -z "$suffix_clean" ]; then
                outname="flash_os.bin"
                signedname="os_cntr_signed.bin"
                csfname="csf_linux_img.txt"
            else
                outname="flash_os_${suffix_clean}.bin"
                signedname="os_cntr_signed_${suffix_clean}.bin"
                csfname="csf_linux_${suffix_clean}_img.txt"
            fi

            cp ${DEPLOY_DIR_IMAGE}/$dtb_name ${BOOT_STAGING}/imx93-11x11-evk.dtb
            make SOC=${IMX_BOOT_SOC_TARGET} ${REV_OPTION} ${MKIMAGE_EXTRA_ARGS} dtbs=imx93-11x11-evk.dtb flash_kernel
            mv ${BOOT_STAGING}/flash.bin ${BOOT_STAGING}/${outname}

            if [ "${UBOOT_SIGN_ENABLE}" = "1" ]; then
                CST="${DEPLOY_DIR_IMAGE}/cst-signing/linux64/bin/cst"
                CSF_PATH="${DEPLOY_DIR_IMAGE}/cst-signing/${csfname}"
                ln -sfn ${DEPLOY_DIR_IMAGE}/cst-signing/keys ${BOOT_STAGING}/keys
                ln -sfn ${DEPLOY_DIR_IMAGE}/cst-signing/crts ${BOOT_STAGING}/crts
                cd ${BOOT_STAGING}
                ${CST} -i ${CSF_PATH} -o ${S}/${signedname}
                cd -
            fi
        done
    fi

逐段解释：

    1) 外层 `if [ "${UBOOT_SIGN_ENABLE}" = "1" ]` 包住 kernel container
       生成流程；UBOOT_SIGN_ENABLE=0 时完全不执行，保留官方逻辑。

    2) 检查 ${DEPLOY_DIR_IMAGE}/Image 是否存在，不存在 bbfatal；否则复制到
       ${BOOT_STAGING}，作为 mkimage 的输入。imx-mkimage 的 flash_kernel
       目标通常从 BOOT_STAGING 读取 linux.bin/Image？这里实际复制的是
       ${DEPLOY_DIR_IMAGE}/Image 到 ${BOOT_STAGING}/Image（cp 目标目录），
       源码注释说 “as linux.bin”，但命令没有重命名；mkimage 的
       flash_kernel 规则如何找到 Image 取决于 soc.mak（可能按名字找
       Image 或 linux.bin），需要以实际 mkimage 规则为准。这一点在
       换 imx-mkimage 版本时尤其要验证。

    3) dtb_files="${KERNEL_DEVICETREE}"：遍历 machine 定义的 4 个 dtb
       （myir/myd-lmx9x-11x11*.dtb）。

    4) 命名规则：
       - dtb_name = basename (例如 myd-lmx9x-11x11-hdmi.dtb)
       - dtb_base = 去掉 .dtb（myd-lmx9x-11x11-hdmi）
       - suffix = dtb_base 去掉 ${MACHINE} 前缀
         （myd-lmx9x-11x11-hdmi -> -hdmi）
         如果 dtb_base 不以 MACHINE 开头，则 suffix 保持 dtb_base；
         注释中的 fallback `if [ "$suffix" = "$dtb_base" ]` 把它清空。
       - suffix_clean = 去掉前导 "-"（hdmi）
       - 主 dtb（suffix_clean 为空）：
             flash_os.bin / os_cntr_signed.bin / csf_linux_img.txt
       - hdmi/lvds/rgb：
             flash_os_hdmi.bin / os_cntr_signed_hdmi.bin /
             csf_linux_hdmi_img.txt
       这套命名必须和 cst-signing-tools/files/csf_linux_*.txt 以及
       machine 的 SECURE_BOOT_FILES 严格一致。

    5) 对每个 dtb：
       - 复制到固定名 ${BOOT_STAGING}/imx93-11x11-evk.dtb（硬编码 NXP EVK
         名称）；
       - 执行 make ... dtbs=imx93-11x11-evk.dtb flash_kernel，生成
         BOOT_STAGING/flash.bin（kernel container 镜像）；
       - mv 为 flash_os*.bin（中间文件，后面不再使用）；
       - 用 CST 和对应 csf_linux_*.txt 生成 ${S}/os_cntr_signed*.bin。

    6) `cd ${BOOT_STAGING}` 后用 ${CST}：是因为 CSF 模板里的文件名
       可能相对当前目录（如 Image、keys/、crts/、flash.bin），且
       keys/crts 软链接建在 BOOT_STAGING；执行完 `cd -` 回到原目录。

    7) 这个块在 `for target in ${IMXBOOT_TARGETS}` 内部：
       IMXBOOT_TARGETS_SD 有 3 个 target，所以整个 kernel container
       流程会重复执行 3 次（每个 target 4 个 dtb = 12 次 cst 调用），
       生成相同文件并反复覆盖。这是实现上的冗余/低效，但结果通常
       正确（前提是每次都成功）。

#### 15.9.3 hunk 2 的后半：签名 u-boot-atf 和二次打包


在官方 `case $target` 执行完（生成 flash.bin）后，插入：

    if [ "${UBOOT_SIGN_ENABLE}" = "1" ] && [ -x "${DEPLOY_DIR_IMAGE}/cst-signing/linux64/bin/cst" ]; then
        CST="${DEPLOY_DIR_IMAGE}/cst-signing/linux64/bin/cst"
        CSF_UBOOT_ATF="${DEPLOY_DIR_IMAGE}/cst-signing/csf_uboot_atf.txt"
        CSF_BOOT="${DEPLOY_DIR_IMAGE}/cst-signing/csf_boot_image.txt"

        ln -sfn ${DEPLOY_DIR_IMAGE}/cst-signing/keys ${BOOT_STAGING}/keys
        ln -sfn ${DEPLOY_DIR_IMAGE}/cst-signing/crts ${BOOT_STAGING}/crts

        if [ -f "${BOOT_STAGING}/u-boot-atf-container.img" ]; then
            cd ${BOOT_STAGING}
            ${CST} -i ${CSF_UBOOT_ATF} -o signed-u-boot-atf-container.img
            mv signed-u-boot-atf-container.img u-boot-atf-container.img
            cd -
        else
            bbwarn "u-boot-atf-container.img not found, skipping container signing"
        fi

        case $target in
        *no_v2x)
            make SOC=${IMX_BOOT_SOC_TARGET} ${REV_OPTION} V2X=NO dtbs=${UBOOT_DTB_NAME_EXTRA} flash_linux_m4
            ;;
        *stmm_capsule)
            make SOC=${IMX_BOOT_SOC_TARGET} TEE=tee.bin-stmm ${MKIMAGE_EXTRA_ARGS} dtbs=${UBOOT_DTB_NAME} ${REV_OPTION} ${target}
            ;;
        *)
            make SOC=${IMX_BOOT_SOC_TARGET} ${REV_OPTION} ${MKIMAGE_EXTRA_ARGS} dtbs=${UBOOT_DTB_NAME} ${target}
            ;;
        esac

        if [ -f "${BOOT_STAGING}/flash.bin" ]; then
            cd ${BOOT_STAGING}
            ${CST} -i ${CSF_BOOT} -o signed-flash.bin
            cd -
            cp ${BOOT_STAGING}/signed-flash.bin ${S}/${BOOT_CONFIG_MACHINE_EXTRA}-${target}
        else
            bbfatal "flash.bin not found after second build"
        fi
    else
        if [ -e "${BOOT_STAGING}/flash.bin" ]; then
            cp ${BOOT_STAGING}/flash.bin ${S}/${BOOT_CONFIG_MACHINE_EXTRA}-${target}
        fi
    fi

逐段解释：

    1) 外层条件要求 UBOOT_SIGN_ENABLE=1 且 cst 可执行；如果 cst 不可执行，
       走 else 分支直接拷贝未签名的 flash.bin，且没有报错！这可能导致
       “以为开启了安全启动但产物没签名”。正常流程中 do_compile 依赖
       cst-signing-tools:do_deploy，所以 cst 应该存在；但如果你手工
       改了变量/路径或 cst 部署失败，这个静默回退很危险。

    2) 把 deploy 目录下的 keys/crts 软链接进 BOOT_STAGING；CST 模板里的
       相对路径需要这些目录。

    3) 签名 u-boot-atf-container.img：如果文件存在，用 csf_uboot_atf.txt
       签名，输出 signed-u-boot-atf-container.img，再 mv 覆盖原文件。
       注意这里没有 `cmd_check`/exit code 检查，cst 失败时脚本可能继续
       （取决于 shell 是否 set -e，一般 bitbake shell 未 set -e，
       mv 会报错但后续可能继续）。

    4) 第二次 make：官方第一次 make 已经构建了 flash.bin，但
       u-boot-atf-container.img 刚被签名覆盖，因此需要再执行一次 make
       重建 flash.bin，让它引用签名后的容器。这里直接调用 make，而不是
       compile_${SOC_FAMILY}；对 no_v2x/stmm_capsule 分支直接复制了
       官方第一次 make 的对应命令。

    5) 检查 BOOT_STAGING/flash.bin 存在，用 csf_boot_image.txt 签名，
       输出 signed-flash.bin，复制到 ${S}/${BOOT_CONFIG_MACHINE_EXTRA}-${target}。
       失败则 bbfatal "flash.bin not found after second build"。

    6) else 分支：非 secure-boot 时按官方原逻辑复制 flash.bin 到 S。

#### 15.9.4 hunk 3：do_deploy 安装签名产物（约 557~559 行）


    if [ "${UBOOT_SIGN_ENABLE}" = "1" ]; then
        install -m 0644 ${S}/os_cntr_signed* ${DEPLOYDIR}
    fi

这段位于 do_deploy 的 `for type in ${UBOOT_CONFIG}` 内的 `for target ...`
循环之后（尚未 unset BOOT_CONFIG_MACHINE_EXTRA）。因为它在 target 循环
内，而 IMXBOOT_TARGETS 有 3 个 target，会把同一批 os_cntr_signed*
重复安装 3 次。功能上幂等（每次覆盖），但日志和耗时增加。

安装产物包括：
    os_cntr_signed.bin
    os_cntr_signed_lvds.bin
    os_cntr_signed_rgb.bin
    os_cntr_signed_hdmi.bin
（由 KERNEL_DEVICETREE 的 4 个 dtb 生成）。

#### 15.9.5 安全启动完整时序（以当前配置开 secure-boot 为例）


    1. machine: DISTRO_FEATURES:append = " secure-boot"
       -> UBOOT_SIGN_ENABLE=1, KERNEL_CONTAINER_TARGETS=1
    2. 构建 U-Boot：
       - u-boot-imx_%.bbappend 条件把 ahab.cfg 加入 SRC_URI；
       - u-boot-configure.inc 的 find_cfgs() 找到 .cfg 文件并
         merge_config，开启 CONFIG_AHAB_BOOT=y；
       - U-Boot 编译出 u-boot.bin 等。
    3. 构建 virtual/kernel：deploy Image 和 4 个 dtb。
    4. 构建 cst-signing-tools：do_deploy 把 cst、keys、crts、CSF 模板
       复制到 ${DEPLOY_DIR_IMAGE}/cst-signing/。
    5. 构建 imx-boot：
       - do_compile 条件依赖先跑 cst deploy 和 kernel deploy；
       - 对每个 target/dtb 用 flash_kernel + cst 生成
         os_cntr_signed*.bin；
       - 第一次 make 生成 flash.bin -> 签 u-boot-atf-container.img ->
         第二次 make 重建 flash.bin -> 用 csf_boot_image.txt 签最终
         flash.bin；
       - do_deploy 安装签名后的 imx-boot-* 和 os_cntr_signed*.bin。
    6. 镜像组装：
       - machine 的 IMAGE_BOOT_FILES 在 secure-boot 时追加
         SECURE_BOOT_FILES（os_cntr_signed*.bin）；
       - wic 生成 boot 分区时把这些文件和 Image/dtb 一起放进去。

#### 15.9.6 坑点和改进建议


    - 硬编码 `imx93-11x11-evk.dtb`：换 DTB 名/SoC 要改两处 cp/make；
    - 未检查 make/cst 的返回值：失败可能继续或只在后续移文件时报错；
    - cst 不存在时静默拷贝未签名 flash.bin，建议改成 bbfatal；
    - kernel container 在 target 循环内重复生成 3 次，建议提取到
      target 循环外，只生成一次；
    - do_deploy 重复安装 os_cntr_signed*，也应提到循环外；
    - KERNEL_CONTAINER_TARGETS 只在依赖里用，do_compile 里判断的是
      UBOOT_SIGN_ENABLE；两者若不同步会造成依赖缺失；
    - 中间文件 flash_os*.bin 留在 BOOT_STAGING，没被使用/清理；
    - 该实现高度依赖 mkimage 的 flash_kernel 目标、soc.mak 变量名、
      Image/linux.bin 命名，升级 imx-mkimage/NXP meta-imx 时要重新
      验证；
    - 如果后续修正，可把 secure-boot 逻辑拆成更清晰的脚本/patch，
      保留“签名失败必须 fatal”的原则。

### 15.10 u-boot-imx-common_2025.04.inc 与 linux-imx_6.12.bb


#### 15.10.1 U-Boot 公共 include


官方（rel_imx_6.12.49_2.2.0）：

    SRC_URI = "${UBOOT_SRC};branch=${SRCBRANCH}"

    UBOOT_SRC ?= "git://github.com/nxp-imx/uboot-imx.git;protocol=https"
    SRCBRANCH = "lf_v2025.04"
    LOCALVERSION ?= "-${SRCBRANCH}"
    SRCREV = "4ddbad60eff308a5b356fb9ab8734ac382ddd692"

MYIR 当前：

    SRC_URI = "${UBOOT_SRC};branch=${SRCBRANCH}"

    UBOOT_SRC ?= "git://github.com/MYiR-Dev/myir-imx-uboot.git;protocol=https"
    SRCBRANCH = "develop_v2025.04"
    LOCALVERSION ?= "-${SRCBRANCH}"
    SRCREV = "fa63cd5b1c5dd0e1a362842b22ddcc13a20cf1ee"
    #SRCREV = "${AUTOREV}"

    DEPENDS += "bc-native bison-native dtc-native flex-native
                gnutls-native python3-setuptools-native xxd-native"

    S = "${WORKDIR}/git"
    B = "${WORKDIR}/build"

    inherit fsl-u-boot-localversion
    BOOT_TOOLS = "imx-boot-tools"

逐项解释：

    UBOOT_SRC ?= ...
        U-Boot 源码 URL。MYIR 换成自己的 GitHub 仓库
        MYiR-Dev/myir-imx-uboot.git，实际板级 defconfig、DTS、驱动改动
        都在该仓库；
    SRCBRANCH = "develop_v2025.04"
        MYIR 的 U-Boot 分支；
    LOCALVERSION ?= "-${SRCBRANCH}"
        内核/Uboot 版本字符串后缀，最终版本会带 -develop_v2025.04；
    SRCREV = "fa63cd5b1c5dd0e1a362842b22ddcc13a20cf1ee"
        固定的 commit，保证可复现；
    #SRCREV = "${AUTOREV}"
        注释掉的开发用值，生产不要打开；
    DEPENDS
        U-Boot 构建所需的 native 工具：bc、bison、dtc、flex、gnutls、
        python3-setuptools、xxd；
    S/B
        git 源码解到 ${WORKDIR}/git，构建目录 ${WORKDIR}/build。

历史：

    6061194346：把官方 SRCREV 注释掉，改为 ${AUTOREV}；
    dc3062a4d9：未改 U-Boot；
    33dd334c27：切换为 MYIR 仓库/分支/固定 SRCREV，且文件模式改为 100755。

与官方仓库的对应关系：

    hub/meta-imx/meta-imx-bsp/recipes-bsp/u-boot/
    u-boot-imx-common_2025.04.inc
    只改 UBOOT_SRC、SRCBRANCH、SRCREV（最终值）；保留官方文件其他内容；
    不要复制文件模式变化。

#### 15.10.2 Kernel recipe


官方关键片段：

    SRC_URI = "${LINUX_IMX_SRC}"
    LINUX_IMX_SRC ?= "git://github.com/nxp-imx/linux-imx.git;protocol=https;branch=${SRCBRANCH}"
    SRCBRANCH = "lf-6.12.y"
    KBRANCH = "${SRCBRANCH}"
    LOCALVERSION = "-lts-next"
    SRCREV = "df24f9428e38740256a410b983003a478e72a7c0"

    IMX_KERNEL_CONFIG_AARCH32 = "imx_v7_defconfig"
    IMX_KERNEL_CONFIG_AARCH64 = "imx_v8_defconfig"

MYIR 当前：

    SRC_URI = "${LINUX_IMX_SRC}"
    LINUX_IMX_SRC ?= "git://github.com/MYiR-Dev/myir-imx-linux.git;protocol=https;branch=${SRCBRANCH}"
    SRCBRANCH = "develop_6.12.49"
    KBRANCH = "${SRCBRANCH}"
    LOCALVERSION = "-lts-next"
    SRCREV = "6d0e8cd9ab1d64e7b8c9ac124c9dd0c233f9642a"
    #SRCREV = "${AUTOREV}"

    IMX_KERNEL_CONFIG_AARCH32 ?= "imx_v7_defconfig"
    IMX_KERNEL_CONFIG_AARCH64 ?= "imx_v8_defconfig"
    KBUILD_DEFCONFIG ?= ""
    KBUILD_DEFCONFIG:mx6-nxp-bsp = "${IMX_KERNEL_CONFIG_AARCH32}"
    KBUILD_DEFCONFIG:mx7-nxp-bsp = "${IMX_KERNEL_CONFIG_AARCH32}"
    KBUILD_DEFCONFIG:mx8-nxp-bsp = "${IMX_KERNEL_CONFIG_AARCH64}"
    KBUILD_DEFCONFIG:mx9-nxp-bsp = "${IMX_KERNEL_CONFIG_AARCH64}"

逐项解释：

    LINUX_IMX_SRC
        换成 MYIR 的 linux 仓库，branch 参数用 ${SRCBRANCH}；
    SRCBRANCH = "develop_6.12.49"
        MYIR 的 6.12.49 分支；
    KBRANCH = "${SRCBRANCH}"
        kernel-yocto 使用的分支；
    LOCALVERSION = "-lts-next"
        仍保留 NXP 的后缀值，不随 MYIR 分支改（是否合适看发行版命名，
        不影响功能）；
    SRCREV = "6d0e8cd9..."
        最终固定提交（78ba402379），此前 33dd334c27 是 a5d4142d...；
    IMX_KERNEL_CONFIG_AARCH32/AARCH64 从 = 改为 ?=
        让 machine 可以覆盖为 myd-lmx9x-11x11_defconfig；
    KBUILD_DEFCONFIG:mx9-nxp-bsp = ${IMX_KERNEL_CONFIG_AARCH64}
        在 mx9 上最终使用 machine 指定的 defconfig；
    DO_CONFIG_V7_COPY:mx9-nxp-bsp = "no"
        do_copy_defconfig 时对 mx9 不复制 arm 32 位配置，而是复制
        arch/arm64/configs/${IMX_KERNEL_CONFIG_AARCH64} 到 .config；
        这也解释了为什么 machine 必须提供 arch/arm64/configs/
        myd-lmx9x-11x11_defconfig；
    LINUX_VERSION = "6.12.49"
        版本号，需和源码版本一致；
    COMPATIBLE_MACHINE = "(imx-nxp-bsp)"
        只允许 NXP BSP override 的 machine 构建。

历史：

    6061194346：注释官方 SRCREV，改 ${AUTOREV}；
    dc3062a4d9：LINUX_IMX_SRC 临时改 bgithub.xyz 镜像；
                 IMX_KERNEL_CONFIG_* 改 ?=；
    33dd334c27：切到 MYIR 仓库/develop_6.12.49，固定 SRCREV a5d4142d...，
                 文件模式改 100755；
    78ba402379：SRCREV 更新为 6d0e8cd9...（DM crypto）。

坑点：

    - SRCBRANCH 和 SRCREV 必须指向同一提交历史；如果 cherry-pick 到
      别的分支，SRCREV 可能不在分支 tip 上；
    - 文件模式 100755 噪音；
    - 如果采用 MYIR 源码，需保证网络能访问
      github.com/MYiR-Dev/myir-imx-linux.git，或在内部 mirror；
    - 如果只改 recipe 的 SRCREV 但本地有旧 sstate，bitbake 应识别
      SRCREV 变化重建，但调试时可用 -c cleansstate virtual/kernel 确认。

### 15.11 SWUpdate：bbappend、defconfig、swupdate.cfg、swu_public.pem


#### 15.11.1 swupdate_%.bbappend 全文（6 行编号，含 1 个空行）


     1  FILESEXTRAPATHS:prepend := "${THISDIR}/${BPN}:"
     2  SRC_URI += "file://defconfig"
     3  SRC_URI += "file://swu_public.pem"
     4  SRC_URI += "file://swupdate.cfg"
     5
     6  DEPENDS:append = " gpgme"

注意：`wc -l` 可能显示 5 行因为末尾无换行；实际内容是上面 5 个非空
逻辑行 + 1 个空行/换行差异。

逐行解释：

    第 1 行：THISDIR 是本 bbappend 所在目录
        meta-myir-bsp/recipes-myir/swupdate/，${BPN} 是 swupdate，
        所以路径是 .../swupdate/swupdate，里面有 defconfig、
        swu_public.pem、swupdate.cfg。
    第 2 行：追加 file://defconfig；上游 swupdate.inc 的 SRC_URI 本来
        就有 file://defconfig，这里提供本层同名文件来覆盖它。
    第 3~4 行：追加 swu_public.pem 和 swupdate.cfg；本层没有写
        do_install，这两个文件的安装由 meta-swupdate-imx 的
        swupdate_%.bbappend 的 do_install:append 完成：
            install -m 644 ${WORKDIR}/sources-unpack/swupdate.cfg ${D}${sysconfdir}/swupdate.cfg
            install -m 644 ${WORKDIR}/sources-unpack/swu_public.pem ${D}${sysconfdir}/swu_public.pem
        因为本层优先级 8 > meta-swupdate-imx 的 7，且 FILESEXTRAPATHS
        指向本层，${WORKDIR}/sources-unpack/swupdate.cfg（或
        UNPACKDIR/同名文件）最终解析到 MYIR 版本。这种“借壳安装”
        依赖同名文件和 layer 优先级，比较脆弱，见 15.11.4。
    第 6 行：DEPENDS:append = " gpgme"；给 swupdate 增加编译时 gpgme
        依赖（尽管 defconfig 里 GPGME 配置看起来是关闭的；可能是
        swupdate 构建脚本固定检查/链接需要，或历史遗留）。

#### 15.11.2 swupdate/defconfig 与官方 NXP defconfig 的 diff


官方 meta-swupdate-imx/recipes-support/swupdate/swupdate/defconfig
共约 96 行；MYIR 当前 101 行。相对官方只有以下差异：

    @@ -55,9 +55,9 @@
     CONFIG_DOWNLOAD=y
     CONFIG_CHANNEL_CURL=y
    -CONFIG_HASH_VERIFY=y
    -CONFIG_SIGNED_IMAGES=y
    -CONFIG_ENCRYPTED_IMAGES=y
    +#CONFIG_HASH_VERIFY is not set
    +#CONFIG_SIGNED_IMAGES is not set
    +#CONFIG_ENCRYPTED_IMAGES is not set
     CONFIG_SURICATTA=y
    ...

    @@ -93,4 +93,9 @@
     CONFIG_BOOTLOADERHANDLER=y
    -# CONFIG_SSBLSWITCH is not set
    -# CONFIG_UCFWHANDLER is not set
    +# CONFIG_SSBLSWITCH is not set
    +# CONFIG_UCFWHANDLER is not set
    +#CONFIG_SIGALG_GPG is not set
    +#CONFIG_SSL_IMPL_GPGME is not set
    +CONFIG_SIGALG_RAWRSA=y
    +CONFIG_DOWNLOAD_SSL=y
    +#CONFIG_SIGALG_RSAPSS is not set

等等：上面这个是 8c22911f8a 初始版本与官方的 diff，初始版本把
HASH_VERIFY/SIGNED_IMAGES/ENCRYPTED_IMAGES 都关了；db3c 才把它们
打开；f0b 才把 SIGALG_RAWRSA 打开并加 DOWNLOAD_SSL。当前 HEAD 的
最终 defconfig 相对官方实际是：

    - 第 58~60 行：三个校验项最终都是 `=y`（与官方相同？官方就是 y，
      所以最终这三项相对官方没有差异，只是中间提交关过又打开）；
    - 第 97~100 行新增：
        #CONFIG_SIGALG_GPG is not set
        #CONFIG_SSL_IMPL_GPGME is not set
        CONFIG_SIGALG_RAWRSA=y
        CONFIG_DOWNLOAD_SSL=y
        #CONFIG_SIGALG_RSAPSS is not set
      （官方原来在 # CONFIG_UCFWHANDLER is not set 处结束，无这些行；
       注意官方原本就有 CONFIG_CURL_SSL 吗？当前第 15 行是
       `# CONFIG_CURL_SSL is not set`，官方也一样，未改。）

关键 Kconfig 选项解释（当前 HEAD）：

    CONFIG_CURL=y
        使用 libcurl 作为下载通道。
    # CONFIG_CURL_SSL is not set
        curl 自身的 SSL 选项；注意与后面新加的 CONFIG_DOWNLOAD_SSL=y
        可能不一致，需通过构建后的 .config 验证实际 HTTPS 支持。
    # CONFIG_SYSTEMD is not set
        SWUpdate 不启用自身的 systemd notify 集成。注意 swupdate.service
        的安装文件有两个同名来源：上游 meta-swupdate 的 swupdate.service
        是 Type=notify，而 meta-swupdate-imx 的 swupdate/ 目录里放了一个
        同名 swupdate.service（Type=exec），并通过 FILESEXTRAPATHS 覆盖
        上游文件；因此镜像中实际用的是 Type=exec 版本（可用 bitbake -e
        swupdate | grep FILESEXTRAPATHS 验证）。升级时不要误以为还是
        Type=notify。
    CONFIG_DEFAULT_CONFIG_FILE="/etc/swupdate.cfg"
        默认配置文件路径；对应 7ae 加的 swupdate.cfg。
    CONFIG_SCRIPTS=y
        安装 shell 脚本/配置加载机制（swupdate.sh、conf.d）。
    CONFIG_HW_COMPATIBILITY=y
    CONFIG_HW_COMPATIBILITY_FILE="/etc/hwrevision"
        硬件兼容性检查：SWU 中 hardware-compatibility 必须匹配
        /etc/hwrevision（board-info 生成 `<machine> 1.0`）。
    CONFIG_SW_VERSIONS_FILE="/etc/sw-versions"
        软件版本文件，对应 board-info 的 sw-versions（1.0）。
    CONFIG_UBOOT=y
    CONFIG_UBOOT_FWENV="/etc/fw_env.config"
    CONFIG_UBOOT_DEFAULTENV="/etc/u-boot-imx-initial-env"
        U-Boot 引导器集成：读写 U-Boot 环境，路径与 uboot-env、libubootenv
        一致；默认 env 文件使用 u-boot-imx-initial-env（和 libubootenv
        patch 对应）。
    CONFIG_SSL_IMPL_OPENSSL=y
    CONFIG_DOWNLOAD=y / CONFIG_CHANNEL_CURL=y
    CONFIG_SURICATTA=y / CONFIG_SURICATTA_HAWKBIT=y
    CONFIG_WEBSERVER=y / CONFIG_MONGOOSE=y / CONFIG_MONGOOSESSL=y
        Web 服务器/remote handler 支持。
    CONFIG_GUNZIP=y
    CONFIG_LIBCONFIG=y / CONFIG_PARSERROOT="" / CONFIG_JSON=y
    CONFIG_LUA=y / CONFIG_LUAPKG="lua" / CONFIG_LUAEXTERNAL 未开
    CONFIG_RAW=y
    CONFIG_LUASCRIPTHANDLER=y / CONFIG_SHELLSCRIPTHANDLER=y
    CONFIG_HANDLER_IN_LUA=y
    CONFIG_ARCHIVE=y
    CONFIG_BOOTLOADERHANDLER=y
    CONFIG_SIGALG_RAWRSA=y
    CONFIG_DOWNLOAD_SSL=y
    未开启：UBIVOL/CFI/DISKPART/RDIFF/REMOTE_HANDLER/SWUFORWARDER/
    SSBLSWITCH/UCFW/GPGBOOT 等。

注意：CONFIG_HASH_VERIFY/SIGNED_IMAGES/ENCRYPTED_IMAGES 最终为 y，
CONFIG_SIGNED_IMAGES 需要签名公钥；CONFIG_ENCRYPTED_IMAGES 只有在
.swu 确实加密时才验证加密，如果镜像未加密要确认此选项不会拒绝。

#### 15.11.3 swupdate.cfg 与 swu_public.pem


swupdate.cfg（7 行）：

    globals :
    {
            public-key-file = "/etc/swu_public.pem";
            loglevel = 4;
            syslog = true;
            no-reinstalling = "1.0";
    };

解释：
    public-key-file：SWUpdate 验签使用的公钥路径；必须和签名 .swu 时
        用的私钥匹配；
    loglevel = 4：日志级别（4 较详细）；
    syslog = true：日志写入 syslog；
    no-reinstalling = "1.0"：阻止安装版本号为 "1.0" 的同一镜像重复
        安装（与 sw-versions 的版本/打包脚本的版本对应），升级到新
        版本时必须修改这个值或移除，否则会被拒绝。

swu_public.pem 是 9 行 PEM 格式 RSA 公钥（2048 位），内容以
`-----BEGIN PUBLIC KEY-----` 开头，body 为 base64，以
`-----END PUBLIC KEY-----` 结束。只公钥进镜像，私钥应离线保存。

#### 15.11.4 配置覆盖链和安装路径（关键）


相关 layer 优先级：

    meta-myir-bsp：      8（fsl-bsp-release）
    meta-swupdate-imx：  7（meta-swupdate-ad）
    meta-swupdate：      6（swupdate）

参与 swupdate recipe 的三个 bbappend：

    meta-swupdate（上游）：   swupdate.inc 本身
    meta-swupdate-imx/recipes-support/swupdate/swupdate_%.bbappend：
        FILESEXTRAPATHS:prepend := "${THISDIR}/files:${THISDIR}/swupdate:"
        SRC_URI += "file://swupdate-sysrestart.service"
        SRC_URI += "file://swupdate.cfg"
        SRC_URI += "file://swu_public.pem"
        SRC_URI += "file://0001-mongoose-enable-cgi.patch"
        SRC_URI += "file://sysinfo.cgi"
        do_install:append() 安装 swupdate.cfg、swu_public.pem、
                        swupdate-sysrestart.service、sysinfo.cgi
        file:///www/sysinfo.cgi，其中 cfg/pubkey/service 从
        ${WORKDIR}/sources-unpack/... 读取（即 UNPACKDIR）
    meta-myir-bsp：swupdate_%.bbappend
        FILESEXTRAPATHS:prepend := "${THISDIR}/${BPN}:"
        SRC_URI += file://defconfig
        SRC_URI += file://swu_public.pem
        SRC_URI += file://swupdate.cfg
        DEPENDS:append = " gpgme"

覆盖逻辑：

    1) bitbake 按优先级低到高应用 bbappend：swupdate 上游 -> imx (7)
       -> MYIR (8)；
    2) 所有 SRC_URI += file://swupdate.cfg / swu_public.pem 的条目都
       会尝试解析本地文件；FILESEXTRAPATHS 由各层 prepend，MYIR 的
       路径（meta-myir-bsp/.../swupdate/swupdate/）在搜索顺序最前；
    3) 解包后（UNPACKDIR 默认 ${WORKDIR}/sources-unpack）同名文件
       swupdate.cfg、swu_public.pem 最终是 MYIR 版本；
    4) meta-swupdate-imx 的 do_install:append 按固定路径
       ${WORKDIR}/sources-unpack/swupdate.cfg 安装，于是安装进镜像的
       是 MYIR 的 cfg 和公钥；
    5) MYIR 自己不再写 do_install，这就是 922 之后“借壳安装”的方案。

风险/注意：

    - 这种同名文件覆盖依赖 bbappend 应用顺序、FILESEXTRAPATHS 顺序、
      UNPACKDIR 路径；如果上游 swupdate-imx 改成 `${UNPACKDIR}` 或
      改用 `${WORKDIR}/sources-unpack` 以外路径，MYIR 的覆盖会失效或
      安装出旧文件；
    - 如果不小心只把 MYIR 的 cfg 放进 layer 但没有在 SRC_URI 加同名
      文件，meta-swupdate-imx 仍会装自己的 cfg（可能会覆盖公钥路径）；
    - `no-reinstalling = "1.0"` 是字符串匹配版本号，打包脚本版本没
      改时每次都会被拒绝；测试升级时注意清楚；
    - defconfig 中 CONFIG_ENCRYPTED_IMAGES 打开时，如果 .swu 未加密，
      需要确认 SWUpdate 实际行为；
    - 更稳妥的修正方式是显式覆盖：
        SRC_URI:remove = "file://swupdate.cfg"
        SRC_URI:remove = "file://swu_public.pem"
        SRC_URI += "file://myir-swupdate.cfg"
        SRC_URI += "file://myir-swu_public.pem"
      并自己写 do_install 安装到 /etc/swupdate.cfg 和 /etc/swu_public.pem
      （或者覆盖同名文件但加注释说明）。
    - 依赖 gpgme 但 CONFIG_SIGALG_RAWRSA 用的是 openssl/crypto 实现，
      需确认 gpgme 是否真正被需要（查看 swupdate .config/编译链接）。

### 15.12 cst-signing-tools（最终 40 行）与签名材料


当前 cst-signing-tools.bb 全文（40 行）：

     1  SUMMARY = "CST signing tools and keys for i.MX AHAB"
     2
     3  LICENSE = "GPL-2.0-only"
     4  LIC_FILES_CHKSUM = "file://${THISDIR}/files/licenses/GPL-2;md5=54859035e4a74627c5fc90dd17a62132"
     5
     6  inherit deploy
     7
     8  FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
     9
    10  SRC_URI = " \
    11      file://crts-key.tar.gz \
    12      file://licenses/GPL-2;subdir=${BP} \
    13      file://csf_boot_image.txt \
    14      file://csf_linux_img.txt \
    15      file://csf_linux_hdmi_img.txt \
    16      file://csf_linux_lvds_img.txt \
    17      file://csf_linux_rgb_img.txt \
    18      file://csf_uboot_atf.txt \
    19      file://Release_Notes.txt \
    20      file://Software_Content_Register_CST.txt \
    21  "
    22
    23  S = "${WORKDIR}/crts-key"
    24
    25  do_compile[noexec] = "1"
    26  do_install[noexec] = "1"
    27
    28  do_deploy() {
    29      install -d ${DEPLOYDIR}/cst-signing
    30
    31      cp -r ${S}/keys ${DEPLOYDIR}/cst-signing/
    32      cp -r ${S}/crts ${DEPLOYDIR}/cst-signing/
    33      cp -r ${S}/linux64 ${DEPLOYDIR}/cst-signing/
    34
    35      for f in ${THISDIR}/files/*.txt; do
    36          install -m 0644 "$f" ${DEPLOYDIR}/cst-signing/
    37      done
    38  }
    39
    40  addtask deploy after do_unpack before do_build

逐行解释：

    第 1 行：SUMMARY 说明用途。
    第 3~4 行：LICENSE = GPL-2.0-only，LIC_FILES_CHKSUM 指向
        ${THISDIR}/files/licenses/GPL-2（1 行占位文本的 md5）。
        注意 CST 工具/证书本身的许可证可能不是 GPL-2；这更多是
        layer/recipe 的 metadata。
    第 6 行：inherit deploy，使 do_deploy 成为标准任务并允许部署到
        ${DEPLOYDIR}（即 ${DEPLOY_DIR_IMAGE} 对应目录）。
    第 8 行：FILESEXTRAPATHS 指向本 recipe 的 files 目录，使 file://
        能找到 crts-key.tar.gz、txt、licenses。
    第 10~21 行：SRC_URI：
        - crts-key.tar.gz（无 subdir）：tar 包顶层是 crts-key/，
          包含 keys/（私钥/证书/脚本）、crts/（证书）、linux64/
          （cst/srktool 等工具）；
        - licenses/GPL-2;subdir=${BP}：把 license 放入 UNPACKDIR/BP；
        - 6 个 CSF 模板 txt、Release_Notes.txt、
          Software_Content_Register_CST.txt。
        注意这些 txt 不带 subdir，直接落在 ${UNPACKDIR}/ 下；
        do_deploy 不使用 UNPACKDIR 的 txt，而是直接读 ${THISDIR}/files/*.txt。
    第 23 行：S = "${WORKDIR}/crts-key"。
        tar 包解压到 ${UNPACKDIR}/crts-key；因为 S 以 ${WORKDIR} 开头
        且不以 ${UNPACKDIR} 开头，base.bbclass 的兼容逻辑会把
        ${UNPACKDIR}/crts-key 移回 ${WORKDIR}/crts-key，所以此 S 有效。
        但更现代的写法是 S = "${UNPACKDIR}/crts-key"。
    第 25~26 行：do_compile、do_install 空操作（noexec），因为 cst
        工具是预编译二进制，不需要编译/安装到 rootfs。
    第 28~38 行：do_deploy：
        - 创建 ${DEPLOYDIR}/cst-signing；
        - cp -r keys、crts、linux64；
        - 循环 ${THISDIR}/files/*.txt 安装 0644（包含 6 个 CSF 模板、
          Release_Notes.txt、Software_Content_Register_CST.txt）；
        - 最终 ${DEPLOY_DIR_IMAGE}/cst-signing/ 下同时有：
            keys/（含私钥、证书、脚本、password 文件）
            crts/（SRK 表、证书等）
            linux64/bin/cst、srktool 等
            csf_boot_image.txt、csf_uboot_atf.txt、
            csf_linux_img.txt、csf_linux_hdmi/lvds/rgb_img.txt、
            Release_Notes.txt、Software_Content_Register_CST.txt
    第 40 行：addtask deploy after do_unpack before do_build：
        在解包后部署，保证 imx-boot 的 do_compile 依赖
        cst-signing-tools:do_deploy 时文件已就绪。

crt-key.tar.gz 内容概览（tar tzf）：

    crts-key/
    crts-key/keys/        32 个条目（含私钥 .pem/.der、证书、脚本、
                          key_pass.txt、serial、index.txt 等）
    crts-key/crts/        13 个条目（SRK 表、fuse 参考 bin、证书等；
                          fuse bin 仅随包存在，学习流程不烧写）
    crts-key/linux64/     14 个条目（cst、srktool 等二进制/库）

重要安全/质量提醒：

    - 该 tar 包包含私钥和密码文件，已经提交到 git；对学习仓库要
      特别小心不要推到公开远端。量产必须换成自己生成的 PKI，
      并只把公钥/证书放进镜像，私钥离线保管；
    - 包大小约 15.6MB，不适合频繁进入 git 历史；
    - do_deploy 用 ${THISDIR}/files/*.txt 直接读源码树，绕过 fetch/
      unpack/sstate，建议改成 SRC_URI + ${UNPACKDIR}；
    - LICENSE 声明 GPL-2 与实际 CST 材料许可证需核对；
    - 由 922 替换掉的首版（git 拉 cst-tools + do_generate_keys 生成密钥）
      在最终版已不存在；b099f9ef62 的 openssl-native 依赖也不再需要；
    - cst 工具依赖 host 的 openssl/glibc 版本；目前部署的是 linux64/
      bin 下预编译 x86_64 二进制，构建机若架构/库不兼容会失败。

### 15.13 board-info（版本信息、分区脚本、服务）


#### 15.13.1 board-info.bb（51 行）


     1  SUMMARY = "myir baord info"
     2  DESCRIPTION = "sometimes driver will request firmware and wait for a 60s or 120s, We feed the firmware to it"
     3
     4  LICENSE = "GPL-2.0-only"
     5  LIC_FILES_CHKSUM = "file://licenses/GPL-2;md5=a3ac5472be79591e880a452856ca24d1"
     6
     7
     8  inherit  systemd
     9
    10  S = "${WORKDIR}"
    11
    12  SRC_URI = "file://hwrevision;subdir=${BP} \
    13             file://licenses/GPL-2;subdir=${BP} \
    14             file://myir-swupdate.service;subdir=${BP} \
    15             file://myir-swupdate.sh;subdir=${BP} \
    16             file://board_part_info.conf;subdir=${BP} \
    17             file://sw-versions;subdir=${BP} \
    18            "
    19  S = "${WORKDIR}/${BP}"
    20
    21  HW_MAJOR ?="1"
    22  HW_MINOR ?="0"
    23
    24  #EMMC_DEV ?="2"
    25  #EMMC_DEV_mx8mm = "2"
    26
    27  #SD_DEV ?= "1"
    28  #SD_DEV_mx8mm = "1"
    29
    30  #ROOTFS_A_PART ?="2"
    31  #ROOTFS_B_PART ?="3"
    32
    33
    34  do_install(){
    35  	install -d ${D}${systemd_system_unitdir}
    36  	install -d ${D}${sysconfdir}
    37
    38  	install -m 644 ${S}/myir-swupdate.service ${D}${systemd_system_unitdir}/myir-swupdate.service
    39  	install -m 755 ${S}/myir-swupdate.sh ${D}${sysconfdir}/myir-swupdate.sh
    40  	install -m 644 ${S}/sw-versions ${D}${sysconfdir}/sw-versions
    41  	install -m 644 ${S}/hwrevision ${D}${sysconfdir}/hwrevision
    42  	echo "${MACHINE} ${HW_MAJOR}.${HW_MINOR}" >  ${D}${sysconfdir}/hwrevision
    43
    44  	install -m 644 ${S}/board_part_info.conf ${D}${sysconfdir}/board_part_info.conf
    45
    46  }
    47
    48
    49  SYSTEMD_PACKAGES = "${PN}"
    50  SYSTEMD_SERVICE:${PN} = "myir-swupdate.service"
    51  SYSTEMD_AUTO_ENABLE = "enable"

注意：wc -l 51 但实际 nl 到 51；内容以文件为准。

逐行解释：

    第 1~2 行：SUMMARY 把 board 拼成 baord；DESCRIPTION 明显是从
        firmware 喂狗/固件等待的另一个 recipe 复制过来，完全不相关。
        不影响构建，但可读性差。
    第 4~5 行：GPL-2.0-only，LIC_FILES_CHKSUM 引用 files/licenses/GPL-2。
    第 8 行：inherit systemd。
    第 10 行：S = "${WORKDIR}" —— 随后第 19 行又覆盖为
        "${WORKDIR}/${BP}"；第 10 行是无效的遗留，最终以第 19 行为准。
    第 12~18 行：SRC_URI，6 个文件都 subdir=${BP}，因此解到
        ${UNPACKDIR}/${BP}，base.bbclass 兼容移动到 ${WORKDIR}/${BP}，
        与第 19 行的 S 匹配。
    第 21~22 行：HW_MAJOR/HW_MINOR 弱默认 1/0，可被 local.conf/
        bbappend 覆盖，用于生成 /etc/hwrevision 的硬件版本。
    第 24~31 行：注释掉的分区/设备变量，不生效；实际值由
        board_part_info.conf 提供。
    第 34~46 行 do_install：
        - 创建 systemd unit 目录和 /etc；
        - 安装 service 到 ${systemd_system_unitdir}/myir-swupdate.service
          （0644）；
        - 安装脚本到 /etc/myir-swupdate.sh（0755）；
        - 安装 sw-versions 到 /etc/sw-versions（0644）；
        - 安装源 hwrevision（空文件）到 /etc/hwrevision，随后第 42 行
          用 echo 覆盖为 `<MACHINE> <HW_MAJOR>.<HW_MINOR>`，例如：
              myd-lmx9x-11x11 1.0
        - 安装 board_part_info.conf 到 /etc/board_part_info.conf。
    第 49~51 行：systemd 打包和自启设置。

#### 15.13.2 board_part_info.conf（4 行）


    EMMC_DEV=2
    SD_DEV=1
    ROOTFS_A_PART=2
    ROOTFS_B_PART=4

含义：
    EMMC_DEV=2：eMMC 设备号（/dev/mmcblk2? 还是 mmcblk2 的 2？当前
        myir-swupdate.sh 只 echo 出来，没有用它拼设备路径；烧录脚本
        固定用 mmcblk0，二者并没有真正统一）；
    SD_DEV=1：SD 设备号（同样只 echo）；
    ROOTFS_A_PART=2 / ROOTFS_B_PART=4：A/B rootfs 分区号，和四分区
        烧录布局 p2/p4 对应；myir-swupdate.sh 会读取它来决定生成
        dualA_to_dualB 还是 dualB_to_dualA。mount.sh 逻辑上必须和它
        一致，但实际上 mount.sh 硬编码了 1/2/3/4，并没有读这个文件。

注意 EMMC_DEV=2/SD_DEV=1 与烧录脚本 /dev/mmcblk0 的固定假设
不一致，是分析时值得理清的配置问题。

#### 15.13.3 myir-swupdate.service（10 行）


     [Unit]
     Description=SWUpdate daemon
     After=systemd-journald.service

     [Service]
     ExecStart=/etc/myir-swupdate.sh
     KillMode=mixed

     [Install]
     WantedBy=multi-user.target

逐项：

    - Description 写 SWUpdate daemon，但实际脚本只生成配置文件就退出，
      不是常驻 daemon；
    - After=systemd-journald.service 只保证日志服务先启动；
    - 缺少 Type=oneshot：默认 Type=simple，systemd 会先把服务视为
      active（running），脚本退出后变为 inactive/dead；
    - 没有 Before=swupdate.service 或 Requires=swupdate.service；
      而 swupdate.service 也是开机 enable 的（meta-swupdate 上游
      SYSTEMD_AUTO_ENABLE 默认 enable），两者同时启动时，swupdate.sh
      可能在 myir-swupdate.sh 生成 /etc/swupdate/conf.d/99-myir-swupdate.conf
      之前就读取 conf.d，导致 SWUPDATE_ARGS 为空或为默认值。
      这是实际启动竞态，建议加：
          [Unit]
          Before=swupdate.service
          Wants=swupdate.service
      或在 swupdate.service 上加 After=myir-swupdate.service。
    - KillMode=mixed 对一次性脚本意义不大（脚本退出即结束），
      从 swupdate.service 复制过来的残留；
    - WantedBy=multi-user.target + AUTO_ENABLE=enable 使其开机运行。

#### 15.13.4 myir-swupdate.sh（最终 83 行）


当前脚本全文（nl -ba）：

     1  #!/bin/sh
     2  . /etc/board_part_info.conf
     3  echo EMMC_DEV ${EMMC_DEV}
     4  echo SD_DEV ${SD_DEV}
     5  echo ROOTFS_A_PART=${ROOTFS_A_PART}
     6  echo ROOTFS_B_PART=${ROOTFS_B_PART}
     7
     8  current_rootfs=""
     9
    10  check_root_part_cmdline()
    11  {
    12  	cmdline=`cat /proc/cmdline`
    13  	for i  in $cmdline
    14  	do
    15  		if [[ `echo $i | grep "root="` != "" ]];then
    16  			current_rootfs=${i##*/}
    17  			echo "current_rootfs: $current_rootfs"
    18  		fi
    19  	done
    20
    21
    22  }
    23
    24  check_need_replace_env() {
    25      local current_rootfs="$1"
    26
    27      if [[ -z "$current_rootfs" ]]; then
    28          current_rootfs=$(sed -n 's/.*root=\([^ ]*\).*/\1/p' /proc/cmdline)
    29      fi
    30
    31      echo "Current rootfs: $current_rootfs"
    32
    33      if [[ $current_rootfs =~ ^/dev/mmcblk ]]; then
    34          bootdev=${current_rootfs%%p*}
    35
    36          if ! grep -qF "$bootdev" /etc/fw_env.config; then
    37              echo "Updating fw_env.config to use $bootdev"
    38              sed -i "s|^/dev/mmcblk[0-9]*|${bootdev}|" /etc/fw_env.config
    39              echo "New content:"
    40              cat /etc/fw_env.config
    41          else
    42              echo "Already correct, no change needed."
    43          fi
    44      fi
    45  }
    46
    47
    48  function_on_different_part()
    49  {
    50  	part_num=${current_rootfs##*p}
    51
    52  	mkdir -p /etc/swupdate/conf.d
    53
    54  	case "$part_num" in
    55          ${ROOTFS_A_PART})
    56  		echo "rootfs A part"
    57  		cat > /etc/swupdate/conf.d/99-myir-swupdate.conf << 'EOF'
    58  SWUPDATE_ARGS="-v -d -uhttp://192.168.40.241/myir_1.0_LF_v6.12.49_2.1.0_singlecopy_emmc_image_20260415_sign.swu -e stable,dualA_to_dualB"
    59  SWUPDATE_WEBSERVER_ARGS=""
    60  EOF
    61          ;;
    62          ${ROOTFS_B_PART})
    63                  echo "rootfs B part"
    64  		cat > /etc/swupdate/conf.d/99-myir-swupdate.conf << 'EOF'
    65  SWUPDATE_ARGS="-v -d -uhttp://192.168.40.241/myir_1.0_LF_v6.12.49_2.1.0_singlecopy_emmc_image_20260415_sign.swu -e stable,dualB_to_dualA"
    66  SWUPDATE_WEBSERVER_ARGS=""
    67  EOF
    68          ;;
    69          *)
    70                  echo "con not distinguish part"
    71                  exit 1
    72          esac
    73
    74  	cat /etc/swupdate/conf.d/99-myir-swupdate.conf
    75  }
    76
    77
    78  check_root_part_cmdline
    79
    80  check_need_replace_env
    81
    82  function_on_different_part

逐行解释：

    第 1 行：#!/bin/sh，但后面用了 `[[`、`=~`、`local` 等 bash 特性；
        如果 /bin/sh 是 busybox ash/dash，可能解析失败或行为异常。
        更安全：改 #!/bin/bash 并在 board-info RDEPENDS 加 bash，或
        重写成 POSIX sh。

    第 2 行：`. /etc/board_part_info.conf`，引入 EMMC_DEV/SD_DEV/
        ROOTFS_A_PART/ROOTFS_B_PART。

    第 3~6 行：打印配置值；当前只用于 debug，不参与后续逻辑。

    第 10~22 行：从 /proc/cmdline 找 `root=` 参数：
        `current_rootfs=${i##*/}` 只取最后一段（去掉 /dev/），
        得到 `mmcblk0p2` 这样的值（不带 /dev/）。
        注意：这个全局 current_rootfs 被第 50 行 `${current_rootfs##*p}`
        用来取分区号；如果 root= 用 PARTUUID=/dev/disk/by-...，
        这个逻辑会失败。

    第 24~45 行：修正 /etc/fw_env.config 的设备节点：
        第 25 行 `local current_rootfs="$1"`：函数调用时没有传参，
        所以局部变量为空，但 bash 的 local 会遮蔽全局 current_rootfs；
        第 27~29 行重新用 sed 从 /proc/cmdline 提取完整 root= 路径
        （这里会得到 /dev/mmcblk0p2）；
        第 33 行 `[[ $current_rootfs =~ ^/dev/mmcblk ]]` 匹配 mmcblk；
        第 34 行 `bootdev=${current_rootfs%%p*}`：从 /dev/mmcblk0p2
        去掉最后一个 p 及其后缀 -> /dev/mmcblk0；
        第 36~43 行：如果 /etc/fw_env.config 中没有 bootdev 字符串，
        用 sed 把行首 /dev/mmcblk[0-9]* 替换为 bootdev。
        坑：如果 fw_env.config 里两行原本是 /dev/mmcblk0，而当前 root
        是 mmcblk0p2，grep -qF "/dev/mmcblk0" 会直接匹配到（前缀相同），
        不需要修改；如果实际设备是 mmcblk2，则替换为 /dev/mmcblk2。
        注意 grep -F 是子串匹配，/dev/mmcblk0 会匹配 /dev/mmcblk0p2
        之类，可能误判，但对本文件（只写整设备名）通常没问题。

    第 48~75 行：根据分区号生成 SWUpdate 启动参数：
        第 50 行 part_num=${current_rootfs##*p}：当前全局值若为
        mmcblk0p2 -> 2；若为 mmcblk0p4 -> 4；
        第 52 行 mkdir -p /etc/swupdate/conf.d；
        第 54~72 行 case part_num：
            等于 ROOTFS_A_PART(2)：
                写 99-myir-swupdate.conf，SWUPDATE_ARGS 指向
                http://192.168.40.241/..._sign.swu，环境
                `-e stable,dualA_to_dualB`，即从 A 升到 B；
            等于 ROOTFS_B_PART(4)：
                同样 URL，环境 `-e stable,dualB_to_dualA`；
            其他：打印 con not distinguish part 并 exit 1；
        第 74 行 cat 配置内容，便于日志查看。
        注意：
        - 环境名 dualA_to_dualB/dualB_to_dualA 必须和 .swu 里的
          `software`/`stable` 兼容性描述一致；
        - URL 中的版本号 2.1.0 和日期 20260415 是硬编码测试镜像，
          实际发布必须参数化；
        - 使用单引号 here-doc 'EOF'，所以 ${...} 不会被 shell 展开，
          写进文件的是字面量；
        - 如果 /etc 是只读或磁盘满，写入失败没有检查。

    第 78~82 行：执行顺序：
        check_root_part_cmdline -> check_need_replace_env ->
        function_on_different_part。
        注意 check_need_replace_env 在 bash 中会创建同名 local 变量，
        不影响全局 current_rootfs；但在某些 ash 实现中 local 行为/
        不支持 [[ 可能导致错误。

#### 15.13.5 sw-versions / hwrevision


sw-versions 最终 3 行：

    bootloader 1.0
    rootfs 1.0
    imx-boot 1.0

用途：与 .swu 的 sw-versions 比较，决定哪些组件可升级；必须和
打包 .swu 时的版本文件对应。7ae 删除了 kernel 和 MEasyTest-TRM。

hwrevision 源文件是空文件；do_install 写入：

    myd-lmx9x-11x11 1.0

（格式为 `${MACHINE} ${HW_MAJOR}.${HW_MINOR}`）。SWUpdate 的
CONFIG_HW_COMPATIBILITY_FILE="/etc/hwrevision" 会读取它；.swu 的
hardware-compatibility 必须包含相同硬件字符串/版本，否则拒绝升级。

#### 15.13.6 board-info 整体注意点


    - myir-swupdate.service 和 swupdate.service 启动竞态（见上）；
    - myir-swupdate.sh 的 #!/bin/sh + bash 语法；
    - EMMC_DEV/SD_DEV 未被脚本实际使用，而烧录脚本/mount.sh 用
      硬编码 mmcblk0/p1..p4；
    - URL/版本号/no-reinstalling 都写死在脚本/cfg 里；
    - `DESCRIPTION`、SUMMARY 拼写和文案需清理；
    - board-info recipe 的 S 赋了两次；
    - 脚本没有检查 fw_env.config 是否存在，如果 uboot-env 未安装，
      sed 会报错但继续。

### 15.14 其他系统集成关键文件（补漏）


#### 15.14.1 psplash_git.bbappend 与黑底 patch


官方：

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SRC_URI:append:imx-generic-bsp = " file://imx.conf"

    PACKAGECONFIG:remove:imx-generic-bsp = "${PACKAGECONFIG_REMOVE}"

MYIR 增加两行：

    SPLASH_IMAGES = "file://myir_logo.png;outsuffix=default"
    SRC_URI += "file://0001-FEAT-set-psplash-backgroup-black.patch"

以及 files/ 下新增 myir_logo.png 和 patch。
解释：
    SPLASH_IMAGES 使用强赋值，覆盖默认 splash 图片列表；
    outsuffix=default 生成默认的 splash 头文件/图片；
    黑底 patch 修改 psplash-colors.h 的
    PSPLASH_BACKGROUND_COLOR 0xec,0xec,0xe1 -> 0x0,0x0,0x0。
    风险：psplash 升级可能改宏定义/变量名；文件名 backgroup 拼写
    错误；bbappend 当前 100755 模式噪音。

#### 15.14.2 libubootenv_%.bbappend + uboot-env.bb


libubootenv_%.bbappend（4 行）：

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
    SRC_URI += "file://0001-FEAT-change-default-env-file-to-etc-u-boot-imx-initi.patch"

补丁核心：

    -#define DEFAULT_ENV_FILE "/etc/u-boot-initial-env"
    +#define DEFAULT_ENV_FILE "/etc/u-boot-imx-initial-env"

uboot-env.bb（20 行）：

    SUMMARY = "Myir tools V1.0.0"
    DESCRIPTION = "MYIR Tools Configuration for MYIR boards"
    LICENSE = "MIT"
    LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=..."
    inherit allarch
    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
    SRC_URI = "file://fw_env.config.${MACHINE};subdir=${BP}"
    do_install() {
        install -d ${D}${sysconfdir}
        install -m 0644 ${S}/fw_env.config.${MACHINE} ${D}${sysconfdir}/fw_env.config
    }
    FILES:${PN} += "${sysconfdir}/fw_env.config"

解释：
    U-Boot recipe PN=u-boot-imx，UBOOT_INITIAL_ENV 默认
    ${PN}-initial-env = u-boot-imx-initial-env，所以 libubootenv
    默认的 /etc/u-boot-initial-env 必须 patch；
    uboot-env 安装 /etc/fw_env.config 两行：
        /dev/mmcblk0 0x700000 0x4000
        /dev/mmcblk0 0x704000 0x4000
    其中 offset/size 必须和 U-Boot ENV_OFFSET/ENV_SIZE 一致；
    inherit allarch + MACHINE 相关文件是潜在 sstate 复用风险，
    应改 PACKAGE_ARCH = "${MACHINE_ARCH}"；SUMMARY 是复制残留。

#### 15.14.3 busybox/simple.script


该文件覆盖 poky 的 udhcpc 默认脚本，差异集中在 renew|bound
分支的默认路由 metric（第 59~78 行）：

    metric=10
    case "$interface" in
        eth*)  metric=10 ;;
        wlan0) metric=20 ;;
        ppp0)  metric=30 ;;
    esac
    for i in $router ; do
        ip route add default via $i metric $metric dev $interface
        metric=$(($metric + 1))
    done

eth0 -> 10，wlan0 -> 20，ppp0 -> 30，其余接口默认 10；每多一个
router 网关 metric 递增 1。仅影响 udhcpc 的 renew/bound 事件；不
影响 wpa_supplicant/pppd 自己添加的路由，除非它们也调用这个脚本。
覆盖机制依赖 busybox_%.bbappend 中已有的 FILESEXTRAPATHS，不需要
修改 bbappend；潜在风险是 poky 升级 simple.script 后，本层版本
不会自动包含 poky 的修复，需要手工同步（可对比 diff）。

#### 15.14.4 packagegroup-core-tools-testapps.bbappend


    RDEPENDS:${PN}:remove = "connman connman-tools connman-tests connman-client"

只删除 packagegroup 的 RDEPENDS，不删除 recipe；要确认镜像没有
其他地方把 connman 拉进来（如 connman-conf、IMAGE_INSTALL 显式包）。
文件末尾无换行，应补上。

#### 15.14.5 autorun-script / auto-wifi / ppp-quectel / myir-test-function / myir-tools / myir-lvgl


这些 recipe 的逐文件内容已在第 14 章对应提交中说明，这里补充共性
检查点：

    - 多个 recipe 用了 PACKAGE_ARCH = "${MACHINE_ARCH}"（auto-wifi、
      autorun、myir-test-function），但 myir-lvgl、myir-tools、
      ppp-quectel、uboot-env 未设置，需要按机器相关性评估；
    - myir-tools 的 FILESEXTRAPATHS 带 ${MACHINE}，但未设
      COMPATIBLE_MACHINE/PACKAGE_ARCH；
    - 多处脚本使用 /bin/sh 却有 bash 语法（尤其 myir-swupdate.sh），
      需要统一 shebang 和依赖；
    - 多个 recipe 的 LICENSE 不一致或只有占位文本（ppp-quectel 的
      MIT vs 文本 LGPLv2；autorun/board-info/fac-burn 的 GPL-2 文件
      只有 1 行/来自 common）；
    - 大量二进制/媒体（logo.png、song.mp3/wav、crts-key.tar.gz）
      直接进 git，学习分支要评估仓库体积和私钥安全；
    - 本地文件引入方式混用 `S=${WORKDIR}/${BP}` 与
      `${UNPACKDIR}/${BP}`，新代码建议统一 `${UNPACKDIR}`；
    - MYIR 许多文件从 100644 变成 100755，这是历史噪音，同步时应
      应保持常规文件 100644、脚本 100755（并且 .bb/.inc/.conf/.txt/
      .patch 都 100644）。

#### 15.14.6 需要修正的旧文档描述（与当前 HEAD 对齐）


旧版内容中有几处和当前 HEAD 不一致，阅读时以本章为准：

    1) 旧 10.1 写 NTP 是直接 `echo "NTP=..." >> timesyncd.conf`；
       当前脚本会先判断文件是否存在，并在已有 NTP= 时用 sed 替换；
    2) 旧 10.7 写 busybox ftpget 配置是 MYIR 新增；实际
       busybox_%.bbappend 和 ftpget.cfg 在官方 meta-imx-bsp 中本来就
       存在，MYIR 只新增了 simple.script（hidden override）；
    3) 旧 11.3 把 UBOOT_CONFIG_FRAGMENT 当成生效机制；实际 poky 的
       u-boot-configure.inc 通过 find_cfgs() 合并 SRC_URI 里的 *.cfg，
       UBOOT_CONFIG_FRAGMENT 在当前树中没有任何消费者；
    4) 旧 cst 描述需要区分历史：首版是 git 拉 cst-tools + 运行时生成
       密钥；最终 922e 是本地 crts-key.tar.gz 部署，不再生成密钥；
    5) 旧 board-info/swupdate 描述要按最终版：ROOTFS_B_PART=4、
       sw-versions 3 行、myir-swupdate.sh 只写 conf.d 不直接运行
       swupdate；
    6) 旧文“8 个修改文件”等口径应以 INIT..HEAD 的 A70/D63/M7 和
       INIT 相对 tag 的 10 个内容差异分开表述；
    7) 59cdc86de3 没有把 KERNEL_DTB_SIZE 从 100 改 200，改 200 的是
       ee83d9bbfe；
    8) 旧文提到 swupdate 公钥“由 MYIR 安装”时，要说明实际安装动作
       仍由 meta-swupdate-imx 的 do_install:append 完成，MYIR 通过
       同名文件 + 优先级 8 覆盖其内容。


## 十六、附录 A：INIT..HEAD 140 文件完整差异总表（含官方对应位置）


### A.1 口径和统计


本附录统计 MYIR 仓库的：

    INIT b7ebc3e3bb8f78100ff56a91c22bfbc9b1b7d6ab
    到
    HEAD 922e0f02a31ea47dc81743ee6e25f87294d26677

命令：

    git diff --find-renames b7ebc3e3bb HEAD --stat
    git diff --find-renames b7ebc3e3bb HEAD --name-status
    git diff --find-renames b7ebc3e3bb HEAD --numstat

总数：

    files changed: 140
    insertions: 6650
    deletions: 1940
    A（新增）: 70
    D（删除）: 63
    M（修改）: 7
    R（重命名）: 0（INIT..HEAD 最终净差异无 rename）

按层：

    meta-myir-bsp：  68 A + 63 D + 6 M = 137
    meta-myir-sdk：   2 A                 =   2
    tools：           1 M                 =   1

7 个修改文件：

    meta-myir-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb
    meta-myir-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
    meta-myir-bsp/recipes-core/psplash/psplash_git.bbappend
    meta-myir-bsp/recipes-core/systemd/systemd_%.bbappend
    meta-myir-bsp/recipes-core/udev/udev-extraconf_%.bbappend
    meta-myir-bsp/recipes-kernel/linux/linux-imx_6.12.bb
    tools/myir-setup-release.sh

注意：

    1) 这 140 个是“INIT..HEAD 之后的净差异”，不是“TAG..HEAD 的
       全部差异”；INIT 相对官方 tag 另有 10 个内容差异/1 个文件名
       差异（见 A.6 和第 4 章），两者要分开看。
    2) 每种状态的增删行数按 git numstat 给出；二进制文件显示 binary。
    3) 官方对应位置按以下规则换算（供同步时参考）：
         meta-myir-bsp/... -> meta-imx/meta-imx-bsp/...
         meta-myir-sdk/... -> meta-imx/meta-imx-sdk/...
         tools/myir-setup-release.sh -> meta-imx/tools/imx-setup-release.sh
       板级 machine/include 的官方母本在 meta-freescale（见 4.9 节）；
       63 个被删除的官方 machine 属于 MYIR 精简仓库行为，不是功能改动，
       同步时不应删除官方 machine。
    4) 同一个逻辑改动可能跨多次提交（例如 cst-signing-tools 最终
       被 922 重写、myir-swupdate.sh 被 7ae 重写）；本表列的是
       最终净文件状态，逐提交来源看第 14 章。


### A.2 meta-myir-bsp（137 个文件）


A.2.1 新增（68 个）

  [A] +48/-0
      MYIR:  meta-myir-bsp/conf/machine/include/myir-lmx9x-evk.inc
      官方位置: hub/meta-freescale/conf/machine/include/myir-lmx9x-evk.inc（推荐；或 meta-imx-bsp 同路径）
  [A] +57/-0
      MYIR:  meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf
      官方位置: hub/meta-freescale/conf/machine/myd-lmx9x-11x11.conf（推荐；或 meta-imx-bsp 同路径）
  [A] +4/-0
      MYIR:  meta-myir-bsp/dynamic-layers/meta-arm/recipes-security/optee/optee-examples_4.8.0.bb
      官方位置: meta-imx/meta-imx-bsp/dynamic-layers/meta-arm/recipes-security/optee/optee-examples_4.8.0.bb
  [A] +25/-0
      MYIR:  meta-myir-bsp/recipes-bsp/libubootenv/files/0001-FEAT-change-default-env-file-to-etc-u-boot-imx-initi.patch
      官方位置: meta-imx/meta-imx-bsp/recipes-bsp/libubootenv/files/0001-FEAT-change-default-env-file-to-etc-u-boot-imx-initi.patch
  [A] +4/-0
      MYIR:  meta-myir-bsp/recipes-bsp/libubootenv/libubootenv_%.bbappend
      官方位置: meta-imx/meta-imx-bsp/recipes-bsp/libubootenv/libubootenv_%.bbappend
  [A] +1/-0
      MYIR:  meta-myir-bsp/recipes-bsp/u-boot/files/ahab.cfg
      官方位置: meta-imx/meta-imx-bsp/recipes-bsp/u-boot/files/ahab.cfg
  [A] +5/-0
      MYIR:  meta-myir-bsp/recipes-bsp/u-boot/u-boot-imx_%.bbappend
      官方位置: meta-imx/meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx_%.bbappend
  [A] +2/-0
      MYIR:  meta-myir-bsp/recipes-bsp/uboot-env/files/fw_env.config.myd-lmx9x-11x11
      官方位置: meta-imx/meta-imx-bsp/recipes-bsp/uboot-env/files/fw_env.config.myd-lmx9x-11x11
  [A] +20/-0
      MYIR:  meta-myir-bsp/recipes-bsp/uboot-env/uboot-env.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-bsp/uboot-env/uboot-env.bb
  [A] +99/-0
      MYIR:  meta-myir-bsp/recipes-core/busybox/busybox/simple.script
      官方位置: meta-imx/meta-imx-bsp/recipes-core/busybox/busybox/simple.script
  [A] +1/-0
      MYIR:  meta-myir-bsp/recipes-core/packagegroups/packagegroup-core-tools-testapps.bbappend
      官方位置: meta-imx/meta-imx-bsp/recipes-core/packagegroups/packagegroup-core-tools-testapps.bbappend
  [A] +25/-0
      MYIR:  meta-myir-bsp/recipes-core/psplash/files/0001-FEAT-set-psplash-backgroup-black.patch
      官方位置: meta-imx/meta-imx-bsp/recipes-core/psplash/files/0001-FEAT-set-psplash-backgroup-black.patch
  [A] binary
      MYIR:  meta-myir-bsp/recipes-core/psplash/files/myir_logo.png
      官方位置: meta-imx/meta-imx-bsp/recipes-core/psplash/files/myir_logo.png
  [A] +266/-0
      MYIR:  meta-myir-bsp/recipes-core/udev/udev-extraconf/mount.sh
      官方位置: meta-imx/meta-imx-bsp/recipes-core/udev/udev-extraconf/mount.sh
  [A] +35/-0
      MYIR:  meta-myir-bsp/recipes-myir/auto-wifi/auto-wifi.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/auto-wifi/auto-wifi.bb
  [A] +5/-0
      MYIR:  meta-myir-bsp/recipes-myir/auto-wifi/files/COPYING
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/auto-wifi/files/COPYING
  [A] +60/-0
      MYIR:  meta-myir-bsp/recipes-myir/auto-wifi/files/ifup_wifi_ap
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/auto-wifi/files/ifup_wifi_ap
  [A] +109/-0
      MYIR:  meta-myir-bsp/recipes-myir/auto-wifi/files/ifup_wifi_sta
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/auto-wifi/files/ifup_wifi_sta
  [A] +3047/-0
      MYIR:  meta-myir-bsp/recipes-myir/auto-wifi/files/myir_hostapd.conf
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/auto-wifi/files/myir_hostapd.conf
  [A] +12/-0
      MYIR:  meta-myir-bsp/recipes-myir/auto-wifi/files/myir_udhcpd.conf
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/auto-wifi/files/myir_udhcpd.conf
  [A] +33/-0
      MYIR:  meta-myir-bsp/recipes-myir/autorun-script/autorun-script.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/autorun-script/autorun-script.bb
  [A] +11/-0
      MYIR:  meta-myir-bsp/recipes-myir/autorun-script/files/autorun.service
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/autorun-script/files/autorun.service
  [A] +4/-0
      MYIR:  meta-myir-bsp/recipes-myir/autorun-script/files/autorun.sh
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/autorun-script/files/autorun.sh
  [A] +1/-0
      MYIR:  meta-myir-bsp/recipes-myir/autorun-script/files/licenses/GPL-2
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/autorun-script/files/licenses/GPL-2
  [A] +51/-0
      MYIR:  meta-myir-bsp/recipes-myir/board-info/board-info.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/board-info/board-info.bb
  [A] +4/-0
      MYIR:  meta-myir-bsp/recipes-myir/board-info/board-info/board_part_info.conf
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/board-info/board-info/board_part_info.conf
  [A] +0/-0
      MYIR:  meta-myir-bsp/recipes-myir/board-info/board-info/hwrevision
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/board-info/board-info/hwrevision
  [A] +1/-0
      MYIR:  meta-myir-bsp/recipes-myir/board-info/board-info/licenses/GPL-2
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/board-info/board-info/licenses/GPL-2
  [A] +10/-0
      MYIR:  meta-myir-bsp/recipes-myir/board-info/board-info/myir-swupdate.service
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/board-info/board-info/myir-swupdate.service
  [A] +83/-0
      MYIR:  meta-myir-bsp/recipes-myir/board-info/board-info/myir-swupdate.sh
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/board-info/board-info/myir-swupdate.sh
  [A] +3/-0
      MYIR:  meta-myir-bsp/recipes-myir/board-info/board-info/sw-versions
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/board-info/board-info/sw-versions
  [A] +40/-0
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/cst-signing-tools.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/cst-signing-tools.bb
  [A] +542/-0
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/files/Release_Notes.txt
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/files/Release_Notes.txt
  [A] +70/-0
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/files/Software_Content_Register_CST.txt
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/files/Software_Content_Register_CST.txt
  [A] binary
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/files/crts-key.tar.gz
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/files/crts-key.tar.gz
  [A] +21/-0
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_boot_image.txt
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/files/csf_boot_image.txt
  [A] +21/-0
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_linux_hdmi_img.txt
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/files/csf_linux_hdmi_img.txt
  [A] +21/-0
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_linux_img.txt
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/files/csf_linux_img.txt
  [A] +21/-0
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_linux_lvds_img.txt
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/files/csf_linux_lvds_img.txt
  [A] +21/-0
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_linux_rgb_img.txt
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/files/csf_linux_rgb_img.txt
  [A] +21/-0
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_uboot_atf.txt
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/files/csf_uboot_atf.txt
  [A] +1/-0
      MYIR:  meta-myir-bsp/recipes-myir/cst-signing-tools/files/licenses/GPL-2
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/cst-signing-tools/files/licenses/GPL-2
  [A] +62/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-fac-burn/myir-fac-burn.bb
  [A] +11/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/fac-burn-emmc.service
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/fac-burn-emmc.service
  [A] +185/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11.sh
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11.sh
  [A] +215/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11_dual.sh
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11_dual.sh
  [A] +340/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/licenses/GPL-2
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-fac-burn/myir-fac-burn/licenses/GPL-2
  [A] +39/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-lvgl/myir-lvgl_1.0.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-lvgl/myir-lvgl_1.0.bb
  [A] +18/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-test-function/files/Makefile
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-test-function/files/Makefile
  [A] +246/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-test-function/files/uart_test.c
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-test-function/files/uart_test.c
  [A] +54/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-test-function/files/watchdog.c
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-test-function/files/watchdog.c
  [A] +30/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-test-function/myir-test-function_1.0.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-test-function/myir-test-function_1.0.bb
  [A] +17/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/etc/myir_test/myir_audio_play
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/etc/myir_test/myir_audio_play
  [A] +22/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/etc/myir_test/myir_camera_capture
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/etc/myir_test/myir_camera_capture
  [A] +22/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/etc/myir_test/myir_camera_preview
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/etc/myir_test/myir_camera_preview
  [A] +1/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/licenses/GPL-2
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/licenses/GPL-2
  [A] binary
      MYIR:  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/usr/share/myir/song.mp3
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/usr/share/myir/song.mp3
  [A] binary
      MYIR:  meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/usr/share/myir/song.wav
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11/usr/share/myir/song.wav
  [A] +37/-0
      MYIR:  meta-myir-bsp/recipes-myir/myir-tools/myir-tools.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/myir-tools/myir-tools.bb
  [A] +1/-0
      MYIR:  meta-myir-bsp/recipes-myir/ppp-quectel/files/LICENSE
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/ppp-quectel/files/LICENSE
  [A] +20/-0
      MYIR:  meta-myir-bsp/recipes-myir/ppp-quectel/files/quectel-chat-connect
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/ppp-quectel/files/quectel-chat-connect
  [A] +8/-0
      MYIR:  meta-myir-bsp/recipes-myir/ppp-quectel/files/quectel-chat-disconnect
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/ppp-quectel/files/quectel-chat-disconnect
  [A] +66/-0
      MYIR:  meta-myir-bsp/recipes-myir/ppp-quectel/files/quectel-dial
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/ppp-quectel/files/quectel-dial
  [A] +26/-0
      MYIR:  meta-myir-bsp/recipes-myir/ppp-quectel/ppp-quectel.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/ppp-quectel/ppp-quectel.bb
  [A] +101/-0
      MYIR:  meta-myir-bsp/recipes-myir/swupdate/swupdate/defconfig
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/swupdate/swupdate/defconfig
  [A] +9/-0
      MYIR:  meta-myir-bsp/recipes-myir/swupdate/swupdate/swu_public.pem
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/swupdate/swupdate/swu_public.pem
  [A] +7/-0
      MYIR:  meta-myir-bsp/recipes-myir/swupdate/swupdate/swupdate.cfg
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/swupdate/swupdate/swupdate.cfg
  [A] +6/-0
      MYIR:  meta-myir-bsp/recipes-myir/swupdate/swupdate_%.bbappend
      官方位置: meta-imx/meta-imx-bsp/recipes-myir/swupdate/swupdate_%.bbappend
  小计：68 个文件

A.2.2 删除（63 个，全部为 6061194346 删除的官方 machine）

  [D] +0/-30
      MYIR:  meta-myir-bsp/conf/machine/imx6dlsabresd.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-62
      MYIR:  meta-myir-bsp/conf/machine/imx6qpdlsolox.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-26
      MYIR:  meta-myir-bsp/conf/machine/imx6qpsabresd.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-29
      MYIR:  meta-myir-bsp/conf/machine/imx6qsabresd.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-26
      MYIR:  meta-myir-bsp/conf/machine/imx6solosabresd.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-89
      MYIR:  meta-myir-bsp/conf/machine/imx6ul7d.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-25
      MYIR:  meta-myir-bsp/conf/machine/imx6ul9x9evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-32
      MYIR:  meta-myir-bsp/conf/machine/imx6ull14x14evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-26
      MYIR:  meta-myir-bsp/conf/machine/imx6ull9x9evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-3
      MYIR:  meta-myir-bsp/conf/machine/imx6ulz14x14evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-31
      MYIR:  meta-myir-bsp/conf/machine/imx7d12x12lpddr3arm2.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-8
      MYIR:  meta-myir-bsp/conf/machine/imx8dxla1-ddr3l-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-8
      MYIR:  meta-myir-bsp/conf/machine/imx8dxla1-lpddr4-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-8
      MYIR:  meta-myir-bsp/conf/machine/imx8dxlb0-ddr3l-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-8
      MYIR:  meta-myir-bsp/conf/machine/imx8dxlb0-fips-lpddr4-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-8
      MYIR:  meta-myir-bsp/conf/machine/imx8dxlb0-lpddr4-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-11
      MYIR:  meta-myir-bsp/conf/machine/imx8dxlevk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-4
      MYIR:  meta-myir-bsp/conf/machine/imx8dxmek.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-24
      MYIR:  meta-myir-bsp/conf/machine/imx8mm-ddr4-ab2.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-22
      MYIR:  meta-myir-bsp/conf/machine/imx8mm-lpddr4-ab2.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-29
      MYIR:  meta-myir-bsp/conf/machine/imx8mmevk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-19
      MYIR:  meta-myir-bsp/conf/machine/imx8mn-ddr4-ab2.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-19
      MYIR:  meta-myir-bsp/conf/machine/imx8mn-lpddr4-ab2.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-3
      MYIR:  meta-myir-bsp/conf/machine/imx8mnddr3levk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-30
      MYIR:  meta-myir-bsp/conf/machine/imx8mnevk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-17
      MYIR:  meta-myir-bsp/conf/machine/imx8mnul-ddr3l-ab2.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-46
      MYIR:  meta-myir-bsp/conf/machine/imx8mp-lpddr4-frdm.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-31
      MYIR:  meta-myir-bsp/conf/machine/imx8mp-lpddr4-ndm.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-39
      MYIR:  meta-myir-bsp/conf/machine/imx8mp-navq.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-31
      MYIR:  meta-myir-bsp/conf/machine/imx8mpevk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-48
      MYIR:  meta-myir-bsp/conf/machine/imx8mpul-lpddr4-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-14
      MYIR:  meta-myir-bsp/conf/machine/imx8mqevk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-41
      MYIR:  meta-myir-bsp/conf/machine/imx8qmddr4arm2.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-47
      MYIR:  meta-myir-bsp/conf/machine/imx8qmlpddr4arm2.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-22
      MYIR:  meta-myir-bsp/conf/machine/imx8qmmek.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-11
      MYIR:  meta-myir-bsp/conf/machine/imx8qxp-b0-mek.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-7
      MYIR:  meta-myir-bsp/conf/machine/imx8qxpc0lpddr4arm2.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-30
      MYIR:  meta-myir-bsp/conf/machine/imx8qxpc0mek.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-48
      MYIR:  meta-myir-bsp/conf/machine/imx8qxplpddr4arm2.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-4
      MYIR:  meta-myir-bsp/conf/machine/imx8qxpmek.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-25
      MYIR:  meta-myir-bsp/conf/machine/imx8ulp-9x9-lpddr4x-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-28
      MYIR:  meta-myir-bsp/conf/machine/imx8ulpevk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-38
      MYIR:  meta-myir-bsp/conf/machine/imx91-11x11-lpddr4-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-33
      MYIR:  meta-myir-bsp/conf/machine/imx91-11x11-lpddr4-frdm-imx91s.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-27
      MYIR:  meta-myir-bsp/conf/machine/imx91-11x11-lpddr4-frdm.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-36
      MYIR:  meta-myir-bsp/conf/machine/imx91-9x9-lpddr4-qsb.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-41
      MYIR:  meta-myir-bsp/conf/machine/imx91evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-29
      MYIR:  meta-myir-bsp/conf/machine/imx93-11x11-lpddr4x-frdm.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-42
      MYIR:  meta-myir-bsp/conf/machine/imx93-11x11-lpddr4x-pf0900-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-76
      MYIR:  meta-myir-bsp/conf/machine/imx93evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-23
      MYIR:  meta-myir-bsp/conf/machine/imx943-15x15-lpddr4-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-23
      MYIR:  meta-myir-bsp/conf/machine/imx943-19x19-lpddr4-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-23
      MYIR:  meta-myir-bsp/conf/machine/imx943-19x19-lpddr5-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-20
      MYIR:  meta-myir-bsp/conf/machine/imx943evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-97
      MYIR:  meta-myir-bsp/conf/machine/imx95-15x15-lpddr4x-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-49
      MYIR:  meta-myir-bsp/conf/machine/imx95-15x15-lpddr4x-frdm.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-106
      MYIR:  meta-myir-bsp/conf/machine/imx95-19x19-lpddr5-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-73
      MYIR:  meta-myir-bsp/conf/machine/imx95-19x19-verdin.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-10
      MYIR:  meta-myir-bsp/conf/machine/imx95-a1-15x15-lpddr4x-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-10
      MYIR:  meta-myir-bsp/conf/machine/imx95-a1-19x19-lpddr5-evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-10
      MYIR:  meta-myir-bsp/conf/machine/imx95-a1-19x19-verdin.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-18
      MYIR:  meta-myir-bsp/conf/machine/imx95a1evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  [D] +0/-75
      MYIR:  meta-myir-bsp/conf/machine/imx95evk.conf
      官方位置: 不移植（保留官方 63 个 machine；MYIR 为精简仓库删除）
  小计：63 个文件

A.2.3 修改（6 个）

  [M] +123/-3
      MYIR:  meta-myir-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb
  [M] +4/-3
      MYIR:  meta-myir-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
      官方位置: meta-imx/meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
  [M] +2/-1
      MYIR:  meta-myir-bsp/recipes-core/psplash/psplash_git.bbappend
      官方位置: meta-imx/meta-imx-bsp/recipes-core/psplash/psplash_git.bbappend
  [M] +35/-0
      MYIR:  meta-myir-bsp/recipes-core/systemd/systemd_%.bbappend
      官方位置: meta-imx/meta-imx-bsp/recipes-core/systemd/systemd_%.bbappend
  [M] +2/-0
      MYIR:  meta-myir-bsp/recipes-core/udev/udev-extraconf_%.bbappend
      官方位置: meta-imx/meta-imx-bsp/recipes-core/udev/udev-extraconf_%.bbappend
  [M] +6/-5
      MYIR:  meta-myir-bsp/recipes-kernel/linux/linux-imx_6.12.bb
      官方位置: meta-imx/meta-imx-bsp/recipes-kernel/linux/linux-imx_6.12.bb
  小计：6 个文件

### A.3 meta-myir-sdk（2 个文件）


A.3.1 新增（2 个）

  [A] +40/-0
      MYIR:  meta-myir-sdk/recipes-fsl/images/myir-image-burn.bb
      官方位置: meta-imx/meta-imx-sdk/recipes-fsl/images/myir-image-burn.bb
  [A] +82/-0
      MYIR:  meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb
      官方位置: meta-imx/meta-imx-sdk/recipes-fsl/images/myir-image-emmc.bb
  小计：2 个文件

### A.4 tools（1 个文件）


A.4.1 修改（1 个）

  [M] +8/-0
      MYIR:  tools/myir-setup-release.sh
      官方位置: meta-imx/tools/imx-setup-release.sh（只追加 SWUpdate 8 行；不改名）
  小计：1 个文件

### A.5 完整性核对


本附录共列出：

    68 + 63 + 6 = 137（meta-myir-bsp）
    + 2（meta-myir-sdk）
    + 1（tools）
    = 140 个文件路径

状态合计：

    A = 68 + 2 = 70
    D = 63
    M = 6 + 1 = 7
    A + D + M = 70 + 63 + 7 = 140

核对命令：

    cd ~/project/imx/sources/meta-myir
    git diff --name-status --find-renames b7ebc3e3bb HEAD | sort
    git diff --name-status --find-renames b7ebc3e3bb HEAD | cut -f1 | sort | uniq -c
    git diff --numstat --find-renames b7ebc3e3bb HEAD | awk '$1!="-"{i+=$1;d+=$2} END{print i,d}'

最后一行的插入/删除合计应为 6650/1940（不含二进制文件）。

### A.6 INIT 相对官方 tag 的 10 个内容差异（补充对照）


以下不是 INIT..HEAD 的 140 个文件，而是 INIT 第一版复制后相对
官方 tag rel_imx_6.12.49_2.2.0（1cfbbb8f...）的差异：

    1. README.md                                  仓库名/layer 名文本替换
    2. SCR-6.12.49-2.2.0.txt                     3 处 Patch Location 前缀
    3. meta-*-bsp/recipes-bsp/imx-seco/.../0001-add-v2x_test...patch
                                                  注释 patches 前缀
    4. meta-*-bsp/recipes-graphics/imx-gpu-viv/
       imx-gpu-viv-6-overrides.inc               注释 meta-myir
    5. meta-*-cockpit/README                      hook_in_layer 示例路径
    6. meta-*-cockpit/conf/layer.conf             collection/pattern 改名
    7. meta-*-v2x/README                          BBLAYERS/BBMASK 示例路径
    8. meta-*-v2x/conf/layer.conf                 BBMASK 路径改名
    9. tools/myir-setup-release.sh                路径/层名/FSL_EULA_FILE 改名
   10. tools/setup-utils.sh                       注释示例路径

另外：

    tools/imx-setup-release.sh -> tools/myir-setup-release.sh
        （文件名差异；内容差异同时计入上面第 9 项）

其余 697 个文件 blob 完全相同，文件模式/类型完全相同。
SBOM-NXP.spdx.json 和 LICENSE.txt 在 INIT 时未改。

分析结论：这 10 个差异全部是机械改名/注释替换，不是功能改动。

### A.7 从 140 个文件反推“哪些最值得先看”


第一次读 MYIR 代码，建议按以下顺序看（每类给出对应文件）：

    1) 板级入口：
        meta-freescale/conf/machine/myd-lmx9x-11x11.conf（推荐落点）
        meta-freescale/conf/machine/include/myir-lmx9x-evk.inc
    2) 镜像：
        meta-imx-sdk/recipes-fsl/images/myir-image-emmc.bb
        meta-imx-sdk/recipes-fsl/images/myir-image-burn.bb
    3) 系统集成：
        systemd_%.bbappend
        udev-extraconf_%.bbappend + mount.sh
        psplash_git.bbappend + patch + logo
        busybox/busybox/simple.script
    4) 安全启动：
        imx-boot_1.0.bb
        u-boot-imx_%.bbappend + ahab.cfg
        cst-signing-tools.bb + files/
        imx-seco 相关（只读参考）
    5) OTA：
        swupdate_%.bbappend + defconfig + swupdate.cfg + swu_public.pem
        board-info/*（recipe、service、script、config）
        myir-fac-burn + 单/双烧录脚本
    6) 私有应用/网络：
        auto-wifi、ppp-quectel、autorun-script、myir-tools、
        myir-lvgl、myir-test-function
    7) 源码切换：
        u-boot-imx-common_2025.04.inc
        linux-imx_6.12.bb
    8) setup：
        meta-imx/tools/imx-setup-release.sh（只加 8 行 SWUpdate）


## 十七、维护、升级、排查时如何看这些差异


本章从“分析和对照”的角度讲维护、升级和排查：面对官方 meta-imx、
meta-freescale、MYIR meta-myir 以及可能已经建立的 -learn 分支，怎样
快速判断差异属于哪一类、来源是什么、升级时要重点检查哪里。

涉及在官方仓库上执行 git rebase、修改文件、提交的具体操作，见配套的
《NXP官方meta-imx/meta-freescale的-learn分支同步MYIR meta-myir的修改参考指南》。

### 17.1 保留三层基线，不要丢掉对照仓库


分析差异时，建议文件系统中保留：

    ~/project/imx/sources/meta-imx       官方 NXP 基线（只读对照）
    ~/project/imx/sources/meta-freescale 官方社区基线（只读对照）
    ~/project/imx/sources/meta-myir      MYIR 厂商 fork（只读对照）

以及按配套文档两阶段工作区流程建立的同步目录：

    ~/project/hub/meta-imx               仅前期用于创建/推送 meta-imx 的 -learn 分支
    ~/project/hub/meta-freescale         仅前期用于创建/推送 meta-freescale 的 -learn 分支
    ~/project/learn/sources/meta-imx     之后唯一参与构建的 meta-imx -learn 工作区
    ~/project/learn/sources/meta-freescale  之后唯一参与构建的 meta-freescale -learn 工作区

不要删除 sources/meta-imx 或 sources/meta-freescale，也不要把
sources/meta-myir 当作要修改的目标。它们的价值：

    - 对照官方实现和 NXP 原始 recipe；
    - 提取 MYIR 的 vendor delta（真正有效的改动）；
    - 升级时做 diff / range-diff；
    - 查 MYIR 每个文件是从哪个官方文件复制/改来的；
    - 判断某个差异是官方本来就有的，还是 MYIR 改的。

注意：同一 collection 的层不能同时挂进 BBLAYERS（meta-myir-bsp 和
meta-imx-bsp 都声明 fsl-bsp-release；两个 meta-freescale 都声明
freescale-layer）。分析时可以在文件系统层面并排存在，构建时只能选一套。

### 17.2 三套口径和提取 MYIR vendor delta 的方法


分析前先明确你在看哪一套口径：

    口径一：官方 tag / revision -> MYIR INIT
        707 个文件复制，10 个内容差异 + setup 脚本 1 个文件名差异；
        绝大多数是前缀/注释/collection 改名，没有功能改动。

    口径二：MYIR INIT -> MYIR HEAD
        140 个路径变化：
            A = 70（新增）
            D = 63（删除，全是 6061194346 删掉的官方 machine）
            M = 7（修改官方已有文件）
        +6650 / -1940。

    口径三：官方 tag -> MYIR HEAD
        口径一 + 口径二叠加后的净结果，用来观察 MYIR 最终相对官方的
        真实差异；不要把 INIT 的 707 个文件全部算成“MYIR 改造”。

常用命令：

    cd ~/project/imx/sources

    # 1. MYIR 从 INIT 开始的全部提交
    git -C meta-myir log --reverse --oneline b7ebc3e3bb..HEAD

    # 2. 每个提交的文件清单和 diff
    git -C meta-myir show --stat --find-renames <commit>
    git -C meta-myir show --find-renames <commit>

    # 3. INIT..HEAD 的净差异（140 个文件，A70/D63/M7）
    git -C meta-myir diff --stat --find-renames b7ebc3e3bb HEAD
    git -C meta-myir diff --name-status --find-renames b7ebc3e3bb HEAD
    git -C meta-myir diff --numstat --find-renames b7ebc3e3bb HEAD

    # 4. 对照官方 tag 和 MYIR INIT（注意先按路径前缀映射）
    diff -ru --exclude=.git meta-imx/meta-imx-bsp meta-myir/meta-myir-bsp | less
    diff -ru --exclude=.git meta-imx/meta-imx-sdk meta-myir/meta-myir-sdk | less
    diff -rq --exclude=.git meta-imx/meta-imx-bsp meta-myir/meta-myir-bsp

    # 5. 只看 MYIR 修改的官方已有文件（7 个）
    git -C meta-myir diff --name-status --find-renames b7ebc3e3bb HEAD | grep '^M'

    # 6. 如果你的 -learn 分支已建立，看它相对官方改了什么
    git -C ~/project/hub/meta-imx \
        diff --stat rel_imx_6.12.49_2.2.0..HEAD
    git -C ~/project/hub/meta-freescale \
        diff --stat 3d2781ad200846183ee3f3391f49512d0ef1b529..HEAD

    # 7. 对比两个分支之间每个补丁是否对应（已建立同步分支时）
    git -C ~/project/hub/meta-imx range-diff \
        rel_imx_6.12.49_2.2.0..<旧同步分支或commit> \
        rel_imx_<新tag>..<新同步分支>

提取 vendor delta 的判断原则：

    - 先跳过 INIT 的改名噪音；
    - 再跳过 63 个 machine 删除（理解成“MYIR 精简仓库”，不是产品功能）；
    - 在 70 个新增 + 7 个修改里，区分：
        * 板级适配：machine/include、DTB、UBOOT_CONFIG、U-Boot/Kernel
          SRC_URI/SRCREV、defconfig 变量；
        * 产品化：镜像、私有 recipe、系统集成、安全启动、SWUpdate/OTA、
          board-info、烧录脚本；
        * 噪音：文件模式 755、根目录误提交 patch、AUTOREV、bgithub
          临时代理、注释/README/SCR 文本替换。
    - 对每个功能改动，找出它“参照的官方文件”和“MYIR 修改的 hunk”。

### 17.3 升级 NXP 官方版本时如何分析差异


当 NXP 发布新版本 meta-imx / meta-freescale 时，分析步骤：

    1. 固定新旧两个基线：
         旧 meta-imx tag、旧 meta-freescale manifest revision；
         新 meta-imx tag、新 meta-freescale manifest revision；
    2. 看官方自身的新旧差异（先不看 MYIR）：
         新功能、变量改名、recipe 版本变化、imx-boot 流程变化、
         systemd/udev/psplash/busybox 改动、SWUpdate 接口变化；
    3. 看 MYIR 的 vendor delta（第 14、15、16 章）；
    4. 把 MYIR 改动逐项对应到新官方文件，判断：
         - 哪些可以直接延续（路径/变量未变）；
         - 哪些需要按新结构改写（例如 imx-boot 的 do_compile 结构、
           systemd 配置格式、swupdate 的 do_install 路径）；
         - 哪些官方新功能/修复与 MYIR 修改冲突；
         - 哪些 MYIR 修改其实已经不需要（上游已修复）；
    5. 重点检查的差异热点：
         - meta-freescale 的 imx-base.inc、imx93-evk.inc、
           tune-cortexa55.inc（MYIR include 的参照源）；
         - meta-imx 的 linux-imx_6.12.bb / u-boot-imx-common_*.inc
           的变量/文件名/版本号；
         - imx-boot_1.0.bb 的 do_compile/do_deploy（签名 hunk 最易冲突）；
         - systemd_%.bbappend、udev-extraconf_%.bbappend、
           psplash_git.bbappend、busybox simple.script；
         - SWUpdate 的 recipe/服务/defconfig/覆盖路径；
         - image recipe 与 IMAGE_FEATURES/EXTRA_IMAGE_FEATURES；
    6. 按配套文档把需要的改动应用到新的 -learn 基线并构建验证；
    7. 如果已维护同步分支，rebase 后用 range-diff 和 diff 核对有没有
       遗漏或改变原意。

注意：不要把新 meta-imx 直接覆盖到 meta-myir 上（会丢失官方历史），
也不要在没看冲突的情况下直接把新官方文件覆盖到同步分支（会丢失自己
提交的改动）。

### 17.4 跟随 MYIR 新版本时如何分析新提交


如果 MYIR 发布新版本或新增提交：

    1. 看它的 git log，找出旧 HEAD 之后的新增提交；
    2. 对新提交按第 3 章分类：机械/板级/产品化/临时或噪音；
    3. 重点检查：machine、recipes-myir、imx-boot、systemd、udev、
       swupdate、board-info、myir-image-*、U-Boot/Kernel SRCREV；
    4. 注意 MYIR 经常“先写后修”或重写：
         - 查同一文件在后续提交是否又被修改；
         - 以最终 HEAD 的状态为准，不把中间错误当目标；
         - 把中间提交和最终状态对照，理解它为什么改。
    5. 如果已维护同步分支，把新增有效 hunk 对应到同步分支对应文件，
       验证方式见配套 B 文档。

### 17.5 版本记录和分析建议


    - 记录每次分析/同步用的官方基线：meta-imx tag/commit、
      meta-freescale manifest revision、manifest 文件名；
    - 记录 U-Boot / Kernel 的仓库 URL、分支、SRCREV；
    - 记录 MYIR 的 HEAD commit（本指南基于 922e0f02a3）；
    - 记录是否启用 secure-boot、DUAL_ROOTFS 值、测试的镜像名；
    - 把“忠实复现 MYIR”和“修正 MYIR 缺陷”分开记录/提交，便于分析
      为什么与 MYIR 不一致；
    - 私钥、口令、大 tar/音频文件名要记录来源，但不放进公开仓库。

### 17.6 setup/local.conf 重置对差异分析的影响


无论分析 MYIR 还是对比自己的构建，都要注意 build 目录的 conf 可能被
setup 脚本重置：

    build-lmx9x/conf/local.conf
    build-lmx9x/conf/bblayers.conf

myir-setup-release.sh / imx-setup-release.sh 在再次 source 时会：

    1) 如果 local.conf.org 存在，用 .org 覆盖 local.conf；
    2) 如果 bblayers.conf.org 存在，用 .org 覆盖 bblayers.conf；
    3) 重新追加脚本里的配置和 BBLAYERS。

所以：

    - 对比变量时用 `bitbake -e` 看“本次实际生效值”，不要只看文件内容；
    - 发现 local.conf 和预期不一致时，先检查 .org 文件和是否重新
      source 过 setup 脚本；
    - 差异分析要记录构建配置来源，避免把环境差异误判成 MYIR 修改。

### 17.7 安全启动、OTA 和烧录差异的检查点


分析或升级这些功能时，重点核对：

    - 密钥/证书/公钥：MYIR crts-key.tar.gz 含私钥和 key_pass.txt，
      仅作学习参考；量产必须换自己的 PKI；
    - SWUpdate 公钥与 .swu 私钥匹配，swupdate.cfg 的 public-key-file
      路径正确；sw-versions、hwrevision、no-reinstalling 配套；
    - U-Boot 环境偏移与 fw_env.config（uboot-env、libubootenv）一致；
    - A/B 分区：board_part_info 的 ROOTFS_A_PART=2/ROOTFS_B_PART=4、
      burn dual 脚本的 4 分区和 KERNEL_DTB_SIZE=200、mount.sh 的
      p1..p4 判断要一致；
    - burn 脚本固定 /dev/mmcblk0 只适合工厂烧录，不能误放进正常镜像；
    - secure-boot 默认关闭；测试开启要清理相关 sstate 并恢复；
    - SWUpdate/myir-swupdate 服务启动顺序、脚本 shebang、硬编码
      URL/版本号等 MYIR 现有问题（详见第 15.13 节）。

### 17.8 排查差异时的常用命令


    # 看当前 BBLAYERS 和 layer collection
    bitbake-layers show-layers

    # 看 recipe / bbappend 来自哪个 layer（判断实际生效来源）
    bitbake-layers show-recipes | grep -E 'myir|imx-image|swupdate|optee'
    bitbake-layers show-appends | grep -E 'systemd|udev|psplash|swupdate|u-boot'

    # 看变量最终值
    bitbake -e myir-image-emmc | grep -E '^IMAGE_BASENAME=|^IMAGE_INSTALL=|^IMAGE_FEATURES='
    bitbake -e virtual/kernel | grep -E '^SRC_URI=|^SRCREV=|^KERNEL_DEVICETREE=|^IMX_KERNEL_CONFIG_AARCH64='
    bitbake -e u-boot-imx | grep -E '^SRC_URI=|^SRCREV=|^UBOOT_CONFIG=|^SRCBRANCH='
    bitbake -e swupdate | grep -E '^SRC_URI=|^FILESEXTRAPATHS='
    bitbake -e imx-boot | grep -E '^UBOOT_SIGN_ENABLE=|^KERNEL_CONTAINER_TARGETS='

    # 看包内容/依赖
    oe-pkgdata-util list-pkg-files <package>
    bitbake -g myir-image-emmc
    cat pn-buildlist

    # 看文件模式/重命名差异
    git -C ~/project/imx/sources/meta-myir diff --summary --find-renames b7ebc3e3bb HEAD
    git -C ~/project/hub/meta-imx diff --summary rel_imx_6.12.49_2.2.0..HEAD

## 十八、附录 B：官方参考文件地图


当你不知道某个配置应该参考哪里时，按下面的表查。

### B.1 machine 相关


    meta-freescale/conf/machine/include/imx-base.inc
    meta-freescale/conf/machine/include/imx93-evk.inc
    meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf
    meta-freescale/conf/machine/include/arm/armv8-2a/tune-cortexa55.inc
    meta-imx/meta-imx-bsp/conf/machine/imx93evk.conf

### B.2 distro 相关


    meta-imx/meta-imx-sdk/conf/distro/fsl-imx-xwayland.conf
    meta-imx/meta-imx-sdk/conf/distro/fsl-imx-wayland.conf
    meta-imx/meta-imx-sdk/conf/distro/fsl-imx-fb.conf
    meta-imx/meta-imx-sdk/conf/distro/fsl-imx-x11.conf
    meta-imx/meta-imx-sdk/conf/distro/include/fsl-imx-base.inc
    meta-imx/meta-imx-sdk/conf/distro/include/fsl-imx-preferred-env.inc

### B.3 image 相关


    meta-imx/meta-imx-sdk/recipes-fsl/images/imx-image-core.bb
    meta-imx/meta-imx-sdk/recipes-fsl/images/imx-image-multimedia.bb
    meta-imx/meta-imx-sdk/recipes-fsl/images/fsl-image-gui.bb
    meta-imx/meta-imx-sdk/recipes-fsl/images/fsl-image-validation-imx.bb

### B.4 bootloader 相关


    meta-imx/meta-imx-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb
    meta-imx/meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx_2025.04.bb
    meta-imx/meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
    meta-imx/meta-imx-bsp/recipes-bsp/imx-atf/imx-atf_2.12.bb

### B.5 kernel 相关


    meta-imx/meta-imx-bsp/recipes-kernel/linux/linux-imx_6.12.bb
    meta-imx/meta-imx-bsp/recipes-kernel/linux/linux-imx-headers_6.12.bb
    meta-imx/meta-imx-bsp/recipes-kernel/linux-firmware/linux-firmware_%.bbappend

### B.6 系统集成相关


    meta-imx/meta-imx-bsp/recipes-core/systemd/systemd_%.bbappend
    meta-imx/meta-imx-bsp/recipes-core/udev/udev-extraconf_%.bbappend
    meta-imx/meta-imx-bsp/recipes-core/psplash/psplash_git.bbappend
    meta-imx/meta-imx-bsp/recipes-core/packagegroups/
    meta-imx/meta-imx-bsp/recipes-core/busybox/

### B.7 安全相关


    meta-imx/meta-imx-bsp/dynamic-layers/meta-arm/recipes-security/optee/
    meta-arm/meta-arm/recipes-security/optee/optee-examples.inc
    meta-imx/meta-imx-bsp/recipes-security/
    meta-imx/meta-imx-bsp/recipes-bsp/imx-seco/
    meta-imx/meta-imx-bsp/recipes-bsp/imx-secure-enclave/

### B.8 OTA 相关


    meta-swupdate/conf/layer.conf
    meta-swupdate-imx/conf/layer.conf
    meta-swupdate-imx/recipes-support/swupdate/
    meta-swupdate-imx/recipes-core/systemd/systemd-swusys_1.0.bb
    meta-swupdate-imx/recipes-extended/images/swupdate-image%.bbappend

### B.9 工具和脚本


    meta-myir/tools/myir-setup-release.sh      （MYIR fork 的改名版）
    meta-imx/tools/imx-setup-release.sh       （官方原名；MYIR 只在末尾追加 8 行）
    meta-imx/tools/setup-utils.sh
    base/setup-environment
    base/conf/bblayers.conf

### B.10 本指南相关命令


    # 看 layer
    bitbake-layers show-layers

    # 看 recipe
    bitbake-layers show-recipes

    # 看 bbappend
    bitbake-layers show-appends

    # 看变量展开
    bitbake -e <recipe>

    # 看依赖
    bitbake -g <image>
    cat pn-buildlist
    cat task-depends.dot

    # 看包内容
    oe-pkgdata-util list-pkg-files <package>

    # 看 deploy 产物
    ls tmp/deploy/images/<machine>/


## 十九、附录 C：关键变量速查


MACHINE
    选择 machine conf。决定 MACHINEOVERRIDES、DTB、U-Boot 配置等。

DISTRO
    选择 distro conf。决定 DISTRO_FEATURES、init 系统、图形后端等。

MACHINEOVERRIDES
    机器相关的 override 列表。常见值：
        mx93
        mx93-nxp-bsp
        use-nxp-bsp

KERNEL_DEVICETREE
    要编译和打包的设备树列表。

KERNEL_DEVICETREE_BASENAME
    设备树基础名，供 machine 内部复用。

IMX_KERNEL_CONFIG_AARCH64
    AArch64 内核 defconfig 名称。

UBOOT_CONFIG
    U-Boot 配置列表。格式：
        key = "defconfig,sdcard"

UBOOT_DTB_NAME
    U-Boot 使用的 DTB 名称。

IMXBOOT_TARGETS
    imx-boot 打包目标，例如 flash_singleboot。

IMX_BOOT_SOC_TARGET
    imx-mkimage 的 SOC 参数，例如 iMX9。

ATF_PLATFORM
    ATF 平台名称，例如 imx93。

SERIAL_CONSOLES
    串口控制台配置，例如 115200;ttyLP0。

IMAGE_INSTALL
    镜像中安装的包。

IMAGE_FEATURES
    镜像特性，例如 ssh-server-openssh、tools-debug。

IMAGE_FSTYPES
    生成的 rootfs 格式，例如 ext4、tar.bz2。

IMAGE_BOOT_FILES
    放到 boot 分区的文件，例如 DTB、kernel、M33 demo。

WKS_FILE_DEPENDS
    wic 生成镜像时依赖的 recipe。

PACKAGE_CLASSES
    包格式，例如 package_rpm、package_deb、package_ipk。

ACCEPT_FSL_EULA
    是否接受 NXP EULA。

FSL_EULA_FILE
    EULA 文件路径。

BBFILE_COLLECTIONS
    layer 的全局唯一标识。

BBFILE_PRIORITY
    layer 优先级。多个 bbappend 时影响应用顺序。

BBMASK
    屏蔽某些 recipe 文件。

BBFILES_DYNAMIC
    动态 layer 的 recipe 匹配规则。

SRCREV
    git 源码固定版本。

SRCBRANCH
    git 分支。

PREFERRED_PROVIDER
    选择哪个 recipe 提供某个虚拟包。

PREFERRED_VERSION
    选择 recipe 版本。

SYSTEMD_SERVICE
    systemd 服务名。

SYSTEMD_AUTO_ENABLE
    是否开机自启。

PACKAGE_ARCH
    包架构。机器相关包用 ${MACHINE_ARCH}。

COMPATIBLE_MACHINE
    recipe 适用的 machine 列表。

FILES:${PN}
    包中包含的文件。

RDEPENDS:${PN}
    运行时依赖。

DEPENDS
    编译时依赖。

DISTRO_FEATURES
    distro 级功能开关，例如 systemd、wayland、x11、secure-boot。
    machine 里追加 secure-boot 会影响 UBOOT_SIGN_ENABLE 和
    KERNEL_CONTAINER_TARGETS。

UBOOT_SIGN_ENABLE
    MYIR 自定义（基于 DISTRO_FEATURES）的变量，值 "1"/"0"；
    控制 imx-boot 是否依赖 cst-signing-tools、是否走签名流程。

KERNEL_CONTAINER_TARGETS
    MYIR 自定义（基于 DISTRO_FEATURES）的变量，值 "1"/"0"；
    控制 imx-boot 的 do_compile 是否依赖 virtual/kernel:do_deploy。

SECURE_BOOT_FILES
    secure-boot 时要加入 IMAGE_BOOT_FILES 的 os_cntr_signed*.bin 列表。

DEFAULT_TIMEZONE
    默认时区，MYIR 设为 Asia/Shanghai。

WATCHDOG_RUNTIME_SEC
    systemd RuntimeWatchdogSec 的值，MYIR 弱默认 30 秒。

UNPACKDIR
    Walnascar 中 file:// 源码/文件的解包目录，默认
    ${WORKDIR}/sources-unpack；新 recipe 应优先使用它而不是
    ${WORKDIR}/sources-unpack 或硬编码路径。

SRC_URI
    recipe 的源码/补丁/本地文件列表；file://、git://、gitsm:// 等。

FILESEXTRAPATHS
    本地 file:// 文件搜索路径；常用
    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"。

FILES
    即 FILES:${PN}，指定包中包含哪些装到 ${D} 的文件/目录。

SYSTEMD_PACKAGES
    哪些包需要处理 systemd 服务；默认 ${PN}。

DUAL_ROOTFS
    MYIR myir-fac-burn 自定义变量：空=单分区，
    "_dual"=A/B 四分区双烧录脚本。

ROOTFS_IMAGE
    MYIR myir-fac-burn 自定义变量，默认 myir-image-emmc，
    指定要打包进 burn 镜像的 rootfs image recipe。

ROOT_HOME
    root 用户 home 目录，通常为 /home/root；
    myir-fac-burn 用它安装 /root/burn_emmc.sh 和 /root/mfgimage。

SWUPDATE
    myir-image-emmc 自定义变量，mx9 时展开为 swupdate 包集合。

OPTEE_TEST
    myir-image-emmc 自定义变量，mx9 时展开为 optee 测试包集合。

IMAGE_BASENAME
    最终镜像文件名前缀，通常 export 设置。

EXTRA_IMAGE_FEATURES
    在 local.conf 里追加 IMAGE_FEATURES 的变量；官方 setup 脚本用它
    追加 package-management。

BB_NUMBER_THREADS / PARALLEL_MAKE
    构建并行度，常写在 local.conf。

PREFERRED_PROVIDER
    选择哪个 recipe 提供某个虚拟包/同名包。

PREFERRED_VERSION
    选择 recipe 版本。

LAYERDEPENDS_<collection>
    layer 依赖的 collection 名列表。

LAYERSERIES_COMPAT_<collection>
    layer 兼容的 Yocto 系列名列表。

BBFILES_DYNAMIC
    动态 layer 的 collection -> recipe 路径映射。

BBFILE_PRIORITY_<collection>
    layer 优先级；数值越大越晚应用，可覆盖低优先级层。

SSTATE_DIR / DL_DIR
    共享状态缓存/下载缓存目录，常写在 local.conf 或 site.conf。


## 二十、总结


用一句话概括 MYIR 的做法：

    MYIR 把 NXP meta-imx 6.12.49-2.2.0 整体复制并改名为 meta-myir，
    保留 meta-freescale 作为官方通用层，然后在 meta-myir 中增加
    MYIR i.MX93 板级 machine、MYIR 镜像、私有用户态 recipe，并对启动、
    看门狗、NTP、触摸屏、自动挂载、安全启动和 A/B OTA 做了产品化修改。

对分析工作来说，最重要的几条结论：

    1. meta-myir 是 meta-imx 的整体 fork/替代，不是叠加层；meta-freescale
       没有被 fork，仍以官方 layer 参与构建；
    2. INIT 复制了 707 个文件，但相对官方 tag 只有 10 个内容差异和 setup
       脚本改名，绝大多数是机械改名/注释/collection 替换；
    3. 后续 37 个提交的净差异是 140 个文件：新增 70、删除 63（全是
       6061194346 删除的官方 machine）、修改 7；
    4. 真正改官方已有文件的只有 7 个：imx-boot、u-boot common inc、
       psplash append、systemd append、udev append、linux-imx recipe、
       setup 脚本；其余都是新增 MYIR 自有文件；
    5. MYIR 的改造要按四类看：
         A. 机械复制改名/文本替换：不是功能改动；
         B. 板级适配：machine/include、DTB、U-Boot/Kernel 源与 SRCREV；
         C. 产品化：镜像、私有 recipe、系统集成、安全启动、OTA、烧录；
         D. 噪音/临时写法：63 个 machine 删除、100644->100755、AUTOREV、
            bgithub 镜像、根目录误提交 patch。
    6. 很多 MYIR 提交是“先写后改”的中间状态（cst、myir-swupdate.sh、
       dual 分区脚本、image 改名、openssl 依赖等），分析/对照时以最终
       HEAD 为准，同时理解每次中间提交的原因；
    7. 维护/升级时要始终区分三套口径：INIT vs 官方 tag、INIT..HEAD、
       官方 tag..HEAD，不能把它们混成一张表。

各章对照：

    第 1~3 章    心智模型、官方基线、改造总路线与分类
    第 4 章      INIT 复制/改名精确分析
    第 5~13 章   MYIR 各步骤的改动与官方参照分析
    第 14 章     38 个 commit 逐提交分析台账
    第 15 章     关键文件逐 hunk 分析与坑点
    第 16 章     140 文件完整净差异总表
    第 17 章     维护、升级、排查时如何看差异
    第 18~19 章  官方参考文件地图、关键变量速查

需要把 MYIR 的有效修改同步到官方 meta-imx / meta-freescale 的 -learn
分支时，请使用配套文档：

    NXP官方meta-imx/meta-freescale的-learn分支同步MYIR meta-myir的修改参考指南.md
