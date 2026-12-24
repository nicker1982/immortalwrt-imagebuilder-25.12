# ImmortalWrt 25.12 云编译（多型号可选）

GitHub Actions 编译仓库（`immortalwrt-imagebuilder-25.12`，与
`immortalwrt-imagebuilder-24.10` 是一对，用法完全一样）：官方
ImageBuilder 拼固件，SDK 只编官方源没有的第三方插件。
Run workflow 时在 device 里填型号 profile，有专属配置的型号读
`devices/<型号>.env`，没有的按默认配置编。

已验证型号：

- CMCC RAX3000M（128M NAND 普通版，profile `cmcc_rax3000m`，
  mediatek/filogic，ubi 分区 114MB）
- x86-64 软路由（device 填 `x86-64`，target x86/64）

## 用法

仓库页面 Actions → Build ImmortalWrt → Run workflow：

- device 填 `cmcc_rax3000m` 或 `x86-64`（其他 filogic 型号填官方
  目录 sysupgrade 文件名中间段，如 `asus_tuf-ax6000`）
- target、version 不用动（默认 25.12.2；有专属配置的型号 target
  以 `devices/<型号>.env` 为准）
- make_release 默认勾选：编译成功自动发 Release，只保留最新 30 个，
  超出的自动删最旧的；不想发 Release 就取消勾选
- 编完在 Releases 下载固件、`.manifest` 和 `sha256sums.txt`；
  该次运行页面底部的 Artifacts 里也有同一份（保留 90 天）

x86-64 只出两种镜像：`generic-squashfs-combined.img.gz`（传统 BIOS，
也是 sysupgrade 用的文件）和 `generic-squashfs-combined-efi.img.gz`
（UEFI）。升级时选和自己启动方式一致的那个。

## 默认 LAN IP

改 `lan-ip.txt` 里那一行（当前 192.168.5.1；写 `default` 用官方
192.168.1.1），只写裸 IP，不要带掩码——25.12 的网络配置是列表带
掩码格式（`add_list network.lan.ipaddr='192.168.5.1/24'`），工作流
会自动拼。刷机保留配置时以原配置为准，这个管全新刷机/恢复出厂。

## 改插件

- 路由器改 `packages.txt`，x86 改 `packages-x86.txt`，一行一个包名，
  `#` 开头注释掉。两个清单要自己保持同步（x86 比路由器少 mediatek 专属的
  `kmod-usb-xhci-mtk`，多腾讯云 DDNS 和 Docker 五件套）。
- 官方源有的包直接写名字就行；官方源没有的包在第三方清单里加一行
  （包名、源码仓库、分支/tag、Makefile 子目录、官方源依赖），
  工作流会自动用 SDK 编，不用改工作流。路由器用 `thirdparty.txt`
  （启用中的只有 luci-app-socat，另有 modem/ndisc6/hypermodem 等注释备用源码行，锁定 v20250726，含中文包），x86 用
  `thirdparty-x86.txt`（socat + luci-app-tencentddns（另有 modem/ndisc6/hypermodem 等注释备用））。
- 从 kenzok8/small-package 取插件只挑单个包目录，**不要整源引入**，
  里面有 base-files、dnsmasq、firewall 等和官方冲突的核心包。

## x86 rootfs 分区大小

改 `devices/x86-64.env` 里的 `ROOTFS_PARTSIZE`（单位 MB，当前 1024），
改完推上去下次编译生效。别低于 400（这套插件未压缩约 306MB，太小
塞不下）；装好的软路由别频繁改这个数，升级时分区大小变了可能要
重刷清配置，定好一个值一直用最省心。

## 编其他型号

filogic 目录里的型号直接在 Run workflow 的 device 里填 profile 就能编，
不用改仓库（工作流会先校验 profile 存在，拼错会直接报错）。
默认用 `packages.txt` 插件清单——注意小闪存型号（16/32MB）塞不下这么多
插件，编出来可能超分区或直接失败，先看产物大小再刷。
某个型号要专属插件清单时，新建 `devices/<型号>.env`（照
`devices/cmcc_rax3000m.env` 改 TARGET / PROFILE，PACKAGES_FILE 指到
专属清单，不需要第三方包的把 THIRDPARTY 改 0），之后填该型号自动走配置。

## 预置文件（可选）

把要预置进固件的文件按路由器上的路径放进 `files/`，
例如 `files/etc/uci-defaults/99-custom`。**宽带账号、WiFi 密码、节点订阅
不要放进仓库**，要用就放 GitHub Secrets 在工作流里注入。

## 刷机前检查

- RAX3000M 是 NAND 版固件，ubi 分区 114MB，先看 sysupgrade.itb
  大小是否正常（当前约 94MB）。
- 第一次云编译的固件，先把产物里的 `.manifest` 和当前路由器
  `apk list --installed` 对一遍，确认包没少（尤其中文语言包，
  如缺失就在 packages.txt 里补 `luci-i18n-*-zh-cn`）。
- 从 24.10 升 25.12 是跨大版本（内核 6.6 → 6.12，包管理 opkg →
  apk，网络配置格式也变了）：刷之前先在 LuCI 里备份一份配置，
  刷完检查 PassWall 分流还正不正常、LAN IP 是不是 192.168.5.1。
  出问题用 U-Boot / initramfs recovery 救砖。
