# ImmortalWrt 25.12 云编译（多型号可选）

GitHub Actions 编译仓库：官方 ImageBuilder 拼固件，SDK 只编官方源没有的
`luci-app-socat`。Run workflow 时在 device 里填型号 profile，
有专属配置的型号读 `devices/<型号>.env`，没有的按默认配置编。
当前型号：CMCC RAX3000M（128M NAND 普通版，profile `cmcc_rax3000m`，
mediatek/filogic）。

## 用法

1. 在 GitHub 新建一个仓库（公共/私有都行，公共的 Actions 免费不限分钟、
   机器 4 核更快；本模板不含任何账号密码），把本目录所有文件推上去
   （含隐藏目录 `.github/`）。
2. `thirdparty.txt` 是第三方插件清单（官方源没有、要用 SDK 编的包，
   目前只有 luci-app-socat，锁定 v20250726）。
3. 仓库页面 Actions → Build ImmortalWrt → Run workflow，
   device 填型号 profile（官方目录 sysupgrade 文件名中间段，
   如 cmcc_rax3000m、asus_tuf-ax6000），target 默认 mediatek/filogic，
   版本默认 25.12.2；勾选 make_release 可同时发 Release。
4. 编完在该次运行页面底部 Artifacts 下载
   `immortalwrt-<版本>-<型号>`，里面是 sysupgrade 固件、manifest 和 sha256。

## 编其他型号

filogic 目录里的型号直接在 Run workflow 的 device 里填 profile 就能编，
不用改仓库（工作流会先校验 profile 存在，拼错会直接报错）。
默认用 `packages.txt` 插件清单——注意小闪存型号（16/32MB）塞不下这么多
插件，编出来可能超分区或直接失败，先看产物大小再刷。
某个型号要专属插件清单时，新建 `devices/<型号>.env`（照
`devices/cmcc_rax3000m.env` 改 TARGET / PROFILE，PACKAGES_FILE 指到
专属清单，不需要第三方包的把 THIRDPARTY 改 0），之后填该型号自动走配置。

## 默认 LAN IP

改 `lan-ip.txt` 里那一行（当前 192.168.5.1；写 `default` 用官方
192.168.1.1）。刷机保留配置时以原配置为准，这个管全新刷机/恢复出厂。

## 改插件

改对应型号的 packages 文件，一行一个包名。官方源有的包直接写名字就行；
官方源没有的包在 `thirdparty.txt` 里加一行（包名、源码仓库、分支、
Makefile 子目录、官方源依赖），工作流会自动用 SDK 编，不用改工作流。

## 预置文件（可选）

把要预置进固件的文件按路由器上的路径放进 `files/`，
例如 `files/etc/uci-defaults/99-custom`。**宽带账号、WiFi 密码、节点订阅
不要放进仓库**，要用就放 GitHub Secrets 在工作流里注入。

## 刷机前检查

- 这是 NAND 版固件，ubi 分区 114MB，先看 sysupgrade.itb 大小是否正常。
- 第一次云编译的固件，先把产物里的 `.manifest` 和当前路由器
  `apk list --installed` 对一遍，确认包没少（尤其中文语言包，
  如缺失就在 packages.txt 里补 `luci-i18n-*-zh-cn`）。
- 刷机保留配置升级即可；出问题用 U-Boot / initramfs recovery 救砖。
