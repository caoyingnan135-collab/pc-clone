# PC-Clone — 个人电脑识别 · 完整备份 · 新机快速还原

> **这是安装下载版**：直接下载 `PCClone.exe` 双击使用，
> **不需要 Python、不需要安装、不需要源码**。

## 一键下载（直接到桌面）

**主程序（推荐）：**
- https://github.com/caoyingnan135-collab/pc-clone/releases/latest/download/PCClone.exe
- 浏览器打开 → 自动下载 → 下载完拖到桌面 → 双击即用

**命令行版（可选）：**
- https://github.com/caoyingnan135-collab/pc-clone/releases/latest/download/pcclone-cli.exe

Release 页：https://github.com/caoyingnan135-collab/pc-clone/releases

## 下载与运行

| 文件 | 说明 |
|---|---|
| **PCClone.exe** | 主程序，**双击直接打开图形界面**（Windows 10/11 64 位） |
| pcclone-cli.exe | 命令行版（进阶用户） |

1. 下载 `PCClone.exe`（或整个仓库 zip）
2. 双击 `PCClone.exe` → 自动扫描你的电脑（只读，不上传）
3. 按界面提示操作即可

## 功能

- **自动扫描**：已装软件（winget/注册表/开始菜单）+ 个人文件（桌面/文档/数据盘）
- **来源分类涂色**：📦 交付物 / 🔧 软件本体 / 💾 软件产物·保留 / 🗑 软件产物·可删除 / ⚙ 系统
- **可视化勾选**：点来源图例一键浏览某类，明细「☑ 全选 / ☒ 清空」
- **④ 打包 ZIP**：把选中的文件 + 软件清单备份成带 SHA-256 校验的备份包
- **⑤ 恢复备份**：新电脑上选备份包 → 文件按原路径还原 + 软件自动安装
  - **自动检测网络**：联网 → winget 安装；无网络 → 自动查找 U 盘 `installers/`
    目录用本地安装包离线安装
- **🗑 删除**：不需要的文件移入回收站（可恢复）

## 命令行版（进阶）

```
pcclone-cli.exe scan                    扫描
pcclone-cli.exe backup -o D:\Backup    打包备份
pcclone-cli.exe restore 备份.zip        新电脑还原
pcclone-cli.exe verify 备份.zip         校验备份包
```

## 无网络新电脑完整恢复

1. U 盘带：`PCClone.exe` + 备份 ZIP + `installers/` 文件夹（软件安装包）
2. 新电脑双击 `PCClone.exe` → 「⑤ 恢复备份…」选 ZIP → **文件全部还原（离线）**
3. 软件：无网时自动用 U 盘 `installers/` 里的安装包离线安装

## 注意

- 首次运行 Windows Defender 可能提示"未知发布者"（未签名软件）——
  选"更多信息 → 仍要运行"即可
- 数据库存各自电脑 `C:\Users\<你>\.pcclone\`，互不干扰
- 扫描全程只读、不上传任何文件内容；备份包只在本机生成

## 源码

源码不开源分发。需要自行构建可联系作者。
