一、环境准备
- [Node.js（LTS 版本）](https://nodejs.org/en/download)
- [pnpm 包管理器](https://pnpm.io/zh/installation)
- 克隆本项目到本地
- 本地项目中运行命令 `pnpm i` 安装依赖


二、开始操作
1. 根据 README 指引，通过汉化器的方式完成当前版本的汉化
1. 本地项目中运行命令 `npx tsx scripts/hash.ts`，在项目根目录下得到 `hashPaths.txt`
1. 删除上次的 `\FFXIVChnTextPatch-Souma\scripts\exd` 文件夹，初次使用没有这个文件夹可跳过此步骤
1. 获取 [FFXIV_Explorer](https://github.com/goaaats/ffxiv-explorer-fork/releases) v1.9.2
1. 运行 `FFXIV_Explorer.exe`，菜单选择 `Database - Import Path List`，导入之前得到的 `hashPaths.txt` 文件
1. 菜单选择 `File - Opon` 选择国际服的 `\game\sqpack\ffxiv\0a0000.win32.index` 文件
1. 点击左侧任意文件名，随后按下键盘 `Ctrl + A`，等待数秒后，完成全选操作
1. 菜单选择 `File - Extract Raw`，导出到 `\FFXIVChnTextPatch-Souma\scripts`
1. 编辑 `\FFXIVChnTextPatch-Souma\scripts\mod.ts` 的第 8 行，若此次更新更新了游戏版本号，则设置为 true，否则设置为 false。
  > const MINOR_VERSION_MODIFIED = false; // 游戏版本号变更，MINOR 版本号 +1
1. 本地项目中运行命令 `npx tsx scripts/mod.ts`，等待执行完毕
1. `\FFXIVChnTextPatch-Souma\scripts\Chinese Text Patch`文件夹即为 Mod 成品文件夹，直接放置到 Penumbra 设置的 Mod 目录下即可读取
1. 若想打包成 pmp 文件，直接压缩 Chinese Text Patch 到 zip / rar 文件，然后修改后缀名为 pmp 即可