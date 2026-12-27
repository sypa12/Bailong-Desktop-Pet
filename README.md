# 白龙娘 2.0 · Bailong

打字时她会跟着敲键盘，移动鼠标时她会腾出右手握住鼠标。想让她陪你看着 ChatGPT 工作，也可以用 Pet 图集。

| Windows 独立桌宠 | ChatGPT Pet 动画图集 |
| :---: | :---: |
| <img src="./Bailong-2.0-demo.gif" width="310" alt="白龙娘交替敲键、握鼠标、悬停轻跳和单击撅嘴"> | <img src="./Bailong-Pet-2.0.gif" width="326" alt="白龙娘待机、挥手、工作、检查和转动视线"> |
| [下载 Windows x64 程序包](https://github.com/sypa12/Bailong-Desktop-Pet/releases/download/v2.0.0/Bailong-2.0-Windows-x64.zip) | [下载透明 PNG 图集](https://github.com/sypa12/Bailong-Desktop-Pet/releases/download/v2.0.0/Bailong-Pet-2.0.png) |
| 跟随电脑的键鼠活动 | 根据客户端的工作状态播放 |

[查看 2.0 发布页](https://github.com/sypa12/Bailong-Desktop-Pet/releases/tag/v2.0.0) · [文件校验值](./SHA256SUMS.txt) · [署名和许可说明](./NOTICE.txt)

## Windows 独立桌宠

适用于 Windows 10 / 11 x64，需要 .NET Framework 4.8。程序为未签名版本。下载上方的 Windows 程序包，完整解压后打开 `Bailong.exe`。右键白龙娘，选择「演示动作 8 秒」可以先看一遍动作。

| 操作 | 她的反应 |
| --- | --- |
| 打字 | 双手交替敲键，亮键只示意节奏 |
| 移动或点击鼠标 | 视线跟随光标，右手在画面左侧握鼠标，另一只手继续打字 |
| 悬停、单击、拖动 | 悬停时轻跳，单击才会撅嘴，按住拖动可以挪位置 |
| 滚轮、右键 | 滚轮缩放，右键可调整速度、暂停同步或退出 |
| `Ctrl + Alt + F6` | 把光标停在 Mini 聊天条上后按下，桌宠会贴靠到附近 |
| `Ctrl + Alt + F10` | 切换鼠标穿透。单击托盘图标可解除穿透并回到屏幕右下角 |

**本机输入与隐私**　同步期间，程序通过 Windows Raw Input 接收全局键鼠活动，用按键节奏、光标位置和鼠标按钮驱动动作。程序不记录输入内容，不联网，不设置开机自启。贴靠只使用窗口位置，不读取对话。无法识别独立窗口时，桌宠会停留在指定位置。

## ChatGPT Pet 图集

下载时保留原始 PNG 和透明背景。它是供兼容客户端使用的动画资源，下载文件不会自动把白龙娘添加到你的账号。已添加的用户可从智能伙伴列表选择「白龙娘 2.0」。Pet 的动作由客户端控制，图集本身没有全局键鼠同步功能。

- 整张图为 1536 × 2288 像素，8 列 11 行，每帧 192 × 208 像素。
- 前 9 行共 57 帧，覆盖待机、左右移动、挥手、跳跃、受挫、等待、工作和检查。后两行包含 16 个视线方向。
- 预览动图加了标签和底色。使用时请选择上方的透明 PNG。

## 作品说明

本项目为非官方同人作品，供个人非商业使用，与 OpenAI 无官方关联。白龙娘形象参考 ZipZipPipe 的[《大AI和小AI们》](https://www.pixiv.net/artworks/148186519)。动作逻辑参考 [PawType](https://github.com/sountstars/pawtype) 与 [OpenClack](https://github.com/9Ashwin/OpenClack)。

本仓库提供成品下载与使用说明。[NOTICE.txt](./NOTICE.txt) 中的 MIT 许可仅适用于所列软件，未涵盖角色美术和商标。
