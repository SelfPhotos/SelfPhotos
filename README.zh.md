<h1 align="center">
  <img src="https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/logo.webp?raw=true" height="80" alt="爱看相册 Logo" />
  <p>爱看相册</p>
</h1>

<p align="center"><a href="./README.md">English</a> | 中文 | <a href="./README.de.md">Deutsch</a> | <a href="./README.es.md">Español</a> | <a href="./README.fr.md">Français</a> | <a href="./README.hi.md">हिन्दी</a> | <a href="./README.it.md">Italiano</a> | <a href="./README.ja.md">日本語</a> | <a href="./README.pt.md">Português</a> | <a href="./README.ru.md">Русский</a></p>

**爱看相册**是一款由 Rust 打造的**跨平台照片/视频管理桌面软件**。支持 Windows、macOS 和 Linux（即将发布），并且有 Android、iOS App 可以备份手机相册到电脑。核心功能包括：

**所有照片，终于汇聚一处——让专属照片 AI Agent 为你整理。**

<p align="center">
  <a href="https://github.com/SelfPhotos/SelfPhotos/releases/latest/"><b>⬇️ 下载桌面端（Windows / macOS）</b></a>
  &nbsp;|&nbsp;
  <a href="https://selfphotos.com/download"><b>⬇️ 下载桌面端及 Android/iOS App</b></a>
</p>

[![观看爱看相册介绍视频](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-introduction-poster.jpg?raw=true)](https://selfphotos.com)

## ✨ 核心功能

### 💽 统一媒体库

扫描电脑、手机、移动硬盘、WebDAV 及 NAS（通过 SMB）中的照片和视频，汇总到一个本地媒体库；支持灵活的扫描路径、排除规则、文件大小阈值、实时文件监控，以及网络数据源手动重新扫描。

### 📱 手机自动备份

手机 App 与同一局域网内的桌面端配对，自动把 Android 和 iOS 中的原始照片和视频备份到电脑。

### 📱 灵活的手机备份

可按相册、日期范围或类型（照片 / 视频）备份；保留原始画质、不压缩；同步收藏和相册；可使用相册名作为备份文件夹；自定义备份目录、子文件夹规则和文件名规则；独立管理多台设备；支持备份实况照片（Live Photo）；更换备份路径或规则时可选择迁移旧数据。

### ⌨️ 桌面级浏览体验

支持网格、瀑布流、轮播和旋转布局；可调整缩略图大小；拖拽框选多张照片；支持跨组拖拽选择；自适应网格布局；按天分组照片；大图库浏览流畅。

### 🗓️ 时间轴浏览

按拍摄时间自动整理；缺少元数据时自动推断拍摄日期；快速跳转到指定日期和年份；悬停显示日历视图。

### 👀 悬停预览与视频播放

鼠标悬停即可快速预览照片和视频，直接在应用内播放视频，悬停视频可查看播放进度。

### 😀 人脸识别

自动聚合同一人物，支持命名、置顶、自定义人物封面、隐藏人物、按人物搜索、查找合影、查看人物照片数量，并可在需要时重置人物聚类。

### 🔍 AI 以文搜图

用自然语言描述内容，精准查找照片和视频；支持搜索视频、通过 OCR 识别图片中的文字，或按文件名搜索。

### 🔎 高级搜索与筛选

顶栏统一搜索入口，多页面组合筛选，支持拍摄日期、人物、城市、评分、实况照片状态、一天中的时段、照片形状、文件大小、文件格式、图片尺寸、手机品牌等条件。

### 🗂️ 智能分类

AI 识别照片和视频中的场景，将相似瞬间归入约 90 个标签，涵盖动物、美食饮品、自然风光等类别，支持筛选、排序和搜索。

### ✨ Agent 智能整理

使用侧边栏中专属的照片库管理 Agent，进行深度搜索和相册整理；它可以理解图片、找到合适的照片、创建文件夹、查询路径信息、列出目录、复制或移动文件，并可使用 OCR 和智能分类。

### 🔗 MCP 支持

通过 MCP 将爱看相册连接到 ChatGPT Desktop、Claude Desktop、WorkBuddy、Codex Desktop、Cursor、GitHub Copilot、Cline 等通用 AI Agent，搜索、理解并整理你的照片库。

### 🧹 重复清理

检测本地磁盘与 NAS 之间的重复文件；按目录分组；支持排序和批量选择；仅保留某个文件夹中的文件；将所选文件一键移入回收站，SMB 共享中的文件在确认后可直接删除。

### 📁 保留目录结构

按本地目录结构展示媒体，支持平铺或树状视图浏览、平铺文件夹列表、记住展开的目录树状态，并可直接移动、复制、删除和重命名文件或文件夹。

### 🗂️ 丰富的整理功能

为照片和视频打星标并同步到 XMP；编辑 EXIF 元数据、拍摄时间和位置；提供视频和截图的专属页面；查找并管理没有拍摄时间或没有位置信息的照片。

### 🗺️ 地图回忆

按位置在地图上回看照片，按城市浏览，在地图面板中查看时间轴，并可调整地图侧栏大小；位置信息仅保存在本地。

### 📚 主题相册

把不同来源的照片归入相册进行组织，而不移动原始文件；相册会记住来源设备，并支持评分、筛选和批量操作。

### 🧰 高效工具

任务中心与任务队列、通知中心、导入与设备管理、备份迁移、缓存管理与清理、在文件夹中定位、复制文件到剪贴板、将文件夹拖入应用以添加扫描路径、键盘快捷键、系统托盘 / 菜单栏行为、自动更新、新主题，以及首次启动引导。

### 🔒 隐私承诺

照片始终留在本地，绝不上传云端。将原文件保存在你自己的存储设备上，离线也能浏览照片库。

### 🖥️ 跨平台桌面应用

由 Rust 打造，支持 Windows 和 macOS，Linux 即将推出；包含自动更新、多语言支持和原生系统集成。

> 👏 加入 [Discord](https://discord.gg/VCqXcAz6Js) | 在 [X(Twitter)](https://x.com/wikkefly) 上关注我们

## 1. 扫描 PC/Mac/Linux 硬盘、手机、WebDAV 及 NAS 照片，并汇聚到一处

爱看相册可以扫描电脑、移动硬盘及 NAS 中的照片和视频，把分散的回忆索引为一个本地媒体库。在一个地方即可浏览来自电脑、手机、移动硬盘和网络存储的照片。

- **构建统一本地媒体库**：自动从 EXIF 元数据中提取拍摄时间、位置等信息，并在时间轴和地图页面展示
- **扫描本地硬盘**：添加电脑中各个文件夹的照片
- **备份手机**：把 Android 或 iPhone 照片备份到电脑
- **扫描移动硬盘**：浏览便携硬盘中的照片和视频
- **扫描 NAS 媒体**：可直接通过 SMB 扫描和索引 NAS 上的照片和视频，无需先把文件复制到本机
- **连接 WebDAV 存储**：将 WebDAV 兼容存储中的照片带入照片库
- **灵活扫描规则**：指定扫描路径、排除文件夹并配置嵌套路径规则；设置文件大小阈值，过滤图标、缓存图片等小文件
- **文件监控与手动扫描**：实时监控本地硬盘变化（新增、删除、移动）并自动更新媒体库；NAS 等非本地数据源可一键扫描更新
- **Live Photo 检测**：同一目录下发现文件名相同的照片和视频时，自动关联为 Live Photo

![Screenshot: scan select](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/scan-screenshot.webp?raw=true)

## 2. 将手机相册备份到电脑

安装爱看相册手机 App，并与同一局域网内的桌面端配对，即可将 Android 和 iOS 设备中的照片和视频备份到电脑或外接硬盘。

- **自动备份**：选择手机相册后，新照片和视频会自动同步到电脑
- **按日期范围备份**：只备份最近一段时间的照片和视频，也可选择全部时间范围
- **按类型备份**：默认可选择只备份照片、只备份视频，或两者都备份
- **原图原视频**：保存原始照片和视频，不压缩、不损失画质
- **多设备独立管理**：为不同手机设置不同的备份文件夹，并支持生成子文件夹和文件名的规则，例如 `E:/Backup/iPhone 16 Pro Max/2025/2025-12/2025.12.01_IMG_1234.jpg`
- **局域网传输**：备份不消耗移动流量；速度取决于本地网络和磁盘性能

![Screenshot: mobile app](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/screenshot-mobile.webp?raw=true)

## 3. 沿时间轴重温回忆

爱看相册会根据照片和视频的实际拍摄时间自动整理照片库，解析 EXIF 元数据以提取准确的拍摄时间。

- **快速跳转日期**：通过时间轴和日期导航，快速跳到指定年份、月份或日期
- **大图库流畅浏览**：优化的桌面端体验，即使面对数百万张照片也能保持流畅
- **悬停预览**：鼠标悬停即可快速预览照片和视频，让浏览和筛选更快
- **内置视频播放器**：直接在应用内播放视频，支持的格式取决于系统解码器

![Screenshot: timeline](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/timeline.webp?raw=true)

## 4. 人脸识别

爱看相册可智能识别照片和视频中的人脸，自动把同一人物聚合为一个可管理的人物，并在时间轴、目录等页面中统一使用。

- **自动聚合人脸**：智能识别照片和视频中的人脸，并自动把同一人物的多张人脸合并为一个人集中展示
- **人物命名与置顶**：为识别出的人物命名并置顶，方便快速找到重要的人
- **按人物搜索**：可在任意照片列表中按人物搜索照片和视频
- **查找合影**：同时选择多个人物，快速找到包含所有这些人的照片
- **隐藏不想看到的人**：不想在浏览中看到的人物可一键隐藏
- **自定义人物封面**：为每个人物更换封面图，选择最有代表性的一张

![Screenshot: face recognition](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/face-recognition.webp?raw=true)

## 5. AI 图像识别、高级搜索与智能分类

爱看相册内置 AI 模型，能够理解照片和视频中的内容，并支持用自然语言直接检索照片库。

- **AI 内容识别**：AI 模型智能识别照片和视频中的主体、场景和细节，为以文搜图提供支持
- **自然语言搜索**：输入自然语言即可搜索匹配的照片和视频，无需手动打标签
- **长句精准定位**：可以放心用长句子搜索，例如“一个孩子正在玩蓝色气球，身后他的父母正在亲吻”，AI 会准确找到目标照片并排在结果首位
- **智能分类**：常见主题默认已完成分类，打开即可查看结果
- **高级搜索**：描述场景、查找视频、通过 OCR 识别图片中的文字，或按文件名搜索。
- **按描述找图**：用自然语言描述你想找的内容
- **搜索视频**：按内容查找照片库中的视频
- **搜索图片中的文字（OCR）**：定位包含文字的照片
- **搜索文件名**：直接按文件名查找文件
- **组合数十种筛选条件**：叠加拍摄日期、人物、位置等条件。例如，查找去年在某个城市夜晚拍摄、有朋友出镜的实况照片。可按拍摄日期、人物、城市、评分、实况照片状态、一天中的时段、照片形状、文件大小、文件格式、图片尺寸、手机品牌等筛选。

![Screenshot: advanced search](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-advanced-search.webp?raw=true)

- **智能分类**：AI 识别照片中的场景并归组相似瞬间，让你重温心中的回忆。常见场景会自动分类，包括聚餐、生日、婚礼、露营、徒步、日落、海滩、花朵、猫、狗、博物馆、火锅、骑行、滑雪、烟花、游泳、城堡、废墟、证件文档、地图、票据、门票、蛋糕、水果、甜点、烧烤、面包、湖泊、森林、河流、雪景、瀑布、树木、树叶、马、兔子、鸟以及海洋。

![Screenshot: smart categories](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-smart-catalog.webp?raw=true)

## 6. 帮你整理照片库的 Agent

告诉你的 AI Agent 你想如何整理照片。它可以理解图片、找到合适的照片，并创建文件夹或相册，从搜索到归档一气呵成。

- **读取并理解图片**：AI Agent 可以理解照片内容
- **查找照片**：说出你想找的照片，让 Agent 帮你找到
- **创建文件夹**：让 Agent 把照片整理到文件夹中
- **创建相册**：让 Agent 把照片收集到相册中

![Screenshot: agent organizing a photo library](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-agent-case.webp?raw=true)

## 7. 将你的照片库连接到常用的 AI Agent

通过 MCP，兼容的通用 AI Agent 可以把爱看相册作为共享媒体层，在自己的工作流中搜索、理解并整理照片。

支持 Claude、Codex Desktop、WorkBuddy、OpenClaw、Hermes、Cursor、GitHub Copilot、Cline 等客户端。

桌面端设置步骤请参阅 [MCP 连接指南](https://selfphotos.com/en/third-party-app-mcp-access)。

![Screenshot: connect to Self Photos via MCP](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/connect-to-selfphotos-via-mcp.webp?raw=true)

## 8. 重复文件检测与一键清理

- **重复文件检测**：智能识别重复的照片和视频，包括本地磁盘与 NAS 之间的重复文件
- **按目录分组**：自动按重复文件所在的目录名聚合，便于逐个目录查看和清理；这符合现实中重复文件的特征，重复文件往往出现在两个相似的目录中
- **手动或自动选择**：在每个重复组中，可手动选择要删除的照片，或按文件名、路径、大小、重复数量排序后，选择保留第一个、最后一个或当前目录中的文件
- **一键清理**：批量选择后，将所选照片移入回收站。对于 SMB 上的文件，由于没有回收站，应用会在永久删除前询问确认，以免失去恢复的机会。

![Screenshot: duplicate detection](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/duplicate.webp?raw=true)

## 9. 按本地目录结构浏览和管理

Google Photos、Immich 等服务弱化了目录结构。作为本地照片管理工具，爱看相册尊重你已有的目录结构，因为它可能承载着你过去的整理历史，例如目录归类和文件命名。爱看相册扫描照片时会完整保留目录结构和文件名。

- **在数据源中按目录浏览**：数据源页面默认按目录层级显示文件，清楚呈现文件所在位置
- **平铺或树状视图**：支持平铺视图或树状视图浏览文件夹，延续 Picasa 等经典照片应用的风格
- **像资源管理器或访达一样管理**：像在 Windows 资源管理器或 Mac 访达中一样浏览和整理照片，可直接在应用内移动、复制、删除和重命名文件，无需切换到资源管理器或访达
- **Agent 理解目录层级**：照片管理 Agent 会以目录层级作为上下文，更好地识别照片并协助整理

![Screenshot: folder view](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-folder-view.webp?raw=true)

## 10. 在地图上重温回忆

如果照片包含位置信息，爱看相册可以将它们显示在地图上。

- **按地点回看照片**：从地图上快速找到在某个地点拍摄的照片和视频
- **隐私优先**：爱看相册坚持本地优先、隐私优先。你的照片资产始终留在本地，绝不上传云端，包括元数据。

![Screenshot: map](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/map-screenshot.webp?raw=true)

## 11. 我们对隐私的郑重承诺

- **隐私第一**：爱看相册坚持本地优先、隐私优先。你的照片资产始终留在本地，绝不上传云端，包括元数据。
- **原文件保存在你的存储设备上**：可选择电脑、硬盘或 NAS。无需上传原文件，也能汇总并浏览本地照片。
- **离线浏览照片库**：存储在你电脑上的照片，离线时也可浏览和整理。
- **安全保障**：除非你在应用内整理照片时主动选择，否则我们绝不会修改或删除你的照片。默认情况下，删除操作只会把文件移入回收站或废纸篓，让你有恢复误操作的机会。

# ⬇️ 下载

- GitHub（仅桌面端）：[https://github.com/SelfPhotos/SelfPhotos/releases/latest](https://github.com/SelfPhotos/SelfPhotos/releases/latest)
- 官网（桌面端及 Android/iOS App）：[https://selfphotos.com/download](https://selfphotos.com/download)
