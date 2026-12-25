<h1 align="center">
  <img src="https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/logo.png?raw=true" height="80" alt="Self Photos Logo" />
  <p>Self Photos</p>
</h1>

<p align="center">English | <a href="./README.zh.md">中文</a> | <a href="./README.de.md">Deutsch</a> | <a href="./README.es.md">Español</a> | <a href="./README.fr.md">Français</a> | <a href="./README.hi.md">हिन्दी</a> | <a href="./README.it.md">Italiano</a> | <a href="./README.ja.md">日本語</a> | <a href="./README.pt.md">Português</a> | <a href="./README.ru.md">Русский</a></p>

**Self Photos** is a **cross-platform photo and video management desktop app** built with Rust. It supports Windows, macOS, and Linux (coming soon), and has Android and iOS apps for backing up phone albums to your computer. Core features include:

**All your photos, finally in one place — let your personal photo AI Agent organize them for you.**

<p align="center">
  <a href="https://github.com/SelfPhotos/SelfPhotos/releases/latest/"><b>⬇️ Download Desktop App (Windows / macOS)</b></a>
  &nbsp;|&nbsp;
  <a href="https://selfphotos.com/download"><b>⬇️ Download Desktop & Android/iOS App</b></a>
</p>

## ✨ Core Features

- 💽 **Unified media library**: scan photos and videos from your computer, phones, external drives, WebDAV, and NAS (over SMB), and bring them together into one local library; flexible scan paths, exclude rules, file-size thresholds, real-time file monitoring, and manual rescanning for network sources.
- 📱 **Automatic phone backup**: pair the mobile app with the desktop app on the same local network to automatically back up original photos and videos from Android and iOS to your computer.
- 📱 **Flexible phone backup**: back up by album, date range, or type (photos / videos); keep original quality with no compression; sync favorites and albums; use album names for backup folders; customize backup directories, subfolder rules, and filename rules; manage multiple devices independently; back up Live Photos; optionally migrate old data when changing backup paths or rules.
- ⌨️ **Desktop-style browsing**: grid, waterfall, carousel, and rotate layouts; resizable thumbnails; drag to select multiple photos; drag-select across groups; adaptive grid layout; group photos by day; smooth browsing for large libraries.
- 🗓️ **Timeline browsing**: automatically organize by shooting time, infer capture dates when metadata is missing, quickly jump to dates and years, and hover to show a calendar view.
- 👀 **Hover preview and video playback**: hover to quickly preview photos and videos, play videos directly in the app, and hover over a video to see its progress.
- 😀 **Face recognition**: automatically group the same person together, with naming, pinning, custom person covers, hiding people, searching by person, finding group photos, person photo counts, and resetting person clustering when needed.
- 🔍 **AI image search**: describe content in natural language to accurately find photos and videos, search videos, read text in images with OCR, or search by filename.
- 🔎 **Advanced search and filters**: unified search entry in the top bar, combined filters across multiple pages, capture date, people, city, rating, Live Photo status, time of day, photo shape, file size, file format, image dimensions, phone brand, and more.
- 🗂️ **Smart categories**: AI recognizes scenes in photos and videos and groups similar moments into about 90 tags across groups such as animals, food and drinks, and natural scenery, with filtering, sorting, and search.
- ✨ **Agent-powered organization**: use the dedicated photo library management agent in the sidebar for in-depth search and organizing albums; it can understand images, find the right photos, create folders, query path info, list directories, copy or move files, and use OCR and smart categories.
- 🔗 **MCP support**: connect Self Photos to general-purpose AI Agents such as ChatGPT Desktop, Claude Desktop, WorkBuddy, Codex Desktop, Cursor, GitHub Copilot, and Cline to search, understand, and organize your photo library through MCP.
- 🧹 **Duplicate cleanup**: detect duplicate files between local disks and NAS; group by directory; sort and batch-select; keep only files in a folder; move selected files to the recycle bin with one click, or delete directly from SMB shares after confirmation.
- 📁 **Preserve folder structure**: display media by local folder structure, browse in flat or tree view, tiled folder list, remember expanded folder tree state, and move, copy, delete, and rename files or folders directly.
- 🗂️ **Rich organization**: star-rate photos and videos synced to XMP; edit EXIF metadata, capture time, and location; dedicated pages for videos and screenshots; find and manage photos without capture time or without location.
- 🗺️ **Map memories**: review photos on a map by location, browse by city, view a timeline in the map panel, and resize the map sidebar; location information stays local only.
- 📚 **Themed albums**: collect photos from different sources into albums for organization without moving original files; albums remember source devices and support rating, filters, and batch actions.
- 🧰 **Productive tools**: task center and task queue, notification center, import and device management, backup migration, cache management and cleanup, locate in folder, copy files to the clipboard, drag folders into the app to add scan paths, keyboard shortcuts, system tray / menu bar behavior, auto updates, new themes, and first-launch guide.
- 🔒 **Privacy commitment**: photos always stay local and are never uploaded to the cloud. Keep originals on your own storage and browse your library offline.
- 🖥️ **Cross-platform desktop app**: built with Rust for Windows and macOS, with Linux coming soon; includes automatic updates, multi-language support, and native system integration.


[![Watch the Self Photos introduction video](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-introduction-poster.jpg?raw=true)](https://selfphotos.com)

> 👏 Join [Discord](https://discord.gg/VCqXcAz6Js) | Follow on [X(Twitter)](https://x.com/wikkefly)

## 1. Scan PC/Mac/Linux Drives, Phones, WebDAV and NAS Photos, and Bring Them Together in One Place

Self Photos can scan photos and videos from your computer, external drives, and NAS, and index scattered memories into one local media library. Browse photos from computers, phones, external drives, and network storage in one place.

- **Build a unified local library**: automatically extract shooting time, location, and other information from EXIF metadata, and display it on the timeline and map pages
- **Scan local drives**: add photos from folders across your computer
- **Back up your phone**: back up Android or iPhone photos to your computer
- **Scan external drives**: browse photos and videos on portable drives
- **Scan NAS media**: scan and index photos and videos on NAS directly through SMB, without copying files to your computer first
- **Connect WebDAV storage**: bring photos from WebDAV-compatible storage into your library
- **Flexible scan rules**: specify scan paths, exclude folders, and configure nested path rules; set a file-size threshold to filter out icons, cache images, and other small files
- **File monitoring and manual scanning**: monitor local drive changes in real time (added, deleted, or moved) and update the library automatically; non-local data sources such as NAS can be updated with one-click scanning
- **Live Photo detection**: when a photo and a video with the same filename are found in the same directory, automatically associate them as a Live Photo

![Screenshot: scan select](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/scan-screenshot.png?raw=true)

## 2. Back Up Mobile Albums to Your Computer

Install the Self Photos mobile app and pair it with the desktop app on the same local network to back up photos and videos from Android and iOS devices to your computer or an external drive.

- **Automatic backup**: after selecting mobile albums, new photos and videos sync automatically to your computer
- **Back up by date range**: back up only photos and videos from a recent period, or choose the full time range
- **Back up by type**: choose to back up only photos, only videos, or both by default
- **Original quality**: save original photos and videos without compression or quality loss
- **Independent multi-device management**: set separate backup folders for different phones, with rules for generated subfolders and filenames, such as `E:/Backup/iPhone 16 Pro Max/2025/2025-12/2025.12.01_IMG_1234.jpg`
- **Local network transfer**: backups do not use mobile data; speed depends on your local network and disk performance

![Screenshot: mobile app](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/screenshot-mobile.png?raw=true)

## 3. Revisit Memories by Timeline

Self Photos automatically organizes your library by the actual shooting time of photos and videos, parsing EXIF metadata to extract accurate shooting times.

- **Fast date jumping**: quickly jump to a specific year, month, or day using the timeline and date navigation
- **Smooth browsing for large libraries**: optimized desktop experience that stays fluid even with millions of photos
- **Hover preview**: hover to quickly preview photos and videos, making browsing and filtering much faster
- **Built-in video player**: play videos directly in the app, with format support depending on your system codecs

![Screenshot: timeline](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/timeline.png?raw=true)

## 4. Face Recognition

Self Photos intelligently recognizes faces in photos and videos, automatically groups the same person into a manageable person, and makes them available across the timeline, folder, and other pages.

- **Automatic face grouping**: intelligently recognize faces in photos and videos, and automatically merge multiple faces of the same person into one person for centralized display
- **Name and pin people**: name recognized people and pin them so you can quickly find the important ones
- **Search by person**: search for photos and videos by person in any photo list
- **Find group photos**: select multiple people at the same time to quickly find photos that include all of them
- **Hide people you don't want to see**: hide any person with one click if you don't want them to appear while browsing
- **Custom person cover**: change the cover photo for each person and choose the most representative one

![Screenshot: face recognition](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/face-recognition.png?raw=true)

## 5. AI Image Recognition, Advanced Search and Smart Categories

Self Photos includes built-in AI models that understand the content of photos and videos, and lets you search your library directly using natural language.

- **AI content recognition**: AI models intelligently recognize subjects, scenes, and details in photos and videos, powering search by text
- **Natural language search**: enter natural language to search for matching photos and videos, without manual tagging
- **Accurate long queries**: feel free to search with long sentences, such as "a child playing with a blue balloon while their parents kiss in the background," and the AI will accurately find the target photo and rank it first
- **Smart categories**: common themes are categorized by default, so you can view results as soon as you open them

### Advanced Search

Describe a scene, find a video, read text in images with OCR, or search by filename.

- **Find images by description**: describe what you are looking for in natural language
- **Search videos**: find videos in your library by content
- **Search text in images (OCR)**: locate photos containing text
- **Search filenames**: find files directly by name
- **Combine dozens of filters**: stack conditions such as capture date, people, and location. For example, find a Live Photo featuring a friend, taken at night in a particular city last year. Filter by capture date, people, city, rating, Live Photo status, time of day, photo shape, file size, file format, image dimensions, phone brand, and more.

![Screenshot: advanced search](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-advanced-search.webp?raw=true)

### Smart Categories

AI recognizes scenes in your photos and groups similar moments, so you can revisit the memories you have in mind. Common scenes are organized automatically, including meals together, birthdays, weddings, camping, hiking, sunsets, beaches, flowers, cats, dogs, museums, hot pot, cycling, skiing, fireworks, swimming, castles, ruins, documents, maps, receipts, tickets, cakes, fruit, desserts, barbecue, bread, lakes, forests, rivers, snow, waterfalls, trees, leaves, horses, rabbits, birds, and ocean.

![Screenshot: smart categories](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-smart-catalog.webp?raw=true)

![Screenshot: AI search](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/vision-search.png?raw=true)

## 6. An Agent That Organizes Your Photo Library

Tell your AI Agent how you want your photos organized. It can understand images, find the right photos, and create folders or albums to take the job from search through filing.

- **Read and understand images**: AI Agents can understand the content of your photos
- **Find photos**: ask for the photos you have in mind and let the Agent find them
- **Create folders**: let the Agent organize photos into folders
- **Create albums**: let the Agent collect photos into albums

![Screenshot: agent organizing a photo library](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-agent-case.webp?raw=true)

## 7. Connect Your Library to the AI Agents You Use

Through MCP, compatible general-purpose AI Agents can use Self Photos as a shared media layer to search, understand, and organize photos in their own workflows.

Works with clients such as Claude, Codex Desktop, WorkBuddy, OpenClaw, Hermes, Cursor, GitHub Copilot, and Cline.

See the [MCP connection guide](https://selfphotos.com/en/third-party-app-mcp-access) for desktop app setup steps.

![Screenshot: connect to Self Photos via MCP](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/connect-to-selfphotos-via-mcp.webp?raw=true)

## 8. Duplicate Detection and One-Click Cleanup

- **Duplicate detection**: intelligently identify duplicate photos and videos, including duplicates between local disks and NAS
- **Group by directory**: automatically aggregate duplicates by the directory name they live in, so you can review and clean them one directory at a time; this matches real-world duplicate patterns, where duplicate files often appear in two similar directories
- **Manual or automatic selection**: in each duplicate group, manually choose which photos to delete, or sort by file name, path, size, or duplicate count and choose to keep the first, last, or files in the current directory
- **One-click cleanup**: after batch selection, move selected photos to the recycle bin. For files on SMB, where there is no recycle bin, the app will ask before permanently deleting so you don't lose the chance to recover them.

![Screenshot: duplicate detection](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/duplicate.png?raw=true)

## 9. Browse and Manage by Local Folder Structure

Services like Google Photos and Immich de-emphasize folder structure. As a local photo manager, Self Photos respects the folder structure you already have, because it may carry your past organization history, such as folder grouping and file naming. When Self Photos scans your photos, it keeps your folder structure and filenames intact.

- **Browse by folder in data sources**: the data source page shows files in a folder hierarchy by default, clearly presenting where files are located
- **Flat or tree view**: browse your folders in a flat view or a tree view, in the spirit of classic photo apps like Picasa
- **Manage like a file explorer or Finder**: browse and organize photos just as you would in Windows File Explorer or Finder on Mac, and move, copy, delete, and rename files directly in the app, without switching to Explorer or Finder
- **Agents understand folder hierarchy**: the photo-management agent uses folder hierarchy as context to better recognize photos and help you organize them

![Screenshot: folder view](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-folder-view.webp?raw=true)

## 10. Revisit Memories on a Map

If your photos include location information, Self Photos can show them on a map.

- **Review photos by place**: quickly find photos and videos taken at a location from the map
- **Privacy first**: location information is used only locally for indexing and display, never uploaded to the cloud

![Screenshot: map](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/map-screenshot.png?raw=true)

## 11. Albums

In addition to automatic organization by time, location, and folder, Self Photos includes albums for actively collecting travel, family, project, holiday, or theme-based media.

- **Create themed albums**: collect photos and videos from different sources and dates into one album
- **Keep original files in place**: albums organize and display media without moving the original files
- **Great for long-term collections**: weddings, baby growth, travel collections, creative assets, and more can each have their own album

![Screenshot: album](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/album.png?raw=true)

## 12. Our Strong Commitment to Privacy

- **Privacy first**: Self Photos is local-first and privacy-first. Your photo assets always remain local, and are never uploaded to the cloud, including metadata.
- **Keep originals on your storage**: choose a computer, hard drive, or NAS. You can bring together and browse local photos without uploading the originals.
- **Browse your library offline**: photos stored on your computer are available to browse and organize when you're offline.
- **Safety guarantee**: we never modify or delete your photos unless you choose to do so while organizing in the app. By default, deletions only move files to the recycle bin or trash, giving you a chance to recover from mistakes.

# ⬇️ Download

- GitHub (Desktop only): [https://github.com/SelfPhotos/SelfPhotos/releases/latest](https://github.com/SelfPhotos/SelfPhotos/releases/latest)
- Official website (Desktop & Android/iOS app): [https://selfphotos.com/download](https://selfphotos.com/download)
