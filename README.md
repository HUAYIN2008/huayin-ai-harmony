# OpenWebUI-HarmonyOS

把自托管的 [Open WebUI](https://github.com/open-webui/open-webui) 装进 HarmonyOS 的原生壳子里——不是简单套个网页，而是按鸿蒙的设计语言重新打磨过。谁打开，填上自己服务器的地址，就能用。

![HarmonyOS](https://img.shields.io/badge/HarmonyOS-7.0%20(API%2026)-1A1A1A)
![ArkTS](https://img.shields.io/badge/ArkTS-ArkWeb-555555)
![Build](https://github.com/HUAYIN2008/openwebui-harmonyos/actions/workflows/build.yml/badge.svg)

## 快速开始

1. 下载 Actions 产出的未签名 HAP，用自己的企业/个人认证签名后侧载（HarmonyOS 侧载规矩，无法绕过）
2. 首次打开填入你自托管 Open WebUI 的 https 地址，点「连接」
3. 登录你的账号，开始使用；地址保存在本机，下次直达。换服务器在错误页点「更换服务器」

## 特性

- **沉浸光感底部胶囊**：HDS `HdsTabs` 悬浮导航，系统 `IMMERSIVE` 材质精致档，毛玻璃、折射与高光由系统实时渲染
- **鸿蒙设计语言注入**：HarmonyOS Sans 字体、图标圆头笔触、顶栏/侧栏毛玻璃、按钮大圆角与按压缩放
- **常用图标替换**：发送、麦克风、附件、搜索、设置等二十个高频图标，运行时替换为鸿蒙风格线条 SVG
- **触感反馈**：底部胶囊点按触发系统预置轻触效果，跟随系统触感开关
- **原生权限**：麦克风/相机按需申请系统授权，仅放行你配置的服务器域名；文件上传走系统选择器
- **登录保持**：Cookie 与本地存储持久化；系统返回先退网页历史

## 架构

HarmonyOS 壳（ArkTS + ArkWeb）→ 你自托管的 Open WebUI（HTTPS）。数据全部留在你自己的服务器上，壳子只负责呈现与原生能力桥接，不收集任何信息。

## 构建

GitHub Actions 在 HarmonyOS CI 容器中执行 `hvigorw assembleHap`，产出未签名 HAP。注：当前 workflow 从临时链接拉取源码包构建，源码入仓整理中。

## 路线图

- [x] 沉浸光感底部胶囊
- [x] 图标替换与设计语言注入
- [x] 触感反馈
- [x] 首启填服务器地址
- [ ] 深色模式跟随系统
- [ ] 桌面快捷方式与服务卡片
- [ ] 系统分享接收

## 声明

- 本项目是非官方的第三方客户端，与 Open WebUI Inc. 无隶属、合作或背书关系；「Open WebUI」名称与图标归其权利方所有，此处仅用于指明兼容对象。
- Open WebUI 本体遵循其自身许可（Open WebUI License）；本仓库的壳层代码仅供学习参考。
- 使用本应用连接你自己的服务器，账号、数据与模型配置的安全由你自行负责；请勿填入不可信的服务器地址。
- 本应用不收集、不上传任何用户数据到开发者处。
