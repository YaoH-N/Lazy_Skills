---
name: "software-installer"
description: "在 /home/niuyaohui/data/software 下安装软件的标准流程（下载/解压/配置/验证/清理）。当用户要求安装、下载、部署任何软件或开发工具时触发。"
---

# 软件安装助手（software-installer）

为用户在本机 Linux 环境（容器）下安装软件的统一流程。已安装的工具见 `/home/niuyaohui/data/software/`（Anaconda、nvm、maven、idea、pycharm 等），配置均写入 `~/.bashrc`。

## 核心原则

1. **安装位置**：软件一律安装到 `/home/niuyaohui/data/software/<名称>`，目录名用简洁小写（如 `maven`、`idea`、`pycharm`）。
2. **安装包单独存放**：安装包先下载到 `/home/niuyaohui/data/software/<名称>-installer/`（或使用用户已下载到 `/home/niuyaohui/下载` 的安装包），**不要散落在 software 根目录**。
3. **安装成功后必须删除安装包**：用户明确要求"只要安装成功了就删除掉安装包"，删除安装包及临时文件夹并确认。
4. **先检查是否已安装**：安装前先 `which <cmd>` / `--version` 检查，避免重复安装（如系统已有 git 就不再装）。
5. **验证**：安装后必须验证（`--version`、`which` 等），GUI 程序验证版本信息和启动脚本存在。

## 环境约束（重要）

- 当前是容器环境，`sudo` 被禁用（`no new privileges`），**无法提权**。
- IDE 沙箱会拦截：批量文件操作（rm -rf 大量文件、tar 解压大包）、对 root 拥有文件/目录的操作。
- **沙箱拦截时**：不要反复重试，把命令发给用户，让用户在**自己的终端**执行，完成后由助手验证结果。
- 编译类软件（如源码编译 Git/Maven）需要 dev 头文件（zlib/curl/expat），缺失时先检查 `pkg-config`，缺依赖且无法安装则放弃源码编译，改用系统自带或二进制包。

## 标准安装流程

1. **检查现状**：`which <cmd>`、版本、目标目录是否已存在。
2. **获取安装包**：
   - 用户已下载：先 `ls /home/niuyaohui/下载/ | grep -i <名称>` **忽略大小写**查找（如 WebStorm 的文件名是大写 W），确认存在后使用。
   - 需要下载：创建 `<名称>-installer` 文件夹，用 wget/curl 下载到该文件夹。
3. **安装**：
   - 压缩包：`tar -xzf <包> -C /home/niuyaohui/data/software` 后重命名为简洁名称。
   - Anaconda：`bash 安装包.sh -b -p /home/niuyaohui/data/software/Anaconda`（沙箱拦截则请用户执行），装完执行 `conda init bash`。
4. **配置环境变量**（`~/.bashrc`，带注释区块）：
   ```bash
   # >>> <名称> >>>
   export <HOME_VAR>="/home/niuyaohui/data/software/<名称>"
   export PATH="$<HOME_VAR>/bin:$PATH"
   # <<< <名称> <<<
   ```
5. **GUI 程序**：创建桌面启动项 `~/.local/share/applications/<名称>.desktop`（Exec 指向 bin 下的启动脚本，Icon 用安装目录内的图标），然后 `chmod +x`。
6. **验证**：新开交互终端（`bash -ic '...'`）执行版本命令确认。
7. **清理**：删除安装包和 `<名称>-installer` 文件夹，确认 software 目录结构干净。

## 验证示例

```bash
# CLI 工具
bash -ic 'which <cmd> && <cmd> --version'
# GUI 程序
grep -o '"name": *"[^"]*"\|"version": *"[^"]*"' <安装目录>/product-info.json
```

## 常用安装要点速查

- **Anaconda**：安装包 ~1.2GB，`repo.anaconda.com/archive` 上找最新版（`Anaconda3-<年.月>-N-Linux-x86_64.sh`），`latest` 链接常 404，先抓列表确认版本。
- **nvm**：tar 解压到 `<software>/nvm`，`.bashrc` 写 `export NVM_DIR="..."` + source `nvm.sh` 和 `bash_completion`；Node 用 `nvm install --lts`。
- **Maven**：下载 `apache-maven-<版本>-bin.tar.gz`，配 `MAVEN_HOME`。
- **IDEA / PyCharm**：tar 解压后重命名（`idea`/`pycharm`），`bin/<名>.sh` 启动，创建 .desktop。
- **Git**：系统自带最新版就直接用，只需配置 `git config --global user.name/user.email`。
