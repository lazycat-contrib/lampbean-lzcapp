<h1><img src="icon.png" width="72" height="72" align="absmiddle" alt=""> 灯豆阅读 · 懒猫微服</h1>

[English](README.en.md)

在微服上保存自己的电子书，用浏览器、手机或桌面客户端继续阅读。灯豆阅读支持书籍导入、拟物书架、分类与文件夹、书签、划线和笔记。每个书库账号单独保存藏书与阅读进度。[上游项目](https://github.com/ca-x/Lampbean)

![桌面浏览器的灯豆阅读书架](screenshots/desktop-shelf.png)

新书库从空书架开始。截图中的《潮间带手记》等三本示例书籍均为手动导入。

## 安装与首次登录

从 [GitHub Releases](https://github.com/lazycat-contrib/lampbean-lzcapp/releases/latest) 下载 `community.lazycat.app.lampbean-v<版本>.lpk`，在懒猫微服客户端打开安装包。支持 x86-64 微服，系统版本为 1.6.0 或更高。LPK 内含完整的服务端镜像。

1. 部署时可填写初始管理员用户名和密码。密码长度为 8 至 1024 个 UTF-8 字节。若两项均留空，请从微服启动器打开应用，在首次设置页创建管理员。
2. 已初始化的书库会在独立的登录页验证账号。部署字段仅用于首次建号。管理员可在「管理」页新增成员，或将一次性邀请码发给读者。
3. 在书架点「导入」，从懒猫网盘或本机选取电子书。大书上传中断后，重新选择同一文件即可续传。打开「笔记」可以返回批注原文，也可从书摘导出配图 PNG。

## 连接云书架

在「设置 → 插件」启用存储提供商，添加自己的 WebDAV、S3 或其他来源。从远程书架选书，再选择当前账号的目标文件夹。下载完成后可重新下载；把书移入回收站或恢复时，云端条目的标记随之更新。下载历史可单独清空。

## MCP 阅读助手

打开「设置 → MCP」创建访问令牌。将书库 HTTPS 地址后的 `/mcp` 路径填入 MCP 客户端，并通过 Bearer 请求头提供令牌。该入口由灯豆校验当前账号的专用令牌，客户端可搜索其藏书、查看笔记和阅读统计。 [配置示例](https://github.com/ca-x/Lampbean/blob/main/docs/mcp.md)

## 手机、平板和桌面

手机通过底部导航返回书架，平板有可展开的侧栏。桌面或手机原生客户端也可以连接同一个书库。先在设备上登录懒猫微服客户端以接入微服虚拟网络。在服务端的「设置 → 连接与设备」打开二维码，用客户端扫码填写书库地址，也可直接输入从启动器复制的 HTTPS 地址。登录书库账号后，可以在连接页查看个人客户端，并逐台断开。也可以在客户端使用独立的本机书库。[客户端下载](https://github.com/ca-x/Lampbean/releases/latest)

![同一书架在手机和平板浏览器上的实际布局](screenshots/mobile-shelf.png)

## 读书笔记与字体

阅读时点划线或旁边的标记点，可以换笔触和颜色、选中原文、写想法或删除。笔记列表保留摘录上方的色块，时间轴按最后编辑日期展示书摘。「设置 → 字体管理」支持上传和预览字体，可以从排版面板返回正在阅读的书。

![手机上的笔记列表与平板上的书摘卡片](screenshots/mobile-notebook.png)

## 数据与访问

在「设置 → 书库整理」可以恢复一本书、永久删除它，或确认后清空回收站。「设置 → 关于」列有当前版本、发行说明和桌面及移动客户端下载。

书库数据库、书籍原文件、解析结果、自定义字体和笔记均保存在微服持久目录 `/lzcapp/var`，容器内路径为 `/data`。要迁移书库，请先停止应用并备份整个目录。服务使用数字 UID/GID `10001:10001` 访问数据。

首次建号和邀请码注册均需通过微服网关。原生客户端通过灯豆阅读自己鉴权的接口读书。懒猫网盘选择器使用当前登录的微服用户身份，本机导入也可独立使用。

## 构建与发布

安装 LazyCat CLI 2.x、Docker 和 Buildx，在仓库根目录创建 `dist` 目录并运行 `lzc-cli project release -o dist/lampbean.lpk`。生产镜像摘要固定在 [runtime/Dockerfile](runtime/Dockerfile)。

GitHub Actions 每 6 小时检查一次 `ghcr.io/ca-x/lampbean` 的稳定版 `X.Y.Z`，也可在 `main` 上手动运行，勾选 `dry_run` 可只检查。发现新版后，工作流同步 `package.yml` 与 `runtime/Dockerfile` 的镜像版本和目标平台摘要，保留离线内嵌安装。不要在旧提交上直接打新标签：手动标签必须与包和镜像版本一致。

如果官方商店有待审版本，工作流只在镜像版本严格高于待审版本时继续。官方上传前会用实际安装包版本再核对一次。同版本不重复提审。

工作流会构建 linux/amd64 的 LPK v2，将版本化文件发布至 GitHub Release，再把同一份安装包发布到喵喵商店并提交懒猫官方商店审核。喵喵商店使用 Release 附件的下载地址及 SHA-256，官方商店接收安装包和真实截图。

工作流使用组织或仓库 Actions Secrets `LZC_API_TOKEN`、`APPSTORE_URL` 和 `APPSTORE_TOKEN`。使用分组社区商店时还可设置 `PRIVATE_STORE_GROUP_CODES`。[发布工作流](.github/workflows/lazycat.yml)
