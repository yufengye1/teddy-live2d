# Teddy · Qwen Live2D（LangCore 官方 `?pkg=` 角色包）

使用 LangCore Live2D Studio 的官方去中心化 GitHub 扩展包协议，将 Teddy 作为独立远程角色包发布。

## 使用

正式站点（跟随 main）：

```text
https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=yufengye1/teddy-live2d
```

固定版本（v1.0.0）：

```text
https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=yufengye1/teddy-live2d@v1.0.0
```

## 官方包结构

- `langcore.json`：schema 1 统一清单，仅声明一个 `characters` 条目。
- `characters/teddy/pack.json`：schema 1 角色包，`assetBase: "."`、`rig: "rig.json"`。
- `characters/teddy/rig.json`：schema 2，864×1152 逻辑画布、17 个部件，资源路径统一为 `parts/<partId>.png`。
- `characters/teddy/parts/`：17 张透明 PNG；另有 `avatar.png` 与 `LICENSE.md`。

包中只包含角色本身；官方模板里的示例角色、配饰和插件已全部移除。

## 角色内容

- 后发、前发、脸底、上衣（含双袖与领结）、裙摆、双臂、双腿、双鞋、双侧眼底图、闭眼线、闭口、张口贴片，共 17 个部件。
- 支持眨眼/闭眼、表情切换、口型切换、头部参数以及默认发丝/裙摆物理。
- 全眼为整眼贴片（无独立瞳孔/虹膜分件）；说话使用闭口与张口贴片；未配置九轴头部数据。
- 原始素材不是逐像素还原：角色由 `qwen-image-3.0` 根据用户提供的参考图重新绘制。

## 署名与权利声明

- 角色参考图与 Teddy 角色名来自用户提供的本地参考图；原画师未从图片中识别。
- 本仓库是 Qwen Image 3.0 辅助完成的 Live2D 重绘演绎，不主张原角色设计或参考图著作权。
- 角色包标记为 `All Rights Reserved`；仓库可公开读取不构成对底层角色设计或原参考图的再许可。
- 生成工具方署名：<https://help.aliyun.com/zh/model-studio/qwen-image-generation-and-image-editing-api-reference>。
- Live2D 渲染使用 `banana-live2d-player` 与 LangCore Live2D Studio，各自遵循其原有许可。

## 致谢与协议

本仓库按官方模板 <https://github.com/Misakago/langcore-live2d-package-template> 的布局与 `?pkg=owner/repo` 协议制作。官方项目：<https://github.com/Misakago/langcore-live2d-studio>。
