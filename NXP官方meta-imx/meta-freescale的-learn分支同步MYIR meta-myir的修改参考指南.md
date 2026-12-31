# NXP官方meta-imx/meta-freescale的-learn分支同步MYIR meta-myir的修改参考指南

目标：官方原文件只读 + meta-learn 增量层 + core-image-learn / core-image-burn-learn

路径约定：本文用 `~` 表示当前用户家目录；`~/project/learn/sources/...` 也简写为 `learn/sources/...`，`~/project/hub/...` 简写为 `hub/...`。执行命令时 shell 会把 `~` 展开成家目录；`bitbake-layers show-layers`、`bitbake -e` 等命令的输出会显示展开后的路径，与这里的 `~` 指向同一位置。

## 目录

- 文档目的
- 基线约定（两阶段工作区）
- 零、初学者先读：术语、模板来源和阅读方法
- 一、总体方案和命名规则
- 二、工作区准备与 meta-learn 接入（含本章验证总结）
- 三、machine/include 新文件（含本章验证总结）
- 四、Kernel/U-Boot 源码与官方 recipe 增量扩展（含本章验证总结）
- 五、MYIR 私有 recipe 的作用、必要性与移植（含作用/删减表与本章验证总结）
- 六、新镜像与 factory burn（含本章验证总结）
- 七、全量验收、升级与维护
- 八、常见错误与最终检查清单

## 读前说明：创建命令可直接复制执行

从第 2 章开始，文件操作统一采用下面的写法：

    1) 每个操作代码块先执行 cd ~/project/learn，之后使用相对 learn 的短路径
       （如 sources/meta-imx/...）；旧工作区只读参考路径写为 ../imx/...。
    2) 模板派生文件（如 2.1 layer.conf、2.4 setup 脚本、3.3 board conf、
       4.5 mount.sh、4.9 swupdate 配置、5.2 私有脚本）：
       目标路径（目录不存在时先 mkdir -p）+ cp 模板 + 改动表（明确到行号/
       变量/新增/删除）+ 最小 unified diff；不提供 patch 命令。
    3) 没有模板母本的全新文件（bbappend、独立 recipe、小配置）：
       给出 cd + mkdir -p + cat heredoc 完整创建命令，可直接复制执行。

执行前请确认：
- 当前在 ~/project/learn 的 -learn 分支工作区；
- 需要替换的 SRCREV 占位符（4.1/4.2）已替换成你的真实提交号；
- 含私钥的 CST tar 包不要提交到公开 git 仓库。

学习范围边界（重要）：
    本文是学习文档，所有签名/安全启动步骤只在构建主机上生成或修改镜像
    文件；本文不包含也不执行任何 eFuse/OTP 烧写操作，也不会因为构建签名
    镜像而改变开发板 fuse。量产阶段的密钥替换和 fuse 配置另章单独说明，
    不属于本文学习流程。

## 文档目的

本文是《NXP官方meta-imx/meta-freescale被MYIR改造为meta-myir的分析.md》
（简称 A 文档）的配套操作指南，说明如何把 MYIR meta-myir 中真正有效的
修改同步到官方 meta-imx / meta-freescale 的 -learn 分支上，而不 fork
整份 meta-myir。

本文解决的核心问题：

    1. 官方 meta-imx / meta-freescale 的原始文件一行都不改；
    2. 所有 MYIR 改动转换为新增文件：新 recipe、新 bbappend、新配置、
       新 drop-in、新服务、新 patch（由新 recipe/bbappend 携带）；
    3. 新增一个独立的增量层 meta-learn，放在 learn 工作区的
       learn/sources/meta-imx/meta-learn；
    4. 新镜像不再使用 MYIR 的 myir-image-emmc / myir-image-burn，而是：
           core-image-learn
           core-image-burn-learn
    5. MACHINE 不再使用 myd-lmx9x-11x11，而是按官方板卡命名加 -learn：
           MACHINE = "imx93-11x11-lpddr4x-evk-learn"
    6. 所有新增 recipe / package / image / 服务 / 非固定契约配置文件统一
       -learn 后缀；bbappend 文件名必须保持官方 recipe 名，这是唯一例外；
    7. 修改/移除官方 recipe 的行为优先用新 recipe 或 meta-learn 层中的
       bbappend，不复制官方 recipe，不直接改官方文件。

本文和 A 文档的关系：

    A 文档  解释 MYIR 改了什么、为什么改、参照了哪些官方文件、
            每个提交/文件的逐行分析和坑点；
    本文    给出按新方案落地的文件命名、目录、recipe/bbappend 代码骨架、
            分阶段步骤、验证命令、升级维护方法。

详细背景、逐 hunk 原因、38 个提交台账、关键文件逐行分析请看 A 文档；
本文只保留落地必需的信息，不重复长篇历史分析。

本文的写法约定（非常重要）：

    本文从第四章开始，每个修改项都按下面四段写，请按顺序读：
        1) 官方怎么做：给出官方原文件的路径和关键原文；
        2) MYIR 怎么做：给出 meta-myir 中的路径和关键原文；
        3) meta-learn 怎么做：给出新增文件路径与创建/复制命令；模板派生
           文件给出改动表 + 最小 unified diff，全新文件给出完整内容；
        4) 怎么验证：给出命令和期望输出。
    如果正文给出改动表或 unified diff，就按行号/原文对照修改；如果写
    “复制并改名”或给出 heredoc 创建命令，就按命令执行，不要自行增删变量。
    凡是正文列出的步骤和验证命令都必须执行。

## 基线约定（两阶段工作区）


本文采用两阶段工作区：

第一阶段（前期准备，只在 hub 做两件事）：
    ~/project/hub/meta-imx
        - 从 rel_imx_6.12.49_2.2.0（commit 1cfbbb8f9ce1d6071775ea6083b79d98597c8206）
          创建并推送分支 walnascar-6.12.49-2.2.0-learn 到你的 fork
    ~/project/hub/meta-freescale
        - 从 3d2781ad200846183ee3f3391f49512d0ef1b529 创建并推送分支
          walnascar-learn 到你的 fork
    ~/project/hub/imx-manifest
        - 修改并推送 imx-6.12.49-2.2.0_learn.xml，让 meta-imx/meta-freescale
          项目指向你的 fork 分支

第二阶段（learn 是唯一后续工作区）：
    在 ~/project/learn 执行 repo init + repo sync 后，得到：
        ~/project/learn/sources/meta-imx
            branch: walnascar-6.12.49-2.2.0-learn
        ~/project/learn/sources/meta-freescale
            branch: walnascar-learn
    之后所有修改、提交、推送、构建都在 learn 下进行；
    ~/project/hub/meta-imx 和 hub/meta-freescale 只保留为初期备份，
    不再修改，避免 hub 和 learn 出现两份不一致的提交。

只读参考（不属于 learn 工作区）：
    ~/project/imx/sources/meta-myir
        旧工作区里的 MYIR 源码，仅用于复制 logo/mount.sh/私有 recipe 等参考文件；
        不要把 meta-myir 加入 learn 的 BBLAYERS。
    ~/project/hub/meta-imx、hub/meta-freescale
        仅用于第一阶段创建并推送 -learn 分支；后续不要修改。

本文的约定：

    官方 meta-imx 原文件：  learn/sources/meta-imx/meta-imx-bsp、sdk、ml、v2x 内的
                            原有文件（不改）
    官方 meta-freescale：   learn/sources/meta-freescale 内原有文件（不改）
    新增增量层：            learn/sources/meta-imx/meta-learn
    新增 setup 脚本：       learn/sources/meta-imx/tools/imx-setup-release-learn.sh
    构建目录：              ~/project/learn/build-learn
    新 MACHINE：            imx93-11x11-lpddr4x-evk-learn
    新镜像：                core-image-learn、core-image-burn-learn
    新 machine 文件：       learn/sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk-learn.conf
                            learn/sources/meta-freescale/conf/machine/include/imx93-evk-learn.inc
    新 layer 所需文件：     learn/sources/meta-imx/meta-learn/conf/layer.conf
                            learn/sources/meta-imx/meta-learn/COPYING.MIT
                            learn/sources/meta-imx/meta-learn/README.md

    下文命令若以 ~/project/learn 开头，都是在 learn 工作区执行；
    只有 2.0 节的 hub 分支/manifest 准备命令会在 ~/project/hub 下执行。

全文结构速览：

    零、初学者先读：术语、模板来源和阅读方法
    一、总体方案和命名规则
    二、工作区准备（hub 前期 → learn 唯一工作区）与 meta-learn 接入
       含：阶段 0 的层/环境验证、提交和本章总结
    三、machine/include 新文件（meta-freescale）
       含：阶段 1 的首次 bitbake -p、提交和本章总结
    四、Kernel/U-Boot 源码与官方 recipe 增量扩展
       4.1 Kernel；4.2 U-Boot；4.3~4.10 其他官方 recipe
       含：阶段 2/3、4.9 SWUpdate 的验证/提交和本章总结（optee 移至 5.2.10；
       安全启动 CST/imx-boot 可选操作移至第 6 章 6.5/6.6）
    五、MYIR 私有 recipe 的作用、必要性与移植
       5.1 作用/必要性/删减总表；5.2 详细内容；5.3 如何删减；
       5.4 不复制原则
    六、新镜像与 factory burn
       6.1 core-image-learn；6.2 core-image-terminal-learn；
       6.3 core-image-burn-learn；6.4 fac-burn-learn；
       6.5 cst-signing-tools（可选）；6.6 imx-boot 安全启动签名（可选）
       含：阶段 5/6 的完整构建、验证、提交和本章总结
    七、全量验收、升级与维护
       7.1~7.4 验收与 rebase；7.5 最终提交顺序与后续单独修正
    八、常见错误与最终检查清单

全书执行顺序（只在这里完整列一次；各章末不重复全文流程）：

    1) 第 2 章：准备 learn 工作区、meta-learn 层、setup 脚本和 build-learn；
       完成阶段 0 验证与提交（2.7）。
    2) 第 3 章：创建 machine include/board conf；在 3.5 做第一次 bitbake -p；
       完成阶段 1 验证与提交（3.6）。此时不修改源码，不创建源码 -learn 分支。
    3) 第 4～6 章：按下面的顺序完成修改，每章末尾完成本阶段验证与提交：
         a. 4.1 Kernel：只读检查 → 真要改源码时才建本地 -learn 分支（不 push）
            → 复制 NXP 模板并按改动表合入差异 → commit → 有实际提交后才 push → 写 bbappend；
         b. 4.2 U-Boot：同样流程；
         c. 4.3~4.10：其余官方 recipe 增量（4.9 SWUpdate 等；optee-examples
            移至第五章 5.2.10）；
         d. 第 5 章：按 5.1 总表决定保留/删减，再创建私有 recipe；
         e. 第 6 章：创建核心镜像、控制台终端镜像、烧录镜像和 factory burn，
            完成完整构建；6.2 为基于 core-image class 的纯控制台镜像；
            6.5 CST 与 6.6 imx-boot 安全启动签名为可选操作，按需启用，
            默认非安全启动最小系统可跳过 6.5 和 6.6。
    4) 第 7 章：零修改验收、全量验证、官方升级/rebase、最终提交顺序。
    5) 第 8 章：常见错误排查和最终检查清单。

    每个修改项按固定四段写：官方怎么做 → MYIR 怎么做 →
    meta-learn 怎么做 → 怎么验证。
    每个大章节末尾有“本章验证与提交总结”，每个小节末尾有“本节总结”；
    执行时按章末“下一章”进入下一章即可。


## 零、初学者先读：术语、模板来源和阅读方法


这一章用最直白的话解释本文反复出现的名词；不先弄清这些词，后面的
recipe/bbappend/layer 会看不懂。

### 0.1 最小术语表


    layer（层）
        一个带 conf/layer.conf 的目录，里面放 recipe、machine 配置等。
        本文涉及的层：poky/meta（基础）、meta-freescale（i.MX 公共配置）、
        meta-imx-bsp/sdk/ml/v2x（NXP BSP/SDK）、meta-learn（我们要新增的
        增量层）、meta-swupdate/meta-swupdate-imx（OTA）。

    collection（集合名）
        layer 在 BBFILE_COLLECTIONS 中声明的唯一名字，例如：
            meta-imx-bsp -> fsl-bsp-release
            meta-freescale -> freescale-layer
            meta-swupdate -> swupdate
            meta-swupdate-imx -> meta-swupdate-ad
            meta-learn -> meta-learn
        注意 collection 名不等于目录名；LAYERDEPENDS 写的是 collection 名。

    machine（机器配置）
        conf/machine/<MACHINE>.conf，定义这块板子的 CPU tune、DTB、
        U-Boot/Rootfs 配置、镜像特性等。我们的是
        imx93-11x11-lpddr4x-evk-learn.conf。

    recipe（配方，*.bb）
        告诉 Yocto 怎么下载/编译/安装一个软件或配置。文件名前缀是 PN
        （package name），例如 board-info.bb 的 PN 是 board-info。

    bbappend（增量追加，*.bbappend）
        对官方已有 recipe 追加配置/任务，而不用改官方 .bb 文件。文件名
        必须匹配官方 recipe 名，例如 systemd_%.bbappend 匹配
        systemd_257.6.bb；写成 systemd-learn.bbappend 不会生效。

    image（镜像 recipe）
        把一堆包组合成可启动 rootfs 的 recipe，例如 core-image-learn.bb、
        core-image-burn-learn.bb。

    task（任务）
        recipe 中的步骤，如 do_fetch、do_unpack、do_patch、do_configure、
        do_compile、do_install、do_deploy。我们可以用 do_install:append()
        在原有安装步骤后追加操作。

    override（覆盖）
        根据 machine/distro 等条件设置变量，例如
        SWUPDATE:mx9-nxp-bsp = "..." 只在 mx9-nxp-bsp 时生效；
        FOO:remove = "bar" 从 FOO 列表移除 bar。

    PN / PV / PR
        recipe 名（PN，如 linux-imx）、版本（PV）、修订号（PR）。
        `IMAGE_INSTALL` 里写的是包名/recipe 名，必须和 PN 对应。

    FILESPATH / FILESEXTRAPATHS
        当 recipe 的 SRC_URI 写 file://xxx 时，BitBake 在若干目录里找
        这个文件。FILESEXTRAPATHS:prepend := "${THISDIR}/files:" 表示
        优先到本 recipe 的 files/ 目录找。layer 优先级高、FILESEXTRAPATHS
        在前，就会先找到我们的同名文件（同名覆盖机制）。

    BBPATH / BBFILES
        BBPATH 让 Yocto 找到 conf/、classes/、include；BBFILES 告诉
        Yocto 哪些 *.bb/*.bbappend 要扫描。

    BBFILE_PRIORITY
        layer 优先级；官方 BSP/SDK 是 8，meta-swupdate-imx 是 7。
        meta-learn 设为 20，保证我们的 bbappend 在官方 append 之后应用。

    bitbake -p
        只解析全部 recipe/layer，不编译；改完小文件后先跑它检查语法。
    bitbake -e <recipe>
        打印某 recipe 解析后的全部变量；用 grep 查看最终值。
    bitbake-layers show-layers / show-recipes / show-appends
        查当前挂了哪些层、有哪些 recipe、哪些 bbappend 生效。
    bitbake <image>
        真正构建镜像。

### 0.2 本文所有新文件的“官方模板来源”


我们不是凭空写文件，每个新文件都有明确参照对象：

    新文件                          参照的官方/现有文件
    ------------------------------  ---------------------------------------------
    meta-learn/conf/layer.conf     sources/poky/meta-skeleton/conf/layer.conf
                                    （结构模板）
                                    learn/sources/meta-imx/meta-imx-bsp/conf/layer.conf
                                    （NXP 写法示例：只看开头结构，不复制
                                      EULA/MIRROR 等 NXP 专用内容）
    imx93-evk-learn.inc            learn/sources/meta-freescale/conf/machine/include/
                                    imx93-evk.inc（分析对照 + 用 require 复用）
    imx93-11x11-lpddr4x-evk-learn.conf
                                    learn/sources/meta-freescale/conf/machine/
                                    imx93-11x11-lpddr4x-evk.conf
    linux-imx_6.12.bbappend        官方 meta-imx-bsp/recipes-kernel/linux/
                                    linux-imx_6.12.bb（查看要覆盖的变量）
    u-boot-imx_%.bbappend          官方 meta-imx-bsp/recipes-bsp/u-boot/
                                    u-boot-imx_2025.04.bb 和
                                    u-boot-imx-common_2025.04.inc
    u-boot-imx-tools_%.bbappend    同一目录的 u-boot-imx-tools_2025.04.bb
                                    （它也 require 同一个 common inc）
    libubootenv_%.bbappend         官方 meta-freescale/recipes-bsp/u-boot/
                                    libubootenv_%.bbappend（已有 append 也生效）
    官方各种 append                 对应官方 appends；我们只在 meta-learn
                                    新层新增同名 append，不改官方文件
    core-image-learn.bb            官方 meta-imx-sdk/recipes-fsl/images/
                                    imx-image-core.bb（require 复用 + 增量）
    core-image-terminal-learn.bb   poky core-image class（pure console，
                                    不继承 imx-image-core.bb）
    core-image-burn-learn.bb       poky 的 core-image class 和
                                    MYIR meta-myir-sdk/recipes-fsl/images/
                                    myir-image-burn.bb（参照其包集合）
    systemd-config.bb        poky systemd 的 drop-in 配置机制 /
                                    官方 systemd_%.bbappend（参考其改动点）
    psplash_git.bbappend           poky psplash_git.bb 的 SPLASH_IMAGES 机制；
                                    logo 使用用户自有素材，不复制 MYIR 素材
    optee-examples-learn_4.4.0.bb  meta-arm/recipes-security/optee/
                                    optee-examples_4.4.0.bb + optee-examples.inc
                                    + MYIR optee-examples_4.8.0.bb
    cst-signing-tools.bb     无官方对应；参照 MYIR 最终版 40 行 recipe
    其他私有 *-learn.bb            无官方对应；参照 MYIR 对应 recipe + 官方 class

补充说明：
    - 2.1 的 layer.conf、2.4 的 imx-setup-release-learn.sh、3.3 的
      imx93-11x11-lpddr4x-evk-learn.conf、4.5 的 mount.sh、4.9 的
      swupdate defconfig/learn-swupdate.cfg
      都是直接复制官方/meta-skeleton/poky/meta-swupdate-imx 模板后再做修改，
      正文分别给出改动表和最小 unified diff；
    - 没有官方模板、但能查到公开上游文档/源码的（如 4.3 libubootenv 直接
      使用上游 CMake 变量，4.6 自定义 logo 素材由用户提供、可选背景色 patch
      按上游 psplash-colors.h 生成），按上游文档写明参考来源；
    - 没有官方模板、只能参考 MYIR 参考文件的（如 4.9 公钥、
      6.6 csf 模板、6.4 烧录脚本、5.2 私有脚本等）会明确标注原因，并给出
      改动表/diff，不盲目整目录复制；
    - 纯新增的小配方/配置文件没有母本，保留完整的 heredoc 创建命令；
    - 5.2 中从 MYIR 复制的脚本/配置同时给出目标路径、cp 命令、改动表和
      最小 unified diff；内容不变的文件只要求复制并改名。

### 0.3 每个修改项的统一写法


    每个具体修改项都按同一套顺序读/做：

    1) 先看“官方怎么做”：知道官方原文件长什么样、哪些变量会被强赋值；
    2) 对照“MYIR 怎么做”：知道 MYIR 改了哪些行为、为什么改；
    3) 在 meta-learn 新增或修改自己的文件（不改官方文件）；
    4) 按“怎么验证”执行 bitbake -p、show-appends、bitbake -e、git diff，
       确认最终值和官方文件零修改；
    5) 在对应大章节末尾按“本章验证与提交总结”提交并进入下一章。

    记住一句话：官方文件是“参照物”，不是“草稿纸”；我们只在旁边新增
    自己的 learn 文件。Kernel/U-Boot 源码仓库则在确实要修改时才建本地
    -learn 分支，有实际提交后才 push，禁止推送空分支。
    全书总顺序见文首“全文结构速览”后的“全书执行顺序”，本节不重复。

### 0.4 同样的“不改官方文件”，落地时分三种情况


    情况                          举例                         做法
    ----------------------------  ---------------------------  --------------------------------
    A. 只改官方 recipe 的变量      kernel/u-boot 源码地址、    在 meta-learn 放“同名 bbappend”，
                                   busybox 脚本、swupdate 配置 用变量赋值 / :append 覆盖
    B. 要在官方 recipe 安装后再    busybox 的 /etc/udhcpc.d、  在 meta-learn 放同名 bbappend，
       改文件内容                   psplash 的 logo、SWUpdate   用 do_install:append 覆盖固定路径
                                   的 /etc/swupdate.cfg
    C. 官方根本没有对应 recipe     systemd drop-in、看门狗、    在 meta-learn 新增独立的
                                   NTP、私有工具                *-learn.bb 或 systemd-config.bb

    判断顺序：先看官方有没有这个 recipe：
        - 有，只改变量               -> 情况 A，同名 bbappend；
        - 有，要追加安装文件或改安装结果 -> 情况 B，同名 bbappend 的 do_install:append；
        - 没有对应 recipe 或者是纯新增配置 -> 情况 C，新建独立 recipe。

    同名 bbappend 的“同名”指和官方 recipe 的 PN 完全一致（如
    busybox_%.bbappend），不能加 -learn；新建的独立 recipe 才统一加 -learn。


## 一、总体方案和命名规则


### 1.1 三条硬规则


规则 1：官方原文件只读（提交历史零修改）

    learn/sources/meta-imx/meta-imx-bsp/...   原文件不改
    learn/sources/meta-imx/meta-imx-sdk/...   原文件不改
    learn/sources/meta-imx/meta-imx-ml/...    原文件不改
    learn/sources/meta-imx/meta-imx-v2x/...   原文件不改
    learn/sources/meta-freescale/...          原文件不改（只允许新增 machine 文件）

    说明：setup 脚本遵循 NXP 官方做法使用 hook_in_layer，它会在运行时按
    NXP 官方行为删除 sources/meta-freescale 中与 meta-imx 子层同名的
    machine/include/bbclass 文件（当前基线为 imx95-19x19-verdin.conf 与
    include/imx95-evk.inc）。这是官方脚本的预期行为，直接跟随，不修改脚本
    去屏蔽；但不要把这些工作区删除提交到 git。

    验收命令的核心结论应该是：

        git -C learn/sources/meta-imx diff --name-status <base>..HEAD
        git -C learn/sources/meta-freescale diff --name-status <base>..HEAD

    提交历史中官方原文件不应出现 M 或 D；只应出现新增（A）。新增内容包括：
        - learn/sources/meta-freescale 下 2 个 machine 文件；
        - learn/sources/meta-imx/meta-learn/ 整个新增目录；
        - learn/sources/meta-imx/tools/imx-setup-release-learn.sh 新增文件。

规则 2：所有增量都放在 meta-learn 层（machine 文件除外）

    meta-learn 放在 learn/sources/meta-imx/meta-learn，作为独立 layer：
        - 有独立 conf/layer.conf；
        - 独立 collection（meta-learn）；
        - priority 10（高于当前 BBLAYERS 中最高的官方层 priority 9）；
        - 内部按官方相同风格的 recipes-* 目录组织；
        - 可以在里面使用同名 bbappend 扩展官方 recipe，不会与官方层
          文件系统路径冲突，也不修改官方文件。

    meta-freescale 只新增两个 machine 文件（因为它们的参照母本在
    meta-freescale）。

规则 3：不复制 MYIR 的目录，只写必要增量

    不把 recipes-myir/ 整目录复制进 meta-learn；
    每个 MYIR 改动都问三个问题：
        1) 官方是否已有 recipe/配置可作为参照或 require 基础？
        2) 需要“修改/移除配置”还是“新增功能”？
        3) 最小新增文件是什么？
    能用官方 recipe + meta-learn 层同名 bbappend 实现的，不复制官方
    recipe；能用独立 *-learn.bb 配置 recipe 实现的，不建整份重复 recipe。

### 1.2 命名规则


1) MACHINE 和 machine 文件

    旧（MYIR）:
        MACHINE = myd-lmx9x-11x11
        conf/machine/myd-lmx9x-11x11.conf
        conf/machine/include/myir-lmx9x-evk.inc

    新（-learn）:
        MACHINE = imx93-11x11-lpddr4x-evk-learn
        conf/machine/imx93-11x11-lpddr4x-evk-learn.conf
        conf/machine/include/imx93-evk-learn.inc

    所有 ${MACHINE} 自动派生的路径/内容同步变化：
        - fw_env.config.${MACHINE}
        - tools/files/${MACHINE}/
        - burn_emmc_${MACHINE}.sh / _dual.sh
        - /etc/hwrevision 内容 <MACHINE> 1.0
        - 镜像/rootfs 部署文件名 ...-${MACHINE}.rootfs.ext4
        - SWUpdate .swu 的 hardware-compatibility
        - 所有脚本/文档里的旧 MACHINE 字符串。

2) Kernel DTB / defconfig / U-Boot defconfig 名称

    按官方 imx93-11x11-lpddr4x-evk 的命名结构派生加 -learn：
        官方 KERNEL_DEVICETREE_BASENAME = "imx93-11x11-evk"
        新   KERNEL_DEVICETREE_BASENAME = "imx93-11x11-evk-learn"
        新 DTB 基础文件：imx93-11x11-evk-learn.dtb，以及 -hdmi/-lvds/-rgb
        新 defconfig：imx93-11x11-evk-learn_defconfig
        官方 UBOOT_CONFIG_BASENAME = "imx93_11x11_evk"
        新   UBOOT_CONFIG_BASENAME = "imx93_11x11_evk_learn"
        新 U-Boot defconfig：imx93_11x11_evk_learn_1g_defconfig /
                             imx93_11x11_evk_learn_2g_defconfig

    重要：这些名字对应 MYIR Kernel/U-Boot 源码仓库中的实际文件。按本方案，
    源码侧也必须按 4.1/4.2 节同步改名（DTS、defconfig、U-Boot DTS/defconfig），
    使源码文件名和上述元数据变量完全对齐；不要用旧源码文件名继续混用。

3) 镜像

    core-image-learn.bb
    core-image-terminal-learn.bb
    core-image-burn-learn.bb
    IMAGE_BASENAME = "core-image-learn" / "core-image-terminal-learn" / "core-image-burn-learn"
    产物：
        core-image-learn-${MACHINE}.rootfs.ext4
        core-image-terminal-learn-${MACHINE}.rootfs.ext4
        core-image-burn-learn-${MACHINE}.rootfs.ext4
        core-image-learn-${MACHINE}.rootfs.tar.bz2（如启用）
    不再出现 myir-image-emmc / myir-image-burn。

4) 新 recipe / package / service / 配置文件

    私有 recipe 命名按下面的映射（部分沿用不带 -learn 的短名；
    lvgl-learn / fac-burn-learn / test-function-learn / tools-learn /
    optee-examples-learn 保留 -learn 后缀）：

        MYIR 名称                      新名称
        ------------------------------  ------------------------------------
        myir-image-emmc                 core-image-learn
        myir-image-burn                 core-image-burn-learn
        myir-fac-burn                   fac-burn-learn
        board-info                      board-info
        auto-wifi                       不采用（由 wifi-config-learn 替代，见 5.2.1）
        wifi-config-learn               新增：默认 WiFi 模板配置
        autorun-script                  autorun-script
        ppp-quectel                     不采用（无硬件验证，已删除，见 5.2.2）
        myir-test-function              test-function-learn
        myir-tools                      tools-learn
        myir-lvgl                       lvgl-learn
        uboot-env                       uboot-env
        cst-signing-tools               cst-signing-tools
        optee-examples 4.8.0 (MYIR)     optee-examples-learn (4.4.0)
        fac-burn-emmc.service           fac-burn-learn.service
        myir-swupdate.service           learn-swupdate.service
        myir-swupdate.sh                learn-swupdate.sh
        99-myir-swupdate.conf           99-learn-swupdate.conf
        board_part_info.conf            保持原名（无 myir 前缀）
        swupdate cfg/pem/defconfig      见第 4.9 节

    固定契约文件名例外（不要随意改，否则要和 SWUpdate/官方接口同步改）：
        /etc/hwrevision
        /etc/sw-versions
        /etc/swupdate.cfg
        /etc/swu_public.pem
        /etc/fw_env.config
        /etc/udhcpc.d/50default
        /etc/systemd/system.conf.d/...
        /etc/systemd/timesyncd.conf.d/...
        内核/U-Boot 官方约定的文件路径（映射见 3.4 节，实际操作见 4.1/4.2）
        这些是 SWUpdate/systemd/udev 等工具固定读取的接口名；其内部
        配置内容可以是 learn 的内容，但路径保持官方契约。

    运行时自定义文件名（MYIR 自己起名的文件/命令）一律按以下规则改名，
    不使用“也可以保留原名”的写法；注意 MYIR auto-wifi 方案不采用，
    不再复制或安装 ifup_wifi_ap / ifup_wifi_sta、hostapd/udhcpd 配置
    （见 5.2.1）；ppp-quectel 因无硬件验证不采用（见 5.2.2），其余规则如下：
        myir_audio_play        -> learn_audio_play
        myir_camera_capture    -> learn_camera_capture
        myir_camera_preview    -> learn_camera_preview
        myir_lvgl              -> learn_lvgl
        uart_test / watchdog_test -> 保持原名（无 myir 前缀，运行时也用原名）
    改名必须同步 recipe 的 install 路径、脚本内部引用和 service 的
    ExecStart；完整运行时对照见 5.2.11。不要再使用 myir_/myir- 前缀的新文件名。

    注意：上面是安装到 rootfs 的运行时文件名规则。recipe 的 files/ 目录
    保存构建输入文件，文件名不需要额外加 -learn，沿用 MYIR 原文件名即可；
    只有 MYIR 原名自带 myir_/myir- 前缀时才在复制到 files/ 时改为
    learn_/learn-（例如 myir_audio_play -> learn_audio_play）；
    安装时再按上面的规则改目标名。

5) bbappend 文件名例外（必须理解）

    bbappend 必须匹配官方 recipe 名，不能写成 xxx-learn.bbappend：

        正确：meta-learn/recipes-core/systemd/...
        错：  systemd-learn.bbappend（不会作用于 systemd_257.6.bb）
        错：  psplash-learn.bbappend（不会作用于 psplash_git.bb）

    我们在 meta-learn 层里放官方 recipe 名的同名 .bbappend（如
    systemd_%.bbappend / psplash_git.bbappend / imx-boot_1.0.bbappend），
    因为它是不同 layer 中的新增文件，所以不会覆盖/修改官方文件；
    BitBake 会把官方 recipe 和 meta-learn 的 append 叠加起来。

### 1.3 最终目录布局


这一节给出全部新增文件的准确路径；后面各章出现的路径都以本节为准。
下面前缀 “meta-learn/” = learn/sources/meta-imx/meta-learn/。

1) learn/sources/meta-freescale（walnascar-learn 分支）只新增 2 个文件：

    conf/machine/imx93-11x11-lpddr4x-evk-learn.conf
    conf/machine/include/imx93-evk-learn.inc

2) learn/sources/meta-imx（walnascar-6.12.49-2.2.0-learn 分支）新增：

    tools/imx-setup-release-learn.sh

    meta-learn/
        COPYING.MIT
        README.md
        conf/layer.conf

        recipes-core/
            systemd/
                systemd-config.bb
                files/
                    10-learn-watchdog.conf
                    10-learn-ntp.conf
            udev/
                udev-extraconf_%.bbappend
                udev-extraconf/
                    mount.sh
            psplash/
                psplash_git.bbappend
                files/
                    learn_logo.png
                    # 可选：自定义背景色时新增
                    # 0001-learn-set-psplash-background-black.patch
            # packagegroups/packagegroup-core-tools-testapps.bbappend
            # 不采用，已删除，恢复 NXP 官方
            board-info/
                board-info.bb
                files/
                    board_part_info.conf
                    learn-swupdate.service
                    learn-swupdate.sh
                    sw-versions
                    licenses/GPL-2
            autorun-script/
                autorun-script.bb
                files/
                    autorun.service
                    autorun.sh
                    licenses/GPL-2

        recipes-bsp/
            libubootenv/
                libubootenv_%.bbappend
            uboot-env/
                uboot-env.bb
                files/
                    fw_env.config.imx93-11x11-lpddr4x-evk-learn
            u-boot/
                u-boot-imx_%.bbappend
                u-boot-imx-tools_%.bbappend
                files/
                    ahab.cfg
            imx-mkimage/                        （可选，默认跳过）
                imx-boot_1.0.bbappend
                files/
                    csf_boot_image.txt
                    csf_uboot_atf.txt
                    csf_linux_img.txt
                    csf_linux_hdmi_img.txt
                    csf_linux_lvds_img.txt
                    csf_linux_rgb_img.txt
            cst-signing-tools/                  （可选，默认跳过）
                cst-signing-tools.bb
                files/
                    learn-crts-key.tar.gz
                    Release_Notes.txt
                    Software_Content_Register_CST.txt
                    csf_boot_image.txt
                    csf_uboot_atf.txt
                    csf_linux_img.txt
                    csf_linux_hdmi_img.txt
                    csf_linux_lvds_img.txt
                    csf_linux_rgb_img.txt
                    licenses/GPL-2
            fac-burn/
                fac-burn-learn.bb
                files/
                    fac-burn-learn.service
                    home/root/burn_emmc_imx93-11x11-lpddr4x-evk-learn.sh
                    home/root/burn_emmc_imx93-11x11-lpddr4x-evk-learn_dual.sh
                    licenses/GPL-2

        recipes-kernel/
            linux/
                linux-imx_6.12.bbappend
                files/
                    （只有将来需要 kernel source patch 时才建此目录）

        recipes-connectivity/
            # auto-wifi 不采用，由 wifi-config-learn 替代（见 5.2.1）
            wifi-config/
                wifi-config-learn.bb
                files/
                    25-wlan0.network
                    wpa_supplicant-wlan0.conf
                    learn-wifi-regdom.service
            # ppp-quectel 不采用（无硬件验证，已删除，见 5.2.2）

        recipes-devtools/
            test-function/
                test-function-learn_1.0.bb
                files/
                    Makefile
                    uart_test.c
                    watchdog.c

        recipes-graphics/
            lvgl-learn/
                lvgl-learn_1.0.bb

        recipes-support/
            tools/
                tools-learn.bb
                files/
                    imx93-11x11-lpddr4x-evk-learn/
                        etc/learn_test/learn_audio_play
                        etc/learn_test/learn_camera_capture
                        etc/learn_test/learn_camera_preview
                        usr/share/learn/Music/song.mp3
                        usr/share/learn/Music/song.wav
                        licenses/GPL-2
            swupdate/
                swupdate_%.bbappend
                swupdate/
                    defconfig
                    learn-swupdate.cfg
                    learn-swu_public.pem

        recipes-security/
            optee/
                optee-examples-learn_4.4.0.bb

        recipes-fsl/
            images/
                core-image-learn.bb
                core-image-terminal-learn.bb
                core-image-burn-learn.bb

说明：
    - 除 optee-examples-learn_4.4.0.bb 和三个 image recipe 外，其他私有
      recipe 沿用 MYIR 的无版本文件名（如 board-info.bb），
      不需要自己加 _1.0；本文给出的文件名就是最终文件名。
    - 所有 recipes-*/配方目录/ 下都使用 files/ 子目录存放源文件；
      FILESEXTRAPATHS:prepend := "${THISDIR}/files:" 与这个结构配套。
    - 只有 tools-learn 因为文件按 ${MACHINE} 选择，保留
      files/${MACHINE}/ 这一层目录。

### 1.4 验收口径


文档完成后，以下条件应同时成立：

    1) 官方 meta-imx 子层（meta-imx-bsp/sdk/ml/v2x）没有任何 M/D；
    2) 官方 meta-freescale 提交历史没有任何 M/D，只有 2 个新增 A
       （运行 setup 脚本后工作区被 NXP hook_in_layer 删除的 2 个同名文件
        属官方预期行为，不提交）；
    3) meta-imx 的新增集中在 meta-learn/ 和 tools/imx-setup-release-learn.sh；
    4) 没有 myir-image-emmc / myir-image-burn / myd-lmx9x-11x11 这些旧名字
       残留在新的 machine/recipe/image 引用中（A 文档中的历史分析除外）；
    5) core-image-learn 和 core-image-burn-learn 可以成功构建；
    6) bitbake -e 中官方 recipe 的变量被 meta-learn 层正确扩展；
    7) 功能上等价于 MYIR 的有效修改（看门狗、NTP、触摸屏、udev 过滤、
       systemd-networkd 路由优先级、libubootenv、SWUpdate、安全启动（默认关）、
       烧录、私有工具）；psplash 仅保留可选的自定义 logo 教程，
       不复制 MYIR 品牌素材。


## 二、工作区准备（hub 前期 → learn 唯一工作区）与 meta-learn 接入


### 2.0 从 hub 前期准备迁移到 learn 唯一工作区


这一节是整个流程的入口。顺序固定为：

    A. hub/meta-imx、hub/meta-freescale：创建/确认 -learn 分支并推送到 fork
    B. hub/imx-manifest：修改 _learn.xml 指向 fork 和 -learn 分支并推送
    C. ~/project/learn：repo init + repo sync 拉取所有层
    D. ~/project/learn：创建 meta-learn 等文件、初始化 bitbake 环境
    E. 以后只在 learn/sources/meta-imx、learn/sources/meta-freescale 修改、
       提交并推送；hub 不再参与后续开发

#### 2.0.1 在 hub 创建/确认并推送 -learn 分支


检查两个 hub 仓库的 origin 必须是你的 fork（不是官方上游）：

    git -C ~/project/hub/meta-imx remote -v
    # 期望：origin  https://github.com/fourworld/meta-imx.git (fetch/push)
    git -C ~/project/hub/meta-freescale remote -v
    # 期望：origin  https://github.com/fourworld/meta-freescale.git

如果 origin 不是你的 fork，先改成你自己的可写仓库（不要向
nxp-imx/meta-imx 或 Freescale/meta-freescale 推送）。

meta-imx（分支已存在时只切换并推送）：

    cd ~/project/hub/meta-imx
    git switch walnascar-6.12.49-2.2.0-learn
    git status --short          # 期望无未提交修改
    git push -u origin walnascar-6.12.49-2.2.0-learn

如果本地还没有该分支，从官方基线 tag 创建：

    cd ~/project/hub/meta-imx
    git switch -c walnascar-6.12.49-2.2.0-learn rel_imx_6.12.49_2.2.0
    git push -u origin walnascar-6.12.49-2.2.0-learn

（官方基线 tag rel_imx_6.12.49_2.2.0 对应提交
1cfbbb8f9ce1d6071775ea6083b79d98597c8206）

meta-freescale（分支已存在时）：

    cd ~/project/hub/meta-freescale
    git switch walnascar-learn
    git status --short
    git push -u origin walnascar-learn

如果本地还没有该分支：

    cd ~/project/hub/meta-freescale
    git switch -c walnascar-learn 3d2781ad200846183ee3f3391f49512d0ef1b529
    git push -u origin walnascar-learn

说明：
    - 这一步推送的是官方基线内容（尚未包含 meta-learn 等新增文件），
      主要是先把分支建立到远端，后面 manifest 才能按分支名同步；
    - 后续要加入的 cst 私钥材料绝不能推送到公开 fork；
    - 这里完成后，hub 仓库后续不再修改。

#### 2.0.2 修改 imx-6.12.49-2.2.0_learn.xml 并推送 manifest 仓库


要改的文件：

    ~/project/hub/imx-manifest/imx-6.12.49-2.2.0_learn.xml

这个 manifest 里其他 project（poky、meta-openembedded、meta-arm、
meta-swupdate 等）保持官方 remote 和官方 revision 不动；把
meta-imx、meta-freescale 两个 project 改成指向你的 fork 与 -learn 分支，
并把 meta-imx project 里的两条 linkfile 注释掉（见下面说明）。

把原来的：

    <project name="meta-freescale" remote="community" path="sources/meta-freescale" revision="3d2781ad200846183ee3f3391f49512d0ef1b529" upstream="walnascar" />
    ...
    <project name="meta-imx" remote="imx" path="sources/meta-imx" revision="refs/tags/rel_imx_6.12.49_2.2.0" upstream="walnascar-6.12.49-2.2.0">
       <linkfile src="tools/imx-setup-release.sh" dest="imx-setup-release.sh" />
       <linkfile src="README.md" dest="README.md" />
    </project>

改成：

    <project name="meta-freescale" remote="fourworld_dev" path="sources/meta-freescale" revision="walnascar-learn" upstream="walnascar-learn" />
    ...
    <project name="meta-imx" remote="fourworld_dev" path="sources/meta-imx" revision="walnascar-6.12.49-2.2.0-learn" upstream="walnascar-6.12.49-2.2.0-learn">
       <!-- 注释掉官方根目录入口，避免误执行官方 imx-setup-release.sh
       <linkfile src="tools/imx-setup-release.sh" dest="imx-setup-release.sh" />
       <linkfile src="README.md" dest="README.md" />
       -->
    </project>

说明：
    1) remote 用已有的 fourworld_dev：
           <remote name="fourworld_dev" fetch="https://github.com/fourworld"/>
       搭配 project name="meta-imx" 得到的地址就是
       https://github.com/fourworld/meta-imx.git；
       name="meta-freescale" 同理是
       https://github.com/fourworld/meta-freescale.git。
       如果你的 fork 用户名/地址不同，改 fourworld_dev 的 fetch 或项目
       name/remote，保证 repo 能访问到你的仓库。
    2) revision 写分支名表示“自适应最新提交”：
       - 每次 repo sync 会拉取该分支最新提交；
       - 前提是分支已经 push 到远端（2.0.1 已完成），且后续修改也要
         及时 commit + push 到同一个分支；
       - 如果某个项目的 revision 写具体 commit SHA，它就不会随分支新版
         自动更新，需要你手动改 manifest 才行。
    3) upstream 写同名分支，保持说明一致；它不影响 sync 从哪里拉，
       真正决定拉取地址的是 remote + name，决定版本的是 revision。
    4) meta-imx project 里的两条 linkfile 直接注释掉（或删除）：
       - 根目录 imx-setup-release.sh 会指向官方脚本，不含 meta-learn hook，
         误执行会使用官方默认 MACHINE/build 且缺少 meta-learn 层；
       - 根目录 README.md 指向官方 meta-imx 的 README，容易与
         meta-learn/README.md 混淆；
       - 标准构建入口固定写
             source sources/meta-imx/tools/imx-setup-release-learn.sh -b build-learn
       - 注意不要注释 fsl-community-bsp-base project 的 setup-environment
         linkfile：imx-setup-release-learn.sh 内部仍会调用 ./setup-environment。
    5) 发布/复现固定版本时：开发验证完成后执行
           cd ~/project/learn
           repo manifest -r -o ~/project/hub/imx-manifest/imx-6.12.49-2.2.0_learn_pinned.xml
       得到所有 project 固定 SHA 的 manifest，再决定是否提交/替换正式
       manifest 使用固定 SHA。开发期继续用分支名即可。

提交并推送 manifest 仓库（必须做，否则 learn 里 repo 拉不到新 manifest）：

    cd ~/project/hub/imx-manifest
    git switch imx-linux-walnascar
    git status --short
    git add imx-6.12.49-2.2.0_learn.xml
    git commit -m "learn: point meta-imx/meta-freescale to learn branches and drop root linkfiles"
    git push origin imx-linux-walnascar

注意：
    - learn/.repo/manifests 是从 manifest 远端仓库克隆的，不是实时读取
      hub/imx-manifest 工作区；所以必须 push 后，在 learn 重新 repo init/sync；
    - 不要手工修改 learn/.repo/manifests/imx-6.12.49-2.2.0_learn.xml，
      否则下次 repo 操作会被覆盖；
    - 当前状态检查：hub/imx-manifest 的 imx-linux-walnascar 可能领先 origin
      若干提交（包含本文档更新），先 push 出去，learn 才能看到最新 manifest；
      如果 manifest 修改和本文档修改都在工作区，按文件分开 commit，确保
      manifest 改动已 push。

#### 2.0.3 在 learn 下初始化并同步 repo


    cd ~/project/learn
    repo init -u git@github.com:fourworld/imx-manifest.git \
        -b imx-linux-walnascar \
        -m imx-6.12.49-2.2.0_learn.xml
    repo sync -j4

如果 learn 之前已经初始化过（当前已有 .repo），上面的 repo init 会更新
manifest 指向和分支，然后 repo sync 拉取所有 project。

同步完成后检查：

    ls -d ~/project/learn/sources/meta-imx \
          ~/project/learn/sources/meta-freescale
    git -C ~/project/learn/sources/meta-imx log --oneline -1
    git -C ~/project/learn/sources/meta-freescale log --oneline -1
    git -C ~/project/learn/sources/meta-imx branch --show-current
    git -C ~/project/learn/sources/meta-freescale branch --show-current

期望：
    - 两个目录存在；
    - meta-imx 的 HEAD 是 fork 分支 walnascar-6.12.49-2.2.0-learn 最新提交；
    - meta-freescale 的 HEAD 是 fork 分支 walnascar-learn 最新提交。

如果 branch --show-current 输出为空（repo 可能把项目留在 detached HEAD），
先不要创建或提交文件，按 2.0.4 开头的命令切回 -learn 分支。

2.0.2 已注释 meta-imx 的两条 linkfile；如果旧工作区里软链仍残留，
repo sync 后清理一次：

    cd ~/project/learn
    ls -l imx-setup-release.sh README.md 2>/dev/null
    rm -f imx-setup-release.sh README.md
    ls -l setup-environment
    # setup-environment 必须保留；imx-setup-release-learn.sh 会调用它

#### 2.0.4 切换 -learn 分支、创建 meta-learn 文件并初始化 BitBake 环境

repo sync 后先确认两个仓库在各自的 -learn 分支上，避免在 detached HEAD
下创建或提交文件：

    git -C ~/project/learn/sources/meta-imx branch --show-current
    git -C ~/project/learn/sources/meta-freescale branch --show-current
    # 期望分别输出：
    #   walnascar-6.12.49-2.2.0-learn
    #   walnascar-learn

如果任一输出为空，切回已有本地分支：

    git -C ~/project/learn/sources/meta-imx \
        switch walnascar-6.12.49-2.2.0-learn
    git -C ~/project/learn/sources/meta-freescale \
        switch walnascar-learn

如果本地分支还不存在（首次 clone 时常见），跟踪远端分支创建
（本 manifest 的 remote 名称是 fourworld_dev，不是 origin）：

    git -C ~/project/learn/sources/meta-imx \
        switch -c walnascar-6.12.49-2.2.0-learn \
        --track fourworld_dev/walnascar-6.12.49-2.2.0-learn
    git -C ~/project/learn/sources/meta-freescale \
        switch -c walnascar-learn \
        --track fourworld_dev/walnascar-learn

切回分支后再次确认：

    git -C ~/project/learn/sources/meta-imx branch --show-current
    git -C ~/project/learn/sources/meta-freescale branch --show-current

然后在各自 -learn 分支上创建文件。repo sync 完成后，
learn/sources/meta-imx 里还没有 meta-learn 目录和 setup 脚本，不能立刻
初始化；先按 2.1~2.4 创建下面文件：

    ~/project/learn/sources/meta-imx/meta-learn/conf/layer.conf
    ~/project/learn/sources/meta-imx/meta-learn/COPYING.MIT
    ~/project/learn/sources/meta-imx/meta-learn/README.md
    ~/project/learn/sources/meta-imx/tools/imx-setup-release-learn.sh

创建好以后，在 ~/project/learn 下执行：

    cd ~/project/learn
    EULA=1 DISTRO=fsl-imx-xwayland \
    MACHINE=imx93-11x11-lpddr4x-evk-learn \
    source sources/meta-imx/tools/imx-setup-release-learn.sh -b build-learn

这个脚本的改动表和最小 unified diff 见 2.4；它会在 ~/project/learn/build-learn
生成 bblayers.conf/local.conf，BBLAYERS 全部使用 learn/sources 下的层。

注意：
    - 2.0.2 已注释 meta-imx 的两条 linkfile，learn 根目录不应再有
      imx-setup-release.sh / README.md 指向官方文件的软链；若仍存在，
      按 2.0.3 的清理命令删除；
    - setup-environment 软链必须保留（脚本内部会调用 ./setup-environment）；
    - 标准入口固定写 source sources/meta-imx/tools/imx-setup-release-learn.sh，
      不要运行根目录的官方 imx-setup-release.sh。

#### 2.0.5 后续开发、提交、同步仓库的唯一流程


从这里开始，唯一允许修改的层目录是：

    ~/project/learn/sources/meta-imx
    ~/project/learn/sources/meta-freescale

示例：

    # 在 learn 中创建 meta-learn 等新增文件后：
    git -C ~/project/learn/sources/meta-imx status --short
    git -C ~/project/learn/sources/meta-imx add meta-learn \
        tools/imx-setup-release-learn.sh
    git -C ~/project/learn/sources/meta-imx \
        commit -m "learn: add meta-learn layer and setup-learn script"
    git -C ~/project/learn/sources/meta-imx \
        push -u fourworld_dev walnascar-6.12.49-2.2.0-learn

    git -C ~/project/learn/sources/meta-freescale status --short
    git -C ~/project/learn/sources/meta-freescale add conf/machine
    git -C ~/project/learn/sources/meta-freescale \
        commit -m "learn: add imx93-11x11-lpddr4x-evk-learn machine"
    git -C ~/project/learn/sources/meta-freescale \
        push -u fourworld_dev walnascar-learn

    # 推送后验证 repo 同步拿到最新提交：
    cd ~/project/learn
    repo sync -j4
    git -C sources/meta-imx log --oneline -1

关键规则：
    1) 不要再修改 ~/project/hub/meta-imx 和
       ~/project/hub/meta-freescale；它们只是前期建分支用。
    2) 修改必须在 learn/sources 的两个仓库里 commit + push；只 commit
       不 push，其他 repo sync 和后续 clone 看不到；只改不 commit，
       repo sync 可能覆盖/冲突。
    3) manifest 使用分支名时，已 push 的最新提交就是“最新版本”；如果
       以后把 revision 改成固定 SHA，就需要更新 manifest 并 push。
    4) 旧工作区 ~/project/imx 只作为 MYIR 源码参考（复制文件用）
       和旧版本可对照，不再作为构建工作区。

    本节流程：hub 建/推 meta-imx、meta-freescale 的 -learn 分支 → 改/推 manifest → repo init/sync 到 learn → 切回 -learn 分支。


### 2.1 meta-learn/conf/layer.conf


#### 2.1.1 以哪个现存官方文件为模板


最直接的模板是 poky 自带的骨架 layer：

    ~/project/learn/sources/poky/meta-skeleton/conf/layer.conf

它是最小、最干净的 layer.conf 示例：

    # We have a conf and classes directory, add to BBPATH
    BBPATH .= ":${LAYERDIR}"

    # We have recipes-* directories, add to BBFILES
    BBFILES += "${LAYERDIR}/recipes-*/*/*.bb ${LAYERDIR}/recipes-*/*/*.bbappend"

    BBFILE_COLLECTIONS += "skeleton"
    BBFILE_PATTERN_skeleton = "^${LAYERDIR}/"
    BBFILE_PRIORITY_skeleton = "1"

    LAYERVERSION_skeleton = "1"
    LAYERDEPENDS_skeleton = "core"
    LAYERSERIES_COMPAT_skeleton = "walnascar"

NXP 官方的 meta-imx 层也是同样结构，只是变量名/值不同。例如
~/project/learn/sources/meta-imx/meta-imx-bsp/conf/layer.conf 的前几行：

    BBPATH .= ":${LAYERDIR}"
    BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
                ${LAYERDIR}/recipes-*/*/*.bbappend"
    BBFILE_COLLECTIONS += "fsl-bsp-release"
    BBFILE_PATTERN_fsl-bsp-release := "^${LAYERDIR}/"
    BBFILE_PRIORITY_fsl-bsp-release = "8"
    LAYERSERIES_COMPAT_fsl-bsp-release = "mickledore nanbield scarthgap styhead walnascar"
    LAYERDEPENDS_fsl-bsp-release = "freescale-layer"
    ...（后面是 NXP 专用的 EULA/MIRROR/变量，meta-learn 不需要复制）

~/project/learn/sources/meta-imx/meta-imx-sdk/conf/layer.conf 也是同样开头，
后面多了 BBFILES_DYNAMIC/BBMASK 等 SDK 专用内容；
~/project/learn/sources/meta-freescale/conf/layer.conf 同理。

因此：

    meta-learn/conf/layer.conf = 复制 meta-skeleton 的结构，
                                把名字改成 meta-learn，
                                保留 LAYERVERSION_meta-learn = "1"，
                                使用下面给出的 LAYERDEPENDS/LAYERSERIES_COMPAT，
                                再追加一行本层的 BBMASK:append（屏蔽
                                meta-freescale 旧版 linux-imx_6.12.bb），
                                不复制 NXP 的 EULA、MIRROR、BBFILES_DYNAMIC、
                                原有 BBMASK 列表、机器变量等。

#### 2.1.2 基于 meta-skeleton 复制后修改


目标路径：

    ~/project/learn/sources/meta-imx/meta-learn/conf/layer.conf

`meta-learn/conf` 目录还不存在，先创建目录，再复制模板：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/conf
    cp -p sources/poky/meta-skeleton/conf/layer.conf \
       sources/meta-imx/meta-learn/conf/layer.conf

相对模板需要改的 7 处（前 6 处行号按当前 17 行的
sources/poky/meta-skeleton/conf/layer.conf；第 7 处在第 17 行后新增；
模板自带的注释、空行和第 5 行 BBFILES 保持不动）：

    行号  操作         模板原文 -> 修改后内容
    ----- ------------ --------------------------------------------------------
    7     修改变量值   BBFILE_COLLECTIONS += "skeleton"
                        -> BBFILE_COLLECTIONS += "meta-learn"
    8     修改变量名   BBFILE_PATTERN_skeleton = "^${LAYERDIR}/"
                        -> BBFILE_PATTERN_meta-learn = "^${LAYERDIR}/"
    9     修改名和值   BBFILE_PRIORITY_skeleton = "1"
                        -> BBFILE_PRIORITY_meta-learn = "10"
    13    修改变量名   LAYERVERSION_skeleton = "1"
                        -> LAYERVERSION_meta-learn = "1"
    15    修改名和值   LAYERDEPENDS_skeleton = "core"
                        -> LAYERDEPENDS_meta-learn = "core freescale-layer fsl-bsp-release fsl-sdk-release meta-arm"
    17    修改变量名   LAYERSERIES_COMPAT_skeleton = "walnascar"
                        -> LAYERSERIES_COMPAT_meta-learn = "walnascar"
    17 行后 新增      屏蔽 meta-freescale 旧版 linux-imx_6.12.bb 和
                        linux-imx-headers_6.12.bb：
                        BBMASK:append = " meta-freescale/recipes-kernel/linux/linux-imx_6.12.bb meta-freescale/recipes-kernel/linux/linux-imx-headers_6.12.bb"

最小 unified diff（只列变化，不放 patch 命令）：

    --- sources/poky/meta-skeleton/conf/layer.conf
    +++ sources/meta-imx/meta-learn/conf/layer.conf
    @@ -4,14 +4,20 @@
     # We have recipes-* directories, add to BBFILES
     BBFILES += "${LAYERDIR}/recipes-*/*/*.bb ${LAYERDIR}/recipes-*/*/*.bbappend"

    -BBFILE_COLLECTIONS += "skeleton"
    -BBFILE_PATTERN_skeleton = "^${LAYERDIR}/"
    -BBFILE_PRIORITY_skeleton = "1"
    +BBFILE_COLLECTIONS += "meta-learn"
    +BBFILE_PATTERN_meta-learn = "^${LAYERDIR}/"
    +BBFILE_PRIORITY_meta-learn = "10"

     # This should only be incremented on significant changes that will
     # cause compatibility issues with other layers
    -LAYERVERSION_skeleton = "1"
    +LAYERVERSION_meta-learn = "1"

    -LAYERDEPENDS_skeleton = "core"
    +LAYERDEPENDS_meta-learn = "core freescale-layer fsl-bsp-release fsl-sdk-release meta-arm"

    +LAYERSERIES_COMPAT_meta-learn = "walnascar"
    +
    +# meta-freescale 也有旧版 linux-imx_6.12.bb 和 linux-imx-headers_6.12.bb，
    +# 与 meta-imx-bsp 的同名 recipe 并存；屏蔽旧 recipe，确保 learn append 只作用于
    +# meta-imx-bsp 的 recipe，避免旧 recipe 收到 lf-6.12.y-learn 分支后解析失败。
    +BBMASK:append = " meta-freescale/recipes-kernel/linux/linux-imx_6.12.bb meta-freescale/recipes-kernel/linux/linux-imx-headers_6.12.bb"

    -LAYERSERIES_COMPAT_skeleton = "walnascar"

这份文件就足够了。逐行解释：

    BBPATH .= ":${LAYERDIR}"
        把 meta-learn 根目录加入 BBPATH；Yocto 才能在该层里找
        conf/、classes/、include 等。

    BBFILES += ...
        注册本层的 recipe/bbappend 文件：任何
        recipes-xxx/yyy/*.bb 和 *.bbappend 都会被扫描。

    BBFILE_COLLECTIONS += "meta-learn"
        layer 的唯一 collection 名。不能和官方层的 collection 重名。

    BBFILE_PATTERN_meta-learn = "^${LAYERDIR}/"
        告诉 BitBake 哪些路径属于 meta-learn collection。
        写法说明：新版 poky 的 bitbake-layers create-layer 模板以及
        meta-skeleton、meta-arm 等官方层都用 `=`；NXP 的 meta-imx-bsp/sdk
        使用 `:=`。两者在这里等价：`${LAYERDIR}` 在解析 layer.conf 时已经
        确定，后面不会改变；`=` 会延迟到使用时展开，`:=` 立即展开。
        按新版本模板趋势统一写 `=`。

    BBFILE_PRIORITY_meta-learn = "10"
        层优先级（数字越大越晚解析，bbappend 越靠后应用）。
        当前 BBLAYERS 中官方层优先级为：
            poky/meta、meta-openembedded、meta-freescale、meta-arm 等 5
            meta-swupdate 6
            meta-swupdate-imx 7
            meta-imx-bsp / meta-imx-sdk 8
            meta-imx-ml / meta-imx-v2x 9
        因此 10 已经高于当前所有官方层（包括 priority 9 的 ml/v2x），
        足以保证我们的 append 在官方 append 之后应用；不需要写 20。
        bitbake-layers create-layer 默认生成 priority 6，这里手动改成 10。
        （实际生效顺序用 bitbake-layers show-appends / bitbake -e 验证。）

    LAYERVERSION_meta-learn = "1"
        本层自身的版本号（不是优先级）。它只在本层被别的层通过
        LAYERDEPENDS_meta-learn = "meta-learn (>= 1)" 这类带版本约束的写法
        依赖时才会被 BitBake 用来做版本比较；当前没有其他层依赖 meta-learn，
        所以删掉它也能工作，但保留模板里的 "1" 更规范，将来别人依赖本层时
        可以直接写版本约束。不要把 BBFILE_PRIORITY 的 10 写到这里；两者含义
        不同。只有对本层做不兼容的元数据/接口改动时才递增它（如 1 -> 2）。

    LAYERSERIES_COMPAT_meta-learn = "walnascar"
        声明兼容 walnascar。

    BBMASK:append = " meta-freescale/recipes-kernel/linux/linux-imx_6.12.bb meta-freescale/recipes-kernel/linux/linux-imx-headers_6.12.bb"
        屏蔽 meta-freescale 里旧版 linux-imx_6.12.bb 和
        linux-imx-headers_6.12.bb。
        meta-freescale 旧 recipe 的 SRC_URI 写死
        git://github.com/nxp-imx/linux-imx;protocol=https;branch=${SRCBRANCH}，
        不使用 LINUX_IMX_SRC；meta-imx-bsp 同名 recipe 才使用 LINUX_IMX_SRC。
        如果不屏蔽旧 recipe，4.1.3 的 linux-imx_6.12.bbappend /
        linux-imx-headers_6.12.bbappend 会同时作用于两个同名 recipe，把
        SRCBRANCH 都改成 lf-6.12.y-learn，解析旧 recipe 时就会报：
            FetchError: Unable to resolve 'lf-6.12.y-learn' in upstream git
            repository in git ls-remote output for github.com/nxp-imx/linux-imx
        注意必须写 BBMASK:append 而不是 BBMASK +=：后面加载的
        meta-swupdate-imx/conf/layer.conf 用了强赋值 BBMASK = ...，会覆盖
        普通 +=；:append 在最终展开时追加，不会被覆盖。

    LAYERDEPENDS_meta-learn = ...
        声明 meta-learn 解析时依赖哪些 collection（注意：写 collection
        名，不是目录名）：
            core            = learn/sources/poky/meta
            freescale-layer = learn/sources/meta-freescale
            fsl-bsp-release = learn/sources/meta-imx/meta-imx-bsp
            fsl-sdk-release = learn/sources/meta-imx/meta-imx-sdk
            meta-arm        = learn/sources/meta-arm/meta-arm
                            （optee-examples-learn_4.4.0.bb require 了 meta-arm
                              的 optee-examples.inc）

#### 2.1.3 SWUpdate 层的 collection 和 LAYERDEPENDS 到底怎么写


先把各层 collection 名字列清楚（collection 是 BBFILE_COLLECTIONS 里
写的名字，不是目录名）：

    learn 工作区目录                                   BBFILE_COLLECTIONS 名
    ------------------------------------------------  -------------------------
    learn/sources/meta-imx/meta-imx-bsp               fsl-bsp-release
    learn/sources/meta-imx/meta-imx-sdk               fsl-sdk-release
    learn/sources/meta-freescale                      freescale-layer
    learn/sources/meta-swupdate                       swupdate
    learn/sources/meta-swupdate-imx                   meta-swupdate-ad
    learn/sources/meta-arm/meta-arm                   meta-arm
    learn/sources/meta-imx/meta-learn                 meta-learn

官方和 MYIR 分别怎么处理 SWUpdate 的依赖关系：

    1) NXP 官方 meta-imx 的 layer.conf：
         meta-imx-bsp 的 LAYERDEPENDS = "freescale-layer"
         meta-imx-sdk 的 LAYERDEPENDS = "freescale-distro fsl-bsp-release perl-layer"
       两个 layer.conf 都没有把 swupdate/meta-swupdate-ad 写进
       LAYERDEPENDS。因为 SWUpdate 是两个独立的外部 layer，不是
       meta-imx 自身解析所必需的。

    2) NXP 官方 setup 脚本（以及 MYIR 改写后的 myir-setup-release.sh）：
       在 BBLAYERS 末尾按目录是否存在来追加：
           if [ -d ../sources/meta-swupdate-imx ]; then ... fi
           if [ -d ../sources/meta-swupdate ]; then ... fi
       MYIR 的 8c22911f8a 提交就是给 setup 脚本加了这 8 行；
       MYIR 自己的 meta-myir-bsp/conf/layer.conf 和 meta-myir-sdk/conf/layer.conf
       里的 LAYERDEPENDS 和官方一样，没有写 swupdate/meta-swupdate-ad。
       MYIR 只在 myir-image-emmc 中用：
           SWUPDATE ?= ""
           SWUPDATE:mx9-nxp-bsp = "lua swupdate ... systemd-swusys ..."
       SWUPDATE 包存在的前提是 BBLAYERS 里有 meta-swupdate 和
       meta-swupdate-imx 两个 layer。

    3) 我们自己的 meta-learn/conf/layer.conf：
       也不要把 swupdate 或 meta-swupdate-ad 写进 LAYERDEPENDS_meta-learn。
       原因：写进 LAYERDEPENDS 意味着“必须存在该 collection 才能解析
       meta-learn”；如果某次构建不挂 SWUpdate 层，bitbake 会直接报
       layer 依赖错误，哪怕你并不编译 core-image-learn。
       正确做法和官方/MYIR 相同：
         - meta-learn 的 LAYERDEPENDS 只写
           core/freescale-layer/fsl-bsp-release/fsl-sdk-release/meta-arm；
         - meta-swupdate-imx、meta-swupdate 只放在 build-learn 的
           BBLAYERS 里（见 2.3 的列表；我们的 tools/imx-setup-release-learn.sh
           会显式写入）；
         - 构建 core-image-learn 时，IMAGE_INSTALL 里的 SWUPDATE 包
           需要这两个 layer；如果没有加入 BBLAYERS，会在 recipe/rootfs
           阶段报找不到 recipe/包，这是期望的行为；
         - 注意 meta-swupdate-imx 的 collection 名是 meta-swupdate-ad，
           不是 swupdate-imx；它的 layer.conf 里还有一行
           LAYERDEPENDS_swupdate-imx（collection 不存在，属于上游遗留/typo），
           我们不需要去复制或修改它。

一句话总结：

    LAYERDEPENDS 只写 meta-learn 自身解析必需的核心层；
    SWUpdate 两个层只放到 BBLAYERS 中（由 setup-learn 脚本写入）；
    meta-learn 不把 SWUpdate 当作解析本层的必装依赖。

    本节流程：复制 meta-skeleton 的 layer.conf → 按改动表改 6 处为 meta-learn 配置 → 检查 collection、priority 和 BBPATH。


### 2.2 COPYING.MIT 和 README.md


复制 COPYING.MIT（meta-learn 目录不存在时先创建，不改任何官方文件）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn
    cp -p sources/poky/meta/COPYING.MIT \
       sources/meta-imx/meta-learn/COPYING.MIT

meta-learn/README.md 是本层新增文件（无模板母本），创建命令：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn
    cat > sources/meta-imx/meta-learn/README.md <<'LEARN_EOF'
    # meta-learn

    本层是学习用增量层，基于官方 meta-imx / meta-freescale 的 -learn 分支。

    规则：
    - 官方 meta-imx / meta-freescale 原文件只读；
    - 本层只放新增 recipe、bbappend、配置和 patch；
    - 不要把 meta-myir 加入 BBLAYERS，不要修改官方层文件；
    - 镜像为 core-image-learn / core-image-burn-learn；
    - 构建入口为 tools/imx-setup-release-learn.sh。
    LEARN_EOF

    本节流程：复制 MIT 许可证并创建 meta-learn 的 README；内容只做说明，不影响构建。


### 2.3 BBLAYERS 完整目标清单


这一节给出 ~/project/learn/build-learn/conf/bblayers.conf 的完整
目标内容；它与 2.4 脚本写出的内容一一对应。参照的官方文件是：

    ~/project/learn/sources/base/conf/bblayers.conf
    ~/project/learn/sources/meta-imx/tools/imx-setup-release.sh
    （旧工作区 ~/project/imx/build-lmx9x/conf/bblayers.conf 只作历史对照）

官方怎么做：

    官方 imx-setup-release.sh 先调用 sources/base/setup-environment 生成
    基础 bblayers.conf，然后通过 hook_in_layer meta-imx/meta-imx-bsp 等
    函数把 layer 路径追加为 ${BSPDIR}/sources/...；它调用的
    hook_in_layer 还会删除 sources/meta-freescale 里同名的 machine 文件。

MYIR 怎么做：

    myir-setup-release.sh 是官方脚本的副本，把 hook_in_layer 的参数改成
    meta-myir/meta-myir-bsp 等，并在末尾增加 8 行：如果
    sources/meta-swupdate-imx 或 sources/meta-swupdate 目录存在，就把它们
    追加到 BBLAYERS。

我们（meta-learn）怎么做：以官方脚本为模板做最小修改（改动表与 diff 见 2.4）：

    1) 基础 bblayers.conf 不手写：由 sources/base/setup-environment 根据
       sources/base/conf/bblayers.conf 模板生成，模板里已经包含：
           poky/meta、poky/meta-poky
           meta-openembedded/meta-oe、meta-multimedia、meta-python
           meta-freescale、meta-freescale-3rdparty、meta-freescale-distro
    2) 官方 imx-setup-release.sh 在基础模板之后，用 hook_in_layer 追加
       meta-imx 四个子层、meta-nxp-demo-experience、meta-nxp-connectivity
       两个子层，再按官方原样追加 meta-arm、meta-clang、meta-openembedded
       其他子层、meta-qt6、meta-security、meta-virtualization、
       meta-freescale-ml。
    3) 我们相对官方脚本只做下面几处修改：
       - 保留官方 hook_in_layer 及 machine_overrides / bbclass_overrides
         机制，不改写成自定义 add_layer。NXP 官方脚本在运行时会删除
         sources/meta-freescale 中与 meta-imx 子层同名的 machine/include/
         bbclass 文件；当前基线会删除下面两个文件：
             conf/machine/imx95-19x19-verdin.conf
             conf/machine/include/imx95-evk.inc
         这是 NXP 官方 setup 的设计行为，直接跟随；这两个文件与我们的
         imx93-11x11-lpddr4x-evk-learn.conf / imx93-evk-learn.inc 无关，
         也不要把这些删除提交进 git（见 7.1 验收口径）。
       - 在 meta-imx/meta-imx-v2x 之后追加一行：
             hook_in_layer meta-imx/meta-learn
         meta-learn 下没有 conf/machine/ 和 classes/，这一步只追加
         BBLAYERS，不会额外删除其它层文件。
       - 保留 MYIR setup 脚本末尾按目录存在与否追加 meta-swupdate-imx /
         meta-swupdate 的逻辑（写法和顺序与 MYIR 一致）。
    4) 因此 meta-imx 各子层、meta-learn、meta-nxp-* 都通过官方
       hook_in_layer 进入 BBLAYERS，其它层顺序与官方脚本一致。

最终 build-learn/conf/bblayers.conf 应包含（基础模板部分 + 脚本追加部分）：


    # 基础 Yocto / OE
    ${BSPDIR}/sources/poky/meta
    ${BSPDIR}/sources/poky/meta-poky
    ${BSPDIR}/sources/meta-openembedded/meta-oe
    ${BSPDIR}/sources/meta-openembedded/meta-multimedia
    ${BSPDIR}/sources/meta-openembedded/meta-python

    # 官方 meta-freescale（learn/sources/meta-freescale，walnascar-learn 分支）
    ${BSPDIR}/sources/meta-freescale
    ${BSPDIR}/sources/meta-freescale-3rdparty
    ${BSPDIR}/sources/meta-freescale-distro

    # 官方 meta-imx（learn/sources/meta-imx，walnascar-6.12.49-2.2.0-learn 分支）
    ${BSPDIR}/sources/meta-imx/meta-imx-bsp
    ${BSPDIR}/sources/meta-imx/meta-imx-sdk
    ${BSPDIR}/sources/meta-imx/meta-imx-ml
    ${BSPDIR}/sources/meta-imx/meta-imx-v2x

    # 我们的增量层
    ${BSPDIR}/sources/meta-imx/meta-learn

    # 官方其他层（都在 learn/sources 下）
    ${BSPDIR}/sources/meta-nxp-demo-experience
    ${BSPDIR}/sources/meta-nxp-connectivity/meta-nxp-matter-baseline
    ${BSPDIR}/sources/meta-nxp-connectivity/meta-nxp-openthread
    ${BSPDIR}/sources/meta-arm/meta-arm
    ${BSPDIR}/sources/meta-arm/meta-arm-toolchain
    ${BSPDIR}/sources/meta-clang
    ${BSPDIR}/sources/meta-openembedded/meta-gnome
    ${BSPDIR}/sources/meta-openembedded/meta-networking
    ${BSPDIR}/sources/meta-openembedded/meta-filesystems
    ${BSPDIR}/sources/meta-openembedded/meta-perl
    ${BSPDIR}/sources/meta-qt6
    ${BSPDIR}/sources/meta-security/meta-parsec
    ${BSPDIR}/sources/meta-security/meta-tpm
    ${BSPDIR}/sources/meta-virtualization
    ${BSPDIR}/sources/meta-freescale-ml

    # SWUpdate（core-image-learn 的 SWUPDATE 包和 meta-learn swupdate append 需要）
    ${BSPDIR}/sources/meta-swupdate-imx
    ${BSPDIR}/sources/meta-swupdate

绝不能同时出现：

    ~/project/hub/meta-imx/...           （前期 hub 备份，不参与构建）
    ~/project/hub/meta-freescale/...     （前期 hub 备份，不参与构建）
    ~/project/imx/sources/meta-imx/...   （旧工作区，不带 -learn 分支）
    ~/project/imx/sources/meta-freescale/... （旧工作区官方版本）
    ${BSPDIR}/sources/meta-myir/meta-myir-*     （meta-myir 不在 learn manifest 中）

为什么全部用 ${BSPDIR}/sources/...：

    repo init 是在 ~/project/learn 下执行的，manifest 的 project
    path 都是 sources/...，所以 meta-freescale、meta-imx、meta-learn、
    poky、meta-swupdate 等全部位于 ~/project/learn/sources/ 下。
    BSPDIR = ~/project/learn，因此全部写成 ${BSPDIR}/sources/... 即可，
    不再需要 hub 的绝对路径。

    本节流程：对照 setup 脚本列出应加入 BBLAYERS 的层，确认全部路径都在 learn/sources 下。


### 2.4 新增 sources/meta-imx/tools/imx-setup-release-learn.sh


目标路径：

    ~/project/learn/sources/meta-imx/tools/imx-setup-release-learn.sh

模板来源（只读，不修改）：

    ~/project/learn/sources/meta-imx/tools/imx-setup-release.sh
        （主模板：整份复制后只改下面 4 处；用法、参数解析、
          setup-environment 调用、local.conf/bblayers.conf 备份恢复、
          hook_in_layer 追加各 layer 的写法全部保持官方原样）
    ~/project/learn/sources/meta-imx/tools/setup-utils.sh
        （hook_in_layer / machine_overrides / bbclass_overrides 的实现）
    ~/project/learn/sources/base/setup-environment
        （官方脚本和本脚本共同调用的 build 目录初始化脚本）
    ~/project/imx/sources/meta-myir/tools/myir-setup-release.sh
        （仅参考末尾条件追加 swupdate 两层的写法）

整份复制官方脚本（tools/ 目录在 repo sync 后已存在，不需要 mkdir；
cp -p 会保留官方脚本的 0755 可执行权限）：

    cd ~/project/learn
    cp -p sources/meta-imx/tools/imx-setup-release.sh \
       sources/meta-imx/tools/imx-setup-release-learn.sh

相对官方 imx-setup-release.sh 的改动表
（行号按当前 194 行基线 rel_imx_6.12.49_2.2.0；官方以后升级时以
原文内容为锚点定位）：

    行号 / 位置      操作       官方原文 -> 修改/新增内容
    ---------------- ---------- ------------------------------------------------
    第 35 行         修改       echo -e "\nUsage: source imx-setup-release.sh
                                -> echo -e "\nUsage: source imx-setup-release-learn.sh
    第 152~154 行    修改/删除  官方往 local.conf 追加：
                                echo "# Switch to Debian packaging and include package-management in the image" >> conf/local.conf
                                echo "PACKAGE_CLASSES = \"package_deb\"" >> conf/local.conf
                                echo "EXTRA_IMAGE_FEATURES += \"package-management\"" >> conf/local.conf
                                -> learn 改为：
                                echo "# Switch to Debian packaging" >> conf/local.conf
                                echo "PACKAGE_CLASSES = \"package_deb\"" >> conf/local.conf
                                （删除 EXTRA_IMAGE_FEATURES += "package-management" 一行）
    第 170 行之后    添加 1 行  在 hook_in_layer meta-imx/meta-imx-v2x 之后添加：
                                hook_in_layer meta-imx/meta-learn
    第 189 行之前    添加 8 行  在 echo BSPDIR=$BSPDIR 之前添加两个 if 块：
                                if [ -d ../sources/meta-swupdate-imx ]; then
                                    echo -e "\n## Swupdate layers" >> $BUILD_DIR/conf/bblayers.conf
                                    echo "BBLAYERS += \"\${BSPDIR}/sources/meta-swupdate-imx\"" >> $BUILD_DIR/conf/bblayers.conf
                                fi
                                if [ -d ../sources/meta-swupdate ]; then
                                    echo -e "\n## Swupdate layers" >> $BUILD_DIR/conf/bblayers.conf
                                    echo "BBLAYERS += \"\${BSPDIR}/sources/meta-swupdate\"" >> $BUILD_DIR/conf/bblayers.conf
                                fi

只修改第 35 行 usage 中的脚本名，避免显示成官方脚本名造成歧义；
不修改官方默认 BUILD_DIR='build'（第 102 行）、默认
MACHINE='imx6qpsabresd'（第 107 行）以及第 38 行默认目录帮助文字，
理由：
    - 第 38 行帮助文字与保留的默认 BUILD_DIR='build' 保持一致；
    - 文档所有调用命令都显式带 -b build-learn 和
      MACHINE=imx93-11x11-lpddr4x-evk-learn，BUILD_DIR/MACHINE 已有值，
      不会使用官方默认值；这样与官方脚本的差异最小；
    - 若以后手工运行脚本时漏写 -b build-learn 或 MACHINE=...，会落到官方
      默认的 build/ 和 imx6qpsabresd；请始终按 2.0.4/2.5/2.7 的命令带
      -b build-learn 与 MACHINE=imx93-11x11-lpddr4x-evk-learn。

说明：不修改官方 hook_in_layer，也不新增自定义函数；官方脚本原有的
meta-arm、meta-clang、meta-openembedded、meta-qt6、meta-security、
meta-virtualization、meta-freescale-ml 等追加行全部保持原样。

local.conf 追加部分只保留 PACKAGE_CLASSES = "package_deb"（包格式与
rootfs 组装后端保持 NXP/MYIR 的 .deb 用法），删除官方脚本的
EXTRA_IMAGE_FEATURES += "package-management"：主镜像 core-image-learn
通过 require imx-image-core.bb 继承 package-management，烧录镜像
core-image-burn-learn 独立 inherit core-image，默认不带 dpkg/apt。
PACKAGE_CLASSES 与 package-management 的区别见 6.1.2。

最小 unified diff（只列改动，不放 patch 命令）：

    --- sources/meta-imx/tools/imx-setup-release.sh
    +++ sources/meta-imx/tools/imx-setup-release-learn.sh
    @@ -32,7 +32,7 @@

     usage()
     {
    -    echo -e "\nUsage: source imx-setup-release.sh
    +    echo -e "\nUsage: source imx-setup-release-learn.sh
         Optional parameters: [-b build-dir] [-h]"
     echo "
         * [-b build-dir]: Build directory, if unspecified script uses 'build' as output directory
    @@ -149,9 +149,8 @@
     fi

     echo >> conf/local.conf
    -echo "# Switch to Debian packaging and include package-management in the image" >> conf/local.conf
    +echo "# Switch to Debian packaging" >> conf/local.conf
     echo "PACKAGE_CLASSES = \"package_deb\"" >> conf/local.conf
    -echo "EXTRA_IMAGE_FEATURES += \"package-management\"" >> conf/local.conf

     if [ ! -e $BUILD_DIR/conf/bblayers.conf.org ]; then
         cp $BUILD_DIR/conf/bblayers.conf $BUILD_DIR/conf/bblayers.conf.org
    @@ -168,6 +167,7 @@
     hook_in_layer meta-imx/meta-imx-sdk
     hook_in_layer meta-imx/meta-imx-ml
     hook_in_layer meta-imx/meta-imx-v2x
    +hook_in_layer meta-imx/meta-learn
     hook_in_layer meta-nxp-demo-experience
     hook_in_layer meta-nxp-connectivity/meta-nxp-matter-baseline
     hook_in_layer meta-nxp-connectivity/meta-nxp-openthread
    @@ -186,6 +186,15 @@
     echo "BBLAYERS += \"\${BSPDIR}/sources/meta-virtualization\"" >> $BUILD_DIR/conf/bblayers.conf
     echo "BBLAYERS += \"\${BSPDIR}/sources/meta-freescale-ml\"" >> $BUILD_DIR/conf/bblayers.conf

    +if [ -d ../sources/meta-swupdate-imx ]; then
    +    echo -e "\n## Swupdate layers" >> $BUILD_DIR/conf/bblayers.conf
    +    echo "BBLAYERS += \"\${BSPDIR}/sources/meta-swupdate-imx\"" >> $BUILD_DIR/conf/bblayers.conf
    +fi
    +if [ -d ../sources/meta-swupdate ]; then
    +    echo -e "\n## Swupdate layers" >> $BUILD_DIR/conf/bblayers.conf
    +    echo "BBLAYERS += \"\${BSPDIR}/sources/meta-swupdate\"" >> $BUILD_DIR/conf/bblayers.conf
    +fi
    +
     echo BSPDIR=$BSPDIR
     echo BUILD_DIR=$BUILD_DIR

逐项说明：

    1) 为什么以官方脚本整份为模板：
       learn 工作区中 repo 同步后的目录布局与官方一致（sources/meta-imx、
       sources/meta-freescale、sources/base/setup-environment 等），所以
       官方脚本主体全部保留；相对官方脚本只有上面改动表中的 4 处。
       没有额外添加脚本头部注释，也没有工作区预检查块，也没有改官方默认
       BUILD_DIR='build'、默认 MACHINE='imx6qpsabresd' 和第 38 行默认目录
       帮助文字；只改第 35 行显示脚本名避免歧义，尽量保持最小差异。
    2) 为什么保留官方 hook_in_layer（跟随 NXP 做法）：
       hook_in_layer 除了追加 BBLAYERS 外，还会调用 machine_overrides /
       bbclass_overrides，把 sources/meta-freescale 中与当前层同名的
       conf/machine、conf/machine/include、classes 文件 rm 掉，避免
       BitBake 按 BBPATH 搜索时找到 meta-freescale 的旧同名文件。
       当前基线运行脚本时只会删除：
           conf/machine/imx95-19x19-verdin.conf
           conf/machine/include/imx95-evk.inc
       这与我们的 imx93-11x11-lpddr4x-evk-learn.conf / imx93-evk-learn.inc
       没有冲突，因此不需要把 hook_in_layer 换成自定义函数；照官方行为
       执行即可。注意这些删除只发生在工作区，不要 git add / commit 它们，
       7.1 的 git diff 验收仍只检查提交历史并期望只有 A 文件。
    3) 为什么 setup-environment 调用之后不再使用 $CWD：
       sources/base/setup-environment 结束时执行自己的 clean_up，会 unset
       CWD、MACHINE、DISTRO、PROGNAME 等变量，并把当前目录切到 build 目录。
       本脚本沿用官方写法：在调用前使用 CWD 设置 FSL_EULA_FILE 和
       META_FSL_BSP_RELEASE；调用后用 BUILD_DIR=.、相对路径 conf/ 和
       ../sources/... 继续操作，所以不依赖被 unset 的 CWD。
    4) local.conf/bblayers.conf 的备份/恢复：
       与官方一致：首次运行保存 .org，后续运行先从 .org 恢复再追加。这样
       不会出现重复追加；但如果你手工编辑了 build-learn/conf/local.conf，
       再次运行脚本会覆盖回 .org 版本，因此建议把自定义配置放到
       conf/site.conf 或先备份。
       本脚本只追加 PACKAGE_CLASSES = "package_deb"，不追加
       EXTRA_IMAGE_FEATURES += "package-management"；原因见 6.1.2：
       package-management 由 core-image-learn require imx-image-core.bb
       继承，烧录镜像 core-image-burn-learn 默认不带 dpkg/apt；
       PACKAGE_CLASSES=package_deb 只决定包格式和 rootfs 组装后端。
    5) 为什么 FSL_EULA_FILE 用 $CWD/sources/meta-imx/LICENSE.txt：
       repo sync 后 meta-imx 位于 learn/sources/meta-imx，EULA 就是这个仓库
       根目录的 LICENSE.txt，和官方脚本的路径完全一致。
    6) 为什么 swupdate 两层放在末尾条件追加：
       与 MYIR myir-setup-release.sh 一致；只有目录存在时才写入 BBLAYERS，
       写法和官方脚本追加其他层时一样使用 echo "BBLAYERS += ..."。
       这两个层不是 meta-learn 的硬依赖（不要在 layer.conf 的 LAYERDEPENDS
       里写它们），只在 BBLAYERS 中按需存在。
    7) 为什么不挂 meta-myir：
       learn manifest 不包含 meta-myir；它的 collection 名与 meta-imx 相同，
       绝不能同时加入 BBLAYERS。
    8) 以 source 方式运行：`. script` 或 `source script`（bash）。直接执行
       `./script` 或 `sh script` 时目录切换和 export 不会留在当前 shell。

    本节流程：复制官方 imx-setup-release.sh → 改 usage 脚本名、删除 local.conf 的 package-management 追加、加 meta-learn hook、加 SWUPDATE 条件层四处 → 运行生成 build-learn。


### 2.5 验证 meta-learn 接入


在 ~/project/learn 下执行：

    cd ~/project/learn
    EULA=1 DISTRO=fsl-imx-xwayland MACHINE=imx93-11x11-lpddr4x-evk-learn \
        source sources/meta-imx/tools/imx-setup-release-learn.sh -b build-learn

    cd ~/project/learn
    . setup-environment build-learn
    bitbake-layers show-layers | tee /tmp/learn-layers.txt
    grep -E 'meta-learn|fsl-bsp-release|fsl-sdk-release|freescale-layer|meta-swupdate' /tmp/learn-layers.txt
    grep -E "$HOME/project/hub/|$HOME/project/imx/sources/meta-imx|$HOME/project/imx/sources/meta-freescale|meta-myir" /tmp/learn-layers.txt

第一条 grep 期望看到（路径和优先级逐项核对）：

    meta-learn          ... 10   ~/project/learn/sources/meta-imx/meta-learn
    fsl-bsp-release     ... 8    ~/project/learn/sources/meta-imx/meta-imx-bsp
    fsl-sdk-release     ... 8    ~/project/learn/sources/meta-imx/meta-imx-sdk
    freescale-layer     ... 5    ~/project/learn/sources/meta-freescale
    swupdate            ... 6    ~/project/learn/sources/meta-swupdate
    meta-swupdate-ad    ... 7    ~/project/learn/sources/meta-swupdate-imx

第二条 grep 必须没有任何输出（退出码 1），表示没有把 hub 备份、旧 imx
工作区或 meta-myir 混进 BBLAYERS。

注意：运行 setup 脚本时，官方 hook_in_layer 会按 NXP 行为删除
learn/sources/meta-freescale 里的 2 个同名文件（imx95-19x19-verdin.conf、
include/imx95-evk.inc），所以该仓库 git status --short 可能显示两行 D；
这是预期现象，不影响我们的 learn machine，也不要提交这两行删除。

关于 bitbake -p 解析检查（重要）：
    此时 3.2/3.3 的 machine 文件还没有创建：
        sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk-learn.conf
    因此不要在本节执行 bitbake -p。提前执行会报：

        ERROR: OE-core's config sanity checker detected a potential misconfiguration.
        MACHINE=imx93-11x11-lpddr4x-evk-learn is invalid.

    这是 Yocto sanity checker 找不到 conf/machine/<MACHINE>.conf 导致的，
    不是 layer.conf、meta-learn 或 setup 脚本配置错误。
    正确顺序是：本节只确认 show-layers 中包含 meta-learn 且没有禁止路径；
    完成 3.2/3.3 创建两个 machine 文件后，再在 3.5 首次执行 bitbake -p。
    如果已经提前运行过并看到上面的 ERROR，不需要重跑 setup 脚本，继续
    完成 3.2/3.3 后重新执行 bitbake -p 即可。

另外，运行 setup 脚本时看到 hook_in_layer 的
“Overrides by file replacement ... discouraged” WARNING 属于预期；
打印 BSPDIR= 为空也是官方脚本行为，不影响 bblayers.conf 中的路径，
以 bitbake-layers show-layers 的结果为准。

    本节验证：用 bitbake-layers show-layers 确认层路径和优先级；machine 文件未建，不要求 bitbake -p 成功。


### 2.6 与 -learn manifest、repo 分支的维护关系


    imx-6.12.49-2.2.0_learn.xml 的 meta-imx/meta-freescale 两个 project
    指向 fork 的 -learn 分支，revision 使用分支名时 repo sync 会自动跟随
    分支最新已推送提交。

    维护规则：
        1) 所有后续修改都在 ~/project/learn/sources/meta-imx 和
           ~/project/learn/sources/meta-freescale 中进行；
           commit 后必须 git push 到 fork 的对应分支；
        2) hub/meta-imx、hub/meta-freescale 不再修改；否则 manifest 的
           分支指向 fork 远端，hub 的本地修改不会进入 learn 构建；
        3) meta-learn 是 learn/sources/meta-imx 仓库里的普通目录，不需要在
           manifest 里另加 project；它随 meta-imx 仓库分支一起管理；
        4) 发布固定版本时，在 learn 执行
               repo manifest -r -o ~/project/hub/imx-manifest/imx-6.12.49-2.2.0_learn_pinned.xml
           得到所有 project 的固定 SHA，提交到 hub/imx-manifest 并 push，
           然后在 learn 重新 repo init -m imx-6.12.49-2.2.0_learn_pinned.xml
           即可复现固定提交；
        5) 如果修改了 learn/sources 的路径规则或 manifest project path，
           同步更新 2.3、2.4 的 bblayers 路径。

    本节流程：说明 manifest 分支名 revision、repo sync 和后续 push 的维护关系；不涉及新的文件创建。


### 2.7 本章流程、验证与提交总结


    本章流程：
        2.0 hub 建/推 meta-imx 与 meta-freescale 的 -learn 分支和 manifest
        → 2.1 layer.conf → 2.2 COPYING.MIT/README → 2.3 BBLAYERS 目标清单
        → 2.4 setup 脚本 → 2.5 层验证 → 2.6 manifest/repo 维护说明。
        本章不涉及 Kernel/U-Boot 源码仓库，不创建源码 -learn 分支。

    本章产出：
        meta-learn/conf/layer.conf、meta-learn/COPYING.MIT、
        meta-learn/README.md、tools/imx-setup-release-learn.sh，
        以及 ~/project/learn/build-learn 构建目录配置。

    本章验证：
        cd ~/project/learn
        . setup-environment build-learn
        bitbake-layers show-layers | tee /tmp/learn-layers.txt
        grep -E 'meta-learn|fsl-bsp-release|fsl-sdk-release|freescale-layer|swupdate' /tmp/learn-layers.txt
        grep -E "$HOME/project/hub/|$HOME/project/imx/sources/meta-imx|$HOME/project/imx/sources/meta-freescale|meta-myir" /tmp/learn-layers.txt

    期望：
        meta-learn 路径为 ~/project/learn/sources/meta-imx/meta-learn，priority 10；
        fsl-bsp-release/fsl-sdk-release 路径在 learn/sources/meta-imx，priority 8；
        freescale-layer 在 learn/sources/meta-freescale，priority 5；
        swupdate priority 6、meta-swupdate-ad priority 7；第二条 grep 无输出；
        本阶段不执行 bitbake -p（3.2/3.3 的 machine conf 尚未创建）。

    提交：
        cd ~/project/learn/sources/meta-imx
        git add meta-learn/conf/layer.conf meta-learn/COPYING.MIT meta-learn/README.md \
                tools/imx-setup-release-learn.sh
        git commit -m "learn: add meta-learn layer and setup-learn script"
        git push -u fourworld_dev walnascar-6.12.49-2.2.0-learn

    下一章：
        第 3 章创建 machine/include/board conf，3.5 执行第一次 bitbake -p。

## 三、machine/include 新文件（meta-freescale）


### 3.1 涉及的文件和模板


    新文件（在 learn/sources/meta-freescale 的 walnascar-learn 分支新增）：
        conf/machine/include/imx93-evk-learn.inc
        conf/machine/imx93-11x11-lpddr4x-evk-learn.conf

    官方模板（只读，不修改）：
        learn/sources/meta-freescale/conf/machine/include/imx93-evk.inc
        learn/sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf

    MYIR 对照（只读，仅用于查看改法）：
        ~/project/imx/sources/meta-myir/meta-myir-bsp/conf/machine/include/
            myir-lmx9x-evk.inc
        ~/project/imx/sources/meta-myir/meta-myir-bsp/conf/machine/
            myd-lmx9x-11x11.conf

为什么要写两个文件：

    官方 imx93-11x11-lpddr4x-evk.conf 的第一行是
        require include/imx93-evk.inc
    所以官方把一个板卡拆成两层：
        include/imx93-evk.inc            SoC 公共配置（mx93 所有板子共用）
        imx93-11x11-lpddr4x-evk.conf     具体板卡差异（DTB、DDR、UBOOT_CONFIG 等）
    MYIR 也是同样的两文件结构（myir-lmx9x-evk.inc + myd-lmx9x-11x11.conf），
    因此我们保持官方结构，新增 imx93-evk-learn.inc + new board conf。

    本节流程：确认只新增 imx93-evk-learn.inc 和 imx93-11x11-lpddr4x-evk-learn.conf 两个 machine 文件及其官方模板。


### 3.2 imx93-evk-learn.inc（以官方 imx93-evk.inc 为模板）


    文件位置：learn/sources/meta-freescale/conf/machine/include/imx93-evk-learn.inc
    官方模板：learn/sources/meta-freescale/conf/machine/include/imx93-evk.inc

官方 imx93-evk.inc 的完整原文请直接查看只读模板文件，不在文档中抄录全文：

    ~/project/learn/sources/meta-freescale/conf/machine/include/imx93-evk.inc

本方案通过 require 继承官方 imx93-evk.inc，只列出我们相对它的覆盖项。

#### 3.2.1 MYIR 的 myir-lmx9x-evk.inc 与官方差异


对比文件：

    官方：learn/sources/meta-freescale/conf/machine/include/imx93-evk.inc
    MYIR：~/project/imx/sources/meta-myir/meta-myir-bsp/conf/machine/include/
          myir-lmx9x-evk.inc

MYIR 的该文件不是 require 官方文件，而是把官方 imx93-evk.inc 整份复制后
手工删改；所以它和官方文件有大量相同内容，真正不同之处只有下面 6 组：

    1) MACHINE_FEATURES 删了 bluetooth：
       官方第 6 行：
           MACHINE_FEATURES += "pci wifi bluetooth"
       MYIR 第 6 行：
           MACHINE_FEATURES += "pci wifi "
       -> 删除 bluetooth。

    2) MACHINE_FEATURES:append:use-nxp-bsp 删了 2 个 feature：
       官方第 7 行：
           MACHINE_FEATURES:append:use-nxp-bsp = " optee jailhouse nxpiw612-sdio dpdk nxpwifi-all-sdio"
       MYIR 第 7 行：
           MACHINE_FEATURES:append:use-nxp-bsp = " optee jailhouse  dpdk "
       -> 删除 nxpiw612-sdio、nxpwifi-all-sdio。

    3) MACHINE_FIRMWARE 实际变为空：
       官方第 9 行：
           MACHINE_FIRMWARE:append:use-nxp-bsp = " ethos-u-firmware"
       MYIR 第 9 行：
           MACHINE_FIRMWARE:append:use-nxp-bsp = " "
       -> 删除 ethos-u-firmware（这一行只追加空格，等价于不追加 firmware）。

    4) 官方 include 里的 DTB / U-Boot DTB 配置被移除，移到 MYIR board conf：
       官方 include 第 11~14 行有：
           KERNEL_DEVICETREE = "freescale/${KERNEL_DEVICETREE_BASENAME}.dtb"
           UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"
       MYIR 的 include 中没有这两项，改由
       meta-myir-bsp/conf/machine/myd-lmx9x-11x11.conf 第 6~15 行定义：
           KERNEL_DEVICETREE_BASENAME = "myd-lmx9x-11x11"
           IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"
           KERNEL_DEVICETREE:append:use-nxp-bsp = "myir/ 下 4 个 dtb"
           UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"
       （官方 board conf 则另有 KERNEL_DEVICETREE_BASENAME 和 17 个 dtb
         append，且不设置 UBOOT_DTB_NAME。）

    5) UBOOT_CONFIG 从 sd/ecc/fspi 改为 sd_1g/sd_2g，并且也移到 board conf：
       官方 include 第 25~28 行：
           UBOOT_CONFIG ??= "sd"
           UBOOT_CONFIG[sd]   = "${UBOOT_CONFIG_BASENAME}_defconfig,sdcard"
           UBOOT_CONFIG[ecc]  = "${UBOOT_CONFIG_BASENAME}_inline_ecc_defconfig"
           UBOOT_CONFIG[fspi] = "${UBOOT_CONFIG_BASENAME}_defconfig"
       MYIR 的 include 中完全没有 UBOOT_CONFIG；MYIR board conf 第 16~20 行
       改为：
           UBOOT_CONFIG ??= "sd_2g"
           UBOOT_CONFIG[sd_1g] = "${KERNEL_DEVICETREE_BASENAME}_1g_defconfig,sdcard"
           UBOOT_CONFIG[sd_2g] = "${KERNEL_DEVICETREE_BASENAME}_2g_defconfig,sdcard"
       -> 去掉 sd/ecc/fspi 三种配置，只保留 sd_1g/sd_2g；且 MYIR 直接用
          KERNEL_DEVICETREE_BASENAME 拼 U-Boot defconfig 名（官方使用
          board conf 里另设的 UBOOT_CONFIG_BASENAME）。

    6) IMXBOOT_TARGETS 条件分支变化：
       官方 include 第 33~37 行识别：
           sd    -> IMXBOOT_TARGETS_SD
           ecc   -> IMXBOOT_TARGETS_ECC
           fspi  -> IMXBOOT_TARGETS_FSPI
           其它  -> INVALID
       MYIR 第 28~32 行识别：
           sd / sd_1g / sd_2g -> 全部映射到 IMXBOOT_TARGETS_SD
           其它               -> INVALID
       -> 删除了 ecc/fspi 分支，新增 sd_1g/sd_2g，并都复用 SD 目标列表。

       注意：MYIR 的 IMXBOOT_TARGETS 里仍保留 'sd' 条件分支，但 MYIR 的
       UBOOT_CONFIG 只在 board conf（myd-lmx9x-11x11.conf 第 16~20 行）
       定义了 sd_1g/sd_2g，默认值是 sd_2g，并无 UBOOT_CONFIG[sd] 定义。
       因此这个 'sd' 分支是从官方 include 复制后留下的遗留死分支，MYIR
       实际可用的配置只有 sd_1g 和 sd_2g。如果把 UBOOT_CONFIG 手动设为
       sd：IMXBOOT_TARGETS 会选出 IMXBOOT_TARGETS_SD，但 U-Boot 的
       uboot-config.bbclass 会因找不到 UBOOT_CONFIG[sd] 键而
       SkipRecipe/报错。所以不能把 'sd' 当成可用配置。
       我们的 learn 版 IMXBOOT_TARGETS 不再保留 'sd' 分支，只识别
       sd_1g/sd_2g（见 3.2.2）。

其余内容两边相同（只是空行、注释位置或缩进略有差别）：
    MACHINEOVERRIDES、两个 require（imx-base.inc、tune-cortexa55.inc）、
    IMX_DEFAULT_BOOTLOADER、LOADADDR、UBOOT_SUFFIX、UBOOT_MAKE_TARGET、
    SPL_BINARY、ATF_PLATFORM、IMXBOOT_TARGETS_SD/ECC/FSPI 定义、
    IMX_BOOT_SOC_TARGET、IMX_BOOT_SEEK、SERIAL_CONSOLES、IMX_DEFAULT_BSP。

一句话总结：
    官方 imx93-evk.inc 是 NXP EVK 的通用 SoC 配置；
    MYIR 把其中的 features/firmware 裁剪掉，删除官方 DTB/U-Boot 配置和
    sd/ecc/fspi 的 UBOOT_CONFIG，把这些板级差异移到
    myd-lmx9x-11x11.conf，并改成 sd_1g/sd_2g 两套 U-Boot 配置。

与我们的 learn 实现对照：
    - 我们不在 meta-freescale 里复制/裁剪官方 include，而是新建
      imx93-evk-learn.inc 并 require conf/machine/include/imx93-evk.inc；
    - 用 :remove 去掉 bluetooth、nxpiw612-sdio、nxpwifi-all-sdio、
      ethos-u-firmware；
    - 在 learn include 中设置 UBOOT_CONFIG_BASENAME 和 sd_1g/sd_2g 的
      UBOOT_CONFIG，并覆盖 IMXBOOT_TARGETS；board conf 不再重复配置
      UBOOT_CONFIG_BASENAME；
    - 4 个 DTB、UBOOT_DTB_NAME 等板级差异放到 3.3 的 board conf 中。

#### 3.2.2 meta-learn 新增文件（用创建命令写入）


    cd ~/project/learn
    mkdir -p sources/meta-freescale/conf/machine/include
    cat > sources/meta-freescale/conf/machine/include/imx93-evk-learn.inc <<'LEARN_EOF'
    require conf/machine/include/imx93-evk.inc

    MACHINE_FEATURES:remove = "bluetooth nxpiw612-sdio nxpwifi-all-sdio"
    MACHINE_FIRMWARE:remove = "ethos-u-firmware"

    UBOOT_CONFIG_BASENAME = "imx93_11x11_evk_learn"
    UBOOT_CONFIG = "sd_2g"
    UBOOT_CONFIG[sd_1g] = "${UBOOT_CONFIG_BASENAME}_1g_defconfig,sdcard"
    UBOOT_CONFIG[sd_2g] = "${UBOOT_CONFIG_BASENAME}_2g_defconfig,sdcard"

    IMXBOOT_TARGETS = \
        "${@bb.utils.contains('UBOOT_CONFIG', 'sd_1g', '${IMXBOOT_TARGETS_SD}', \
            bb.utils.contains('UBOOT_CONFIG', 'sd_2g', '${IMXBOOT_TARGETS_SD}', \
                'INVALID', d), d)}"
    LEARN_EOF

逐行说明（为什么这样写）：

    1) require conf/machine/include/imx93-evk.inc
       直接继承官方 include 的全部内容：MACHINEOVERRIDES=.mx93:、
       imx-base.inc、tune-cortexa55、LOADADDR、UBOOT_SUFFIX、SPL_BINARY、
       ATF_PLATFORM、IMX_BOOT_SOC_TARGET/SEEK、SERIAL_CONSOLES、
       IMX_DEFAULT_BSP、IMXBOOT_TARGETS_SD/ECC/FSPI 等。
       官方以后更新这些 SoC 公共配置，自动继承。

    2) MACHINE_FEATURES:remove = ...
       官方 include 通过 += 和 :append:use-nxp-bsp 加入了 features 列表；
       BitBake 在最终展开时执行 :remove，把它删掉。最终结果与 MYIR 一致：
           有 pci wifi optee jailhouse dpdk
           没有 bluetooth nxpiw612-sdio nxpwifi-all-sdio
       注意不是用 `MACHINE_FEATURES:append:use-nxp-bsp = " "` 清空；空
       append 不删任何词，MYIR 那行只是看起来为空，实际没有清空作用。

    3) MACHINE_FIRMWARE:remove = "ethos-u-firmware"
       官方 include 通过 append 加入 ethos-u-firmware，这里移除；最终
       MACHINE_FIRMWARE 中不再包含它，和 MYIR 的空 firmware 列表等价。

    4) UBOOT_CONFIG_BASENAME 与 UBOOT_CONFIG
       UBOOT_CONFIG_BASENAME = "imx93_11x11_evk_learn" 在本 include 中统一
       设置（官方命名规则加 _learn）；3.3 的 board conf 会删除官方那一行，
       避免重复配置。它最终生成：
           UBOOT_CONFIG[sd_1g] = imx93_11x11_evk_learn_1g_defconfig,sdcard
           UBOOT_CONFIG[sd_2g] = imx93_11x11_evk_learn_2g_defconfig,sdcard
       UBOOT_CONFIG = "sd_2g" 强赋值覆盖官方 include 的
       `UBOOT_CONFIG ??= "sd"`，并新增两个配置项，最终只选 sd_2g；
       如果板子是 1G 版本，只把 UBOOT_CONFIG = "sd_2g" 改为 "sd_1g"。

    5) IMXBOOT_TARGETS 覆盖
       官方 include 的表达式只识别 sd/ecc/fspi；这里改成识别 sd_1g 和
       sd_2g，二者都使用 IMXBOOT_TARGETS_SD（flash_singleboot 等三个目标）。
       如果 UBOOT_CONFIG 是别的值，会得到 INVALID，作为错误提示。

    6) 官方 include 中的 KERNEL_DEVICETREE = "freescale/${KERNEL_DEVICETREE_BASENAME}.dtb"
       会在后面的 board conf 里被覆盖为 4 个 DTB，见 3.3。

#### 3.2.3 文件检查（解析验证统一推迟到 3.3 之后）


先确认 include 文件已经创建：

    cd ~/project/learn
    ls -l sources/meta-freescale/conf/machine/include/imx93-evk-learn.inc
    cat sources/meta-freescale/conf/machine/include/imx93-evk-learn.inc

注意：本节完成时还没有
sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk-learn.conf，
因此不能运行 bitbake -p / bitbake -e；提前执行会报
MACHINE=imx93-11x11-lpddr4x-evk-learn is invalid。
等 3.3 创建 board conf 后，统一在 3.5 执行解析和变量验证。

    本节流程：require 官方 imx93-evk.inc → 按差异表覆盖 KERNEL_DEVICETREE、UBOOT_CONFIG_BASENAME、DDR 等变量 → 检查变量值。


### 3.3 imx93-11x11-lpddr4x-evk-learn.conf（以官方 board conf 为模板）


    文件位置：
        learn/sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk-learn.conf
    官方模板：
        learn/sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf
    官方 include 模板：
        learn/sources/meta-freescale/conf/machine/include/imx93-evk.inc

#### 3.3.1 官方 board conf 做了什么


    官方 imx93-11x11-lpddr4x-evk.conf 只有两块内容：

        require include/imx93-evk.inc

        KERNEL_DEVICETREE_BASENAME = "imx93-11x11-evk"
        KERNEL_DEVICETREE:append:use-nxp-bsp = " ... 17 个 EVK 变体 dtb ..."
        UBOOT_CONFIG_BASENAME = "imx93_11x11_evk"
        DDR_FIRMWARE_NAME = " lpddr4_*.bin 四个文件 "
        WKS_FILE_DEPENDS:append:imx-nxp-bsp = " imx-m33-demos"
        IMAGE_BOOT_FILES:append:imx-nxp-bsp = " mcore-demos/... 5 个 M33 bin"

    MYIR 的 myd-lmx9x-11x11.conf 对应内容：
        require include/myir-lmx9x-evk.inc
        KERNEL_DEVICETREE_BASENAME = "myd-lmx9x-11x11"
        IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"
        KERNEL_DEVICETREE:append:use-nxp-bsp = "myir/ 下 4 个 dtb"
        UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"
        UBOOT_CONFIG ??= "sd_2g" + [sd_1g]/[sd_2g]
        DDR_FIRMWARE_NAME = 同官方四个 DDR 文件
        WKS_FILE_DEPENDS / IMAGE_BOOT_FILES 的 M33 demo = 同官方路径
        DEFAULT_TIMEZONE = "Asia/Shanghai"
        IMAGE_FSTYPES:append = " ext4"
        secure-boot 变量（默认关闭）

#### 3.3.2 meta-learn 新增文件（从官方 board conf 复制后修改）


目标路径：

    ~/project/learn/sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk-learn.conf

模板来源（只读，不修改）：

    ~/project/learn/sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf

conf/machine 目录在 repo sync 后已存在，不需要 mkdir；复制并保留文件权限：

    cd ~/project/learn
    cp -p sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf \
       sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk-learn.conf

相对官方 imx93-11x11-lpddr4x-evk.conf 的改动表
（行号按当前 47 行的官方文件基线）：

    行号 / 位置       操作        官方原文 -> 修改/新增内容
    ----------------- ----------- ------------------------------------------------
    第 7 行           修改        require include/imx93-evk.inc
                                  -> require include/imx93-evk-learn.inc
    第 9 行           修改        KERNEL_DEVICETREE_BASENAME = "imx93-11x11-evk"
                                  -> KERNEL_DEVICETREE_BASENAME = "imx93-11x11-evk-learn"
    第 9 行之后       添加 1 行   IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"
    第 11~28 行       替换        删除官方 KERNEL_DEVICETREE:append:use-nxp-bsp
                                  （17 个 EVK 变体 dtb），改为：
                                      # 覆盖官方 include 里 KERNEL_DEVICETREE = 单个基础 dtb 的赋值
                                      KERNEL_DEVICETREE = " \
                                          freescale/${KERNEL_DEVICETREE_BASENAME}.dtb \
                                          freescale/${KERNEL_DEVICETREE_BASENAME}-hdmi.dtb \
                                          freescale/${KERNEL_DEVICETREE_BASENAME}-lvds.dtb \
                                          freescale/${KERNEL_DEVICETREE_BASENAME}-rgb.dtb \
                                      "
    第 30 行          删除        UBOOT_CONFIG_BASENAME = "imx93_11x11_evk"
                                  （3.2.2 的 include/imx93-evk-learn.inc 已经有
                                   UBOOT_CONFIG_BASENAME = "imx93_11x11_evk_learn"，
                                   不需要重复配置）
    第 31 行之后      添加        UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"
                                  （放在 DDR_FIRMWARE_NAME 之前）
    第 32~37 行       保持        DDR_FIRMWARE_NAME 不变
    第 39 行          保持        WKS_FILE_DEPENDS:append:imx-nxp-bsp 不变
    第 41~42 行       删除        两个不需要的 M33 demo：
                                      mcore-demos/imx93-11x11-evk_m33_TCM_low_power_wakeword.bin \
                                      mcore-demos/imx93-11x11-evk_m33_TCM_power_mode_switch.bin \
                                  （保留其余 3 个 M33 demo，与 MYIR 一致）
    第 46 行之后      添加        以下新增配置：
                                      DEFAULT_TIMEZONE = "Asia/Shanghai"
                                      IMAGE_FSTYPES:append = " ext4"

                                      # secure boot 变量：distro feature 保持注释 = 默认关闭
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

说明：文件头第 1~6 行的 #@TYPE/#@NAME/#@SOC/#@DESCRIPTION/#@MAINTAINER
注释保持官方原样（仅注释，不影响构建）。

最小 unified diff（只列改动，不放 patch 命令）：

    --- sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk.conf
    +++ sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk-learn.conf
    @@ -4,30 +4,20 @@
     #@DESCRIPTION: Machine configuration for NXP i.MX 93 11x11 EVK with LPDDR4X
     #@MAINTAINER: Jun Zhu <junzhu@nxp.com>

    -require include/imx93-evk.inc
    +require include/imx93-evk-learn.inc

    -KERNEL_DEVICETREE_BASENAME = "imx93-11x11-evk"
    +KERNEL_DEVICETREE_BASENAME = "imx93-11x11-evk-learn"
    +IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"

    -KERNEL_DEVICETREE:append:use-nxp-bsp = " \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-aud-hat.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-boe-wxga-lvds-panel.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-flexio-i2c.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-flexspi-m2.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-i2c-spi-slave.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-i3c.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-inmate.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-iw612-otbr.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-ld.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-lpuart.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-mqs.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-mt9m114.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-rm67199.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-root.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-rpmsg.dtb \
    -    freescale/${KERNEL_DEVICETREE_BASENAME}-rpmsg-lpv.dtb \
    - "
    +# 覆盖官方 include 里 KERNEL_DEVICETREE = 单个基础 dtb 的赋值
    +KERNEL_DEVICETREE = " \
    +    freescale/${KERNEL_DEVICETREE_BASENAME}.dtb \
    +    freescale/${KERNEL_DEVICETREE_BASENAME}-hdmi.dtb \
    +    freescale/${KERNEL_DEVICETREE_BASENAME}-lvds.dtb \
    +    freescale/${KERNEL_DEVICETREE_BASENAME}-rgb.dtb \
    +"

    -UBOOT_CONFIG_BASENAME = "imx93_11x11_evk"
    +UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"

     DDR_FIRMWARE_NAME = " \
         lpddr4_dmem_1d_v202201.bin \
    @@ -38,10 +28,24 @@

     WKS_FILE_DEPENDS:append:imx-nxp-bsp = " imx-m33-demos"
     IMAGE_BOOT_FILES:append:imx-nxp-bsp = " \
    -    mcore-demos/imx93-11x11-evk_m33_TCM_low_power_wakeword.bin \
    -    mcore-demos/imx93-11x11-evk_m33_TCM_power_mode_switch.bin \
         mcore-demos/imx93-11x11-evk_m33_TCM_rpmsg_lite_pingpong_rtos_linux_remote.bin \
         mcore-demos/imx93-11x11-evk_m33_TCM_rpmsg_lite_str_echo_rtos.bin \
         mcore-demos/imx93-11x11-evk_m33_TCM_sai_low_power_audio.bin \
     "

    +DEFAULT_TIMEZONE = "Asia/Shanghai"
    +IMAGE_FSTYPES:append = " ext4"
    +
    +# secure boot 变量：distro feature 保持注释 = 默认关闭
    +#DISTRO_FEATURES:append = " secure-boot"
    +UBOOT_SIGN_ENABLE = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '1', '0', d)}"
    +KERNEL_CONTAINER_TARGETS = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '1', '0', d)}"
    +SECURE_BOOT_FILES = " \
    +    os_cntr_signed.bin \
    +    os_cntr_signed_lvds.bin \
    +    os_cntr_signed_rgb.bin \
    +    os_cntr_signed_hdmi.bin \
    +"
    +IMAGE_BOOT_FILES:append:imx-nxp-bsp = " \
    +    ${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', '${SECURE_BOOT_FILES}', '', d)} \
    +"

#### 3.3.3 逐项说明


    1) require include/imx93-evk-learn.inc
       继承 3.2 的 mx93 SoC 公共配置；本文件只写这块板子的差异。

    2) KERNEL_DEVICETREE_BASENAME = "imx93-11x11-evk-learn"
       官方板名是 imx93-11x11-evk，按规则加 -learn。下面所有 DTB 文件名
       都由它派生。

    3) IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"
       值为 imx93-11x11-evk-learn_defconfig。
       注意：官方 linux-imx_6.12.bb 第 48 行是强赋值
           IMX_KERNEL_CONFIG_AARCH64 = "imx_v8_defconfig"
       它会在解析 recipe 时覆盖机器配置里的同名变量！所以真正让 kernel
       使用 learn defconfig 的地方是 4.1 的 linux-imx_6.12.bbappend，
       这里保留这一行是为了让 machine 配置本身表达完整映射，且便于
       bitbake -e 对照。

    4) KERNEL_DEVICETREE = 四个 dtb
       官方 include 里面先写了
           KERNEL_DEVICETREE = "freescale/${KERNEL_DEVICETREE_BASENAME}.dtb"
       官方 board conf 原本用 KERNEL_DEVICETREE:append:use-nxp-bsp 追加
       17 个 EVK 变体 dtb。我们复制官方 board conf 后，把这一整段 append
       替换成 KERNEL_DEVICETREE 强赋值 4 个 dtb，和 MYIR 的 4 个 DTB 等价。
       这里必须用强赋值覆盖，而不能继续用 :append：否则官方 include 里的
       基础 dtb 会保留，再追加我们的列表，最终多出一个重复 dtb。
       目录前缀用 freescale/，与官方一致；所以 kernel 源码里这 4 个 dts
       必须放到 arch/arm64/boot/dts/freescale/ 下（见 3.4 / 4.1）。

    5) UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"
       值为 imx93-11x11-evk-learn.dtb；官方 include 也有同名默认赋值，
       这里在 board conf 中显式写出便于核对。U-Boot 和 imx-boot 都按这个
       名字找 U-Boot 自己的 dtb，所以 U-Boot 源码也要有同名 dtb（见 3.4 / 4.2）。

    6) DDR_FIRMWARE_NAME
       与官方/MYIR 相同的 4 个 Synopsys LPDDR4 firmware 文件名，imx-boot
       打包时从 deploy 目录复制。

    7) DEFAULT_TIMEZONE / IMAGE_FSTYPES
       MYIR 额外的两项配置；IMAGE_FSTYPES 追加 ext4 用于生成
       core-image-learn-${MACHINE}.rootfs.ext4 给 fac-burn-learn 使用。

    8) secure-boot 变量
       与 MYIR 完全一致：默认没有把 secure-boot 加入 DISTRO_FEATURES，
       所以 UBOOT_SIGN_ENABLE=0、KERNEL_CONTAINER_TARGETS=0；
       IMAGE_BOOT_FILES 里附加的 os_cntr_signed*.bin 列表为空。
       测试安全启动时临时在 local.conf 加
           DISTRO_FEATURES:append = " secure-boot"
       测试完必须恢复，见 6.6。

    9) M33 demo 文件
       路径仍为官方 NXP demo 资源名 imx93-11x11-evk_m33_*，不是 MYIR
       板名；这些是 NXP 预编译 demo，文件名不随 MACHINE 改名。
       官方 board conf 有 5 个 M33 demo，复制后删除了
       low_power_wakeword 和 power_mode_switch 两项，只保留 3 项，
       与 MYIR 一致。
       IMAGE_BOOT_FILES 里 secure-boot 追加块和 M33 追加块都带
       :imx-nxp-bsp 条件，最终都生效（两个 :append 会依次追加）。

    10) 官方 UBOOT_CONFIG_BASENAME 行已删除
       官方 board conf 第 30 行原本是
           UBOOT_CONFIG_BASENAME = "imx93_11x11_evk"
       3.2.2 的 include/imx93-evk-learn.inc 已经有
           UBOOT_CONFIG_BASENAME = "imx93_11x11_evk_learn"
       因此 imx93-11x11-lpddr4x-evk-learn.conf 中删除官方这一行，不需要
       重复配置。

    本节流程：cp 官方 board conf → 按改动表修改 machine 名称和差异项 → 校验无重复 UBOOT_CONFIG_BASENAME。


### 3.4 命名映射表


    meta 层变量                 值
    --------------------------  ---------------------------------------------
    MACHINE                     imx93-11x11-lpddr4x-evk-learn
    machine conf                imx93-11x11-lpddr4x-evk-learn.conf
    machine include             imx93-evk-learn.inc
    KERNEL_DEVICETREE_BASENAME  imx93-11x11-evk-learn
    Kernel DTB（4 个）          imx93-11x11-evk-learn{,-hdmi,-lvds,-rgb}.dtb
    Kernel defconfig            imx93-11x11-evk-learn_defconfig
    UBOOT_CONFIG_BASENAME       imx93_11x11_evk_learn
    U-Boot defconfig（2 个）    imx93_11x11_evk_learn_{1g,2g}_defconfig
    UBOOT_DTB_NAME              imx93-11x11-evk-learn.dtb

    运行时文件命名映射：

        MYIR 旧名/路径                               -learn 目标名/路径
        -------------------------------------------  ---------------------------------------------
        fw_env.config.myd-lmx9x-11x11                fw_env.config.imx93-11x11-lpddr4x-evk-learn
        burn_emmc_myd-lmx9x-11x11.sh                 burn_emmc_imx93-11x11-lpddr4x-evk-learn.sh
        burn_emmc_myd-lmx9x-11x11_dual.sh            burn_emmc_imx93-11x11-lpddr4x-evk-learn_dual.sh
        myir-tools/files/myd-lmx9x-11x11/            tools/files/imx93-11x11-lpddr4x-evk-learn/
        /etc/hwrevision: myd-lmx9x-11x11 1.0         /etc/hwrevision: imx93-11x11-lpddr4x-evk-learn 1.0
        .swu 的 hardware-compatibility 旧 MACHINE     新 MACHINE（重新生成 .swu）
        /root/burn_emmc.sh                           /root/fac-burn-learn.sh
        /root/burn_emmc.sh 的 service 名              fac-burn-learn.service

        这些项目在后续章节各有对应的 recipe 修改，必须保持前后一致。

    本节流程：查表确认 machine 变量和运行时文件的 MYIR → learn 命名映射；真正的源码改动在 4.1/4.2 执行。



### 3.5 machine 验证


前置条件：3.2 的 imx93-evk-learn.inc 和 3.3 的
imx93-11x11-lpddr4x-evk-learn.conf 都已创建。这是第一次执行 bitbake -p
解析检查的合适位置；如果在 2.5 提前执行，会因
conf/machine/<MACHINE>.conf 尚不存在而报 MACHINE invalid，属于章节顺序
造成的预期错误，不是配置问题。

在源码侧改名完成之前，bitbake -p 可以解析通过，但真正编译 kernel/
u-boot 会因找不到新文件名失败——这是预期现象，说明 machine 变量已经
切到新名字，而源码还没同步；不要为了“先编过”把 machine 变量改回旧名。

解析验证：

    cd ~/project/learn
    . setup-environment build-learn
    bitbake -p
    bitbake -e virtual/kernel | grep -E '^MACHINE=|^KERNEL_DEVICETREE=|^IMX_KERNEL_CONFIG_AARCH64='
    bitbake -e u-boot-imx | grep -E '^MACHINE=|^UBOOT_CONFIG=|^UBOOT_DTB_NAME=|^UBOOT_CONFIG_BASENAME='
    bitbake-layers show-layers | grep -E 'meta-learn|meta-freescale|meta-imx'

期望输出（逐项核对）：

    MACHINE=imx93-11x11-lpddr4x-evk-learn
    KERNEL_DEVICETREE 含 4 个 freescale/imx93-11x11-evk-learn*.dtb
    IMX_KERNEL_CONFIG_AARCH64=imx_v8_defconfig
      （此时 4.1 的 linux-imx_6.12.bbappend 还没创建，所以仍被官方 recipe
       强赋值覆盖为 imx_v8_defconfig；做完 4.1 后再验证会变成
       imx93-11x11-evk-learn_defconfig）
    UBOOT_CONFIG=sd_2g
    UBOOT_CONFIG_BASENAME=imx93_11x11_evk_learn
    UBOOT_DTB_NAME=imx93-11x11-evk-learn.dtb

    本节验证：首次 bitbake -p + bitbake -e 检查 MACHINE、KERNEL_DEVICETREE、UBOOT_CONFIG、UBOOT_DTB_NAME；此时 IMX_KERNEL_CONFIG_AARCH64 仍是官方 imx_v8_defconfig。


### 3.6 本章流程、验证与提交总结


    本章流程：
        3.1 确认两个 machine 文件模板 → 3.2 创建 imx93-evk-learn.inc
        → 3.3 从官方 board conf 复制并修改 imx93-11x11-lpddr4x-evk-learn.conf
        → 3.4 对照命名映射表 → 3.5 首次 bitbake -p。
        本章只改 machine 元数据；不修改 Kernel/U-Boot 源码，不创建源码
        -learn 分支，也不 push 任何源码分支。

    本章产出：
        learn/sources/meta-freescale/conf/machine/include/imx93-evk-learn.inc
        learn/sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk-learn.conf

    本章验证：
        按 3.5 执行 bitbake -p 和 bitbake -e 检查；关键期望：
        MACHINE=imx93-11x11-lpddr4x-evk-learn；
        KERNEL_DEVICETREE 含 4 个 freescale/imx93-11x11-evk-learn*.dtb；
        IMX_KERNEL_CONFIG_AARCH64=imx_v8_defconfig
          （此时 4.1 的 linux-imx bbappend 尚未创建，仍是官方默认值）；
        UBOOT_CONFIG=sd_2g；
        UBOOT_CONFIG_BASENAME=imx93_11x11_evk_learn；
        UBOOT_DTB_NAME=imx93-11x11-evk-learn.dtb；
        git -C ~/project/learn/sources/meta-freescale diff --name-status 3d2781ad..HEAD
        只出现两个 A 文件，无 M/D。

    提交：
        cd ~/project/learn/sources/meta-freescale
        git add conf/machine/imx93-11x11-lpddr4x-evk-learn.conf \
                conf/machine/include/imx93-evk-learn.inc
        git commit -m "learn: add imx93-11x11-lpddr4x-evk-learn machine"
        git push -u fourworld_dev walnascar-learn

    下一章：
        进入第 4 章：先按 4.1.3 做 Kernel（只读检查 → 真要改时建本地分支 →
        复制 NXP 模板并按改动表合入差异 → commit → 有实际提交后 push → 写 bbappend），再按 4.2.3
        做 U-Boot；不要在未修改源码时创建或推送空 -learn 分支。

## 四、Kernel/U-Boot 源码与官方 recipe 的增量扩展


### 4.0 逐项总表与通用规则


#### 4.0.1 一页总表（官方 / MYIR / meta-learn 对照）


官方原文件（只读，不修改）                    MYIR 怎么改                      meta-learn 新增文件
--------------------------------------------  -------------------------------  --------------------------------------------
meta-imx-bsp/recipes-kernel/linux/           直接改同一文件里的 URL/         recipes-kernel/linux/
  linux-imx_6.12.bb                           SRCREV/defconfig                  linux-imx_6.12.bbappend
meta-imx-bsp/recipes-bsp/u-boot/             改 u-boot-imx-common_2025.04.inc  recipes-bsp/u-boot/
  u-boot-imx_2025.04.bb +                    （URL/branch/SRCREV）；            u-boot-imx_%.bbappend
  u-boot-imx-tools_2025.04.bb +             在 u-boot-imx append 加           u-boot-imx-tools_%.bbappend
  u-boot-imx-common_2025.04.inc              secure-boot 条件 ahab.cfg         files/ahab.cfg
meta-freescale/recipes-bsp/u-boot/            新增同名 append + 改默认 env      recipes-bsp/libubootenv/
  libubootenv_%.bbappend                      路径的 patch（meta-myir-bsp）     libubootenv_%.bbappend（EXTRA_OECMAKE）
meta-imx-sdk/recipes-fsl/packagegroup/        meta-myir-bsp 新增 append 移除    不创建（恢复 NXP 官方；当前
  packagegroup-core-tools-testapps.bbappend   connman                           tools-testapps 未启用）
meta-imx-bsp/recipes-core/udev/               新增 append + 同名 mount.sh        recipes-core/udev/
  udev-extraconf_%.bbappend                   （优先级覆盖 poky）               udev-extraconf_%.bbappend
                                                                                 udev-extraconf/mount.sh
meta-imx-bsp/recipes-core/psplash/            官方 append 提供 imx.conf 等；   recipes-core/psplash/
  psplash_git.bbappend                          learn 只加自定义 logo（可选背景色 psplash_git.bbappend + files/learn_logo.png
                                                patch，不复用 MYIR 素材）         （可选背景色 patch）
meta-imx-bsp/recipes-core/busybox/            MYIR 增加 udhcpc metric；        不创建（改用官方 busybox，由
  busybox_%.bbappend                          现在由 systemd-networkd            systemd-networkd RouteMetric 管理
                                              管理路由优先级                     eth=10 / wlan=20）
meta-swupdate-imx/recipes-support/swupdate/   同名覆盖 defconfig/swupdate.cfg/  recipes-support/swupdate/
  swupdate_%.bbappend                         swu_public.pem                    swupdate_%.bbappend + swupdate/{defconfig,
                                                                                 learn-swupdate.cfg, learn-swu_public.pem}
meta-imx-bsp/recipes-bsp/imx-mkimage/         直接改官方 imx-boot_1.0.bb，       recipes-bsp/imx-mkimage/
  imx-boot_1.0.bb                            在 do_compile 循环里插签名逻辑     imx-boot_1.0.bbappend + files/csf_*.txt
meta-imx-bsp/recipes-core/systemd/            改官方 systemd_%.bbappend 的      recipes-core/systemd/
  systemd_%.bbappend                          do_install 末尾写 system.conf/    systemd-config.bb +
                                              udev rules/timesyncd.conf         files/10-learn-watchdog.conf 等
meta-myir-bsp/recipes-myir/cst-signing-tools  新增独立 recipe                   recipes-bsp/cst-signing-tools/
meta-arm/.../optee-examples_4.4.0.bb          MYIR 新增 4.8.0 包装 recipe      recipes-security/optee/
                                                                                 optee-examples-learn_4.4.0.bb
（无官方 recipe）                              meta-myir-bsp/recipes-myir/...    recipes-*/<family>/...（第五章，目录不含 -learn）
（无官方 image）                              meta-myir-sdk/recipes-fsl/images  recipes-fsl/images/
                                                myir-image-emmc.bb / burn.bb      core-image-learn.bb / burn-learn.bb

#### 4.0.2 三种实现方式（先判断用哪种，再动手）


    情况 A：只改官方 recipe 的变量或追加额外文件到 SRC_URI
        做法：在 meta-learn 放和官方 recipe 同名的 .bbappend，写变量赋值或
              `SRC_URI +=` / `:append`。
        例子：linux-imx、u-boot-imx、u-boot-imx-tools、libubootenv、
              swupdate、psplash、imx-boot。
        （packagegroup-core-tools-testapps 的 connman 移除不采用，已删除。）
        注意：
            - bbappend 文件名必须匹配官方 recipe 的 PN/版本规则，
              例如 linux-imx_6.12.bbappend、u-boot-imx_%.bbappend；
              不能写成 xxx-learn.bbappend；
            - 强赋值 `VAR = ""` 会覆盖前面 recipe/其他 append 的值；
              `VAR:append = " x"` 是在原值后追加 token；
              `VAR:remove = "x"` 在最终展开时移除 token；
            - 其他层的同名 bbappend 仍然生效（官方 meta-imx-bsp/
              meta-imx-sdk/meta-swupdate-imx 的 append 不会被我们替换）。

    情况 B：官方 recipe 安装了文件，但要在安装后覆盖/修改内容
        做法：在 meta-learn 同名 .bbappend 里用 `do_install:append()`
              在官方安装任务之后覆盖固定路径。
        例子：swupdate 的 /etc/swupdate.cfg 和 /etc/swu_public.pem、
              imx-boot 的签名产物。
        注意：层优先级 meta-learn=20 高于官方层（8/7/6/5），所以我们的
              append 在官方 append 之后拼接，`do_install:append` 后执行。

    情况 C：官方没有对应 recipe，或只是纯新增配置
        做法：在 meta-learn 新建独立 recipe，PN/包名/服务名统一带 -learn
              （systemd 配置例外，叫 systemd-config）。
        例子：systemd-config、cst-signing-tools、
              board-info 等全部私有 recipe。

#### 4.0.3 如何判断变量覆盖是否成功


    改完任意一个 bbappend/recipe 后，固定执行三步：

        cd ~/project/learn
        . setup-environment build-learn
        bitbake -p
        bitbake-layers show-appends | grep <recipe名>
        bitbake -e <recipe名> | grep -E '^<变量名>='

    每一节给出的“期望”就是 bitbake -e 应该打印的最终值。不要只看源文件
    写了什么就认为生效——同名文件查找顺序、:remove 的展开时机、官方
    recipe 内的强赋值都可能让结果与预期不同，所以必须用 bitbake -e 验证。

    本节流程：先查总表判断每个 recipe 属于情况 A/B/C，再按 bbappend 或独立 recipe 处理；改完用 bitbake -e 验证。


### 4.1 linux-imx_6.12.bbappend 与 Kernel 源码


#### 4.1.1 官方怎么做


官方文件：
    learn/sources/meta-imx/meta-imx-bsp/recipes-kernel/linux/linux-imx_6.12.bb

官方关键原文：
    SRC_URI = "${LINUX_IMX_SRC}"
    LINUX_IMX_SRC ?= "git://github.com/nxp-imx/linux-imx.git;protocol=https;branch=${SRCBRANCH}"
    SRCBRANCH = "lf-6.12.y"
    KBRANCH = "${SRCBRANCH}"
    SRCREV = "df24f9428e38740256a410b983003a478e72a7c0"
    ...
    IMX_KERNEL_CONFIG_AARCH32 = "imx_v7_defconfig"
    IMX_KERNEL_CONFIG_AARCH64 = "imx_v8_defconfig"
    KBUILD_DEFCONFIG:mx9-nxp-bsp = "${IMX_KERNEL_CONFIG_AARCH64}"

    do_copy_defconfig() 里会执行：
    cd ~/project/learn
        cp ${S}/arch/arm64/configs/${IMX_KERNEL_CONFIG_AARCH64} ${B}/.config

说明：
    - 官方使用 NXP 的 github.com/nxp-imx/linux-imx.git，lf-6.12.y 分支；
    - IMX_KERNEL_CONFIG_AARCH64 在官方 recipe 里是强赋值 `=`
      "imx_v8_defconfig"，它会覆盖 machine conf 里设置的任何值；
    - SRC_URI = "${LINUX_IMX_SRC}" 是延迟展开：最终取值看 recipe 和所有
      bbappend 解析完后 LINUX_IMX_SRC 的值。

#### 4.1.2 MYIR 怎么做


MYIR 直接修改了官方 recipe 的副本：
    meta-myir-bsp/recipes-kernel/linux/linux-imx_6.12.bb
内容改成：
    LINUX_IMX_SRC ?= "git://github.com/MYiR-Dev/myir-imx-linux.git;protocol=https;branch=${SRCBRANCH}"
    SRCBRANCH = "develop_6.12.49"
    SRCREV = "6d0e8cd9ab1d64e7b8c9ac124c9dd0c233f9642a"
    IMX_KERNEL_CONFIG_AARCH64 ?= "imx_v8_defconfig"
并在 machine conf 里设置：
    IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"

#### 4.1.3 操作顺序（先准备源码，再写 bbappend）


本小节严格按“先只读检查 → 真要改源码时才建本地分支 → 复制 NXP 模板
并按改动表合入差异 → commit → 有实际提交后才 push → 最后写 bbappend”的顺序执行。不要在
还没修改源码时创建并推送空 -learn 分支。

##### 4.1.3.1 只读确认仓库和版本（不创建分支、不 push）

    NXP 基线 fork（origin 是 fourworld fork）：
        ~/project/hub/linux-imx
            origin: https://github.com/fourworld/linux-imx.git
            branch: lf-6.12.y
            NXP 配方（只读）：
                learn/sources/meta-imx/meta-imx-bsp/recipes-kernel/linux/linux-imx_6.12.bb
                SRCBRANCH = "lf-6.12.y"
                SRCREV    = "df24f9428e38740256a410b983003a478e72a7c0"
            clone HEAD: df24f9428e38740256a410b983003a478e72a7c0
                        （与 NXP 配方 SRCREV 一致）

    MYIR 参考源码（只读，不要在这里修改或 push）：
        ~/project/hub/myir-imx-linux
            origin: https://github.com/MYiR-Dev/myir-imx-linux.git
            branch: develop_6.12.49
            MYIR 配方：
                ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-kernel/linux/linux-imx_6.12.bb
                SRCBRANCH = "develop_6.12.49"
                SRCREV    = "6d0e8cd9ab1d64e7b8c9ac124c9dd0c233f9642a"
            clone HEAD: 451e59354279b68c8bd05e3d1be7a9fa22a8eea4
                        （分支 tip 比 MYIR 配方 SRCREV 新）

    只读检查命令：

        git -C ~/project/hub/linux-imx remote -v
        git -C ~/project/hub/linux-imx branch --show-current
        git -C ~/project/hub/linux-imx status --short
        git -C ~/project/hub/linux-imx rev-parse HEAD
        git -C ~/project/hub/linux-imx show df24f9428e38740256a410b983003a478e72a7c0
        git -C ~/project/hub/myir-imx-linux show 6d0e8cd9ab1d64e7b8c9ac124c9dd0c233f9642a

    官方 linux-imx_6.12.bb 只用于对照 SRCBRANCH/SRCREV，不要在 -learn
    分支修改它；实际覆盖写到 4.1.3.5 的 meta-learn bbappend。

##### 4.1.3.2 真正开始改源码时，再创建本地 -learn 分支（此时不要 push）

        cd ~/project/hub/linux-imx
        git branch --show-current      # 期望 lf-6.12.y
        git status --short             # 期望无输出
        git switch -c lf-6.12.y-learn

    注意：
        - 这里只创建本地分支，不提交、不 push；
        - 如果只是检查仓库、还没准备改源码，不要执行这一步；
        - 如果之前误创建并推送了与 lf-6.12.y 完全相同、没有实际修改的
          -learn 分支，先确认没有独有提交再撤销（已有实际提交时不要删）：

              git -C ~/project/hub/linux-imx log --oneline lf-6.12.y..lf-6.12.y-learn
              # 必须无输出，才说明没有实际修改
              git -C ~/project/hub/linux-imx switch lf-6.12.y
              git -C ~/project/hub/linux-imx branch -D lf-6.12.y-learn
              git -C ~/project/hub/linux-imx push origin --delete lf-6.12.y-learn

##### 4.1.3.3 复制 NXP 模板并合入 MYIR 差异

不要把 MYIR 的整份 DTS/defconfig 直接复制后改名。hub/linux-imx 的
lf-6.12.y 中已经有对应的 NXP 模板；先把模板复制到 learn 目标文件，
再按下面的改动表和最小 diff 修改。

###### 4.1.3.3.1 模板对应关系（NXP 模板 → learn 目标文件）

    learn 目标文件                                      NXP 模板（~/project/hub/linux-imx）
    --------------------------------------------------  ----------------------------------------------
    arch/arm64/boot/dts/freescale/                      arch/arm64/boot/dts/freescale/
      imx93-11x11-evk-learn.dts                           imx93-11x11-evk.dts
    arch/arm64/boot/dts/freescale/                      arch/arm64/boot/dts/freescale/
      imx93-11x11-evk-learn-lvds.dts                      imx93-11x11-evk-boe-wxga-lvds-panel.dts
    arch/arm64/boot/dts/freescale/                      arch/arm64/boot/dts/freescale/
      imx93-11x11-evk-learn-hdmi.dts                      imx93-11x11-evk-rm67199.dts（变体结构模板）
                                                          或 imx93-11x11-evk.dts（DSI/HDMI 节点参考）
    arch/arm64/boot/dts/freescale/                      arch/arm64/boot/dts/freescale/
      imx93-11x11-evk-learn-rgb.dts                       imx93-9x9-qsb-ontat-wvga-panel.dts
                                                          （parallel_disp_fmt/panel 结构参考）
    arch/arm64/configs/                                 arch/arm64/configs/
      imx93-11x11-evk-learn_defconfig                     imx_v8_defconfig
    （不新建/不复制）                                   arch/arm64/boot/dts/freescale/imx93.dtsi
                                                          arch/arm64/boot/dts/freescale/imx93-pinfunc.h

    说明：
        - 这些 NXP 模板都存在于当前 lf-6.12.y；
        - 只读参考：~/project/hub/myir-imx-linux 的
          arch/arm64/boot/dts/myir/ 和
          arch/arm64/configs/myd-lmx9x-11x11_defconfig；
        - MYIR 的 myir/imx93-pinfunc.h 与 NXP freescale/imx93-pinfunc.h
          内容相同，不需要复制；
        - NXP 没有 LT9611 HDMI、MYIR 7 寸 LVDS/RGB 面板的完全同款模板；
          最接近的 NXP 模板是上表里的 EVK/LVDS/parallel display 文件，
          复制后只合入 MYIR 的硬件差异，不能整份复制 MYIR DTS；
        - MYIR 的 myir/imx93.dtsi 与 NXP freescale/imx93.dtsi 只差
          2 个温度阈值（见 4.1.3.3.14），不要整份复制。

###### 4.1.3.3.2 复制 NXP 模板到 learn 目标文件（先做这一步）

    cd ~/project/hub/linux-imx
    cp arch/arm64/boot/dts/freescale/imx93-11x11-evk.dts \
       arch/arm64/boot/dts/freescale/imx93-11x11-evk-learn.dts
    cp arch/arm64/boot/dts/freescale/imx93-11x11-evk-boe-wxga-lvds-panel.dts \
       arch/arm64/boot/dts/freescale/imx93-11x11-evk-learn-lvds.dts
    cp arch/arm64/boot/dts/freescale/imx93-11x11-evk-rm67199.dts \
       arch/arm64/boot/dts/freescale/imx93-11x11-evk-learn-hdmi.dts
    cp arch/arm64/boot/dts/freescale/imx93-9x9-qsb-ontat-wvga-panel.dts \
       arch/arm64/boot/dts/freescale/imx93-11x11-evk-learn-rgb.dts
    cp arch/arm64/configs/imx_v8_defconfig \
       arch/arm64/configs/imx93-11x11-evk-learn_defconfig

    注意：
        - 复制后在 learn 目标文件上修改，不改 NXP 原模板文件；
        - 不要把 myir/*.dts 整份 cp 到 freescale/ 后只改文件名；
        - MYIR 参考仓库保持只读，不在其中执行 git mv/删除操作。

###### 4.1.3.3.3 按改动表把 MYIR 板级差异合入 NXP 模板

###### 4.1.3.3.4 基础 DTS：imx93-11x11-evk-learn.dts

        模板：arch/arm64/boot/dts/freescale/imx93-11x11-evk.dts
        参考：~/project/hub/myir-imx-linux 中的
              arch/arm64/boot/dts/myir/myd-lmx9x-11x11.dts
              （MYIR 配方 SRCREV 6d0e8cd9ab1d64e7b8c9ac124c9dd0c233f9642a）

        不要直接把 MYIR 文件整份复制过来。按下面顺序做：
            1) 先用 4.1.3.3.5 看懂 DTS 参数（尤其是 ethosu_mem）；
            2) 按 4.1.3.3.6 改顶层 `/ { ... }` 里的内存/电源/音频/按键；
            3) 按 4.1.3.3.7 改 `&xxx` 外设节点和 `&iomuxc`；
            4) 按 4.1.3.3.8 用 diff 逐项核对。

###### 4.1.3.3.5 先看懂 DTS 参数（以 ethosu_mem 为例）

            NXP 模板原节点（第 42~46 行）：
                ethosu_mem: ethosu_region@C0000000 {
                    compatible = "shared-dma-pool";
                    reusable;
                    reg = <0x0 0xC0000000 0x0 0x10000000>;
                };

            逐项说明：
                ethosu_mem:
                    节点 label（标签），供其它节点引用。例如 ethosu 节点用
                    memory-region = <&ethosu_mem>; 引用它。改地址/大小时
                    label 不要改，否则引用会断开。
                ethosu_region@C0000000:
                    节点名 + unit-address。@ 后面是该节点 reg 的起始地址
                    （十六进制、不带 0x）。改了 reg 起始地址，这个 @ 值
                    也要同步改，否则节点名和 reg 不一致。
                    MYIR 把起始地址改为 0xB0000000，所以节点名改为
                    ethosu_region@B0000000。
                compatible/reusable:
                    声明这是 shared-dma-pool 类型的可复用保留内存；这些是
                    功能属性，不是地址/大小，不要按“地址”去改。
                reg = <0x0 0xC0000000 0x0 0x10000000>:
                    reserved-memory 节点上面声明了
                        #address-cells = <2>;
                        #size-cells = <2>;
                    所以 reg 有 4 个 cell：
                        第1、2个 = 起始地址高32位、低32位
                        第3、4个 = 大小高32位、低32位
                    NXP 的值：
                        reg = <0x0 0xC0000000 0x0 0x10000000>;
                        起始地址 = (0x0 << 32) | 0xC0000000 = 0xC0000000
                        大小     = (0x0 << 32) | 0x10000000 = 0x10000000
                                 = 256 MiB
                    MYIR 的 2G 板级配置改为：
                        reg = <0x0 0xB0000000 0x0 0x08000000>;
                        起始地址 = 0xB0000000
                        大小     = 0x08000000 = 128 MiB
                    对应节点改为：
                        ethosu_mem: ethosu_region@B0000000 {
                            compatible = "shared-dma-pool";
                            reusable;
                            reg = <0x0 0xB0000000 0x0 0x08000000>;
                        };
                    注意：0x10000000 -> 0x08000000 是按 MYIR 内存规划把
                    保留区从 256 MiB 改为 128 MiB，不是随便改；必须保证
                    它不和 CMA、vdev0vring0/1、vdevbuffer、ele_reserved
                    等其它保留区重叠（本文件其它保留区在 0xA4...，不重叠）。
                linux,cma：
                    alloc-ranges = <0 0x80000000 0 0x40000000>;
                        表示在 0x80000000 起 1 GiB 范围内分配 CMA；
                    size = <0 0x10000000>;
                        NXP 默认 256 MiB；MYIR 改为 <0 0x08000000>（128 MiB）。
                no-map / reuse / status：
                    no-map 表示不映射进内核线性映射；reusable 表示可复用；
                    status = "disabled" 关闭节点，不等于删除节点。
                &label { ... }：
                    修改 imx93.dtsi 中已有 SoC 节点，例如 &eqos、&fec、
                    &lpi2c1、&iomuxc；不是新增顶层节点。
                gpios = <&nca9555 0 GPIO_ACTIVE_LOW>：
                    &nca9555 是 GPIO 控制器 label（原理图器件为 NCA9555，
                    compatible 仍用 "nxp,pca9555"），0 是该控制器内的引脚号，
                    GPIO_ACTIVE_LOW 是有效电平标志；
                    用 gpio 还是 gpios、每个参数几个 cell，由具体设备 binding
                    决定，按 MYIR 参考的节点原样使用。
                interrupts / interrupt-parent：
                    中断号、中断控制器、触发类型；换硬件连接时一起改。
                pinctrl-0 = <&pinctrl_xxx>：
                    引用 &iomuxc 里的引脚组；新增外设要同时添加对应 pinctrl，
                    删除外设要清理不再引用的 pinctrl。

###### 4.1.3.3.6 顶层 `/ { ... }` 的具体修改

            1) model（NXP 第 16 行）：
                - model = "NXP i.MX93 11X11 EVK board";
                + model = "NXP i.MX93 11X11 EVK board Learn";
               compatible = "fsl,imx93-11x11-evk", "fsl,imx93"; 保持不变
               （它决定驱动/machine 匹配）。

            2) reserved-memory（NXP 第 29~84 行）：
                只改 linux,cma 和 ethosu_mem 两处，其它 vdev0vring0/1、
                vdevbuffer、ele_reserved 保持 NXP 原值：

                linux,cma:
                -   size = <0 0x10000000>;
                +   size = <0 0x08000000>;

                ethosu_mem（节点名和 reg 一起改）：
                -   ethosu_mem: ethosu_region@C0000000 {
                +   ethosu_mem: ethosu_region@B0000000 {
                        compatible = "shared-dma-pool";
                        reusable;
                -       reg = <0x0 0xC0000000 0x0 0x10000000>;
                +       reg = <0x0 0xB0000000 0x0 0x08000000>;
                    };

                说明：MYIR 参考里的 /* 2GDDR set to ... */ 是注释，不是
                DTS 属性；可以不拷注释，但数值要保持 0xB0000000 /
                0x08000000（CMA 是 0x08000000）。

            3) 顶层电源、时钟、音频、按键 LED：

                这里分成“删除 / 修改 / 新增”三类，行号是 NXP 模板行号。
                不要再按含糊的“调整”去猜，按节点名和下面的前后代码改。

                A. 整块删除的 NXP EVK 节点

                    行号      节点名               删除原因
                    --------  -------------------  ------------------------------------------------
                    93~100    reg_can2_stby        NXP EVK 的 CAN2 standby 控制，MYIR 不用；
                                                      &flexcan2 后面会改为 disabled
                    102~109   reg_vdd_12v          NXP EVK 的 12V 电源，MYIR 不用
                    130~139   backlight_lvds       LVDS 背光移到 lvds 变体里重新定义
                    141~148   reg_m2_pwr           NXP M.2 供电，MYIR 不用
                    150~165   reg_usdhc3_vmmc      NXP SD3/WiFi 供电，MYIR 不用 SD3 WiFi
                    167~170   usdhc3_pwrseq        同上
                    182~189   reg_dvdd_1v2         NXP AP1302 ISP 摄像头供电，MYIR 用 OV5640
                    200~207   reg_avdd_2v8         同上
                    209~216   reg_hmisc_vddio      同上
                    218~232   sound-wm8962         NXP WM8962 声卡，MYIR 改用 SGTL5000

                B. 要修改的已有节点（直接改原节点）

                    B.1 reg_usdhc2_vmmc（118~128）：整块注释掉或删除

                        MYIR 不用这个由 GPIO 控制的 VSD_3V3 稳压。
                        整块保持原注释/删除即可，块内属性不需要逐行修改。
                        （&usdhc2 里引用它的属性在 4.1.3.3.7 第 4) 条单独处理；
                        pinctrl 组改名在 4.1.3.3.7 第 5) 条单独处理。）

                    B.2 reg_audio_pwr（172~180）：注释掉这两行即可

                            gpio = <&adp5585 1 GPIO_ACTIVE_HIGH>;
                            enable-active-high;

                    B.3 reg_vddio_1v8（191~198）：

                        - 注释掉 gpio = <&adp5585_isp 6 GPIO_ACTIVE_HIGH>;
                        - 增加 startup-delay-us = <4000>;
                        - 增加 vin-supply = <&reg_vdd_3v3>;

                    B.4 下面 4 个 NXP 节点保留，只加一行 status = "disabled";

                        节点名           位置
                        ---------------  ----------------------------------------------
                        bt_sco_codec     NXP 原节点（约 234 行）内加 status = "disabled";
                        sound-bt-sco      NXP 原节点（约 240 行）内加 status = "disabled";
                        sound-micfil      NXP 原节点（约 258 行）内加 status = "disabled";
                        sound-xcvr        NXP 原节点（约 276 行）内加 status = "disabled";

                        不要删除这些节点，只禁用；MYIR 不用这些音频通路。

                C. 要新增的顶层节点（放在顶层 `/ { ... }` 内，与其它 regulator 同级）

                    下面是完整节点，直接按代码添加，不要只用属性名拼凑。

                    C.1 稳压器：reg_panel_powr2、reg_5640_powr2、reg_vdd_3v3

                        reg_panel_powr2: regulator-panel {
                            compatible = "regulator-fixed";
                            regulator-name = "panel-power1";
                            regulator-min-microvolt = <3300000>;
                            regulator-max-microvolt = <3300000>;
                            gpios = <&nca9555 0 GPIO_ACTIVE_LOW>;
                            enable-active-high;
                            regulator-boot-on;
                            regulator-always-on;
                        };

                        reg_5640_powr2: regulator-5640 {
                            compatible = "regulator-fixed";
                            regulator-name = "5640-power1";
                            regulator-min-microvolt = <3300000>;
                            regulator-max-microvolt = <3300000>;
                            gpios = <&nca9555 5 GPIO_ACTIVE_HIGH>;
                            enable-active-high;
                            regulator-boot-on;
                            regulator-always-on;
                        };

                        reg_vdd_3v3: regulator-vdd {
                            compatible = "regulator-fixed";
                            regulator-name = "VDD_3V3";
                            regulator-min-microvolt = <3300000>;
                            regulator-max-microvolt = <3300000>;
                            startup-delay-us = <4000>;
                            // enable-active-high;
                        };

                        注意：reg_vref_1v8（NXP 111~116）本身不改，保持 NXP
                        原节点；它被 &adc1 的 vref-supply 和 sgtl5000 的
                        VDDD-supply 引用，处理周围 regulator 时不要误删。

                    C.2 固定时钟：sgtl5000_mclk、mipi_csi_xtal24m

                        sgtl5000_mclk: sgtl5000-mclk {
                            compatible = "fixed-clock";
                            #clock-cells = <0>;
                            clock-frequency = <11289600>;
                        };

                        mipi_csi_xtal24m: mipi_csi_xtal24m {
                            compatible = "fixed-clock";
                            #clock-cells = <0>;
                            clock-frequency = <24000000>;
                            clock-output-names = "xtal_24MHz";
                        };

                    C.3 按键和 LED：gpio-keys、leds

                        gpio-keys {
                            compatible = "gpio-keys";
                            autorepeat;
                            pinctrl-names = "default";
                            pinctrl-0 = <&pinctrl_key>;

                            user: user {
                                label = "GPIO Key USER1";
                                linux,code = <KEY_HOME>;
                                gpios = <&gpio3 26 GPIO_ACTIVE_LOW>;
                            };
                        };

                        leds {
                            compatible = "gpio-leds";
                            status = "okay";

                            led-user {
                                label = "93x:led1";
                                gpios = <&nca9555 10 GPIO_ACTIVE_LOW>;
                                max-brightness = <255>;
                                linux,default-trigger = "heartbeat";
                            };

                            led-sys {
                                label = "93x:led2";
                                pinctrl-names = "default";
                                pinctrl-0 = <&pinctrl_sysled>;
                                gpios = <&gpio3 21 GPIO_ACTIVE_LOW>;
                                linux,default-trigger = "heartbeat";
                            };
                        };

                    C.4 声卡：sound

                        sound {
                            compatible = "simple-audio-card";
                            simple-audio-card,name = "SGTL5000-Card";
                            simple-audio-card,format = "i2s";
                            simple-audio-card,bitclock-master = <&codec_dai>;
                            simple-audio-card,frame-master = <&codec_dai>;
                            simple-audio-card,widgets = "Headphone", "Headphone Jack";
                            simple-audio-card,routing = "Headphone Jack", "HP_OUT";

                            cpu_dai: simple-audio-card,cpu {
                                sound-dai = <&sai1>;
                            };

                            codec_dai: simple-audio-card,codec {
                                sound-dai = <&sgtl5000>;
                                clocks = <&sgtl5000_mclk>;
                            };
                        };

                        说明：
                            - sound 替换被删除的 NXP sound-wm8962 节点；
                            - sgtl5000 节点本身在 4.1.3.3.7 的 &lpi2c1 中添加；
                            - sound 引用的 cpu_dai/codec_dai label 必须与节点内
                              的 label 完全一致；
                            - 所有新节点放在顶层 `/ { ... }` 内，与
                              reg_vref_1v8、reg_audio_pwr 等节点同级。

###### 4.1.3.3.7 `&xxx` 外设节点和 `&iomuxc` 的具体修改

            每一项只做一件事；行号是 NXP 模板行号。

            1) 处理基础 DTS 上的 NXP HDMI 显示节点

                下面这些 NXP 显示节点在模板中删除或整块用 // 注释均可；
                当前 learn 基础 DTS 采用 // 注释保留，只要保证不生效即可。

                1.1 删除/注释整个 &dphy 节点（NXP 306~308）：
                        &dphy {
                            status = "okay";
                        };

                1.2 删除/注释整个 &dsi 节点（NXP 310~322）：
                        包括 ports/port@1/dsi_to_adv7535 整个块。

                1.3 删除/注释 &lpi2c1 里的 adv7535 子节点（NXP 423~435）：
                        即 adv7535: hdmi@3d { ... }; 整块。
                        （HDMI 放 hdmi 变体，基础 DTS 不带 HDMI 桥。）

            2) &lcdif（381~384）：删 assigned-clock-rates，并把 status 改为 disabled

                    - assigned-clock-rates = <445333333>, <148444444>, <400000000>, <133333333>;
                    - status = "okay";
                    + status = "disabled";

                基础 DTS 默认无屏，lcdif 保持 disabled；各显示变体会各自
                重新设置时钟并写 status = "okay"。

            3) &usbotg1：删 port 块，加 extcon

                3.1 删除 NXP 的 port 块：
                        port {
                            usb1_drd_sw: endpoint {
                                remote-endpoint = <&typec1_dr_sw>;
                            };
                        };

                3.2 在 status = "okay"; 后添加这一行：
                        extcon = <&extcon_usbotg1>,<&extcon_usbotg1>;

            4) &usbotg2：整个节点替换为下面的内容

                &usbotg2 {
                    dr_mode = "host";
                    disable-over-current;
                    status = "okay";
                };

                （删除 NXP 的 hnp-disable/srp-disable/adp-disable/
                  usb-role-switch/picophy 属性和 port 块。）

            5) &mipi_csi：不移动、不重复添加

                NXP 模板文件末尾的 &mipi_csi 保持原样即可；不要像 MYIR
                那样再写一份。下面新增的 ov5640 节点会提供 isp_out
                endpoint，正好对应 &mipi_csi 的 port@0。

            6) 网络与 CAN

                6.1 &eqos 里的 ethphy1：整块替换

                    NXP 原块：
                        ethphy1: ethernet-phy@1 {
                            reg = <1>;
                            reset-gpios = <&pcal6524 15 GPIO_ACTIVE_LOW>;
                            reset-assert-us = <10000>;
                            reset-deassert-us = <80000>;
                            realtek,clkout-disable;
                        };

                    改成：
                        ethphy1: ethernet-phy@4 {
                            compatible = "ethernet-phy-ieee802.3-c22";
                            reg = <4>;
                            eee-broken-1000t;
                        };

                6.2 &fec 里的 ethphy2：整块替换

                    NXP 原块：
                        ethphy2: ethernet-phy@2 {
                            reg = <2>;
                            eee-broken-1000t;
                            reset-gpios = <&pcal6524 16 GPIO_ACTIVE_LOW>;
                            reset-assert-us = <10000>;
                            reset-deassert-us = <80000>;
                            realtek,clkout-disable;
                        };

                    改成：
                        ethphy2: ethernet-phy@6 {
                            compatible = "ethernet-phy-ieee802.3-c22";
                            reg = <6>;
                            eee-broken-1000t;
                        };

                6.3 &flexcan2（373~379）：整个节点替换为

                        &flexcan2 {
                            status = "disabled";
                        };

                6.4 新增 &flexcan1 节点：

                        &flexcan1 {
                            pinctrl-names = "default";
                            pinctrl-0 = <&pinctrl_flexcan1>;
                            status = "okay";
                        };

                6.5 &lpm（386~389）：只改 status 一行

                        - status = "okay";
                        + status = "disabled";

            7) I2C 外设

                7.1 &lpi2c1（395~441）

                    7.1.1 在 wm8962@1a 节点的末尾 `};` 前加一行：
                            status = "disabled";

                    7.1.2 新增 rtc 节点：
                            rtc: rtc@32 {
                                compatible = "epson,rx8025t";
                                reg = <0x32>;
                                status = "okay";
                            };

                    7.1.3 新增 eeprom 节点：
                            eeprom: 24c32@50 {
                                compatible = "atmel,24c32";
                                reg = <0x50>;
                                pagesize = <32>;
                            };

                    7.1.4 新增 typec 节点：
                            extcon_usbotg1: typec@3d {
                                compatible = "nxp,ptn5150";
                                reg = <0x3d>;
                                interrupt-parent = <&gpio2>;
                                interrupts = <29 IRQ_TYPE_LEVEL_LOW>;
                                pinctrl-names = "default";
                                pinctrl-0 = <&pinctrl_tyint>;
                                status = "okay";
                            };

                    7.1.5 新增 sgtl5000 节点：
                            sgtl5000: audio-codec@a {
                                compatible = "fsl,sgtl5000";
                                reg = <0xa>;
                                #sound-dai-cells = <0>;
                                clocks = <&sgtl5000_mclk>;
                                VDDA-supply = <&reg_vdd_3v3>;
                                VDDIO-supply = <&reg_vdd_3v3>;
                                VDDD-supply = <&reg_vref_1v8>;
                            };

                    7.1.6 新增 ov5640 节点：
                            ov5640_mipi: ov5640_mipi@3c {
                                compatible = "ovti,ov5640";
                                reg = <0x3c>;
                                status = "okay";
                                pinctrl-names = "default";
                                pinctrl-0 = <&pinctrl_ov5640_gpio>;
                                clocks = <&mipi_csi_xtal24m>;
                                clock-names = "xclk";
                                csi_id = <0>;
                                powerdown-gpios = <&gpio4 28 GPIO_ACTIVE_HIGH>;
                                reset-gpios = <&gpio3 27 GPIO_ACTIVE_LOW>;

                                port {
                                    isp_out: endpoint {
                                        remote-endpoint = <&mipi_csi_in>;
                                        clock-lanes = <0>;
                                        data-lanes = <1 2>;
                                    };
                                };
                            };

                    7.1.7 新增 inertial-meter 节点（放在 &lpi2c1 末尾）：
                            inertial-meter@6a {
                                compatible = "st,lsm6dso";
                                reg = <0x6a>;
                            };
                            （MYIR 参考同样挂在 &lpi2c1 下。）

                7.2 &lpi2c2（443~553）

                    7.2.1 删除整个 pcal6524 节点：
                            pcal6524: gpio@22 { ... };

                    7.2.2 删除 pmic@25 里的这两行：
                            - interrupt-parent = <&pcal6524>;
                            - interrupts = <11 IRQ_TYPE_EDGE_FALLING>;

                    7.2.3 修改 pmic@25/regulators 的电压范围（逐项改）：
                            buck1  regulator-min-microvolt  610000  -> 650000
                            buck1  regulator-max-microvolt  950000  -> 2237500
                            buck2  regulator-max-microvolt  670000  -> 2187500
                            buck4  regulator-min-microvolt  1620000 -> 600000
                            buck5  regulator-min-microvolt  1620000 -> 600000
                            buck6  regulator-min-microvolt  1060000 -> 600000
                            buck6  regulator-max-microvolt  1140000 -> 3400000
                            ldo1   regulator-min-microvolt  1620000 -> 1600000
                            ldo1   regulator-max-microvolt  1980000 -> 3300000
                            ldo4   regulator-max-microvolt  840000  -> 3300000

                    7.2.4 删除整个 adp5585 节点：
                            adp5585: io-expander@34 { ... };

                    7.2.5 新增 NCA9555 GPIO 扩展节点：
                            nca9555: gpio@20 {
                                compatible = "nxp,pca9555";
                                reg = <0x20>;
                                gpio-controller;
                                #gpio-cells = <2>;
                                interrupt-controller;
                                #interrupt-cells = <2>;
                                status = "okay";
                            };

                        说明：
                            - 原理图上的 GPIO 扩展芯片是 NCA9555，节点名/label
                              用 nca9555/gpio@20；
                            - NCA9555 与 PCA9555 兼容，内核 gpio-pca953x 和
                              gpio-pca95xx.yaml 只匹配 "nxp,pca9555"，所以
                              compatible 必须保留 "nxp,pca9555"；
                            - gpio-controller 是绑定必填属性，不能省略；
                            - 不要写 gpio_base = <130>;：它来自 MYIR 旧版私有
                              gpio-at9555.c 的 platform data 用法，当前 6.12
                              内核的 gpio-pca953x DT probe 不解析该属性。

                7.3 &lpi2c3（555~692）：整个节点替换为

                        &lpi2c3 {
                            status = "disabled";
                        };

                （这会同时删除 adp5585_isp/ap1302/ptn5110/ptn5110_2/
                  pcf2131 等 NXP EVK 子节点；&iomuxc 中 pinctrl_lpi2c3
                  也按第 9) 条删除。）

            8) UART / 音频 / SD / 摄像头

                8.1 &lpuart5：只改 status 一行
                        - status = "okay";
                        + status = "disabled";
                   （保留里面 bluetooth 子节点）

                8.2 新增 &lpuart6 节点：
                        &lpuart6 { /* console */
                            pinctrl-names = "default";
                            pinctrl-0 = <&pinctrl_uart6>;
                            status = "okay";
                        };

                8.3 新增 &lpuart3 节点：
                        &lpuart3 {
                            pinctrl-names = "default";
                            pinctrl-0 = <&pinctrl_uart3>;
                            rs485-rx-during-tx;
                            linux,rs485-enabled-at-boot-time;
                            status = "okay";
                        };

                8.4 &sai3：整个节点替换为
                        &sai3 {
                            status = "disabled";
                        };

                8.5 &micfil：只改 status 一行
                        - status = "okay";
                        + status = "disabled";

                8.6 &xcvr：只改 status 一行
                        - status = "okay";
                        + status = "disabled";

                8.7 &usdhc2：只注释这一行
                        - vmmc-supply = <&reg_usdhc2_vmmc>;
                  （cd-gpios 的 00 与 0 等价，保持 NXP 原值即可，不需要改）

                8.8 &usdhc3：整个节点替换为
                        &usdhc3 {
                            status = "disabled";
                        };
                  （NXP 的 pinctrl/usdhc3_pwrseq/wifi_wake_host 等随整块替换
                    一起去掉；对应 pinctrl 组在第 9) 条删除。）

            9) &iomuxc（854~1228）

                9.1 删除下面这些 NXP 不再使用的 pinctrl 组（整块删除）：
                        pinctrl_flexcan2、pinctrl_flexcan2_sleep、
                        pinctrl_lpi2c3、pinctrl_pcal6524、
                        pinctrl_usdhc3、pinctrl_usdhc3_100mhz、
                        pinctrl_usdhc3_200mhz、pinctrl_usdhc3_sleep、
                        pinctrl_usdhc3_wlan、pinctrl_sai3、pinctrl_sai3_sleep

                9.2 改 pinctrl 标签名（节点体不变）：
                        - pinctrl_reg_usdhc2_vmmc: regusdhc2vmmcgrp {
                        + pinctrl_reg_pmic: regusdhc2vmmcgrp {
                  （这个组当前只在被注释的 reg_usdhc2_vmmc 里引用；
                    改标签只是与 MYIR 对齐，不影响当前功能。）

                9.3 新增下面 7 个 pinctrl 组（完整代码）：

                        pinctrl_uart3: pinctrluart3 {
                            fsl,pins = <
                                MX93_PAD_GPIO_IO14__LPUART3_TX 0x57e
                                MX93_PAD_GPIO_IO15__LPUART3_RX 0x57e
                            >;
                        };

                        pinctrl_flexcan1: flexcan1grp {
                            fsl,pins = <
                                MX93_PAD_PDM_BIT_STREAM0__CAN1_RX 0x57e
                                MX93_PAD_PDM_CLK__CAN1_TX 0x57e
                            >;
                        };

                        pinctrl_key: pinctrlkey {
                            fsl,pins = <
                                MX93_PAD_CCM_CLKO1__GPIO3_IO26 0x51e
                            >;
                        };

                        pinctrl_sysled: pinctrlsysled {
                            fsl,pins = <
                                MX93_PAD_SD3_CMD__GPIO3_IO21 0x51e
                            >;
                        };

                        pinctrl_tyint: typecint {
                            fsl,pins = <
                                MX93_PAD_GPIO_IO29__GPIO2_IO29 0x51e
                            >;
                        };

                        pinctrl_uart6: uart6grp {
                            fsl,pins = <
                                MX93_PAD_GPIO_IO04__LPUART6_TX 0x57e
                                MX93_PAD_GPIO_IO05__LPUART6_RX 0x57e
                            >;
                        };

                        pinctrl_ov5640_gpio: pinctrl-ov5640-gpio {
                            fsl,pins = <
                                MX93_PAD_CCM_CLKO2__GPIO3_IO27 0x57e
                                MX93_PAD_CCM_CLKO3__GPIO4_IO28 0x57e
                            >;
                        };

                9.4 其余 NXP 公共 pinctrl 组保持不动；检查上面保留的每个外设
                    所引用的 pinctrl 标签都存在。

###### 4.1.3.3.8 用 diff 逐项核对（不要直接覆盖）

            cd ~/project/hub/linux-imx
            git diff --no-index -- arch/arm64/boot/dts/freescale/imx93-11x11-evk.dts \
                ~/project/hub/myir-imx-linux/arch/arm64/boot/dts/myir/myd-lmx9x-11x11.dts

            合入后确认：
                - 同 4.1.3.3.5 一样，ethosu_mem 节点名 @B0000000、reg
                  <0x0 0xB0000000 0x0 0x08000000>、CMA size <0 0x08000000>
                  三处同步改到；
                - reserved-memory 的 #address-cells/#size-cells 仍为 2/2；
                - 基础 DTS 的 GPIO 扩展节点为 nca9555: gpio@20，含
                  gpio-controller;，全文件无 at9555、无 gpio_base；
                - &lcdif 为 status = "disabled";，基础 DTS 不带显示输出；
                - ethphy2 含 compatible = "ethernet-phy-ieee802.3-c22";；
                - inertial-meter@6a 挂在 &lpi2c1 下；
                - 没有重复的 &mipi_csi、重复 label 或遗留 NXP 专有外设；
                - 三个显示变体均 #include "imx93-11x11-evk-learn.dts"，
                  无 &at9555 残留，全部使用 &nca9555；
                - HDMI 的 hdmi@39 在 &lpi2c2 下，mipi_dsi_bridge1_out
                  端点在 &dsi 下；hdmi@39/ports 单端口会产生一条
                  graph_child_address warning，但 dtc 可正常编译，当前保留；
                - Makefile 已包含 4 个 learn DTB；
                - 用 dtc 编译 4 个 learn DTS 均通过（HDMI 仅上述 warning）；
                - 不修改 NXP 原模板，不带入 MYIR 的空白/注释噪音；
                - 后续编译 kernel 时由 dtc/BitBake 检查无 duplicate label/
                  unit-address 报错。

###### 4.1.3.3.9 显示变体 DTS（lvds / hdmi / rgb）

        三个变体都先 cp 对应的 NXP 模板，然后按下面步骤逐块修改。
        每个步骤只做一件事，删除和新增分开写。三个变体最终都
        #include "imx93-11x11-evk-learn.dts"，并各自覆盖 model；模板中不用
        的 NXP 块可以删除，也可以像当前 learn 文件一样用 // 整块注释保留，
        以不生效为准。

###### 4.1.3.3.10 LVDS：imx93-11x11-evk-learn-lvds.dts

            模板：arch/arm64/boot/dts/freescale/imx93-11x11-evk-boe-wxga-lvds-panel.dts

                cd ~/project/hub/linux-imx
                cp arch/arm64/boot/dts/freescale/imx93-11x11-evk-boe-wxga-lvds-panel.dts \
                   arch/arm64/boot/dts/freescale/imx93-11x11-evk-learn-lvds.dts

            1) 修改 include：
                    - #include "imx93-11x11-evk.dts"
                    + #include "imx93-11x11-evk-learn.dts"

            2) 删除或整块注释下面这些 NXP 模板块（当前 learn 文件采用注释保留）：
                    &adv7535 { ... };
                    &backlight_lvds { ... };
                    &dphy { ... };
                    &dsi { ... };
                    &lpi2c1 { exc80h60: touch@2a { ... }; };
                    &iomuxc 里的 pinctrl_ctp_int 组

            3) 用下面完整内容替换模板顶层 `/ { lvds_panel { ... }; };`：

                    / {
                        model = "NXP i.MX93 11X11 EVK board Learn LVDS";

                        lvds_backlight: lvds_backlight {
                            compatible = "pwm-backlight";
                            pwms = <&tpm4 0 100000 0>;
                            status = "okay";
                            brightness-levels = <0 1 2 3 4 5 6 7 8 9
                                                 10 11 12 13 14 15 16 17 18 19
                                                 20 21 22 23 24 25 26 27 28 29
                                                 30 31 32 33 34 35 36 37 38 39
                                                 40 41 42 43 44 45 46 47 48 49
                                                 50 51 52 53 54 55 56 57 58 59
                                                 60 61 62 63 64 65 66 67 68 69
                                                 70 71 72 73 74 75 76 77 78 79
                                                 80 81 82 83 84 85 86 87 88 89
                                                 90 91 92 93 94 95 96 97 98 99
                                                 100>;
                            default-brightness-level = <80>;
                        };

                        lvds_panel {
                            compatible = "myir,7-inch-lvds";
                            backlight = <&lvds_backlight>;
                            status = "okay";
                            port {
                                panel_lvds_in: endpoint {
                                    remote-endpoint = <&lvds_out>;
                                };
                            };
                        };
                    };

            4) 删除模板里的 &lcdif 块，替换为：

                    &lcdif {
                        assigned-clock-rates = <498000000>, <71142857>, <400000000>, <133333333>;
                        status = "okay";
                    };

            5) 新增 &tpm4 节点：

                    &tpm4 {
                        status = "okay";
                    };

            6) 保留模板里的 &ldb 和 &ldb_phy 两个块不变。

            7) 新增触摸节点（放到 &lpi2c2 内）：

                    &lpi2c2 {
                        edt-ft5x06-1@38 {
                            compatible = "edt,edt-ft5406";
                            reg = <0x38>;
                            pinctrl-names = "default";
                            pinctrl-0 = <&lvds1_tpcs_pins>;
                            interrupt-parent = <&gpio3>;
                            interrupts = <25 IRQ_TYPE_EDGE_FALLING>;
                            reset-gpios = <&nca9555 7 GPIO_ACTIVE_LOW>;
                            touchscreen-size-x = <1024>;
                            touchscreen-size-y = <600>;
                            status = "okay";
                        };
                    };

            8) 在 &iomuxc 里新增：

                    lvds1_tpcs_pins: lvds1tpcspins {
                        fsl,pins = <
                            MX93_PAD_SD3_DATA3__GPIO3_IO25 0x0000057E
                        >;
                    };

###### 4.1.3.3.11 HDMI：imx93-11x11-evk-learn-hdmi.dts

            模板：arch/arm64/boot/dts/freescale/imx93-11x11-evk-rm67199.dts

                cd ~/project/hub/linux-imx
                cp arch/arm64/boot/dts/freescale/imx93-11x11-evk-rm67199.dts \
                   arch/arm64/boot/dts/freescale/imx93-11x11-evk-learn-hdmi.dts

            1) 修改 include：
                    - #include "imx93-11x11-evk.dts"
                    + #include "imx93-11x11-evk-learn.dts"

            2) 删除或整块注释模板里的这些 NXP 块（当前 learn 文件采用注释保留）：
                    &adv7535 { ... };
                    /delete-node/ &dsi_to_adv7535;
                    /delete-node/ &adv7535_to_dsi;
                    &dsi { panel@0 { ... }; ports { ... }; };
                    &lpi2c1 { touchscreen@14 { ... }; };

            3) 新增顶层 model：

                    / {
                        model = "NXP i.MX93 11X11 EVK board Learn HDMI";
                    };

            4) 用下面内容替换模板 &lcdif 块：

                    &lcdif {
                        status = "okay";
                        assigned-clock-rates = <445333333>, <148444444>, <400000000>, <133333333>;
                    };

            5) 新增 &dphy 节点：

                    &dphy {
                        status = "okay";
                    };

            6) 新增 &dsi 节点：

                    &dsi {
                        status = "okay";

                        ports {
                            #address-cells = <1>;
                            #size-cells = <0>;

                            hdmi: port@1 {
                                reg = <1>;

                                mipi_dsi_bridge1_out: endpoint {
                                    remote-endpoint = <&lt9611_1_in>;
                                };
                            };
                        };
                    };

            7) 新增 LT9611 HDMI 桥节点（放到 &lpi2c2 内）：

                    &lpi2c2 {
                        status = "okay";

                        hdmi@39 {
                            compatible = "myir,lt9611";
                            pinctrl-names = "default";
                            pinctrl-0 = <&pinctrl_lt9611>;
                            vdd-supply = <&reg_vddio_1v8>;
                            vcc-supply = <&reg_vdd_3v3>;
                            reg = <0x39>;
                            reset-gpios = <&nca9555 9 GPIO_ACTIVE_HIGH>;
                            enable-gpios = <&nca9555 13 GPIO_ACTIVE_HIGH>;
                            interrupts-extended = <&gpio3 23 IRQ_TYPE_EDGE_FALLING>;
                            status = "okay";

                            ports {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                hdmi_disp: port@0 {
                                    reg = <0>;

                                    lt9611_1_in: endpoint {
                                        remote-endpoint = <&mipi_dsi_bridge1_out>;
                                    };
                                };
                            };
                        };
                    };

                说明：hdmi@39 只有一个 port@0，dtc 会给出
                graph_child_address warning（#address-cells/#size-cells
                not necessary），但可正常编译，当前保留不改。

            8) 在 &iomuxc 里新增：

                    pinctrl_lt9611: pinctrl9611 {
                        fsl,pins = <
                            MX93_PAD_SD3_DATA1__GPIO3_IO23 0x0000057E
                        >;
                    };

###### 4.1.3.3.12 RGB：imx93-11x11-evk-learn-rgb.dts

            模板：arch/arm64/boot/dts/freescale/imx93-9x9-qsb-ontat-wvga-panel.dts

                cd ~/project/hub/linux-imx
                cp arch/arm64/boot/dts/freescale/imx93-9x9-qsb-ontat-wvga-panel.dts \
                   arch/arm64/boot/dts/freescale/imx93-11x11-evk-learn-rgb.dts

            1) 修改 include：
                    - #include "imx93-9x9-qsb.dts"
                    + #include "imx93-11x11-evk-learn.dts"

            2) 删除或整块注释模板里的顶层 backlight/panel 块：
                    / { backlight: backlight { ... }; panel: panel { ... }; };
               （当前 learn 文件采用注释保留。）

            3) 删除或注释模板里的 &sai3 { status = "disabled"; };
               （当前 learn 文件采用注释保留。）

            4) 新增顶层 `/ { ... }` 块（当前 learn 文件保留的 NXP 旧 backlight/
               panel 注释块不生效，可删除或保留注释）：

                    / {
                        model = "NXP i.MX93 11X11 EVK board Learn RGB";

                        panel {
                            compatible = "myirtft_panel_7inch";
                            power-supply = <&reg_vdd_3v3>;
                            enable-gpios = <&gpio1 10 GPIO_ACTIVE_HIGH>;

                            port {
                                panel_in: endpoint {
                                    remote-endpoint = <&display_out>;
                                };
                            };
                        };
                    };

            5) 用下面内容替换模板 &lcdif 块：

                    &lcdif {
                        status = "okay";
                        assigned-clock-rates = <445333333>, <148444444>, <400000000>, <133333333>;
                    };

            6) 删除模板里的 &media_blk_ctrl 块，改为新增 &mediamix：

                    &mediamix {
                        status = "okay";
                    };

            7) 用下面内容替换模板 &parallel_disp_fmt 块（不设置
               fsl,interface-pix-fmt；当前 learn 文件以注释保留旧属性）：

                    &parallel_disp_fmt {
                        pinctrl-names = "default";
                        pinctrl-0 = <&pinctrl_lcdif>;
                        status = "okay";

                        ports {
                            port@1 {
                                reg = <1>;

                                display_out: endpoint {
                                    remote-endpoint = <&panel_in>;
                                };
                            };
                        };
                    };

            8) 新增 RGB 触摸节点（放到 &lpi2c2 内）：

                    &lpi2c2 {
                        edt-ft5x06-1@38 {
                            compatible = "edt,edt-ft5406";
                            reg = <0x38>;
                            pinctrl-names = "default";
                            pinctrl-0 = <&rgb_tpcs_pins>;
                            interrupt-parent = <&gpio2>;
                            interrupts = <28 IRQ_TYPE_EDGE_FALLING>;
                            reset-gpios = <&nca9555 2 GPIO_ACTIVE_LOW>;
                            touchscreen-size-x = <1024>;
                            touchscreen-size-y = <600>;
                            status = "okay";
                        };
                    };

            9) 在 &iomuxc 里新增：

                    rgb_tpcs_pins: rgbtpcspins {
                        fsl,pins = <
                            MX93_PAD_GPIO_IO28__GPIO2_IO28 0x0000051E
                        >;
                    };

                    pinctrl_lcdif: lcdifgrp {
                        fsl,pins = <
                            MX93_PAD_GPIO_IO00__MEDIAMIX_DISP_CLK       0x31e
                            MX93_PAD_GPIO_IO01__MEDIAMIX_DISP_DE        0x31e
                            MX93_PAD_GPIO_IO02__MEDIAMIX_DISP_VSYNC     0x31e
                            MX93_PAD_GPIO_IO03__MEDIAMIX_DISP_HSYNC     0x31e
                            MX93_PAD_GPIO_IO04__MEDIAMIX_DISP_DATA00    0x31e
                            MX93_PAD_GPIO_IO05__MEDIAMIX_DISP_DATA01    0x31e
                            MX93_PAD_GPIO_IO06__MEDIAMIX_DISP_DATA02    0x31e
                            MX93_PAD_GPIO_IO07__MEDIAMIX_DISP_DATA03    0x31e
                            MX93_PAD_GPIO_IO08__MEDIAMIX_DISP_DATA04    0x31e
                            MX93_PAD_GPIO_IO09__MEDIAMIX_DISP_DATA05    0x31e
                            MX93_PAD_GPIO_IO10__MEDIAMIX_DISP_DATA06    0x31e
                            MX93_PAD_GPIO_IO11__MEDIAMIX_DISP_DATA07    0x31e
                            MX93_PAD_GPIO_IO12__MEDIAMIX_DISP_DATA08    0x31e
                            MX93_PAD_GPIO_IO13__MEDIAMIX_DISP_DATA09    0x31e
                            MX93_PAD_GPIO_IO14__MEDIAMIX_DISP_DATA10    0x31e
                            MX93_PAD_GPIO_IO15__MEDIAMIX_DISP_DATA11    0x31e
                            MX93_PAD_GPIO_IO16__MEDIAMIX_DISP_DATA12    0x31e
                            MX93_PAD_GPIO_IO17__MEDIAMIX_DISP_DATA13    0x31e
                            MX93_PAD_GPIO_IO18__MEDIAMIX_DISP_DATA14    0x31e
                            MX93_PAD_GPIO_IO19__MEDIAMIX_DISP_DATA15    0x31e
                            MX93_PAD_GPIO_IO20__MEDIAMIX_DISP_DATA16    0x31e
                            MX93_PAD_GPIO_IO21__MEDIAMIX_DISP_DATA17    0x31e
                            MX93_PAD_GPIO_IO22__MEDIAMIX_DISP_DATA18    0x0000051E
                            MX93_PAD_GPIO_IO23__MEDIAMIX_DISP_DATA19    0x0000051E
                            MX93_PAD_GPIO_IO24__MEDIAMIX_DISP_DATA20    0x0000051E
                            MX93_PAD_GPIO_IO25__MEDIAMIX_DISP_DATA21    0x0000051E
                            MX93_PAD_GPIO_IO26__MEDIAMIX_DISP_DATA22    0x0000051E
                            MX93_PAD_GPIO_IO27__MEDIAMIX_DISP_DATA23    0x0000051E
                        >;
                    };

            10) 新增引脚冲突处理（放在文件末尾）：

                    &lpuart6 {
                        status = "disabled";
                    };

                    &lpuart3 {
                        status = "disabled";
                    };

###### 4.1.3.3.13 Kernel 原生配置修改（最小系统阶段）

        模板：arch/arm64/configs/imx_v8_defconfig
        MYIR 参考：arch/arm64/configs/myd-lmx9x-11x11_defconfig（只读）

        本节目录只保留 NXP/内核原生配置的改动；MYIR 私有驱动需要的配置项
        移到 4.1.5 对应外设驱动章节，不在 4.1.3.3.13 提前写入。

        最小系统阶段原则：
        1) 基础系统使用基础 DTB imx93-11x11-evk-learn.dtb；
        2) 原生配置尽量用新增/修改/注释表达，不做大段删除；
        3) 内核本来已有但最小系统当前没用到的原生配置（如
           CONFIG_TOUCHSCREEN_EDT_FT5X06=m、NXP RTC_DRV_* 列表）保持 NXP
           原值不动，等后续外设/功能章节验证需要时再改；
        4) =m/=y 的最终取值以
           learn/sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk-learn.conf
           对应基础 DTB 的 bring-up 验证为准。

        cp 后相对 imx_v8_defconfig 的改动表（仅原生配置）：

            行/位置       操作      内容
            ------------  --------  -----------------------------------------------------
            第 1073 行    修改      CONFIG_TRUSTED_KEYS=m -> =y；
            第 1075 行    修改      # CONFIG_TRUSTED_KEYS_TEE is not set -> =y
            文件末尾      添加 1 行 CONFIG_TEE_CRYPTO=y
            (第 1155 行后)  （MYIR 的 QMI_WWAN/GPIO_SYSFS/EXPERT/PPP*/
                            PPPOE*/SLHC 随 ppp-quectel 清理已删除）

        说明：CONFIG_BLK_DEV_DM=m 已在 imx_v8_defconfig 第 269 行存在，
        不再在文件末尾重复追加。

        另：关闭固件用户态 fallback（解决启动时 regulatory.db 阻塞）：
            CONFIG_FW_LOADER_USER_HELPER=y
            -CONFIG_FW_LOADER_USER_HELPER_FALLBACK=y
            +# CONFIG_FW_LOADER_USER_HELPER_FALLBACK is not set
        原因：cfg80211 在 late_initcall 请求 regulatory.db 时根文件系统尚未
        挂载，fallback=y 会等待 sysfs fallback 约 60 秒；wifi-config-learn 的
        learn-wifi-regdom.service 在启动早期执行 iw reg reload，若此时请求
        未结束会阻塞 wpa_supplicant/network.target/systemd-user-sessions，
        最终让串口登录延迟到 60 秒以后。关闭 fallback 后早期请求立即失败，
        开机后 learn-wifi-regdom.service 再从 /lib/firmware/regulatory.db
        同步加载并设置 CN 国家码。

        已移出 4.1.3.3.13、在 4.1.5 对应章节追加的配置：
            - CONFIG_DRM_LT9611=y                     -> 4.1.5.1 显示驱动
            - CONFIG_TOUCHSCREEN_EDT_FT5X06=m -> =y   -> 4.1.5.1 显示/触摸
            - CONFIG_RTC_DRV_RX8025T=y                -> 4.1.5.2 RTC
            - CONFIG_RTL8733BU=m、CFG80211/MAC80211  -> 4.1.5.3 WiFi
            - CONFIG_CUSTOMER_LOGO_LINUX_CLUT224=y    -> 4.1.5.4 可选 Logo

        说明：不要添加 CONFIG_GPIO_AT9555=y。MYIR 6.1/6.6 分支曾有私有
        gpio-at9555.c（匹配 "analogtek,at9555" 并解析 gpio_base），但 6.12.49
        已删除该驱动和 Kconfig 符号；myd-lmx9x-11x11_defconfig 里的
        CONFIG_GPIO_AT9555=y 是从旧分支继承的无效项。NCA9555 与 PCA9555 兼容，
        直接使用 imx_v8_defconfig 已有的 CONFIG_GPIO_PCA953X=y 和
        CONFIG_GPIO_PCA953X_IRQ=y 即可，不要用 CONFIG_GPIO_AT9555 占据配置。

        最小 unified diff（仅原生配置）：

            --- arch/arm64/configs/imx_v8_defconfig
            +++ arch/arm64/configs/imx93-11x11-evk-learn_defconfig
            @@ -1070,9 +1070,9 @@
             CONFIG_9P_FS=y
             CONFIG_NLS_CODEPAGE_437=y
             CONFIG_NLS_ISO8859_1=y
            -CONFIG_TRUSTED_KEYS=m
            +CONFIG_TRUSTED_KEYS=y
             # CONFIG_TRUSTED_KEYS_TPM is not set
            -# CONFIG_TRUSTED_KEYS_TEE is not set
            +CONFIG_TRUSTED_KEYS_TEE=y
             CONFIG_SECURITY=y
             CONFIG_CRYPTO_USER=y
             CONFIG_CRYPTO_TEST=m
            @@ -1153,3 +1153,4 @@
             CONFIG_CORESIGHT_CPU_DEBUG=m
             CONFIG_CORESIGHT_CTI=m
             CONFIG_MEMTEST=y
            +CONFIG_TEE_CRYPTO=y

        说明：MYIR 原追加的 PPP/QMI/QMI_WWAN、GPIO_SYSFS、EXPERT、
        PPPOE/SLHC 等配置已随 ppp-quectel recipe 清理删除；仅保留
        CONFIG_TEE_CRYPTO=y（OP-TEE 加密卸载，按需保留，当前不动）。

###### 4.1.3.3.14 CPU 热保护温度阈值（在 board DTS 中覆盖）

        MYIR 的 arch/arm64/boot/dts/myir/imx93.dtsi 与 NXP
        arch/arm64/boot/dts/freescale/imx93.dtsi 只差 CPU 热保护两个
        温度阈值（cpu_alert 80000 -> 90000，cpu_crit 90000 -> 115000）。
        不要复制整份 dtsi，也不要修改公共 freescale/imx93.dtsi。

        直接在已提交的 imx93-11x11-evk-learn.dts 顶层（根节点 `/ { ... };`
        之外）用 imx93.dtsi 已定义的 label 覆盖：

            &cpu_alert {
                temperature = <90000>;
            };

            &cpu_crit {
                temperature = <115000>;
            };

        说明：
            - 这两个 label 由 imx93.dtsi 全局定义，board DTS 可直接按 label
              覆盖；
            - 三个显示变体都 include imx93-11x11-evk-learn.dts，会自动继承；
            - hysteresis/type 以及 cooling-maps 里的 trip 引用保持不变；
            - 已验证 dtc 编译通过，反编译确认 cpu-alert=90000、
              cpu-crit=115000；
            - 如果首次同步决定保持 NXP 默认 80000/90000，则不要加这两段
              覆盖，并在提交说明中记录该决定。

###### 4.1.3.3.15 Makefile 引用修改

    在 arch/arm64/boot/dts/freescale/Makefile 的已有
    imx93-11x11-evk.dtb 块（约第 482 行）附近增加 4 行：

        dtb-$(CONFIG_ARCH_MXC) += imx93-11x11-evk-learn.dtb \
                                  imx93-11x11-evk-learn-hdmi.dtb \
                                  imx93-11x11-evk-learn-lvds.dtb \
                                  imx93-11x11-evk-learn-rgb.dtb

    说明：
        - 不要删除或修改 NXP 原 imx93-11x11-evk 系列条目；
        - 不需要改 arch/arm64/boot/dts/Makefile；
        - MYIR 参考树里的 arch/arm64/boot/dts/myir/ 和
          myir/Makefile 是只读参考，不在 NXP fork 中创建/删除它们。

##### 4.1.3.4 检查 diff、commit；有实际提交后再 push

        cd ~/project/hub/linux-imx
        git status --short
        git diff --stat
        git add -A
        git commit -m "learn: add imx93-11x11-evk-learn kernel support"
        git log --oneline lf-6.12.y..HEAD      # 必须至少有一条实际提交
        git push -u origin lf-6.12.y-learn
        git rev-parse HEAD

    把最后一条命令输出的 40 位提交号记录下来，4.1.3.5 固定 SRCREV 要填它。
    再次强调：没有实际修改就不要 commit/push；不要推送空 -learn 分支。

##### 4.1.3.5 写 meta-learn 的 linux-imx_6.12.bbappend

新增文件：
    learn/sources/meta-imx/meta-learn/recipes-kernel/linux/linux-imx_6.12.bbappend

注意（必须先完成 2.1.2 的 BBMASK）：
    meta-freescale 也有一个旧版 linux-imx_6.12.bb（LINUX_VERSION 6.12.20），
    和 meta-imx-bsp 的 linux-imx_6.12.bb（LINUX_VERSION 6.12.49）同名；
    旧 recipe require meta-freescale 的 linux-imx.inc，SRC_URI 写死
    git://github.com/nxp-imx/linux-imx;protocol=https;branch=${SRCBRANCH}，
    不使用 LINUX_IMX_SRC。
    如果 2.1.2 的 meta-learn/conf/layer.conf 没有：
        BBMASK:append = " meta-freescale/recipes-kernel/linux/linux-imx_6.12.bb"
    则 bbappend 改 SRCBRANCH 后，BitBake 解析旧 recipe 会报：
        FetchError: Unable to resolve 'lf-6.12.y-learn' in upstream git
        repository in git ls-remote output for github.com/nxp-imx/linux-imx
    屏蔽旧 recipe 后，linux-imx_6.12.bbappend 只作用于 meta-imx-bsp 的
    linux-imx_6.12.bb。

分开发阶段和稳定后两个版本；两个版本写入同一个 bbappend 文件，稳定后版本
会覆盖开发阶段版本。

###### 4.1.3.5.1 开发阶段创建命令（使用本地 hub/linux-imx 的 lf-6.12.y-learn 分支 + AUTOREV）

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-kernel/linux
    cat > sources/meta-imx/meta-learn/recipes-kernel/linux/linux-imx_6.12.bbappend <<'LEARN_EOF'
    # 开发阶段：使用本地 hub/linux-imx 的 lf-6.12.y-learn 分支
    LINUX_IMX_SRC = "git://${HOME}/project/hub/linux-imx;protocol=file;branch=${SRCBRANCH}"
    SRCBRANCH = "lf-6.12.y-learn"
    SRCREV = "${AUTOREV}"
    IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"

    # 仅开发阶段使用 AUTOREV；稳定后必须改成远端 URL + 固定 SRCREV
    LEARN_EOF

   开发阶段注意：
       - hub/linux-imx 里的修改必须 commit 到 lf-6.12.y-learn 分支才会被
         BitBake 拉取，未提交修改/未跟踪文件不会进入构建；
       - 如果提交后仍使用旧源码，执行：
             cd ~/project/learn
             . setup-environment build-learn
             bitbake -c clean linux-imx
       - 不要把带本地路径和 AUTOREV 的版本作为最终提交/发布。

###### 4.1.3.5.2 稳定后创建命令（推到 fourworld fork 后，改用远端 URL + 固定 SRCREV）

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-kernel/linux
    cat > sources/meta-imx/meta-learn/recipes-kernel/linux/linux-imx_6.12.bbappend <<'LEARN_EOF'
    # 稳定后：使用你自己 fork 的 kernel 源码和由 KERNEL_DEVICETREE_BASENAME 派生的 defconfig
    LINUX_IMX_SRC = "git://github.com/fourworld/linux-imx.git;protocol=https;branch=${SRCBRANCH}"
    SRCBRANCH = "lf-6.12.y-learn"
    # 下面引号里必须填 4.1.3.4 中 cd ~/project/hub/linux-imx && git rev-parse HEAD 的输出
    SRCREV = "<粘贴 kernel fork 的 40 位提交号>"
    IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"

    # 稳定后不要启用 AUTOREV，可复现构建必须固定 SRCREV
    LEARN_EOF

逐行说明：
    1) LINUX_IMX_SRC = ...
       bbappend 在官方 recipe 之后解析，强赋值覆盖官方 `?=` 默认值。
       官方 `SRC_URI = "${LINUX_IMX_SRC}"` 延迟展开，所以最终 SRC_URI 会
       变成你 fork 的地址；不需要在 append 里重复写 SRC_URI。
       如果你的 GitHub 账号/仓库名不是 fourworld/linux-imx，改这一行，
       并保证与 4.1.3.1 的 clone 地址一致。
    2) SRCBRANCH/SRCREV：覆盖官方 lf-6.12.y/df24f... 为 4.1.3.2/4.1.3.4 的
       lf-6.12.y-learn 分支和实际提交号。
       同时新增 linux-imx-headers_6.12.bbappend，让 linux-imx-headers 也使用
       本地 hub/linux-imx，避免单独从 GitHub 全量 clone 内核仓库：
           meta-learn/recipes-kernel/linux/linux-imx-headers_6.12.bbappend
           LINUX_IMX_SRC = "git://${HOME}/project/hub/linux-imx;protocol=file;branch=${SRCBRANCH}"
           SRCBRANCH = "lf-6.12.y-learn"
           SRCREV = "${AUTOREV}"
       该文件依赖 2.1.2 中对 meta-freescale 旧版
       linux-imx-headers_6.12.bb 的 BBMASK。
       - 开发阶段：LINUX_IMX_SRC 指向本地 hub/linux-imx（protocol=file），
         SRCREV="${AUTOREV}" 自动跟随本地分支 HEAD；每次源码修改都必须在
         hub/linux-imx 中 commit 后才会被构建使用；
       - 稳定后：LINUX_IMX_SRC 改为 fourworld/linux-imx 远端地址，并把
         <粘贴...> 替换成 push 后 git rev-parse HEAD 的 40 位结果，不能原样
         保留尖括号占位符；
       官方 `KBRANCH = "${SRCBRANCH}"` 也会跟着变成 lf-6.12.y-learn。
    3) IMX_KERNEL_CONFIG_AARCH64 = "${KERNEL_DEVICETREE_BASENAME}_defconfig"
       这是必须在 bbappend 里再写一次的原因：官方 recipe 第 48 行是强赋值
       `= "imx_v8_defconfig"`，machine conf 里的同名赋值会被它覆盖；
       只有 bbappend 在 recipe 之后再次强赋值，最终 KBUILD_DEFCONFIG:mx9-nxp-bsp
       和 do_copy_defconfig 用的才是 imx93-11x11-evk-learn_defconfig。
    4) 不写 IMX_KERNEL_CONFIG_AARCH32：imx93 走 AARCH64 分支，官方值
       imx_v7_defconfig 保留即可；写了也只是冗余。
    5) 如以后需要给 kernel 源码加 patch：把 patch 放到
       meta-learn/recipes-kernel/linux/files/，在 bbappend 加
       FILESEXTRAPATHS:prepend 与 SRC_URI:append；不要改官方 recipe。

#### 4.1.4 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e linux-imx | grep -E '^FILE=|^PV='
    bitbake -e virtual/kernel | grep -E '^(LINUX_IMX_SRC|SRC_URI|SRCREV|SRCBRANCH|KBRANCH)='
    bitbake -e virtual/kernel | grep -E '^IMX_KERNEL_CONFIG_AARCH64=|^KBUILD_DEFCONFIG'

    git -C ~/project/hub/linux-imx rev-parse HEAD   # 与上面 SRCREV 应为同一个 40 位提交号

期望（关键行；<项目路径> 指 learn 工作区根目录，如 ~/project/learn；
bitbake -e 的 FILE 实际输出为绝对路径，前缀随电脑/工作区位置变化）：
    FILE="/<项目路径>/sources/meta-imx/meta-imx-bsp/recipes-kernel/linux/linux-imx_6.12.bb"
    PV="6.12.49+git"
    LINUX_IMX_SRC="git://github.com/fourworld/linux-imx.git;protocol=https;branch=lf-6.12.y-learn"
    SRC_URI="git://github.com/fourworld/linux-imx.git;protocol=https;branch=lf-6.12.y-learn"
    SRCREV="<等于 git -C ~/project/hub/linux-imx rev-parse HEAD 的输出>"
    SRCBRANCH="lf-6.12.y-learn"
    IMX_KERNEL_CONFIG_AARCH64="imx93-11x11-evk-learn_defconfig"

开发阶段使用本地 AUTOREV 时，上面的 LINUX_IMX_SRC/SRC_URI 期望改为：
    LINUX_IMX_SRC="git://${HOME}/project/hub/linux-imx;protocol=file;branch=lf-6.12.y-learn"
结果应指向本地 hub/linux-imx 的 lf-6.12.y-learn 分支最新提交（可结合构建日志
或 bitbake -e 确认）；稳定后必须切回上面的远端 URL + 固定 SRCREV。

注意：如果 SRC_URI 仍是 nxp-imx/linux-imx.git，说明 bbappend 没被找到；
检查文件名是否为 linux-imx_6.12.bbappend、是否放在 meta-learn/recipes-kernel/linux/、
meta-learn 是否在 BBLAYERS 中。

如果报 FetchError 找不到 lf-6.12.y-learn（github.com/nxp-imx/linux-imx），
或者 FILE= 指向 meta-freescale/recipes-kernel/linux/linux-imx_6.12.bb，
检查 meta-learn/conf/layer.conf 是否包含：
    BBMASK:append = " meta-freescale/recipes-kernel/linux/linux-imx_6.12.bb"
（必须是 BBMASK:append，不能是 BBMASK +=，原因见 2.1.2。）

    本节流程：只读检查仓库 → 真要改源码时才建本地 lf-6.12.y-learn（不 push）→ 复制 NXP 模板并按改动表合入 MYIR 差异 → commit → 有实际提交后才 push → 写 bbappend → 验证。


#### 4.1.5 私有外设驱动移植（最小系统之后逐项进行）

    本节承接 4.1.3：基础/显示变体 DTS 已经写好并提交。最小系统阶段只使用
    imx93-11x11-evk-learn.dtb 和 4.1.3.3.13 的原生配置；以下私有驱动按节逐项移植，
    每节对应一个功能、一个独立 commit，完成一项、验证一项，不要混在一个
    提交里。

    通用要求：
        - 先判断 NXP/内核是否已有驱动，优先使用已有驱动；私有驱动只作为
          增量提交到 lf-6.12.y-learn；
        - ~/project/hub/myir-imx-linux 只读参考，不要在其中修改或 push；
        - 每节只把自己对应的 defconfig 行追加到
          arch/arm64/configs/imx93-11x11-evk-learn_defconfig；
        - 每节完成后按 4.1.4 确认 SRCREV/bbappend，重新构建 kernel/DTB；
        - 最终 =m/=y 取值和上板结果以
          learn/sources/meta-freescale/conf/machine/imx93-11x11-lpddr4x-evk-learn.conf
          对应基础 DTB/显示变体的 bring-up 验证为准。

##### 4.1.5.1 显示驱动（默认 MYIR LT9611 方案，NXP lontium 作为备选）

        本节的源码和配置默认只服务显示变体；最小系统阶段不启用。
        DTS 已在 4.1.3.3.9 写好：
            imx93-11x11-evk-learn-hdmi.dts（compatible = "myir,lt9611"）
            imx93-11x11-evk-learn-lvds.dts（compatible = "myir,7-inch-lvds"）
            imx93-11x11-evk-learn-rgb.dts（compatible = "myirtft_panel_7inch"）

        A. LT9611：默认接收 MYIR 方案，二选一，不能同时混用

           方案 A1（默认）：接收 MYIR drivers/gpu/drm/bridge/lt9611.c
               - 新增文件：drivers/gpu/drm/bridge/lt9611.c
               - drivers/gpu/drm/bridge/Kconfig 增加：
                     config DRM_LT9611
                            tristate "LT9611 DSI/HDMI bridge"
                            depends on OF
                            select DRM_PANEL_BRIDGE
                            select DRM_KMS_HELPER
                            select DRM_MIPI_DSI
                            select REGMAP_I2C
               - drivers/gpu/drm/bridge/Makefile 增加：
                     obj-$(CONFIG_DRM_LT9611) += lt9611.o
               - defconfig 追加：
                     CONFIG_DRM_LT9611=y
               - 注意事项：MYIR 的 lt9611.c 中 lt9611_gpio_init()/
                 lt9611_regulator_init() 调用在 probe 里是注释状态；
                 DTS 里的 reset-gpios/enable-gpios 实际未由该驱动控制。
                 验证 HDMI 时先确认硬件电平/供电，后续如需要单独提交修复。

           方案 A2（备选）：改用 NXP 已有的 lontium-lt9611.c
               - NXP 已有 drivers/gpu/drm/bridge/lontium-lt9611.c 和
                 Documentation/devicetree/bindings/display/bridge/lontium,lt9611.yaml，
                 imx_v8_defconfig 已有 CONFIG_DRM_LONTIUM_LT9611=m。
               - 如采用该方案，需要修改 DTS：
                     compatible 改为 "lontium,lt9611"；
                     增加 port@2（HDMI 输出 next bridge/connector），因为
                     lt9611_parse_dt() 会调用
                     drm_of_find_panel_or_bridge(dev->of_node, 2, -1, ...)；
                     单 DSI 输入时 mode_valid 会拒绝 hdisplay > 2000
                     （2K/4K 不支持，需要另行修改驱动）。
               - defconfig 追加/修改：
                     CONFIG_DRM_LONTIUM_LT9611=y
               - 该方案不新增 MYIR lt9611.c，但需要额外的 DTS 端口改造。

        B. 7 寸面板：修改 drivers/gpu/drm/panel/panel-simple.c

            增加两组 panel_desc 和 platform_of_match 项（参考 MYIR 6.12.49）：
                myir_tft_7inch_mode / myir_tft_7inch
                    compatible = "myirtft_panel_7inch"（RGB 800x480）
                myir_7_inch_lvds_mode / myir_7_inch_lvds
                    compatible = "myir,7-inch-lvds"（LVDS 1025x600）
            只合入与这两个面板有关的增量，不要带入无关空白修改。
            CONFIG_DRM_PANEL_SIMPLE=y 已在 NXP imx_v8_defconfig 中，无需新增。

        C. 触摸：到本节做 LVDS/RGB 触摸验证时再修改原生配置

            4.1.3.3.13 阶段保持 NXP 默认 CONFIG_TOUCHSCREEN_EDT_FT5X06=m 不动；
            在本节改为 =y：
                - defconfig 修改：
                      CONFIG_TOUCHSCREEN_EDT_FT5X06=m -> =y
            DTS 触摸节点（edt,edt-ft5406）已经写在 lvds/rgb 变体中。

        验证：
            - dtc 编译 4 个 learn DTS 通过；
            - 构建 kernel 后，确认 DTB 中有对应 compatible，上板后将
              CONFIG_DEFAULT_FDT_FILE（或 U-Boot 环境 fdtfile）从最小系统阶段的
              imx93-11x11-evk-learn.dtb 切换到对应显示变体 DTB 启动；
            - dmesg 确认 LT9611/panel/edt-ft5x06 探测成功，HDMI/LVDS/RGB
              显示和触摸正常；
            - 建议分开提交：LT9611 驱动、panel-simple 面板、触摸配置各一个
              commit，便于回退和定位。

##### 4.1.5.2 RX-8025T RTC 驱动

        NXP 6.12 的 drivers/rtc/rtc-rx8025.c 只支持 RX-8025SA/NB（寄存器
        地址编号 << 4）；RX-8025T 使用 << 0，需要单独支持。
        DTS 已在基础 DTS 中：
            rtc: rtc@32 {
                compatible = "epson,rx8025t";
                reg = <0x32>;
                status = "okay";
            };

        默认方案：移植 MYIR 独立驱动
            - 新增 drivers/rtc/rtc-rx8025t.c（415 行，compatible =
              "epson,rx8025t"）；
            - drivers/rtc/Kconfig 增加 config RTC_DRV_RX8025T；
            - drivers/rtc/Makefile 增加 obj-$(CONFIG_RTC_DRV_RX8025T)
              += rtc-rx8025t.o；
            - defconfig 追加：CONFIG_RTC_DRV_RX8025T=y；
            - 说明：该驱动当前只实现基础时间读写和 RAM sysfs，没有实现
              alarm；如以后需要 alarm，可考虑把 RX-8025T 型号/寄存器移位和
              DT compatible 合入现有 rtc-rx8025.c，避免长期保留两份驱动。

        可选清理（不在 4.1.3.3.13 做）：
            - NXP RTC_DRV_* 列表保持原值不动；如确实需要关闭其中不用的
              原生 RTC 驱动，只在本节用逐行注释方式（例如
              # CONFIG_RTC_DRV_DS1307 is not set）处理，不做大段删除；
            - MYIR 对现有 rtc-rx8025.c 的 27 行 rx8025t 兼容补丁如果采用
              新驱动则不需要带入。

        验证：
            - 构建 kernel 后，上板确认 /dev/rtc0 存在；
            - 用 hwclock -r / hwclock -w（或 date + hwclock）验证读写；
            - dmesg 确认 rx8025t probe 成功；
            - 独立 commit。

##### 4.1.5.3 RTL8733BU WiFi 驱动（按需）

        硬件识别：
            - 模块丝印/型号：FG6131EUXX-00（Fn-Link 6131E-U）；
            - 本板实际 USB 枚举结果：0bda:b733，对应 Realtek RTL8733BU /
              RTL8733B 系列（USB 2.0，802.11a/b/g/n，1T1R）。虽然部分模块
              资料写 RTL8731BU，但以板端 USB VID/PID 为准；
            - 主线 Linux（6.12 及当前主线）没有 RTL8733BU / 0bda:b733 驱动：
              rtw88、rtl8xxxu、rtw89 均不支持；rtw88_8821cu 中的
              0bda:8731 是 RTL8811CU/8821CU 系列，不能用于本模块；
            - 只能移植 Realtek out-of-tree rtl8733bu 驱动。MYIR 6.12.49
              的 drivers/staging/rtl8733bu 已支持 0xb733 和 0xf72b
              （均按 RTL8733B 处理）。
        最小系统阶段可以先不移植；需要板载 WiFi 时按下面实施。
        来源（只读参考）：
            ~/project/hub/myir-imx-linux/drivers/staging/rtl8733bu/
        改动：
            - 新增 drivers/staging/rtl8733bu/ 整目录（来自 MYIR 6.12.49，
              Realtek 厂商驱动，体量大，约 810 个文件）；
            - drivers/staging/Kconfig 增加：
                  source "drivers/staging/rtl8733bu/Kconfig"
            - drivers/staging/Makefile 增加：
                  obj-$(CONFIG_RTL8733BU) += rtl8733bu/
            - drivers/staging/rtl8733bu/Kconfig 保持 MYIR 内容
              （depends on MMC；i.MX93 已启用 MMC，不改厂商配置）；
            - our defconfig 追加：
                  CONFIG_RTL8733BU=m
                  CONFIG_CFG80211=y
                  CONFIG_MAC80211=y
                  CONFIG_CFG80211_WEXT=y
              （最终 =m/=y 按 bring-up 结果决定；优先 =m，待根文件系统
              就绪后再加载模块）；
            - 固件：MYIR 驱动把 8733B 固件数组内置在
              hal/rtl8733b/hal8733b_fw.c（array_mp_8733b_fw_nic /
              ccv_array_mp_8733b_fw_nic），MYIR rootfs 也没有单独安装
              FW_NIC.BIN；先按内置固件验证。只有启用 CONFIG_FILE_FWIMG 或
              驱动日志提示缺固件时，才把 MYIR/模组供应商提供的 FW_NIC.bin
              安装到驱动要求的路径，不要默认添加固件 recipe；
            - 用户态不采用 MYIR auto-wifi 配方；基础镜像在 MACHINE_FEATURES
              含 wifi 时已经带入 wpa-supplicant、iw、wireless-regdb，
              STA 使用 wpa_supplicant + systemd-networkd；默认模板由
              wifi-config-learn 安装（见 5.2.1），AP 如有需要再单独启用
              hostapd；
            - 独立 commit。
        构建/rootfs 验证：
            - bitbake linux-imx 后确认生成 8733bu.ko（或
              kernel-module-8733bu 包）；
            - rootfs 中存在 kernel/drivers/staging/rtl8733bu/8733bu.ko；
            - 如后续启用外部固件文件，确认 /lib/firmware 下对应文件存在。
        上板验证（加载驱动后执行）：
            cat /sys/bus/usb/devices/*/idVendor
            cat /sys/bus/usb/devices/*/idProduct   # 应包含 0bda:b733
            dmesg | grep -Ei '8733|rtl|wlan'
            modprobe 8733bu        # 如果未自动加载
            iw dev
            ip link
            期望出现 wlan0；若日志提示 firmware 缺失，再按日志路径补齐固件。
            不使用 WiFi 时本节可整体跳过。

##### 4.1.5.4 可选：开机 Logo

        主线/NXP 只有标准 logo（CONFIG_LOGO=y 和
        drivers/video/logo/logo_linux_clut224.ppm），没有 MYIR 的
        CONFIG_CUSTOMER_LOGO_LINUX_CLUT224 / CUSTOMER_LOGO_CENTER 框架；
        meta-learn 已通过 psplash 处理用户态 logo，因此默认建议不搬 MYIR
        整套内核 logo 框架。

        如果确实需要内核早期 logo，两种方式任选：
            - 最小方案：替换 drivers/video/logo/logo_linux_clut224.ppm 为
              MYIR logo，保持标准 CONFIG_LOGO=y / LOGO_LINUX_CLUT224 配置；
              居中可用内核参数 fbcon=logo-pos:center（NXP 6.12 已支持）；
            - 完整 MYIR 方案：移植 drivers/video/logo/{Kconfig,Makefile,
              logo.c,customer_logo_linux_clut224.ppm}、
              drivers/video/fbdev/core/fb_logo.c、include/linux/linux_logo.h，
              并在 defconfig 追加：
                  CONFIG_CUSTOMER_LOGO_LINUX_CLUT224=y
                  # 需要居中时再检查 CONFIG_CUSTOMER_LOGO_CENTER
              （默认不推荐；如果采用，必须同时写入对应 Kconfig 项和 PPM 文件）
            - 独立 commit，且不要影响 psplash 配方。

##### 4.1.5.5 明确不接收的私有修改

        以下 MYIR 修改对 i.MX93/LMX9X 不生效或没有实际代码，明确不进入
        -learn 内核：
            - drivers/watchdog/imx7ulp_wdt.c：NXP 原生驱动已经检测
              WDOG_CS_EN、保留使能并设置 WDOG_HW_RUNNING；MYIR 额外在
              probe 设置 WDOG_ACTIVE + ping 的逻辑重复且可能影响 watchdog
              框架接管。除非实机复现看门狗复位问题，否则不接收。
            - drivers/thermal/imx_thermal.c：LMX9X 使用
              CONFIG_IMX8MM_THERMAL/CONFIG_IMX91_THERMAL，没有启用
              CONFIG_IMX_THERMAL，该文件改动对 i.MX93 不生效；热保护阈值
              按 4.1.3.3.14 在 board DTS 覆盖。
            - drivers/tty/serial/fsl_lpuart.c 的 RS485 提交：实际只增加
              两个 include，没有功能代码；NXP fsl_lpuart 已有 LPUART RTS
              RS485 控制，因此不接收。RS485 若实测有问题需单独定位。
            - 其余 JMX95/JS8MPQ/Y6ULX 平台的私有驱动（myir-lt9611.c、
              panel-myir-mipi101c.c、ov13855.c、jaguar1_drv、es8388/es8389、
              max967xx 修改、imx8 系列 media 修改、fec/realtek/gpmi/tcpm/
              btnxpuart/gpio_wdt 修改、其他平台 DTS/defconfig 等）均不进入
              LMX9X -learn 内核。


### 4.2 u-boot-imx_%.bbappend、u-boot-imx-tools_%.bbappend 与 U-Boot 源码


#### 4.2.1 官方怎么做


官方文件：
    learn/sources/meta-imx/meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
    learn/sources/meta-imx/meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx_2025.04.bb
    learn/sources/meta-imx/meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx-tools_2025.04.bb

注意有两个 recipe require 同一个 common inc：
    u-boot-imx_2025.04.bb        -> require u-boot-imx-common_${PV}.inc
    u-boot-imx-tools_2025.04.bb  -> require u-boot-imx-common_${PV}.inc
（u-boot-imx-tools 还会被 BBCLASSEXTEND 构建 native 版本，用来给
imx-boot 提供 mkimage_imx8；它们都从同一个 common inc 取源码地址。）

官方 common inc 关键原文：
    SRC_URI = "${UBOOT_SRC};branch=${SRCBRANCH}"
    UBOOT_SRC ?= "git://github.com/nxp-imx/uboot-imx.git;protocol=https"
    SRCBRANCH = "lf_v2025.04"
    SRCREV = "4ddbad60eff308a5b356fb9ab8734ac382ddd692"

官方已有的其他 append（只读，仍然生效）：
    learn/sources/meta-imx/meta-imx-sdk/recipes-bsp/u-boot/u-boot-imx_%.bbappend
        DEPENDS:append = " efitools-native"
    ~/project/learn/sources/meta-swupdate-imx/recipes-bsp/u-boot/u-boot-imx_%.bbappend
        追加两个补丁和 fw_env.config/hwrevision 处理（mx95 条件）

#### 4.2.2 MYIR 怎么做


MYIR 直接修改了 u-boot-imx-common_2025.04.inc：
    UBOOT_SRC ?= "git://github.com/MYiR-Dev/myir-imx-uboot.git;protocol=https"
    SRCBRANCH = "develop_v2025.04"
    SRCREV = "fa63cd5b1c5dd0e1a362842b22ddcc13a20cf1ee"
因为 common inc 被 u-boot-imx 和 u-boot-imx-tools 共用，改一次两个 recipe
都用了 MYIR 仓库。
MYIR 的 u-boot-imx_%.bbappend 额外加了：
    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
    SRC_URI += "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', 'file://ahab.cfg', '', d)}"
    UBOOT_CONFIG_FRAGMENT:append = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', ' ahab.cfg', '', d)}"
ahab.cfg 内容一行：CONFIG_AHAB_BOOT=y

#### 4.2.3 操作顺序（先准备源码，再写 bbappends）


本小节严格按“先只读检查 → 真要改源码时才建本地分支 → 复制 NXP 模板
并按改动表合入差异 → commit → 有实际提交后才 push → 最后写 bbappends”的顺序执行。不要
在还没修改源码时创建并推送空 -learn 分支。

##### 4.2.3.1 只读确认仓库和版本（不创建分支、不 push）

    NXP 基线 fork（origin 是 fourworld fork）：
        ~/project/hub/uboot-imx
            origin: https://github.com/fourworld/uboot-imx.git
            branch: lf_v2025.04
            NXP 配方（只读）：
                learn/sources/meta-imx/meta-imx-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
                SRCBRANCH = "lf_v2025.04"
                SRCREV    = "4ddbad60eff308a5b356fb9ab8734ac382ddd692"
            clone HEAD: 99518e6b6f20cb6a2bf19115e355db9f58100af8
                        （分支 tip 比 NXP 配方 SRCREV 新）

    MYIR 参考源码（只读，不要在这里修改或 push）：
        ~/project/hub/myir-imx-uboot
            origin: https://github.com/MYiR-Dev/myir-imx-uboot.git
            branch: develop_v2025.04
            MYIR 配方：
                ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-bsp/u-boot/u-boot-imx-common_2025.04.inc
                SRCBRANCH = "develop_v2025.04"
                SRCREV    = "fa63cd5b1c5dd0e1a362842b22ddcc13a20cf1ee"
            clone HEAD: 8c5e8d289077cf3b981a87c858f2f4a346d1ca6b
                        （分支 tip 比 MYIR 配方 SRCREV 新）

    只读检查命令：

        git -C ~/project/hub/uboot-imx remote -v
        git -C ~/project/hub/uboot-imx branch --show-current
        git -C ~/project/hub/uboot-imx status --short
        git -C ~/project/hub/uboot-imx rev-parse HEAD
        git -C ~/project/hub/uboot-imx show 4ddbad60eff308a5b356fb9ab8734ac382ddd692
        git -C ~/project/hub/myir-imx-uboot show fa63cd5b1c5dd0e1a362842b22ddcc13a20cf1ee

    官方 u-boot-imx-common_2025.04.inc 只用于对照 SRCBRANCH/SRCREV，
    不要在 -learn 分支修改它；实际覆盖写到 4.2.3.8 的 bbappends。

##### 4.2.3.2 真正开始改源码时，再创建本地 -learn 分支（此时不要 push）

        cd ~/project/hub/uboot-imx
        git branch --show-current      # 期望 lf_v2025.04
        git status --short             # 期望无输出
        git switch -c lf_v2025.04-learn

    注意：
        - 这里只创建本地分支，不提交、不 push；
        - 如果只是检查仓库、还没准备改源码，不要执行这一步；
        - 如果之前误创建并推送了与 lf_v2025.04 完全相同、没有实际修改的
          -learn 分支，先确认没有独有提交再撤销（已有实际提交时不要删）：

              git -C ~/project/hub/uboot-imx log --oneline lf_v2025.04..lf_v2025.04-learn
              # 必须无输出，才说明没有实际修改
              git -C ~/project/hub/uboot-imx switch lf_v2025.04
              git -C ~/project/hub/uboot-imx branch -D lf_v2025.04-learn
              git -C ~/project/hub/uboot-imx push origin --delete lf_v2025.04-learn

##### 4.2.3.3 模板对应关系（NXP 模板 → learn 目标文件）

不要把 MYIR 的整份 defconfig/DTS/u-boot.dtsi 直接复制改名。
hub/uboot-imx 的 lf_v2025.04 已有对应 NXP 模板：

    learn 目标文件                                      NXP 模板（~/project/hub/uboot-imx）
    --------------------------------------------------  ----------------------------------------------
    configs/imx93_11x11_evk_learn_2g_defconfig          configs/imx93_11x11_evk_defconfig
    configs/imx93_11x11_evk_learn_1g_defconfig          由 2g learn defconfig 复制后只改
                                                        LMX9X_LEARN_LPDDR4X_2G -> LMX9X_LEARN_LPDDR4X_1G
    dts/upstream/src/arm64/freescale/                   dts/upstream/src/arm64/freescale/
      imx93-11x11-evk-learn.dts                           imx93-11x11-evk.dts
    arch/arm/dts/                                       arch/arm/dts/
      imx93-11x11-evk-learn-u-boot.dtsi                   imx93-11x11-evk-u-boot.dtsi
    board/learn/imx93_evk_learn/、                          board/freescale/imx93_evk/、
    include/configs/imx93_evk_learn.h                        include/configs/imx93_evk.h（结构模板；
                                                        DDR timing/env/头文件及符号改名
                                                        按 4.2.3.5.4 的精确命令和 diff 处理）

    说明：
        - NXP 模板不含 MYIR 的板级硬件、DDR 时序和目标配置；不要把
          MYIR 的 defconfig/DTS 整份 cp 后只改文件名；
        - MYIR 参考仓库 ~/project/hub/myir-imx-uboot（SRCREV
          fa63cd5b1c5dd0e1a362842b22ddcc13a20cf1ee）只读；
        - 本轮 U-Boot 板级命名统一为 learn：SYS_VENDOR="learn"、
          SYS_BOARD="imx93_evk_learn"、SYS_CONFIG_NAME="imx93_evk_learn"，
          板级文件放在 board/learn/imx93_evk_learn/，头文件为
          include/configs/imx93_evk_learn.h，默认 env 文件为
          board/learn/imx93_evk_learn/imx93_evk_learn.env；target/DDR 符号
          继续使用 TARGET_LMX9X_LEARN_11X11 和 LMX9X_LEARN_LPDDR4X_1G/2G；
        - 旧的 learn 目标文件 board/myir/myd_lmx9x/ 和
          include/configs/myd_lmx9x.h 若存在于当前 fork 中，按 4.2.3.5.16 删除；
          NXP 的 board/freescale/imx93_evk/、include/configs/imx93_evk.h、
          board/myir/mys_6ulx/ 以及 MYIR 参考仓库都不动。

##### 4.2.3.4 复制 NXP 模板到 learn 目标文件（先做这一步）

    cd ~/project/hub/uboot-imx
    cp configs/imx93_11x11_evk_defconfig \
       configs/imx93_11x11_evk_learn_2g_defconfig
    cp dts/upstream/src/arm64/freescale/imx93-11x11-evk.dts \
       dts/upstream/src/arm64/freescale/imx93-11x11-evk-learn.dts
    cp arch/arm/dts/imx93-11x11-evk-u-boot.dtsi \
       arch/arm/dts/imx93-11x11-evk-learn-u-boot.dtsi

    注意：
        - 复制后在 learn 目标文件上修改，不改 NXP 原模板文件；
        - 不要把 myir/*.dts、myd-lmx9x configs 整份 cp 后只改文件名；
        - 1g defconfig 在完成下面 4.2.3.5.1 的 2g 配置后再复制修改。

##### 4.2.3.5 按改动表把 MYIR/learn 差异合入 NXP 模板

    开始前先确认四条：
        1) 只改 learn 目标文件，不改 NXP 原模板文件；
        2) 目标文件由 4.2.3.4 从 NXP 模板复制得到，不能把 MYIR 的
           defconfig/DTS/u-boot.dtsi 整份 cp 过来只改文件名；
        3) 最小系统阶段默认 DTB 使用基础 imx93-11x11-evk-learn.dtb，
           4.1.5 私有显示驱动完成后再切换到 -hdmi/-lvds/-rgb 变体；
        4) 板级文件统一使用 learn 命名：board/learn/imx93_evk_learn/、
           include/configs/imx93_evk_learn.h、imx93_evk_learn.env；
           SYS_VENDOR="learn"、SYS_BOARD="imx93_evk_learn"、
           SYS_CONFIG_NAME="imx93_evk_learn"；target/DDR 符号继续使用
           TARGET_LMX9X_LEARN_11X11 和 LMX9X_LEARN_LPDDR4X_1G/2G（见 4.2.3.5.4）。

###### 4.2.3.5.1 合入 2g defconfig（模板：configs/imx93_11x11_evk_defconfig）

        目标文件：configs/imx93_11x11_evk_learn_2g_defconfig

        改动表（行号按 NXP 模板 configs/imx93_11x11_evk_defconfig）：

            位置/段        操作     内容
            -------------  -------  ---------------------------------------------------
            env 段         添加     CONFIG_SYS_REDUNDAND_ENVIRONMENT=y
                                    CONFIG_ENV_OFFSET_REDUND=0x704000
            DTS 段         替换     CONFIG_DEFAULT_DEVICE_TREE ->
                                    "freescale/imx93-11x11-evk-learn"
            target/LPDDR   替换     删除 CONFIG_TARGET_IMX93_11X11_EVK=y
                                    新增 CONFIG_TARGET_LMX9X_LEARN_11X11=y
                                    新增 CONFIG_LMX9X_LEARN_LPDDR4X_2G=y
            TCPC           删除     CONFIG_USB_TCPC=y（MYIR 不用 NXP TCPC；
                                    不要写成 # CONFIG_USB_TCPC=y 这种无效注释）
            FDT_FILE       替换     CONFIG_DEFAULT_FDT_FILE ->
                                    "imx93-11x11-evk-learn.dtb"
            PHY 段         添加     CONFIG_PHY_MOTORCOMM=y
                                    保留 NXP 原值：
                                    CONFIG_PHY_ANEG_TIMEOUT=20000
                                    CONFIG_PHY_REALTEK=y
                                    CONFIG_PHY_GIGE=y
            VIDEO/显示段   删除     无屏控制台阶段关闭 U-Boot video 栈：
                                    CONFIG_CMD_BMP=y、CONFIG_VIDEO=y、
                                    CONFIG_VIDEO_LOGO=y、
                                    CONFIG_SYS_WHITE_ON_BLACK=y、
                                    CONFIG_VIDEO_LCD_RAYDIUM_RM67191=y、
                                    CONFIG_VIDEO_IMX_DW_DSI=y、
                                    CONFIG_VIDEO_IMX_LCDIFV3=y、
                                    CONFIG_SPLASH_SCREEN=y、
                                    CONFIG_SPLASH_SCREEN_ALIGN=y、
                                    CONFIG_BMP_16BPP/24BPP/32BPP=y、
                                    CONFIG_VIDEO_ADV7535=y
                                    （1g/2g defconfig 同步删除）
            文件末尾       添加     CONFIG_BOOTCOUNT_LIMIT=y
                                    CONFIG_BOOTCOUNT_BOOTLIMIT=3
                                    CONFIG_BOOTCOUNT_ENV=y
                                    CONFIG_WATCHDOG_AUTOSTART=y
                                    CONFIG_IMX_WATCHDOG=y
                                    CONFIG_WDT=y

        说明：
            - CONFIG_EFI_CAPSULE_AUTHENTICATE=y 和
              CONFIG_EFI_CAPSULE_CRT_FILE="CRT.crt" 保持 NXP 原样，
              不添加任何 "#CONFIG_EFI_CAPSULE_AUTHENTICATE=n" 注释行；
            - CONFIG_BOOTDEV_ETH=n 是 NXP 原有行，保持不动；
            - 最小系统默认 FDT 用基础 imx93-11x11-evk-learn.dtb；
            - 无屏控制台阶段同时删除 U-Boot video/splash 配置，使 .config
              最终包含：
                  # CONFIG_VIDEO is not set
                  # CONFIG_VIDEO_LINK is not set
                  # CONFIG_SPLASH_SCREEN is not set
              这样 U-Boot 不再编译/初始化 video_link 显示框架，也不会在启动
              日志中打印 Fail to setup video link；u-boot.dtsi 中显示节点
              仍保留 status = "disabled" 作为无屏设计标记。

        无屏 U-Boot 显示配置变更记录（便于对照还原）：

            1g/2g defconfig 删除的原始行（两文件相同，共 13 行）：

                CONFIG_CMD_BMP=y
                CONFIG_VIDEO=y
                CONFIG_VIDEO_LOGO=y
                CONFIG_SYS_WHITE_ON_BLACK=y
                CONFIG_VIDEO_LCD_RAYDIUM_RM67191=y
                CONFIG_VIDEO_IMX_DW_DSI=y
                CONFIG_VIDEO_IMX_LCDIFV3=y
                CONFIG_SPLASH_SCREEN=y
                CONFIG_SPLASH_SCREEN_ALIGN=y
                CONFIG_BMP_16BPP=y
                CONFIG_BMP_24BPP=y
                CONFIG_BMP_32BPP=y
                CONFIG_VIDEO_ADV7535=y

            验证（构建 U-Boot 后）：

                cd ~/project/learn
                . setup-environment build-learn
                bitbake -c configure u-boot-imx
                grep -E 'CONFIG_VIDEO=|CONFIG_VIDEO_LINK|CONFIG_SPLASH_SCREEN'                     tmp/work/*/u-boot-imx/*/build/imx93_11x11_evk_learn_2g_defconfig/.config

            期望看不到 CONFIG_VIDEO=y / CONFIG_VIDEO_LINK=y /
            CONFIG_SPLASH_SCREEN=y，而是：
                # CONFIG_VIDEO is not set
                # CONFIG_VIDEO_LINK is not set
                # CONFIG_SPLASH_SCREEN is not set

            还原方法（后续需要 U-Boot logo 时）：
                - 把上面 13 行按原位置加回两个 learn defconfig；
                - 在 u-boot.dtsi 中恢复对应显示节点 status = "okay"，并按
                  实际 RGB/LVDS/HDMI 硬件补全 panel/bridge/ports/display
                  timing（HDMI 还需处理 LT9611 驱动或改用受支持 bridge）；
                - 不要把 status = "okay" 与缺失 panel 时序的 DTS 直接组合，
                  否则会重新出现 fail to get display timings / probe video
                  device failed, ret -22 或 Fail to setup video link。

        最小 unified diff（NXP imx93_11x11_evk_defconfig -> learn 2g）：

            --- configs/imx93_11x11_evk_defconfig
            +++ configs/imx93_11x11_evk_learn_2g_defconfig
            @@ -9,10 +9,12 @@
             CONFIG_SF_DEFAULT_SPEED=40000000
             CONFIG_ENV_SIZE=0x4000
             CONFIG_ENV_OFFSET=0x700000
            +CONFIG_SYS_REDUNDAND_ENVIRONMENT=y
            +CONFIG_ENV_OFFSET_REDUND=0x704000
             CONFIG_DM_GPIO=y
            -CONFIG_DEFAULT_DEVICE_TREE="freescale/imx93-11x11-evk"
            -CONFIG_USB_TCPC=y
            -CONFIG_TARGET_IMX93_11X11_EVK=y
            +CONFIG_DEFAULT_DEVICE_TREE="freescale/imx93-11x11-evk-learn"
            +CONFIG_TARGET_LMX9X_LEARN_11X11=y
            +CONFIG_LMX9X_LEARN_LPDDR4X_2G=y
             CONFIG_OF_LIBFDT_OVERLAY=y
             CONFIG_SYS_MONITOR_LEN=524288
             CONFIG_SPL_SERIAL=y
            @@ -33,7 +35,7 @@
             CONFIG_FIT_SIGNATURE=y
             CONFIG_OF_SYSTEM_SETUP=y
             CONFIG_BOOTCOMMAND="run sr_ir_v2_cmd;bootflow scan -lb; run bsp_bootcmd"
            -CONFIG_DEFAULT_FDT_FILE="imx93-11x11-evk.dtb"
            +CONFIG_DEFAULT_FDT_FILE="imx93-11x11-evk-learn.dtb"
             CONFIG_SYS_CBSIZE=2048
             CONFIG_SYS_PBSIZE=2074
             CONFIG_ARCH_MISC_INIT=y
            @@ -120,6 +122,7 @@
             CONFIG_MMC_HS400_SUPPORT=y
             CONFIG_FSL_USDHC=y
             CONFIG_PHY_ANEG_TIMEOUT=20000
            +CONFIG_PHY_MOTORCOMM=y
             CONFIG_MTD=y
             CONFIG_DM_SPI_FLASH=y
             CONFIG_SPI_FLASH_STMICRO=y
            @@ -200,3 +203,9 @@
             CONFIG_EFI_CAPSULE_CRT_FILE="CRT.crt"

             CONFIG_BOOTDEV_ETH=n
            +CONFIG_BOOTCOUNT_LIMIT=y
            +CONFIG_BOOTCOUNT_BOOTLIMIT=3
            +CONFIG_BOOTCOUNT_ENV=y
            +CONFIG_WATCHDOG_AUTOSTART=y
            +CONFIG_IMX_WATCHDOG=y
            +CONFIG_WDT=y

        1g defconfig：以已改好的 learn 2g 为来源，只改一行：

            cd ~/project/hub/uboot-imx
            cp configs/imx93_11x11_evk_learn_2g_defconfig \
               configs/imx93_11x11_evk_learn_1g_defconfig
            sed -i 's/^CONFIG_LMX9X_LEARN_LPDDR4X_2G=y$/CONFIG_LMX9X_LEARN_LPDDR4X_1G=y/' \
               configs/imx93_11x11_evk_learn_1g_defconfig
            diff -u configs/imx93_11x11_evk_learn_2g_defconfig \
               configs/imx93_11x11_evk_learn_1g_defconfig || true

        1g 与 2g 的 diff 只应有一行：

            -CONFIG_LMX9X_LEARN_LPDDR4X_2G=y
            +CONFIG_LMX9X_LEARN_LPDDR4X_1G=y

###### 4.2.3.5.2 合入 U-Boot DTS（模板：dts/upstream/src/arm64/freescale/imx93-11x11-evk.dts）

        目标文件：
            dts/upstream/src/arm64/freescale/imx93-11x11-evk-learn.dts
        只读参考：
            ~/project/hub/myir-imx-uboot/dts/upstream/src/arm64/myir/myd-lmx9x-11x11.dts
            ~/project/hub/myir-imx-uboot/dts/upstream/src/arm64/myir/imx93.dtsi
            （myir/imx93.dtsi 只用于对照 CPU 热保护阈值；公共 freescale/imx93.dtsi
              保持 NXP 原样，不复制、不修改）

        改动表（行号按 NXP 模板 imx93-11x11-evk.dts 原文件；按组修改）：

            位置/节点/行号                       操作     内容与原因
            ------------------------------------  -------  ------------------------------------------------
            model（第 12 行）                     替换     "NXP i.MX93 11X11 EVK board"
                                                            -> "NXP i.MX93 11X11 EVK board Learn"
                                                            （与 Kernel learn DTS 保持一致）
            reserved-memory/linux,cma（第 28 行）  修改     size 0x10000000 -> 0x08000000
            &cpu_alert（imx93.dtsi label）        覆盖     在 board DTS 顶层新增：
                                                            &cpu_alert { temperature = <90000>; };
                                                            对应 MYIR myir/imx93.dtsi 的
                                                            cpu_alert 80000 -> 90000
            &cpu_crit（imx93.dtsi label）         覆盖     在 board DTS 顶层新增：
                                                            &cpu_crit { temperature = <115000>; };
                                                            对应 MYIR myir/imx93.dtsi 的
                                                            cpu_crit 90000 -> 115000
            reg_vdd_12v（65~72）                  删除     NXP EVK 12V 电源；MYIR 不用
            reg_vref_1v8（74~79）                 删除     NXP EVK ADC 参考源；&adc1 关闭
            reg_audio_pwr（81~88）                删除     NXP WM8962 音频供电；MYIR 不用
            reg_can2_standby（90~96）             删除     NXP EVK CAN2 standby；&flexcan2 关闭
            backlight_lvds（110~119）             删除     NXP LVDS 背光依赖 adp5585；后续 4.1.5
                                                            变体再单独添加
            bt_sco_codec（121~124）               删除     NXP Bluetooth SCO codec
            sound-bt-sco（126~143）               删除     NXP 蓝牙音频卡
            sound-micfil（145~157）               删除     NXP micfil 音频卡
            sound-wm8962（159~173）               删除     NXP WM8962 音频卡
            sound-xcvr（175~186）                 删除     NXP XCVR 音频卡
            &adc1（189~192）                      修改     删除 vref-supply，status 改 disabled
            &eqos 下 ethphy1（218~224）           修改     reg 1 -> 4；删除 pcal6524 reset 属性
            &fec 下 ethphy2（242~248）            修改     reg 2 -> 6；删除 pcal6524 reset 属性
            &flexcan2（252~257）                  修改     删除 pinctrl-0/xceiver-supply，
                                                            status 改 disabled
            &lpi2c1 下 wm8962（265~285）          删除     NXP EVK WM8962 codec
            &lpi2c1 下 inertial-meter@6a（287~290） 删除    NXP EVK 惯性传感器节点
            &lpi2c2 下 pcal6524（299~310）        删除     NXP EVK GPIO 扩展器；MYIR 不用
            pmic@25 的 interrupt 两行（315~316）   删除     pcal6524 已删除，不能保留中断引用
            &lpi2c2 下 adp5585（387~395）         删除     NXP EVK IO 扩展器
            &lpi2c3 下 adp5585_isp（404~410）     删除     NXP EVK ISP 扩展器
            &lpi2c3 下 ptn5110（412~443）         删除     NXP EVK Type-C 控制器
            &lpi2c3 下 ptn5110_2（445~476）       删除     NXP EVK 第二个 Type-C
            &lpi2c3 下 pcf2131（478~483）         删除     NXP EVK RTC
            &lpuart5（495）                        修改     status okay -> disabled
            &micfil（498~506）                     修改     删除 pinctrl-0/1 和 assigned-clock 属性，
                                                            status okay -> disabled
            &sai1（524）                           修改     status okay -> disabled
            &sai3（535）                           修改     status okay -> disabled
            &usbotg1 的 port（548~553）            删除     typec1_dr_sw 已被删除
            &usbotg2 的 port（566~571）            删除     typec2_dr_sw 已被删除
            &xcvr（610）                           修改     status okay -> disabled
            &iomuxc pinctrl_flexcan2（697~702）    删除     对应 &flexcan2 pinctrl-0 已删除
            &iomuxc pinctrl_pcal6524（741~745）    删除     对应 pcal6524 节点已删除

        说明：
            - compatible = "fsl,imx93-11x11-evk", "fsl,imx93"; 保持不变；
            - 只改 NXP 模板的板级差异，不复制 myd-lmx9x-11x11.dts；
            - MYIR 的 U-Boot myir/imx93.dtsi 相对 NXP freescale/imx93.dtsi
              只差 CPU 热保护两个阈值（cpu_alert 80000 -> 90000，
              cpu_crit 90000 -> 115000）；不要修改公共 imx93.dtsi，
              按 Kernel learn DTS 的相同做法，在 board DTS 顶层用
              &cpu_alert / &cpu_crit 覆盖 temperature 属性即可；
            - 本轮实际提交为了保留 NXP 原节点作对照，采用逐行 `//` 注释掉
              要删除的块；dtc 会忽略注释，最终 DTB 与删除等价。下面的最小
              unified diff 按删除写法给出，便于看清改了哪些有效内容；若保留
              注释，diff -u 的文本会多出注释行，应核对最终生效节点/属性一致；
            - 最小系统阶段 U-Boot 只启动基础 DTB；显示相关节点在
              4.1.5 私有显示驱动章节再处理；RGB/LVDS/HDMI 三个显示变体
              只是 Linux Kernel DTB，U-Boot 侧没有对应的 U-Boot DTS，
              详见 4.2.3.5.2.1。

        最小 unified diff（NXP 模板 -> learn DTS；按删除 NXP 节点并加入
        CPU 热保护覆盖后的结果）：

            --- dts/upstream/src/arm64/freescale/imx93-11x11-evk.dts
            +++ dts/upstream/src/arm64/freescale/imx93-11x11-evk-learn.dts
            @@ -9,7 +9,7 @@
             #include "imx93.dtsi"

             / {
            -	model = "NXP i.MX93 11X11 EVK board";
            +	model = "NXP i.MX93 11X11 EVK board Learn";
             	compatible = "fsl,imx93-11x11-evk", "fsl,imx93";

             	chosen {
            @@ -25,7 +25,7 @@
             			compatible = "shared-dma-pool";
             			reusable;
             			alloc-ranges = <0 0x80000000 0 0x40000000>;
            -			size = <0 0x10000000>;
            +			size = <0 0x08000000>;
             			linux,cma-default;
             		};

            @@ -59,40 +59,6 @@
             			reg = <0 0xa4020000 0 0x100000>;
             			no-map;
             		};
            -
            -	};
            -
            -	reg_vdd_12v: regulator-vdd-12v {
            -		compatible = "regulator-fixed";
            -		regulator-name = "VDD_12V";
            -		regulator-min-microvolt = <12000000>;
            -		regulator-max-microvolt = <12000000>;
            -		gpio = <&pcal6524 14 GPIO_ACTIVE_HIGH>;
            -		enable-active-high;
            -	};
            -
            -	reg_vref_1v8: regulator-adc-vref {
            -		compatible = "regulator-fixed";
            -		regulator-name = "vref_1v8";
            -		regulator-min-microvolt = <1800000>;
            -		regulator-max-microvolt = <1800000>;
            -	};
            -
            -	reg_audio_pwr: regulator-audio-pwr {
            -		compatible = "regulator-fixed";
            -		regulator-name = "audio-pwr";
            -		regulator-min-microvolt = <3300000>;
            -		regulator-max-microvolt = <3300000>;
            -		gpio = <&adp5585 1 GPIO_ACTIVE_HIGH>;
            -		enable-active-high;
            -	};
            -
            -	reg_can2_standby: regulator-can2-standby {
            -		compatible = "regulator-fixed";
            -		regulator-name = "can2-stby";
            -		regulator-min-microvolt = <3300000>;
            -		regulator-max-microvolt = <3300000>;
            -		gpio = <&adp5585 6 GPIO_ACTIVE_LOW>;
             	};

             	reg_usdhc2_vmmc: regulator-usdhc2 {
            @@ -106,89 +72,18 @@
             		off-on-delay-us = <12000>;
             		enable-active-high;
             	};
            +};

            -	backlight_lvds: backlight-lvds {
            -		compatible = "pwm-backlight";
            -		pwms = <&adp5585 0 100000 0>;
            -		brightness-levels = <0 100>;
            -		num-interpolated-steps = <100>;
            -		default-brightness-level = <100>;
            -		power-supply = <&reg_vdd_12v>;
            -		enable-gpios = <&adp5585 9 GPIO_ACTIVE_HIGH>;
            -		status = "disabled";
            -	};
            -
            -	bt_sco_codec: bt-sco-codec {
            -		compatible = "linux,bt-sco";
            -		#sound-dai-cells = <1>;
            -	};
            -
            -	sound-bt-sco {
            -		compatible = "simple-audio-card";
            -		simple-audio-card,name = "bt-sco-audio";
            -		simple-audio-card,format = "dsp_a";
            -		simple-audio-card,bitclock-inversion;
            -		simple-audio-card,frame-master = <&btcpu>;
            -		simple-audio-card,bitclock-master = <&btcpu>;
            -
            -		btcpu: simple-audio-card,cpu {
            -			sound-dai = <&sai1>;
            -			dai-tdm-slot-num = <2>;
            -			dai-tdm-slot-width = <16>;
            -		};
            -
            -		simple-audio-card,codec {
            -			sound-dai = <&bt_sco_codec 1>;
            -		};
            -	};
            -
            -	sound-micfil {
            -		compatible = "fsl,imx-audio-card";
            -		model = "micfil-audio";
            -
            -		pri-dai-link {
            -			link-name = "micfil hifi";
            -			format = "i2s";
            -
            -			cpu {
            -				sound-dai = <&micfil>;
            -			};
            -		};
            -	};
            -
            -	sound-wm8962 {
            -		compatible = "fsl,imx-audio-wm8962";
            -		model = "wm8962-audio";
            -		audio-cpu = <&sai3>;
            -		audio-codec = <&wm8962>;
            -		hp-det-gpio = <&pcal6524 4 GPIO_ACTIVE_HIGH>;
            -		audio-routing =
            -			"Headphone Jack", "HPOUTL",
            -			"Headphone Jack", "HPOUTR",
            -			"Ext Spk", "SPKOUTL",
            -			"Ext Spk", "SPKOUTR",
            -			"AMIC", "MICBIAS",
            -			"IN3R", "AMIC",
            -			"IN1R", "AMIC";
            -	};
            -
            -	sound-xcvr {
            -		compatible = "fsl,imx-audio-card";
            -		model = "imx-audio-xcvr";
            -
            -		pri-dai-link {
            -			link-name = "XCVR PCM";
            +&cpu_alert {
            +	temperature = <90000>;
            +};

            -			cpu {
            -				sound-dai = <&xcvr>;
            -			};
            -		};
            -	};
            +&cpu_crit {
            +	temperature = <115000>;
             };

             &adc1 {
            -	vref-supply = <&reg_vref_1v8>;
            -	status = "okay";
            +	status = "disabled";
             };

             &cm33 {
            @@ -216,13 +111,11 @@
             		clock-frequency = <5000000>;

             		ethphy1: ethernet-phy@1 {
            -			reg = <1>;
            +			reg = <4>;
             			eee-broken-1000t;
            -			reset-gpios = <&pcal6524 15 GPIO_ACTIVE_LOW>;
            -			reset-assert-us = <10000>;
            -			reset-deassert-us = <80000>;
             		};
             	};
            +
             };

             &fec {
            @@ -240,20 +133,16 @@
             		clock-frequency = <5000000>;

             		ethphy2: ethernet-phy@2 {
            -			reg = <2>;
            +			reg = <6>;
             			eee-broken-1000t;
            -			reset-gpios = <&pcal6524 16 GPIO_ACTIVE_LOW>;
            -			reset-assert-us = <10000>;
            -			reset-deassert-us = <80000>;
             		};
             	};
            +
             };

             &flexcan2 {
             	pinctrl-names = "default";
            -	pinctrl-0 = <&pinctrl_flexcan2>;
            -	xceiver-supply = <&reg_can2_standby>;
            -	status = "okay";
            +	status = "disabled";
             };

             &lpi2c1 {
            @@ -261,33 +150,6 @@
             	pinctrl-names = "default";
             	pinctrl-0 = <&pinctrl_lpi2c1>;
             	status = "okay";
            -
            -	wm8962: codec@1a {
            -		compatible = "wlf,wm8962";
            -		reg = <0x1a>;
            -		clocks = <&clk IMX93_CLK_SAI3_GATE>;
            -		DCVDD-supply = <&reg_audio_pwr>;
            -		DBVDD-supply = <&reg_audio_pwr>;
            -		AVDD-supply = <&reg_audio_pwr>;
            -		CPVDD-supply = <&reg_audio_pwr>;
            -		MICVDD-supply = <&reg_audio_pwr>;
            -		PLLVDD-supply = <&reg_audio_pwr>;
            -		SPKVDD1-supply = <&reg_audio_pwr>;
            -		SPKVDD2-supply = <&reg_audio_pwr>;
            -		gpio-cfg = <
            -			0x0000 /* 0:Default */
            -			0x0000 /* 1:Default */
            -			0x0000 /* 2:FN_DMICCLK */
            -			0x0000 /* 3:Default */
            -			0x0000 /* 4:FN_DMICCDAT */
            -			0x0000 /* 5:Default */
            -		>;
            -	};
            -
            -	inertial-meter@6a {
            -		compatible = "st,lsm6dso";
            -		reg = <0x6a>;
            -	};
             };

             &lpi2c2 {
            @@ -296,24 +158,9 @@
             	pinctrl-0 = <&pinctrl_lpi2c2>;
             	status = "okay";

            -	pcal6524: gpio@22 {
            -		compatible = "nxp,pcal6524";
            -		reg = <0x22>;
            -		pinctrl-names = "default";
            -		pinctrl-0 = <&pinctrl_pcal6524>;
            -		gpio-controller;
            -		#gpio-cells = <2>;
            -		interrupt-controller;
            -		#interrupt-cells = <2>;
            -		interrupt-parent = <&gpio3>;
            -		interrupts = <27 IRQ_TYPE_LEVEL_LOW>;
            -	};
            -
             	pmic@25 {
             		compatible = "nxp,pca9451a";
             		reg = <0x25>;
            -		interrupt-parent = <&pcal6524>;
            -		interrupts = <11 IRQ_TYPE_EDGE_FALLING>;

             		regulators {
             			buck1: BUCK1 {
            @@ -384,15 +231,6 @@
             		};
             	};

            -	adp5585: io-expander@34 {
            -		compatible = "adi,adp5585-00", "adi,adp5585";
            -		reg = <0x34>;
            -		vdd-supply = <&buck4>;
            -		gpio-controller;
            -		#gpio-cells = <2>;
            -		gpio-reserved-ranges = <5 1>;
            -		#pwm-cells = <3>;
            -	};
             };

             &lpi2c3 {
            @@ -400,87 +238,6 @@
             	pinctrl-names = "default";
             	pinctrl-0 = <&pinctrl_lpi2c3>;
             	status = "okay";
            -
            -	adp5585_isp: io-expander@34 {
            -		compatible = "adi,adp5585-01", "adi,adp5585";
            -		reg = <0x34>;
            -		gpio-controller;
            -		#gpio-cells = <2>;
            -		#pwm-cells = <3>;
            -	};
            -
            -	ptn5110: tcpc@50 {
            -		compatible = "nxp,ptn5110", "tcpci";
            -		reg = <0x50>;
            -		interrupt-parent = <&gpio3>;
            -		interrupts = <27 IRQ_TYPE_LEVEL_LOW>;
            -
            -		typec1_con: connector {
            -			compatible = "usb-c-connector";
            -			label = "USB-C";
            -			power-role = "dual";
            -			data-role = "dual";
            -			try-power-role = "sink";
            -			source-pdos = <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)>;
            -			sink-pdos = <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)
            -				     PDO_VAR(5000, 20000, 3000)>;
            -			op-sink-microwatt = <15000000>;
            -			self-powered;
            -
            -			ports {
            -				#address-cells = <1>;
            -				#size-cells = <0>;
            -
            -				port@0 {
            -					reg = <0>;
            -
            -					typec1_dr_sw: endpoint {
            -						remote-endpoint = <&usb1_drd_sw>;
            -					};
            -				};
            -			};
            -		};
            -	};
            -
            -	ptn5110_2: tcpc@51 {
            -		compatible = "nxp,ptn5110", "tcpci";
            -		reg = <0x51>;
            -		interrupt-parent = <&gpio3>;
            -		interrupts = <27 IRQ_TYPE_LEVEL_LOW>;
            -
            -		typec2_con: connector {
            -			compatible = "usb-c-connector";
            -			label = "USB-C";
            -			power-role = "dual";
            -			data-role = "dual";
            -			try-power-role = "sink";
            -			source-pdos = <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)>;
            -			sink-pdos = <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)
            -				     PDO_VAR(5000, 20000, 3000)>;
            -			op-sink-microwatt = <15000000>;
            -			self-powered;
            -
            -			ports {
            -				#address-cells = <1>;
            -				#size-cells = <0>;
            -
            -				port@0 {
            -					reg = <0>;
            -
            -					typec2_dr_sw: endpoint {
            -						remote-endpoint = <&usb2_drd_sw>;
            -					};
            -				};
            -			};
            -		};
            -	};
            -
            -	pcf2131: rtc@53 {
            -		compatible = "nxp,pcf2131";
            -		reg = <0x53>;
            -		interrupt-parent = <&pcal6524>;
            -		interrupts = <1 IRQ_TYPE_EDGE_FALLING>;
            -	};
             };

             &lpuart1 { /* console */
            @@ -492,17 +249,12 @@
             &lpuart5 {
             	pinctrl-names = "default";
             	pinctrl-0 = <&pinctrl_uart5>;
            -	status = "okay";
            +	status = "disabled";
             };

             &micfil {
             	pinctrl-names = "default", "sleep";
            -	pinctrl-0 = <&pinctrl_pdm>;
            -	pinctrl-1 = <&pinctrl_pdm_sleep>;
            -	assigned-clocks = <&clk IMX93_CLK_PDM>;
            -	assigned-clock-parents = <&clk IMX93_CLK_AUDIO_PLL>;
            -	assigned-clock-rates = <49152000>;
            -	status = "okay";
            +	status = "disabled";
             };

             &mu1 {
            @@ -521,7 +273,7 @@
             	assigned-clock-parents = <&clk IMX93_CLK_AUDIO_PLL>;
             	assigned-clock-rates = <12288000>;
             	fsl,sai-mclk-direction-output;
            -	status = "okay";
            +	status = "disabled";
             };

             &sai3 {
            @@ -532,7 +284,7 @@
             	assigned-clock-parents = <&clk IMX93_CLK_AUDIO_PLL>;
             	assigned-clock-rates = <12288000>;
             	fsl,sai-mclk-direction-output;
            -	status = "okay";
            +	status = "disabled";
             };

             &usbotg1 {
            @@ -545,12 +297,6 @@
             	samsung,picophy-pre-emp-curr-control = <3>;
             	samsung,picophy-dc-vol-level-adjust = <7>;
             	status = "okay";
            -
            -	port {
            -		usb1_drd_sw: endpoint {
            -			remote-endpoint = <&typec1_dr_sw>;
            -		};
            -	};
             };

             &usbotg2 {
            @@ -563,12 +309,6 @@
             	samsung,picophy-pre-emp-curr-control = <3>;
             	samsung,picophy-dc-vol-level-adjust = <7>;
             	status = "okay";
            -
            -	port {
            -		usb2_drd_sw: endpoint {
            -			remote-endpoint = <&typec2_dr_sw>;
            -		};
            -	};
             };

             &usdhc1 {
            @@ -607,7 +347,7 @@
             	assigned-clock-parents = <&clk IMX93_CLK_AUDIO_PLL>,
             			 <&clk IMX93_CLK_SYS_PLL_PFD1_DIV2>;
             	assigned-clock-rates = <12288000>, <200000000>;
            -	status = "okay";
            +	status = "disabled";
             };

             &iomuxc {
            @@ -694,13 +434,6 @@
             		>;
             	};

            -	pinctrl_flexcan2: flexcan2grp {
            -		fsl,pins = <
            -			MX93_PAD_GPIO_IO25__CAN2_TX	0x139e
            -			MX93_PAD_GPIO_IO27__CAN2_RX	0x139e
            -		>;
            -	};
            -
             	pinctrl_uart1: uart1grp {
             		fsl,pins = <
             			MX93_PAD_UART1_RXD__LPUART1_RX			0x31e
            @@ -738,12 +471,6 @@
             		>;
             	};

            -	pinctrl_pcal6524: pcal6524grp {
            -		fsl,pins = <
            -			MX93_PAD_CCM_CLKO2__GPIO3_IO27			0x31e
            -		>;
            -	};
            -
             	pinctrl_pdm: pdmgrp {
             		fsl,pins = <
             			MX93_PAD_PDM_CLK__PDM_CLK			0x31e
        修改后核对（按本文最小 diff 删除节点时，输出应与上面的 diff 一致）：

            cd ~/project/hub/uboot-imx
            diff -u \
                --label dts/upstream/src/arm64/freescale/imx93-11x11-evk.dts \
                --label dts/upstream/src/arm64/freescale/imx93-11x11-evk-learn.dts \
                dts/upstream/src/arm64/freescale/imx93-11x11-evk.dts \
                dts/upstream/src/arm64/freescale/imx93-11x11-evk-learn.dts

###### 4.2.3.5.2.1 U-Boot 中 RGB/LVDS/HDMI 三个显示设备树说明

        U-Boot fork 当前只有基础板级 DTS 和 u-boot.dtsi：

            dts/upstream/src/arm64/freescale/imx93-11x11-evk-learn.dts
            arch/arm/dts/imx93-11x11-evk-learn-u-boot.dtsi

        没有单独的 U-Boot RGB/LVDS/HDMI DTS：

            imx93-11x11-evk-learn-rgb.dts     （U-Boot 不存在）
            imx93-11x11-evk-learn-lvds.dts    （U-Boot 不存在）
            imx93-11x11-evk-learn-hdmi.dts    （U-Boot 不存在）

        这三个显示设备树只存在于 Linux 内核 fork：
            ~/project/hub/linux-imx/arch/arm64/boot/dts/freescale/
                imx93-11x11-evk-learn-rgb.dts
                imx93-11x11-evk-learn-lvds.dts
                imx93-11x11-evk-learn-hdmi.dts
        对应的编译产物是 Linux Kernel DTB，由 machine conf 的
        KERNEL_DEVICETREE 一并构建：

            freescale/imx93-11x11-evk-learn.dtb
            freescale/imx93-11x11-evk-learn-hdmi.dtb
            freescale/imx93-11x11-evk-learn-lvds.dtb
            freescale/imx93-11x11-evk-learn-rgb.dtb

        U-Boot 自己的配置仍固定为基础 DTB：
            defconfig：
                CONFIG_DEFAULT_DEVICE_TREE="freescale/imx93-11x11-evk-learn"
                CONFIG_DEFAULT_FDT_FILE="imx93-11x11-evk-learn.dtb"
            machine conf：
                UBOOT_DTB_NAME = "${KERNEL_DEVICETREE_BASENAME}.dtb"
                = imx93-11x11-evk-learn.dtb
            U-Boot env：
                fdtfile=CONFIG_DEFAULT_FDT_FILE
                loadfdt=fatload mmc ${mmcdev}:${mmcpart} ${fdt_addr_r} ${fdtfile}
                boot_os=booti ${loadaddr} - ${fdt_addr_r}

        因此三个显示变体的使用方式：

            显示方案    内核 DTB 文件名                              启动时的 fdtfile
            ----------  ----------------------------------------------  ----------------------------------------------
            RGB         imx93-11x11-evk-learn-rgb.dtb                  fdtfile=imx93-11x11-evk-learn-rgb.dtb
            LVDS        imx93-11x11-evk-learn-lvds.dtb                 fdtfile=imx93-11x11-evk-learn-lvds.dtb
            HDMI        imx93-11x11-evk-learn-hdmi.dtb                 fdtfile=imx93-11x11-evk-learn-hdmi.dtb

        U-Boot 不需要重新编译三个 U-Boot 变体 DTB，只需在 U-Boot 或环境
        中把传给内核的 fdtfile 切换到对应内核 DTB。临时切换：

            setenv fdtfile imx93-11x11-evk-learn-hdmi.dtb
            boot

        或写入环境后重启：

            setenv fdtfile imx93-11x11-evk-learn-hdmi.dtb
            saveenv
            reset

        LVDS/RGB 同理，把文件名换成 -lvds.dtb / -rgb.dtb。前提是对应
        内核 DTB 已放在启动分区，且板端实际显示硬件与 4.1.5.1 的配置匹配。

        如果后续需要 U-Boot 阶段本身显示（logo/启动画面），不能只切换
        Linux 内核 DTB，还需要在 U-Boot 侧增加对应 panel/bridge 节点、
        ports/endpoint、display timings 和 pinctrl/时钟配置（通常写入
        arch/arm/dts/imx93-11x11-evk-learn-u-boot.dtsi，或另建 U-Boot
        显示变体 DTS/defconfig 并调整 UBOOT_DTB_NAME）；当前无屏控制台
        阶段已在 4.2.3.5.3 中把 U-Boot 的显示节点关闭，不处理这三个
        U-Boot 显示设备树。

        MYIR 对照与 U-Boot logo 结论：

            - MYIR U-Boot 也使用基础控制 DTS：
                  dts/upstream/src/arm64/myir/myd-lmx9x-11x11.dts
                  arch/arm/dts/myd-lmx9x-11x11-u-boot.dtsi
              其 defconfig 中：
                  CONFIG_DEFAULT_DEVICE_TREE="myir/myd-lmx9x-11x11"
                  CONFIG_DEFAULT_FDT_FILE="myd-lmx9x-11x11-hdmi.dtb"
              即 U-Boot 自己运行用基础控制 DTB，启动 Linux 时通过
              fdtfile/loadfdt 加载内核的 myd-lmx9x-11x11-hdmi.dtb，
              不是 U-Boot 自己编译了一个 HDMI 变体的 U-Boot DTB。

            - MYIR U-Boot defconfig 虽然打开了：
                  CONFIG_VIDEO=y
                  CONFIG_VIDEO_LOGO=y
                  CONFIG_SPLASH_SCREEN=y
                  CONFIG_SPLASH_SCREEN_ALIGN=y
                  CONFIG_VIDEO_IMX_LCDIFV3=y
                  CONFIG_VIDEO_IMX_DW_DSI=y
                  CONFIG_VIDEO_ADV7535=y
                  CONFIG_VIDEO_LCD_RAYDIUM_RM67191=y
              环境里也有 splashimage=0x90000000，但其
              arch/arm/dts/myd-lmx9x-11x11-u-boot.dtsi 只有
              dsi_host/&lcdif/&dphy/&dsi 节点骨架，没有完整的
              panel/bridge/ports/display timing；基础 DTS 中也没有对应的
              panel 节点。仅凭这些配置不能保证 U-Boot logo 能显示。

            - MYIR 内核 HDMI DTS 中使用：
                  compatible = "myir,lt9611";
              但当前 U-Boot 源码只有：
                  drivers/video/lontium-lt8912b.c
                  drivers/video/adv7535.c
              没有 LT9611 驱动，因此 HDMI 方案还要先评估/移植 U-Boot
              下的 LT9611 驱动；LVDS/RGB 也需要补对应 panel timing 及
              确认 lcdif/ldb 路径支持。

            - 本项目当前无屏控制台阶段已在 4.2.3.5.3 关闭
              dsi_host、&lcdif、&dphy、&dsi，所以：
                  U-Boot 不初始化显示链路，不显示 U-Boot logo；
                  Linux 内核仍可通过 fdtfile 切换到 -hdmi/-lvds/-rgb
                  内核 DTB 启动，内核启动后的 fbcon/logo 与 U-Boot logo
                  是两套独立阶段，不能混为一谈。

            - 结论：MYIR 与本项目一样，内核显示 DTB 由 U-Boot 加载给
              Linux；按当前源码，MYIR 也不能直接认为 U-Boot 能正常显示
              RGB/LVDS/HDMI logo。若后续确实需要 U-Boot logo，必须先为
              选定的显示方案补齐 U-Boot 控制 DTB 中的 panel/bridge 节点、
              时序/驱动，并验证 U-Boot 显示输出。

###### 4.2.3.5.3 合入 U-Boot u-boot.dtsi（模板：arch/arm/dts/imx93-11x11-evk-u-boot.dtsi）

        目标文件：
            arch/arm/dts/imx93-11x11-evk-learn-u-boot.dtsi
        只读参考：
            ~/project/hub/myir-imx-uboot/arch/arm/dts/myd-lmx9x-11x11-u-boot.dtsi

        改动表（行号按 NXP 模板 arch/arm/dts/imx93-11x11-evk-u-boot.dtsi）：

            位置/节点/行号                  操作   内容与原因
            -------------------------------  -----  ------------------------------------------------
            aliases/rtc0（第 19 行）         删除   rtc0 = &pcf2131; 基础 DTS 已删除 pcf2131
            rm67199_panel（52~69）           删除   NXP EVK MIPI 面板节点；MYIR 不用
            dsi_host（47）、&lcdif（414）、    修改   无屏阶段 status 改为 "disabled"，
            &dphy（422）、&dsi（427）              避免 U-Boot video_link 探测无
                                                   panel/bridge 的显示链路并打印
                                                   fail to get display timings
            &lpi2c1 adv7535（201~213）       删除   NXP EVK HDMI 桥；MYIR 不用
            &usbotg1 extcon（355）           删除   extcon = <&ptn5110>; 基础 DTS 已删除
            &usbotg2 extcon（360）           删除   extcon = <&ptn5110_2>; 基础 DTS 已删除
            &dsi 的 ports（427~439）         删除   port@1/port@2 引用的 adv7535/panel 已删除

        说明：
            - dsi_host、&lcdif、&dphy、&dsi 保留节点骨架但 status 改为
              "disabled"；无屏最小系统不启用 U-Boot 显示，避免无 panel/bridge
              时序时 video_link 探测失败并打印 fail to get display timings /
              probe video device failed, ret -22；只影响 U-Boot 使用的
              u-boot.dtsi，不影响 Linux 内核 DTS；
            - 只删除 NXP EVK 面板/桥接/extcon 依赖；
            - 本轮实际提交采用逐个 `//` 注释掉这些节点/属性的写法，dtc 会
              忽略注释，最终 DTB 与删除等价；下面的最小 unified diff 按删除
              写法给出，便于看清有效改动。若保留注释，diff -u 文本会多出
              注释行，应核对最终生效节点/属性一致；
            - NXP 模板中 `#if CONFIG_IS_ENABLED(DM_PMIC_PF0900)` 条件块
              及其内部的 pcal6524 引用、adp5585 节点定义保留；本板 defconfig
              使用 CONFIG_DM_PMIC_PCA9450=y，未启用 PF0900，该条件块默认不
              参与编译，不会出现在最终 DTB；若以后启用 PF0900，需要同步
              处理条件块里的 pcal6524 引用；
            - 当前 learn DTS 中这些 NXP 节点也已注释/关闭，因此这里的
              rtc0/panel/adv7535/extcon 注释后不会留下悬空 label 引用；
            - 最小系统阶段不启用 4.1.5 的显示私有驱动。

        最小 unified diff（NXP 模板 -> learn u-boot.dtsi；按删除写法）：

            --- arch/arm/dts/imx93-11x11-evk-u-boot.dtsi
            +++ arch/arm/dts/imx93-11x11-evk-learn-u-boot.dtsi
            @@ -16,7 +16,6 @@
             	aliases {
             		usb_gadget0 = &usbg1;
             		usb_gadget1 = &usbg2;
            -		rtc0 = &pcf2131;
             	};

             	chosen {
            @@ -48,25 +47,6 @@
             		compatible = "synopsys,dw-mipi-dsi";
             		status = "okay";
             	};
            -
            -	rm67199_panel {
            -		compatible = "raydium,rm67199";
            -		reset-gpio = <&adp5585 6 GPIO_ACTIVE_LOW>;
            -		dsi-lanes = <4>;
            -		video-mode = <2>;	/* 0: burst mode
            -					 * 1: non-burst mode with sync event
            -					 * 2: non-burst mode with sync pulse
            -					 */
            -		width-mm = <68>;
            -		height-mm = <121>;
            -		status = "okay";
            -
            -		port {
            -			panel_in: endpoint {
            -				remote-endpoint = <&dsi_out>;
            -			};
            -		};
            -	};
             };

             &A55_0 {
            @@ -197,20 +177,6 @@
             	pinctrl-0 = <&pinctrl_lpi2c1>;
             	pinctrl-1 = <&pinctrl_lpi2c1>;
             	status = "okay";
            -
            -	adv7535: hdmi@3d {
            -		compatible = "adi,adv7535";
            -		reg = <0x3d>;
            -		adi,addr-cec = <0x3c>;
            -		adi,dsi-lanes = <4>;
            -		status = "okay";
            -
            -		port {
            -			adv7535_to_dsi: endpoint {
            -				remote-endpoint = <&dsi_to_adv7535>;
            -			};
            -		};
            -	};
             };

             &lpi2c2 {
            @@ -352,12 +318,10 @@

             &usbotg1 {
             	status = "okay";
            -	extcon = <&ptn5110>;
             };

             &usbotg2 {
             	status = "okay";
            -	extcon = <&ptn5110_2>;
             };

             &s4muap {
            @@ -423,18 +387,4 @@

             &dsi {
             	status = "okay";
            -
            -	ports {
            -		port@1 {
            -			dsi_to_adv7535: endpoint {
            -				remote-endpoint = <&adv7535_to_dsi>;
            -			};
            -		};
            -
            -		port@2 {
            -			dsi_out: endpoint {
            -				remote-endpoint = <&panel_in>;
            -			};
            -		};
            -	};
             };

        补充：实际提交还把 dsi_host、&lcdif、&dphy、&dsi 的 status 从
        "okay" 改为 "disabled"（并保留 // status = "okay"; 注释），因此实际
        diff 比上面的删除型最小 diff 多出这些 status 行变化；后续如启用
        U-Boot 启动 logo/显示，再按实际 panel/bridge 恢复节点、ports 和时序。

        修改后核对（按本文最小 diff 删除节点时，输出应与上面的 diff 一致；
        若使用 `//` 注释保留 NXP 原节点，diff 会多出注释行，这是预期）：

            cd ~/project/hub/uboot-imx
            diff -u \
                --label arch/arm/dts/imx93-11x11-evk-u-boot.dtsi \
                --label arch/arm/dts/imx93-11x11-evk-learn-u-boot.dtsi \
                arch/arm/dts/imx93-11x11-evk-u-boot.dtsi \
                arch/arm/dts/imx93-11x11-evk-learn-u-boot.dtsi

###### 4.2.3.5.4 合入板级代码、头文件和 target/DDR Kconfig

        本轮严格按“目标路径 + cp NXP 模板 + 改动表 + 最小 unified diff”
        处理板级文件；板级命名统一为 learn：

            SYS_VENDOR        = "learn"
            SYS_BOARD         = "imx93_evk_learn"
            SYS_CONFIG_NAME   = "imx93_evk_learn"

        对应路径：

            board/learn/imx93_evk_learn/
            include/configs/imx93_evk_learn.h
            board/learn/imx93_evk_learn/imx93_evk_learn.env

        目标文件与 NXP 模板来源：

            目标文件                                      起点（NXP 模板）/处理
            --------------------------------------------  -------------------------------------------------
            board/learn/imx93_evk_learn/Kconfig           board/freescale/imx93_evk/Kconfig
            board/learn/imx93_evk_learn/Makefile          board/freescale/imx93_evk/Makefile
            board/learn/imx93_evk_learn/imx93_evk_learn.c board/freescale/imx93_evk/imx93_evk.c
            board/learn/imx93_evk_learn/imx93_evk_learn.env board/freescale/imx93_evk/imx93_evk.env
            board/learn/imx93_evk_learn/spl.c             board/freescale/imx93_evk/spl.c
            include/configs/imx93_evk_learn.h             include/configs/imx93_evk.h
            board/learn/imx93_evk_learn/lpddr4x_timing_*.c NXP 仅有结构模板，DDR 数值来自 MYIR 板卡
            arch/arm/mach-imx/imx9/Kconfig               NXP 原文件原地编辑（不新建 imx9-learn 目录）

        不得修改或删除：
            - NXP 原模板 board/freescale/imx93_evk/、include/configs/imx93_evk.h；
            - board/myir/mys_6ulx/：NXP 原 U-Boot 树已有的 MYIR i.MX6UL 板；
            - ~/project/hub/myir-imx-uboot/：MYIR 参考仓库，只读；
            - arch/arm/mach-imx/imx9/Kconfig 中 NXP 原有 target。

###### 4.2.3.5.5 创建目标目录（只需执行一次）

            cd ~/project/hub/uboot-imx
            mkdir -p board/learn/imx93_evk_learn

###### 4.2.3.5.6 board/learn/imx93_evk_learn/Kconfig

            目标路径：board/learn/imx93_evk_learn/Kconfig
            模板：board/freescale/imx93_evk/Kconfig
            创建命令：

                cd ~/project/hub/uboot-imx
                cp board/freescale/imx93_evk/Kconfig \
                   board/learn/imx93_evk_learn/Kconfig

            改动表（行号按 NXP 模板 19 行）：

                行号/位置    操作   内容
                -----------  -----  --------------------------------------------------------
                第 1 行      修改   -if TARGET_IMX93_11X11_EVK || TARGET_IMX93_14X14_EVK
                                    +if TARGET_LMX9X_LEARN_11X11
                第 4 行      修改   -default "imx93_evk"
                                    +default "imx93_evk_learn"
                第 7 行      修改   -default "freescale"
                                    +default "learn"
                第 10 行     修改   -default "imx93_evk"
                                    +default "imx93_evk_learn"
                第 12~18 行  修改   在 NXP 原 IMX93_EVK_LPDDR4X 配置块每行前加 #
                                    （用 # 注释保留 NXP 原配置，效果与删除等价）
                第 12 行后   新增   新增 choice "DDR Size Configuration"，
                                    default LMX9X_LEARN_LPDDR4X_1G；
                                    LMX9X_LEARN_LPDDR4X_1G/2G 都 select IMX9_LPDDR4X

            说明：默认 env 文件名按 SYS_BOARD 自动得到
            board/learn/imx93_evk_learn/imx93_evk_learn.env，不需要设置
            ENV_SOURCE_FILE；SYS_CONFIG_NAME 指向
            include/configs/imx93_evk_learn.h。

            最小 unified diff：

            --- board/freescale/imx93_evk/Kconfig
            +++ board/learn/imx93_evk_learn/Kconfig
            @@ -1,19 +1,35 @@
            -if TARGET_IMX93_11X11_EVK || TARGET_IMX93_14X14_EVK
            +if TARGET_LMX9X_LEARN_11X11

             config SYS_BOARD
            -	default "imx93_evk"
            +	default "imx93_evk_learn"

             config SYS_VENDOR
            -	default "freescale"
            +	default "learn"

             config SYS_CONFIG_NAME
            -	default "imx93_evk"
            +	default "imx93_evk_learn"

            -config IMX93_EVK_LPDDR4X
            -	bool "Using LPDDR4X Timing and PMIC voltage"
            -	default y
            -	select IMX9_LPDDR4X
            +#config IMX93_EVK_LPDDR4X
            +#	bool "Using LPDDR4X Timing and PMIC voltage"
            +#	default y
            +#	select IMX9_LPDDR4X
            +#	help
            +#	  Select the LPDDR4X timing and 0.6V VDDQ
            +
            +choice
            +	prompt "DDR Size Configuration"
            +	default LMX9X_LEARN_LPDDR4X_1G
            +
            +	config LMX9X_LEARN_LPDDR4X_1G
            +		bool "LPDDR4 1GB"
            +		select IMX9_LPDDR4X
            +
            +	config LMX9X_LEARN_LPDDR4X_2G
            +		bool "LPDDR4 2GB"
            +		select IMX9_LPDDR4X
             	help
            -	  Select the LPDDR4X timing and 0.6V VDDQ
            +		Select the LPDDR4X timing and 0.6V VDDQ
            +
            +endchoice

             endif

###### 4.2.3.5.7 board/learn/imx93_evk_learn/Makefile

            目标路径：board/learn/imx93_evk_learn/Makefile
            模板：board/freescale/imx93_evk/Makefile
            创建命令：

                cd ~/project/hub/uboot-imx
                cp board/freescale/imx93_evk/Makefile \
                   board/learn/imx93_evk_learn/Makefile

            改动表（行号按 NXP 模板 16 行）：

                行号/位置    操作   内容
                -----------  -----  --------------------------------------------------------
                第 7 行      修改   -obj-y += imx93_evk.o
                                    +obj-y += imx93_evk_learn.o
                第 8 行后    新增   正式 U-Boot 链接 NXP 公共 mmc 对象：
                                    ifndef CONFIG_XPL_BUILD
                                    obj-y += ../../freescale/common/mmc.o
                                    endif
                第 11~15 行  修改   在 NXP 原 ECC/IMX93_EVK_LPDDR4X 条件块每行前加 #
                                    （用 # 注释保留，效果与删除等价）
                第 15 行后   新增   按 LMX9X_LEARN_LPDDR4X_1G/2G 选择 timing 对象：
                                    obj-$(CONFIG_LMX9X_LEARN_LPDDR4X_1G) +=
                                        lpddr4x_timing_1g.o lpddr4x_timing_1866mts_1g.o
                                    obj-$(CONFIG_LMX9X_LEARN_LPDDR4X_2G) +=
                                        lpddr4x_timing_2g.o lpddr4x_timing_1866mts_2g.o

            最小 unified diff：

            --- board/freescale/imx93_evk/Makefile
            +++ board/learn/imx93_evk_learn/Makefile
            @@ -4,13 +4,19 @@
             # SPDX-License-Identifier:      GPL-2.0+
             #

            -obj-y += imx93_evk.o
            +obj-y += imx93_evk_learn.o
            +
            +ifndef CONFIG_XPL_BUILD
            +obj-y += ../../freescale/common/mmc.o
            +endif

             ifdef CONFIG_XPL_BUILD
             obj-y += spl.o
            -ifdef CONFIG_IMX9_DRAM_INLINE_ECC
            -obj-$(CONFIG_IMX93_EVK_LPDDR4X) += lpddr4x_timing_ecc.o lpddr4x_timing_1866mts_ecc.o
            -else
            -obj-$(CONFIG_IMX93_EVK_LPDDR4X) += lpddr4x_timing.o lpddr4x_timing_1866mts.o
            -endif
            +# ifdef CONFIG_IMX9_DRAM_INLINE_ECC
            +# obj-$(CONFIG_IMX93_EVK_LPDDR4X) += lpddr4x_timing_ecc.o lpddr4x_timing_1866mts_ecc.o
            +# else
            +# obj-$(CONFIG_IMX93_EVK_LPDDR4X) += lpddr4x_timing.o lpddr4x_timing_1866mts.o
            +# endif
            +obj-$(CONFIG_LMX9X_LEARN_LPDDR4X_1G) += lpddr4x_timing_1g.o lpddr4x_timing_1866mts_1g.o
            +obj-$(CONFIG_LMX9X_LEARN_LPDDR4X_2G) += lpddr4x_timing_2g.o lpddr4x_timing_1866mts_2g.o
             endif

            说明：SYS_VENDOR 从 freescale 改为 learn 后，顶层 Makefile 不会再
            自动编译 board/freescale/common/mmc.c，必须显式链接
            board/freescale/common/mmc.o（路径为
            ../../freescale/common/mmc.o）；否则 U-Boot 链接阶段会报
            board_late_mmc_env_init 和 mmc_map_to_kernel_blk 未定义。
            SPL 不使用这两个符号，因此用 ifndef CONFIG_XPL_BUILD 只在正式
            U-Boot 中链接。

###### 4.2.3.5.8 board/learn/imx93_evk_learn/imx93_evk_learn.c

            目标路径：board/learn/imx93_evk_learn/imx93_evk_learn.c
            模板：board/freescale/imx93_evk/imx93_evk.c
            创建命令：

                cd ~/project/hub/uboot-imx
                cp board/freescale/imx93_evk/imx93_evk.c \
                   board/learn/imx93_evk_learn/imx93_evk_learn.c

            改动表（行号按 NXP 模板 344 行；实际文件采用 // 注释保留 NXP 原代码）：

                行号/位置    操作   内容
                -----------  -----  --------------------------------------------------------
                第 17 行     修改   在 #include "../common/tcpc.h" 前加 //
                                    （fork 未移植 board/learn/common，且 TCPC 未启用）
                第 22 行后   新增   #include <linux/delay.h>
                                    #include <timestamp.h>
                                    #include <version.h>
                第 62~246 行 修改   在 NXP TCPC/PD 整块每行前加 // 注释保留
                                    （#ifdef CONFIG_USB_TCPC ... #endif，含
                                    setup_pd_switch、pd_switch_snk_enable、
                                    setup_typec、board_usb_init、board_usb_cleanup、
                                    board_ehci_usb_phy_mode 等；注释后不参与编译）
                第 261~303 行 修改  将 NXP board_gpio_init() 原逻辑逐行 // 注释保留，
                                    并新增 MYIR 的 GPIO3_22/GPIO3_24 网卡 PHY
                                    复位时序（lookup GPIO3_22/24、request、
                                    set_dir OUT、置 1、udelay(10000)、置 0）
                第 307~309 行 修改  在 board_init() 的 #ifdef CONFIG_USB_TCPC /
                                    setup_typec(); / #endif 三行前加 // 注释
                第 334 行前   新增   env_set("u-boot_version",
                                    PLAIN_VERSION"("U_BOOT_DATE"-"U_BOOT_TIME")");
                其余         保留   UART pinctrl、EFI capsule、setup_fec、
                                    board_phy_config、board_late_init 的 MMC/sec_boot/
                                    board_name/board_rev、fastboot recovery stub 等

            最小 unified diff：

            --- board/freescale/imx93_evk/imx93_evk.c
            +++ board/learn/imx93_evk_learn/imx93_evk_learn.c
            @@ -14,12 +14,15 @@
             #include <asm/arch-imx9/imx93_pins.h>
             #include <asm/arch/clock.h>
             #include <power/pmic.h>
            -#include "../common/tcpc.h"
            +// #include "../common/tcpc.h"
             #include <dm/device.h>
             #include <dm/uclass.h>
             #include <usb.h>
             #include <dwc3-uboot.h>
             #include <asm/gpio.h>
            +#include <linux/delay.h>
            +#include <timestamp.h>
            +#include <version.h>

             DECLARE_GLOBAL_DATA_PTR;

            @@ -59,191 +62,191 @@
             	return 0;
             }

            -#ifdef CONFIG_USB_TCPC
            -struct tcpc_port port1;
            -struct tcpc_port port2;
            -struct tcpc_port portpd;
            -
            -static int setup_pd_switch(uint8_t i2c_bus, uint8_t addr)
            -{
            -	struct udevice *bus;
            -	struct udevice *i2c_dev = NULL;
            -	int ret;
            -	uint8_t valb;
            -
            -	ret = uclass_get_device_by_seq(UCLASS_I2C, i2c_bus, &bus);
            -	if (ret) {
            -		printf("%s: Can't find bus\n", __func__);
            -		return -EINVAL;
            -	}
            -
            -	ret = dm_i2c_probe(bus, addr, 0, &i2c_dev);
            -	if (ret) {
            -		printf("%s: Can't find device id=0x%x\n",
            -			__func__, addr);
            -		return -ENODEV;
            -	}
            -
            -	ret = dm_i2c_read(i2c_dev, 0xB, &valb, 1);
            -	if (ret) {
            -		printf("%s dm_i2c_read failed, err %d\n", __func__, ret);
            -		return -EIO;
            -	}
            -	valb |= 0x4; /* Set DB_EXIT to exit dead battery mode */
            -	ret = dm_i2c_write(i2c_dev, 0xB, (const uint8_t *)&valb, 1);
            -	if (ret) {
            -		printf("%s dm_i2c_write failed, err %d\n", __func__, ret);
            -		return -EIO;
            -	}
            -
            -	/* Set OVP threshold to 23V */
            -	valb = 0x6;
            -	ret = dm_i2c_write(i2c_dev, 0x8, (const uint8_t *)&valb, 1);
            -	if (ret) {
            -		printf("%s dm_i2c_write failed, err %d\n", __func__, ret);
            -		return -EIO;
            -	}
            -
            -	return 0;
            -}
            -
            -int pd_switch_snk_enable(struct tcpc_port *port)
            -{
            -	if (port == &port1) {
            -		debug("Setup pd switch on port 1\n");
            -		return setup_pd_switch(2, 0x71);
            -	} else if (port == &port2) {
            -		debug("Setup pd switch on port 2\n");
            -		return setup_pd_switch(2, 0x73);
            -	} else
            -		return -EINVAL;
            -}
            -
            -struct tcpc_port_config portpd_config = {
            -	.i2c_bus = 2, /*i2c3*/
            -	.addr = 0x52,
            -	.port_type = TYPEC_PORT_UFP,
            -	.max_snk_mv = 20000,
            -	.max_snk_ma = 3000,
            -	.max_snk_mw = 15000,
            -	.op_snk_mv = 9000,
            -};
            -
            -struct tcpc_port_config port1_config = {
            -	.i2c_bus = 2, /*i2c3*/
            -	.addr = 0x50,
            -	.port_type = TYPEC_PORT_UFP,
            -	.max_snk_mv = 5000,
            -	.max_snk_ma = 3000,
            -	.max_snk_mw = 40000,
            -	.op_snk_mv = 9000,
            -	.switch_setup_func = &pd_switch_snk_enable,
            -	.disable_pd = true,
            -};
            -
            -struct tcpc_port_config port2_config = {
            -	.i2c_bus = 2, /*i2c3*/
            -	.addr = 0x51,
            -	.port_type = TYPEC_PORT_UFP,
            -	.max_snk_mv = 9000,
            -	.max_snk_ma = 3000,
            -	.max_snk_mw = 40000,
            -	.op_snk_mv = 9000,
            -	.switch_setup_func = &pd_switch_snk_enable,
            -	.disable_pd = true,
            -};
            -
            -static int setup_typec(void)
            -{
            -	int ret;
            -
            -	debug("tcpc_init port pd\n");
            -	ret = tcpc_init(&portpd, portpd_config, NULL);
            -	if (ret) {
            -		printf("%s: tcpc portpd init failed, err=%d\n",
            -		       __func__, ret);
            -	}
            -
            -	debug("tcpc_init port 2\n");
            -	ret = tcpc_init(&port2, port2_config, NULL);
            -	if (ret) {
            -		printf("%s: tcpc port2 init failed, err=%d\n",
            -		       __func__, ret);
            -	}
            -
            -	debug("tcpc_init port 1\n");
            -	ret = tcpc_init(&port1, port1_config, NULL);
            -	if (ret) {
            -		printf("%s: tcpc port1 init failed, err=%d\n",
            -		       __func__, ret);
            -	}
            -
            -	return ret;
            -}
            -
            -int board_usb_init(int index, enum usb_init_type init)
            -{
            -	int ret = 0;
            -	struct tcpc_port *port_ptr;
            -
            -	debug("board_usb_init %d, type %d\n", index, init);
            -
            -	if (index == 0)
            -		port_ptr = &port1;
            -	else
            -		port_ptr = &port2;
            -
            -	if (init == USB_INIT_HOST)
            -		ret = tcpc_setup_dfp_mode(port_ptr);
            -	else
            -		ret = tcpc_setup_ufp_mode(port_ptr);
            -
            -	return ret;
            -}
            -
            -int board_usb_cleanup(int index, enum usb_init_type init)
            -{
            -	int ret = 0;
            -
            -	debug("board_usb_cleanup %d, type %d\n", index, init);
            -
            -	if (init == USB_INIT_HOST) {
            -		if (index == 0)
            -			ret = tcpc_disable_src_vbus(&port1);
            -		else
            -			ret = tcpc_disable_src_vbus(&port2);
            -	}
            -
            -	return ret;
            -}
            -
            -int board_ehci_usb_phy_mode(struct udevice *dev)
            -{
            -	int ret = 0;
            -	enum typec_cc_polarity pol;
            -	enum typec_cc_state state;
            -	struct tcpc_port *port_ptr;
            -
            -	debug("%s %d\n", __func__, dev_seq(dev));
            -
            -	if (dev_seq(dev) == 0)
            -		port_ptr = &port1;
            -	else
            -		port_ptr = &port2;
            -
            -	tcpc_setup_ufp_mode(port_ptr);
            -
            -	ret = tcpc_get_cc_status(port_ptr, &pol, &state);
            -
            -	tcpc_print_log(port_ptr);
            -	if (!ret) {
            -		if (state == TYPEC_STATE_SRC_RD_RA || state == TYPEC_STATE_SRC_RD)
            -			return USB_INIT_HOST;
            -	}
            -
            -	return USB_INIT_DEVICE;
            -}
            -#endif
            +// #ifdef CONFIG_USB_TCPC
            +// struct tcpc_port port1;
            +// struct tcpc_port port2;
            +// struct tcpc_port portpd;
            +
            +// static int setup_pd_switch(uint8_t i2c_bus, uint8_t addr)
            +// {
            +// 	struct udevice *bus;
            +// 	struct udevice *i2c_dev = NULL;
            +// 	int ret;
            +// 	uint8_t valb;
            +
            +// 	ret = uclass_get_device_by_seq(UCLASS_I2C, i2c_bus, &bus);
            +// 	if (ret) {
            +// 		printf("%s: Can't find bus\n", __func__);
            +// 		return -EINVAL;
            +// 	}
            +
            +// 	ret = dm_i2c_probe(bus, addr, 0, &i2c_dev);
            +// 	if (ret) {
            +// 		printf("%s: Can't find device id=0x%x\n",
            +// 			__func__, addr);
            +// 		return -ENODEV;
            +// 	}
            +
            +// 	ret = dm_i2c_read(i2c_dev, 0xB, &valb, 1);
            +// 	if (ret) {
            +// 		printf("%s dm_i2c_read failed, err %d\n", __func__, ret);
            +// 		return -EIO;
            +// 	}
            +// 	valb |= 0x4; /* Set DB_EXIT to exit dead battery mode */
            +// 	ret = dm_i2c_write(i2c_dev, 0xB, (const uint8_t *)&valb, 1);
            +// 	if (ret) {
            +// 		printf("%s dm_i2c_write failed, err %d\n", __func__, ret);
            +// 		return -EIO;
            +// 	}
            +
            +// 	/* Set OVP threshold to 23V */
            +// 	valb = 0x6;
            +// 	ret = dm_i2c_write(i2c_dev, 0x8, (const uint8_t *)&valb, 1);
            +// 	if (ret) {
            +// 		printf("%s dm_i2c_write failed, err %d\n", __func__, ret);
            +// 		return -EIO;
            +// 	}
            +
            +// 	return 0;
            +// }
            +
            +// int pd_switch_snk_enable(struct tcpc_port *port)
            +// {
            +// 	if (port == &port1) {
            +// 		debug("Setup pd switch on port 1\n");
            +// 		return setup_pd_switch(2, 0x71);
            +// 	} else if (port == &port2) {
            +// 		debug("Setup pd switch on port 2\n");
            +// 		return setup_pd_switch(2, 0x73);
            +// 	} else
            +// 		return -EINVAL;
            +// }
            +
            +// struct tcpc_port_config portpd_config = {
            +// 	.i2c_bus = 2, /*i2c3*/
            +// 	.addr = 0x52,
            +// 	.port_type = TYPEC_PORT_UFP,
            +// 	.max_snk_mv = 20000,
            +// 	.max_snk_ma = 3000,
            +// 	.max_snk_mw = 15000,
            +// 	.op_snk_mv = 9000,
            +// };
            +
            +// struct tcpc_port_config port1_config = {
            +// 	.i2c_bus = 2, /*i2c3*/
            +// 	.addr = 0x50,
            +// 	.port_type = TYPEC_PORT_UFP,
            +// 	.max_snk_mv = 5000,
            +// 	.max_snk_ma = 3000,
            +// 	.max_snk_mw = 40000,
            +// 	.op_snk_mv = 9000,
            +// 	.switch_setup_func = &pd_switch_snk_enable,
            +// 	.disable_pd = true,
            +// };
            +
            +// struct tcpc_port_config port2_config = {
            +// 	.i2c_bus = 2, /*i2c3*/
            +// 	.addr = 0x51,
            +// 	.port_type = TYPEC_PORT_UFP,
            +// 	.max_snk_mv = 9000,
            +// 	.max_snk_ma = 3000,
            +// 	.max_snk_mw = 40000,
            +// 	.op_snk_mv = 9000,
            +// 	.switch_setup_func = &pd_switch_snk_enable,
            +// 	.disable_pd = true,
            +// };
            +
            +// static int setup_typec(void)
            +// {
            +// 	int ret;
            +
            +// 	debug("tcpc_init port pd\n");
            +// 	ret = tcpc_init(&portpd, portpd_config, NULL);
            +// 	if (ret) {
            +// 		printf("%s: tcpc portpd init failed, err=%d\n",
            +// 		       __func__, ret);
            +// 	}
            +
            +// 	debug("tcpc_init port 2\n");
            +// 	ret = tcpc_init(&port2, port2_config, NULL);
            +// 	if (ret) {
            +// 		printf("%s: tcpc port2 init failed, err=%d\n",
            +// 		       __func__, ret);
            +// 	}
            +
            +// 	debug("tcpc_init port 1\n");
            +// 	ret = tcpc_init(&port1, port1_config, NULL);
            +// 	if (ret) {
            +// 		printf("%s: tcpc port1 init failed, err=%d\n",
            +// 		       __func__, ret);
            +// 	}
            +
            +// 	return ret;
            +// }
            +
            +// int board_usb_init(int index, enum usb_init_type init)
            +// {
            +// 	int ret = 0;
            +// 	struct tcpc_port *port_ptr;
            +
            +// 	debug("board_usb_init %d, type %d\n", index, init);
            +
            +// 	if (index == 0)
            +// 		port_ptr = &port1;
            +// 	else
            +// 		port_ptr = &port2;
            +
            +// 	if (init == USB_INIT_HOST)
            +// 		ret = tcpc_setup_dfp_mode(port_ptr);
            +// 	else
            +// 		ret = tcpc_setup_ufp_mode(port_ptr);
            +
            +// 	return ret;
            +// }
            +
            +// int board_usb_cleanup(int index, enum usb_init_type init)
            +// {
            +// 	int ret = 0;
            +
            +// 	debug("board_usb_cleanup %d, type %d\n", index, init);
            +
            +// 	if (init == USB_INIT_HOST) {
            +// 		if (index == 0)
            +// 			ret = tcpc_disable_src_vbus(&port1);
            +// 		else
            +// 			ret = tcpc_disable_src_vbus(&port2);
            +// 	}
            +
            +// 	return ret;
            +// }
            +
            +// int board_ehci_usb_phy_mode(struct udevice *dev)
            +// {
            +// 	int ret = 0;
            +// 	enum typec_cc_polarity pol;
            +// 	enum typec_cc_state state;
            +// 	struct tcpc_port *port_ptr;
            +
            +// 	debug("%s %d\n", __func__, dev_seq(dev));
            +
            +// 	if (dev_seq(dev) == 0)
            +// 		port_ptr = &port1;
            +// 	else
            +// 		port_ptr = &port2;
            +
            +// 	tcpc_setup_ufp_mode(port_ptr);
            +
            +// 	ret = tcpc_get_cc_status(port_ptr, &pol, &state);
            +
            +// 	tcpc_print_log(port_ptr);
            +// 	if (!ret) {
            +// 		if (state == TYPEC_STATE_SRC_RD_RA || state == TYPEC_STATE_SRC_RD)
            +// 			return USB_INIT_HOST;
            +// 	}
            +
            +// 	return USB_INIT_DEVICE;
            +// }
            +// #endif

             static int setup_fec(void)
             {
            @@ -260,53 +263,80 @@

             static void board_gpio_init(void)
             {
            -	struct gpio_desc desc;
            +	// struct gpio_desc desc;
            +	struct gpio_desc desc_eth0;
            +	struct gpio_desc desc_eth1;
             	int ret;

            -	/* Enable EXT1_PWREN for PCIE_3.3V */
            -	ret = dm_gpio_lookup_name("gpio@22_13", &desc);
            +	// /* Enable EXT1_PWREN for PCIE_3.3V */
            +	// ret = dm_gpio_lookup_name("gpio@22_13", &desc);
            +	// if (ret)
            +	// 	return;
            +
            +	// ret = dm_gpio_request(&desc, "EXT1_PWREN");
            +	// if (ret)
            +	// 	return;
            +
            +	// dm_gpio_set_dir_flags(&desc, GPIOD_IS_OUT);
            +	// dm_gpio_set_value(&desc, 1);
            +
            +	// /* Deassert SD3_nRST */
            +	// ret = dm_gpio_lookup_name("gpio@22_12", &desc);
            +	// if (ret)
            +	// 	return;
            +
            +	// ret = dm_gpio_request(&desc, "SD3_nRST");
            +	// if (ret)
            +	// 	return;
            +
            +	// dm_gpio_set_dir_flags(&desc, GPIOD_IS_OUT);
            +	// dm_gpio_set_value(&desc, 1);
            +
            +	// if (IS_ENABLED(CONFIG_TARGET_IMX93_14X14_EVK)) {
            +	// 	/* Enable I2C_LS_EN levelshift */
            +	// 	ret = dm_gpio_lookup_name("gpio@20_16", &desc);
            +	// 	if (ret)
            +	// 		return;
            +
            +	// 	ret = dm_gpio_request(&desc, "I2C_LS_EN");
            +	// 	if (ret)
            +	// 		return;
            +
            +	// 	dm_gpio_set_dir_flags(&desc, GPIOD_IS_OUT);
            +	// 	dm_gpio_set_value(&desc, 1);
            +	// }
            +
            +	/* Reset ETH0  ETH1 PHY */
            +	ret = dm_gpio_lookup_name("GPIO3_22", &desc_eth0);
             	if (ret)
             		return;

            -	ret = dm_gpio_request(&desc, "EXT1_PWREN");
            +	ret = dm_gpio_request(&desc_eth0, "eth0_rst");
             	if (ret)
             		return;

            -	dm_gpio_set_dir_flags(&desc, GPIOD_IS_OUT);
            -	dm_gpio_set_value(&desc, 1);
            -
            -	/* Deassert SD3_nRST */
            -	ret = dm_gpio_lookup_name("gpio@22_12", &desc);
            +	ret = dm_gpio_lookup_name("GPIO3_24", &desc_eth1);
             	if (ret)
             		return;

            -	ret = dm_gpio_request(&desc, "SD3_nRST");
            +	ret = dm_gpio_request(&desc_eth1, "eth1_rst");
             	if (ret)
             		return;
            -
            -	dm_gpio_set_dir_flags(&desc, GPIOD_IS_OUT);
            -	dm_gpio_set_value(&desc, 1);
            -
            -	if (IS_ENABLED(CONFIG_TARGET_IMX93_14X14_EVK)) {
            -		/* Enable I2C_LS_EN levelshift */
            -		ret = dm_gpio_lookup_name("gpio@20_16", &desc);
            -		if (ret)
            -			return;
            -
            -		ret = dm_gpio_request(&desc, "I2C_LS_EN");
            -		if (ret)
            -			return;
            -
            -		dm_gpio_set_dir_flags(&desc, GPIOD_IS_OUT);
            -		dm_gpio_set_value(&desc, 1);
            -	}
            +	dm_gpio_set_dir_flags(&desc_eth0, GPIOD_IS_OUT);
            +	dm_gpio_set_value(&desc_eth0, 1);
            +	dm_gpio_set_dir_flags(&desc_eth1, GPIOD_IS_OUT);
            +	dm_gpio_set_value(&desc_eth1, 1);
            +
            +	udelay(10000);
            +	dm_gpio_set_value(&desc_eth0, 0);
            +	dm_gpio_set_value(&desc_eth1, 0);
             }

             int board_init(void)
             {
            -#ifdef CONFIG_USB_TCPC
            -	setup_typec();
            -#endif
            +// #ifdef CONFIG_USB_TCPC
            +// 	setup_typec();
            +// #endif

             	if (IS_ENABLED(CONFIG_FEC_MXC))
             		setup_fec();
            @@ -331,6 +361,7 @@
             	env_set("board_name", "11X11_EVK");
             	env_set("board_rev", "iMX93");
             #endif
            +	env_set("u-boot_version", PLAIN_VERSION"("U_BOOT_DATE"-"U_BOOT_TIME")");
             	return 0;
             }


###### 4.2.3.5.9 board/learn/imx93_evk_learn/imx93_evk_learn.env

            目标路径：board/learn/imx93_evk_learn/imx93_evk_learn.env
            模板：board/freescale/imx93_evk/imx93_evk.env
            创建命令：

                cd ~/project/hub/uboot-imx
                cp board/freescale/imx93_evk/imx93_evk.env \
                   board/learn/imx93_evk_learn/imx93_evk_learn.env

            改动表（行号按 NXP 模板 129 行）：

                行号/位置    操作   内容
                -----------  -----  --------------------------------------------------------
                第 51 行     不修改 cntr_file 保持 os_cntr_signed.bin（基础 DTB +
                                    secure-boot 使用；切 HDMI DTB 后再改
                                    os_cntr_signed_hdmi.bin）
                第 61 行后   新增   loglevel=5
                第 61 行后   新增   fbcon=font:VGA8x16,rotate:0,margin:0x000000,
                                    logo-pos:center,logo-count:1
                第 62 行     修改   mmcargs=... 增加 loglevel=${loglevel}
                                    fbcon=${fbcon}，并以 TAB 缩进续行增加
                                    cur_slot=${bootslot} U-Boot_ver=${u-boot_version}
                第 104 行后  新增   bootslot=dualA、u-boot_version=null、usb_port=1、
                                    post_opt=saveenv、adjustbootsourceA/B、
                                    altbootusb/altbootsingle/altbootdual/
                                    altbootRollbackA/B、swuargs、loadswuimage/
                                    loadswufdt/loadswuramdisk、swuboot、altbootcmd
                第 105~108 行 修改  bsp_bootcmd 中将 NXP 原 mmc dev/mmc rescan 两行
                                    用 // 注释保留（不能用 #），增加
                                    singlerescue/adjustbootsource 处理，并把
                                    mmc dev 与 mmc rescan 合并到同一行

            说明：环境文件名必须是 imx93_evk_learn.env；U-Boot 默认按
            board/<vendor>/<board>/<CONFIG_SYS_BOARD>.env 查找，当前
            SYS_BOARD="imx93_evk_learn"，正好匹配，不需要 ENV_SOURCE_FILE。
            注意：.env 文件会先经过 C 预处理器，普通注释必须用 // 或
            /* ... */，不能用 #；# 只用于 #include/#ifdef/#else/#endif 等
            预处理指令，写成 # if ... 会被当成 #if 而报错。

            最小 unified diff：

            --- board/freescale/imx93_evk/imx93_evk.env
            +++ board/learn/imx93_evk_learn/imx93_evk_learn.env
            @@ -59,7 +59,10 @@
             mmcpart=1
             mmcroot=/dev/mmcblk1p2 rootwait rw
             mmcautodetect=yes
            -mmcargs=setenv bootargs ${jh_clk} ${mcore_clk} console=${console} root=${mmcroot}
            +loglevel=5
            +fbcon=font:VGA8x16,rotate:0,margin:0x000000,logo-pos:center,logo-count:1
            +mmcargs=setenv bootargs ${jh_clk} ${mcore_clk} console=${console} root=${mmcroot} loglevel=${loglevel} fbcon=${fbcon}
            +	cur_slot=${bootslot} U-Boot_ver=${u-boot_version}
             prepare_mcore=setenv mcore_clk clk-imx93.mcore_booted
             kernel_addr_r=CONFIG_SYS_LOAD_ADDR
             loadbootscript=fatload mmc ${mmcdev}:${mmcpart} ${loadaddr} ${script};
            @@ -102,10 +105,56 @@
             			echo WARN: Cannot load the DT;
             		fi;
             	fi;
            +
            +bootslot=dualA
            +u-boot_version=null
            +usb_port=1
            +post_opt=saveenv
            +adjustbootsource=if test ${bootslot} = dualA || test ${bootslot} = singlenormal; then
            +					run adjustbootsourceA;
            +				fi;
            +				if test ${bootslot} = dualB; then
            +					run adjustbootsourceB;
            +				fi;
            +altbootusb=echo Boot Fail! Get into usb fastboot download.;fastboot usb ${usb_port}
            +altbootsingle=if test ${bootslot} = singlerescue; then
            +				run altbootusb;
            +			fi;
            +			if test ${bootslot} = singlenormal; then
            +				run swuboot;
            +			fi;
            +adjustbootsourceB=echo RootFs Slot B; setenv mmcpart 3; setenv mmcroot /dev/mmcblk${mmcdev}p4 rootwait rw
            +adjustbootsourceA=echo RootFs Slot A; setenv mmcpart 1; setenv mmcroot /dev/mmcblk${mmcdev}p2 rootwait rw
            +altbootRollbackB=echo Rolling back to slot dualB; setenv bootslot dualB; run post_opt; run bootcmd
            +altbootRollbackA=echo Rolling back to slot dualA; setenv bootslot dualA; run post_opt; run bootcmd
            +altbootdual=if test ${bootslot} = dualA; then
            +				run altbootRollbackB;
            +			fi;
            +			if test ${bootslot} = dualB; then
            +				run altbootRollbackA;
            +			fi;
            +swuargs=setenv bootargs console=${console},${baudrate} earlycon=${earlycon},${baudrate}
            +        cur_slot=${bootslot} U-Boot_ver=${u-boot_version}
            +loadswuimage=mmc read  ${loadaddr} 0x4000 0x15000
            +loadswufdt=mmc read  ${fdt_addr} 0x19000 0x200
            +loadswuramdisk=mmc read  ${initrd_addr} 0x1B000 0x21000
            +swuboot=echo swuboot ramdisk; run loadswuimage; run loadswufdt; run loadswuramdisk; run swuargs; booti ${loadaddr} ${initrd_addr} ${fdt_addr}
            +altbootcmd=if test ${bootslot} = singlerescue || test ${bootslot} = singlenormal; then
            +				run altbootsingle;
            +			fi;
            +			if test ${bootslot} = dualA || test ${bootslot} = dualB; then
            +				run altbootdual;
            +			fi;
            +
             bsp_bootcmd=
             	echo Running BSP bootcmd ...;
            -	mmc dev ${mmcdev};
            -	if mmc rescan; then
            +	// mmc dev ${mmcdev};
            +	// if mmc rescan; then
            +	if test ${bootslot} = singlerescue; then
            +		run swuboot;
            +	fi;
            +	run adjustbootsource;
            +	mmc dev ${mmcdev};if mmc rescan; then
             		if run loadbootscript; then
             			run bootscript;
             		else

###### 4.2.3.5.10 env 中各项改动的逐项说明（相对 NXP 模板）

            当前实际 imx93_evk_learn.env 保留 NXP 的
            cntr_file=os_cntr_signed.bin（适合基础 DTB + secure-boot），
            其余改动逐项说明如下，便于判断哪些必须保留、哪些只服务于
            A/B/SWUpdate/显示功能。

            (1) cntr_file（NXP 第 51 行）

                当前值：cntr_file=os_cntr_signed.bin（未改）

                作用：安全启动分支中 loadcntr 从启动分区加载的
                Linux kernel+DTB AHAB 容器文件名：
                    loadcntr=fatload mmc ${mmcdev}:${mmcpart}
                                    ${cntr_addr} ${cntr_file}
                cntr_file 只在 sec_boot=yes 时使用；安全启动关闭时
                （默认关闭）启动走 loadimage -> loadfdt -> boot_os，
                该变量不参与正常启动，也不会加载任何 os_cntr_signed*.bin。
                learn 最小系统当前使用基础 DTB imx93-11x11-evk-learn.dtb，
                因此保持 os_cntr_signed.bin；等切换到 HDMI 变体且开启
                secure-boot 时再改成 os_cntr_signed_hdmi.bin。
                映射关系（由 imx-boot 签名脚本生成）：
                    基础 DTB -> os_cntr_signed.bin
                    HDMI     -> os_cntr_signed_hdmi.bin
                    LVDS     -> os_cntr_signed_lvds.bin
                    RGB      -> os_cntr_signed_rgb.bin

            (2) loglevel=5（第 61 行后新增）

                作用：通过 mmcargs 传给 Linux 内核的日志级别
                    loglevel=5
                必要性：不是启动必需项；属于调试/日志可读性配置，
                与 MYIR 行为保持一致时可保留，不影响基础启动。

            (3) fbcon=...（第 61 行后新增）

                fbcon=font:VGA8x16,rotate:0,margin:0x000000,logo-pos:center,logo-count:1

                作用：给 Linux framebuffer console 设置字体、旋转、边距、
                logo 位置/数量；属于显示相关参数。最小无显示/基础 DTB
                启动不需要；后续 4.1.5 显示功能完成后按所选屏幕保留/调整。

            (4) mmcargs 修改（第 62 行）

                NXP:
                    mmcargs=setenv bootargs ${jh_clk} ${mcore_clk}
                            console=${console} root=${mmcroot}
                MYIR:
                    mmcargs=setenv bootargs ${jh_clk} ${mcore_clk}
                            console=${console} root=${mmcroot}
                            loglevel=${loglevel} fbcon=${fbcon}
                            cur_slot=${bootslot} U-Boot_ver=${u-boot_version}

                作用：
                    - 增加 loglevel/fbcon：把上面两个变量传给内核；
                    - 增加 cur_slot=${bootslot}：告诉 rootfs/SWUpdate 当前
                      A/B 槽（供运行时脚本读取）；
                    - 增加 U-Boot_ver=${u-boot_version}：传给用户态，
                      变量值由 board_late_init() 中的 env_set("u-boot_version")
                      写入；
                    - 原有 console/root/jh_clk/mcore_clk 仍是正常启动必需。
                必要性：console/root 等原有部分必需；cur_slot、U-Boot_ver、
                loglevel、fbcon 属于 MYIR 的槽位/显示/调试附加项。

            (5) bootslot=dualA 及 A/B 槽变量

                bootslot=dualA                默认根文件系统槽
                adjustbootsourceA/B           按槽位设置 mmcpart/mmcroot
                adjustbootsource              根据 bootslot 调用 A 或 B
                altbootRollbackA/B            启动失败回滚槽位并 saveenv
                altbootdual                   双槽回滚分支
                以上用于 MYIR 的 A/B 双根文件系统启动。最小系统若只做
                单分区启动，可以不引入；但 MYIR 的 bsp_bootcmd 会执行
                run adjustbootsource，因此若保留 MYIR bsp_bootcmd，必须
                同时保留 bootslot 和 adjustbootsourceA/B。

            (6) u-boot_version=null

                作用：环境变量的初始占位值；U-Boot 运行时 board_late_init()
                会把 u-boot_version 重新设置为
                    PLAIN_VERSION"("U_BOOT_DATE"-"U_BOOT_TIME")
                供 mmcargs/swuargs 中的 U-Boot_ver 使用。保留它是为了让
                mmcargs 的变量引用始终有定义。

            (7) usb_port=1、post_opt=saveenv、altbootusb/altbootsingle

                作用：USB fastboot rescue、失败回滚后保存环境、单槽
                rescue/normal 模式的分支。属于恢复/救援功能，最小系统
                正常启动不需要；若保留 altbootcmd 应一起保留它们。

            (8) swuargs、loadswuimage、loadswufdt、loadswuramdisk、swuboot

                作用：MYIR SWUpdate 恢复模式从 eMMC 固定偏移加载并启动
                ramdisk：
                    Image   mmc read 偏移 0x4000 长度 0x15000
                    DTB     mmc read 偏移 0x19000 长度 0x200
                    ramdisk mmc read 偏移 0x1B000 长度 0x21000
                并设置 swuargs 后 booti。
                必要性：仅在使用 MYIR SWUpdate/rescue 启动流程时需要，
                普通 cmdline 启动不需要；若不用，可连同 bsp_bootcmd 中
                singlerescue 分支一起删减。

            (9) bsp_bootcmd 修改（第 105~108 行）

                作用：
                    - NXP 原 mmc dev ${mmcdev}; / if mmc rescan; then 两行
                      用 // 注释保留（不能用 #，会被 cpp 当成预处理指令）；
                    - singlerescue 时直接 run swuboot；
                    - 启动 mmc 前 run adjustbootsource 选择 A/B 槽；
                    - 把 mmc dev ${mmcdev} 与 if mmc rescan 合并为一行。
                NXP 原有功能仍保留：优先 loadbootscript，否则按 sec_boot
                选择 loadcntr（安全启动）或 loadimage（普通启动），再进
                mmcboot/netboot。

            (10) 保留的 NXP 基础启动必需项

                defconfig 中：
                    CONFIG_BOOTCOMMAND="run sr_ir_v2_cmd;bootflow scan -lb; run bsp_bootcmd"
                因此以下部分不能随意删：
                    sr_ir_v2_cmd 及 nodes（fdt rm 节点列表）
                    fdtfile=CONFIG_DEFAULT_FDT_FILE
                    image=Image
                    mmcdev/mmcpart/mmcroot/mmcargs/console/boot_targets
                    loadimage/loadfdt/mmcboot/boot_os/bsp_bootcmd
                    地址类变量 fdt_addr_r/fdt_addr/loadaddr/bootm_size 等
                安全启动分支还需：
                    sec_boot=yes/no（由 CONFIG_AHAB_BOOT 决定）
                    cntr_addr/cntr_file/loadcntr/auth_os
                默认安全启动关闭时 sec_boot=no，上述安全启动变量不参与
                正常启动。

###### 4.2.3.5.11 os_cntr_signed_hdmi.bin 在哪里、由谁生成

            它不是 U-Boot 源码树里的文件，也不需要手写或提交到 U-Boot；
            它是开启 secure-boot 后由 Yocto 构建 imx-boot 时生成的构建
            产物。按本文 6.6.3：

                生成配方：meta-learn/recipes-bsp/imx-mkimage/
                          imx-boot_1.0.bbappend
                实际参考：meta-myir-bsp/recipes-bsp/imx-mkimage/
                          imx-boot_1.0.bb

            流程：
                1) machine conf 的 KERNEL_DEVICETREE 列出：
                    imx93-11x11-evk-learn.dtb
                    imx93-11x11-evk-learn-hdmi.dtb
                    imx93-11x11-evk-learn-lvds.dtb
                    imx93-11x11-evk-learn-rgb.dtb
                2) 当 DISTRO_FEATURES 含 secure-boot 时：
                    UBOOT_SIGN_ENABLE=1
                    KERNEL_CONTAINER_TARGETS=1
                3) imx-boot 的 do_compile:append() 遍历 KERNEL_DEVICETREE：
                    - 对基础 dtb：
                        make ... flash_kernel -> flash_os.bin
                        cst -i csf_linux_img.txt -> os_cntr_signed.bin
                    - 对 -hdmi.dtb：
                        make ... flash_kernel -> flash_os_hdmi.bin
                        cst -i csf_linux_hdmi_img.txt ->
                            os_cntr_signed_hdmi.bin
                    - -lvds.dtb / -rgb.dtb 同理生成各自后缀文件。
                4) do_deploy:append() 把 os_cntr_signed*.bin 安装到：
                    learn/build-learn/tmp/deploy/images/
                        imx93-11x11-lpddr4x-evk-learn/
                5) machine conf 的 SECURE_BOOT_FILES 包含这 4 个文件；
                    只有 DISTRO_FEATURES 含 secure-boot 时，才把
                    SECURE_BOOT_FILES 追加到 IMAGE_BOOT_FILES，最终进入
                    启动分区；默认未开启 secure-boot 时不会生成/部署它们。

            结论：
                - 默认安全启动关闭：os_cntr_signed*.bin 不存在也不使用；
                  env 中 sec_boot=no，走 Image + imx93-11x11-evk-learn.dtb；
                - 开启 secure-boot 后，按实际 DTB 变体选择 cntr_file：
                  基础 DTB 用 os_cntr_signed.bin，HDMI/LVDS/RGB 分别用
                  对应后缀文件；不要无条件把基础 DTB 配成 _hdmi。

###### 4.2.3.5.12 board/learn/imx93_evk_learn/spl.c

            目标路径：board/learn/imx93_evk_learn/spl.c
            模板：board/freescale/imx93_evk/spl.c
            创建命令：

                cd ~/project/hub/uboot-imx
                cp board/freescale/imx93_evk/spl.c \
                   board/learn/imx93_evk_learn/spl.c

            改动表：

                行号/位置    操作   内容
                -----------  -----  --------------------------------------------------------
                全文         无改动 NXP 模板与 MYIR 参考的 spl.c 完全相同，
                                    SHA256 均为
                                    37408ef7bd687c5a1dab654476394a3ea2d250a87e0d03de16e50ae2578b970c

            最小 unified diff：无（原样复制）。

###### 4.2.3.5.13 include/configs/imx93_evk_learn.h

            目标路径：include/configs/imx93_evk_learn.h
            模板：include/configs/imx93_evk.h
            创建命令：

                cd ~/project/hub/uboot-imx
                cp include/configs/imx93_evk.h include/configs/imx93_evk_learn.h

            改动表（行号按 NXP 模板 42 行）：

                行号/位置    操作   内容
                -----------  -----  --------------------------------------------------------
                第 6 行      修改   -#ifndef __IMX93_EVK_H
                                    +#ifndef __IMX93_EVK_LEARN_H
                第 7 行      修改   -#define __IMX93_EVK_H
                                    +#define __IMX93_EVK_LEARN_H
                其余         保留   Copyright 2022 NXP、配置宏、
                                    imx93_evk_android.h 引用等均不变

            最小 unified diff：

            --- include/configs/imx93_evk.h
            +++ include/configs/imx93_evk_learn.h
            @@ -3,8 +3,8 @@
              * Copyright 2022 NXP
              */

            -#ifndef __IMX93_EVK_H
            -#define __IMX93_EVK_H
            +#ifndef __IMX93_EVK_LEARN_H
            +#define __IMX93_EVK_LEARN_H

             #include <linux/sizes.h>
             #include <linux/stringify.h>

###### 4.2.3.5.14 board/learn/imx93_evk_learn/lpddr4x_timing_*.c

            目标文件：
                board/learn/imx93_evk_learn/lpddr4x_timing_1g.c
                board/learn/imx93_evk_learn/lpddr4x_timing_1866mts_1g.c
                board/learn/imx93_evk_learn/lpddr4x_timing_2g.c
                board/learn/imx93_evk_learn/lpddr4x_timing_1866mts_2g.c

            说明：NXP 有 board/freescale/imx93_evk/lpddr4x_timing*.c 结构模板，
            但其中 DDR Tool 版本和寄存器数值属于 NXP EVK 板卡，不能用于 MYIR
            板卡；因此这 4 个文件属于“结构有模板但数据必须用 MYIR”的例外，
            从 MYIR 参考仓库复制（不是从 NXP 复制数值）。

            创建命令：

                cd ~/project/hub/uboot-imx
                cp ~/project/hub/myir-imx-uboot/board/myir/myd_lmx9x/lpddr4x_timing_1g.c \
                   board/learn/imx93_evk_learn/lpddr4x_timing_1g.c
                cp ~/project/hub/myir-imx-uboot/board/myir/myd_lmx9x/lpddr4x_timing_2g.c \
                   board/learn/imx93_evk_learn/lpddr4x_timing_2g.c
                cp ~/project/hub/myir-imx-uboot/board/myir/myd_lmx9x/lpddr4x_timing_1866mts_1g.c \
                   board/learn/imx93_evk_learn/lpddr4x_timing_1866mts_1g.c
                cp ~/project/hub/myir-imx-uboot/board/myir/myd_lmx9x/lpddr4x_timing_1866mts_2g.c \
                   board/learn/imx93_evk_learn/lpddr4x_timing_1866mts_2g.c
                chmod 0644 board/learn/imx93_evk_learn/* include/configs/imx93_evk_learn.h

            改动表：

                行号/位置    操作   内容
                -----------  -----  --------------------------------------------------------
                全文         不修改  不要手改 DDR 寄存器数值；MYIR 原始 1g timing
                                    文件末尾可保留一个空行，不影响功能

            最小 unified diff：无（使用 MYIR 板卡数据，不是 NXP diff）。

###### 4.2.3.5.15 arch/arm/mach-imx/imx9/Kconfig

            目标路径：arch/arm/mach-imx/imx9/Kconfig
            来源：NXP 原文件原地编辑（不复制到 imx9-learn 目录）
            改动表（位置按 NXP 原文件）：

                位置                        操作   内容
                --------------------------  -----  --------------------------------------------------------
                TARGET_IMX943_ORANGEBOX 后  新增   config TARGET_LMX9X_LEARN_11X11
                before endchoice                   （select OF_BOARD_FIXUP/IMX93/CMD_REMOTEPROC/
                                                   REMOTEPROC_IMX/REGMAP/SYSCON，
                                                   imply OF_UPSTREAM/BOOTSTD_FULL/BOOTSTD_BOOTCOMMAND）
                文件末尾 source 列表后     新增   source "board/learn/imx93_evk_learn/Kconfig"

            说明：如果当前 fork 已有旧方案的
            source "board/myir/myd_lmx9x/Kconfig"，必须替换为新路径，不能保留
            两行；不要删除或改名任何 NXP 原有 target。

            最小 unified diff：

            --- arch/arm/mach-imx/imx9/Kconfig
            +++ arch/arm/mach-imx/imx9/Kconfig
            @@ -249,6 +249,18 @@
             	imply BOOTSTD_BOOTCOMMAND
             	imply BOOTSTD_FULL

            +config TARGET_LMX9X_LEARN_11X11
            +	bool "lmx9x_learn_11x11"
            +	select OF_BOARD_FIXUP
            +	select IMX93
            +	imply OF_UPSTREAM
            +	imply BOOTSTD_FULL
            +	imply BOOTSTD_BOOTCOMMAND
            +	select CMD_REMOTEPROC
            +	select REMOTEPROC_IMX
            +	select REGMAP
            +	select SYSCON
            +
             endchoice

             source "board/freescale/imx91_evk/Kconfig"
            @@ -265,6 +277,7 @@
             source "board/toradex/verdin-imx95/Kconfig"
             source "board/freescale/imx94_evk/Kconfig"
             source "board/freescale/imx94_orangebox/Kconfig"
            +source "board/learn/imx93_evk_learn/Kconfig"

             endif


###### 4.2.3.5.16 清理旧方案的 learn 目标文件

            如果当前 fork 中仍有旧方案的 learn 目标文件，删除它们：

                cd ~/project/hub/uboot-imx
                git rm -r board/myir/myd_lmx9x
                git rm include/configs/myd_lmx9x.h

            注意：只删除我们 fork 里的旧 learn 目标文件，不删除
            board/myir/mys_6ulx/，也不修改 ~/project/hub/myir-imx-uboot/。

###### 4.2.3.5.17 核对文件内容与 SHA256

            前 8 项中，diff 文件按最小 diff 修改后应得到以下哈希；4 个 timing
            文件直接使用 MYIR 数据（当前工作区 1g/1866mts_1g 保留/不含末尾空行
            均可，以下按当前文件列出）：

                cd ~/project/hub/uboot-imx
                sha256sum \
                    board/learn/imx93_evk_learn/Kconfig \
                    board/learn/imx93_evk_learn/Makefile \
                    board/learn/imx93_evk_learn/imx93_evk_learn.c \
                    board/learn/imx93_evk_learn/imx93_evk_learn.env \
                    board/learn/imx93_evk_learn/spl.c \
                    board/learn/imx93_evk_learn/lpddr4x_timing_1g.c \
                    board/learn/imx93_evk_learn/lpddr4x_timing_2g.c \
                    board/learn/imx93_evk_learn/lpddr4x_timing_1866mts_1g.c \
                    board/learn/imx93_evk_learn/lpddr4x_timing_1866mts_2g.c \
                    include/configs/imx93_evk_learn.h

            期望值：

                5ff485ca694ea95d624a14feb62131fce92a55eb1f413e5123a266f8737c8710  board/learn/imx93_evk_learn/Kconfig
                3fcc8be6204a85125edb4e13dd8406286e75d7e203ab536b63467d7c6ebe090f  board/learn/imx93_evk_learn/lpddr4x_timing_1g.c
                24fae6971f1bb32989e9c170ec7276f43368954927a6999c4fdcb3023cbb64d2  board/learn/imx93_evk_learn/lpddr4x_timing_1866mts_1g.c
                7aec5c3503bcc334a1f96ec7a84cce5edc308640f10419432efee3274c5d13d5  board/learn/imx93_evk_learn/lpddr4x_timing_2g.c
                594e2dcaf191c40b97ba755a3c662c14b07e61b99b08731c49b4debe08cfc0bf  board/learn/imx93_evk_learn/lpddr4x_timing_1866mts_2g.c
                814094092131e8af2e92b7d3023a7aeada9e9bbc7c4b80b2e814c23ba42a7343  board/learn/imx93_evk_learn/Makefile
                105599416d7cec2372fe46f08c73d8a00450ee134dc33f8c4c1876fc8c59f257  board/learn/imx93_evk_learn/imx93_evk_learn.c
                76f1a06190b1b85ef0bdb3d7c6969f539c5e55434e9cdaa00ffe6be4990869f5  board/learn/imx93_evk_learn/imx93_evk_learn.env
                37408ef7bd687c5a1dab654476394a3ea2d250a87e0d03de16e50ae2578b970c  board/learn/imx93_evk_learn/spl.c
                b1c64e26526aab694651bbd76c5724a43f3b63f967d1989571d60adab2b6f173  include/configs/imx93_evk_learn.h

            注：若从 MYIR 原样复制并保留 lpddr4x_timing_1866mts_1g.c 末尾空行，
            其哈希为 5ba36a610626fe708e538bc49032c73775bce734e7812b8b963c63166eb927a0；
            功能相同。

##### 4.2.3.6 目标文件名和引用确认

        目标文件名：
            configs/imx93_11x11_evk_learn_1g_defconfig
            configs/imx93_11x11_evk_learn_2g_defconfig
            dts/upstream/src/arm64/freescale/imx93-11x11-evk-learn.dts
            arch/arm/dts/imx93-11x11-evk-learn-u-boot.dtsi
            board/learn/imx93_evk_learn/Kconfig
            board/learn/imx93_evk_learn/Makefile
            board/learn/imx93_evk_learn/imx93_evk_learn.c
            board/learn/imx93_evk_learn/imx93_evk_learn.env
            board/learn/imx93_evk_learn/spl.c
            board/learn/imx93_evk_learn/lpddr4x_timing_*.c
            include/configs/imx93_evk_learn.h

        defconfig 中确认两行：
            CONFIG_DEFAULT_DEVICE_TREE="freescale/imx93-11x11-evk-learn"
            CONFIG_DEFAULT_FDT_FILE="imx93-11x11-evk-learn.dtb"
            （最小系统阶段先用基础 DTB；显示驱动 4.1.5 完成后再切到
             imx93-11x11-evk-learn-hdmi.dtb / -lvds.dtb / -rgb.dtb；
             这三个是 Linux Kernel DTB，不是 U-Boot 自身 DTS，U-Boot 侧
             通过 fdtfile 加载，详见 4.2.3.5.2.1）

        DTS 中 #include "imx93.dtsi" 保持不变，公共 freescale/imx93.dtsi
        不修改；CPU 热保护阈值通过 board DTS 的 &cpu_alert（90000）/
        &cpu_crit（115000）覆盖。u-boot.dtsi 中不应出现 myd-lmx9x 文件名
        或 myd 专用节点引用。

        U-Boot 板级命名和保留项：
            SYS_VENDOR        = "learn"
            SYS_BOARD         = "imx93_evk_learn"
            SYS_CONFIG_NAME   = "imx93_evk_learn"
            目录/头文件：
                board/learn/imx93_evk_learn/
                include/configs/imx93_evk_learn.h
                board/learn/imx93_evk_learn/imx93_evk_learn.env
            旧 learn 目标文件（如存在，按 4.2.3.5.16 删除）：
                board/myir/myd_lmx9x/
                include/configs/myd_lmx9x.h
            不要删除或修改：
                board/myir/mys_6ulx/             NXP 原树已有 MYIR i.MX6UL 板
                board/freescale/imx93_evk/       NXP 模板
                include/configs/imx93_evk.h      NXP 模板
                ~/project/hub/myir-imx-uboot/    MYIR 参考仓库，只读
            继续使用 learn 符号：
                TARGET_LMX9X_LEARN_11X11
                LMX9X_LEARN_LPDDR4X_1G/2G
            原因：meta 层的 UBOOT_CONFIG / UBOOT_DTB_NAME 只引用 defconfig 和
            dtb 文件名；上述命名是源码内部统一，不影响 meta 变量映射。

##### 4.2.3.7 检查 diff、commit；有实际提交后再 push

        cd ~/project/hub/uboot-imx
        git status --short
        git diff --stat
        git diff --check
        git add arch/arm/mach-imx/imx9/Kconfig \
                board/learn/imx93_evk_learn \
                include/configs/imx93_evk_learn.h \
                configs/imx93_11x11_evk_learn_1g_defconfig \
                configs/imx93_11x11_evk_learn_2g_defconfig \
                dts/upstream/src/arm64/freescale/imx93-11x11-evk-learn.dts \
                arch/arm/dts/imx93-11x11-evk-learn-u-boot.dtsi
        # 若当前 fork 还有旧方案文件，删除操作已由 4.2.3.5.16 的 git rm 暂存
        git diff --cached --stat
        git commit -m "learn: port MYIR U-Boot support for imx93_11x11_evk_learn"
        git log --oneline lf_v2025.04..HEAD      # 必须至少有一条实际提交
        git push -u origin lf_v2025.04-learn
        git rev-parse HEAD

    说明：
        - git diff --check 必须无输出；若提示行尾空白或 EOF 空行，按对应文件小节说明处理后再提交；
        - 上面的 git add 只加入本次明确修改的文件，不要用 git add -A 把
          build-learn 或临时文件带进源码仓库；
        - 可以按 defconfig、board/DTS、注释清理拆成多个提交；只要
          lf_v2025.04..HEAD 非空且所有文件已提交即可；
        - 把 git rev-parse HEAD 输出的 40 位提交号记录下来，4.2.3.8 稳定版
          两个 bbappend 的固定 SRCREV 都填它；没有实际修改不要 commit/push；
        - 暂不执行 git push 也可以先做开发阶段验证（4.2.4 A），但发布稳定版
         前必须 push 到 origin 并改用固定 SRCREV。

##### 4.2.3.8 写 meta-learn 的两个 bbappend 和 ahab.cfg

新增 3 个文件：
    meta-learn/recipes-bsp/u-boot/u-boot-imx_%.bbappend
    meta-learn/recipes-bsp/u-boot/u-boot-imx-tools_%.bbappend
    meta-learn/recipes-bsp/u-boot/files/ahab.cfg

下面两个 append 中的 URL、分支、SRCREV 必须与 4.2.3.7 准备的 U-Boot fork
一致；分开发阶段和稳定后两个版本。稳定后 SRCREV 填 ~/project/hub/uboot-imx
的 git rev-parse HEAD 输出；如果你的 fork 账号/仓库名不是 fourworld/uboot-imx，
同时替换两处的 UBOOT_SRC。

###### 4.2.3.8.1 开发阶段创建命令（使用本地 hub/uboot-imx 的 lf_v2025.04-learn 分支 + AUTOREV）

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/u-boot
    cat > sources/meta-imx/meta-learn/recipes-bsp/u-boot/u-boot-imx_%.bbappend <<'LEARN_EOF'
    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    # 开发阶段：使用本地 hub/uboot-imx 的 lf_v2025.04-learn 分支
    UBOOT_SRC = "git://${HOME}/project/hub/uboot-imx;protocol=file"
    SRCBRANCH = "lf_v2025.04-learn"
    SRCREV = "${AUTOREV}"

    SRC_URI:append = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', ' file://ahab.cfg', '', d)}"
    LEARN_EOF

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/u-boot
    cat > sources/meta-imx/meta-learn/recipes-bsp/u-boot/u-boot-imx-tools_%.bbappend <<'LEARN_EOF'
    UBOOT_SRC = "git://${HOME}/project/hub/uboot-imx;protocol=file"
    SRCBRANCH = "lf_v2025.04-learn"
    SRCREV = "${AUTOREV}"
    LEARN_EOF

   开发阶段注意：
       - hub/uboot-imx 里的修改必须 commit 到 lf_v2025.04-learn 分支才会被
         BitBake 拉取，未提交修改/未跟踪文件不会进入构建；
       - 如果提交后仍使用旧源码，执行：
             cd ~/project/learn
             . setup-environment build-learn
             bitbake -c clean u-boot-imx u-boot-imx-tools
       - 两个 append 必须同时使用本地路径 + AUTOREV；不要把开发阶段版本作为
         最终提交/发布。

###### 4.2.3.8.2 稳定后创建命令（推到 fourworld fork 后，改用远端 URL + 固定 SRCREV）

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/u-boot
    cat > sources/meta-imx/meta-learn/recipes-bsp/u-boot/u-boot-imx_%.bbappend <<'LEARN_EOF'
    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    UBOOT_SRC = "git://github.com/fourworld/uboot-imx.git;protocol=https"
    SRCBRANCH = "lf_v2025.04-learn"
    # 填 4.2.3.7 中 cd ~/project/hub/uboot-imx && git rev-parse HEAD 的输出
    SRCREV = "<粘贴 U-Boot fork 的 40 位提交号>"

    SRC_URI:append = "${@bb.utils.contains('DISTRO_FEATURES', 'secure-boot', ' file://ahab.cfg', '', d)}"
    LEARN_EOF

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/u-boot
    cat > sources/meta-imx/meta-learn/recipes-bsp/u-boot/u-boot-imx-tools_%.bbappend <<'LEARN_EOF'
    UBOOT_SRC = "git://github.com/fourworld/uboot-imx.git;protocol=https"
    SRCBRANCH = "lf_v2025.04-learn"
    SRCREV = "<粘贴 U-Boot fork 的 40 位提交号>"
    LEARN_EOF

ahab.cfg 创建命令（末尾必须有换行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/u-boot/files
    cat > sources/meta-imx/meta-learn/recipes-bsp/u-boot/files/ahab.cfg <<'LEARN_EOF'
    CONFIG_AHAB_BOOT=y
    LEARN_EOF

逐项说明：
    1) 为什么需要两个 bbappend：
       MYIR 改的是 common inc，一处修改同时影响 u-boot-imx 和
       u-boot-imx-tools；我们不能改 common inc，只能分别写同名 append。
       如果只写 u-boot-imx_%.bbappend，u-boot-imx-tools/native 仍会用
       nxp-imx 官方仓库，与 kernel/U-Boot fork 的源码版本不一致，且其构建树
       里也没有移植后的板级代码。因此两个 append 都必须写。
    2) ahab.cfg 只在 DISTRO_FEATURES 含 secure-boot 时加入 SRC_URI。
       U-Boot 的配置合并由 poky u-boot-configure 的 find_cfgs() 扫描
       SRC_URI 里的 *.cfg 并 merge_config 完成，不需要额外变量。
    3) 不写 UBOOT_CONFIG_FRAGMENT:append：
       当前 Yocto 代码里找不到消费 UBOOT_CONFIG_FRAGMENT 的逻辑，它不参与
       最终配置；真正生效的是 SRC_URI 里的 ahab.cfg。删掉避免误导。
    4) 保留官方和其他层对 u-boot 的 append；它们仍会叠加；
    5) ahab.cfg 只有一行 CONFIG_AHAB_BOOT=y：
       i.MX93 启动时由 Boot ROM/ELE 验证 Bootloader 容器；U-Boot 需要
       打开 CONFIG_AHAB_BOOT 才能在启动 Linux 时校验 AHAB 格式的内核
       容器（os_cntr_signed*.bin）。所以它要和 6.6 的 imx-boot 签名、
       kernel container 签名一起考虑，单独打开或单独签名都不完整。

#### 4.2.4 怎么验证


##### 4.2.4.1 开发阶段验证（使用本地 hub/uboot-imx + AUTOREV）

    cd ~/project/learn
    . setup-environment build-learn
    bitbake-layers show-appends | grep -E 'u-boot-imx(_%|\-tools_)'
    bitbake -e u-boot-imx | grep -E '^(UBOOT_SRC|SRCBRANCH|SRCREV|SRC_URI)='
    bitbake -e u-boot-imx-tools | grep -E '^(UBOOT_SRC|SRCBRANCH|SRCREV|SRC_URI)='
    git -C ~/project/hub/uboot-imx rev-parse HEAD

    期望：
        show-appends 同时列出 meta-learn 的 u-boot-imx_%.bbappend 和
        u-boot-imx-tools_%.bbappend（以及官方层已有的 append）；
        u-boot-imx 和 u-boot-imx-tools 的 UBOOT_SRC 均为
            git://${HOME}/project/hub/uboot-imx;protocol=file
        SRCBRANCH="lf_v2025.04-learn"；
        SRC_URI 包含 branch=lf_v2025.04-learn；
        SRCREV 由 AUTOREV 解析为 hub/uboot-imx 最新提交（与上面
        git rev-parse HEAD 的提交一致）；
        默认都不包含 ahab.cfg。

    可选：解析测试（不启动构建，不检查完整编译）：

        cd ~/project/learn
        . setup-environment build-learn
        bitbake -p

    期望：0 errors；若出现 FetchError/Unable to resolve branch，先检查
    hub/uboot-imx 是否确实存在 lf_v2025.04-learn 分支且已有提交。

    可选：检查安全启动条件（只验证 SRC_URI 拼接，不构建、不烧写 fuse）：

        在 build-learn/conf/local.conf 末尾临时加一行：
            DISTRO_FEATURES:append = " secure-boot"
        执行：
            cd ~/project/learn
            . setup-environment build-learn
            bitbake -e u-boot-imx | grep '^SRC_URI='
            bitbake -e u-boot-imx-tools | grep '^SRC_URI='
        期望：u-boot-imx 的 SRC_URI 末尾出现 file://ahab.cfg；
        u-boot-imx-tools 的 SRC_URI 仍不含 ahab.cfg。
        验证完删除临时加入的 DISTRO_FEATURES:append 行，再执行一次
        bitbake -e 确认恢复默认（安全启动关闭）。

    如果提交后 BitBake 仍使用旧源码：

        cd ~/project/learn
        . setup-environment build-learn
        bitbake -c clean u-boot-imx u-boot-imx-tools

##### 4.2.4.2 稳定阶段验证（推送到 fork 后，远端 URL + 固定 SRCREV）

    cd ~/project/learn
    . setup-environment build-learn
    bitbake-layers show-appends | grep -E 'u-boot-imx(_%|\-tools_)'
    bitbake -e u-boot-imx | grep -E '^(UBOOT_SRC|SRCBRANCH|SRCREV|SRC_URI)='
    bitbake -e u-boot-imx-tools | grep -E '^(UBOOT_SRC|SRCBRANCH|SRCREV|SRC_URI)='
    git -C ~/project/hub/uboot-imx rev-parse HEAD

    期望：
        UBOOT_SRC="git://github.com/fourworld/uboot-imx.git;protocol=https"
        SRCBRANCH="lf_v2025.04-learn"
        SRCREV="<等于 git -C ~/project/hub/uboot-imx rev-parse HEAD 的输出>"
        u-boot-imx 和 u-boot-imx-tools 的 SRC_URI 默认都包含
        branch=lf_v2025.04-learn，且都不含 ahab.cfg；
        其余“安全启动条件测试”和“清理旧源码”命令与 4.2.4.1 相同。

    本节流程：只读检查仓库 → 真要改源码时才建本地 lf_v2025.04-learn（不 push）→
    复制 NXP 模板并按 4.2.3.5.1~4.2.3.5.4 的精确改动/最小 diff 合入差异 →
    git diff --check → commit → 有实际提交后才 push → 写两个 bbappend 和
    ahab.cfg → 按 A 或 B 验证 SRC_URI/SRCREV 与官方文件零修改。


### 4.3 libubootenv_%.bbappend 与默认 env 文件路径


#### 4.3.1 官方怎么做


官方 recipe（poky 提供）：
    sources/poky/meta/recipes-bsp/u-boot/libubootenv_0.3.6.bb
源码 src/fw_printenv.c 里：
    #ifndef DEFAULT_ENV_FILE
    #define DEFAULT_ENV_FILE "/etc/u-boot-initial-env"
    #endif
官方 meta-freescale 的 append：
    learn/sources/meta-freescale/recipes-bsp/u-boot/libubootenv_%.bbappend
它用 Python 匿名 handler 修复 uboot-config 依赖，不涉及默认 env 路径。

相关配套：u-boot-imx recipe 继承 u-boot.inc：
    UBOOT_INITIAL_ENV ?= "${PN}-initial-env"
对 PN=u-boot-imx，该名称为 u-boot-imx-initial-env；u-boot 的 -env 包名
是 ${PN}-env = u-boot-imx-env，安装 /etc/u-boot-imx-initial-env*。
所以要让 fw_printenv/fw_setenv 默认读这个文件，必须改 libubootenv 默认值。

#### 4.3.2 MYIR 怎么做


MYIR 在 meta-myir-bsp 新增：
    meta-myir-bsp/recipes-bsp/libubootenv/libubootenv_%.bbappend
    meta-myir-bsp/recipes-bsp/libubootenv/files/
        0001-FEAT-change-default-env-file-to-etc-u-boot-imx-initi.patch
append 内容：
    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
    SRC_URI += "file://0001-FEAT-change-default-env-file-to-etc-u-boot-imx-initi.patch"
patch 只改一行：
    -#define DEFAULT_ENV_FILE "/etc/u-boot-initial-env"
    +#define DEFAULT_ENV_FILE "/etc/u-boot-imx-initial-env"

#### 4.3.3 meta-learn 怎么做


先查公开上游资料，确认默认 env 文件路径的来源和可覆盖方式：

    上游仓库：
        https://github.com/sbabic/libubootenv
    README：
        https://github.com/sbabic/libubootenv/blob/master/README.md
    Doxygen 文档：
        https://sbabic.github.io/libubootenv
    poky 使用的配方：
        sources/poky/meta/recipes-bsp/u-boot/libubootenv_0.3.6.bb
            HOMEPAGE = "https://github.com/sbabic/libubootenv"
            SRC_URI  = "git://github.com/sbabic/libubootenv;protocol=https;branch=master"
            SRCREV   = "5507339628b5caf244e1ff9d58cb3fa534b16beb"

    README 中说明：
        fw_printenv/fw_setenv 的 -f/--defenv 用于指定默认 env 文件，
        未指定时默认值一般显示为 /etc/u-boot-initial-env。

    上游源码：
        src/fw_printenv.c 中有：
            #ifndef DEFAULT_ENV_FILE
            #define DEFAULT_ENV_FILE "/etc/u-boot-initial-env"
            #endif
        CMakeLists.txt 中支持通过 -DDEFAULT_ENV_FILE=... 覆盖该编译宏：
            if(DEFAULT_ENV_FILE)
                add_definitions(-DDEFAULT_ENV_FILE="${DEFAULT_ENV_FILE}")
            endif(DEFAULT_ENV_FILE)

    因此不需要修改 libubootenv 源码，也不需要复制 MYIR 的 patch；直接通过
    CMake 变量覆盖 DEFAULT_ENV_FILE 即可。

新增：
    meta-learn/recipes-bsp/libubootenv/libubootenv_%.bbappend

创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/libubootenv
    cat > sources/meta-imx/meta-learn/recipes-bsp/libubootenv/libubootenv_%.bbappend <<'LEARN_EOF'
    # 上游 CMakeLists.txt 支持 DEFAULT_ENV_FILE，直接通过 CMake 参数覆盖默认值
    EXTRA_OECMAKE:append = " -DDEFAULT_ENV_FILE=/etc/u-boot-imx-initial-env"
    LEARN_EOF

如果按旧文档曾经创建过 patch 文件，现在不再需要，可以删除：

    cd ~/project/learn
    rm -f sources/meta-imx/meta-learn/recipes-bsp/libubootenv/files/0001-learn-change-default-env-file-to-u-boot-imx-initial-env.patch

说明：
    1) 官方 poky recipe 原来是
           EXTRA_OECMAKE = "-DCMAKE_BUILD_TYPE=Release"
       这里用 :append 追加，保留官方的 CMAKE_BUILD_TYPE=Release；
    2) 最终编译参数中包含 -DDEFAULT_ENV_FILE=/etc/u-boot-imx-initial-env，
       fw_printenv/fw_setenv 的默认 env 路径就与 u-boot-imx-env 包和
       SWUpdate CONFIG_UBOOT_DEFAULTENV 一致；
    3) 官方 meta-freescale 的 libubootenv_%.bbappend 仍会同时生效；
    4) 固定契约路径 /etc/fw_env.config 不变；不再修改源码，不再携带
       learn patch 文件，也不需要把 MYIR 的 patch 复制到 meta-learn。

#### 4.3.4 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e libubootenv | grep -E '^(SRC_URI|EXTRA_OECMAKE)='
    bitbake libubootenv
    strings tmp/work/*/libubootenv/*/image/usr/bin/fw_printenv \
        | grep '/etc/u-boot-imx-initial-env'

期望：
    SRC_URI 只有官方 libubootenv git 地址（不包含 learn patch）；
    EXTRA_OECMAKE 同时包含 -DCMAKE_BUILD_TYPE=Release 和
        -DDEFAULT_ENV_FILE=/etc/u-boot-imx-initial-env；
    编译出的 fw_printenv 中包含字符串 /etc/u-boot-imx-initial-env。
    如果 image/usr/bin/fw_printenv 路径不存在，先确认 bitbake libubootenv
    已成功结束，再在 tmp/work/*/libubootenv/*/ 下查找 fw_printenv 或
    log.do_compile 中的 -DDEFAULT_ENV_FILE 参数。

    本节流程：用上游 CMake 变量 DEFAULT_ENV_FILE 覆盖默认 env 路径，只写 bbappend，不新增 patch；构建后用 strings 验证。


### 4.4 packagegroup-core-tools-testapps.bbappend（不采用，已删除）


#### 4.4.1 官方怎么做


官方文件：
    learn/sources/meta-imx/meta-imx-sdk/recipes-fsl/packagegroup/
        packagegroup-core-tools-testapps.bbappend
官方 append 往 RDEPENDS 里增加 tslib/libgpiod/pipewire 等工具。
实际展示的 packagegroup recipe 由 oe-core/poky 提供，其中 RDEPENDS 包含
connman-tools、connman-tests、connman-client。

#### 4.4.2 MYIR 怎么做


MYIR 在 meta-myir-bsp 新增一个同名 append：
    meta-myir-bsp/recipes-core/packagegroups/packagegroup-core-tools-testapps.bbappend
内容一行：
    RDEPENDS:${PN}:remove = "connman connman-tools connman-tests connman-client"
作用：把测试工具包里的 connman 系列移除，避免把 connman 拉进镜像。

#### 4.4.3 meta-learn 怎么做（不采用）


不创建：
    meta-learn/recipes-core/packagegroups/packagegroup-core-tools-testapps.bbappend

之前按 MYIR 方式创建的该文件已删除，恢复 NXP 官方 packagegroup 行为。
原因：
    1) 当前 core-image-learn 和 core-image-terminal-learn 都没有启用
       tools-testapps，因此当前镜像本来就不会安装 connman*；
    2) 当前 WiFi 使用 wpa_supplicant + systemd-networkd，删除该 append
       不会影响当前镜像和 WiFi；
    3) 如果以后启用 tools-testapps，NXP 官方 packagegroup 会拉入
       connman-tools/connman-tests/connman-client，需要届时再单独处理
       connman 服务和 systemd-networkd 的冲突，而不是默认移除整个包组。

#### 4.4.4 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    test ! -e sources/meta-imx/meta-learn/recipes-core/packagegroups/packagegroup-core-tools-testapps.bbappend
    bitbake-layers show-appends | grep packagegroup-core-tools-testapps
    bitbake -e packagegroup-core-tools-testapps | grep '^RDEPENDS'
    ROOTFS=$(find tmp/work -type d -path '*/core-image-terminal-learn/*/rootfs' | head -1)
    find "$ROOTFS" -iname '*connman*' 2>/dev/null | head

期望：meta-learn 中不存在该 bbappend；show-appends 只列出 meta-imx-sdk
官方 append；packagegroup 的 RDEPENDS 保持 NXP 官方值（可包含 connman*）；
当前未启用 tools-testapps 的终端镜像 rootfs 中没有 connman* 文件。

    本节流程：不覆盖 NXP 官方 packagegroup，删除 meta-learn 的 connman 移除 append；当前镜像本就不安装 connman。


### 4.5 udev-extraconf_%.bbappend 与 mount.sh


#### 4.5.1 官方怎么做


官方文件：
    learn/sources/meta-imx/meta-imx-bsp/recipes-core/udev/udev-extraconf_%.bbappend
它做的事情：FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"；
对 mx6/mx7/mx8/mx9 的 nxp-bsp 在 SRC_URI 追加 file://blacklist.conf；
do_install:prepend 安装 /etc/modprobe.d/blacklist.conf。
poky recipe：
    sources/poky/meta/recipes-core/udev/udev-extraconf_1.1.bb
SRC_URI 已经包含 file://mount.sh，do_install 把 ${S}/mount.sh 安装为
/etc/udev/scripts/mount.sh，并用 sed 替换 @systemd_unitdir@、@base_sbindir@、
@MOUNT_BASE@、@MOUNT_GROUP@ 占位符。

#### 4.5.2 MYIR 怎么做


MYIR 在自己的 meta-myir-bsp 放了：
    recipes-core/udev/udev-extraconf_%.bbappend
在官方 append 基础上增加了 `SRC_URI += "file://mount.sh"`；
同时放了同名文件：
    recipes-core/udev/udev-extraconf/mount.sh
内容 = poky mount.sh + 两处修改：
    1) 在 should_ignore... 函数处新增函数（完整内容）：
        should_ignore_mmcblk0_partition() {
            local dev="$1"
            case "$dev" in
                /dev/mmcblk0p*) ;;
                *) return 1 ;;
            esac
            if command -v fw_printenv >/dev/null 2>&1; then
                bootslot=$(fw_printenv bootslot 2>/dev/null | cut -d '=' -f2)
            else
                logger "mount.sh: fw_printenv not found, cannot check bootslot"
                return 1
            fi
            part_num=$(echo "$dev" | sed 's/.*p//')
            case "$bootslot" in
                dualA)
                    if [ "$part_num" = "3" ] || [ "$part_num" = "4" ]; then
                        logger "mount.sh: ignoring $dev because bootslot=dualA and partition $part_num should not be mounted"
                        return 0
                    fi
                    ;;
                dualB)
                    if [ "$part_num" = "1" ] || [ "$part_num" = "2" ]; then
                        logger "mount.sh: ignoring $dev because bootslot=dualB and partition $part_num should not be mounted"
                        return 0
                    fi
                    ;;
            esac
            return 1
        }
    2) 在 ACTION=add 分支入口加入过滤：
        if [ "$ACTION" = "add" ] && [ -n "$DEVNAME" ] && [ -n "$ID_FS_TYPE" -o "$media_type" = "cdrom" ]; then
            if should_ignore_mmcblk0_partition "$DEVNAME"; then
                exit 0
            fi
            ...
        fi
因为 MYIR 层和 poky 都提供 file://mount.sh，靠 layer priority 8 > poky 5
让同名文件查找时选中 MYIR 的 mount.sh。

#### 4.5.3 meta-learn 怎么做


新增：
    meta-learn/recipes-core/udev/udev-extraconf_%.bbappend
    meta-learn/recipes-core/udev/udev-extraconf/mount.sh

bbappend 创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-core/udev
    cat > sources/meta-imx/meta-learn/recipes-core/udev/udev-extraconf_%.bbappend <<'LEARN_EOF'
    FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
    LEARN_EOF

mount.sh 做法（以 poky 官方模板为基准，复制后只增加两处改动；不要把
MYIR 整个文件直接覆盖过来）：

目标路径：
    ~/project/learn/sources/meta-imx/meta-learn/recipes-core/udev/udev-extraconf/mount.sh

模板来源（只读，不修改）：
    ~/project/learn/sources/poky/meta/recipes-core/udev/udev-extraconf/mount.sh

目录不存在时先创建，然后复制模板并保留可执行权限：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-core/udev/udev-extraconf
    cp -p sources/poky/meta/recipes-core/udev/udev-extraconf/mount.sh \
       sources/meta-imx/meta-learn/recipes-core/udev/udev-extraconf/mount.sh
    chmod 0755 sources/meta-imx/meta-learn/recipes-core/udev/udev-extraconf/mount.sh

相对 poky 模板的改动表（行号按当前 222 行模板）：

    位置                  操作        内容
    --------------------- ----------- --------------------------------------------
    第 38 行之后          添加 41 行  新增 should_ignore_mmcblk0_partition() 函数
                                      （放在 is_filesystem_supported() 之前，内容见 diff）
    第 195 行之后         添加 3 行   ACTION=add 分支入口增加：
                                          if should_ignore_mmcblk0_partition "$DEVNAME"; then
                                              exit 0
                                          fi

最小 unified diff（TAB 缩进在文档中用空格展示；编辑时沿用原文件 TAB 风格）：

    --- sources/poky/meta/recipes-core/udev/udev-extraconf/mount.sh
    +++ sources/meta-imx/meta-learn/recipes-core/udev/udev-extraconf/mount.sh
    @@ -36,6 +36,47 @@
        fi
     done

    +should_ignore_mmcblk0_partition() {
    +    local dev="$1"
    +
    +    case "$dev" in
    +        /dev/mmcblk0p*)
    +            ;;
    +        *)
    +            return 1
    +            ;;
    +    esac
    +
    +
    +    if command -v fw_printenv >/dev/null 2>&1; then
    +        bootslot=$(fw_printenv bootslot 2>/dev/null | cut -d '=' -f2)
    +    else
    +        logger "mount.sh: fw_printenv not found, cannot check bootslot"
    +        return 1
    +    fi
    +
    +
    +    part_num=$(echo "$dev" | sed 's/.*p//')
    +
    +    case "$bootslot" in
    +        dualA)
    +            if [ "$part_num" = "3" ] || [ "$part_num" = "4" ]; then
    +                logger "mount.sh: ignoring $dev because bootslot=dualA and partition $part_num should not be mounted"
    +                return 0
    +            fi
    +            ;;
    +        dualB)
    +            if [ "$part_num" = "1" ] || [ "$part_num" = "2" ]; then
    +                logger "mount.sh: ignoring $dev because bootslot=dualB and partition $part_num should not be mounted"
    +                return 0
    +            fi
    +            ;;
    +        *)
    +
    +            ;;
    +    esac
    +    return 1
    +}
     is_filesystem_supported() {
         while read -r fs; do
            if [ "${fs#nodev}" = "$1" ];
    @@ -193,6 +234,9 @@
     [ -e /sys/block/$name/device/media ] && media_type=`cat /sys/block/$name/device/media`

     if [ "$ACTION" = "add" ] && [ -n "$DEVNAME" ] && [ -n "$ID_FS_TYPE" -o "$media_type" = "cdrom" ]; then
    +    if should_ignore_mmcblk0_partition "$DEVNAME"; then
    +        exit 0
    +    fi
         # Note the root filesystem can show up as /dev/root in /proc/mounts,
         # so check the device number too
         if expr $MAJOR "*" 256 + $MINOR != `stat -c %d /`; then

该文件 = poky 模板 + 上述两处改动；MYIR 最终文件可用于核对，但不要整文件
直接复制。

机制说明：
    - poky recipe 的 SRC_URI 已有 file://mount.sh，不需要在 append 里再次
      追加；我们的 FILESEXTRAPATHS 指向 meta-learn/.../udev-extraconf，
      meta-learn 优先级 10 高于 poky，所以查找 file://mount.sh 时先找到
      我们的文件；
    - 官方 meta-imx-bsp 的 udev-extraconf append 仍会叠加，blacklist.conf
      处理不变；
    - 不要写 `SRC_URI:remove = "file://mount.sh"` 再 `SRC_URI +=`，:remove
      在解析末尾执行，可能把新加的也删掉；本方案不需要这样做。

#### 4.5.4 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e udev-extraconf | grep -E '^SRC_URI=|^FILESEXTRAPATHS='
    bitbake -c unpack -f udev-extraconf
    grep -n 'should_ignore_mmcblk0_partition' \
        tmp/work/*/udev-extraconf/*/sources-unpack/mount.sh
    bitbake udev-extraconf

期望：FILESEXTRAPATHS 包含 meta-learn/recipes-core/udev/udev-extraconf；
unpack 后的 mount.sh 中 grep 到函数定义和 ACTION=add 调用；构建成功。

    本节流程：复制 poky mount.sh → 按改动表加入双分区过滤 → 通过同名 append 替换安装文件 → unpack/rootfs 验证。


### 4.6 psplash_git.bbappend 与自定义启动 logo


本节是**可选的屏幕显示配置**，只有在系统需要屏幕输出并希望把启动 logo
替换成自己的图片时才需要执行（通常与 4.1.5 显示驱动配合使用）。
本节使用你自己的、有合法授权的 PNG 素材，不复制第三方品牌 logo 或 patch。

如果当前阶段没有使用屏幕显示，或者先做无界面最小系统，可以整体跳过本节：

    - 不创建 meta-learn/recipes-core/psplash/psplash_git.bbappend；
    - 不创建 learn_logo.png；
    - 不创建可选的背景色 patch；
    - 不做 4.6.4 的 psplash 配置验证。

跳过本节不会影响 kernel、U-Boot、网络、存储、systemd 或基础 rootfs 启动。
官方 imx-image-core 镜像本身仍包含 splash 特性；跳过本节只是保持官方/默认
psplash 行为，不修改默认 logo 和背景色。后续需要屏幕显示时，再按本节补上。


#### 4.6.1 官方怎么做


官方文件：
    learn/sources/meta-imx/meta-imx-bsp/recipes-core/psplash/psplash_git.bbappend
内容：
    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
    SRC_URI:append:imx-generic-bsp = " file://imx.conf"
    PACKAGECONFIG:remove:imx-generic-bsp = "${PACKAGECONFIG_REMOVE}"
    PACKAGECONFIG_REMOVE ?= "${@bb.utils.contains('DISTRO_FEATURES', 'wayland', 'progress-bar', '', d)}"
    do_install:append:imx-generic-bsp() { ...安装 imx.conf 到 systemd drop-in... }
    PACKAGE_ARCH:imx-generic-bsp = "${MACHINE_SOCARCH}"
    FILES:${PN}:append:imx-generic-bsp = " ${systemd_system_unitdir}/psplash-start@.service.d"
官方该 append 负责：
    - 安装 imx.conf 到 systemd drop-in；
    - Wayland distro 下移除 progress-bar；
    - 设置 PACKAGE_ARCH 和 FILES；
    - 我们不改它，只在其基础上追加自己的 logo/可选背景色配置。

poky recipe：
    sources/poky/meta/recipes-core/psplash/psplash_git.bb
    SPLASH_IMAGES = "file://psplash-poky-img.png;outsuffix=default"
    SRC_URI 包含 ${SPLASH_IMAGES}，anonymous python 根据 SPLASH_IMAGES
    生成 psplash-img-default 的包/图片；背景色来自源码 psplash-colors.h。
    PACKAGECONFIG 默认包含 systemd progress-bar fullscreen。

上游绘制逻辑：
    psplash.c / psplash-fb.c / psplash-colors.h / psplash-config.h
    默认背景色宏：
        #define PSPLASH_BACKGROUND_COLOR 0xec,0xec,0xe1
    psplash 启动时先用该颜色填充 framebuffer，再绘制 logo、文字和进度条。


#### 4.6.2 自定义 logo 素材要求


准备自己的启动 logo 时遵守以下要求：

    1) 格式与编码：
       - 使用 PNG；poky 配方在 do_compile 中对 .png 调用上游
         make-image-header.sh，内部使用 gdk-pixbuf-csource --macros 生成 C 头文件；
       - 推荐 8-bit/color RGBA、非隔行（non-interlaced）PNG；
       - 源码中会生成 LOGO_IMG_WIDTH / HEIGHT / ROWSTRIDE /
         BYTES_PER_PIXEL / RLE 数据并编进 psplash 可执行文件；不建议用
         大照片/复杂渐变，避免二进制体积过大；纯色/透明背景 RLE 压缩更好。

    2) 透明背景与底色：
       - psplash_fb_draw_image() 对 4 字节 RGBA 像素会检查 alpha，
         alpha=0 的像素不绘制，透出 PSPLASH_BACKGROUND_COLOR 背景色；
       - 默认背景色是米白/浅灰 0xec,0xec,0xe1；如果使用透明 logo 且希望
         黑色/自定义背景，需要按 4.6.3 方案 B 增加背景色 patch；
       - 如果使用方案 A 且不加背景色 patch，透明区域会显示默认背景色；
       - 如果使用方案 C 全屏不透明图片，则图片自身覆盖整个屏幕，不需要背景色 patch。

    3) 尺寸和位置（psplash.c / psplash-fb.c 的绘制逻辑）：
       - 图片按 1:1 原始尺寸绘制，不自动缩放；PNG 尺寸就是
         LOGO_IMG_WIDTH/LOGO_IMG_HEIGHT；
       - 水平居中：
             x = (fb->width - LOGO_IMG_WIDTH) / 2
       - 垂直方向：
             PACKAGECONFIG 含 fullscreen（poky 默认启用）时：
                 y = (fb->height - LOGO_IMG_HEIGHT) / 2
             未启用 fullscreen 时：
                 y = (fb->height * 5 / 6 - LOGO_IMG_HEIGHT) / 2
       - psplash_fb_plot_pixel() 对超出 framebuffer 的坐标直接返回，图像超界
         会被裁剪但不会崩溃；仍建议 PNG 宽高不超过目标屏幕分辨率，并在
         四周留出安全边距，避免贴边或裁切；
       - 若启用进度条（PSPLASH_SHOW_PROGRESS_BAR=1），进度条位于屏幕下方
         约 1/6 区域（split = 5/6 高度），logo 不要与该区域重叠；
       - 两种画布思路：
           * 小尺寸透明 logo：由 psplash 自动居中，适合单纯启动 logo；
           * 全屏画布（如 poky 默认 psplash-poky-img.png 为 1280x800 RGBA）：
             画布尺寸等于 framebuffer 时 x/y=0，适合方案 C 的整屏启动图；
         新素材必须与目标屏幕分辨率/进度条配置一起考虑。

    4) 文件名、outsuffix 与打包：
       - bbappend 使用：
             SPLASH_IMAGES = "file://learn_logo.png;outsuffix=default"
       - 保留 outsuffix=default，poky psplash recipe 会生成 psplash-default
         包和 /usr/bin/psplash-default，并设置 psplash alternative 与
         RDEPENDS；不要随意改 outsuffix，否则需要同步调整包名/alternative；
       - 替换素材时保持文件名 learn_logo.png（或同步修改 bbappend 的
         SPLASH_IMAGES）。

    5) 如何制作自定义 logo：
       - 用 GIMP、Inkscape、Illustrator 等工具设计并导出 PNG，背景需要
         透明时导出 RGBA；导出后按 4.6.4 检查格式和尺寸；
       - 如果构建主机装有 ImageMagick（convert）或 librsvg（rsvg-convert），
         可以用命令行转换，示例（尺寸按实际屏幕调整）：
             convert logo_src.png -resize 400x120 -background none \
                 -gravity center -extent 400x120 \
                 sources/meta-imx/meta-learn/recipes-core/psplash/files/learn_logo.png
             或：
             rsvg-convert -w 400 -h 120 logo.svg -o \
                 sources/meta-imx/meta-learn/recipes-core/psplash/files/learn_logo.png
         这些工具只用于准备素材，不是 Yocto 构建依赖；没有安装时用图形工具
         或自有脚本导出 PNG 即可。

    6) 素材版权：
       - 必须使用自有或已获授权的图片；不要复制其他厂商的品牌素材，
         量产/发布前确认版权归属。


#### 4.6.3 meta-learn 怎么做


建议按方案 A 做最小配置；如果透明 logo 需要黑色/自定义背景，再加方案 B；
如果需要整屏启动图，可用方案 C 代替方案 B。

##### 4.6.3.1 方案 A：只替换自定义 logo（默认方案）

新增文件：
    meta-learn/recipes-core/psplash/psplash_git.bbappend
    meta-learn/recipes-core/psplash/files/learn_logo.png

bbappend 创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-core/psplash/files
    cat > sources/meta-imx/meta-learn/recipes-core/psplash/psplash_git.bbappend <<'LEARN_EOF'
    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SPLASH_IMAGES = "file://learn_logo.png;outsuffix=default"
    LEARN_EOF

准备 learn_logo.png：

    使用你自己设计/授权的 PNG 放到：
        ~/project/learn/sources/meta-imx/meta-learn/recipes-core/psplash/files/learn_logo.png
    按 4.6.2 的要求检查格式：
        file ~/project/learn/sources/meta-imx/meta-learn/recipes-core/psplash/files/learn_logo.png
    期望看到类似：
        PNG image data, 400 x 120, 8-bit/color RGBA, non-interlaced
    （尺寸按目标屏幕/设计需要调整；如果系统装了 ImageMagick，可用
     identify -verbose <png> 进一步查看 alpha/尺寸信息。）

##### 4.6.3.2 方案 B：可选背景色 patch（透明 logo + 黑色/自定义背景时）

默认不需要；只有需要修改 PSPLASH_BACKGROUND_COLOR 时才执行。
先在 bbappend 中取消/增加 SRC_URI 行：

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SPLASH_IMAGES = "file://learn_logo.png;outsuffix=default"
    SRC_URI += "file://0001-learn-set-psplash-background-black.patch"

背景色 patch 从上游 psplash 源码在临时目录生成，不复制第三方 patch：

    cd ~/project/learn
    . setup-environment build-learn
    bitbake -c unpack psplash
    PS_H=$(find tmp/work -type f -path '*/psplash/*/psplash-colors.h' | head -1)
    echo "PS_H=$PS_H"
    PS_DIR=${PS_H%/psplash-colors.h}
    rm -rf /tmp/opencode/psplash-patch
    cp -a "$PS_DIR" /tmp/opencode/psplash-patch
    cd /tmp/opencode/psplash-patch
    sed -i 's/#define PSPLASH_BACKGROUND_COLOR 0xec,0xec,0xe1/#define PSPLASH_BACKGROUND_COLOR 0x0,0x0,0x0/' psplash-colors.h
    git -c user.name=learn -c user.email=learn@example.com \
        commit -am "learn: set psplash background color to black" \
        -m "Upstream-Status: Inappropriate [learn board configuration]"
    git format-patch -1 --stdout > \
        ~/project/learn/sources/meta-imx/meta-learn/recipes-core/psplash/files/0001-learn-set-psplash-background-black.patch
    cd ~/project/learn

说明：
    - /tmp/opencode/psplash-patch 只是临时生成 patch 的副本，不要放入
      meta-learn，也不要提交；原 tmp/work 中的 psplash 源码保持干净；
    - 生成后的 patch 应包含 From / Date / Subject / Upstream-Status 以及
      带上下文的 diff hunk（index、---、+++、@@）；
    - 需要其他背景色时，修改 sed 中的目标颜色（保持 0xRR,0xGG,0xBB 格式），
      或直接编辑临时副本后重新 git format-patch；
    - 不要复制第三方厂商的 patch 文件或品牌素材，按上述流程从上游源码生成。

##### 4.6.3.3 方案 C：全屏启动图（不加背景色 patch）

    1) 按目标屏幕分辨率制作整屏 PNG，例如 1280x800 或实际面板分辨率；
       整屏图片需要不透明背景（或背景色直接画在图片里），包含 logo 和
       需要的布局；
    2) 将该 PNG 放在：
           ~/project/learn/sources/meta-imx/meta-learn/recipes-core/psplash/files/learn_logo.png
    3) bbappend 仍只用方案 A 的一行：
           SPLASH_IMAGES = "file://learn_logo.png;outsuffix=default"
       不加 SRC_URI 背景色 patch；
    4) 全屏图片按 1:1 绘制覆盖整个 framebuffer，不需要修改
       PSPLASH_BACKGROUND_COLOR；更换不同分辨率屏幕时需重新制作图片；
    5) 如果启用进度条（PSPLASH_SHOW_PROGRESS_BAR=1），注意底部约 1/6 区域；
       当前 fsl-imx-xwayland distro 下官方 append 已移除 progress-bar（见 4.6.1）。

说明：
    - 不修改官方 meta-imx-bsp 的 psplash_git.bbappend；它仍然生效，
      负责 imx.conf、progress-bar、systemd drop-in；
    - 我们的 append 只负责 SPLASH_IMAGES（以及可选的背景色 patch）；
    - SPLASH_IMAGES 用强赋值覆盖 poky 默认的 psplash-poky-img.png；
      我们的 append 优先级高于 poky，最终值需 bitbake -e 验证；
    - 4.6 是可选章节；跳过时不创建上述文件，镜像保持官方默认 psplash 行为。


#### 4.6.4 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    file ~/project/learn/sources/meta-imx/meta-learn/recipes-core/psplash/files/learn_logo.png
    bitbake -e psplash | grep -E '^SPLASH_IMAGES=|^SRC_URI=|^FILESEXTRAPATHS='
    bitbake psplash
    ls -l tmp/work/*/psplash/*/image/usr/bin/psplash-default

仅当启用方案 B 的背景色 patch 时，再执行：

    bitbake -c patch -f psplash
    grep -n 'PSPLASH_BACKGROUND_COLOR' tmp/work/*/psplash/*/git/psplash-colors.h

期望：
    learn_logo.png 为 PNG 图片，推荐 8-bit/color RGBA、non-interlaced；
    SPLASH_IMAGES 为 file://learn_logo.png;outsuffix=default；
    FILESEXTRAPATHS 指向 meta-learn/recipes-core/psplash/files；
    方案 A/C 的 SRC_URI 不含背景色 patch，背景色保持默认 0xec,0xec,0xe1；
    方案 B 的 SRC_URI 包含 file://0001-learn-set-psplash-background-black.patch，
    patch 后 psplash-colors.h 中 PSPLASH_BACKGROUND_COLOR 为 0x0,0x0,0x0；
    bitbake psplash 成功并生成 image/usr/bin/psplash-default；
    上板检查 logo 居中、无裁剪、无进度条重叠，透明/背景色符合所选方案。

    本节流程：准备自有 learn_logo.png → 写 psplash_git.bbappend 指定 SPLASH_IMAGES →（方案 B 可选）从上游源码生成背景色 patch → 构建并上板验证。


### 4.7 busybox_%.bbappend 与 udhcpc metric 脚本（不采用，已删除）


#### 4.7.1 官方怎么做

poky 的 busybox recipe 安装官方 simple.script：

    install -d ${D}${sysconfdir}/udhcpc.d
    install -m 0755 ${UNPACKDIR}/simple.script ${D}${sysconfdir}/udhcpc.d/50default
    sed -i "s:/SBIN_DIR/:${base_sbindir}/:" ${D}${sysconfdir}/udhcpc.d/50default

meta-imx-bsp 的 busybox append 只追加 ftpget.cfg，不修改 metric。

#### 4.7.2 MYIR 怎么做

MYIR 在 busybox append 的 files 目录放了一份修改过的 simple.script，
在默认路由命令中按接口加 metric：

    eth*   -> metric=10
    wlan0  -> metric=20
    ppp0   -> metric=30

#### 4.7.3 meta-learn 怎么做（不采用）

本项目的网络路由优先级统一由 systemd-networkd 管理，不再复制 MYIR 的
busybox udhcpc metric 改动：

    /etc/systemd/network/80-wired.network 中 RouteMetric=10（以太网）
    /etc/systemd/network/25-wlan0.network 中 RouteMetric=20（WiFi）

因此 meta-learn 不创建 busybox_%.bbappend，也不复制
simple-learn.script，rootfs 保持官方 busybox 的默认
/etc/udhcpc.d/50default。历史版本中的
meta-learn/recipes-core/busybox/busybox_%.bbappend 与
files/simple-learn.script 已删除。

删除记录：

    cd ~/project/learn/sources/meta-imx
    git rm -r meta-learn/recipes-core/busybox

#### 4.7.4 怎么验证

    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e busybox | grep -E '^PN=|^SRC_URI='
    bitbake core-image-terminal-learn

期望：

    rootfs 中存在官方 /etc/udhcpc.d/50default；
    rootfs 中没有 simple-learn.script 或自定义 metric case；
    镜像中的 /etc/systemd/network/80-wired.network 为 RouteMetric=10，
    /etc/systemd/network/25-wlan0.network 为 RouteMetric=20；
    不再依赖 udhcpc 脚本调整 eth0/wlan0/ppp0 的默认路由优先级。

    本节流程：不采用 MYIR busybox metric 改动 → 删除历史 append/files → 由 systemd-networkd 的 RouteMetric 管理路由优先级 → 验证 rootfs 保持官方 50default。


### 4.8 systemd-config.bb（独立配方，不改 systemd_%.bbappend）


本节 recipe 只包含两部分配置：看门狗 drop-in、NTP drop-in，不改 systemd
主配置文件。触摸屏固定符号链接 `/dev/input/touchscreen0` 由官方 meta-imx-sdk
的 `systemd-conf_%.bbappend` 安装的 `/etc/udev/rules.d/00-systemd-conf-imx.rules`
提供，learn recipe 不再重复维护该 udev 规则。

默认镜像通过 systemd 的 RRECOMMENDS 带入 `systemd-conf`，因此
`/dev/input/touchscreen0` 规则仍然生效；如果设置 `NO_RECOMMENDATIONS=1`，
需要显式把 `systemd-conf` 加入镜像。


#### 4.8.1 官方和 MYIR 怎么做


官方 systemd recipe：
    sources/poky/meta/recipes-core/systemd/systemd_257.6.bb
官方 meta-imx-bsp 的 append：
    learn/sources/meta-imx/meta-imx-bsp/recipes-core/systemd/systemd_%.bbappend
    （追加 0001-units-systemd-udevd-Set-PrivateMounts-to-no.patch 和
      PACKAGECONFIG:append = " sysvinit"）
poky systemd-conf recipe：
    sources/poky/meta/recipes-core/systemd/systemd-conf_1.0.bb
    把 system.conf 安装为 drop-in 到 ${systemd_unitdir}/system.conf.d/00-systemd-conf.conf，
    systemd 本身支持从 /etc/systemd/system.conf.d、/etc/systemd/timesyncd.conf.d
    读取 drop-in，支持 /etc/udev/rules.d 下的 udev 规则。
官方 meta-imx-sdk 的 systemd-conf_%.bbappend 已把 imx-touchscreen.rules 安装为
/etc/udev/rules.d/00-systemd-conf-imx.rules，内容就是创建
/dev/input/touchscreen0 的规则；因此 learn 不再重复创建 99-learn-touchscreen.rules。

MYIR 的做法（meta-myir-bsp/recipes-core/systemd/systemd_%.bbappend）：
    WATCHDOG_RUNTIME_SEC ??= "30"
    do_install:append() {
        sed 修改 ${D}${sysconfdir}/systemd/system.conf：
            #RuntimeWatchdogSec=off -> RuntimeWatchdogSec=${WATCHDOG_RUNTIME_SEC}
        在 ${D}${sysconfdir}/udev/rules.d/touchscreen.rules 末尾追加：
            SUBSYSTEM=="input", KERNEL=="event[0-9]*", ENV{ID_INPUT_TOUCHSCREEN}=="1", SYMLINK+="input/touchscreen0"
        写/改 ${D}${sysconfdir}/systemd/timesyncd.conf：
            写入 NTP=ntp.ntsc.ac.cn cn.ntp.org.cn
    }
问题：它直接改 systemd 主配置文件和 poky 的 udev 规则，还要依赖 sed
时文件已存在，升级 systemd 后容易失效。

#### 4.8.2 meta-learn 怎么做


不改官方 systemd_%.bbappend，也不改 systemd 主配置文件；新增独立配置
recipe，用 drop-in 文件实现看门狗/NTP 配置；触摸屏规则复用官方 systemd-conf：

新增：
    meta-learn/recipes-core/systemd/systemd-config.bb
    meta-learn/recipes-core/systemd/files/10-learn-watchdog.conf
    meta-learn/recipes-core/systemd/files/10-learn-ntp.conf

recipe 创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-core/systemd
    cat > sources/meta-imx/meta-learn/recipes-core/systemd/systemd-config.bb <<'LEARN_EOF'
    SUMMARY = "Learn systemd configuration (watchdog, NTP)"
    LICENSE = "MIT"
    LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SRC_URI = " \
        file://10-learn-watchdog.conf;subdir=${BP} \
        file://10-learn-ntp.conf;subdir=${BP} \
    "

    S = "${UNPACKDIR}/${BP}"

    do_install() {
        install -d ${D}${sysconfdir}/systemd/system.conf.d
        install -m 0644 ${S}/10-learn-watchdog.conf \
            ${D}${sysconfdir}/systemd/system.conf.d/
        install -d ${D}${sysconfdir}/systemd/timesyncd.conf.d
        install -m 0644 ${S}/10-learn-ntp.conf \
            ${D}${sysconfdir}/systemd/timesyncd.conf.d/
    }

    FILES:${PN} += " \
        ${sysconfdir}/systemd/system.conf.d/10-learn-watchdog.conf \
        ${sysconfdir}/systemd/timesyncd.conf.d/10-learn-ntp.conf \
    "

    RDEPENDS:${PN} += "systemd udev"
    LEARN_EOF

创建两个配置文件（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-core/systemd/files
    cat > sources/meta-imx/meta-learn/recipes-core/systemd/files/10-learn-watchdog.conf <<'LEARN_EOF'
    [Manager]
    RuntimeWatchdogSec=30
    LEARN_EOF
    cat > sources/meta-imx/meta-learn/recipes-core/systemd/files/10-learn-ntp.conf <<'LEARN_EOF'
    [Time]
    NTP=ntp.ntsc.ac.cn cn.ntp.org.cn
    LEARN_EOF

说明：
    - 固定契约目录仍用 systemd 官方读取路径：
      /etc/systemd/system.conf.d/、/etc/systemd/timesyncd.conf.d/；
      文件名带 learn 前缀；
    - /etc/systemd/.../*.conf 是 systemd 官方支持的 drop-in 目录；
      10-learn-watchdog.conf 只设置 RuntimeWatchdogSec=30，
      10-learn-ntp.conf 只设置 NTP=...，不覆盖 systemd-conf 中的其他项目；
    - 触摸屏固定符号链接 /dev/input/touchscreen0 由官方 meta-imx-sdk 的
      systemd-conf 提供（/etc/udev/rules.d/00-systemd-conf-imx.rules），
      本 recipe 不再安装 99-learn-touchscreen.rules；默认镜像随 systemd 的
      RRECOMMENDS 带入 systemd-conf，若关闭 recommends 需把 systemd-conf
      显式加入镜像；
    - 必须把 systemd-config 加入 core-image-learn 的 IMAGE_INSTALL；
    - 验证见 4.8.3 和上板检查 7.3。

#### 4.8.3 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e systemd-config | grep -E '^SRC_URI=|^FILESEXTRAPATHS='
    bitbake systemd-config
    find tmp/work/*/systemd-config/*/image -type f
    # 构建 core-image-learn 后（7.3 节）在 rootfs 中：
    cat /etc/systemd/system.conf.d/10-learn-watchdog.conf
    cat /etc/systemd/timesyncd.conf.d/10-learn-ntp.conf
    cat /etc/udev/rules.d/00-systemd-conf-imx.rules

期望：10-learn-watchdog.conf 和 10-learn-ntp.conf 两个文件都被安装且内容与源文件
一致；官方 systemd-conf 的 /etc/udev/rules.d/00-systemd-conf-imx.rules 存在且包含
/dev/input/touchscreen0 规则（有触摸屏设备时才会在 /dev/input/ 下出现该符号链接）。

    本节流程：新建 systemd-config 独立 recipe，安装 watchdog/NTP drop-in；触摸屏规则由官方 systemd-conf 提供，不改官方 systemd_%.bbappend。


### 4.9 swupdate_%.bbappend 与配置覆盖


#### 4.9.1 官方怎么做（两层叠起来）


上游 meta-swupdate：
    sources/meta-swupdate/recipes-support/swupdate/swupdate_2025.12.bb
    sources/meta-swupdate/recipes-support/swupdate/swupdate.inc
    swupdate.inc 的 SRC_URI 包含 file://defconfig；
    默认 defconfig 位于
        sources/meta-swupdate/recipes-support/swupdate/swupdate/defconfig
    do_install 由 swupdate.inc 提供，负责编/装 swupdate 本身。

meta-swupdate-imx（NXP 对 SWUpdate 的适配层，collection meta-swupdate-ad）：
    ~/project/learn/sources/meta-swupdate-imx/recipes-support/swupdate/swupdate_%.bbappend
    内容要点：
        FILESEXTRAPATHS:prepend := "${THISDIR}/files:${THISDIR}/swupdate:"
        SRC_URI += "file://swupdate-sysrestart.service \
                    file://swupdate.cfg \
                    file://swu_public.pem \
                    file://0001-mongoose-enable-cgi.patch \
                    file://sysinfo.cgi"
        do_install:append() {
            install -m 644 ${WORKDIR}/sources-unpack/swupdate.cfg ${D}${sysconfdir}/swupdate.cfg
            install -m 644 ${WORKDIR}/sources-unpack/swu_public.pem ${D}${sysconfdir}/swu_public.pem
            ...安装 swupdate-sysrestart.service 和 sysinfo.cgi...
        }
    它在自己的 swupdate/ 目录也放了 defconfig，因此实际使用的是 NXP 的
    defconfig（含 CONFIG_HASH_VERIFY=y、CONFIG_SIGNED_IMAGES=y、
    CONFIG_ENCRYPTED_IMAGES=y、CONFIG_UBOOT_FWENV、CONFIG_HW_COMPATIBILITY_FILE
    等配置）。

#### 4.9.2 MYIR 怎么做


MYIR 在 meta-myir-bsp 新增：
    recipes-myir/swupdate/swupdate_%.bbappend
        FILESEXTRAPATHS:prepend := "${THISDIR}/${BPN}:"
        SRC_URI += "file://defconfig"
        SRC_URI += "file://swu_public.pem"
        SRC_URI += "file://swupdate.cfg"
        DEPENDS:append = " gpgme"
    recipes-myir/swupdate/swupdate/defconfig
        = meta-swupdate-imx 的 defconfig 末尾增加 5 行（见下）
    recipes-myir/swupdate/swupdate/swupdate.cfg
    recipes-myir/swupdate/swupdate/swu_public.pem
因为 meta-myir-bsp 优先级 8 高于 meta-swupdate-imx 7，同名文件
defconfig/swupdate.cfg/swu_public.pem 查找时先命中 MYIR 的；但 MYIR
依赖同名覆盖和重复 SRC_URI，谁覆盖谁不直观。

MYIR defconfig 相对 NXP 版本新增的行：
    #CONFIG_SIGALG_GPG is not set
    #CONFIG_SSL_IMPL_GPGME is not set
    CONFIG_SIGALG_RAWRSA=y
    CONFIG_DOWNLOAD_SSL=y
    #CONFIG_SIGALG_RSAPSS is not set
MYIR swupdate.cfg 内容：
    globals :
    {
            public-key-file = "/etc/swu_public.pem";
            loglevel = 4;
            syslog = true;
            no-reinstalling = "1.0";
    };
swu_public.pem 是 9 行测试公钥（来自 MYIR），量产必须替换。

为什么这样做（MYIR OTA 文档依据）：

    ~/project/doc/myir/应用笔记/MYD-LMX9X OTA应用笔记.pdf 说明：
        - eMMC 使用 A/B 对称根文件系统，U-Boot env 用 boot_limit 限制启动
          重试次数，mmcbootpart / mmcbootpart_back 记录当前/备份启动分区；
        - 文档示例的分区是 p1 内核+dtb、p2/p3 为 A/B 根文件系统，开机由
          /etc/myir-swupdate.sh 根据当前根分区写 SWUPDATE_ARGS（文档版本写
          /etc/myir-swupdate.cfg，选择 -e stable,main / stable,alt）；
        - 注意：meta-myir 最终 HEAD 已改成 4 分区（p1 BOOT_A、p2 ROOT_A、
          p3 BOOT_B、p4 ROOT_B，ROOTFS_A_PART=2、ROOTFS_B_PART=4），并由
          同一脚本生成 /etc/swupdate/conf.d/99-myir-swupdate.conf（选择
          dualA_to_dualB / dualB_to_dualA）。learn 以最终 HEAD 的四分区和
          conf.d 写法为准，不能照 OTA 文档里的 p3/旧路径写死；
        - SWUpdate 使用 /etc/swupdate.cfg、sw-description 描述升级包，并可
          对 .swu 包做签名校验；.swu 示例用 cpio 打包，generate_swu.sh 中
          openssl dgst -sha256 -sign 那一行是示例（文档里默认是注释状态，
          需要自动签名时要按文档启用）。

    因此 learn 版本保持与 MYIR 相同的 SWUpdate 行为：
        - 仍安装到固定契约路径 /etc/swupdate.cfg、/etc/swu_public.pem、
          /etc/hwrevision、/etc/sw-versions、/etc/fw_env.config，保证
          SWUpdate 本身、board-info 运行脚本和 .swu 的校验约定一致；
        - defconfig 只照 MYIR 在官方 meta-swupdate-imx defconfig 末尾追加的
          5 行（CONFIG_SIGALG_RAWRSA=y、CONFIG_DOWNLOAD_SSL=y，关闭 GPG/
          RSAPSS），让 SWUpdate 使用与 MYIR .swu 签名/HTTP(S) 下载方式匹配
          的配置；首次同步不改算法，量产再按自己的密钥和包格式统一调整；
        - 测试公钥 learn-swu_public.pem 只用于学习验证，量产必须替换。

#### 4.9.3 meta-learn 怎么做


新增 4 个文件：
    meta-learn/recipes-support/swupdate/swupdate_%.bbappend
    meta-learn/recipes-support/swupdate/swupdate/defconfig
    meta-learn/recipes-support/swupdate/swupdate/learn-swupdate.cfg
    meta-learn/recipes-support/swupdate/swupdate/learn-swu_public.pem

bbappend 创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-support/swupdate
    cat > sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate_%.bbappend <<'LEARN_EOF'
    FILESEXTRAPATHS:prepend := "${THISDIR}/${BPN}:"

    # 上游 swupdate.inc 的 SRC_URI 已有 file://defconfig；
    # 本层 priority 10 + FILESEXTRAPATHS，使 file://defconfig 先命中
    # meta-learn/recipes-support/swupdate/swupdate/defconfig。
    # 不再重复追加 file://defconfig。

    SRC_URI += "file://learn-swupdate.cfg"
    SRC_URI += "file://learn-swu_public.pem"

    DEPENDS:append = " gpgme"

    do_install:append() {
        install -d ${D}${sysconfdir}
        install -m 0644 ${UNPACKDIR}/learn-swupdate.cfg ${D}${sysconfdir}/swupdate.cfg
        install -m 0644 ${UNPACKDIR}/learn-swu_public.pem ${D}${sysconfdir}/swu_public.pem
    }
    LEARN_EOF

各文件做法（每条命令都先 cd ~/project/learn，再使用相对路径）。

    1) defconfig（以官方 meta-swupdate-imx 模板为基准，复制后追加 6 行：
       1 个空行 + 5 行配置）：

       目标路径：
           sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/defconfig
       官方模板（只读）：
           sources/meta-swupdate-imx/recipes-support/swupdate/swupdate/defconfig

       cd ~/project/learn
       mkdir -p sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate
       cp -p sources/meta-swupdate-imx/recipes-support/swupdate/swupdate/defconfig \
          sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/defconfig

       相对官方模板的改动表
       （行号按当前 96 行的 meta-swupdate-imx defconfig；模板末尾无换行）：

           位置            操作       内容
           --------------- ---------- ------------------------------------------------
           第 96 行之后    添加 6 行  在 CONFIG_UCFWHANDLER 之后先加 1 个空行，
                                       再追加以下 5 行：
                                       #CONFIG_SIGALG_GPG is not set
                                       #CONFIG_SSL_IMPL_GPGME is not set
                                       CONFIG_SIGALG_RAWRSA=y
                                       CONFIG_DOWNLOAD_SSL=y
                                       #CONFIG_SIGALG_RSAPSS is not set

       最小 unified diff：

           --- sources/meta-swupdate-imx/recipes-support/swupdate/swupdate/defconfig
           +++ sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/defconfig
           @@ -94,3 +94,9 @@
            CONFIG_BOOTLOADERHANDLER=y
            # CONFIG_SSBLSWITCH is not set
            # CONFIG_UCFWHANDLER is not set
           +
           +#CONFIG_SIGALG_GPG is not set
           +#CONFIG_SSL_IMPL_GPGME is not set
           +CONFIG_SIGALG_RAWRSA=y
           +CONFIG_DOWNLOAD_SSL=y
           +#CONFIG_SIGALG_RSAPSS is not set

       关键配置确认：CONFIG_HASH_VERIFY=y、CONFIG_SIGNED_IMAGES=y、
       CONFIG_ENCRYPTED_IMAGES=y、CONFIG_SIGALG_RAWRSA=y、
       CONFIG_DOWNLOAD_SSL=y、CONFIG_UBOOT_FWENV="/etc/fw_env.config"、
       CONFIG_UBOOT_DEFAULTENV="/etc/u-boot-imx-initial-env"、
       CONFIG_HW_COMPATIBILITY_FILE="/etc/hwrevision"、
       CONFIG_SW_VERSIONS_FILE="/etc/sw-versions"。

    2) learn-swupdate.cfg（以官方 meta-swupdate-imx 的 swupdate.cfg 为模板，
       复制后添加 3 行）：

       目标路径：
           sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/learn-swupdate.cfg
       官方模板（只读）：
           sources/meta-swupdate-imx/recipes-support/swupdate/swupdate/swupdate.cfg

       cd ~/project/learn
       mkdir -p sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate
       cp -p sources/meta-swupdate-imx/recipes-support/swupdate/swupdate/swupdate.cfg \
          sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/learn-swupdate.cfg

       相对官方模板的改动表（行号按 4 行官方 swupdate.cfg）：

           位置            操作       内容
           --------------- ---------- ------------------------------------------------
           第 4 行之前     添加 3 行   在 "};" 之前添加：
                                       loglevel = 4;
                                       syslog = true;
                                       no-reinstalling = "1.0";

       最小 unified diff：

           --- sources/meta-swupdate-imx/recipes-support/swupdate/swupdate/swupdate.cfg
           +++ sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/learn-swupdate.cfg
           @@ -2,3 +2,6 @@
            {
                    public-key-file = "/etc/swu_public.pem";
           +        loglevel = 4;
           +        syslog = true;
           +        no-reinstalling = "1.0";
            };

    3) learn-swu_public.pem（无官方模板：这是测试签名公钥材料，只能从 MYIR
       参考复制并改名为 learn 文件名；文件内容不变）：
       cd ~/project/learn
       cp ../imx/sources/meta-myir/meta-myir-bsp/recipes-myir/swupdate/swupdate/swu_public.pem \
          sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/learn-swu_public.pem
       chmod 0644 sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/learn-swu_public.pem
       说明：cp -p 会保留 MYIR 原文件的 0755 权限；公钥是普通文本，chmod
       0644 去掉可执行位，避免 git 记录成 100755。
       学习用测试公钥；量产换自己的公钥，私钥不进仓库。

覆盖机制（与 MYIR 的差别）：
    - defconfig 仍靠同名文件查找：meta-learn 优先级 10 最高，因此
      file://defconfig 命中我们的 defconfig；不用重复添加 URI。
    - cfg/pem 使用 learn-* 新文件名 + 显式 do_install:append 覆盖固定契约
      路径 /etc/swupdate.cfg、/etc/swu_public.pem；因为我们的 append
      在 meta-swupdate-imx 的 do_install:append 之后执行，覆盖是确定的。
    - 固定契约路径保持官方/MYIR 使用的名字：
        /etc/swupdate.cfg、/etc/swu_public.pem、/etc/hwrevision、
        /etc/sw-versions、/etc/fw_env.config、/etc/u-boot-imx-initial-env。

#### 4.9.4 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e swupdate | grep -E '^SRC_URI=|^FILESEXTRAPATHS=|^DEPENDS='
    bitbake -c unpack -f swupdate
    diff -u \
        ~/project/learn/sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/defconfig \
        tmp/work/*/swupdate/*/sources-unpack/defconfig
    bitbake swupdate
    grep -RIn 'CONFIG_SIGALG_RAWRSA\|CONFIG_DOWNLOAD_SSL\|CONFIG_HW_COMPATIBILITY_FILE\|CONFIG_SW_VERSIONS_FILE' \
        tmp/work/*/swupdate/*/build/.config

期望：
    FILESEXTRAPATHS 以 meta-learn/.../swupdate/swupdate 开头；
    sources-unpack/defconfig 与 meta-learn 下文件 diff 为空；
    build/.config 包含 CONFIG_SIGALG_RAWRSA=y、CONFIG_DOWNLOAD_SSL=y 等；
    meta-swupdate-imx 的 append 依然在 show-appends 中出现并生效。

    本节流程：按官方模板复制 defconfig 并追加 1 个空行和 5 行配置 → 复制 cfg/公钥并改为 learn 文件名（公钥 chmod 0644）→ 用 do_install:append 覆盖固定契约路径 → 验证 swupdate 配置。


### 4.10 源码 patch 的放法约定


本文方案允许的最小源码 patch 一律满足：

    1) patch 是新增文件，放在对应 meta-learn recipe/bbappend 同级的 files/ 目录；
    2) 通过该 recipe 的 bbappend 或 *-learn.bb 的 SRC_URI 引入；
    3) 不修改任何官方 meta 文件；
    4) patch 头包含 From / Date / Subject / Upstream-Status；
    5) 只修改源码必需的最小行；能通过配置/drop-in/append 实现的不用 patch；
    6) 升级官方源码后重新确认 patch 是否仍能应用（见 7.4）。

    本节约定：需要 patch 时放对应 recipe 的 files/，由 bbappend/recipe 引入，头信息完整且只做最小改动；能配置实现的不写 patch。


### 4.11 本章流程、验证与提交总结


    本章流程（按执行顺序）：
        4.1 Kernel 源码 + linux-imx_6.12.bbappend
        → 4.2 U-Boot 源码 + u-boot-imx/u-boot-imx-tools bbappend + ahab.cfg
        → 4.3 libubootenv → 4.4 packagegroup
        → 4.5 udev-extraconf/mount.sh → 4.6 psplash 自定义 logo（可选）
        → 4.7 busybox（不采用，已删除）→ 4.8 systemd-config
        → 4.9 swupdate 配置
        → 4.10 patch 约定。
        对应原阶段 2/3、阶段 6 的配置部分；镜像完整构建放到第 6 章。
        默认 secure-boot 关闭，不执行任何 fuse/OTP 烧写；
        安全启动与签名可选操作见第 6 章 6.5/6.6。

    本章验证（对应小节已有详细命令，这里列总检查）：
        1) Kernel/U-Boot/libubootenv/packagegroup（4.1~4.4）：
        cd ~/project/learn
        . setup-environment build-learn
        bitbake -p
        bitbake -e virtual/kernel | grep -E '^SRC_URI=|^SRCREV=|^SRCBRANCH=|^IMX_KERNEL_CONFIG_AARCH64=|^KBRANCH=|^KBUILD_DEFCONFIG'
        bitbake -e u-boot-imx | grep -E '^UBOOT_SRC=|^SRC_URI=|^SRCREV=|^SRCBRANCH='
        bitbake -e u-boot-imx-tools | grep -E '^UBOOT_SRC=|^SRC_URI=|^SRCREV=|^SRCBRANCH='
        bitbake -e libubootenv | grep -E '^(SRC_URI|EXTRA_OECMAKE)='
        bitbake -e packagegroup-core-tools-testapps | grep '^RDEPENDS'
        bitbake libubootenv
        strings tmp/work/*/libubootenv/*/image/usr/bin/fw_printenv | grep '/etc/u-boot-imx-initial-env'
        期望：kernel/U-Boot 指向你的 fork + -learn 分支且 SRCREV=HEAD；
        IMX_KERNEL_CONFIG_AARCH64/KBUILD_DEFCONFIG 为
        imx93-11x11-evk-learn_defconfig；libubootenv 含
        -DDEFAULT_ENV_FILE=/etc/u-boot-imx-initial-env；packagegroup 保持
        NXP 官方 RDEPENDS（meta-learn 不再移除 connman*）。

        2) 系统集成（4.5~4.8）：
        bitbake-layers show-appends | grep -E 'udev-extraconf|psplash|busybox'
        bitbake -e udev-extraconf | grep -E '^SRC_URI=|^FILESEXTRAPATHS='
        bitbake -e psplash | grep -E '^SPLASH_IMAGES=|^SRC_URI=|^FILESEXTRAPATHS='
        bitbake -e busybox | grep -E '^SRC_URI=|^FILESEXTRAPATHS='
        bitbake -e systemd-config | grep -E '^SRC_URI=|^FILESEXTRAPATHS='
        bitbake -c unpack -f udev-extraconf
        grep -n 'should_ignore_mmcblk0_partition' tmp/work/*/udev-extraconf/*/sources-unpack/mount.sh
        bitbake busybox psplash udev-extraconf systemd-config
        期望：show-appends 同时列出官方与 meta-learn append；脚本生效。
        4.6 为可选：未启用时 psplash 保持官方默认 logo；启用时
        SPLASH_IMAGES 指向 learn_logo.png，按 4.6.4 验证。

        3) SWUpdate 配置（4.9）：
        bitbake -e swupdate | grep -E '^SRC_URI=|^FILESEXTRAPATHS=|^DEPENDS='
        bitbake -c unpack -f swupdate
        diff -u ~/project/learn/sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/defconfig \
            tmp/work/*/swupdate/*/sources-unpack/defconfig
        bitbake swupdate
        grep -RIn 'CONFIG_SIGALG_RAWRSA\|CONFIG_DOWNLOAD_SSL\|CONFIG_HW_COMPATIBILITY_FILE\|CONFIG_SW_VERSIONS_FILE' \
            tmp/work/*/swupdate/*/build/.config
        期望：defconfig diff 为空；build/.config 含上述 CONFIG 项。

    提交（按主题拆分；只提交实际创建/修改的 learn 文件）：
        cd ~/project/learn/sources/meta-imx
        git add meta-learn/recipes-kernel/linux
        git commit -m "learn: use fork kernel and learn defconfig"
        git add meta-learn/recipes-bsp/u-boot
        git commit -m "learn: use fork u-boot and enable ahab.cfg conditionally"
        git add meta-learn/recipes-bsp/libubootenv meta-learn/recipes-core/packagegroups
        git commit -m "learn: adjust libubootenv default env and testapps packagegroup"
        git add meta-learn/recipes-core/systemd meta-learn/recipes-core/udev \
                meta-learn/recipes-core/psplash meta-learn/recipes-core/busybox
        git commit -m "learn: add system integration config (systemd/udev/psplash/busybox)"
        git add meta-learn/recipes-support/swupdate
        git commit -m "learn: add SWUpdate config override and runtime files"
        # 每次 commit 后 git push -u fourworld_dev walnascar-6.12.49-2.2.0-learn
        # 可选：只有未跳过第 6 章 6.5/6.6 时，才按 6.5/6.6 提交 CST 和 imx-boot
        # 签名材料（含私钥 tar，不能提交/推送）。

    下一章：
        第 5 章按 5.1 总表决定私有 recipe 的保留/删减，再创建私有 recipe。

## 五、MYIR 私有 recipe 的作用、必要性与移植


本章的 recipe 大多没有官方对应（systemd-config 已在 4.8、
cst-signing-tools 在 6.5、optee-examples-learn 在本章 5.2.10、
镜像在第六章）。
每个 recipe 的“模板/参考来源”都是 MYIR 的对应 recipe（只读参考，不改），
再按本文规则重命名 PN、文件名、安装路径和运行时文件名。

当前阶段按“无屏、非安全启动最小系统”推进时，本章相关默认选择为：
systemd-config 只安装 watchdog/NTP（触摸屏规则由官方 systemd-conf 提供）；
cst-signing-tools（6.5）和 imx-boot 安全启动签名（6.6）默认跳过，
需要生成签名镜像时再补。
WiFi：板载 FG6131EUXX-00 实际枚举为 RTL8733BU（USB 0bda:b733），
没有主线驱动；按 4.1.5.3 在 Linux fork 移植 out-of-tree rtl8733bu，
用户态使用 systemd-networkd + wpa_supplicant；不采用 MYIR auto-wifi，
不复制/安装其脚本和配置。

每个私有 recipe 都要遵守：
    1) 放在 meta-learn 下对应的 recipes-* 分类目录；
    2) 目录内使用 files/ 存放源文件，FILESEXTRAPATHS:prepend := "${THISDIR}/files:"；
    3) recipe 里显式写 S = "${UNPACKDIR}/${BP}"；
    4) 安装路径里的 MYIR 私有名字改为 learn 名字，固定契约路径除外；
    5) recipe 只保留必要文件，不复制 MYIR 的 recipes-myir 目录壳和废弃脚本。

### 5.1 私有 recipe 作用、必要性与删减总表


先判断“要不要这个 recipe”，再决定是否复制/创建。下表中
systemd-config 的 recipe 定义在第 4 章 4.8，
cst-signing-tools 在第 6 章 6.5（可选），optee-examples-learn 在本章
5.2.10，swupdate 配置在第 4 章 4.9，fac-burn-learn 在第 6 章 6.4；
这里一并列出，方便按功能裁剪镜像和 meta-learn 层。

recipe / 配置             作用/应用场景                     是否建议保留       删减影响/联动清理
------------------------  --------------------------------  -----------------  ----------------------------------------------
uboot-env           /etc/fw_env.config、U-Boot env   用 libubootenv/   去掉后 fw_printenv/fw_setenv 和
                          偏移配置                          SWUpdate 时保留    SWUpdate bootenv 找不到正确 env；
                                                                             同步检查 core-image-learn 的
                                                                             u-boot-imx-env/libubootenv/
                                                                             libubootenv-bin
board-info          hwrevision、sw-versions、         SWUpdate/A-B OTA  去掉后 /etc/hwrevision、
                          分区信息、SWUpdate 启动脚本       时必需             /etc/sw-versions 和运行时配置失效；
                                                                             同步删镜像包和 SWUpdate 依赖
systemd-config      watchdog/NTP systemd drop-in      建议保留          去掉后看门狗、NTP 受影响；触摸屏符号链接
                                                                             由官方 systemd-conf 的 00-systemd-conf-imx.rules
                                                                             提供，不依赖本 recipe
autorun-script      示例开机自动执行脚本/服务          可选              不用就删服务和脚本以及镜像包
auto-wifi           MYIR Wi-Fi AP/STA 脚本和配置     不采用（跳过）    不复制 ifup_wifi_*、hostapd/udhcpd
                                                     改用内核 rtl8733bu  配置；历史残留按 5.3 删除；
                                                     + 标准网络服务     不再出现在 IMAGE_INSTALL
wifi-config-learn   默认 WiFi STA 模板和           WiFi 默认保留     删时清理 /etc/wpa_supplicant/
                    systemd-networkd 单元           替代 MYIR auto-wifi wpa_supplicant-wlan0.conf、
                    （SSID=name / password=password）                 25-wlan0.network 和 regdom 服务
ppp-quectel         Quectel 4G PPP 拨号               不采用（跳过）    无硬件模组无法验证；已删除
                                                                             recipe，清理 ppp/镜像包引用
lvgl-learn           LVGL 示例程序                     可选              可从主镜像去掉，不影响启动
test-function-learn  uart_test/watchdog_test 测试工具   可选/调试用       量产最小镜像可删
tools-learn          MYIR 测试脚本、音视频示例          可选              含大音频文件，可按文件裁剪；
                                                                             可删镜像包和 recipe
cst-signing-tools   CST 4.0.1、密钥/证书、CSF         可选/默认跳过     仅安全启动签名时保留；默认
                          签名材料                                          secure-boot 关闭，非签名最小系统
                                                                             直接跳过 6.5；启用签名前补齐，
                                                                             保持 UBOOT_SIGN_ENABLE=0 时不
                                                                             引用 cst；含私钥，不能进公开仓库
optee-examples-learn      OP-TEE 示例程序                   仅 OP-TEE 示例    删时把 core-image-learn 的
                                                            或测试时保留      OPTEE_TEST/相关包去掉；注意
                                                                             meta-arm 层依赖
swupdate 配置（4.9）     SWUpdate defconfig、cfg、公钥     仅 OTA 时需要     不用 OTA 时删 swupdate append、
                                                                             cfg/公钥和 SWUPDATE 镜像包
fac-burn-learn            factory eMMC 烧录脚本/服务        仅烧录镜像需要    普通 core-image-learn 不使用；
                                                                             不做烧录镜像可删 6.3/6.4 相关
                                                                             文件和镜像包

按默认建议分成以下几类：

    基础/按需保留：
        uboot-env、board-info、systemd-config
        （只安装 watchdog/NTP；触摸屏规则由官方 systemd-conf 提供）
    功能启用：
        wifi-config-learn、optee-examples-learn、swupdate 配置
        （WiFi 驱动按 4.1.5.3 移植内核 rtl8733bu，用户态使用
        wifi-config-learn 默认模板，不使用 MYIR auto-wifi recipe）
    默认跳过（后续安全启动再补）：
        cst-signing-tools（6.5）、imx-boot 安全启动签名（6.6）
    可选示例/测试/工具：
        autorun-script、lvgl-learn、test-function-learn；
        tools-learn（当前阶段暂不创建，保留 5.2.7 教程）
    仅烧录镜像：
        fac-burn-learn

    第五章当前完成情况（2026-12）：
        已完成并提交：
            wifi-config-learn、autorun-script、board-info、uboot-env、
            systemd-config、optee-examples-learn、lvgl-learn、test-function-learn；
        不再采用（已删除）：
            auto-wifi（由 5.2.1 的 wifi-config-learn 替代）；
            ppp-quectel（无 Quectel 4G 硬件验证，见 5.2.2）；
        暂不创建（仅保留文档教程）：
            tools-learn（5.2.7）；
            cst-signing-tools（5.2.9 / 6.5，安全启动可选）。

路径映射（MYIR 原 recipe → 新 recipe/meta-learn 路径）：

MYIR 原 recipe（只读参考路径均在               新 recipe / PN              meta-learn 路径
meta-myir-bsp/recipes-myir/ 或                 （包名）                    （PN = 文件名前缀）
meta-myir-bsp/recipes-bsp/）
---------------------------------------------  --------------------------  ---------------------------------------------
auto-wifi                                      不采用（跳过）               （不创建；历史残留按 5.3 删除）
（新增，替代 MYIR auto-wifi）                  wifi-config-learn            recipes-connectivity/wifi-config/
ppp-quectel                                    不采用（跳过）               （不创建；历史残留按 5.3 删除）
autorun-script                                 autorun-script               recipes-core/autorun-script/
board-info                                     board-info                   recipes-core/board-info/
myir-fac-burn                                  fac-burn-learn               recipes-bsp/fac-burn/
myir-lvgl                                      lvgl-learn                   recipes-graphics/lvgl-learn/
myir-test-function                             test-function-learn          recipes-devtools/test-function/
myir-tools                                     tools-learn                  recipes-support/tools/
uboot-env                                      uboot-env                    recipes-bsp/uboot-env/
cst-signing-tools                              cst-signing-tools            recipes-bsp/cst-signing-tools/
optee-examples (MYIR 4.8.0 / meta-arm 4.4.0)   optee-examples-learn (4.4.0) recipes-security/optee/
systemd 配置（官方 systemd append 改造而来）     systemd-config               recipes-core/systemd/
swupdate 配置（官方 recipe 扩展）               swupdate（保持官方 PN）      recipes-support/swupdate/

其中 fac-burn-learn 在第六章 6.4 已给完整内容，cst-signing-tools 在
6.5，optee-examples-learn 在本章 5.2.10，systemd-config 在 4.8，
swupdate 在 4.9；本章 5.2.1 给出替代 auto-wifi 的 wifi-config-learn，
5.2.2 说明不采用 ppp-quectel，5.2.3~5.2.8 给出其余 6 个私有 recipe
的完整内容，5.2.10 给出 optee-examples-learn_4.4.0 的说明和交叉编译流程。

    本节流程：先用作用/必要性总表决定保留哪些私有 recipe，再查路径映射；不要求全部盲目加入。


### 5.2 各私有 recipe 的官方模板/MYIR 来源与完整内容


本节这些私有 recipe 都没有官方对应 recipe，不能像第 4 章那样先复制官方
模板。每个小节都按实际执行顺序从上到下排列，照顺序执行即可：

    操作步骤 1：复制 MYIR 文件
        先看“来源（只读）”“新文件”，再执行 mkdir -p / cp / chmod，
        把 MYIR 的 files/ 复制到 meta-learn 对应目录；文件名沿用 MYIR 原名，
        只有 MYIR 原名自带 myir_/myir- 前缀时才改为 learn_/learn-。
    → 操作步骤 2：修改复制后的文件内容
        紧接在复制命令下方，按改动表和最小 unified diff 修改刚复制出来的
        文件（路径、服务名、ExecStart、Makefile 目标名等），不需要往上看。
    → 操作步骤 3：创建 recipe
        按 cat heredoc 新建精简的私有 recipe（名称按 1.2 映射，例如
        board-info.bb、cst-signing-tools.bb；不要直接复制 MYIR 的 .bb；
        wifi-config-learn 见 5.2.1），
        保留必要 SRC_URI/do_install/FILES/SYSTEMD 并补 S = "${UNPACKDIR}/${BP}"。
    → 操作步骤 4：验证
        执行 bitbake -e / bitbake 命令并核对期望结果。

files/ 内的源文件名规则：从 MYIR 复制到 files/ 时不需要额外加 -learn，
沿用 MYIR 原名；只有 MYIR 原名自带 myir_/myir- 前缀时才改为 learn_/learn-
（如 myir_audio_play -> learn_audio_play）。最终安装到 rootfs 的运行时
文件名仍按 learn 规则改。auto-wifi 的 ifup_wifi_*/hostapd/udhcpd 文件
不复制，改由 wifi-config-learn 提供模板，见 5.2.1。

没有“操作步骤 2”的小节表示复制后内容不需要修改：
    - 5.2.8 uboot-env 的 fw_env.config 从 MYIR 原文件复制后只改文件名，
      然后直接创建 recipe、验证；
    - 5.2.5 lvgl-learn 源码由 SRC_URI 从 MYIR GitHub 仓库拉取，不需要
      复制本地文件，直接从“操作步骤 1：创建 recipe”开始；
    - 5.2.4 board-info 的 learn-swupdate.service 在步骤 1 用 heredoc
      创建，步骤 2 对照其内容并修改 learn-swupdate.sh，其余文件从 MYIR 复制；
    - 5.2.9 cst-signing-tools 的完整文件在 6.5 已给出；
      optee-examples-learn 的完整说明见 5.2.10。


#### 5.2.1 wifi-config-learn（替代 MYIR auto-wifi）


作用/应用场景：
    替代 MYIR auto-wifi，为板载 RTL8733BU 提供默认 WiFi STA 模板：
    wpa_supplicant 配置、systemd-networkd 的 wlan0 单元和 regulatory
    开机服务；配方默认值为 SSID="name"、PSK="password"、国家码="CN"、
    非隐藏网络；可在 local.conf 中用 LEARN_WIFI_SSID / LEARN_WIFI_PSK /
    LEARN_WIFI_COUNTRY / LEARN_WIFI_HIDDEN 覆盖。
来源：
    不复制 MYIR auto-wifi；按本板实际方案新建纯配置 recipe，内核驱动
    见 4.1.5.3。
新文件：
    meta-learn/recipes-connectivity/wifi-config/wifi-config-learn.bb
    meta-learn/recipes-connectivity/wifi-config/files/25-wlan0.network
    meta-learn/recipes-connectivity/wifi-config/files/wpa_supplicant-wlan0.conf
    meta-learn/recipes-connectivity/wifi-config/files/learn-wifi-regdom.service

文件内容：

    # 25-wlan0.network
    [Match]
    Name=wlan0

    [Network]
    DHCP=yes
    LinkLocalAddressing=ipv6

    [DHCP]
    RouteMetric=20
    UseDNS=yes

    # wpa_supplicant-wlan0.conf（安装权限 0600，源文件使用占位符）
    ctrl_interface=/run/wpa_supplicant
    ctrl_interface_group=0
    update_config=1

    # Default WiFi template: override LEARN_WIFI_SSID and LEARN_WIFI_PSK in
    # local.conf, or edit this file on the target before connecting.
    network={
        ssid="@LEARN_WIFI_SSID@"
        psk="@LEARN_WIFI_PSK@"
    }

    # learn-wifi-regdom.service（源文件使用 @LEARN_WIFI_COUNTRY@ 占位符）
    [Unit]
    Description=Load WiFi regulatory database and set country code
    Before=wpa_supplicant@wlan0.service
    After=local-fs.target

    [Service]
    Type=oneshot
    ExecStart=-/usr/sbin/iw reg reload
    ExecStart=-/usr/sbin/iw reg set @LEARN_WIFI_COUNTRY@
    RemainAfterExit=yes

    [Install]
    WantedBy=multi-user.target

recipe（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-connectivity/wifi-config/files
    # 先按上面的内容创建 3 个 files/ 文件
    cat > sources/meta-imx/meta-learn/recipes-connectivity/wifi-config/wifi-config-learn.bb <<'LEARN_EOF'
    SUMMARY = "Learn WiFi template configuration"
    DESCRIPTION = "Installs wpa_supplicant template, systemd-networkd wlan0 unit and regulatory helper"
    LICENSE = "MIT"
    LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

    # Site-specific defaults; override in local.conf if needed.
    LEARN_WIFI_SSID ?= "name"
    LEARN_WIFI_PSK ?= "password"
    LEARN_WIFI_COUNTRY ?= "CN"
    LEARN_WIFI_HIDDEN ?= "0"

    inherit systemd

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SRC_URI = " \
        file://25-wlan0.network;subdir=${BP} \
        file://wpa_supplicant-wlan0.conf;subdir=${BP} \
        file://learn-wifi-regdom.service;subdir=${BP} \
    "

    S = "${UNPACKDIR}/${BP}"

    do_install() {
        install -d ${D}${sysconfdir}/systemd/network
        install -m 0644 ${S}/25-wlan0.network \
            ${D}${sysconfdir}/systemd/network/

        install -d ${D}${sysconfdir}/wpa_supplicant
        WPA_CONF=${D}${sysconfdir}/wpa_supplicant/wpa_supplicant-wlan0.conf
        sed -e 's|@LEARN_WIFI_SSID@|${LEARN_WIFI_SSID}|g' \
            -e 's|@LEARN_WIFI_PSK@|${LEARN_WIFI_PSK}|g' \
            ${S}/wpa_supplicant-wlan0.conf > ${WPA_CONF}
        case "${LEARN_WIFI_HIDDEN}" in
            1|yes|true|on|YES|TRUE|ON)
                sed -i '/^update_config=1/a\sae_pwe=2' ${WPA_CONF}
                sed -i '/^}/i\    scan_ssid=1' ${WPA_CONF}
                sed -i '/^}/i\    key_mgmt=SAE' ${WPA_CONF}
                sed -i '/^}/i\    ieee80211w=2' ${WPA_CONF}
                ;;
        esac
        chmod 0600 ${WPA_CONF}

        install -d ${D}${systemd_system_unitdir}
        sed -e 's|@LEARN_WIFI_COUNTRY@|${LEARN_WIFI_COUNTRY}|g' \
            ${S}/learn-wifi-regdom.service \
            > ${D}${systemd_system_unitdir}/learn-wifi-regdom.service
        chmod 0644 ${D}${systemd_system_unitdir}/learn-wifi-regdom.service

        install -d ${D}${sysconfdir}/systemd/system/multi-user.target.wants
        ln -sf ${systemd_system_unitdir}/wpa_supplicant@wlan0.service \
            ${D}${sysconfdir}/systemd/system/multi-user.target.wants/wpa_supplicant@wlan0.service
    }

    FILES:${PN} += " \
        ${sysconfdir}/systemd/network/25-wlan0.network \
        ${sysconfdir}/systemd/system/multi-user.target.wants/wpa_supplicant@wlan0.service \
        ${sysconfdir}/wpa_supplicant/wpa_supplicant-wlan0.conf \
        ${systemd_system_unitdir}/learn-wifi-regdom.service \
    "

    SYSTEMD_PACKAGES = "${PN}"
    SYSTEMD_SERVICE:${PN} = "learn-wifi-regdom.service"
    SYSTEMD_AUTO_ENABLE = "enable"

    RDEPENDS:${PN} += "wpa-supplicant iw wireless-regdb-static"
    LEARN_EOF

安装路径与权限：
    /etc/systemd/network/25-wlan0.network                         0644
    /etc/wpa_supplicant/wpa_supplicant-wlan0.conf               0600
    /usr/lib/systemd/system/learn-wifi-regdom.service             0644
    /etc/systemd/system/multi-user.target.wants/
        wpa_supplicant@wlan0.service -> /usr/lib/systemd/system/wpa_supplicant@wlan0.service
        learn-wifi-regdom.service    -> /usr/lib/systemd/system/learn-wifi-regdom.service

说明：
    - core-image-learn 的批次 3 和 core-image-terminal-learn 的板级基础包
      默认加入 wifi-config-learn；
    - RDEPENDS 拉入 wpa-supplicant、iw、wireless-regdb-static；
    - 配方默认值：LEARN_WIFI_SSID="name"、LEARN_WIFI_PSK="password"、
      LEARN_WIFI_COUNTRY="CN"、LEARN_WIFI_HIDDEN="0"；使用前可在
      build-learn/conf/local.conf 中覆盖，例如可见 WPA2 热点：
          LEARN_WIFI_SSID = "12"
          LEARN_WIFI_PSK = "12345678"
          LEARN_WIFI_COUNTRY = "CN"
      隐藏 WPA3-SAE 热点（已经过实板验证的 48）：
          LEARN_WIFI_SSID = "48"
          LEARN_WIFI_PSK = "abcd0603"
          LEARN_WIFI_COUNTRY = "CN"
          LEARN_WIFI_HIDDEN = "1"
      注意：包含真实密码的 local.conf 不要提交到公开仓库；
    - LEARN_WIFI_HIDDEN 支持 1/yes/true/on（大小写均可），此时 do_install
      自动在顶层加入 sae_pwe=2（必须放在 network={} 外面），并在
      network={} 内加入：
          scan_ssid=1
          key_mgmt=SAE
          ieee80211w=2
      即隐藏 WPA3-SAE + H2E 热点只需要在 local.conf 配 LEARN_WIFI_HIDDEN；
      默认 0 时保持可见 WPA2 热点模板，不插入这些字段；
    - local.conf 中的变量在 do_install 时替换模板占位符并生成
      /etc/wpa_supplicant/wpa_supplicant-wlan0.conf（0600）和
      /usr/lib/systemd/system/learn-wifi-regdom.service（国家码已展开）；
    - 也可以在板端直接修改 /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
      并重启 wpa_supplicant@wlan0.service，无需重新构建镜像；
    - 不安装 MYIR ifup_wifi_*/hostapd/udhcpd 脚本和配置，AP 模式需要时
      再单独启用 hostapd。

验证：
    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e wifi-config-learn | grep -E '^PN=|^SYSTEMD_SERVICE|^RDEPENDS:|^LEARN_WIFI_'
    bitbake wifi-config-learn
    bitbake core-image-terminal-learn
    find tmp/work/*/wifi-config-learn/*/image -type f -o -type l

期望：rootfs 中存在 25-wlan0.network、wpa_supplicant-wlan0.conf、
learn-wifi-regdom.service 及两个 multi-user.target.wants 链接；
未在 local.conf 覆盖时，wpa_supplicant-wlan0.conf 中为 ssid="name"、
psk="password"，不包含 scan_ssid/key_mgmt/ieee80211w/sae_pwe，regdom
服务为 iw reg set CN；若 local.conf 覆盖了变量，则对应位置为覆盖后的值。
LEARN_WIFI_HIDDEN=1 时，配置应包含顶层 sae_pwe=2、network 内
scan_ssid=1、key_mgmt=SAE、ieee80211w=2。

    本节流程：新建 wifi-config-learn → 安装默认模板和 networkd 单元 → 启用 wpa_supplicant@wlan0 与 regdom 服务 → 构建镜像验证。


#### 5.2.2 ppp-quectel（不采用，已删除）


作用/应用场景：
    MYIR 的 Quectel 4G PPP 拨号配置、quectel-dial 和 chat 脚本。
不采用原因：
    MYIR 未提供 Quectel 4G 硬件模组，无法在板上验证串口/设备节点、
    SIM/拨号流程和 ppp 网络连接；因此不复制、不安装 ppp-quectel，
    避免把未经验证的 ppp 脚本和依赖带入镜像。
处理：
    - 已从 meta-learn 删除：
          meta-learn/recipes-connectivity/ppp-quectel/
    - core-image-learn 批次 4 不再启用 ppp/ppp-quectel；
    - 不在 core-image-learn / core-image-terminal-learn 的 IMAGE_INSTALL
      中出现 ppp-quectel；
    - MYIR 源文件仅作只读参考保留：
          ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-myir/ppp-quectel/
    - 如后续提供并验证 Quectel 模组，再重新评估是否新增 recipe。

删除命令：

    cd ~/project/learn/sources/meta-imx
    git rm -r meta-learn/recipes-connectivity/ppp-quectel

验证：

    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e core-image-learn | grep '^IMAGE_INSTALL='
    find tmp/work/*/core-image-learn/*/rootfs \( -path '*ppp*' -o -iname '*quectel*' \) 2>/dev/null

期望：IMAGE_INSTALL 不含 ppp-quectel；rootfs 中不存在
/etc/ppp/peers/quectel-dial 和 /etc/ppp/chatscripts/quectel-chat-*。

    本节流程：无硬件模组不采用 ppp-quectel → 删除 recipe → 验证镜像无 ppp-quectel 文件。


#### 5.2.3 autorun-script


作用/应用场景：
    提供一个 systemd oneshot 服务和示例 autorun 脚本，用于开机执行
    自定义命令；MYIR 用它作为自动运行脚本入口。
依赖：
    systemd（服务）；脚本本身只做少量 export/echo。
是否必需：
    可选；不是系统启动必需组件。
删减影响：
    删除后不会安装 autorun.service/autorun.sh；从
    core-image-learn 的 IMAGE_INSTALL 去掉 autorun-script 即可。

来源（只读）：
    ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-myir/autorun-script/
        autorun-script.bb
        files/{autorun.service,autorun.sh,licenses/GPL-2}
官方对应：无（MYIR 私有开机自动执行服务/示例脚本，没有官方 recipe）。

新文件：
    meta-learn/recipes-core/autorun-script/autorun-script.bb
    meta-learn/recipes-core/autorun-script/files/autorun.service
    meta-learn/recipes-core/autorun-script/files/autorun.sh
    meta-learn/recipes-core/autorun-script/files/licenses/GPL-2

操作步骤 1：复制 MYIR 文件（files/ 内保持原文件名；在 ~/project/learn 执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-core/autorun-script/files/licenses
    src=../imx/sources/meta-myir/meta-myir-bsp/recipes-myir/autorun-script/files
    dst=sources/meta-imx/meta-learn/recipes-core/autorun-script/files
    cp "$src/autorun.service" "$dst/autorun.service"
    cp "$src/autorun.sh" "$dst/autorun.sh"
    cp "$src/licenses/GPL-2" "$dst/licenses/GPL-2"
    chmod 0755 "$dst/autorun.sh"
    chmod 0644 "$dst/autorun.service" "$dst/licenses/GPL-2"

MYIR 源文件不需要修改：autorun.service 的 ExecStart 已是
/usr/bin/autorun.sh，autorun.sh 内容不变；直接按原名安装。

操作步骤 2：创建 recipe（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-core/autorun-script
    cat > sources/meta-imx/meta-learn/recipes-core/autorun-script/autorun-script.bb <<'LEARN_EOF'
    SUMMARY = "auto run scripts"
    DESCRIPTION = "sometimes we need scripts auto run with system boot up"
    LICENSE = "GPL-2.0-or-later"
    LIC_FILES_CHKSUM = "file://${THISDIR}/files/licenses/GPL-2;md5=893e842b220e4ff976ebe9a212f5e51d"

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SRC_URI = " \
        file://autorun.service;subdir=${BP} \
        file://autorun.sh;subdir=${BP} \
        file://licenses/GPL-2;subdir=${BP} \
    "

    PACKAGE_ARCH = "${MACHINE_ARCH}"

    inherit systemd

    S = "${UNPACKDIR}/${BP}"

    do_install() {
        install -d ${D}${systemd_system_unitdir}
        install -d ${D}${bindir}

        install -m 0644 ${S}/autorun.service \
            ${D}${systemd_system_unitdir}/autorun.service
        install -m 0755 ${S}/autorun.sh ${D}${bindir}/autorun.sh
    }

    FILES:${PN} += " \
        ${systemd_system_unitdir}/autorun.service \
    "

    SYSTEMD_PACKAGES = "${PN}"
    SYSTEMD_SERVICE:${PN} = "autorun.service"
    SYSTEMD_AUTO_ENABLE = "enable"
    LEARN_EOF

说明：
    - 占位脚本只 echo 一行；需要自动运行命令时在 files/autorun.sh 里追加
      （安装后为 /usr/bin/autorun.sh）；
    - MYIR 原 recipe 声明 GPL-2.0-or-later，而许可文件内容是
      “LICENSE = "GPL-2.0-only"”；首次同步保持原样，后续单独修正。

操作步骤 3：验证：
    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e autorun-script | grep -E '^PN=|^SYSTEMD_SERVICE'
    bitbake autorun-script
    find tmp/work/*/autorun-script/*/image -type f

期望：/lib/systemd/system/autorun.service（或 usr/lib/systemd/system，
取决于 systemd_unitdir）、/usr/bin/autorun.sh；service ExecStart 指向
/usr/bin/autorun.sh。

    本节流程：复制 MYIR autorun 服务/脚本（保持原名）→ 写 recipe → 验证 service 安装。


#### 5.2.4 board-info


作用/应用场景：
    安装 /etc/hwrevision、/etc/sw-versions、/etc/board_part_info.conf
    和 /etc/learn-swupdate.sh（开机生成 SWUpdate conf.d 配置）；用于
    SWUpdate 硬件/版本校验和 A/B 启动槽切换。
依赖：
    bash、fw_env.config（uboot-env）、SWUpdate 运行时配置。
是否必需：
    使用 SWUpdate / A-B OTA 时必需；不做 OTA 时可选。
删减影响：
    删除后 /etc/hwrevision、/etc/sw-versions、/etc/learn-swupdate.sh
    不再安装，SWUpdate 的 hardware-compatibility、sw-versions 检查和
    运行时 dualA/dualB 配置会失效；需同时去掉 SWUPDATE 镜像包和
    swupdate 配置，不能只删 recipe。

来源（只读）：
    ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-myir/board-info/
        board-info.bb
        board-info/board_part_info.conf
        board-info/hwrevision
        board-info/licenses/GPL-2
        board-info/myir-swupdate.service
        board-info/myir-swupdate.sh
        board-info/sw-versions
官方对应：无（SWUpdate 的固定契约路径来自 meta-swupdate 及层内约定）。

MYIR 文档依据（为什么这些文件存在）：
    ~/project/doc/myir/应用笔记/MYD-LMX9X OTA应用笔记.pdf 说明：
        - U-Boot env 使用 boot_limit/mmcbootpart/mmcbootpart_back 管理 A/B
          启动槽；文档示例是 p1 内核+dtb、p2/p3 为 A/B 根文件系统，最终
          HEAD 改为 p1 BOOT_A、p2 ROOT_A、p3 BOOT_B、p4 ROOT_B，
          ROOTFS_A_PART=2、ROOTFS_B_PART=4；
        - /etc/myir-swupdate.sh 在开机时根据当前根分区（最终 HEAD）生成
          /etc/swupdate/conf.d/99-myir-swupdate.conf，选择
          dualA_to_dualB 或 dualB_to_dualA（文档旧版写 /etc/myir-swupdate.cfg）；
        - /etc/hwrevision、/etc/sw-versions 供 SWUpdate 校验硬件兼容性
          和软件版本；/etc/swupdate.cfg、/etc/swu_public.pem 用于签名校验；
        - 因此 learn 版本只改脚本名/配置名，保持 /etc/hwrevision、
          /etc/sw-versions、/etc/swupdate.cfg、/etc/swu_public.pem、
          /etc/fw_env.config 等固定契约路径不变；服务改为 Type=oneshot、
          Before=swupdate.service，是为了保证 swupdate.service 读取配置之前
          99-learn-swupdate.conf 已经生成。

新文件：
    meta-learn/recipes-core/board-info/board-info.bb
    meta-learn/recipes-core/board-info/files/board_part_info.conf
    meta-learn/recipes-core/board-info/files/learn-swupdate.service
    meta-learn/recipes-core/board-info/files/learn-swupdate.sh
    meta-learn/recipes-core/board-info/files/sw-versions
    meta-learn/recipes-core/board-info/files/licenses/GPL-2

操作步骤 1：复制 MYIR 文件并改名，并创建 learn-swupdate.service（在 ~/project/learn 执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-core/board-info/files/licenses
    src=../imx/sources/meta-myir/meta-myir-bsp/recipes-myir/board-info/board-info
    dst=sources/meta-imx/meta-learn/recipes-core/board-info/files
    cp "$src/board_part_info.conf" "$dst/board_part_info.conf"
    cp "$src/sw-versions" "$dst/sw-versions"
    cp "$src/licenses/GPL-2" "$dst/licenses/GPL-2"
    cp "$src/myir-swupdate.sh" "$dst/learn-swupdate.sh"
    chmod 0755 "$dst/learn-swupdate.sh"
    chmod 0644 "$dst/board_part_info.conf" "$dst/sw-versions" "$dst/licenses/GPL-2"
    cat > "$dst/learn-swupdate.service" <<'LEARN_EOF'
    [Unit]
    Description=Learn SWUpdate configuration service
    After=systemd-journald.service
    Before=swupdate.service

    [Service]
    Type=oneshot
    ExecStart=/etc/learn-swupdate.sh
    RemainAfterExit=yes
    KillMode=mixed

    [Install]
    WantedBy=multi-user.target
    LEARN_EOF
    chmod 0644 "$dst/learn-swupdate.service"

操作步骤 2：修改复制后的文件内容（并与 learn-swupdate.service 对照）：
    1) board_part_info.conf（源文件和安装名均保持 /etc/board_part_info.conf，内容不变）：
           EMMC_DEV=2
           SD_DEV=1
           ROOTFS_A_PART=2
           ROOTFS_B_PART=4
    2) sw-versions -> sw-versions（固定契约名不变，内容不变）：
           bootloader 1.0
           rootfs 1.0
           imx-boot 1.0
    3) myir-swupdate.service -> learn-swupdate.service（内容）：
           [Unit]
           Description=Learn SWUpdate configuration service
           After=systemd-journald.service
           Before=swupdate.service

           [Service]
           Type=oneshot
           ExecStart=/etc/learn-swupdate.sh
           RemainAfterExit=yes
           KillMode=mixed

           [Install]
           WantedBy=multi-user.target
       （相对 MYIR：改名、Description 改 learn、存在时间改为 Before=swupdate.service
         和 Type=oneshot，确保 swupdate.service 读取 conf.d 前配置已生成。）
    4) myir-swupdate.sh -> learn-swupdate.sh（行号按 MYIR 原文件）：

           行号  操作   原文 -> 修改后
           ----- ------ ---------------------------------------------------------
           1     修改   #!/bin/sh -> #!/bin/bash
                        （脚本用了 [[ =~ ]] bash 语法；同时 recipe 增加 RDEPENDS bash）
           25    清理   行尾空格（local current_rootfs="$1" 后多余空格）
           57    修改   cat > /etc/swupdate/conf.d/99-myir-swupdate.conf << 'EOF'
                        -> cat > /etc/swupdate/conf.d/99-learn-swupdate.conf << 'EOF'
           58    修改   SWUPDATE_ARGS URL：
                        http://192.168.40.241/myir_1.0_LF_v6.12.49_2.1.0_singlecopy_emmc_image_20260415_sign.swu
                        -> http://192.168.10.2/core-image-learn-imx93-11x11-lpddr4x-evk-learn.rootfs.swu
                        （-e stable,dualA_to_dualB 不变）
           64    修改   同上（另一处分支）
           65    修改   SWUPDATE_ARGS URL 同上（-e stable,dualB_to_dualA 不变）
           74    修改   cat /etc/swupdate/conf.d/99-myir-swupdate.conf
                        -> cat /etc/swupdate/conf.d/99-learn-swupdate.conf

       learn-swupdate.sh 最小 unified diff：

           --- myir-swupdate.sh
           +++ learn-swupdate.sh
           @@ -1,4 +1,4 @@
           -#!/bin/sh
           +#!/bin/bash
            . /etc/board_part_info.conf
            echo EMMC_DEV ${EMMC_DEV}
            echo SD_DEV ${SD_DEV}
           @@ -18,11 +18,10 @@
                            fi
                    done

           -
            }

            check_need_replace_env() {
           -    local current_rootfs="$1"
           +    local current_rootfs="$1"

                if [[ -z "$current_rootfs" ]]; then
                    current_rootfs=$(sed -n 's/.*root=\([^ ]*\).*/\1/p' /proc/cmdline)
           @@ -44,7 +43,6 @@
                fi
            }

           -
            function_on_different_part()
            {
                    part_num=${current_rootfs##*p}
           @@ -54,15 +52,15 @@
                    case "$part_num" in
                    ${ROOTFS_A_PART})
                            echo "rootfs A part"
           -                cat > /etc/swupdate/conf.d/99-myir-swupdate.conf << 'EOF'
           -SWUPDATE_ARGS="-v -d -uhttp://192.168.40.241/myir_1.0_LF_v6.12.49_2.1.0_singlecopy_emmc_image_20260415_sign.swu -e stable,dualA_to_dualB"
           +                cat > /etc/swupdate/conf.d/99-learn-swupdate.conf << 'EOF'
           +SWUPDATE_ARGS="-v -d -uhttp://192.168.10.2/core-image-learn-imx93-11x11-lpddr4x-evk-learn.rootfs.swu -e stable,dualA_to_dualB"
            SWUPDATE_WEBSERVER_ARGS=""
            EOF
                    ;;
                    ${ROOTFS_B_PART})
                            echo "rootfs B part"
           -                cat > /etc/swupdate/conf.d/99-myir-swupdate.conf << 'EOF'
           -SWUPDATE_ARGS="-v -d -uhttp://192.168.40.241/myir_1.0_LF_v6.12.49_2.1.0_singlecopy_emmc_image_20260415_sign.swu -e stable,dualB_to_dualA"
           +                cat > /etc/swupdate/conf.d/99-learn-swupdate.conf << 'EOF'
           +SWUPDATE_ARGS="-v -d -uhttp://192.168.10.2/core-image-learn-imx93-11x11-lpddr4x-evk-learn.rootfs.swu -e stable,dualB_to_dualA"
            SWUPDATE_WEBSERVER_ARGS=""
            EOF
                    ;;
           @@ -71,13 +69,11 @@
                            exit 1
                    esac

           -        cat /etc/swupdate/conf.d/99-myir-swupdate.conf
           +        cat /etc/swupdate/conf.d/99-learn-swupdate.conf
            }

           -
            check_root_part_cmdline

            check_need_replace_env

            function_on_different_part
           -

       SWUPDATE_ARGS 的 URL 修改为本地 OTA 服务器和实际编译镜像名：
       http://192.168.10.2/core-image-learn-imx93-11x11-lpddr4x-evk-learn.rootfs.swu
       （Yocto SWUpdate 镜像的稳定链接名；实际时间戳文件由该链接指向），
       -e 模式保持 dualA_to_dualB / dualB_to_dualA 不变。
       实际 OTA 测试前按你的服务器/IP 和 .swu 文件名调整；注意 .swu 的
       hardware-compatibility 要与新 MACHINE（/etc/hwrevision 内容）一致。
       其余函数（check_root_part_cmdline、check_need_replace_env、
       function_on_different_part）保持不变。
       （diff 中 TAB 缩进按 8 个空格展示；复制后同时清理行尾空白和连续
         多余空行，文件末尾保留单个换行；修改时只替换上表列出的字符串，
         不要改动其它缩进。）
    5) hwrevision 占位空文件不再需要单独放入 SRC_URI；recipe 直接在 do_install
       里 echo "${MACHINE} ${HW_MAJOR}.${HW_MINOR}" > ${D}${sysconfdir}/hwrevision。
    6) licenses/GPL-2 -> licenses/GPL-2，内容不变。

操作步骤 3：创建 recipe（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-core/board-info
    cat > sources/meta-imx/meta-learn/recipes-core/board-info/board-info.bb <<'LEARN_EOF'
    SUMMARY = "Learn board info and SWUpdate launcher"
    DESCRIPTION = "Installs hwrevision, sw-versions, board partition info and SWUpdate launcher service"
    LICENSE = "GPL-2.0-only"
    LIC_FILES_CHKSUM = "file://licenses/GPL-2;md5=a3ac5472be79591e880a452856ca24d1"

    inherit systemd

    HW_MAJOR ?= "1"
    HW_MINOR ?= "0"

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SRC_URI = " \
        file://licenses/GPL-2;subdir=${BP} \
        file://learn-swupdate.service;subdir=${BP} \
        file://learn-swupdate.sh;subdir=${BP} \
        file://board_part_info.conf;subdir=${BP} \
        file://sw-versions;subdir=${BP} \
    "

    S = "${UNPACKDIR}/${BP}"

    do_install() {
        install -d ${D}${systemd_system_unitdir}
        install -d ${D}${sysconfdir}

        install -m 0644 ${S}/learn-swupdate.service \
            ${D}${systemd_system_unitdir}/
        install -m 0755 ${S}/learn-swupdate.sh ${D}${sysconfdir}/
        install -m 0644 ${S}/sw-versions ${D}${sysconfdir}/sw-versions
        echo "${MACHINE} ${HW_MAJOR}.${HW_MINOR}" > ${D}${sysconfdir}/hwrevision
        install -m 0644 ${S}/board_part_info.conf \
            ${D}${sysconfdir}/board_part_info.conf
    }

    SYSTEMD_PACKAGES = "${PN}"
    SYSTEMD_SERVICE:${PN} = "learn-swupdate.service"
    SYSTEMD_AUTO_ENABLE = "enable"

    RDEPENDS:${PN} += "bash"
    LEARN_EOF

固定契约路径（必须保持这些名字，不改 learn）：
    /etc/hwrevision
    /etc/sw-versions
    /etc/fw_env.config
    /etc/swupdate.cfg
    /etc/swu_public.pem
    /etc/swupdate/conf.d/   （运行时 learn-swupdate.sh 生成 99-learn-swupdate.conf）
    /etc/board_part_info.conf 保持 MYIR 原名（无 myir 前缀）
    /etc/learn-swupdate.sh 是 MYIR 私有脚本的新路径（按规则改 learn）

操作步骤 4：验证：
    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e board-info | grep -E '^PN=|^SRC_URI=|^SYSTEMD_SERVICE=|^RDEPENDS'
    bitbake board-info
    find tmp/work/*/board-info/*/image -type f
    cat tmp/work/*/board-info/*/image/etc/hwrevision
    cat tmp/work/*/board-info/*/image/etc/sw-versions
    cat tmp/work/*/board-info/*/image/etc/board_part_info.conf
    grep -n 'learn-swupdate\|99-learn' tmp/work/*/board-info/*/image/etc/learn-swupdate.sh

期望：
    image 中有 /etc/hwrevision（内容 imx93-11x11-lpddr4x-evk-learn 1.0）、
    /etc/sw-versions、/etc/board_part_info.conf、/etc/learn-swupdate.sh；
    service 为 learn-swupdate.service；脚本中 . /etc/board_part_info.conf
    且输出路径 99-learn-swupdate.conf。

    本节流程：复制 MYIR board-info 脚本/配置 → 改名并修正 swupdate 服务 → 写 recipe 安装 hwrevision/sw-versions/分区信息 → 验证。


#### 5.2.5 myir-lvgl -> lvgl-learn


作用/应用场景：
    编译并安装 MYIR 的 MEasyLVGL 示例程序，用于显示/GUI 验证。
依赖：
    图形/显示环境（LVGL、DRM/Wayland 或 MYIR 配置的显示栈）和
    MYIR 的 MEasyLVGL GitHub 仓库。
是否必需：
    可选；与系统启动、网络、OTA 无依赖关系。
删减影响：
    删除后不会有 LVGL demo；从 core-image-learn 的 IMAGE_INSTALL
    去掉 lvgl-learn，并删除 recipe 即可。

来源（只读）：
    ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-myir/myir-lvgl/myir-lvgl_1.0.bb
官方对应：无（源码来自 MYIR 的 github 仓库）。

新文件：
    meta-learn/recipes-graphics/lvgl-learn/lvgl-learn_1.0.bb

操作步骤 1：创建 recipe（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-graphics/lvgl-learn
    cat > sources/meta-imx/meta-learn/recipes-graphics/lvgl-learn/lvgl-learn_1.0.bb <<'LEARN_EOF'
    DESCRIPTION = "MEasyLVGL GUI Library"
    LICENSE = "CLOSED"

    SRC_URI = "gitsm://github.com/MYiR-Dev/MEasyLVGL.git;protocol=https;branch=lf-6.12.y-myd-lmx9x-11x11"
    SRCREV = "95ddc7da6a83eebe90ece565d307a59bd5f55f81"

    S = "${WORKDIR}/git"

    inherit cmake

    EXTRA_OECMAKE += " \
        -DCMAKE_BUILD_TYPE=Release \
    "

    do_install() {
        install -d ${D}${bindir}
        install -m 0755 ${B}/myir_lvgl ${D}${bindir}/learn_lvgl

        install -d ${D}${datadir}/learn/lv_demos

        if [ -d ${S}/lv_demos/src/high_res/slides ]; then
            cp -r ${S}/lv_demos/src/high_res/slides ${D}${datadir}/learn/lv_demos/
        fi

        if [ -d ${S}/lv_demos/src/high_res/assets ]; then
            cp -r ${S}/lv_demos/src/high_res/assets ${D}${datadir}/learn/lv_demos/
        fi
    }

    FILES:${PN} += " \
        ${bindir}/learn_lvgl \
        ${datadir}/learn/lv_demos \
    "
    LEARN_EOF

说明：
    - 编译出的二进制名仍是源码工程里的 myir_lvgl（在 ${B}/myir_lvgl）；
      安装时改名为 ${bindir}/learn_lvgl；
    - 数据目录 /usr/share/myir/lv_demos 改为 /usr/share/learn/lv_demos；
    - SRC_URI 的 branch 名 lf-6.12.y-myd-lmx9x-11x11 是 MYIR 源码仓库分支名，
      SRCREV 固定值不变；源码仓库改名后同步更新；
    - LICENSE=CLOSED 保持 MYIR 原样（源码仓库无公开 license）。

操作步骤 2：验证：
    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e lvgl-learn | grep -E '^PN=|^SRCREV=|^S='
    bitbake lvgl-learn
    find tmp/work/*/lvgl-learn/*/image -type f | head

期望：/usr/bin/learn_lvgl 和 /usr/share/learn/lv_demos 下资源存在。

    本节流程：复制/改名 recipes 和源码地址 → 写 lvgl-learn_1.0.bb → 构建验证。


#### 5.2.6 test-function-learn


作用/应用场景：
    编译 uart_test、watchdog_test 测试工具，用于串口和
    看门狗功能验证。
依赖：
    C 编译器/原生构建环境；设备端直接运行测试二进制。
是否必需：
    可选，调试/验收工具；量产最小镜像可去掉。
删减影响：
    删除后 /usr/bin/uart_test、watchdog_test 不可用；
    从 core-image-learn 的 IMAGE_INSTALL 去掉该包并删除 recipe。

来源（只读）：
    ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-myir/myir-test-function/
        myir-test-function_1.0.bb
        files/{Makefile,uart_test.c,watchdog.c}
官方对应：无（MYIR 板级串口/看门狗测试工具，没有官方 recipe）。

新文件：
    meta-learn/recipes-devtools/test-function/test-function-learn_1.0.bb
    meta-learn/recipes-devtools/test-function/files/Makefile
    meta-learn/recipes-devtools/test-function/files/uart_test.c
    meta-learn/recipes-devtools/test-function/files/watchdog.c

操作步骤 1：复制 MYIR 文件（在 ~/project/learn 执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-devtools/test-function/files
    src=../imx/sources/meta-myir/meta-myir-bsp/recipes-myir/myir-test-function/files
    dst=sources/meta-imx/meta-learn/recipes-devtools/test-function/files
    cp "$src/Makefile" "$src/uart_test.c" "$src/watchdog.c" "$dst/"

MYIR 源文件不需要修改：Makefile 目标名和 uart_test.c/watchdog.c
直接使用原名。

操作步骤 2：创建 recipe（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-devtools/test-function
    cat > sources/meta-imx/meta-learn/recipes-devtools/test-function/test-function-learn_1.0.bb <<'LEARN_EOF'
    SUMMARY = "UART and Watchdog test applications for learn boards"
    DESCRIPTION = "Simple UART and watchdog test programs for RS232/RS485 and watchdog testing"
    LICENSE = "MIT"
    LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SRC_URI = " \
        file://uart_test.c;subdir=${BP} \
        file://watchdog.c;subdir=${BP} \
        file://Makefile;subdir=${BP} \
    "

    PACKAGE_ARCH = "${MACHINE_ARCH}"

    S = "${UNPACKDIR}/${BP}"

    do_compile() {
        oe_runmake
    }

    do_install() {
        install -d ${D}${bindir}
        install -m 0755 ${S}/uart_test ${D}${bindir}/uart_test
        install -m 0755 ${S}/watchdog_test ${D}${bindir}/watchdog_test
    }

    FILES:${PN} += " \
        ${bindir}/uart_test \
        ${bindir}/watchdog_test \
    "
    LEARN_EOF

说明：可执行文件名保持 MYIR 原名 uart_test / watchdog_test；
Makefile 不需要修改。

操作步骤 3：验证：
    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e test-function-learn | grep -E '^PN=|^SRC_URI='
    bitbake test-function-learn
    find tmp/work/*/test-function-learn/*/image -type f

期望：/usr/bin/uart_test、/usr/bin/watchdog_test 存在。

    本节流程：复制 MYIR uart/watchdog 测试源码（保持原名）→ 写 recipe → 验证生成 uart_test/watchdog_test。


#### 5.2.7 tools-learn


当前状态：当前阶段暂不创建 tools-learn（保留本节教程，后续需要音频/摄像头
示例时再按本节创建）；该 recipe 不加入默认镜像。

作用/应用场景：
    安装 MYIR 的测试脚本（音频播放、摄像头 capture/preview）和示例
    音视频文件，用于板级功能演示。
依赖：
    对应硬件/工具（音频、摄像头）和 bash；包含较大的 MP3/WAV 音频资源。
是否必需：
    可选，演示用途；量产通常裁剪或删除大音频。
删减影响：
    删除后 /etc/learn_test/ 脚本和 /usr/share/learn/Music/ 示例资源
    不存在；可从 core-image-learn 去掉 tools-learn，再按需删除
    recipe/files 或只保留脚本、删音频文件。

来源（只读）：
    ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-myir/myir-tools/
        myir-tools.bb
        files/myd-lmx9x-11x11/etc/myir_test/{myir_audio_play,myir_camera_capture,myir_camera_preview}
        files/myd-lmx9x-11x11/usr/share/myir/{song.mp3,song.wav}
        files/myd-lmx9x-11x11/licenses/GPL-2
官方对应：无（MYIR 私有测试脚本/音视频示例，没有官方 recipe）。

新文件：
    meta-learn/recipes-support/tools/tools-learn.bb
    meta-learn/recipes-support/tools/files/imx93-11x11-lpddr4x-evk-learn/
        etc/learn_test/learn_audio_play
        etc/learn_test/learn_camera_capture
        etc/learn_test/learn_camera_preview
        usr/share/learn/Music/song.mp3
        usr/share/learn/Music/song.wav
        licenses/GPL-2

操作步骤 1：复制 MYIR 文件并改名（在 ~/project/learn 执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-support/tools/files/imx93-11x11-lpddr4x-evk-learn/etc/learn_test \
             sources/meta-imx/meta-learn/recipes-support/tools/files/imx93-11x11-lpddr4x-evk-learn/usr/share/learn/Music \
             sources/meta-imx/meta-learn/recipes-support/tools/files/imx93-11x11-lpddr4x-evk-learn/licenses
    src=../imx/sources/meta-myir/meta-myir-bsp/recipes-myir/myir-tools/files/myd-lmx9x-11x11
    dst=sources/meta-imx/meta-learn/recipes-support/tools/files/imx93-11x11-lpddr4x-evk-learn
    cp "$src/etc/myir_test/myir_audio_play" "$dst/etc/learn_test/learn_audio_play"
    cp "$src/etc/myir_test/myir_camera_capture" "$dst/etc/learn_test/learn_camera_capture"
    cp "$src/etc/myir_test/myir_camera_preview" "$dst/etc/learn_test/learn_camera_preview"
    cp "$src/usr/share/myir/song.mp3" "$dst/usr/share/learn/Music/song.mp3"
    cp "$src/usr/share/myir/song.wav" "$dst/usr/share/learn/Music/song.wav"
    cp "$src/licenses/GPL-2" "$dst/licenses/GPL-2"
    chmod 0755 "$dst/etc/learn_test/learn_audio_play" "$dst/etc/learn_test/learn_camera_capture" "$dst/etc/learn_test/learn_camera_preview"

操作步骤 2：修改复制后的文件内容：
    1) 目录 files/myd-lmx9x-11x11/ 改名为
       files/imx93-11x11-lpddr4x-evk-learn/（因为 FILESEXTRAPATHS 使用 ${MACHINE}）；
    2) etc/myir_test/myir_audio_play -> etc/learn_test/learn_audio_play
       内容里两处路径（行号按 MYIR 原文件）：
           第 9 行  /usr/share/myir/Music/song.mp3 -> /usr/share/learn/Music/song.mp3
           第 12 行 /usr/share/myir/Music/song.wav -> /usr/share/learn/Music/song.wav
       learn_audio_play 最小 unified diff：
           --- myir_audio_play
           +++ learn_audio_play
           @@ -6,10 +6,10 @@

            case $choice in
                1)
           -        gst-play-1.0 /usr/share/myir/Music/song.mp3
           +        gst-play-1.0 /usr/share/learn/Music/song.mp3
                    ;;
                2)
           -        gst-play-1.0 /usr/share/myir/Music/song.wav
           +        gst-play-1.0 /usr/share/learn/Music/song.wav
                    ;;
                *)
                    echo "Invalid choice."
    3) etc/myir_test/myir_camera_capture -> etc/learn_test/learn_camera_capture
       内容不变（没有 myir 路径）。
    4) etc/myir_test/myir_camera_preview -> etc/learn_test/learn_camera_preview
       内容不变。
    5) usr/share/myir/ -> usr/share/learn/Music/（song.mp3、song.wav 文件内容不变）
    6) licenses/GPL-2 内容不变。

操作步骤 3：创建 recipe（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-support/tools
    cat > sources/meta-imx/meta-learn/recipes-support/tools/tools-learn.bb <<'LEARN_EOF'
    SUMMARY = "Learn audio and camera test utilities"
    DESCRIPTION = "Learn audio/camera test scripts and sample media files"
    LICENSE = "GPL-2.0-only"
    LIC_FILES_CHKSUM = "file://${THISDIR}/files/${MACHINE}/licenses/GPL-2;md5=a3ac5472be79591e880a452856ca24d1"

    FILESEXTRAPATHS:prepend := "${THISDIR}/files/${MACHINE}:"

    SRC_URI = " \
        file://etc/learn_test/learn_audio_play;subdir=${BP} \
        file://etc/learn_test/learn_camera_capture;subdir=${BP} \
        file://etc/learn_test/learn_camera_preview;subdir=${BP} \
        file://usr/share/learn/Music/song.mp3;subdir=${BP} \
        file://usr/share/learn/Music/song.wav;subdir=${BP} \
        file://licenses/GPL-2;subdir=${BP} \
    "

    PACKAGE_ARCH = "${MACHINE_ARCH}"

    S = "${UNPACKDIR}/${BP}"

    do_install() {
        install -d ${D}${datadir}/learn/Music
        install -d ${D}${sysconfdir}/learn_test

        install -m 0755 ${S}/etc/learn_test/learn_audio_play \
            ${D}${sysconfdir}/learn_test/
        install -m 0755 ${S}/etc/learn_test/learn_camera_capture \
            ${D}${sysconfdir}/learn_test/
        install -m 0755 ${S}/etc/learn_test/learn_camera_preview \
            ${D}${sysconfdir}/learn_test/

        install -m 0644 ${S}/usr/share/learn/Music/song.mp3 \
            ${D}${datadir}/learn/Music/
        install -m 0644 ${S}/usr/share/learn/Music/song.wav \
            ${D}${datadir}/learn/Music/
    }

    FILES:${PN} += " \
        ${datadir}/learn/Music/ \
        ${sysconfdir}/learn_test/ \
    "
    LEARN_EOF

说明：
    - PACKAGE_ARCH = "${MACHINE_ARCH}" 必须保留，因为 FILESEXTRAPATHS 使用
      ${MACHINE} 选择文件；
    - 大文件 song.mp3（约 3MB）和 song.wav（约 14MB）首次同步保留以便功能
      等价；生产裁剪作为后续提交；
    - 脚本在 /etc/learn_test/ 下，测试命令改为
      /etc/learn_test/learn_audio_play 等。

操作步骤 4：验证：
    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e tools-learn | grep -E '^PN=|^FILESEXTRAPATHS=|^PACKAGE_ARCH='
    bitbake tools-learn
    find tmp/work/*/tools-learn/*/image -type f | sort

期望：/etc/learn_test/learn_audio_play、learn_camera_capture、
learn_camera_preview、/usr/share/learn/Music/song.mp3、song.wav。

    本节流程：复制 MYIR 测试脚本/音频资源 → 改目录和脚本路径为 learn 名 → 写 recipe → 构建并按需裁剪。


#### 5.2.8 uboot-env


作用/应用场景：
    安装 /etc/fw_env.config，告诉 libubootenv/fw_printenv/fw_setenv
    U-Boot env 在 eMMC 上的偏移和大小；SWUpdate bootenv 也读取它。
依赖：
    必须与 MYIR U-Boot 的 env 布局一致（0x700000 / 0x704000 / 0x4000）；
    core-image-learn 同时安装 u-boot-imx-env、libubootenv、libubootenv-bin。
是否必需：
    使用 fw_printenv/fw_setenv、U-Boot env 或 SWUpdate bootenv 时必需。
删减影响：
    删除后 fw_printenv/fw_setenv 找不到正确 env（默认路径不匹配）；
    如确实不用 U-Boot env，可连同镜像里的 libubootenv 相关包一起裁剪，
    但不要保留一个缺少配置却仍被 SWUpdate 依赖的环境。

来源（只读）：
    ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-bsp/uboot-env/uboot-env.bb
    ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-bsp/uboot-env/files/fw_env.config.myd-lmx9x-11x11
官方对应：无（配置由 MYIR 的 U-Boot env 偏移决定；固定契约路径
/etc/fw_env.config）。

新文件：
    meta-learn/recipes-bsp/uboot-env/uboot-env.bb
    meta-learn/recipes-bsp/uboot-env/files/
        fw_env.config.imx93-11x11-lpddr4x-evk-learn

fw_env.config.imx93-11x11-lpddr4x-evk-learn 完整内容（两行，与 MYIR 一致）：

    /dev/mmcblk0 0x700000 0x4000
    /dev/mmcblk0 0x704000 0x4000

操作步骤 1：从 MYIR 复制并改名（在 ~/project/learn 执行；原文件字段间空白保持不变）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/uboot-env/files
    src=../imx/sources/meta-myir/meta-myir-bsp/recipes-bsp/uboot-env/files
    dst=sources/meta-imx/meta-learn/recipes-bsp/uboot-env/files
    cp "$src/fw_env.config.myd-lmx9x-11x11" \
       "$dst/fw_env.config.imx93-11x11-lpddr4x-evk-learn"
    chmod 0644 "$dst/fw_env.config.imx93-11x11-lpddr4x-evk-learn"

操作步骤 2：创建 recipe（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/uboot-env
    cat > sources/meta-imx/meta-learn/recipes-bsp/uboot-env/uboot-env.bb <<'LEARN_EOF'
    SUMMARY = "Learn U-Boot environment configuration"
    DESCRIPTION = "Installs /etc/fw_env.config for the learn machine"
    LICENSE = "MIT"
    LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SRC_URI = "file://fw_env.config.${MACHINE};subdir=${BP}"

    PACKAGE_ARCH = "${MACHINE_ARCH}"

    S = "${UNPACKDIR}/${BP}"

    do_install() {
        install -d ${D}${sysconfdir}
        install -m 0644 ${S}/fw_env.config.${MACHINE} \
            ${D}${sysconfdir}/fw_env.config
    }

    FILES:${PN} += "${sysconfdir}/fw_env.config"
    LEARN_EOF

说明：
    - 去掉 MYIR 原 recipe 的 `inherit allarch`；因为内容按 ${MACHINE}
      选择文件，必须用 PACKAGE_ARCH = "${MACHINE_ARCH}"；
    - 偏移量 0x700000 / 0x704000 / 0x4000 必须与 MYIR U-Boot 的环境存储
      配置一致；将来改 U-Boot env 布局时同步修改；
    - 固定契约路径仍为 /etc/fw_env.config。

操作步骤 3：验证：
    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e uboot-env | grep -E '^PN=|^SRC_URI=|^PACKAGE_ARCH='
    bitbake uboot-env
    cat tmp/work/*/uboot-env/*/image/etc/fw_env.config

期望：输出两行 /dev/mmcblk0 0x700000 0x4000 和 0x704000 0x4000。

    本节流程：按 MACHINE 复制 fw_env.config → 写 uboot-env recipe → 验证 /etc/fw_env.config 偏移。


#### 5.2.9 cst-signing-tools（可选，默认跳过）


当前状态：当前阶段暂不创建 cst-signing-tools（保留本节和 6.5 教程，后续需要
开启 secure-boot 时再按 6.5 创建）。

作用/应用场景：
    部署 CST 4.0.1、keys/crts 和 csf_*.txt，供 imx-boot 在构建时做
    AHAB 签名；仅在开启 secure-boot 构建时需要。
依赖：
    imx-boot_1.0.bbappend（6.6）在 UBOOT_SIGN_ENABLE=1 时依赖本 recipe；
    默认 machine conf 中 secure-boot 关闭时不会调用 cst。
是否必需：
    默认构建不需要，未启用安全启动时 6.5 和 6.6 都可整体跳过；需要
    生成签名镜像或执行 6.6 安全启动回归测试时，先补本节 recipe，再补
    6.6 的 imx-boot 签名 append。
删减影响：
    跳过/删除后无法执行 6.6 的安全启动签名；必须保持
    UBOOT_SIGN_ENABLE=0 且不要启用 secure-boot。6.6 的 append 在默认
    关闭时仍可保留（不触发 cst 依赖和签名逻辑），也可与 6.5 一并不做。
    recipe 内含私钥材料，不能推到公开仓库；学习流程不执行任何 fuse/OTP
    烧写。详细内容见 6.5。

见 6.5（recipe 完整内容、文件复制、部署目录 cst-signing-learn、安全提醒）。

    本节流程：默认跳过；需要安全启动签名时按 6.5 创建 CST/密钥/CSF recipe 并部署到 cst-signing-learn；学习流程只构建，不烧写 fuse/OTP。


#### 5.2.10 optee-examples-learn_4.4.0.bb


作用/应用场景：
    基于 meta-arm 的 optee-examples.inc 构建 learn 版本的 OP-TEE 示例程序
    （CA/TA/tee-supplicant 插件），用于验证 OP-TEE client、TA devkit 和
    安全世界示例；可选，不参与普通最小系统启动。

依赖：
    meta-arm 层；NXP dynamic-layers/meta-arm 提供的 optee-client、
    optee-os-tadevkit 4.8.0.imx（通过 PREFERRED_VERSION 选中）。
是否必需：
    可选，仅 OP-TEE 示例/测试需要；当前最小系统可不加入镜像。
删减影响：
    删除后 core-image-learn 的 OPTEE_TEST 不能包含 optee-examples-learn
    （可清空或去掉该包）；不影响 OP-TEE OS/client/test 本身。

来源（只读）：
    ~/project/learn/sources/meta-arm/meta-arm/recipes-security/optee/
        optee-examples.inc
        optee-examples_4.4.0.bb
    ../imx/sources/meta-myir/meta-myir-bsp/dynamic-layers/meta-arm/
        recipes-security/optee/optee-examples_4.8.0.bb
官方对应：meta-arm 提供通用 optee-examples_4.4.0.bb；其 optee.inc 默认
COMPATIBLE_MACHINE="invalid"，只允许 genericarm64/qemu。NXP meta-imx
没有自己的 optee-examples recipe，也不在 packagegroup-fsl-optee-imx
中安装它。MYIR 只是在 dynamic layer 新增 4.8.0 文件名版本并添加
COMPATIBLE_MACHINE，SRCREV 仍与 meta-arm 4.4.0 相同。

版本说明：
    - meta-arm optee-examples_4.4.0.bb 和 MYIR optee-examples_4.8.0.bb
      使用同一个 SRCREV 378dc0db2d5dd279f58a3b6cb3f78ffd6b165035；
    - MYIR 写成 4.8.0 只是让 recipe 版本号对齐 NXP OP-TEE 4.8.0.imx 套件，
      不是拉取了新的 optee_examples 提交；
    - learn 保留真实对应的 4.4.0 版本名和 # v4.4.0 注释。

新文件：
    meta-learn/recipes-security/optee/optee-examples-learn_4.4.0.bb

操作步骤 1：复制官方模板并改名（在 ~/project/learn 执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-security/optee
    cp -p sources/meta-arm/meta-arm/recipes-security/optee/optee-examples_4.4.0.bb \
       sources/meta-imx/meta-learn/recipes-security/optee/optee-examples-learn_4.4.0.bb
    chmod 0644 sources/meta-imx/meta-learn/recipes-security/optee/optee-examples-learn_4.4.0.bb

操作步骤 2：修改复制后的文件内容：

    行号  操作  内容
    ----  ----  ---------------------------------------------------------------
    2 后  添加  COMPATIBLE_MACHINE = "(mx93-nxp-bsp)"
    3     保留  # v4.4.0（SRCREV 与 meta-arm 4.4.0 相同）
    4     不变  SRCREV = "378dc0db2d5dd279f58a3b6cb3f78ffd6b165035"

最小 unified diff：

    --- sources/meta-arm/meta-arm/recipes-security/optee/optee-examples_4.4.0.bb
    +++ sources/meta-imx/meta-learn/recipes-security/optee/optee-examples-learn_4.4.0.bb
    @@ -1,4 +1,5 @@
     require recipes-security/optee/optee-examples.inc

    +COMPATIBLE_MACHINE = "(mx93-nxp-bsp)"
     # v4.4.0
     SRCREV = "378dc0db2d5dd279f58a3b6cb3f78ffd6b165035"

说明：
    - 我们的 recipe 文件名和 PN 是 optee-examples-learn，因此包名是
      optee-examples-learn，避免与 meta-arm 的 optee-examples 同名冲突；
    - require 的 optee-examples.inc 位于 meta-arm layer，因此
      meta-learn/conf/layer.conf 的 LAYERDEPENDS 必须含 meta-arm（已在 2.1 写好）；
    - 镜像/其它 recipe 引用它时必须写 optee-examples-learn，不写版本号；
    - COMPATIBLE_MACHINE=(mx93-nxp-bsp) 对新 MACHINE 仍成立：imx93-evk.inc
      提供 MACHINEOVERRIDES mx93，imx-base.inc + IMX_DEFAULT_BSP=nxp 提供
      mx93-nxp-bsp override。

操作步骤 3：交叉编译说明与流程：

    optee-examples 不需要在目标板编译，Yocto 在构建主机上直接交叉编译：
      CA（普通世界示例程序）：使用 Yocto aarch64 交叉工具链编译并链接
          optee-client，安装到 ${bindir}（/usr/bin）；
      TA（Trusted Application）：使用 optee-os-tadevkit 提供的
          STAGING_INCDIR/optee/export-user_ta 和 TA_CROSS_COMPILE 交叉编译，
          安装到 ${nonarch_base_libdir}/optee_armtz/；
      plugins：安装到 ${libdir}/tee-supplicant/plugins/。
    optee-examples.inc 已设置 DEPENDS = optee-client optee-os-tadevkit
    python3-cryptography-native；NXP dynamic layer/PREFERRED_VERSION 会把
    optee-client 和 optee-os-tadevkit 选为 4.8.0.imx，编译时实际使用 NXP
    4.8.0 的头文件和库。

    Yocto 交叉编译命令：

        cd ~/project/learn
        . setup-environment build-learn
        bitbake optee-examples-learn

    可选 SDK 交叉编译流程：

        bitbake core-image-learn -c populate_sdk

        安装生成的 SDK 后使用其中的 aarch64 交叉工具链；同时确保 SDK
        sysroot 中有 optee-client 头文件/库和 optee-os-tadevkit 的
        export-user_ta（否则仍建议直接用上面的 bitbake 命令交叉编译）。

    运行时条件：
        - U-Boot/ATF 已包含 NXP OP-TEE OS（tee.bin）；
        - 目标 rootfs 有 optee-client/tee-supplicant；
        - 系统有 /dev/tee* 设备节点；
        - 示例 CA 在 /usr/bin/，TA 在 /lib/optee_armtz/；
        - 运行前启动 tee-supplicant，再执行 /usr/bin/hello_world 等 CA。
    该 recipe 只用于 OP-TEE 示例验证，不影响普通最小系统启动。

操作步骤 4：验证：

    cd ~/project/learn
    . setup-environment build-learn
    bitbake-layers show-recipes | grep optee-examples
    bitbake -e optee-examples-learn | grep -E '^PN=|^PV=|^SRCREV=|^COMPATIBLE_MACHINE='
    bitbake optee-examples-learn

期望：show-recipes 能同时看到 meta-arm 的 optee-examples 和 meta-learn 的
optee-examples-learn；PN=optee-examples-learn、PV=4.4.0、
SRCREV=378dc0db2d5dd279f58a3b6cb3f78ffd6b165035、
COMPATIBLE_MACHINE=(mx93-nxp-bsp)；构建成功。

    本节流程：复制 meta-arm optee-examples_4.4.0.bb → 添加 COMPATIBLE_MACHINE
    → Yocto 交叉编译验证（CA/TA/plugin）→ 可选加入 OPTEE_TEST 上板验证。


#### 5.2.11 运行时联动与修正记录


以下不是独立 recipe，但和上面的 recipe 一起工作：

    1) 分区/启动槽一致性：
       board-info 的 board_part_info.conf
           ROOTFS_A_PART=2、ROOTFS_B_PART=4
       udev mount.sh 的过滤规则
           dualA 忽略 p3/p4，dualB 忽略 p1/p2
       fac-burn-learn 双分区脚本
           p1 BOOT_A、p2 ROOT_A、p3 BOOT_B、p4 ROOT_B
       三者必须保持一致；首次同步都取自 MYIR 最终版，不要单独改其中一个。

    2) SWUpdate 运行时：
       board-info 的 learn-swupdate.service 在启动时运行
       /etc/learn-swupdate.sh，生成 /etc/swupdate/conf.d/99-learn-swupdate.conf；
       /usr/lib/swupdate/swupdate.sh 会 source /etc/swupdate/conf.d/*.conf；
       /etc/swupdate.cfg、/etc/swu_public.pem、/etc/hwrevision、
       /etc/sw-versions、/etc/fw_env.config 都是固定契约路径。

    3) 运行时自定义文件名（MYIR -> learn）统一如下，改动 recipe 时必须
       同时改安装路径和脚本内部引用（auto-wifi、ppp-quectel 均不采用，
       不再安装 /usr/bin/ifup_wifi_ap、/usr/bin/ifup_wifi_sta、
       /etc/learn_hostapd.conf、/etc/learn_udhcpd.conf、
       /etc/ppp/peers/quectel-dial、/etc/ppp/chatscripts/quectel-chat-*）：
           /usr/bin/autorun.sh          保持原名
           autorun.service              保持原名
           /etc/myir-swupdate.sh        -> /etc/learn-swupdate.sh
           myir-swupdate.service        -> learn-swupdate.service
           /etc/swupdate/conf.d/99-myir-swupdate.conf -> 99-learn-swupdate.conf
           /etc/board_part_info.conf    保持原名
           /etc/myir_test/              -> /etc/learn_test/
           myir_audio_play              -> learn_audio_play
           myir_camera_capture/preview  -> learn_camera_capture/preview
           /usr/share/myir/Music/       -> /usr/share/learn/Music/
           myir_lvgl                    -> learn_lvgl
           /usr/share/myir/lv_demos     -> /usr/share/learn/lv_demos
           uart_test / watchdog_test    保持原名
           /root/burn_emmc.sh           -> /root/fac-burn-learn.sh
           fac-burn-emmc.service        -> fac-burn-learn.service
       固定契约路径（不改名，只改内容）：
           /etc/hwrevision、/etc/sw-versions、/etc/swupdate.cfg、
           /etc/swu_public.pem、/etc/fw_env.config、/etc/udhcpc.d/50default、
           /etc/systemd/system.conf.d/、/etc/systemd/timesyncd.conf.d/、
           /etc/udev/rules.d/、/etc/swupdate/conf.d/、os_cntr_signed*.bin、
           /root/mfgimage/（fac-burn-learn 内部配套路径）、flash.bin/flash_os.bin。

    4) 已在 learn 版本中做的明确修正（相对 MYIR，均不修改官方文件）：
       - board-info：learn-swupdate.sh 改 #!/bin/bash 并加 RDEPENDS bash；
         learn-swupdate.service 改 Type=oneshot、Before=swupdate.service；
         recipe 去掉重复 S 赋值；
       - cst-signing-tools（仅未跳过 6.5 时）：S = ${UNPACKDIR}/crts-key，
         部署时从 ${UNPACKDIR}/*.txt 读取；部署目录 cst-signing-learn；
       - u-boot-imx-tools：新增 append 与 u-boot-imx 同源；
       - swupdate：用 learn-swupdate.cfg/learn-swu_public.pem 新文件名 +
         do_install:append 覆盖固定路径；
       - busybox：删除 MYIR udhcpc metric 改动，保留官方 50default；
         路由优先级由 systemd-networkd 的 RouteMetric 管理；
       - imx-boot（仅未跳过 6.6 时）：do_compile:append 后置签名，用
         KERNEL_DEVICETREE_BASENAME 推 suffix，cst 缺失 bbfatal。
    5) 留作后续单独提交的问题（不影响首次同步构建）：
       - autorun-script LICENSE 声明与许可文件统一；
       - board-info/tools-learn 以及（未跳过 6.5 时）
         cst-signing-tools 的 licenses/GPL-2 文本内容合规整理；
       - learn-swupdate.sh 中 URL/版本号参数化；
       - fac-burn-learn 脚本 faild 拼写、双分区 check_rootfs 比较完善；
       - tools-learn 大音频裁剪；
       - 各私有脚本中的 bashism/可移植性整理。

    本节流程：每个私有 recipe 先看作用/依赖/删减影响，再按来源、改名、创建命令实现；可按 5.1 总表裁剪。


### 5.3 如何删减私有 recipe


原则：
    1) 首次同步建议先全部保留，确认所有 recipe 能构建、镜像能启动后，
       再按功能裁剪；
    2) 一次只删一个 recipe 或一个功能组，删完立刻验证，方便定位；
    3) 删减时同时检查四处：recipe 文件、镜像 IMAGE_INSTALL、运行时
       服务/配置、被一起拉进来的依赖包。

auto-wifi 已不采用，以下以删除历史残留的 auto-wifi 为例
（其他 recipe 按 5.1 总表替换路径和名字）：

##### 5.3.1 查找所有引用，确认会影响哪些文件

        cd ~/project/learn
        grep -RIn 'auto-wifi\|ifup_wifi_ap\|ifup_wifi_sta\|learn_hostapd' \
            sources/meta-imx/meta-learn

##### 5.3.2 从镜像 recipe 去掉包名

        编辑 core-image-learn.bb（以及 core-image-burn-learn.bb 如果有）：
        从 IMAGE_INSTALL 中删除 auto-wifi；如果同时不需要 Wi-Fi
        工具，也删除 hostapd 等辅助包。

##### 5.3.3 清理配套变量/依赖

        - ppp-quectel 已删除；如后续重新增加，删时同时去掉 ppp；
        - 删 optee-examples-learn 时清空或调整 core-image-learn 的 OPTEE_TEST；
        - 删 swupdate 配置/board-info 时同时清空 SWUPDATE 变量、
          删除 swupdate append，并确认不再需要 /etc/hwrevision、
          /etc/sw-versions、/etc/board_part_info.conf；
        - 删 uboot-env 时确认不再使用 fw_printenv/fw_setenv 和
          SWUpdate bootenv，并同步裁剪 libubootenv 等包；
        - 删 cst-signing-tools 时确认 UBOOT_SIGN_ENABLE=0、
          machine conf 的 secure-boot 仍注释，且 imx-boot 不再依赖 cst。

##### 5.3.4 删除 recipe/files（确认没有其他 recipe require 它）

        cd ~/project/learn/sources/meta-imx
        git rm -r meta-learn/recipes-connectivity/auto-wifi
        # 其他 recipe 换成 5.1 总表对应的 recipes-* 路径；
        # 如果该 recipe 有配套的 service/config 在别处，也一并删除

##### 5.3.5 验证

        cd ~/project/learn
        . setup-environment build-learn
        bitbake -e core-image-learn | grep '^IMAGE_INSTALL='
        bitbake -n core-image-learn
        bitbake core-image-learn
        # 如果用了烧录镜像，再执行：
        bitbake -n core-image-burn-learn

    期望：
        IMAGE_INSTALL 不再包含被删包名；
        bitbake -n / bitbake 通过；
        rootfs 中不再出现对应脚本、服务或配置；
        没有遗留的 RDEPENDS/SRC_URI 引用。

##### 5.3.6 提交并记录

        一次删减一个功能，单独 commit（例如
        "learn: drop auto-wifi and related image packages"），
        不要和首次同步提交混在一起；以后如需要再加回，按本小节步骤
        反向恢复 recipe 和 IMAGE_INSTALL 即可。

注意：
    - 不要只从 IMAGE_INSTALL 删包却保留 recipe 里的 systemd 服务/依赖，
      也不要把仍被 SWUpdate 依赖的固定契约文件删掉；
    - 学习阶段默认 secure-boot 关闭，不需要为了删 cst 去改 fuse/OTP；
      本学习文档不包含任何 fuse/OTP 操作。

    本节流程：查引用 → 删 IMAGE_INSTALL → 清关联包/变量 → 删除 recipe/files → bitbake -e/bitbake -n/构建验证 → 单独提交。


### 5.4 私有 recipe 不复制原则


每个 *-learn recipe 只包含：
    - 必要 recipe 文件（约 20~60 行）；
    - 必要脚本/配置/数据文件；
    - license 文件。

不复制：
    - 官方已有的 core-image、systemd、udev、psplash、busybox、imx-boot
      等 recipe 全文；
    - MYIR 的 recipes-myir 目录壳；按功能拆分到 meta-learn 的 recipes-* 下；
    - 中间废弃脚本/旧文件（例如 3 分区双烧录旧版、首版 cst git recipe、
      旧的 README/注释文件等）。

    本节约定：只保留必要 recipe、脚本、配置和 license；不复制 MYIR recipes-myir 目录壳和废弃文件。


## 六、新镜像与 factory burn 配方


### 6.1 core-image-learn.bb（主镜像）


#### 6.1.1 官方怎么做


官方模板：
    learn/sources/meta-imx/meta-imx-sdk/recipes-fsl/images/imx-image-core.bb
官方该文件关键内容：
    inherit core-image

    IMAGE_FEATURES += " \
        tools-profile tools-sdk package-management splash nfs-client \
        tools-debug ssh-server-openssh hwcodecs allow-empty-password \
        allow-root-login empty-root-password post-install-logging \
        ${@bb.utils.contains('DISTRO_FEATURES', 'wayland', 'weston','', d)} \
    "
    SDKIMAGE_FEATURES:append = " staticdev-pkgs"

    IMAGE_INSTALL += " \
        ${@bb.utils.contains('DISTRO_FEATURES', 'x11 wayland', 'weston-xwayland xterm', '', d)} \
        ${@bb.utils.contains('MACHINE_FEATURES', 'crrm', 'imx-secure-enclave-crrm', '', d)} \
        imx-test firmwared packagegroup-imx-core-tools \
        packagegroup-imx-security curl ${CLINFO} ${DOCKER} \
    "

    CLINFO              ?= ""
    CLINFO:imxgpu        = "clinfo"
    CLINFO:mx8mm-nxp-bsp = ""
    CLINFO:mx7-nxp-bsp   = ""

    DOCKER            ?= ""
    DOCKER:mx8-nxp-bsp = "docker"
    DOCKER:mx9-nxp-bsp = "docker"

    export IMAGE_BASENAME = "imx-image-core"

#### 6.1.2 MYIR 怎么做


MYIR 的 myir-image-emmc.bb 在：
    ~/project/imx/sources/meta-myir/meta-myir-sdk/recipes-fsl/images/myir-image-emmc.bb
它是官方 imx-image-core.bb 的复制+修改（diff 对照见 A 文档 8.2）：
    - IMAGE_FEATURES：删掉一行 package-management，增加 tools-testapps；
    - IMAGE_INSTALL：删掉 imx-test 和 ${DOCKER}，增加大量 MYIR 需要的包；
    - 保留 CLINFO/DOCKER 变量定义（但 IMAGE_INSTALL 不再引用 ${DOCKER}）；
    - 新增 SWUPDATE/OPTEE_TEST 变量：
          SWUPDATE ?= ""
          SWUPDATE:mx9-nxp-bsp = "lua swupdate swupdate-www swupdate-progress swupdate-client swupdate-tools-ipc systemd-swusys json-c"
          OPTEE_TEST ?= ""
          OPTEE_TEST:mx9-nxp-bsp = "lvm2 optee-test python3-cryptography optee-examples openssl"
    - IMAGE_BASENAME 改为 myir-image-emmc。

关于 package-management 的真实结果与 learn 的处理：
    MYIR recipe 虽然删掉了 package-management 这一行，但 MYIR 的
    myir-setup-release.sh 往 local.conf 追加了
        EXTRA_IMAGE_FEATURES += "package-management"
    bitbake.conf 里有
        EXTRA_IMAGE_FEATURES ??= ""
        IMAGE_FEATURES += "${EXTRA_IMAGE_FEATURES}"
    所以 MYIR 的最终镜像（主镜像和烧录镜像）都带 package-management。

    learn 不采用全局追加：imx-setup-release-learn.sh（2.4）只保留
        PACKAGE_CLASSES = "package_deb"
    不再写 EXTRA_IMAGE_FEATURES += "package-management"。
    core-image-learn.bb 通过 require imx-image-core.bb 已继承官方的
        IMAGE_FEATURES += "... package-management ..."
    所以主镜像仍然安装 dpkg/apt（package_deb 下 ROOTFS_PKGMANAGE="dpkg apt"），
    且不依赖 local.conf 的全局开关。
    core-image-burn-learn.bb 直接 inherit core-image，不写 package-management，
    因此烧录镜像默认不带 dpkg/apt，比 MYIR 最终烧录镜像精简；需要时再在
    烧录 recipe 单独加：
        IMAGE_FEATURES += "package-management"

    注意两者独立：
        PACKAGE_CLASSES = "package_deb"
            决定构建输出的包格式和 rootfs 组装后端（.deb / dpkg），
            即使目标镜像不带包管理工具也需要它；
        package-management
            image feature，决定目标 rootfs 是否安装包管理工具
            （package_deb 下为 dpkg、apt）并保留包管理数据库。
    因此 local.conf 保留 PACKAGE_CLASSES = "package_deb"，只删除全局的
    EXTRA_IMAGE_FEATURES += "package-management"。

#### 6.1.3 meta-learn 怎么做


新增文件：
    learn/sources/meta-imx/meta-learn/recipes-fsl/images/core-image-learn.bb

创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-fsl/images
    cat > sources/meta-imx/meta-learn/recipes-fsl/images/core-image-learn.bb <<'LEARN_EOF'
    require recipes-fsl/images/imx-image-core.bb

    # 可选：官方板级测试工具组（MYIR 主镜像启用；会拉入 ltp、gst-examples、
    # pipewire、tslib、libgpiod-tools 等较多包）。最小系统先不启用，
    # 需要运行 MYIR 同款测试工具时再取消注释。
    # IMAGE_FEATURES += " tools-testapps"

    # 官方 recipe 用 ${DOCKER} 安装 docker；MYIR 主镜像没有 docker，
    # 这里在 mx9 上把 DOCKER 变量清空，使 ${DOCKER} 展开为空。
    DOCKER:mx9-nxp-bsp = ""
    IMAGE_INSTALL:remove = "imx-test"

    # ===== 批次 1：基础环境 / U-Boot env（当前最小系统启用） =====
    # auditd：接收内核 audit 记录，避免 kauditd_printk_skb 回退到控制台；
    # auditd.conf 的日志上限由 meta-learn 的 audit_%.bbappend 限制。
    IMAGE_INSTALL += " \
        u-boot-imx-env \
        libubootenv \
        libubootenv-bin \
        uboot-env \
        systemd-config \
        auditd \
    "

    # ===== 批次 2：网络调试（按需启用） =====
    # IMAGE_INSTALL += "tcpdump iperf3"

    # ===== 批次 3：Wi-Fi（当前启用默认模板；驱动见 4.1.5.3） =====
    # 板载 WiFi 实际为 RTL8733BU（USB 0bda:b733），已在内核启用 rtl8733bu；
    # MACHINE_FEATURES 含 wifi 时基础包已带入 wpa-supplicant、iw、
    # wireless-regdb；wifi-config-learn 安装默认模板配置（SSID=name /
    # password=password），并启用 wpa_supplicant@wlan0 与 regulatory 服务。
    IMAGE_INSTALL += "wifi-config-learn"
    # 只有明确需要 AP 模式时才额外安装 hostapd：
    # IMAGE_INSTALL += "hostapd"

    # ===== 批次 4：Quectel 4G PPP（不采用；无硬件模组，ppp-quectel 已删除） =====
    # 如后续提供并验证 Quectel 模组，再按需重新启用 ppp/ppp-quectel。

    # ===== 批次 5：音视频/显示/触摸/串口测试（有对应硬件时启用） =====
    # IMAGE_INSTALL += "v4l-utils alsa-utils serialcheck libdrm-tests sqlite3"
    # IMAGE_INSTALL += "tslib tslib-calibrate tslib-conf tslib-uinput tslib-tests"

    # ===== 批次 6：系统工具（按需启用） =====
    # IMAGE_INSTALL += "tzdata"

    # ===== 批次 7：SWUpdate / A-B OTA（需要 OTA 时启用；board-info 已创建） =====
    # IMAGE_INSTALL += "board-info ${SWUPDATE}"

    # ===== 批次 8：OP-TEE 示例（仅 OP-TEE 测试时启用；recipe 4.4.0） =====
    # IMAGE_INSTALL += "${OPTEE_TEST}"

    # ===== 批次 9：开机自启示例（可选；autorun-script 已创建） =====
    # IMAGE_INSTALL += "autorun-script"

    # ===== 批次 10：可选测试/演示 recipe =====
    # lvgl-learn、test-function-learn 已创建；tools-learn 暂不创建。
    # 需要对应功能时再按需取消注释：
    # IMAGE_INSTALL += "lvgl-learn"
    # IMAGE_INSTALL += "test-function-learn"
    # IMAGE_INSTALL += "tools-learn"   # 需先按 5.2.7 创建 recipe

    # ===== SWUpdate / A-B OTA 包列表（默认不安装） =====
    # 变量本身只定义包列表，不会把包加入镜像；
    # 需要 OTA 功能时，取消上方“批次 7”的注释：
    #     IMAGE_INSTALL += "board-info ${SWUPDATE}"
    #
    # 启用条件：
    #   1) BBLAYERS 已包含 meta-swupdate 和 meta-swupdate-imx；
    #      2.4 的 imx-setup-release-learn.sh 会按目录存在自动加入，
    #      可用 bitbake-layers show-layers 确认；
    #   2) 目标机型的 MACHINEOVERRIDES 包含 mx9-nxp-bsp（imx93 已包含）；
    #      其他机型没有该 override，SWUPDATE 保持空字符串；
    #   3) board-info 提供 /etc/swupdate.cfg、/etc/swu_public.pem、
    #      learn-swupdate.sh、learn-swupdate.service 等 OTA 运行时文件；
    #      板上 A/B 分区和 U-Boot 环境需按 5.2.4/4.9 配套设置。
    SWUPDATE ?= ""
    SWUPDATE:mx9-nxp-bsp = "lua swupdate swupdate-www swupdate-progress swupdate-client swupdate-tools-ipc systemd-swusys json-c"

    # ===== OP-TEE 示例包列表（默认不安装） =====
    # 变量本身只定义包列表，不会把包加入镜像；
    # 需要 OP-TEE 测试时，取消上方“批次 8”的注释：
    #     IMAGE_INSTALL += "${OPTEE_TEST}"
    #
    # 启用条件：
    #   1) BBLAYERS 已包含 meta-arm/meta-arm 等依赖层；
    #      meta-learn 已提供 optee-examples-learn（5.2.10，版本 4.4.0）；
    #   2) 目标机型的 MACHINEOVERRIDES 包含 mx9-nxp-bsp（imx93 已包含）；
    #      其他机型没有该 override，OPTEE_TEST 保持空字符串；
    #   3) lvm2、optee-test、python3-cryptography、optee-examples-learn、openssl
    #      仅在取消批次 8 注释后才会安装。
    OPTEE_TEST ?= ""
    OPTEE_TEST:mx9-nxp-bsp = "lvm2 optee-test python3-cryptography optee-examples-learn openssl"

    export IMAGE_BASENAME = "core-image-learn"
    LEARN_EOF

逐项说明：
    1) require recipes-fsl/images/imx-image-core.bb
       直接复用官方镜像 recipe 的 IMAGE_FEATURES、CLINFO、DOCKER、
       weston/xterm/crrm 条件安装、SDKIMAGE_FEATURES 等。meta-imx-sdk 在
       BBLAYERS 中，且其根目录在 BBPATH 中（layer.conf 写的 BBPATH），
       所以这个相对路径可以被 require 找到。
       如果报文件找不到，先检查 bitbake-layers show-layers 里是否有
       fsl-sdk-release 且路径为 learn/sources/meta-imx/meta-imx-sdk。
    2) 可选 IMAGE_FEATURES += " tools-testapps"
       MYIR 主镜像启用了 tools-testapps；它映射到 packagegroup-core-tools-testapps，
       会拉入 ltp、kexec、alsa-utils-amixer/aplay、gst-examples、pipewire、
       tslib、libgpiod-tools 等较多包。最小系统默认先注释掉，需要板级测试
       工具组时再取消注释。
       不写 `IMAGE_FEATURES:remove = "package-management"`：理由见 6.1.2，
       package-management 由 require imx-image-core.bb 继承，主镜像最终
       保留 dpkg/apt；learn setup 脚本也不再在 local.conf 全局追加该 feature。
    3) DOCKER:mx9-nxp-bsp = ""
       官方 recipe 里 DOCKER:mx9-nxp-bsp = "docker"，我们的同名但带 machine
       override 的强赋值在 require 之后执行，覆盖为空；最终 IMAGE_INSTALL
       中的 ${DOCKER} 展开为空，不含 docker，和 MYIR 主镜像一致。
    4) IMAGE_INSTALL:remove = "imx-test"
       官方 recipe 的 IMAGE_INSTALL 里有 imx-test，MYIR 去掉了它；这里用
       :remove 去掉。
    5) IMAGE_INSTALL 按功能分批，默认只启用批次 1：
       - 批次 1 基础环境/U-Boot env：u-boot-imx-env、libubootenv、
         libubootenv-bin、uboot-env、systemd-config、auditd；
         auditd 用于接收内核 audit 记录，避免 kauditd_printk_skb 回退到
         控制台；auditd.conf 日志上限由 audit_%.bbappend 限制；
       - 批次 2~9 涉及网络调试、Wi-Fi、4G、音视频/显示/触摸、时区、
         SWUpdate、OP-TEE、autorun 示例，按硬件/功能需求取消注释；
       - 批次 10 的 lvgl-learn、test-function-learn 已创建，tools-learn 暂不创建；
         三个包默认都保持注释，需要时再取消对应行（tools-learn 需先按 5.2.7 创建）；
       - wifi-config-learn、autorun-script、board-info、uboot-env、
         systemd-config、optee-examples-learn 已创建；
         auto-wifi 不再采用（5.2.1），WiFi 驱动按 4.1.5.3 处理，用户态用
         wifi-config-learn 默认模板（systemd-networkd + wpa_supplicant）；
         optee-examples-learn 见 5.2.10（4.4.0）。
    6) u-boot-imx-env / libubootenv / libubootenv-bin 是官方/MYIR 已有包名，
       不改名（u-boot-imx-env 由 u-boot-imx recipe 的 ${PN}-env 包提供）。
    7) SWUPDATE/OPTEE_TEST 变量保留与 MYIR 一致的定义，但对应 IMAGE_INSTALL
       行默认注释；变量本身只定义包列表，不会把包加入镜像。启用方式：
           OTA：取消批次 7 注释
               IMAGE_INSTALL += "board-info ${SWUPDATE}"
           OP-TEE 测试：取消批次 8 注释
               IMAGE_INSTALL += "${OPTEE_TEST}"
       启用条件：
           - SWUPDATE 需要 BBLAYERS 里有 meta-swupdate 和 meta-swupdate-imx
             （2.4 已包含；可用 bitbake-layers show-layers 确认）；
           - OP-TEE 测试依赖 meta-arm/meta-arm 等层和 optee-examples-learn
             （版本 4.4.0，见 5.2.10）；
           - 两者都只在 MACHINEOVERRIDES 含 mx9-nxp-bsp 时展开非空；
             imx93-11x11-lpddr4x-evk-learn 已包含 mx9-nxp-bsp；
           - board-info 提供 /etc/swupdate.cfg、/etc/swu_public.pem、
             learn-swupdate.sh、learn-swupdate.service 等运行时文件；
             板上 A/B 分区和 U-Boot 环境需按 5.2.4/4.9 配套设置。

#### 6.1.4 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e core-image-learn | grep -E '^IMAGE_BASENAME=|^IMAGE_FEATURES=|^IMAGE_INSTALL=|^IMAGE_FSTYPES=|^DOCKER=|^EXTRA_IMAGE_FEATURES=|^ROOTFS_PKGMANAGE='
    bitbake -n core-image-learn

期望（默认最小批次）：
    IMAGE_BASENAME="core-image-learn"
    IMAGE_FEATURES 含 splash、wayland/weston（按 distro）等及 package-management
       （由 require imx-image-core.bb 继承）；EXTRA_IMAGE_FEATURES 不含
       package-management；ROOTFS_PKGMANAGE="dpkg apt"；tools-testapps 默认
       注释不启用，需要时取消注释；
    IMAGE_INSTALL 中不含 imx-test、docker；默认包含批次 1 的包，以及官方
       imx-image-core.bb 继承的基础包；不包含尚未创建的 recipe；
    IMAGE_FSTYPES 含 ext4（由 machine conf 追加）；
    DOCKER 为空；bitbake -n 通过（还没有真正下载/编译）。

    本节流程：require 官方 imx-image-core.bb → 增加/移除包和镜像特性 → 写 core-image-learn.bb → bitbake -e/bitbake -n 验证。


### 6.2 core-image-terminal-learn.bb（控制台镜像）


#### 6.2.1 目的和模板来源


`core-image-terminal-learn` 是独立的**纯控制台终端镜像**，不继承
`imx-image-core.bb`，避免在 `fsl-imx-xwayland` 下通过 `IMAGE_FEATURES`
的 `weston` 条件以及 `weston-xwayland xterm` 条件自动带入图形环境。

模板来源（只读参考）：

    learn/sources/poky/meta/classes-recipe/core-image.bbclass
        core-image 类默认安装 packagegroup-core-boot 和
        packagegroup-base-extended，是 console-only 基础 rootfs。
    learn/sources/poky/meta/recipes-core/images/core-image-base.bb
        官方 console-only 镜像示例（仅参考思路，不复制官方 recipe）。

设计约定：

    - 使用 inherit core-image，不复制官方 imx-image-core.bb；
    - 不启用 weston、weston-init、weston-xwayland、xterm、splash，
      也不启用 tools-profile/tools-sdk/tools-debug/nfs-client；
    - 当前默认启用 package-management、ssh-server-openssh、hwcodecs、
      allow-empty-password/allow-root-login/empty-root-password、
      post-install-logging；不启用 serial-autologin-root；
    - 保持 DISTRO=fsl-imx-xwayland 不变：distro 的 x11/wayland 只是
      可用特性，不会自动把 weston/xterm 加入本镜像；
    - 与 6.1 的 core-image-learn 并存，本镜像使用独立 IMAGE_BASENAME；
    - 参考 imx-image-core.bb 的其余可选包/feature 以注释形式保留在 recipe 中，
      需要时取消注释；weston 与 weston-xwayland/xterm 保持注释；
    - ${CLINFO} 变量引用当前启用，但 i.MX93 的 CLINFO 为空不安装 clinfo；
      DOCKER 定义与引用保持注释。

#### 6.2.2 meta-learn 怎么做


新增文件：

    meta-learn/recipes-fsl/images/core-image-terminal-learn.bb

创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-fsl/images
    cat > sources/meta-imx/meta-learn/recipes-fsl/images/core-image-terminal-learn.bb <<'LEARN_EOF'
    # Copyright 2018-2021 NXP
    # Released under the MIT license (see COPYING.MIT for the terms)
    #
    # 本文件参考 NXP imx-image-core.bb 的配置项整理为 learn 纯控制台终端镜像：
    # 通过注释/取消注释选择需要的 IMAGE_FEATURES / IMAGE_INSTALL 项。

    DESCRIPTION = "Learn console-only terminal image"

    inherit core-image

    # ===== 可选：性能分析工具组（当前注释，不启用） =====
    # tools-profile -> packagegroup-core-tools-profile
    # 安装 perf、powertop、lttng-tools、babeltrace、systemtap、valgrind、
    # blktrace、systemd-analyze 等性能分析和跟踪工具。
    # IMAGE_FEATURES += " \
    #     tools-profile \
    # "

    # ===== 可选：目标机开发工具组（当前注释，不启用） =====
    # tools-sdk -> packagegroup-core-sdk、
    #              packagegroup-core-standalone-sdk-target
    # 在目标 rootfs 中安装 gcc、make、头文件、开发库等，便于板上编译。
    # IMAGE_FEATURES += " \
    #     tools-sdk \
    # "

    # ===== 包管理工具（当前启用） =====
    # package-management -> 在 package_deb 下安装 dpkg、apt 并保留包管理数据库，
    # 可在板子上使用 dpkg/apt 查询或安装软件包。
    # 如果只做最小控制台镜像，可以注释掉。
    IMAGE_FEATURES += " \
        package-management \
    "

    # ===== 可选：启动画面（当前注释，不启用） =====
    # splash -> ${SPLASH}（当前 MACHINE_FEATURES 含 screen 时为 psplash）
    # 启动时显示 framebuffer logo/启动画面；它不是 Weston 桌面，
    # 但纯控制台镜像通常可以不启用。
    # IMAGE_FEATURES += " \
    #     splash \
    # "

    # ===== 可选：NFS 客户端（当前注释，不启用） =====
    # nfs-client -> packagegroup-core-nfs-client
    # 安装 NFS 客户端工具，用于挂载 NFS 根文件系统或共享目录。
    # IMAGE_FEATURES += " \
    #     nfs-client \
    # "

    # ===== 可选：调试工具组（当前注释，不启用） =====
    # tools-debug -> packagegroup-core-tools-debug
    # 安装 gdb、gdbserver、strace、libc-mtrace 等调试工具。
    # IMAGE_FEATURES += " \
    #     tools-debug \
    # "

    # ===== SSH 远程登录服务（当前启用） =====
    # ssh-server-openssh -> packagegroup-core-ssh-openssh
    # 安装 OpenSSH server（sshd）等，允许通过网络 SSH 登录终端。
    # 只使用本地串口控制台时可注释掉。
    IMAGE_FEATURES += " \
        ssh-server-openssh \
    "

    # ===== 硬件编解码（当前启用） =====
    # hwcodecs -> ${MACHINE_HWCODECS}
    # 安装 machine 配置指定的 NXP 硬件编解码/多媒体软件包，不是图形桌面。
    IMAGE_FEATURES += " \
        hwcodecs \
    "

    # ===== 登录与调试权限（当前启用） =====
    # allow-empty-password：允许用户使用空密码；
    # allow-root-login：允许 root 用户登录；
    # empty-root-password：把 root 密码置空。
    # 这些选项方便学习和调试，生产镜像应关闭或设置密码。
    IMAGE_FEATURES += " \
        allow-empty-password \
        allow-root-login \
        empty-root-password \
    "

    # ===== rootfs postinst 日志（当前启用） =====
    # post-install-logging：记录 rootfs 安装后脚本的执行日志，
    # 便于排查服务或软件包安装问题。
    IMAGE_FEATURES += " \
        post-install-logging \
    "

    # ===== Wayland / Weston 图形会话（已注释，terminal 镜像不启用） =====
    # 当 DISTRO_FEATURES 含 wayland 时加入 weston image feature，
    # 它映射到 packagegroup-core-weston（weston、weston-init、weston-examples、
    # wayland-utils），启动后进入 Weston 图形会话，不是纯终端镜像。
    # 注意：取消注释会重新把 Weston 引入本镜像。
    # IMAGE_FEATURES += " \
    #     ${@bb.utils.contains('DISTRO_FEATURES', 'wayland', 'weston','', d)} \
    # "

    # ===== 串口控制台自动登录 root（不启用） =====
    # serial-autologin-root：当前 agetty --autologin root 与 -o '-- \u' 组合会在
    # 自动登录后的 shell 出现无法接收串口输入的问题；因此保留普通 login 提示符，
    # 配合 empty-root-password 输入 root 即可登录。
    # IMAGE_FEATURES += " \
    #     serial-autologin-root \
    # "

    # ===== 可选：SDK 静态库开发包（当前注释，不启用） =====
    # SDKIMAGE_FEATURES 仅影响 bitbake -c populate_sdk 生成的 SDK，
    # 不直接影响普通 rootfs；staticdev-pkgs 让 SDK 包含 .a 静态库开发包。
    # SDKIMAGE_FEATURES:append = " \
    #     staticdev-pkgs \
    # "

    # ===== 本项目的板级基础包（当前启用） =====
    # u-boot-imx-env：U-Boot 初始环境数据包，提供
    #   /etc/u-boot-imx-initial-env* 等文件；
    # libubootenv：libubootenv 共享库；
    # libubootenv-bin：fw_printenv / fw_setenv 命令行工具，用于读写 U-Boot 环境；
    # uboot-env：本项目 recipe，安装 /etc/fw_env.config（U-Boot env 位置/偏移）；
    # systemd-config：本项目 recipe，安装看门狗和 NTP 的 systemd drop-in 配置；
    # wifi-config-learn：本项目 WiFi 模板，安装默认 wpa_supplicant 配置
    #   （SSID=name / password=password）、systemd-networkd wlan0 单元，
    #   并启用 wpa_supplicant@wlan0 与 regulatory 服务；
    # auditd：接收内核 audit 记录，避免 kauditd_printk_skb 回退到控制台；
    #   auditd.conf 的日志上限由 meta-learn 的 audit_%.bbappend 限制。
    IMAGE_INSTALL += " \
        u-boot-imx-env \
        libubootenv \
        libubootenv-bin \
        uboot-env \
        systemd-config \
        wifi-config-learn \
        auditd \
    "

    # ===== 可选：X11/Wayland 图形和 CRRM 条件包（当前注释，不启用） =====
    # weston-xwayland：Weston 的 XWayland 支持模块（依赖 xwayland）；
    # xterm：X11 终端模拟器，需要 XWayland/显示服务才能打开窗口；
    # imx-secure-enclave-crrm：仅 MACHINE_FEATURES 含 crrm 时安装的
    #   Cyber Resilient Recovery Module 安全恢复组件。
    # 注意：取消注释 weston-xwayland/xterm 会重新引入图形相关组件。
    # IMAGE_INSTALL += " \
    #     ${@bb.utils.contains('DISTRO_FEATURES', 'x11 wayland', 'weston-xwayland xterm', '', d)} \
    #     ${@bb.utils.contains('MACHINE_FEATURES', 'crrm', 'imx-secure-enclave-crrm', '', d)} \
    # "

    # ===== 可选：imx-test（当前注释，不启用） =====
    # imx-test：NXP i.MX 硬件测试程序集合，用于外设/板级测试。
    # IMAGE_INSTALL += " \
    #     imx-test \
    # "

    # ===== 可选：固件服务和 NXP 工具/安全软件包组（当前注释，不启用） =====
    # firmwared：NXP 固件服务/守护进程包，用于系统固件加载/管理；
    # packagegroup-imx-core-tools：NXP 板级基础工具集合，包含 can-utils、
    #   ethtool、i2c-tools、iproute2、iw、libgpiod-tools、minicom、mmc-utils、
    #   mtd-utils、ntp、pipewire*、python3-*、rt-tests、udev-extraconf 等；
    # packagegroup-imx-security：NXP 安全相关软件包集合，包含 e2fsprogs-mke2fs、
    #   keyutils、lvm2、util-linux、openssl-provider-se050、plug-and-trust-ecc、
    #   itest、oem-prov-app、smw-tests 等（按 machine 条件展开）。
    # IMAGE_INSTALL += " \
    #     firmwared \
    #     packagegroup-imx-core-tools \
    #     packagegroup-imx-security \
    # "

    # ===== 可选：curl（当前注释，不启用） =====
    # curl：HTTP/HTTPS 命令行工具和库，用于网络接口调试。
    # IMAGE_INSTALL += " \
    #     curl \
    # "

    # ===== OpenCL 信息工具（当前启用，实际是否安装由 CLINFO 变量决定） =====
    # CLINFO 变量默认空字符串；仅 MACHINE_FEATURES 含 imxgpu 时设置为 clinfo，
    # 安装 OpenCL 平台/设备信息查看工具 clinfo；
    # mx8mm/mx7 显式置空；当前 imx93 解析结果为 CLINFO=""，不会安装 clinfo。
    IMAGE_INSTALL += " \
        ${CLINFO} \
    "

    CLINFO              ?= ""
    CLINFO:imxgpu        = "clinfo"
    CLINFO:mx8mm-nxp-bsp = ""
    CLINFO:mx7-nxp-bsp   = ""

    # ===== 可选：Docker 容器运行时（当前注释，不启用） =====
    # DOCKER 变量默认空；mx8/mx9 机型定义为 docker，官方 imx-image-core 在
    # mx9 上会安装 docker。terminal 镜像默认注释掉，避免引入容器运行时。
    # IMAGE_INSTALL += " \
    #     ${DOCKER} \
    # "

    # DOCKER            ?= ""
    # DOCKER:mx8-nxp-bsp = "docker"
    # DOCKER:mx9-nxp-bsp = "docker"

    # 官方 imx-image-core 的 basename（仅说明来源，不启用）
    # export IMAGE_BASENAME = "imx-image-core"

    # 本镜像部署产物：core-image-terminal-learn-${MACHINE}.rootfs.ext4
    export IMAGE_BASENAME = "core-image-terminal-learn"
    LEARN_EOF

说明：

    1) inherit core-image 默认通过 CORE_IMAGE_BASE_INSTALL 加入
       packagegroup-core-boot 和 packagegroup-base-extended；
       systemd 的串口 getty 在板子调试串口上提供终端登录；
    2) 当前默认启用 package-management、ssh-server-openssh、hwcodecs、
       allow-empty-password/allow-root-login/empty-root-password、
       post-install-logging；不启用 serial-autologin-root；
       串口使用普通 login 提示符，配合 empty-root-password 输入 root 登录；
       serial-autologin-root 的 agetty 自动登录路径会导致登录后的 shell
       无法接收输入，因此保持注释；
    3) weston、weston-xwayland、xterm、splash、tools-profile、tools-sdk、
       tools-debug、nfs-client、SDKIMAGE_FEATURES 均保持注释；
       特别地，weston 条件表达式已注释，避免重新引入 Weston；
    4) 可选 tools-profile/tools-sdk/tools-debug/splash/nfs-client/
       weston-xwayland/xterm/imx-test/firmwared/packagegroup-imx-core-tools/
       packagegroup-imx-security/curl/DOCKER/staticdev-pkgs 均以注释保留；
       CLINFO 变量引用当前启用，但当前 i.MX93 上 CLINFO="" 不安装 clinfo；
    5) 本镜像不修改 6.1 的 core-image-learn；两个镜像可分别构建；
    6) 如后续 fac-burn-learn 需要以本镜像作为烧录源，可在其 recipe 中设置
       ROOTFS_IMAGE = "core-image-terminal-learn"（默认仍是 core-image-learn）；
    7) 该 recipe 不需要修改任何官方 imx-image-core.bb，也不引入 MYIR 私有脚本；
    8) WiFi：板载 RTL8733BU 驱动见 4.1.5.3；wifi-config-learn 提供默认
       wpa_supplicant 模板（SSID=name / password=password）、
       25-wlan0.network 和 regulatory 服务，并启用
       wpa_supplicant@wlan0；不加入 MYIR auto-wifi；需要 AP 模式时再
       单独启用 hostapd。

#### 6.2.3 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e core-image-terminal-learn | grep -E '^IMAGE_BASENAME=|^IMAGE_FEATURES=|^IMAGE_INSTALL='
    bitbake -n core-image-terminal-learn
    bitbake core-image-terminal-learn
    ls -l tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/ | grep core-image-terminal-learn

期望（按当前 recipe 默认开关）：

    IMAGE_BASENAME="core-image-terminal-learn"；
    IMAGE_FEATURES 包含 package-management、ssh-server-openssh、hwcodecs、
    allow-empty-password、allow-root-login、empty-root-password、
    post-install-logging；
    IMAGE_FEATURES 不含 serial-autologin-root、weston、x11、x11-base、
    x11-sato、splash；
    IMAGE_INSTALL 不含 weston、weston-init、weston-xwayland、xterm、imx-test、
    firmwared、packagegroup-imx-core-tools、packagegroup-imx-security、curl；
    IMAGE_INSTALL 包含 u-boot-imx-env、libubootenv、libubootenv-bin、
    uboot-env、systemd-config、wifi-config-learn、auditd、${CLINFO}
    及 packagegroup-core-boot；
    构建成功后部署目录出现 core-image-terminal-learn-${MACHINE}.rootfs.ext4；
    上板启动后串口显示普通 login 提示符，输入 root 后进入 shell；
    不会启动 weston。

    本节流程：基于 core-image class 新建纯控制台镜像 → 按需选择 package-management/ssh → bitbake -e 验证无 weston/xterm/serial-autologin-root → 构建并上板验证普通串口登录。



#### 6.2.4 串口自动登录后终端无响应的修复（移除 serial-autologin-root）

现象：启用 `serial-autologin-root` 后，串口能看到：

    imx93-11x11-lpddr4x-evk-learn login: root (automatic login)
    root@imx93-11x11-lpddr4x-evk-learn:~#

但随后串口输入无响应，无法执行命令；即使等待到系统完全启动后仍然如此。
去掉自动登录后，普通 `login:` 提示符输入 root 即可正常进入 shell 并执行命令。

定位过程（已在板上验证）：

    1) 在 U-Boot 按任意键可进入 u-boot=>，能执行 ls 等命令：
       证明 USB-UART、板子 UART RX/TX 和串口线正常；
    2) 在 U-Boot 临时使用 init=/bin/sh 启动，进入 sh-5.2# 后执行
       echo hello 正常：
       证明 Linux 内核串口驱动、ttyLP0、RX/TX 正常；
    3) 临时去掉 serial-autologin-root 后，普通 login 提示符输入 root
       进入 shell，echo hello / id 均正常：
       证明 systemd、agetty、login/PAM、bash 本身均正常；
    4) 因此问题集中在 serial-autologin-root 生成的自动登录命令：
       agetty --autologin root -o '-- \u' ...
       其中 -o '-- \u' 会覆盖 agetty 为 --autologin 默认生成的 -f root 参数，
       导致该自动登录路径不可靠，登录后的 shell 无法正常接收串口输入。

修复方式：在 core-image-terminal-learn.bb 中不再启用
serial-autologin-root，保留普通 login 提示符；继续保留
allow-empty-password / allow-root-login / empty-root-password，
上电后在 login 提示符输入 root 即可登录（root 为空口令）。

修改内容：

    IMAGE_FEATURES 中删除/注释：
        # IMAGE_FEATURES += " \
        #     serial-autologin-root \
        # "

    对应 rootfs 中 /usr/lib/systemd/system/serial-getty@.service 的
    ExecStart 不会再出现 --autologin root，而是恢复为：
        ExecStart=-/sbin/agetty -o '-- \\u' --noreset --noclear --keep-baud 115200,57600,38400,9600 - ${TERM}

验证命令：

    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e core-image-terminal-learn | grep '^IMAGE_FEATURES='
    bitbake core-image-terminal-learn
    ROOTFS=$(find tmp/work -type d -path '*/core-image-terminal-learn/*/rootfs' | head -1)
    grep '^ExecStart=' "$ROOTFS/usr/lib/systemd/system/serial-getty@.service"

期望：

    IMAGE_FEATURES 不含 serial-autologin-root；
    serial-getty@.service 的 ExecStart 不含 --autologin root；
    上板启动后出现普通 login 提示符，输入 root 后可正常输入命令。

#### 6.2.5 内核 audit 日志回退到串口的处理（启用 auditd）

现象：串口日志中周期性出现：

    kauditd_printk_skb: 5 callbacks suppressed

说明：内核启用了 CONFIG_AUDIT=y，但用户态没有运行 auditd，部分 audit
记录由 kauditd_printk_skb() 回退到 printk；默认 printk_ratelimit 为
5 秒最多 10 条，超过后在下个周期打印被抑制数量。该提示不是错误。
loglevel=5 只隐藏了级别为 notice(5) 的具体 audit 内容，级别为
warning(4) 的 callbacks suppressed 限流提示仍会显示，不是 loglevel
造成的。

处理方式：在 core-image-learn 和 core-image-terminal-learn 的
IMAGE_INSTALL 中加入 auditd 包，让内核 audit 记录通过 netlink 交给
用户态 auditd，不再回退到控制台；不安装 audit-python 和
audispd-plugins，避免不必要体积。新增 audit_%.bbappend 限制日志上限，
避免 auditd 日志在 tmpfs /var/log 中占用过多内存：

    meta-learn/recipes-security/audit/audit_%.bbappend

    do_install:append() {
        sed -i -e 's/^max_log_file[[:space:]]*=.*/max_log_file = 4/' \
               -e 's/^num_logs[[:space:]]*=.*/num_logs = 3/' \
               ${D}${sysconfdir}/audit/auditd.conf
    }

镜像增加体积估算（按 audit_4.0.3 配方和同版本 auditd 包体估算，实际需
编译确认）：

    rootfs 未压缩增加：约 1～2 MiB
    wic.zst / rootfs.tar.zst 增加：约 0.5～1 MiB

验证命令：

    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e core-image-terminal-learn | grep '^IMAGE_INSTALL='
    bitbake auditd core-image-terminal-learn
    ROOTFS=$(find tmp/work -type d -path '*/core-image-terminal-learn/*/rootfs' | head -1)
    ls -l "$ROOTFS/usr/sbin/auditd" "$ROOTFS/etc/audit/auditd.conf"
    grep -E '^(max_log_file|num_logs)' "$ROOTFS/etc/audit/auditd.conf"
    ls -l "$ROOTFS/etc/systemd/system/multi-user.target.wants/auditd.service" 2>/dev/null || true

上板检查：

    systemctl status auditd audit-rules
    cat /etc/audit/auditd.conf | grep -E 'max_log_file|num_logs'
    ls -l /var/log/audit/audit.log

预期：auditd 正常运行，max_log_file=4、num_logs=3；运行期 audit 记录由
auditd 接收，串口不再持续出现 kauditd_printk_skb 限流提示。启动极早期
auditd 尚未连接 netlink 前可能残留少量早期记录，需上板实测。

### 6.3 core-image-burn-learn.bb（烧录镜像）


#### 6.3.1 模板来源和 MYIR 做法


官方模板：
    poky 的 core-image class（inherit core-image）
MYIR 参照：
    ~/project/imx/sources/meta-myir/meta-myir-sdk/recipes-fsl/images/myir-image-burn.bb
MYIR 该文件是从 imx-image-core.bb 复制后大幅裁剪：
    - IMAGE_FEATURES 去掉 package-management，加 tools-testapps；
    - IMAGE_INSTALL 只保留烧录需要的工具和包：
      tcpdump、u-boot-imx-env、libubootenv、libubootenv-bin、uboot-env、
      iperf3、myir-fac-burn、mmc-utils、board-info；
    - IMAGE_INSTALL:remove = "udev-extraconf"（禁止自动挂载 eMMC）；
    - IMAGE_BASENAME = "myir-image-burn"。

#### 6.3.2 meta-learn 怎么做


新增文件：
    learn/sources/meta-imx/meta-learn/recipes-fsl/images/core-image-burn-learn.bb

创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-fsl/images
    cat > sources/meta-imx/meta-learn/recipes-fsl/images/core-image-burn-learn.bb <<'LEARN_EOF'
    DESCRIPTION = "Learn factory burn core image"
    LICENSE = "MIT"

    inherit core-image

    IMAGE_FEATURES += " \
        tools-profile \
        tools-sdk \
        splash \
        nfs-client \
        tools-debug \
        ssh-server-openssh \
        tools-testapps \
        hwcodecs \
        allow-empty-password \
        allow-root-login \
        empty-root-password \
        post-install-logging \
    "

    SDKIMAGE_FEATURES:append = " \
        staticdev-pkgs \
    "

    IMAGE_INSTALL += " \
        tcpdump \
        u-boot-imx-env \
        libubootenv \
        libubootenv-bin \
        uboot-env \
        iperf3 \
        fac-burn-learn \
        mmc-utils \
        board-info \
    "

    # 烧录镜像启动后不能自动挂载 eMMC 分区，避免干扰烧录脚本
    IMAGE_INSTALL:remove = "udev-extraconf"

    export IMAGE_BASENAME = "core-image-burn-learn"
    LEARN_EOF

说明：
    1) 直接 inherit core-image，不 require core-image-learn，也不 require
       imx-image-core，因为它是独立裁剪镜像；
    2) 包名改用 learn 版本：uboot-env、fac-burn-learn、board-info；
    3) fac-burn-learn 的默认 ROOTFS_IMAGE="core-image-learn"，其
       do_install[depends] 会触发 core-image-learn:do_image_complete，
       并把 core-image-learn-${MACHINE}.rootfs.ext4 打包进烧录镜像；
    4) IMAGE_FSTYPES 来自 machine conf 追加的 ext4，保证本镜像和
       主镜像都部署 .rootfs.ext4；
    5) learn setup 脚本不再向 local.conf 全局追加 package-management；
       本镜像直接 inherit core-image 且未写 package-management，因此烧录镜像
       默认不带 dpkg/apt（比 MYIR 最终烧录镜像精简）。local.conf 仍保留
       PACKAGE_CLASSES = "package_deb"，它只决定包格式和 rootfs 组装后端，
       与目标镜像是否安装 dpkg/apt 无关；如烧录镜像确需包管理工具，再在本
       recipe 加 IMAGE_FEATURES += "package-management"；
    6) board-info 安装 /etc/hwrevision、/etc/sw-versions、
       learn 分区配置和 learn-swupdate.service，烧录镜像里也有。

#### 6.3.3 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e core-image-burn-learn | grep -E '^IMAGE_BASENAME=|^IMAGE_INSTALL=|^IMAGE_FEATURES='
    bitbake core-image-burn-learn
    ls -l tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/ | grep core-image

期望：
    IMAGE_BASENAME="core-image-burn-learn"；
    IMAGE_FEATURES 不含 package-management（目标 rootfs 不带 dpkg/apt）；
    IMAGE_INSTALL 含清单中的包、不含 udev-extraconf；
    部署目录出现 core-image-learn-${MACHINE}.rootfs.ext4 和
    core-image-burn-learn-${MACHINE}.rootfs.ext4。

    本节流程：独立 inherit core-image → 只保留烧录所需包 → 移除 udev-extraconf → 验证 IMAGE_INSTALL 和构建。


### 6.4 fac-burn-learn.bb 与烧录脚本/服务


#### 6.4.1 官方模板和 MYIR 做法


没有官方对应 recipe；参考：
    ~/project/imx/sources/meta-myir/meta-myir-bsp/recipes-myir/myir-fac-burn/
        myir-fac-burn.bb
        myir-fac-burn/fac-burn-emmc.service
        myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11.sh
        myir-fac-burn/home/root/burn_emmc_myd-lmx9x-11x11_dual.sh
        myir-fac-burn/licenses/GPL-2
MYIR recipe 关键点：
    - inherit systemd；DUAL_ROOTFS ?= ""；BURN_SCRIPT =
      "burn_emmc_${MACHINE}${DUAL_ROOTFS}.sh"；ROOTFS_IMAGE ?= "myir-image-emmc"；
    - do_install[depends] 依赖 ROOTFS_IMAGE:do_image_complete 和
      virtual/kernel:do_deploy；
    - 安装 fac-burn-emmc.service；
    - 把 ${BURN_SCRIPT} 安装成 ${ROOT_HOME}/burn_emmc.sh；
    - imx-boot 装到 ${ROOT_HOME}/mfgimage/；
    - 遍历 IMAGE_BOOT_FILES 装到 ${ROOT_HOME}/mfgimage/kernel_dtb/；
    - 把 ${ROOTFS_IMAGE}-${MACHINE}.rootfs.ext4 装成
      ${ROOT_HOME}/mfgimage/rootfs-full.ext4；
    - RDEPENDS 含 bash e2fsprogs-resize2fs util-linux；
    - 服务 ExecStart=/root/burn_emmc.sh，After=psplash-quit.service。

注意 ROOT_HOME：在 systemd 发行版（fsl-imx-xwayland 是 systemd）里
poky/meta/conf/distro/include/init-manager-systemd.inc 把 ROOT_HOME 设为
"/root"，所以 ${ROOT_HOME}/... 实际落在 /root/，与脚本里的 /root/... 一致。

MYIR 文档依据（为什么这样烧录，只读参考）：

    ~/project/doc/myir/MYD-LMX9X量产指导文件.pdf
        - TF 卡容量不少于 8GB；
        - 将 myir-image-burn-myd-lmx9x.wic.zst 用 zstd -d 解压后，用
          Win32DiskImager 写入 TF 卡；
        - 插到开发板 TF 卡槽 J6，SW2[3:0] 设为 TF Card 启动（ARM 侧 0000，
          M 核侧 1001），上电后自动烧录 eMMC；
        - 可接 A55 Debug 串口 J14 查看烧录状态；完成后下电，SW2[3:0]
          改为 eMMC 启动（ARM 侧 0001，M 核侧 1011）再上电；
        - 这是批量生产方式：烧录镜像本身必须是一个能从 TF 启动的完整
          系统，里面包含烧录脚本、imx-boot、kernel/dtb 和 rootfs 镜像，
          而不是把 .wic 直接写到板载 eMMC。
    ~/project/doc/myir/MYD-LMX9X_Linux软件开发指南.pdf
        - 文档用 bitbake myir-image-burn 生成
          myir-image-burn-myd-lmx9x.wic.zst；learn 中对应
          core-image-burn-learn（见 6.3）；
        - 文档给出的单独更新 imx-boot 命令：
              eMMC：
                  echo 0 > /sys/block/mmcblk0boot0/force_ro
                  dd if=imx-boot of=/dev/mmcblk0boot0
              SD/TF：
                  dd if=imx-boot of=/dev/mmcblk1 bs=1k seek=32
          说明 imx-boot 在 eMMC 上写 boot0 分区、在 SD/TF 上写到启动
          偏移；factory 烧录脚本也是把 /root/mfgimage/imx-boot 写到对应
          eMMC boot 区域/分区，思路一致。
    ~/project/doc/nxp/LF6.12.49_2.2.0-docs/UG10163_i.MX_Linux_User's_Guide.pdf
        - 提供 NXP 通用烧录参考：UUU >= 1.5.220、
          uuu -b emmc_all <bootloader> <rootfs.wic>，以及 SD .wic 写卡；
        - 它面向 NXP 参考板/串行下载流程，不能把其中的拨码开关设置直接
          用到 MYIR 底板；MYIR 底板使用上面的 SW2[3:0] 表。
    ~/project/doc/nxp/MCIMX93EVKUM.pdf
        - NXP MCIMX93-EVK 的 SW1301 启动模式表（eMMC/SD/串行下载）与
          MYIR 底板 SW2[3:0] 编号和取值不同，学习/烧录时不要混用。

MYIR 的两份文档说明的是烧录操作流程，没有公开 burn_emmc_*.sh 的内部
实现；脚本实现来自 meta-myir 的参考文件，所以 6.4.2 原样复制脚本，只
改 MYD_NAME 做命名迁移。

#### 6.4.2 meta-learn 怎么做


文件布局：
    meta-learn/recipes-bsp/fac-burn/fac-burn-learn.bb
    meta-learn/recipes-bsp/fac-burn/files/fac-burn-learn.service
    meta-learn/recipes-bsp/fac-burn/files/home/root/
        burn_emmc_imx93-11x11-lpddr4x-evk-learn.sh
        burn_emmc_imx93-11x11-lpddr4x-evk-learn_dual.sh
    meta-learn/recipes-bsp/fac-burn/files/licenses/GPL-2

recipe 创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/fac-burn
    cat > sources/meta-imx/meta-learn/recipes-bsp/fac-burn/fac-burn-learn.bb <<'LEARN_EOF'
    SUMMARY = "Learn factory eMMC burn package"
    DESCRIPTION = "Boot from SD and burn full rootfs to eMMC automatically"

    LICENSE = "GPL-2.0-only"
    LIC_FILES_CHKSUM = "file://licenses/GPL-2;md5=94d55d512a9ba36caa9b7df079bae19f"

    inherit systemd

    DUAL_ROOTFS ?= ""
    BURN_SCRIPT = "burn_emmc_${MACHINE}${DUAL_ROOTFS}.sh"
    ROOTFS_IMAGE ?= "core-image-learn"

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SRC_URI = " \
        file://home/root/${BURN_SCRIPT};subdir=${BP} \
        file://fac-burn-learn.service;subdir=${BP} \
        file://licenses/GPL-2;subdir=${BP} \
    "

    S = "${UNPACKDIR}/${BP}"

    do_install[depends] += "${ROOTFS_IMAGE}:do_image_complete"
    do_install[depends] += "virtual/kernel:do_deploy"
    do_install[depends] += "imx-boot:do_deploy"

    do_install() {
        install -d ${D}${systemd_system_unitdir}
        install -d ${D}${ROOT_HOME}/mfgimage/kernel_dtb

        install -m 0644 ${S}/fac-burn-learn.service \
            ${D}${systemd_system_unitdir}/

        install -m 0755 ${S}/home/root/${BURN_SCRIPT} \
            ${D}${ROOT_HOME}/fac-burn-learn.sh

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

    SYSTEMD_PACKAGES = "${PN}"
    SYSTEMD_SERVICE:${PN} = "fac-burn-learn.service"
    SYSTEMD_AUTO_ENABLE = "enable"

    # 脚本实际用到的命令：
    # util-linux 提供 sfdisk/partx/mount；dosfstools 提供 mkfs.vfat；
    # e2fsprogs-mke2fs 提供 mkfs.ext4；e2fsprogs-resize2fs 提供 resize2fs；
    # mmc-utils 提供 mmc；bash 运行脚本
    RDEPENDS:${PN} += "bash e2fsprogs-resize2fs e2fsprogs-mke2fs util-linux dosfstools mmc-utils"

    FILES:${PN} += " \
        ${ROOT_HOME}/fac-burn-learn.sh \
        ${ROOT_HOME}/mfgimage \
        ${ROOT_HOME}/mfgimage/* \
    "

    INSANE_SKIP:${PN} += "buildpaths"
    LEARN_EOF

说明：相比 MYIR recipe，这里额外增加了
    do_install[depends] += "imx-boot:do_deploy"
保证复制 ${DEPLOY_DIR_IMAGE}/imx-boot（以及 secure-boot 开启时的
os_cntr_signed*.bin）之前，imx-boot 已经完成构建和部署；否则单独构建
core-image-burn-learn 时可能找不到 ${DEPLOY_DIR_IMAGE}/imx-boot。

fac-burn-learn.service 创建命令：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/fac-burn/files
    cat > sources/meta-imx/meta-learn/recipes-bsp/fac-burn/files/fac-burn-learn.service <<'LEARN_EOF'
    [Unit]
    Description=Learn factory eMMC burn service
    After=psplash-quit.service

    [Service]
    Type=oneshot
    ExecStart=/root/fac-burn-learn.sh

    [Install]
    WantedBy=multi-user.target
    LEARN_EOF

脚本文件操作（烧录脚本是 MYIR 私有脚本，无官方模板；从 MYIR 参考复制
两个烧录脚本和 GPL-2，按新文件名安装到 files/home/root/ 与 files/licenses/）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/fac-burn/files/home/root \
             sources/meta-imx/meta-learn/recipes-bsp/fac-burn/files/licenses
    src=../imx/sources/meta-myir/meta-myir-bsp/recipes-myir/myir-fac-burn/myir-fac-burn
    dst=sources/meta-imx/meta-learn/recipes-bsp/fac-burn/files
    cp "$src/home/root/burn_emmc_myd-lmx9x-11x11.sh" \
       "$dst/home/root/burn_emmc_imx93-11x11-lpddr4x-evk-learn.sh"
    cp "$src/home/root/burn_emmc_myd-lmx9x-11x11_dual.sh" \
       "$dst/home/root/burn_emmc_imx93-11x11-lpddr4x-evk-learn_dual.sh"
    cp "$src/licenses/GPL-2" "$dst/licenses/GPL-2"
    chmod 0755 "$dst"/home/root/burn_emmc_*.sh

脚本内容修改（相对 MYIR 原文件只改 MYD_NAME 一行；该变量当前未实际
使用，仍改掉避免混淆）：

    脚本文件                                           行号  操作   原文 -> 修改后
    -------------------------------------------------- ----- ------ ------------------------------------
    burn_emmc_imx93-11x11-lpddr4x-evk-learn.sh         9     修改   MYD_NAME="myd-lmx9x-11x11"
                                                                   -> MYD_NAME="imx93-11x11-lpddr4x-evk-learn"
    burn_emmc_imx93-11x11-lpddr4x-evk-learn_dual.sh    10    修改   MYD_NAME="myd-lmx9x-11x11"
                                                                   -> MYD_NAME="imx93-11x11-lpddr4x-evk-learn"

最小 unified diff（单分区脚本）：

    --- burn_emmc_myd-lmx9x-11x11.sh
    +++ burn_emmc_imx93-11x11-lpddr4x-evk-learn.sh
    @@ -7,5 +7,5 @@
     ROOTFS_FILE_EXT4=/root/mfgimage/rootfs-full.ext4

    -MYD_NAME="myd-lmx9x-11x11"
    +MYD_NAME="imx93-11x11-lpddr4x-evk-learn"


最小 unified diff（双分区脚本）：

    --- burn_emmc_myd-lmx9x-11x11_dual.sh
    +++ burn_emmc_imx93-11x11-lpddr4x-evk-learn_dual.sh
    @@ -8,5 +8,5 @@
     ROOTFS_FILE_EXT4=/root/mfgimage/rootfs-full.ext4

    -MYD_NAME="myd-lmx9x-11x11"
    +MYD_NAME="imx93-11x11-lpddr4x-evk-learn"

     HOSTNAME=`cat /etc/hostname`

其余说明：
    1) MYD_NAME 已改为新 MACHINE，避免混淆；
    2) 分区和公式保持 MYIR 最终 HEAD 不变：
       单分区：BOOT_ROM_SIZE=10，KERNEL_DTB_SIZE=200，p1 FAT / p2 ext4；
       双分区：4 分区 p1 BOOT_A、p2 ROOT_A、p3 BOOT_B、p4 ROOT_B，
               KERNEL_DTB_SIZE=200，RESERVED_SIZE=50，ALIGN_FIX=8；
    3) 脚本内部约定路径保持不变：
       /root/mfgimage/imx-boot、/root/mfgimage/kernel_dtb、
       /root/mfgimage/rootfs-full.ext4；这是脚本和 recipe 的配套路径，
       不属于对外契约，无需改 learn；
    4) 选择单分区还是双分区烧录由 DUAL_ROOTFS 决定：
       默认 DUAL_ROOTFS ?= "" -> 使用单分区脚本；
       需要 A/B 双烧录时，在 build-learn/conf/local.conf 增加
           DUAL_ROOTFS = "_dual"
       此时 SRC_URI 会引用 home/root/burn_emmc_${MACHINE}_dual.sh，
       recipe 会根据新 DUAL_ROOTFS 重新解析。
    5) MYIR 脚本里的拼写/检查问题（echo faild、双分区 check_rootfs 只打印
       不比较等）不在首次同步中修改，作为单独提交处理，见 5.2.11 和 7.5；
    6) fac-burn-learn.service 沿用 MYIR 的 Type=oneshot 和
       After=psplash-quit.service：烧录是一次性任务，且排在启动画面结束
       之后，避免抢显示/日志；ExecStart 改为 /root/fac-burn-learn.sh，
       与 recipe 安装路径一致；
    7) recipe 把 imx-boot、kernel_dtb、rootfs-full.ext4 放进
       /root/mfgimage/，是因为 MYIR 私有脚本里已经写死了这些路径；
       do_install[depends] 先等 ROOTFS_IMAGE、kernel、imx-boot 部署，
       再把这些产物装进烧录镜像的 rootfs，保证服务启动时文件已齐全。

#### 6.4.3 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    bitbake-layers show-recipes | grep fac-burn-learn
    bitbake -e fac-burn-learn | grep -E '^BURN_SCRIPT=|^ROOTFS_IMAGE=|^DUAL_ROOTFS='
    bitbake fac-burn-learn
    bitbake core-image-burn-learn
    ls -l tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/ | grep -E 'core-image|imx-boot'

期望：
    BURN_SCRIPT="burn_emmc_imx93-11x11-lpddr4x-evk-learn.sh"
    ROOTFS_IMAGE="core-image-learn"
    DUAL_ROOTFS=""
    fac-burn-learn 安装成功；构建 core-image-burn-learn 时自动先触发
    core-image-learn 的 rootfs 构建并找到 .rootfs.ext4；
    部署目录有 core-image-learn-...rootfs.ext4 /
    core-image-burn-learn-...rootfs.ext4 / imx-boot。

注意：
    - 烧录脚本只适合 factory 烧录镜像使用，不要把它加入正常启动的
      core-image-learn；
    - 构建 core-image-burn-learn 会自动触发 core-image-learn；
    - IMAGE_BOOT_FILES 包含 dtb/Image/M33 demo；secure-boot 开启时还包含
      os_cntr_signed*.bin，它们都会被复制进 /root/mfgimage/kernel_dtb/。

    本节流程：复制 MYIR 烧录脚本并只改 MYD_NAME → 写 fac-burn-learn recipe/service → 安装 /root/mfgimage 产物 → 构建并上板验证。


### 6.5 cst-signing-tools.bb 与签名材料（可选）


本节是**可选的安全启动签名配置**，只在需要生成 AHAB 签名镜像、或执行 6.6
安全启动回归测试时才需要（6.6 默认关闭时不会调用 CST）。

如果当前阶段先做无屏、非安全启动的最小系统，可以整体跳过本节：

    - 不创建 meta-learn/recipes-bsp/cst-signing-tools/；
    - 不复制 learn-crts-key.tar.gz、csf_*.txt、Release_Notes.txt 等材料；
    - 不需要在 sources/meta-imx/.git/info/exclude 中添加 learn-crts-key.tar.gz；
    - 不做 6.5.3 的 recipe 解析/unpack/cst --version 验证。

跳过本节不会影响 kernel、U-Boot、rootfs、网络、存储、systemd 或基础启动：
machine conf 中 secure-boot 行默认注释，UBOOT_SIGN_ENABLE=0、
KERNEL_CONTAINER_TARGETS=0 时，即使保留 6.6 的 imx-boot_1.0.bbappend，
其 cst 依赖和签名逻辑也都不会触发；若 6.6 也一并跳过，则使用官方
imx-boot 默认非签名流程，同样不需要 CST。

注意：
    - 不要跳过 6.5 却开启 secure-boot：若创建了 6.6 的 imx-boot append，
      UBOOT_SIGN_ENABLE=1 时会依赖 cst-signing-tools:do_deploy 并检查
      cst，缺少本节的 recipe/材料会导致构建失败；若 6.6 也没创建，则会
      启用 CONFIG_AHAB_BOOT 并要求 os_cntr_signed*.bin，但普通 imx-boot
      不会生成，构建或启动会失败；
    - 后续需要 signed-flash.bin、os_cntr_signed*.bin 或执行 6.6 安全启动
      回归测试时，先按本节补齐再开启 secure-boot；
    - learn-crts-key.tar.gz 内含私钥和 key_pass.txt，跳过本节也能避免把
      私钥材料带入工作区或误提交到仓库。


#### 6.5.1 官方和 MYIR 怎么做


官方 meta-imx/meta-freescale 中没有对应 recipe（CST 是 NXP 单独发布的
签名工具）。MYIR 在 meta-myir-bsp/recipes-myir/cst-signing-tools 新增：
    cst-signing-tools.bb
    files/crts-key.tar.gz（含 keys/、crts/、linux64/ 与 key_pass.txt）
    files/csf_boot_image.txt、csf_uboot_atf.txt、csf_linux_img.txt、
          csf_linux_hdmi_img.txt、csf_linux_lvds_img.txt、csf_linux_rgb_img.txt
    files/Release_Notes.txt、Software_Content_Register_CST.txt
    files/licenses/GPL-2
recipe 关键点：
    SRC_URI 引入上述文件；S = "${WORKDIR}/crts-key"；
    do_compile/do_install 设 noexec；
    do_deploy 把 ${S}/keys、crts、linux64 和 ${THISDIR}/files/*.txt
    部署到 ${DEPLOYDIR}/cst-signing/；
    addtask deploy after do_unpack before do_build。

为什么直接使用 MYIR 的 cst-signing-tools 材料：

    1) 官方没有对应 recipe，也没有可直接套用的 i.MX93 AHAB CSF 模板：
       - NXP 的 CST 是单独发布的工具包，不在 meta-imx/meta-freescale 中；
       - 本地资料中：
           ~/project/doc/nxp/AN14471.pdf
               说明 CST 可用于 HAB/AHAB 签名、需要 PKI/证书/私钥/CMS，
               但示例平台是 i.MX RT1170，不能当 i.MX93 模板；
           ~/project/doc/nxp/AN14902.pdf
               是 HAB4 CSF 规范，明确只覆盖 HAB 4.x，不能用于
               MYIR 的 Target = AHAB 文件；
           ~/project/doc/nxp/LF6.12.49_2.2.0-docs/RM00284_ELE_HSM_API.pdf
               是 ELE HSM 运行时 API，不是 CST CLI/CSF 模板；
       - MYIR 最终版（提交 922e0f02a3）已经放弃在线拉 cst-tools 现场生成
         密钥，改为本地 crts-key.tar.gz + 本地 csf_*.txt；这是一套自包含、
         离线、与 MYIR imx-boot 配方配套的材料，直接复用风险最低。

    2) 材料逐项用途：
       linux64/bin/cst
           CST 4.0.1（Release_Notes.txt 标 June 2025），支持 HAB4/AHAB；
           使用 -i 读 CSF 文本、-o 输出签名后的容器。同目录还有 srktool、
           ahab_pki_tree、ahab_image_verifier、hab_csf_parser 等工具；
           recipe 当前只调用 cst，其余保留供排查/后续换密钥使用。
       crts/
           公钥证书（SRK1..4 的 .pem/.der）、SRK_1_2_3_4_table.bin
           （SRK table）、SRK_1_2_3_4_fuse.bin（SRK hash fuse 参考数据）。
           csf_*.txt 里的 crts/... 相对路径就是指向这里。其中
           SRK_1_2_3_4_fuse.bin 只是 MYIR 包内自带的参考文件，学习流程
           只把它当作目录中的资料保留，不读取也不烧写。
       keys/
           私钥（与 crts/ 中证书配对）、key_pass.txt、PKI 生成脚本
           （ahab_pki_tree.sh 等）。CST 签名时在本地读取私钥，私钥不会
           写进签名镜像。
       csf_*.txt
           6 个 CSF 描述文件，字段含义和偏移解释见 6.6.3。
       Release_Notes.txt、Software_Content_Register_CST.txt
           证明工具包版本为 CST 4.0.1 及组件许可证来源；Release_Notes
           提示预编译二进制按 Ubuntu 20.04 的 glibc 链接，较新构建机若
           出现 GLIBC_2.xx not found，需要兼容 host 或自行重编译 CST。

    3) 为什么 recipe 只做部署、不做编译/安装：
       - cst 是预编译的 x86_64 工具，不需要交叉编译；构建阶段只把它和
         证书/密钥/CSF 放到 ${DEPLOY_DIR_IMAGE}/cst-signing-learn，供
         imx-boot 的 do_compile 调用；
       - do_compile/do_install 设 noexec 且不打包进 rootfs，避免签名私钥
         进入目标镜像；
       - 与 MYIR 的差异只在构建适配：S 改为 ${UNPACKDIR}/crts-key、
         do_deploy 从 ${UNPACKDIR} 取 txt、部署目录改 cst-signing-learn；
         签名材料内容保持不变。

    4) 为什么用 MYIR 的固定开发密钥而不是构建时重新生成：
       - 现有 csf_*.txt 引用的 SRK table/证书/私钥是一套完整配对；
         如果构建时随机生成密钥而不改 CSF 和签名流程，会与镜像内的
         SRK table、crts 中的参考资料不一致；
       - 首次同步目标是先把构建和签名流程打通，密钥轮换/量产 PKI 另章
         说明，不要混在首次同步里，也不要在学习流程中触碰 fuse/OTP。

安全边界（必须理解）：
    - keys/ 和 key_pass.txt 是私钥材料，crts-key.tar.gz 已包含它们；
      学习仓库里必须用 .git/info/exclude 隔离，不能推到公开远端；
    - 这套 SRK/证书是 MYIR 参考材料，只适合学习/验证；本文学习流程
      只在构建主机上生成签名镜像，不修改开发板 fuse/OTP。量产 PKI 替换
      和可能的 fuse 配置另章单独说明，不在本文执行。

#### 6.5.2 meta-learn 怎么做


新增：
    meta-learn/recipes-bsp/cst-signing-tools/cst-signing-tools.bb
    meta-learn/recipes-bsp/cst-signing-tools/files/
        learn-crts-key.tar.gz（从 crts-key.tar.gz 改名，内部顶层目录仍 crts-key/）
        csf_boot_image.txt
        csf_uboot_atf.txt
        csf_linux_img.txt
        csf_linux_hdmi_img.txt
        csf_linux_lvds_img.txt
        csf_linux_rgb_img.txt
        Release_Notes.txt
        Software_Content_Register_CST.txt
        licenses/GPL-2

recipe 创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/cst-signing-tools
    cat > sources/meta-imx/meta-learn/recipes-bsp/cst-signing-tools/cst-signing-tools.bb <<'LEARN_EOF'
    SUMMARY = "Learn CST signing tools and keys for i.MX AHAB"
    LICENSE = "GPL-2.0-only"
    LIC_FILES_CHKSUM = "file://${THISDIR}/files/licenses/GPL-2;md5=54859035e4a74627c5fc90dd17a62132"

    inherit deploy

    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

    SRC_URI = " \
        file://learn-crts-key.tar.gz \
        file://licenses/GPL-2;subdir=${BP} \
        file://csf_boot_image.txt \
        file://csf_uboot_atf.txt \
        file://csf_linux_img.txt \
        file://csf_linux_hdmi_img.txt \
        file://csf_linux_lvds_img.txt \
        file://csf_linux_rgb_img.txt \
        file://Release_Notes.txt \
        file://Software_Content_Register_CST.txt \
    "

    S = "${UNPACKDIR}/crts-key"

    do_compile[noexec] = "1"
    do_install[noexec] = "1"

    do_deploy() {
        install -d ${DEPLOYDIR}/cst-signing-learn
        cp -r ${S}/keys ${DEPLOYDIR}/cst-signing-learn/
        cp -r ${S}/crts ${DEPLOYDIR}/cst-signing-learn/
        cp -r ${S}/linux64 ${DEPLOYDIR}/cst-signing-learn/
        for f in ${UNPACKDIR}/*.txt; do
            install -m 0644 "$f" ${DEPLOYDIR}/cst-signing-learn/
        done
    }

    addtask deploy after do_unpack before do_build
    LEARN_EOF

相对 MYIR 的明确修正：
    1) S 从 ${WORKDIR}/crts-key 改为 ${UNPACKDIR}/crts-key；
       当前 walnascar 的 do_unpack 把本地文件解到 ${UNPACKDIR}
       （默认 ${WORKDIR}/sources-unpack），继续用 ${WORKDIR}/crts-key
       会找不到解压目录。
    2) do_deploy 中 ${THISDIR}/files/*.txt 改为 ${UNPACKDIR}/*.txt；
       安装任务只使用解包产物，不再直接读源目录。
    3) 部署目录改名为 cst-signing-learn，与 imx-boot append 的
       CST_SIGN_DIR="${DEPLOY_DIR_IMAGE}/cst-signing-learn" 一致。
    4) 其余文件内容/文件名按 learn 命名规则：tar 包改名为
       learn-crts-key.tar.gz，内部顶层目录保持 crts-key/（先验证
       `tar tzf learn-crts-key.tar.gz | head` 顶层是 crts-key/）。

操作步骤（从 MYIR 复制签名材料并按 learn 规则改名；除 tar 包文件名外
其余文件内容不变）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/cst-signing-tools/files/licenses
    src=../imx/sources/meta-myir/meta-myir-bsp/recipes-myir/cst-signing-tools/files
    dst=sources/meta-imx/meta-learn/recipes-bsp/cst-signing-tools/files
    cp "$src/crts-key.tar.gz" "$dst/learn-crts-key.tar.gz"
    cp "$src"/csf_*.txt "$src/Release_Notes.txt" \
       "$src/Software_Content_Register_CST.txt" "$dst/"
    cp "$src/licenses/GPL-2" "$dst/licenses/GPL-2"
    tar tzf "$dst/learn-crts-key.tar.gz" | head -5
    # 确认输出第一项是 crts-key/

    私钥文件隔离（必须做，避免 push 到公开 fork）：
        在 meta-imx 仓库根目录执行（后面提交也要在这里执行）：
            cd ~/project/learn
            cd sources/meta-imx
            mkdir -p .git/info
            echo 'meta-learn/recipes-bsp/cst-signing-tools/files/learn-crts-key.tar.gz' >> .git/info/exclude
        该文件仍保留在工作区供 bitbake 使用，但 git status/add 会忽略它。
        提交 cst 相关内容时只显式 add recipe、txt 和 license：
            cd ~/project/learn
            cd sources/meta-imx
            git add meta-learn/recipes-bsp/cst-signing-tools/cst-signing-tools.bb \
                    meta-learn/recipes-bsp/cst-signing-tools/files/*.txt \
                    meta-learn/recipes-bsp/cst-signing-tools/files/licenses/GPL-2
        提交前执行 git status --short，确认列表中没有 learn-crts-key.tar.gz。

#### 6.5.3 怎么验证


    cd ~/project/learn
    . setup-environment build-learn
    bitbake-layers show-recipes | grep cst-signing-tools
    bitbake -c unpack -f cst-signing-tools
    ls tmp/work/*/cst-signing-tools/*/sources-unpack/
    bitbake cst-signing-tools
    find tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/cst-signing-learn -maxdepth 2
    tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/cst-signing-learn/linux64/bin/cst --version

期望：unpack 目录下有 crts-key/ 以及 csf_*.txt；部署目录有
cst-signing-learn/{keys,crts,linux64} 和 csf_*.txt 等文件；
cst --version 输出包含 Code Signing Tool Version: 4.0.1。

安全提醒：
    - learn-crts-key.tar.gz 内含私钥和 key_pass.txt，只放在本地/内部
      仓库，不要 push 到公开远端；量产必须使用自己的 PKI 重新生成
      （量产另章说明）；
    - LICENSE 声明（GPL-2.0-only）与文件 GPL-2 内容来自 MYIR 原样；
      后续若要做合规清理，单独提交，不和首次同步混在一起。

    本节流程：复制 MYIR 的 CST/密钥/证书/CSF 并改名部署 → 隔离私钥 tar 不进 git → 构建验证 cst 版本和部署目录；默认不执行任何 fuse/OTP 烧写。


### 6.6 imx-boot_1.0.bbappend 与安全启动签名（可选）


本节是**可选的安全启动签名配置**，与 6.5 配套使用，只在需要生成签名
启动镜像、或执行 6.6.4 安全启动回归测试时才需要。

如果当前阶段先做无屏、非安全启动的最小系统，可以整体跳过本节：

    - 不创建 meta-learn/recipes-bsp/imx-mkimage/imx-boot_1.0.bbappend；
    - 不创建 meta-learn/recipes-bsp/imx-mkimage/files/csf_*.txt；
    - 不做 6.6.4 的 bitbake -e imx-boot、默认关闭验证和安全启动回归测试；
    - 6.7 中 6.6 相关的验证和提交项跳过。

跳过本节不会影响 kernel、U-Boot、rootfs、网络、存储、systemd 或基础启动：
官方 NXP 的 imx-boot_1.0.bb 仍会生成普通 flash.bin，没有本节的
meta-learn append 时就是官方默认的非签名构建流程，不依赖
cst-signing-tools 或任何 CSF 文件。

注意：
    - 即使按 6.5、6.6 都跳过，也要保持 machine conf 中 secure-boot 行
      注释（UBOOT_SIGN_ENABLE=0、KERNEL_CONTAINER_TARGETS=0）；不要开启
      secure-boot，否则 U-Boot 会启用 CONFIG_AHAB_BOOT、镜像会要求
      os_cntr_signed*.bin，但构建出的 imx-boot 并没有签名流程；
    - 若只跳过 6.5 而保留本节 append，默认关闭时不会触发 cst 依赖和签名
      逻辑，可保留作为后续签名准备（需按 6.5/6.6 一起补齐后再开启）；
    - 后续需要 signed-flash.bin、os_cntr_signed*.bin 或执行 6.6.4 安全启动
      回归测试时，先按 6.5 补齐 CST，再按本节补齐 imx-boot append/CSF，
      然后开启 secure-boot。


#### 6.6.1 官方怎么做


官方文件：
    learn/sources/meta-imx/meta-imx-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bb
官方已有 append：
    learn/sources/meta-imx/meta-imx-bsp/recipes-bsp/imx-mkimage/imx-boot_1.0.bbappend
    （处理 mx8/mx8m 等的 M4/M33 demo 文件、do_compile:prepend/do_deploy:append）
官方 recipe 的 do_compile 大致流程：
    对每个 type in ${UBOOT_CONFIG}：
        计算 UBOOT_CONFIG_EXTRA、UBOOT_DTB_NAME_EXTRA、UBOOT_NAME_EXTRA、
             BOOT_CONFIG_MACHINE_EXTRA
        对每个 target in ${IMXBOOT_TARGETS}：
            compile_${SOC_FAMILY}    （mx93 时调用 compile_mx93，复制 DDR
                                      firmware、SECO firmware、bl31.bin、
                                      u-boot.bin、u-boot-spl.bin 到 BOOT_STAGING）
            make SOC=${IMX_BOOT_SOC_TARGET} ... ${target}
    cd ~/project/learn
            cp ${BOOT_STAGING}/flash.bin ${S}/${BOOT_CONFIG_MACHINE_EXTRA}-${target}
官方 do_deploy 把 ${S}/${BOOT_CONFIG_MACHINE_EXTRA}-${target} 安装到
${DEPLOYDIR} 并创建 imx-boot 符号链接。官方默认不签名。

#### 6.6.2 MYIR 怎么做


MYIR 直接修改官方 imx-boot_1.0.bb（在原 do_compile 的 target 循环内插入
大量签名代码），主要效果：
    - do_compile[depends] 条件依赖 cst-signing-tools:do_deploy 和
      virtual/kernel:do_deploy；
    - UBOOT_SIGN_ENABLE=1 时，对 KERNEL_DEVICETREE 中每个 dtb：
        复制 Image 到 BOOT_STAGING；把 dtb 复制成固定中间名
        imx93-11x11-evk.dtb；make ... dtbs=imx93-11x11-evk.dtb flash_kernel；
        把 flash.bin 重命名为 flash_os*.bin；在 BOOT_STAGING 里用 cst 按
        csf_linux_*_img.txt 签名，输出到 ${S}/os_cntr_signed*.bin；
    - 对每个 target：
        第一次 make 生成 flash.bin；
        若存在 u-boot-atf-container.img，用 csf_uboot_atf.txt 签它，mv 覆盖；
        第二次 make 重建 flash.bin；
        用 csf_boot_image.txt 签 flash.bin -> signed-flash.bin；
    cd ~/project/learn
        cp signed-flash.bin 覆盖为 ${S}/${BOOT_CONFIG_MACHINE_EXTRA}-${target}；
    - do_deploy 在 UBOOT_SIGN_ENABLE=1 时把 ${S}/os_cntr_signed* 安装到
      ${DEPLOYDIR}。
MYIR 签名材料来自 recipes-myir/cst-signing-tools（部署目录 cst-signing）。

MYIR 原逻辑的问题：
    1) 直接用 `${MACHINE}` 推导 dtb 后缀：
       suffix=${dtb_base#${MACHINE}}
       当 MACHINE 改成新名字而 dtb basename 是 imx93-11x11-evk-learn... 时，
       若两者不匹配，suffix 变成整段 basename，或所有 dtb 都落到同一个
       os_cntr_signed.bin；必须改成用 KERNEL_DEVICETREE_BASENAME 推导。
    2) cst 不存在时静默跳过签名，可能产出未签名镜像；learn 版本直接 bbfatal。
    3) 在官方循环中间插入代码，难以维护；learn 版本改为 do_compile:append
       后置处理，不改官方文件。

#### 6.6.3 meta-learn 怎么做


新增文件：
    meta-learn/recipes-bsp/imx-mkimage/imx-boot_1.0.bbappend
    meta-learn/recipes-bsp/imx-mkimage/files/csf_boot_image.txt
    meta-learn/recipes-bsp/imx-mkimage/files/csf_uboot_atf.txt
    meta-learn/recipes-bsp/imx-mkimage/files/csf_linux_img.txt
    meta-learn/recipes-bsp/imx-mkimage/files/csf_linux_hdmi_img.txt
    meta-learn/recipes-bsp/imx-mkimage/files/csf_linux_lvds_img.txt
    meta-learn/recipes-bsp/imx-mkimage/files/csf_linux_rgb_img.txt
为什么直接使用 MYIR 的 6 个 csf_*.txt：

    1) 没有官方模板可用：
       - 官方 meta-imx/meta-freescale 中没有 AHAB 签名 CSF 模板；
       - ~/project/doc/nxp/AN14902.pdf 是 HAB4 CSF 定义，明确写着只覆盖
         HAB 4.x；它讲的是 0xD4/0xBE/0xCA 等 HAB4 tag/命令、key slot、
         SRK fuse 等，而 MYIR 的 CSF 是 [Header] Target = AHAB，字段和
         容器格式不同，不能按 AN14902 改写；
       - ~/project/doc/nxp/AN14471.pdf 讲 CST + HSM 做代码签名，确认 CST
         支持 HAB/AHAB、依赖 PKI/证书/私钥/CMS 签名、私钥不能暴露；
         它举的是 i.MX RT1170 的 HAB 例子，不是 i.MX93 AHAB CSF 模板；
       - ~/project/doc/nxp/LF6.12.49_2.2.0-docs/RM00284_ELE_HSM_API.pdf
         是 ELE HSM 运行时 API，不是 CST 命令行或 CSF 文件格式文档；
       - 所以本地资料中没有可以直接替代 MYIR csf_*.txt 的 i.MX93 AHAB
         官方模板。MYIR 的 6 个文件与 MYIR 的 imx-mkimage/U-Boot 流程
         配套，MYIR 的 imx-boot 配方就是按这些文件名和 Offsets 调 CST；
    2) 直接沿用、内容不改，是为了保持与 imx-mkimage 生成的容器完全匹配：
       CSF 里的 File/Offsets 是二进制层面的约定，偏移或容器头位置猜错
       一个值就会导致签名写错位置或安全启动验签失败；
    3) 我们的适配只放在 bbappend 层：改 dtb 后缀推导、产物名、路径、
       cst 缺失报错等；不改 CSF 里的 Target/Version/Source/Offsets，
       也不自己编造 AHAB 字段。

复制命令（内容不变；cst-signing-tools 也会部署同样的文件到
${DEPLOY_DIR_IMAGE}/cst-signing-learn/）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/imx-mkimage/files
    cp ../imx/sources/meta-myir/meta-myir-bsp/recipes-myir/cst-signing-tools/files/csf_*.txt \
       sources/meta-imx/meta-learn/recipes-bsp/imx-mkimage/files/

6 个 CSF 文件逐项解释（为什么这样写）：

    6 个文件的开头都相同：
        [Header]
        Target = AHAB
        Version = 1.0

        [Install SRK]
        File = "crts/SRK_1_2_3_4_table.bin"
        Source = "crts/SRK1_sha384_secp384r1_v3_usr_crt.pem"
        Source index = 0
        Source set = OEM
        Revocations = 0x0

    字段/段落                 值                                  作用与原因
    ------------------------- ----------------------------------- ----------------------------------------------
    [Header] Target           AHAB                                i.MX93 走 AHAB/ELE 启动；CST 4.0.1
                                                                  用 AHAB 语法签容器，不能用
                                                                  AN14902 的 HAB4 命令
    [Header] Version          1.0                                 MYIR 的 CST 4.0.1 示例格式统一为
                                                                  AHAB CSF 1.0，且 MYIR 没有启用
                                                                  容器 v2 的新 flags；照抄即可，
                                                                  不要自行改版本
    [Install SRK] File        crts/SRK_1_2_3_4_table.bin          srktool 用 4 个 SRK 证书生成的
                                                                  SRK table；芯片用其中公钥验证
                                                                  签名，并与 crts/ 中的
                                                                  SRK_1_2_3_4_fuse.bin 对应
                                                                  （学习流程只用该文件做对照，
                                                                  不执行 fuse/OTP 烧写）
    [Install SRK] Source      crts/SRK1_sha384_secp384r1_v3_usr_crt.pem
                                                                  指定用哪把 SRK 公钥证书验证；
                                                                  CST 在本地用 keys/ 中配对私钥
                                                                  生成 CMS 签名
    Source index               0                                   选 SRK table 中第 1 个 SRK
                                                                  （0..3），必须与 Source 对应
    Source set                 OEM                                 CSF 声明使用 OEM 信任集（客户
                                                                  自己的 SRK），不是 NXP 出厂
                                                                  密钥集；学习流程只生成签名，
                                                                  不烧写 fuse/OTP
    Revocations                0x0                                 不吊销任何 SRK；4 个 bit 对应
                                                                  SRK1..4，只有确实要吊销某把
                                                                  SRK 时才改
    [Authenticate Data] File   flash.bin                           SPL/U-Boot 顶层启动容器
                               flash_os.bin（及 hdmi/lvds/rgb）    对应 DTB 的 Linux kernel+DTB 容器
                               u-boot-atf-container.img            ATF/U-Boot 中间容器
    Offsets                    0x400 0x490（boot）                 来自 imx-mkimage 打印的第一个
                                                                  “CST: CONTAINER ...” 偏移和第二个
                                                                  “Signature Block: offset” 偏移；
                                                                  boot 容器在 imx-boot 文件中从
                                                                  0x400 开始
                               0x0 0x110（kernel）                 内核容器从文件 0 开始，头部+镜像
                                                                  数组布局对应签名块在 0x110
                               0x0 0x190（uboot-atf）              ATF/U-Boot 容器从 0 开始，容器布局
                                                                  对应签名块在 0x190

    为什么 boot 签名要分两步：
        - imx-mkimage 先做出 flash.bin（顶层 SPL 容器），再通过
          append_container 把 u-boot-atf-container.img 追加到后面；
        - u-boot-atf-container.img 是独立容器，必须先用
          csf_uboot_atf.txt 签名并替换原中间文件；
        - 重新追加后再用 csf_boot_image.txt 签最终 flash.bin，得到
          signed-flash.bin；
        - 只签其中一个会导致另一个容器没有有效签名，安全启动链不完整。

    为什么 Linux 内核也要签：
        - secure-boot 打开后，machine 的 SECURE_BOOT_FILES 把
          os_cntr_signed*.bin 加入 IMAGE_BOOT_FILES；
        - U-Boot 打开 CONFIG_AHAB_BOOT 后，启动 Linux 前会校验这些 AHAB
          容器；每个 DTB（基础/hdmi/lvds/rgb）对应一个容器和一个 CSF。

    运行 CST 时的路径为什么这样安排：
        - CSF 里写的是相对路径 crts/... 和 File = flash.bin；
        - 所以 bbappend 在 BOOT_STAGING 中创建
          keys -> cst-signing-learn/keys、crts -> cst-signing-learn/crts
          两个符号链接，并先 cd BOOT_STAGING 再执行 cst；这样既不用把
          私钥复制进 staging，也能让相对路径生效；
        - cst -i <csf> -o <输出> 读取 CSF 和 File 指定的容器，用 keys/
          中的私钥签名，把签名块写入输出文件；输入容器本身不被覆盖。

    密钥/证书目录的作用与边界：
        - crts/ 放公钥证书、SRK table、SRK fuse bin；keys/ 放私钥、
          key_pass.txt 和生成脚本；CST 本地签名两者都需要；
        - keys/ crts/ linux64/ 只部署到 ${DEPLOY_DIR_IMAGE}/cst-signing-learn，
          供 imx-boot 在构建期签名使用；recipe 不 do_install，不会进 rootfs；
        - 这些是 MYIR 提供的开发/学习密钥；Source set = OEM 只是 CSF
          中声明的信任集，并不表示已经做任何 fuse 配置。本文学习流程
          不执行、也不提供任何 fuse/OTP 烧写操作，只生成签名镜像；
          量产密钥替换和 fuse 配置另章单独说明。

bbappend 创建命令（复制执行）：

    cd ~/project/learn
    mkdir -p sources/meta-imx/meta-learn/recipes-bsp/imx-mkimage
    cat > sources/meta-imx/meta-learn/recipes-bsp/imx-mkimage/imx-boot_1.0.bbappend <<'LEARN_EOF'
    FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
    SRC_URI += " \
        file://csf_boot_image.txt \
        file://csf_uboot_atf.txt \
        file://csf_linux_img.txt \
        file://csf_linux_hdmi_img.txt \
        file://csf_linux_lvds_img.txt \
        file://csf_linux_rgb_img.txt \
    "

    CST_SIGN_DIR = "${DEPLOY_DIR_IMAGE}/cst-signing-learn"

    do_compile[depends] += "${@bb.utils.contains('UBOOT_SIGN_ENABLE', '1', 'cst-signing-tools:do_deploy', '', d)}"
    do_compile[depends] += "${@bb.utils.contains('KERNEL_CONTAINER_TARGETS', '1', 'virtual/kernel:do_deploy', '', d)}"

    do_compile:append() {
        if [ "${UBOOT_SIGN_ENABLE}" != "1" ]; then
            return 0
        fi
        if [ ! -x "${CST_SIGN_DIR}/linux64/bin/cst" ]; then
            bbfatal "cst not found in ${CST_SIGN_DIR}"
        fi

        CST="${CST_SIGN_DIR}/linux64/bin/cst"
        ln -sfn "${CST_SIGN_DIR}/keys" "${BOOT_STAGING}/keys"
        ln -sfn "${CST_SIGN_DIR}/crts" "${BOOT_STAGING}/crts"

        # 1) kernel container: 每个 dtb 生成一个 os_cntr_signed*.bin
        cp "${DEPLOY_DIR_IMAGE}/Image" "${BOOT_STAGING}/Image"
        for dtb in ${KERNEL_DEVICETREE}; do
            dtb_name=$(basename "$dtb")
            dtb_base=$(basename "$dtb" .dtb)
            if [ "$dtb_base" = "${KERNEL_DEVICETREE_BASENAME}" ]; then
                suffix=""
            else
                suffix=$(printf '%s' "$dtb_base" | sed "s/^${KERNEL_DEVICETREE_BASENAME}-//")
                if [ "$suffix" = "$dtb_base" ]; then
                    bbfatal "unexpected dtb basename: $dtb_base"
                fi
            fi
            if [ -z "$suffix" ]; then
                outname="flash_os.bin"
                signedname="os_cntr_signed.bin"
                csfname="csf_linux_img.txt"
            else
                outname="flash_os_$suffix.bin"
                signedname="os_cntr_signed_$suffix.bin"
                csfname=$(printf 'csf_linux_%s_img.txt' "$suffix")
            fi

            cd "${S}"
            cp "${DEPLOY_DIR_IMAGE}/$dtb_name" "${BOOT_STAGING}/imx93-11x11-evk.dtb"
            make SOC=${IMX_BOOT_SOC_TARGET} ${REV_OPTION} ${MKIMAGE_EXTRA_ARGS} \
                dtbs=imx93-11x11-evk.dtb KERNEL_DTB=imx93-11x11-evk.dtb flash_kernel
            mv "${BOOT_STAGING}/flash.bin" "${BOOT_STAGING}/$outname"
            (
                cd "${BOOT_STAGING}"
                "$CST" -i "${CST_SIGN_DIR}/$csfname" -o "${S}/$signedname"
            )
        done

        # 2) bootloader container + final flash.bin
        for type in ${UBOOT_CONFIG}; do
            for target in ${IMXBOOT_TARGETS}; do
                # 等价于官方 compile_mx93 的 staging 准备
                for ddr in ${DDR_FIRMWARE_NAME}; do
                    cp "${DEPLOY_DIR_IMAGE}/$ddr" "${BOOT_STAGING}/"
                done
                cp "${DEPLOY_DIR_IMAGE}/${SECO_FIRMWARE_NAME}" "${BOOT_STAGING}/"
                cp "${DEPLOY_DIR_IMAGE}/${ATF_MACHINE_NAME}" "${BOOT_STAGING}/bl31.bin"
                cp "${DEPLOY_DIR_IMAGE}/u-boot-${MACHINE}.bin-$type" "${BOOT_STAGING}/u-boot.bin"
                if [ -e "${DEPLOY_DIR_IMAGE}/u-boot-spl.bin-${MACHINE}-$type" ]; then
                    cp "${DEPLOY_DIR_IMAGE}/u-boot-spl.bin-${MACHINE}-$type" \
                        "${BOOT_STAGING}/u-boot-spl.bin"
                fi
                if [ -e "${DEPLOY_DIR_IMAGE}/tee.bin" ]; then
                    cp "${DEPLOY_DIR_IMAGE}/tee.bin" "${BOOT_STAGING}/"
                fi

                cd "${S}"
                make SOC=${IMX_BOOT_SOC_TARGET} ${REV_OPTION} ${MKIMAGE_EXTRA_ARGS} \
                    dtbs=${UBOOT_DTB_NAME} $target
                if [ -f "${BOOT_STAGING}/u-boot-atf-container.img" ]; then
                    (
                        cd "${BOOT_STAGING}"
                        "$CST" -i "${CST_SIGN_DIR}/csf_uboot_atf.txt" \
                            -o signed-u-boot-atf-container.img
                        mv signed-u-boot-atf-container.img u-boot-atf-container.img
                    )
                    cd "${S}"
                    make SOC=${IMX_BOOT_SOC_TARGET} ${REV_OPTION} ${MKIMAGE_EXTRA_ARGS} \
                        dtbs=${UBOOT_DTB_NAME} $target
                fi
                (
                    cd "${BOOT_STAGING}"
                    "$CST" -i "${CST_SIGN_DIR}/csf_boot_image.txt" -o signed-flash.bin
                    cp signed-flash.bin \
                        "${S}/imx-boot-${MACHINE}-$type.bin-$target"
                )
            done
        done
    }

    do_deploy:append() {
        if [ "${UBOOT_SIGN_ENABLE}" = "1" ]; then
            install -m 0644 ${S}/os_cntr_signed*.bin ${DEPLOYDIR}/
        fi
    }
    LEARN_EOF

关键说明：
    1) 为什么不用 `${MACHINE}` 推 suffix：
       DTB basename 的基础部分是 KERNEL_DEVICETREE_BASENAME
       （imx93-11x11-evk-learn），而不是 MACHINE
       （imx93-11x11-lpddr4x-evk-learn）。用 KERNEL_DEVICETREE_BASENAME
       比较：等于它 -> 基础 os_cntr_signed.bin；等于它加 "-hdmi" ->
       suffix=hdmi -> os_cntr_signed_hdmi.bin。其他 basename 直接 bbfatal。
    2) 固定中间名 imx93-11x11-evk.dtb：
       这是 imx-mkimage 的 iMX93/soc.mak 里 KERNEL_DTB 的默认值，只作为
       输入给 flash_kernel 的临时名字，不是最终产物契约；最终产物名仍是
       os_cntr_signed*.bin（NXP AHAB 容器约定）和
       imx-boot-${MACHINE}-${type}.bin-${target}。CSF 模板里的
       File = "flash_os*.bin"/"flash.bin"/"u-boot-atf-container.img" 是
       相对 BOOT_STAGING 的名字，不能改。
    3) 为什么在 do_compile:append 里做而不能直接调用官方中间变量：
       官方 do_compile 结束后 BOOT_STAGING 只保留最后一次循环的文件；
       所以脚本按官方 compile_mx93 的内容重新复制一遍 staging 输入
       （DDR、SECO、ATF、u-boot、spl、tee），保证每个 type/target 都基于
       当前配置构建。
    4) cst 缺失直接 bbfatal：避免 secure-boot 打开时悄悄产出未签名镜像。
    5) 默认关闭/可跳过：machine conf 中 secure-boot 行保持注释，
       UBOOT_SIGN_ENABLE=0 时 do_compile:append 立即 return，不依赖 cst；
       do_deploy:append 也不安装 os_cntr_signed*.bin。当前阶段可整体跳过
       本节（不创建以下 append/csf 文件），官方 imx-boot 仍生成普通
       flash.bin；若保留本节 append，只要不开启 secure-boot 也不会触发 cst
       依赖。执行 6.6.4 安全启动回归测试前必须先补齐 6.5 和本节。
    6) 签名私钥只在 DEPLOY_DIR_IMAGE/cst-signing-learn 用于构建机签名，
       不会被打包进 rootfs；learn-crts-key.tar.gz 含私钥，绝不能推到公开
       远端，量产必须换自己的 PKI（量产另章说明）。
    7) 代码里 ${VAR} 是 BitBake 变量（解析配方时替换，如 ${S}、
       ${KERNEL_DEVICETREE}），$var 是 shell 变量（运行时使用，如
       $dtb、$type、$suffix）；照抄时不要把两类变量写混。

#### 6.6.4 怎么验证


以下验证仅在本节未跳过、已创建 meta-learn 的 imx-boot append 时执行；
跳过 6.6 时不执行任何一项（官方 imx-boot 默认构建仍可正常工作）。

默认关闭状态（不需要先完成 6.5）：
    cd ~/project/learn
    . setup-environment build-learn
    bitbake -e imx-boot | grep -E '^UBOOT_SIGN_ENABLE=|^KERNEL_CONTAINER_TARGETS=|^CST_SIGN_DIR='
    bitbake imx-boot
    ls -ld tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/cst-signing-learn/ 2>&1
    ls tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/os_cntr_signed*.bin 2>&1

期望：UBOOT_SIGN_ENABLE=0、KERNEL_CONTAINER_TARGETS=0；
跳过 6.5 时 cst-signing-learn 目录不存在，但不影响 bitbake imx-boot 和
非签名启动镜像；若已按 6.5 创建 recipe，则该目录存在（包含
keys/ crts/ linux64/ csf_*.txt）；两种情况下 os_cntr_signed*.bin 都不存在
（因为未签名的默认构建不部署）。

安全启动回归测试（测试完必须恢复；需先完成 6.5 和 6.6）：
    该测试只改 local.conf 和构建产物，不修改开发板 fuse/OTP；不要执行
    任何 fuse/OTP 烧写命令。
    1) 在 build-learn/conf/local.conf 临时加入：
           DISTRO_FEATURES:append = " secure-boot"
    2) 执行：
           cd ~/project/learn
           . setup-environment build-learn
           bitbake -c cleansstate imx-boot u-boot-imx cst-signing-tools virtual/kernel
           bitbake imx-boot
           ls -l tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/os_cntr_signed*.bin
           ls -l tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/imx-boot
    3) 期望生成 4 个文件：
           os_cntr_signed.bin
           os_cntr_signed_hdmi.bin
           os_cntr_signed_lvds.bin
           os_cntr_signed_rgb.bin
       以及 3 个 target 的签名 imx-boot-${MACHINE}-sd_2g.bin-flash_singleboot*
       文件（imx-boot 符号链接指向第一 target）。
    4) 删除 local.conf 中那行，执行 bitbake -c cleansstate 相关 recipe 后
       重新正常构建；确认 bitbake -e 里 UBOOT_SIGN_ENABLE 恢复 0。

    本节流程：复制 6 个 CSF → 在 do_compile:append 中按 DTB 后缀签 kernel container、签 u-boot-atf 中间容器、再签最终 flash.bin；默认关闭，测试只构建签名镜像。


### 6.7 本章流程、验证与提交总结


    本章流程：
        6.1 core-image-learn 主镜像
        → 6.2 core-image-terminal-learn 纯控制台镜像
        → 6.3 core-image-burn-learn 烧录镜像
        → 6.4 fac-burn-learn 烧录脚本/服务
        → 6.5 cst-signing-tools（可选，非安全启动可跳过）
        → 6.6 imx-boot 安全启动签名（可选，非安全启动可跳过；
                回归测试需先完成 6.5）。
        本章完成阶段 5 的镜像 recipe，以及阶段 6 的完整镜像构建、SWUpdate
        配置落盘和 factory burn 验证；6.5/6.6 为可选安全启动签名操作，
        默认 secure-boot 关闭，不执行 fuse/OTP 烧写。

    本章验证：
        cd ~/project/learn
        . setup-environment build-learn
        bitbake -p
        bitbake -e core-image-learn | grep -E '^IMAGE_BASENAME=|^IMAGE_FEATURES=|^IMAGE_INSTALL=|^IMAGE_FSTYPES=|^DOCKER='
        bitbake -e core-image-terminal-learn | grep -E '^IMAGE_BASENAME=|^IMAGE_FEATURES=|^IMAGE_INSTALL='
        bitbake -e core-image-burn-learn | grep -E '^IMAGE_BASENAME=|^IMAGE_INSTALL=|^IMAGE_FEATURES='
        bitbake -n core-image-learn
        bitbake -n core-image-terminal-learn
        bitbake -n core-image-burn-learn
        bitbake core-image-learn
        bitbake core-image-terminal-learn
        bitbake core-image-burn-learn
        bitbake fac-burn-learn
        ls -l tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/ | grep -E 'core-image|imx-boot'

    期望：
        core-image-learn：IMAGE_BASENAME="core-image-learn"，不含 imx-test/docker；
        含 package-management（由 imx-image-core.bb 继承，ROOTFS_PKGMANAGE="dpkg apt"），
        tools-testapps 默认注释不启用；IMAGE_FSTYPES 含 ext4；
        core-image-terminal-learn：IMAGE_BASENAME="core-image-terminal-learn"，
        不含 weston、weston-init、weston-xwayland、xterm、splash；
        IMAGE_INSTALL 含 u-boot-imx-env、libubootenv、libubootenv-bin、
        uboot-env、systemd-config 和 packagegroup-core-boot；
        上板启动后进入串口终端控制台（不会启动 weston）；
        core-image-burn-learn：IMAGE_BASENAME="core-image-burn-learn"，
        IMAGE_FEATURES 不含 package-management；IMAGE_INSTALL 不含
        udev-extraconf，含 fac-burn-learn、board-info 等；
        部署目录出现 core-image-learn-${MACHINE}.rootfs.ext4、
        core-image-burn-learn-${MACHINE}.rootfs.ext4 和 imx-boot；
        rootfs 中固定契约文件存在：/etc/swupdate.cfg、/etc/swu_public.pem、
        /etc/hwrevision、/etc/sw-versions、/etc/fw_env.config、
        /etc/board_part_info.conf、/etc/learn-swupdate.sh；
        fac-burn-learn 安装成功，BURN_SCRIPT 指向
        burn_emmc_imx93-11x11-lpddr4x-evk-learn.sh（默认单分区）。

    可选安全启动验证（仅未跳过 6.5/6.6 时执行）：
        CST（6.5，可选）：
        仅当未跳过 6.5 时执行：
        bitbake cst-signing-tools
        tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/cst-signing-learn/linux64/bin/cst --version
        期望：cst --version 输出 Code Signing Tool Version: 4.0.1。
        跳过 6.5 时不执行本项。

        imx-boot 签名（6.6，可选）：
        仅当未跳过 6.6 时执行默认关闭验证：
        bitbake -e imx-boot | grep -E '^UBOOT_SIGN_ENABLE=|^KERNEL_CONTAINER_TARGETS=|^CST_SIGN_DIR='
        bitbake imx-boot
        期望：UBOOT_SIGN_ENABLE=0、KERNEL_CONTAINER_TARGETS=0；无 os_cntr_signed*.bin。
        安全启动回归测试（测试完必须恢复；需先完成 6.5 和 6.6）：
        只改 build-learn/conf/local.conf 和构建产物，不修改开发板 fuse/OTP；
        不要执行任何 fuse/OTP 烧写命令。
        临时加 DISTRO_FEATURES:append = " secure-boot"，cleansstate 相关 recipe 后
        bitbake imx-boot，期望生成 4 个 os_cntr_signed*.bin 和 3 个签名
        imx-boot-${MACHINE}-sd_2g.bin-flash_singleboot*；测试完删除该行并
        cleansstate 恢复，确认 UBOOT_SIGN_ENABLE 回到 0。
        跳过 6.6 时不执行本项；官方 imx-boot 默认非签名构建不依赖本节。

    提交：
        cd ~/project/learn/sources/meta-imx
        git add meta-learn/recipes-fsl/images
        git commit -m "learn: add core-image-learn and core-image-burn-learn"
        # 纯控制台镜像单独提交示例：
        # git add meta-learn/recipes-fsl/images/core-image-terminal-learn.bb
        # git commit -m "learn: add core-image-terminal-learn console image"
        git add meta-learn/recipes-bsp/fac-burn
        git commit -m "learn: add factory burn learn recipe and service"
        # 可选：只有未跳过 6.5 时才提交 CST recipe/材料（私钥 tar 不能提交/推送）：
        # git add meta-learn/recipes-bsp/cst-signing-tools/cst-signing-tools.bb \
        #         meta-learn/recipes-bsp/cst-signing-tools/files/*.txt \
        #         meta-learn/recipes-bsp/cst-signing-tools/files/licenses/GPL-2
        # git commit -m "learn: add cst signing tools recipe"
        # 可选：只有未跳过 6.6 时才提交 imx-boot 签名 append 和 csf 文件：
        # git add meta-learn/recipes-bsp/imx-mkimage
        # git commit -m "learn: add imx-boot signing append with KERNEL_DEVICETREE_BASENAME suffix"
        # 每次 commit 后 git push -u fourworld_dev walnascar-6.12.49-2.2.0-learn
        # 可选：未跳过 6.5 时，learn-crts-key.tar.gz 必须先按 6.5.2 用
        # .git/info/exclude 忽略，不能提交/推送。

    下一章：
        第 7 章做零修改验收、全量验证、官方升级/rebase 和最终提交顺序；
        第 8 章查常见错误和最终检查清单。

## 七、全量验收、升级与维护


### 7.1 官方文件零修改验收（最重要）


#### 7.1.1 先说清楚 git 能看到什么


    git diff --name-status <base>..HEAD
        只比较已经提交的内容，输出 A（新增）/M（修改）/D（删除）/R（重命名）；
        未 git add 的新文件不会出现在这里，要用 git status --short 看。
    git status --short
        ?? 表示未跟踪的新文件；M/D 表示已修改/已删除；
        正式验收时要求：提交历史中官方原文件没有 M/D；untracked 应该都已
        提交或为预期的 meta-learn/ 文件（提交前显示 ?? meta-learn/ 是正常的）。
        注意：运行 setup 脚本后，NXP 官方 hook_in_layer 会按官方行为删除
        learn/sources/meta-freescale 下两个同名文件：
            conf/machine/imx95-19x19-verdin.conf
            conf/machine/include/imx95-evk.inc
        因此该仓库工作区 git status 可能显示两行 D；这是预期行为，不要
        提交它们，提交历史验收以 git diff <base>..HEAD 为准。
    git diff --summary <base>..HEAD
        检查是否有 mode change（100644 -> 100755 等）。

    我们的验收口径：
        - learn/sources/meta-freescale：提交历史只允许新增 2 个 machine 文件（A），
          无 M/D/模式变化（工作区因官方 hook_in_layer 产生的 2 个 D 不提交）；
        - learn/sources/meta-imx：只允许新增 meta-learn/ 下的文件、tools/
          imx-setup-release-learn.sh；meta-imx-bsp/sdk/ml/v2x 原有文件无 M/D；
        - 不能有官方 machine 删除、README/SCR/SBOM 修改、根目录误提交 patch。

#### 7.1.2 learn/sources/meta-freescale 验收命令


    cd ~/project/learn/sources/meta-freescale
    git status --short
    git diff --name-status 3d2781ad200846183ee3f3391f49512d0ef1b529..HEAD
    git diff --summary 3d2781ad200846183ee3f3391f49512d0ef1b529..HEAD

    git status --short 说明：
        如果运行过 setup 脚本，可能看到下面两行 D（NXP 官方 hook_in_layer
        的预期行为，不是我们提交的修改，不要 git add/commit）：
            D conf/machine/imx95-19x19-verdin.conf
            D conf/machine/include/imx95-evk.inc
        如需恢复干净工作区（可选）：
            git checkout -- conf/machine/imx95-19x19-verdin.conf \
                conf/machine/include/imx95-evk.inc
        或执行 repo sync 恢复。

    期望 git diff --name-status（提交历史）恰好是：
        A       conf/machine/imx93-11x11-lpddr4x-evk-learn.conf
        A       conf/machine/include/imx93-evk-learn.inc
    git diff --summary 输出为空（无 mode change）；
    如果提交历史 diff 中出现任何 M/D 或其它 A 文件，立即按 7.1.4 处理。

#### 7.1.3 learn/sources/meta-imx 验收命令


    cd ~/project/learn/sources/meta-imx
    git status --short
    git diff --name-status 1cfbbb8f9ce1d6071775ea6083b79d98597c8206..HEAD
    git diff --summary 1cfbbb8f9ce1d6071775ea6083b79d98597c8206..HEAD

    # 官方四个子层不能有任何改动/删除：
    git diff --name-status 1cfbbb8f9ce1d6071775ea6083b79d98597c8206..HEAD -- \
        meta-imx-bsp meta-imx-sdk meta-imx-ml meta-imx-v2x
    # 期望：无输出

    # 所有变更必须是 A，且路径只能是 meta-learn/ 或 setup 脚本：
    git diff --name-status 1cfbbb8f9ce1d6071775ea6083b79d98597c8206..HEAD \
        | grep -v -E '^A[[:space:]]+(meta-learn/|tools/imx-setup-release-learn\.sh$)'
    # 期望：无输出

    git diff --summary 1cfbbb8f9ce1d6071775ea6083b79d98597c8206..HEAD
    # 期望：无输出（无 mode change）

    注意：如果还没提交 meta-learn，第一步 git status --short 会显示
    `?? meta-learn/`（整个新目录）；git add 并 commit 后它才会以 A 出现在
    git diff --name-status 中。

#### 7.1.4 发现官方文件被修改/删除时怎么恢复


    说明：先确认 git diff <base>..HEAD 里是否真的有提交级修改/删除。
    下面流程针对“已提交或手工修改”的官方文件；如果是运行
    imx-setup-release-learn.sh 后，工作区由 NXP 官方 hook_in_layer 删除的
    imx95-19x19-verdin.conf / imx95-evk.inc，属于官方预期行为，不算违规，
    不要提交它们；需要干净工作区时按 7.1.2 的 git checkout 命令恢复即可。

    1) 查是哪个文件、改了什么：
           git diff <base>..HEAD -- <file>
           git log --oneline <base>..HEAD -- <file>
    2) 把改动迁移到 meta-learn 中对应的 bbappend/recipe；
    3) 恢复官方文件到基线：
           git checkout <base> -- <file>
       （<base> 分别是 1cfbbb8f... 或 3d2781ad...）
    4) 重新提交；再执行 7.1.2/7.1.3 验收。
    5) 如果官方文件被删除（D）且基线里有，同样用 git checkout 恢复；
       不要用 git rm 删官方 machine。

### 7.2 BitBake 验证命令与期望结果


    cd ~/project/learn
    . setup-environment build-learn

    # 1) layer 唯一性和路径
    bitbake-layers show-layers | tee /tmp/learn-layers.txt
    grep -E 'meta-learn|fsl-bsp-release|fsl-sdk-release|freescale-layer|swupdate' /tmp/learn-layers.txt
    grep -E "$HOME/project/hub/|$HOME/project/imx/sources/meta-imx|$HOME/project/imx/sources/meta-freescale|meta-myir" /tmp/learn-layers.txt
    # 期望：meta-learn priority 10 在 ~/project/learn/sources/meta-imx；
    #       fsl-bsp-release/fsl-sdk-release priority 8 在 learn/sources/meta-imx；
    #       freescale-layer priority 5 在 learn/sources/meta-freescale；
    #       swupdate priority 6、meta-swupdate-ad priority 7，均在 learn/sources 下；
    #       第二条 grep 无输出。

    # 2) append 是否来自 meta-learn
    bitbake-layers show-appends | grep -E 'udev-extraconf|psplash|busybox|swupdate|imx-boot|linux-imx|u-boot-imx|libubootenv|packagegroup-core-tools-testapps'
    # 期望：每个目标都能看到实现中列出的官方 append 以及 meta-learn 的 append；
    #       packagegroup-core-tools-testapps 不应出现 meta-learn append（已恢复 NXP 官方）。

    # 3) 新 recipe 是否存在
    bitbake-layers show-recipes | grep -E 'core-image-(learn|terminal-learn|burn-learn)|systemd-config|board-info|fac-burn-learn|autorun-script|tools-learn|lvgl-learn|test-function-learn|uboot-env|cst-signing-tools|optee-examples-learn'
    # 期望：全部列出，且核心/镜像 recipe 来源为 meta-learn。

    # 4) 关键变量最终值
    bitbake -e virtual/kernel | grep -E '^MACHINE=|^LINUX_IMX_SRC=|^SRC_URI=|^SRCREV=|^SRCBRANCH=|^KBRANCH=|^KERNEL_DEVICETREE=|^IMX_KERNEL_CONFIG_AARCH64=|^KBUILD_DEFCONFIG'
    bitbake -e u-boot-imx | grep -E '^UBOOT_SRC=|^SRC_URI=|^SRCREV=|^SRCBRANCH=|^UBOOT_CONFIG=|^UBOOT_DTB_NAME=|^UBOOT_CONFIG_BASENAME='
    bitbake -e u-boot-imx-tools | grep -E '^UBOOT_SRC=|^SRC_URI=|^SRCREV=|^SRCBRANCH='
    bitbake -e libubootenv | grep -E '^(SRC_URI|EXTRA_OECMAKE)='
    bitbake -e udev-extraconf | grep -E '^SRC_URI=|^FILESEXTRAPATHS='
    bitbake -e psplash | grep -E '^SPLASH_IMAGES=|^SRC_URI=|^FILESEXTRAPATHS='
    bitbake -e busybox | grep -E '^SRC_URI=|^FILESEXTRAPATHS='
    bitbake -e swupdate | grep -E '^SRC_URI=|^FILESEXTRAPATHS=|^DEPENDS='
    bitbake -e core-image-learn | grep -E '^IMAGE_BASENAME=|^IMAGE_FEATURES=|^IMAGE_INSTALL=|^IMAGE_FSTYPES=|^DOCKER='
    bitbake -e core-image-terminal-learn | grep -E '^IMAGE_BASENAME=|^IMAGE_FEATURES=|^IMAGE_INSTALL='
    bitbake -e core-image-burn-learn | grep -E '^IMAGE_BASENAME=|^IMAGE_INSTALL=|^IMAGE_FEATURES='
    bitbake -e imx-boot | grep -E '^UBOOT_SIGN_ENABLE=|^KERNEL_CONTAINER_TARGETS=|^CST_SIGN_DIR='
    # 对照第 3~5 章各节“期望”逐条核对。

    # 5) 解析和构建
    bitbake -p
    bitbake -n core-image-learn
    bitbake core-image-terminal-learn
    bitbake core-image-learn
    bitbake core-image-burn-learn

    # 6) 关键源码/配置验证（build 完成后执行，验收必须做）
    bitbake libubootenv
    strings tmp/work/*/libubootenv/*/image/usr/bin/fw_printenv | grep '/etc/u-boot-imx-initial-env'
    bitbake -c unpack -f udev-extraconf
    grep -n 'should_ignore_mmcblk0_partition' tmp/work/*/udev-extraconf/*/sources-unpack/mount.sh
    diff -u ~/project/learn/sources/meta-imx/meta-learn/recipes-support/swupdate/swupdate/defconfig \
        tmp/work/*/swupdate/*/sources-unpack/defconfig

### 7.3 产物 / rootfs / 上板检查


#### 7.3.1 部署目录产物


    cd ~/project/learn
    . setup-environment build-learn
    ls -l tmp/deploy/images/imx93-11x11-lpddr4x-evk-learn/

期望看到（按实际构建目标）：
    core-image-learn-imx93-11x11-lpddr4x-evk-learn.rootfs.ext4
    core-image-terminal-learn-imx93-11x11-lpddr4x-evk-learn.rootfs.ext4
    core-image-burn-learn-imx93-11x11-lpddr4x-evk-learn.rootfs.ext4
    imx-boot（符号链接到第一个 target 的 imx-boot-... 文件）
    imx-boot-imx93-11x11-lpddr4x-evk-learn-sd_2g.bin-flash_singleboot*
    imx93-11x11-evk-learn.dtb、-hdmi.dtb、-lvds.dtb、-rgb.dtb
    u-boot-imx93-11x11-lpddr4x-evk-learn.bin-* 等 U-Boot 产物
    imx-boot-tools/ 目录
    cst-signing-learn/ 目录（构建 cst-signing-tools 后）
    os_cntr_signed*.bin（仅 secure-boot=1 的测试构建才有，默认没有）

#### 7.3.2 rootfs 文件检查


找到 rootfs 目录并在其中检查：

    cd ~/project/learn
    . setup-environment build-learn
    ROOTFS=$(find tmp/work -type d -path '*/core-image-learn/*/rootfs' | head -1)
    echo "ROOTFS=$ROOTFS"
    ls "$ROOTFS/etc/hwrevision" \
       "$ROOTFS/etc/sw-versions" \
       "$ROOTFS/etc/swupdate.cfg" \
       "$ROOTFS/etc/swu_public.pem" \
       "$ROOTFS/etc/fw_env.config" \
       "$ROOTFS/etc/board_part_info.conf" \
       "$ROOTFS/etc/learn-swupdate.sh" \
       "$ROOTFS/etc/systemd/system.conf.d/10-learn-watchdog.conf" \
       "$ROOTFS/etc/systemd/timesyncd.conf.d/10-learn-ntp.conf" \
       "$ROOTFS/etc/udev/rules.d/00-systemd-conf-imx.rules" \
       "$ROOTFS/etc/udhcpc.d/50default"
    cat "$ROOTFS/etc/hwrevision"
    cat "$ROOTFS/etc/sw-versions"
    cat "$ROOTFS/etc/swupdate.cfg"
    cat "$ROOTFS/etc/board_part_info.conf"
    cat "$ROOTFS/lib/systemd/system/learn-swupdate.service" \
        "$ROOTFS/usr/lib/systemd/system/learn-swupdate.service" 2>/dev/null
    cat "$ROOTFS/lib/systemd/system/fac-burn-learn.service" \
        "$ROOTFS/usr/lib/systemd/system/fac-burn-learn.service" 2>/dev/null
    grep -n 'metric\|SBIN_DIR\|sbin' "$ROOTFS/etc/udhcpc.d/50default" || true
    cat "$ROOTFS/etc/learn-swupdate.sh" | grep -n 'board_part_info\|99-learn'
    ls "$ROOTFS/root/fac-burn-learn.sh" "$ROOTFS/root/mfgimage" 2>/dev/null
    ls "$ROOTFS/usr/bin/autorun.sh" "$ROOTFS/usr/bin/learn_lvgl" \
       "$ROOTFS/usr/bin/uart_test" "$ROOTFS/usr/bin/watchdog_test" \
       "$ROOTFS/etc/learn_test/learn_audio_play" \
       "$ROOTFS/usr/share/learn/Music/song.mp3"

    # WiFi：auto-wifi 已不采用，不应存在；标准 wifi 用户态工具应存在
    ls "$ROOTFS/usr/sbin/wpa_supplicant" "$ROOTFS/usr/sbin/iw" \
       "$ROOTFS/usr/lib/firmware/regulatory.db"
    find "$ROOTFS" \( -name 'ifup_wifi_*' -o -name 'learn_hostapd.conf' \
        -o -name 'learn_udhcpd.conf' -o -name 'auto-wifi*' \) 2>/dev/null
    ls -l "$ROOTFS/etc/wpa_supplicant/wpa_supplicant-wlan0.conf" \
       "$ROOTFS/etc/systemd/network/25-wlan0.network" \
       "$ROOTFS/usr/lib/systemd/system/learn-wifi-regdom.service" \
       "$ROOTFS/etc/systemd/system/multi-user.target.wants/wpa_supplicant@wlan0.service" \
       "$ROOTFS/etc/systemd/system/multi-user.target.wants/learn-wifi-regdom.service"
    cat "$ROOTFS/etc/wpa_supplicant/wpa_supplicant-wlan0.conf"
    # 已按 4.1.5.3 启用 WiFi 驱动时还应存在 8733bu.ko：
    find "$ROOTFS" -name '8733bu.ko'

期望：
    /etc/hwrevision 内容为 `imx93-11x11-lpddr4x-evk-learn 1.0`；
    /etc/sw-versions 三行 bootloader/rootfs/imx-boot 1.0；
    /etc/swupdate.cfg 是 learn 版本（public-key-file、loglevel=4、syslog=true、
    no-reinstalling="1.0"）；
    /etc/board_part_info.conf 四行 EMMC_DEV=2/SD_DEV=1/ROOTFS_A_PART=2/
    ROOTFS_B_PART=4；
    50default 为官方默认脚本，不含自定义 eth/wlan0/ppp0 metric case，
    且无字面量 /SBIN_DIR/；路由优先级由 systemd-networkd 的
    80-wired.network（10）和 25-wlan0.network（20）管理；
    learn-swupdate.sh 引用 /etc/board_part_info.conf 和
    99-learn-swupdate.conf；
    /etc/udev/rules.d/00-systemd-conf-imx.rules 存在并包含 /dev/input/touchscreen0
    对应的 SYMLINK 规则（由 systemd-conf 提供）；
    legacy myir 名称的运行时文件不存在（myir-swupdate.sh、
    myir_lvgl 等）；ppp-quectel 未采用，不存在
    /etc/ppp/peers/quectel-dial 和 /etc/ppp/chatscripts/quectel-chat-*；
    auto-wifi 相关文件 ifup_wifi_ap/ifup_wifi_sta、learn_hostapd.conf、
    learn_udhcpd.conf 不存在；wpa_supplicant、iw、regulatory.db 存在；
    wifi-config-learn 的文件存在，其中 25-wlan0.network 权限 0644，
    wpa_supplicant-wlan0.conf 权限 0600，内容为默认 ssid="name"、
    psk="password"（或在 local.conf 中覆盖后的值）；regdom 服务中的
    country code 为默认 CN（或覆盖后的值）；两个 multi-user.target.wants
    链接存在；
    已启用 WiFi 驱动时 8733bu.ko 位于
    /usr/lib/modules/<内核版本>/kernel/drivers/staging/rtl8733bu/。

#### 7.3.3 上板检查（正常启动 core-image-learn，secure-boot 关闭）


    cat /proc/device-tree/model
    cat /proc/cmdline
    fw_printenv
    cat /etc/hwrevision
    systemctl status learn-swupdate.service
    cat /etc/swupdate/conf.d/99-learn-swupdate.conf
    ls /dev/mmcblk0p*
    cat /etc/fw_env.config
    systemctl show | grep -i watchdog
    timedatectl
    cat /etc/systemd/timesyncd.conf.d/10-learn-ntp.conf
    cat /etc/udev/rules.d/00-systemd-conf-imx.rules
    ls -l /dev/input/touchscreen0   # 仅当板上有触摸屏设备时存在
    # 功能测试（按镜像实际软件）：
    /etc/learn_test/learn_audio_play
    /etc/learn_test/learn_camera_preview
    uart_test --help
    watchdog_test --help
    learn_lvgl   # 若有显示环境
    # WiFi（仅在按 4.1.5.3 移植 rtl8733bu 驱动后执行）
    cat /sys/bus/usb/devices/*/idVendor
    cat /sys/bus/usb/devices/*/idProduct   # 应包含 0bda 和 b733
    dmesg | grep -Ei '8733|rtl|wlan'
    modprobe 8733bu        # 如未自动加载
    iw dev                 # 期望出现 wlan0
    ip link

    烧录镜像 core-image-burn-learn 上板时注意：它会自动运行
    fac-burn-learn.service 烧写 eMMC，不要用普通测试板随意启动该镜像。

### 7.4 官方升级 / rebase 维护


#### 7.4.1 基线和 remote


先在 learn 的两个工作仓库确认当前 remote 和提交：

    cd ~/project/learn/sources/meta-imx
    git remote -v
    git log --oneline -5
    git tag -l 'rel_imx_*' | tail

    cd ~/project/learn/sources/meta-freescale
    git remote -v
    git log --oneline -5

我们需要官方 remote 用来拉新 tag/提交：
    meta-imx 官方仓库：https://github.com/nxp-imx/meta-imx.git
    meta-freescale 官方仓库：https://github.com/Freescale/meta-freescale.git

如果 git remote -v 里没有对应 remote，按下面添加（已有则不要重复添加）：

    cd ~/project/learn/sources/meta-imx
    git remote add nxp https://github.com/nxp-imx/meta-imx.git
    git fetch nxp --tags

    cd ~/project/learn/sources/meta-freescale
    git remote add community https://github.com/Freescale/meta-freescale.git
    git fetch community

命名约定：本文用 nxp 指 meta-imx 官方 remote，community 指
meta-freescale 官方 remote；origin 是你的 fork（fourworld/...），
rebase 后的新提交要 push 到 origin 的 -learn 分支。

#### 7.4.2 rebase 到新官方版本


升级前先在两个仓库各打一个本地备份分支：

    cd ~/project/learn/sources/meta-imx
    git switch walnascar-6.12.49-2.2.0-learn
    git branch -f learn-before-upgrade HEAD
    git fetch nxp --tags

    cd ~/project/learn/sources/meta-freescale
    git switch walnascar-learn
    git branch -f learn-before-upgrade HEAD
    git fetch community

假设新 meta-imx 官方 tag 是 rel_imx_<新版本>（例如 rel_imx_6.12.xx_2.2.1），
新 meta-freescale 官方提交是 <new-meta-freescale-revision>（从新 manifest
或官方 release 拿到），执行：

    cd ~/project/learn/sources/meta-imx
    git switch walnascar-6.12.49-2.2.0-learn
    git rebase --onto rel_imx_<新版本> rel_imx_6.12.49_2.2.0

    cd ~/project/learn/sources/meta-freescale
    git switch walnascar-learn
    git rebase --onto <new-meta-freescale-revision> \
        3d2781ad200846183ee3f3391f49512d0ef1b529

rebase 后核对每个 learn 提交是否完整保留、有没有意外改变：

    cd ~/project/learn/sources/meta-imx
    git range-diff rel_imx_6.12.49_2.2.0..learn-before-upgrade \
        rel_imx_<新版本>..walnascar-6.12.49-2.2.0-learn
    git log --oneline rel_imx_<新版本>..HEAD

    cd ~/project/learn/sources/meta-freescale
    git range-diff 3d2781ad200846183ee3f3391f49512d0ef1b529..learn-before-upgrade \
        <new-meta-freescale-revision>..walnascar-learn

如果 rebase 冲突，只允许修改 meta-learn/ 内新增文件或 machine 新文件；
遇到官方原文件冲突时，先 `git checkout --ours <官方文件>` 保持官方新版，
再把我们需要的行为写进 meta-learn 的新增文件/append。

rebase 完成并验证后，把重写后的分支推到你的 fork：

    cd ~/project/learn/sources/meta-imx
    git push --force-with-lease fourworld_dev walnascar-6.12.49-2.2.0-learn

    cd ~/project/learn/sources/meta-freescale
    git push --force-with-lease fourworld_dev walnascar-learn

注意：--force-with-lease 只用于你自己的 fork 上的 -learn 分支，绝不要推到
官方 nxp/community 上游。

#### 7.4.3 更新 manifest 和 build-learn


  1) 如果新官方 release 带来其他 project（poky、meta-openembedded、
     meta-arm、meta-swupdate 等）的新 revision，或 meta-imx/meta-freescale
     的路径/分支名有变化：在 hub/imx-manifest 的
     imx-6.12.49-2.2.0_learn.xml 中修改对应 project，然后 commit + push
     imx-linux-walnascar 分支；仅 meta-imx/meta-freescale 自身 rebase 到
     新官方基线时，project 的 path/remote/branch 名没变，manifest 不需要
     为此改动（分支 revision 会自动跟随新提交）。
  2) 在 learn 执行：
           cd ~/project/learn
           repo init -u git@github.com:fourworld/imx-manifest.git \
               -b imx-linux-walnascar -m imx-6.12.49-2.2.0_learn.xml
           repo sync -j4
     把其他 project 更新到新 manifest 指定的版本；确认
     learn/sources/meta-imx、learn/sources/meta-freescale 仍在对应 -learn
     分支且包含刚 push 的提交。
  3) 重新执行 2.4 的 setup 脚本生成/更新 build-learn/conf/bblayers.conf
     （脚本使用 learn 工作区相对路径，不需要修改工作区路径）：
           cd ~/project/learn
           EULA=1 DISTRO=fsl-imx-xwayland \
           MACHINE=imx93-11x11-lpddr4x-evk-learn \
           source sources/meta-imx/tools/imx-setup-release-learn.sh -b build-learn
  4) 重新执行 7.1、7.2 的全部验证，然后重新构建两个镜像：
           cd ~/project/learn
           . setup-environment build-learn
           bitbake core-image-learn core-image-burn-learn
     如果官方 recipe 升级后 sstate 不匹配，先对相关 recipe 执行
     `bitbake -c cleansstate <recipe>` 再构建。
  5) 如果使用固定 SHA 的 pinned manifest，升级完成后在 learn 执行
     `repo manifest -r -o .../imx-6.12.49-2.2.0_learn_pinned.xml`，
     commit + push manifest 仓库，并在 learn 重新 repo init -m pinned 文件。

#### 7.4.4 官方升级后的高频检查项


    - kernel/U-Boot 源码 fork（4.1.3 / 4.2.3 创建并修改）：
      MYIR-Dev 上游有新提交时，先在你的 fork 分支合并/摘取新提交，再重新
      确认 4.1.3 / 4.2.3 的 DTS/defconfig 改名与 Makefile 修改仍完整；
      push 后把新的 git rev-parse HEAD 写回 4.1/4.2 的 SRCREV，并验证
      bitbake -e virtual/kernel、u-boot-imx、u-boot-imx-tools 的地址与提交号。
    - machine include/board conf 变量：
      KERNEL_DEVICETREE_BASENAME、KERNEL_DEVICETREE、UBOOT_CONFIG_BASENAME、
      UBOOT_CONFIG、IMXBOOT_TARGETS、MACHINE_FEATURES/MACHINE_FIRMWARE；
      用 bitbake -e 确认 3.2/3.3 的覆盖仍生效。
    - linux-imx recipe：
      官方是否仍对 IMX_KERNEL_CONFIG_AARCH64 强赋值（若是，内核 append
      必须保留）；LINUX_IMX_SRC/SRCBRANCH/SRCREV/SRC_URI 结构；
      官方 recipe 文件名版本（linux-imx_6.12.bbappend 是否匹配新名字）。
    - u-boot-imx 与 u-boot-imx-tools：
      common inc 是否仍被两个 recipe require；UBOOT_SRC/SRCBRANCH/SRCREV
      是否仍为 `?=`/`=` 形式；bbappend 文件名 `u-boot-imx_%.bbappend`、
      `u-boot-imx-tools_%.bbappend` 是否仍匹配；u-boot-configure 是否仍
      通过 find_cfgs 处理 SRC_URI 里的 *.cfg。
    - imx-boot recipe：
      do_compile 循环、变量名 UBOOT_CONFIG_EXTRA/BOOT_CONFIG_MACHINE_EXTRA、
      BOOT_STAGING、ATF_MACHINE_NAME、SECO_FIRMWARE_NAME、IMXBOOT_TARGETS；
      do_deploy 输出目录；iMX93/soc.mak 的 KERNEL_DTB 默认名和 flash_kernel
      目标；我们的 do_compile:append 是否还能覆盖所有 type/target；
      CSF 模板里的文件名/偏移是否与当前 imx-mkimage 一致。
    - udev-extraconf：poky 的 recipe 路径/SRC_URI/mount.sh 安装路径、
      UNPACKDIR 用法是否变化；我们的 mount.sh 是否需要同步上游改动。
    - busybox：本项目不创建 busybox append；如升级后检查官方 recipe
      仍安装 /etc/udhcpc.d/50default 即可，不再需要维护自定义 metric 脚本。
    - psplash：SPLASH_IMAGES 机制是否变化；如启用 4.6 的可选背景色 patch，
      检查 psplash-colors.h 中的 PSPLASH_BACKGROUND_COLOR 是否变化，并按
      4.6.3 重新生成 patch。
    - systemd：systemd_unitdir 路径、drop-in 目录读取规则变化；
      systemd-config 安装路径是否仍有效。
    - swupdate：上游 swupdate bbappend 合并方式、defconfig 覆盖机制、
      meta-swupdate-imx 的 append/文件路径变化；重新检查 rootfs 中
      /etc/swupdate.cfg、/etc/swu_public.pem。
    - optee-examples.inc/meta-arm 版本、optee-examples-learn 的 SRCREV/PV；
    - meta-myir 上游源码更新时，kernel/u-boot 源码 SRCREV 和
      DTS/defconfig 改名、defconfig 内容变化，需要同步更新 4.1/4.2/3.4。
    - 新增官方 recipe 可能引入新 license、新依赖、新 QA 检查，按 7.2/7.3
      重新完整验证。

#### 7.4.5 维护原则


    - meta-learn 里文件尽量少、尽量小；不复制官方 recipe；
    - 每次同步官方后先做 `git diff <base>..learn` 确认提交历史中官方原文件
      始终无修改（setup 运行后工作区被 hook_in_layer 删除的同名文件除外）；
    - 源码 patch、自定义 bbappend、私有修正分开小提交，方便 range-diff；
    - 发现 MYIR 缺陷写成单独 learn 修正提交，不塞进官方文件，也不要和
      “首次同步”混在一起；
    - A 文档的逐文件/逐 hunk 分析用于对照每个 learn 文件的来源和原因。

### 7.5 最终提交顺序与后续单独修正


    1) 执行第 7 章 7.1~7.3 的全部验证（零修改验收、BitBake 验证、产物/
       rootfs/上板检查）。
    2) 首次同步验收通过后，再对 5.2.11 第 5) 条的已知遗留问题分别做独立
       提交（每个问题一个提交，不要混入首次同步）：
           - autorun-script
             LICENSE 声明与文本统一；
           - board-info / cst-signing-tools / tools-learn 的
             license 文本整理；
           - learn-swupdate.sh URL/版本号参数化；
           - fac-burn-learn 脚本拼写和双分区检查完善；
           - tools-learn 大音频裁剪；
           - 各私有 shell 脚本 bashism/可移植性整理。

推荐提交历史（每个阶段一个提交，便于后续 rebase 和 range-diff）：

    commit 1  learn: add meta-learn layer and setup-learn script
    commit 2  learn: add imx93-11x11-lpddr4x-evk-learn machine (meta-freescale)
    commit 3  learn: use fork kernel and learn defconfig
    commit 4  learn: use fork u-boot and enable ahab.cfg conditionally
    commit 5  learn: adjust libubootenv default env and testapps packagegroup
    commit 6  learn: add system integration config (systemd/udev/psplash/busybox)
    commit 7  learn: add learn-specific private recipes
    commit 8  learn: add cst signing tools and optee examples learn recipes
    commit 9  learn: add core-image-learn and core-image-burn-learn
    commit 9+ learn: add core-image-terminal-learn console image
    commit 10 learn: add SWUpdate config override and runtime files
    commit 11 learn: add imx-boot signing append
    commit 12+ learn fixes (separate commits)


## 八、常见错误与最终检查清单


### 8.1 常见错误（按发生频率/风险排序）


1) bbappend 文件名写成 xxx-learn.bbappend
    症状：bitbake -e / show-appends 看不到追加，构建仍是官方默认配置。
    原因：bbappend 必须匹配官方 recipe 文件名/PN，例如 linux-imx_6.12.bbappend、
          u-boot-imx_%.bbappend、u-boot-imx-tools_%.bbappend、psplash_git.bbappend。
    处理：改成匹配官方的文件名；bbappend 是唯一不能加 -learn 的文件类型。

2) 改了官方原文件，或没分清 git diff 与 git status
    症状：git diff base..HEAD 出现 M/D；或以为没改但 git status 显示 M；
          或提交前 git diff 看不到 ?? 的新文件。
    处理：官方文件恢复基线（7.1.4），改写进 meta-learn 的 append/recipe；
          验收同时看 git status --short、git diff --name-status、git diff --summary。
          另外：运行 setup 后 meta-freescale 工作区出现
          imx95-19x19-verdin.conf / include/imx95-evk.inc 两行 D 是 NXP
          官方 hook_in_layer 的预期行为，不要提交；只有提交历史
          git diff base..HEAD 出现 M/D 才是需要修复的问题。

3) 把 MYIR 整个 recipes-myir 复制进 meta-learn
    症状：文件庞大、旧名字残留、与 1.2 命名规则冲突。
    处理：按第五章只创建必要的私有 recipe 和 files/ 文件；按 1.2 命名规则和
          1.3 布局。

4) BBLAYERS 混入 hub/旧 imx 工作区或 meta-myir
    症状：collection 重复（fsl-bsp-release / fsl-sdk-release / freescale-layer）、
          recipe 来源不确定、旧 machine 或旧工作区层混入。
    处理：BBLAYERS 只使用 learn 工作区路径：
              ${BSPDIR}/sources/meta-imx/meta-imx-bsp 等四个官方子层
              ${BSPDIR}/sources/meta-imx/meta-learn
              ${BSPDIR}/sources/meta-freescale
          不要加入 ~/project/hub/meta-imx、hub/meta-freescale、
          ~/project/imx/sources/meta-imx 或 meta-freescale、meta-myir；
          用 bitbake-layers show-layers 核对所有路径都在
          ~/project/learn/sources/ 下。

5) 用 myir-setup-release.sh 或官方 imx-setup-release.sh 生成 build-learn
    症状：前者会 hook_in_layer meta-myir（与 meta-imx 的 collection 冲突）；
          后者加入官方 meta-imx 四个子层但没有 meta-learn，默认 MACHINE 和
          build 目录也不是 learn 的。
    处理：只用 learn/sources/meta-imx/tools/imx-setup-release-learn.sh，
          它以官方脚本为模板并保留官方 hook_in_layer（因此同样会按 NXP
          行为删除 meta-freescale 中两个同名文件，这是预期行为），额外加入
          meta-learn 与 swupdate 条件层；以 source 方式在 ~/project/learn 下运行，
          并显式传入 MACHINE/DISTRO/build 目录：
              cd ~/project/learn
              EULA=1 DISTRO=fsl-imx-xwayland \
              MACHINE=imx93-11x11-lpddr4x-evk-learn \
              source sources/meta-imx/tools/imx-setup-release-learn.sh -b build-learn

6) setup-learn 脚本执行方式或备份行为不对
    症状：报找不到文件，或 bitbake 不在 build-learn，或重复运行后手工修改的
          local.conf/bblayers.conf 丢失。
    处理：
        - 必须在 ~/project/learn 下以 source 方式执行，不要用 sh/./ 执行；
        - 脚本沿用官方写法：调用 setup-environment 前使用 CWD 设置
          FSL_EULA_FILE/META_FSL_BSP_RELEASE，调用后使用 BUILD_DIR=. 和
          conf/、../sources/... 相对路径；
        - 脚本按官方逻辑首次保存 local.conf.org/bblayers.conf.org，之后每次
          先恢复 .org 再重新追加；手工配置请写到 conf/site.conf 或自行备份。

7) 忘了把 meta-learn 加进 BBLAYERS，或 layer.conf 依赖写错
    症状：recipe/append 不可见、optee-examples-learn 找不到 include。
    处理：BBLAYERS 包含 learn/sources/meta-imx/meta-learn；layer.conf 中
          LAYERDEPENDS_meta-learn = "core freescale-layer fsl-bsp-release
          fsl-sdk-release meta-arm"；不要把 swupdate/meta-swupdate-ad 写进
          LAYERDEPENDS。

8) MACHINE 改名后残留旧名字
    检查并替换的位置：
        fw_env.config.${MACHINE} 实际文件名
        tools/files/imx93-11x11-lpddr4x-evk-learn/
        burn_emmc_imx93-11x11-lpddr4x-evk-learn*.sh
        /etc/hwrevision 内容（recipe 自动用 ${MACHINE} 生成）
        .swu 的 hardware-compatibility 字段
        文档/脚本/注释中的旧 MACHINE 引用
    特别注意：imx-boot 签名脚本的 suffix 必须用
    KERNEL_DEVICETREE_BASENAME，不得用 ${MACHINE} 推导。

9) Kernel/U-Boot 源码文件名没和 machine 变量对齐
    症状：do_configure/do_compile 找不到 dts/defconfig。
    处理：按 4.1.3 / 4.2.3 完成源码侧改名并更新 Makefile/include；machine 变量
          KERNEL_DEVICETREE 前缀 freescale/ 必须和源码路径一致。

10) 只写了 machine conf 的 IMX_KERNEL_CONFIG_AARCH64，没在 linux append 里覆盖
    症状：bitbake -e 显示 IMX_KERNEL_CONFIG_AARCH64 仍是 imx_v8_defconfig，
          编译用错 defconfig。
    原因：官方 linux-imx_6.12.bb 里是强赋值 = "imx_v8_defconfig"，覆盖了
          machine conf。
    处理：保留 4.1 的 linux-imx_6.12.bbappend 中的强赋值。

11) 只写了 u-boot-imx_%.bbappend，漏了 u-boot-imx-tools_%.bbappend
    症状：u-boot-imx 用 MYIR 仓库，但 u-boot-imx-tools/native 仍从 nxp-imx
          官方仓库构建；版本/工具行为可能与 U-Boot 源不一致。
    处理：两个 append 都写，且 UBOOT_SRC/SRCBRANCH/SRCREV 三行一致。

12) require recipe 或镜像变量覆盖不生效
    症状：报找不到 recipes-fsl/images/imx-image-core.bb，或 IMAGE_BASENAME
          仍是 imx-image-core，或 IMAGE_INSTALL 仍有 docker/imx-test。
    处理：
        - 确认 meta-imx-sdk 在 BBLAYERS 且路径是 learn/sources/meta-imx/meta-imx-sdk；
        - 确认 core-image-learn.bb 中在 require 之后设置
          DOCKER:mx9-nxp-bsp = "" 和 IMAGE_INSTALL:remove = "imx-test"；
        - 用 bitbake -e core-image-learn 检查 ^IMAGE_BASENAME=、^DOCKER=、
          ^IMAGE_INSTALL= 最终值；
        - 若变量被其他 append 改回，在 show-appends 中查来源并在 append 中
          用更具体 override 覆盖。

13) package 名没同步 -learn 导致 Nothing PROVIDES
    典型：
        optee-examples-learn 误写成 optee-examples（会覆盖 meta-arm 官方 recipe）；
        uboot-env / board-info / autorun-script / systemd-config
        误写成带 -learn 的旧名；
        auto-wifi、ppp-quectel 已不采用，不应作为包名出现在
        IMAGE_INSTALL/rootfs；
        lvgl-learn 误写成 lvgl-demo-learn；cst-signing-tools 误写成
        cst-signing-tools-learn；test-function-learn / tools-learn 误写成
        test-function / tools。
    处理：严格按 1.2 命名规则和第五章（5.1/5.2/5.2.11）同步 recipe
          文件名/PN、IMAGE_INSTALL、RDEPENDS。

14) systemd-config 的 drop-in 没生效
    检查：
        - bitbake -e core-image-learn 的 IMAGE_INSTALL 含 systemd-config；
        - recipe FILES 正确包含两个文件（10-learn-watchdog.conf、10-learn-ntp.conf）；
        - 镜像中路径为 /etc/systemd/system.conf.d/10-learn-watchdog.conf、
          /etc/systemd/timesyncd.conf.d/10-learn-ntp.conf；
        - 触摸屏符号链接规则来自官方 systemd-conf 的
          /etc/udev/rules.d/00-systemd-conf-imx.rules（不是 learn recipe）；
        - systemd-timesyncd 服务启用（发行版配置决定）。

15) udev mount.sh 没替换成功或权限不对
    检查：
        - bitbake-layers show-appends | grep udev-extraconf 有 meta-learn；
        - bitbake -e udev-extraconf 的 FILESEXTRAPATHS 包含
          meta-learn/recipes-core/udev/udev-extraconf；
        - 文件路径 meta-learn/recipes-core/udev/udev-extraconf/mount.sh
          权限 0755；
        - bitbake -c unpack -f udev-extraconf 后 grep 到过滤函数；
        - 不要写 SRC_URI:remove = "file://mount.sh"。

16) psplash 自定义 logo/背景没生效
    检查：
        - 是否已按 4.6 创建 psplash_git.bbappend 和 learn_logo.png（未创建时
          psplash 仍使用官方默认 logo，这是正常现象）；
        - bitbake -e psplash 的 ^SPLASH_IMAGES= 为
          file://learn_logo.png;outsuffix=default；
        - FILESEXTRAPATHS 指向 meta-learn/recipes-core/psplash/files，且该目录
          下存在 learn_logo.png；
        - file 检查 learn_logo.png 为 PNG（推荐 8-bit/color RGBA）；
        - 如启用方案 B 背景色 patch：SRC_URI 含 patch，
          bitbake -c patch -f psplash 后 psplash-colors.h 是 0x0,0x0,0x0；
        - 如使用方案 A/C，未启用背景色 patch 时背景色保持默认
          0xec,0xec,0xe1，这是预期行为；
        - 文件名与 bbappend 中一致（learn_logo.png）。

17) busybox 中出现自定义 metric 或 /SBIN_DIR 残留
    原因：历史版本曾通过 busybox_%.bbappend 覆盖 simple-learn.script。
    处理：该 append/files 已按 4.7 删除；rootfs 应保持官方 busybox 的
          /etc/udhcpc.d/50default，不含自定义 metric case 和字面量
          /SBIN_DIR/；路由优先级由 systemd-networkd 的 RouteMetric 管理。

18) SWUpdate 最终配置仍是 NXP/MYIR 版本
    症状：/etc/swupdate.cfg 只有两行 NXP 内容；公钥不对；defconfig 不对。
    检查：
        - show-appends 中 meta-swupdate-imx 和 meta-learn 的 swupdate append
          都存在；
        - bitbake -e swupdate FILESEXTRAPATHS 开头为 meta-learn/.../swupdate/swupdate；
        - bitbake -c unpack -f swupdate 后 sources-unpack/defconfig 与 meta-learn
          下 defconfig diff 为空；
        - rootfs /etc/swupdate.cfg 是 learn 的 8 行版本；
        - do_install:append 里路径必须是 ${UNPACKDIR}/learn-...（不是 WORKDIR）。
          MYIR 旧风格用 ${WORKDIR}/sources-unpack，在当前 walnascar 也对应
          UNPACKDIR，但统一用 ${UNPACKDIR} 更清晰。

19) hwrevision / .swu 不匹配
    症状：SWUpdate 报 hardware compatibility 失败。
    原因：MACHINE 改名后 /etc/hwrevision 内容变为新字符串，而现有 .swu
          打包时的 hardware-compatibility 还是旧字符串。
    处理：重新打包 .swu，把 hardware-compatibility 更新为
          imx93-11x11-lpddr4x-evk-learn（或与 /etc/hwrevision 第一列一致）；
          /etc/sw-versions 的版本号与 .swu 匹配（no-reinstalling="1.0"）。

20) secure-boot 默认打开，或 cst 缺失静默通过
    处理：
        - machine conf 中 #DISTRO_FEATURES:append = " secure-boot" 保持注释；
        - 测试时临时在 local.conf 打开，测完删除并 cleansstate；
        - imx-boot append 在 cst 不存在时 bbfatal，不能静默产出未签名镜像；
        - 测试构建后确认 4 个 os_cntr_signed*.bin 和 3 个 target 的
          imx-boot-...-flash_singleboot* 都存在。

21) imx-boot 签名失败或产物不对
    检查：
        - cst-signing-tools 的 S = ${UNPACKDIR}/crts-key 与部署目录
          cst-signing-learn；tar 顶层目录是 crts-key/；
        - bitbake -e imx-boot 的 CST_SIGN_DIR、KERNEL_DEVICETREE、
          KERNEL_DEVICETREE_BASENAME、SECO_FIRMWARE_NAME、ATF_MACHINE_NAME、
          DDR_FIRMWARE_NAME 均正确；
        - do_compile:append 在 secure-boot=1 时确实执行（log.do_compile 中
          有 cst 输出）；
        - 若官方升级改了 imx-mkimage 的变量名/目标名，按 7.4.4 同步更新
          append 和 CSF 模板；
        - 不要把 fix 写回官方 imx-boot_1.0.bb。

22) fac-burn-learn 找不到 rootfs / 脚本 / service
    检查：
        - core-image-learn.bb 已存在且 IMAGE_FSTYPES 含 ext4；
        - fac-burn-learn ROOTFS_IMAGE="core-image-learn"、BURN_SCRIPT 与
          files/home/root/ 下文件名一致；
        - DUAL_ROOTFS 设置与存在的脚本匹配（默认空 -> 单分区脚本）；
        - ROOT_HOME 在 systemd distro 下是 /root；
        - service ExecStart=/root/fac-burn-learn.sh 与 do_install 安装名一致；
        - 构建 core-image-burn-learn 会自动触发 core-image-learn 的 rootfs。

23) 私有 recipe 的 SRC_URI 文件找不到或 UNPACKDIR 路径不对
    原因：没有用 files/ 子目录 + FILESEXTRAPATHS，或 S 未设为
          ${UNPACKDIR}/${BP}，或文件路径大小写不一致。
    处理：照第五章每个 recipe 的 files/ 布局和 S = "${UNPACKDIR}/${BP}"；
          SRC_URI 中 file:// 后路径必须与 files/ 下相对路径一致；
          `file://xxx;subdir=${BP}` 解到 ${UNPACKDIR}/${BP}/xxx，
          `file://xxx` 解到 ${UNPACKDIR}/xxx（注意 swupdate 的 learn-* 和
          board-info 的 files 都用了 subdir=${BP}）。

24) 文件模式、大文件、私钥、license 问题
    - 新 recipe/配置/patch 源文件默认 0644；需要执行权限的脚本 0755；
    cd ~/project/learn
      chmod 用 git update-index --chmod 或在文件系统改后提交；
      验收 git diff --summary 不应出现已有官方文件的 mode change。
    - learn-crts-key.tar.gz 含私钥和 key_pass.txt，不能推送到公开远端；
      量产换自己的 NXP CST PKI（量产另章说明，学习流程不涉及 fuse/OTP
      烧写）。
    - tools-learn 含约 17MB 音频文件；生产裁剪作为后续提交。
    - autorun/board-info/cst/tools-learn 的 LICENSE 声明与文本
      不一致，按 5.2.11 作为单独修正提交。

25) 官方升级后 append/recipe 失效
    原因：recipe 版本改名（linux-imx_6.12.bb 变成新名字）、变量改名、
          build 目录结构变化、补丁不再适用。
    处理：按 7.4.2/7.4.4 检查 bbappend 文件名匹配、bitbake -e 和 rebase；
          每次升级后用 range-diff 核对所有 learn 提交。

26) manifest 已改但 learn 的 repo sync 还是旧版本/旧 manifest
    原因：只改了 hub/imx-manifest 工作区，没有 commit + push 到 origin；
          learn/.repo/manifests 来自远端 clone，不是直接读 hub 工作区。
    处理：
        - 在 ~/project/hub/imx-manifest 上 git add/commit/push
          imx-linux-walnascar 分支；
        - 在 ~/project/learn 重新执行 repo init -m
          imx-6.12.49-2.2.0_learn.xml，再 repo sync -j4；
        - 用 git -C sources/meta-imx log --oneline -1 核对是否为新提交。

27) manifest revision 写分支名但 repo sync 找不到分支/拉到旧提交
    原因：fork 上还没有该分支，或本地新提交没有 push。
    处理：
        - 先在 hub/meta-imx、hub/meta-freescale（前期）或 learn/sources
          （后续）确保对应 -learn 分支存在并 push 到 origin；
        - 确认 manifest 中 remote+name 指向你的 fork；
        - 再在 learn 执行 repo init + repo sync，并检查
          `git -C sources/meta-imx branch -vv` 和 `git log -1`。

28) hub 和 learn 两边都改，提交分叉
    原因：2.0 之后仍修改 hub 副本，而 manifest 指向 fork，构建使用的是
          learn/sources 里的提交。
    处理：2.0 repo sync 完成后，只修改 learn/sources/meta-imx 和
          learn/sources/meta-freescale；hub 副本保持只读备份；
          把误改到 hub 的内容移植到 learn/sources 后提交推送。

29) repo sync 后处于 detached HEAD，直接提交或 push 失败
    症状：git branch --show-current 为空；git push 报没有当前分支。
    处理：先 git branch -a 查看分支；按 2.0.4 切回/创建跟踪 fourworld_dev 的
          -learn 分支（git switch ... 或 git switch -c ... --track fourworld_dev/...），
          再提交并 git push -u fourworld_dev <分支>；避免在 detached HEAD 上直接改。

30) 把含私钥的 learn-crts-key.tar.gz 提交/推送到公开 fork
    检查：
        git -C ~/project/learn/sources/meta-imx ls-files | grep learn-crts-key
        git -C ~/project/learn/sources/meta-imx status --short | grep learn-crts-key
    处理：
        - 尚未 push：按 6.5.2 把它加入 .git/info/exclude，执行
          `git rm --cached meta-learn/recipes-bsp/cst-signing-tools/files/learn-crts-key.tar.gz`，
          重新提交；确认 git status 不再显示它；
        - 已经 push：视为私钥泄露，立即更换/重新生成签名密钥（PKI），
          并使用 git filter-repo/BFG 清理历史后强推；通知所有已 clone 的使用者。

31) WiFi 模块识别或驱动方案错误
    典型：
        - 把 FG6131EUXX-00 只按资料写成 RTL8731BU 后找驱动，或看到
          rtw88_8821cu 支持 0bda:8731 就认为支持本模块；
        - 板端实际枚举为 0bda:b733（RTL8733BU），主线没有驱动；
        - 只复制 MYIR auto-wifi 脚本，却没有移植内核 rtl8733bu。
    处理：
        - 上板执行 cat /sys/bus/usb/devices/*/idVendor 和 idProduct 确认
          VID/PID；
        - 按 4.1.5.3 在 linux-imx fork 加入 drivers/staging/rtl8733bu，
          启用 CONFIG_RTL8733BU=m、CONFIG_CFG80211=y、
          CONFIG_MAC80211=y、CONFIG_CFG80211_WEXT=y，并按需处理固件；
        - 用户态使用 wifi-config-learn（systemd-networkd + wpa_supplicant
          默认模板，SSID=name / password=password），不使用 MYIR auto-wifi；
          确认 8733bu.ko 加载后出现 wlan0。

### 8.2 最终检查清单


    [ ] hub/meta-imx 的 walnascar-6.12.49-2.2.0-learn 已 push 到 fork
    [ ] hub/meta-freescale 的 walnascar-learn 已 push 到 fork
    [ ] hub/imx-manifest 的 _learn.xml 已改为 fork remote + 分支名 revision
        并 commit + push 到 origin
    [ ] 在 ~/project/learn 执行 repo sync 成功；
        sources/meta-imx、sources/meta-freescale 在正确 -learn 分支
    [ ] 2.0 之后只修改 learn/sources 下的两个仓库，hub 未再修改
    [ ] learn/sources/meta-freescale 只有 2 个新增 machine 文件，无 M/D/mode change
    [ ] learn/sources/meta-imx 官方四个子层无 M/D；变更只在 meta-learn/ 和
        tools/imx-setup-release-learn.sh
    [ ] meta-learn 在 BBLAYERS 中，priority 10，collection 唯一
    [ ] BBLAYERS 全部在 learn/sources 下；不含 hub 路径、旧 imx 路径或 meta-myir
    [ ] setup-learn 脚本在 ~/project/learn 下以 source 方式运行成功，
        build-learn 目录生成
    [ ] learn/sources 两个仓库的新增提交已 commit 并 push 到 fork
    [ ] MACHINE=imx93-11x11-lpddr4x-evk-learn
    [ ] 新 machine include/conf 按官方文件 require 复用，覆盖变量完整
    [ ] Kernel/U-Boot 源码 fork 已按 4.1.3 / 4.2.3 创建、改名、commit 并 push；
        SRCREV 为实际推送提交号
    [ ] Kernel DTS/defconfig 和 U-Boot defconfig/DTS 已按 4.1.3/4.2.3 从 NXP 模板复制并合入差异/改名
    [ ] linux-imx 6.12 append 覆盖你的 kernel fork URL/分支/SRCREV/defconfig
    [ ] u-boot-imx 和 u-boot-imx-tools 两个 append 都覆盖你的 U-Boot fork 源；
        secure-boot 条件加入 ahab.cfg
    [ ] libubootenv append 的 EXTRA_OECMAKE 生效，默认 env 路径为
        /etc/u-boot-imx-initial-env（不再使用 patch 文件）
    [ ] meta-learn 不再包含 packagegroup-core-tools-testapps.bbappend，
        恢复 NXP 官方 packagegroup 行为；当前镜像不安装 connman*
    [ ] systemd-config、udev mount.sh、busybox 配置已验证；
        psplash 自定义 logo（启用 4.6 时）已验证，未使用 MYIR 品牌素材
    [ ] swupdate defconfig 覆盖和 /etc/swupdate.cfg、/etc/swu_public.pem 已核对
    [ ] （可选，仅安全启动；跳过 6.6 时不检查）imx-boot 签名 append 默认关闭；
        未跳过时开启测试可生成 4 个 os_cntr_signed*.bin，cst 缺失会 bbfatal
    [ ] （可选，仅安全启动；跳过 6.5 时不检查）cst-signing-tools 部署到
        cst-signing-learn，S=UNPACKDIR/crts-key；启用时 learn-crts-key.tar.gz
        已用 .git/info/exclude 忽略，未进入 git 提交
    [ ] 私有 recipe 按 1.2 新命名规则（autorun-script、board-info、
        uboot-env、systemd-config、lvgl-learn、cst-signing-tools；
        optee-examples-learn、fac-burn-learn、test-function-learn、tools-learn
        保留 -learn），files/ 布局和安装路径一致
    [ ] WiFi：实际枚举 0bda:b733（RTL8733BU），未误认为主线支持；已按
        4.1.5.3 移植 rtl8733bu 并确认 8733bu.ko 加载；
        wifi-config-learn 安装默认模板（name/password/CN，支持 local.conf
        的 LEARN_WIFI_SSID/PSK/COUNTRY/HIDDEN 覆盖；HIDDEN=1 自动加入
        sae_pwe=2、scan_ssid=1、key_mgmt=SAE、ieee80211w=2）、25-wlan0.network、
        regdom 服务并启用 wpa_supplicant@wlan0；未复制/安装 MYIR auto-wifi
        （ifup_wifi_*、learn_hostapd.conf、learn_udhcpd.conf）
    [ ] ppp-quectel 因无硬件模组未采用，recipe 已删除；rootfs 无
        /etc/ppp/peers/quectel-dial、/etc/ppp/chatscripts/quectel-chat-*
    [ ] core-image-learn / core-image-terminal-learn / core-image-burn-learn 成功构建
    [ ] IMAGE_BASENAME 与部署产物为 core-image-learn / core-image-burn-learn
    [ ] rootfs 固定契约文件存在且内容正确；旧 myir 运行时文件名不存在
    [ ] fac-burn-learn 打包/脚本/服务/rootfs 文件名一致
    [ ] 无 myd-lmx9x-11x11 残留于新配置/脚本（lvgl 源仓库 branch 字符串除外，
        并在文档中标注；U-Boot 板级命名已统一为 board/learn/imx93_evk_learn）
    [ ] 文件模式、license、私钥、大文件已评估
    [ ] bitbake -p、bitbake -e、show-layers/show-appends/show-recipes 验证通过
    [ ] 上板基础功能回归通过
    [ ] 已理解 7.4 官方升级/rebase 流程
