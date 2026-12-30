# PT1570-R10-4GE ImageBuilder 打包（pon + daeuniverse honk/doona）

jian108 账号版。源码 `jian108/rtl9617c-immortalwrt@master`（2026-12-30 核查
a7e2a9e4，target taurus/generic，profile youhua_pt1570_r10_4ge）；
honk 用 `daeuniverse/openwrt-packages@main`（固定 dc671431）包定义 +
`daeuniverse/honk@v0.1.0-beta.8` 本体（apk 版本 0.1.0_beta8，doona 由
native-ui 内嵌，无独立 doona 包）。含 PON LuCI 套件
（luci-app-rtl9617c-pon + zh-cn）。

## 用法

1. 一次性：跑 `build-imagebuilder`（默认输入即上述源码/honk，全编约
   1.5–2 小时，产 standalone ImageBuilder 并发布 release
   `imagebuilder-<source_sha>`，artifact 先于严格校验上传）。
2. 之后：跑 `package-image`（默认取最新 IB release，无 release 时回退
   IB artifact），`make image` 组装 pon+honk 固件，校验 manifest 含
   honk 0.1.0_beta8 / honk-geodata / pon LuCI，上传 artifact。约几分钟。

## 注意

- 刷机只用 `*-squashfs-sysupgrade.itb`，recovery.itb 不能当 sysupgrade。
- honk 默认禁用，LuCI 服务 → Honk 里配置启用；doona 面板经 honk /ui
  访问，不要暴露到 WAN。flow offload 首启默认关（overlay）。
- IB 内核固定为产出它的全编内核（BTF 开）；换源码/honk 需重跑第 1 步。
