一、环境准备
- [Node.js（LTS 版本）](https://nodejs.org/en/download)
- [pnpm 包管理器](https://pnpm.io/zh/installation#%E4%BD%BF%E7%94%A8-npm)
- [FFXIV_Explorer](https://github.com/Souma-Sumire/ffxiv-explorer-fork/releases)
- 克隆本项目到本地
- CMD 使用 CD 命令，跳转到本项目的本地文件夹，例如 `cd /d "E:\Download\FFXIVChnTextPatch-Souma"`，以下提到的任何 CMD 命令均以此为前提
- CMD 运行命令 `pnpm i` 安装依赖

二、开始操作
1. 根据 README 指引，通过汉化器的方式完成当前版本的汉化
1. CMD 运行命令 `npx tsx scripts/hash.ts`，在项目根目录下得到 `hashPaths.txt`
1. 删除上次的 `FFXIVChnTextPatch-Souma\scripts\exd` 文件夹，初次使用没有这个文件夹可跳过此步骤
1. 运行 `FFXIV_Explorer.exe`，菜单选择 `File - Opon` 选择国际服汉化后的 `FINAL FANTASY XIV - A Realm Reborn\game\sqpack\ffxiv\0a0000.win32.index` 文件
1. 菜单选择 `Database - Import Path List`，导入之前得到的 `hashPaths.txt` 文件，需等待较长时间，直到弹窗提醒新增 XXXXX 条成功。
1. 点击左侧任意文件名，随后按下键盘 `Ctrl + A`，等待卡顿数秒后，完成全选操作
1. 菜单选择 `File - Extract Raw`，导出到 `FFXIVChnTextPatch-Souma\scripts`，等待导出完成
1. 编辑 `FFXIVChnTextPatch-Souma\scripts\mod.ts` 的第 7 行，若此次更新游戏客户端版本号发生了变化，则应设置为 true，否则设置为 false
1. CMD 运行命令 `npx tsx scripts/mod.ts`，等待执行完毕
1. `FFXIVChnTextPatch-Souma\scripts\Chinese Text Patch` 文件夹即为 Mod 成品文件夹，直接放置到 Penumbra 设置的 Mod 目录下即可读取
1. 若想打包成 `pmp` 文件，直接压缩 `Chinese Text Patch` 文件夹为 zip / rar 文件，然后修改后缀名为 `pmp` 即可

若同一个游戏版本内迭代小 mod 版本，则可以跳过 hashPaths 相关的步骤

三、加载Mod

1. 加载 Mod 前需要开启 Penumbra 的 `Wait for Plugins on Startup` 选项，若手动加载 pmp 文件则建议取消勾选 `Auto Deduplicate on Import`。
<img width="479" height="632" alt="image" src="https://github.com/user-attachments/assets/e12ec5e5-bf63-425b-a0c8-a143aeaf30f9" />

2. 第一次启用 Mod 后需要重启一次游戏方可正常生效。