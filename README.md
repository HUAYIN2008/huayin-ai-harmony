# 花吟 AI · HarmonyOS

> 循此苦旅，终抵繁星

把自托管的 [Open WebUI](https://github.com/open-webui/open-webui) 装进 HarmonyOS 的原生壳子里——不是简单套个网页，而是按鸿蒙的设计语言重新打磨过。

![HarmonyOS](https://img.shields.io/badge/HarmonyOS-7.0%20(API%2026)-D96C9B)
![ArkTS](https://img.shields.io/badge/ArkTS-ArkWeb-F3E3EA)
![Build](https://github.com/HUAYIN2008/huayin-ai-harmony/actions/workflows/build.yml/badge.svg)

## 特性

- **沉浸光感底部胶囊**：HDS `HdsTabs` 悬浮导航，系统 `IMMERSIVE` 材质、精致档，毛玻璃、折射与高光由系统实时渲染
- **鸿蒙设计语言注入**：HarmonyOS Sans 字体、图标圆头笔触、顶栏/侧栏毛玻璃、按钮大圆角与按压缩放
- **常用图标替换**：发送、麦克风、附件、搜索、设置等二十个高频图标，运行时替换为鸿蒙风格线条 SVG
- **触感反馈**：底部胶囊点按触发系统预置轻触效果，跟随系统触感开关
- **原生权限**：麦克风/相机按需申请系统授权，仅放行自有域名；文件上传走系统选择器
- **登录保持**：Cookie 与本地存储持久化，登一次长期可用；系统返回先退网页历史

## 架构

```
HarmonyOS 壳（ArkTS + ArkWeb）
  ├─ HdsTabs 沉浸光感胶囊（对话 / 新对话 / 刷新）
  ├─ 样式与图标注入（页面加载后注入 CSS + SVG 替换）
  └─ Web 组件 → 自托管 Open WebUI（HTTPS）
```

数据全部留在自己的服务器上：聊天记录、上传文件、模型配置都不经过第三方。壳子只负责呈现与原生能力桥接。

## 构建

云端构建，无需本地 DevEco Studio：

1. GitHub Actions（`.github/workflows/build.yml`）在 HarmonyOS CI 容器中执行 `hvigorw assembleHap`
2. 产出未签名 HAP artifact
3. 用自己的企业/个人认证签名后侧载安装

> 注：当前 workflow 从临时链接拉取源码包构建；源码入仓整理中。

## 路线图

- [x] 沉浸光感底部胶囊
- [x] 图标替换与设计语言注入
- [x] 触感反馈
- [ ] 深色模式跟随系统
- [ ] 桌面快捷方式与服务卡片
- [ ] 系统分享接收

## 许可

个人项目，仅供学习参考。Open WebUI 本体遵循其自身许可。
