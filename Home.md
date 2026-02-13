# PkgHub 项目维基

## 🌟 项目简介
Pkghub 是一款为 WinGet 打造的图形化管理工具，旨在让 Windows 包管理更简单、更直观。
- 支持包的安装、搜索一站式管理
- 轻量无广告，纯前端 + Electron 封装

## 📥 安装指南
### 方式1：Github Release（推荐）
1. 下载最新版 “PkgHub.Setup.x.x.x.exe 或 PkgHub.x.x.x.msix” 安装包
2. 双击安装
3. 开始菜单搜索「PkgHub」启动（exe安装可直接在桌面双击快捷方式图标）

### 方式2：源码运行
```bash
# 克隆仓库（需提前安装Git）
git clone https://github.com/maresoft365/maresoft365.github.io.git

# 安装依赖
npm install

# 启动开发版
npm start

# 打包 MSIX
npm run make
