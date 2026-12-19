# 菲比啾比 · Phoebe Chupi V2

一只会跟着光标转头的《鸣潮》菲比。这个非官方 Codex 桌宠有 9 组动作、16 个视线方向，下面三段都是从安装包的原图集直接截帧播放。

| 待机 | 向左跑 | 16 向转头 |
| :---: | :---: | :---: |
| <img src="idle.webp" width="144" alt="菲比啾比待机动画"> | <img src="run-left.webp" width="144" alt="菲比向左跑"> | <img src="look.webp" width="144" alt="菲比按顺时针方向转动视线"> |

## 安装到桌面端

1. 下载 [Phoebe-Chupi-V2.zip](https://github.com/yxw3012-dev/phoebe-chupi/releases/download/v2.0.0/Phoebe-Chupi-V2.zip)。不是 GitHub 自动生成的 “Source code” 压缩包。
2. 解压，找到直接包含 `pet.json` 和 `spritesheet.webp` 的 **`phoebe-chupi--yxw3012-dev`** 文件夹。把这整个文件夹放入下方的 `pets` 目录，不要把 ZIP 或外面多套的一层一起放进去。
   - **Windows**：把 `%USERPROFILE%\.codex\pets` 粘到资源管理器地址栏。
   - **macOS**：在访达按 **⌘⇧G**，输入 `~/.codex/pets`。
   - 没有 `pets` 就新建；如果自定义过 `CODEX_HOME`，请使用该位置下的 `pets` 文件夹。已有同名文件夹时先移到别处备份，避免覆盖自己的改版。
3. 打开桌面客户端的 **设置 → 宠物（Settings → Pets）**，点 **刷新（Refresh）**，选 **菲比啾比**。没有出现时，先核对文件夹层级和客户端是否支持自定义 V2 桌宠。

装好后的层级：

```text
pets/
└── phoebe-chupi--yxw3012-dev/
    ├── pet.json
    └── spritesheet.webp
```

只用这两个文件，不需要运行脚本或安装插件。此包用于支持 V2 本地桌宠的客户端，不是网页端的图片上传包。参考：[桌面宠物设置](https://learn.chatgpt.com/docs/pets) · [社区公布的本地宠物格式](https://github.com/legeling/awesome-codex-pet)。

## 关于作品

桌宠图集与适配：[@yxw3012-dev](https://github.com/yxw3012-dev)，使用 AI 辅助制作。菲比是库洛游戏《鸣潮》的角色；角色、原作及相关权利归各自权利人所有。此为非官方、非商业同人作品，不含参考原画。
