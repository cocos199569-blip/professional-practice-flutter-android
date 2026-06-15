# 专业实践（二）第15周 Flutter Android 真机运行展示项目

本项目用于《专业实践（二）》第15周课堂练习，延续第14周 Flutter Web 入门与 GitHub 小组协作实践。

本周只使用一种协作方式：**组长创建原始仓库，组员 Fork 后提交 Pull Request，组长审核并合并**。组员不直接 push 组长仓库的 `main` 分支，也不要求组长把组员加入 collaborator。

项目目标不是比拼复杂功能，而是形成一份真实项目验收证据：代码协作记录、PR 记录、Review 记录、真实 Android 手机运行照片和 README 展示。

## 课堂下载与环境准备

课堂校内下载站：

```text
http://10.50.2.92/course-mobile-week15/
```

下载站提供 Android Studio、Flutter SDK、Android Platform-Tools、Android Command-line Tools 和 `checksums.sha256`。每组优先保障一台主运行电脑跑通。下载慢时，可以使用 U 盘、移动硬盘或局域网共享互相拷贝；拷贝后仍必须在本机运行检查命令。

建议先阅读讲义中的“Step 2：先解决下载问题”和“Step 2.5：前置避坑清单”。课堂最容易卡住的是：GitHub 推送认证、中文或空格路径、USB 文件传输模式、厂商 USB 调试权限、Gradle 首次构建下载、PR 目标仓库和 README 图片路径。

## 运行前避坑清单

- Flutter SDK 和本项目路径尽量使用短英文路径，例如 `C:\dev\flutter` 和 `C:\dev\professional_practice_flutter_android`。
- 本课程 GitHub 远程地址使用 HTTPS。
- GitHub HTTPS 推送不能使用账号密码；如果 `git push` 报 password authentication removed，请使用 Git Credential Manager、Personal Access Token 或 GitHub Desktop 完成认证。
- token 不能发群、不能截图、不能写进 README 或代码。
- 组长创建 GitHub 仓库时要创建空仓库，不要勾选 README、`.gitignore` 或 license。
- 手机连接电脑后，USB 模式选择文件传输 / MTP / 传输文件，并在手机上允许 USB 调试。
- `flutter pub get` 和 Gradle 下载不是同一件事。第一次 `flutter run` 卡在 `Running Gradle task 'assembleDebug'` 时，按讲义中的 Gradle / Maven 国内仓库小节检查。
- 真机照片建议压缩到 2MB 到 5MB 左右，README 图片路径大小写要和文件名完全一致。

## 运行要求

进入项目根目录后执行：

```bash
flutter pub get
flutter analyze
flutter test
flutter run
```

如果有多台设备，先查看设备：

```bash
adb devices
flutter devices
```

再指定 Android 设备运行：

```bash
flutter run -d 设备ID
```

## Android 真机连接检查

连接 Android 手机后，建议先检查：

```bash
adb devices
flutter devices
```

`adb devices` 中设备状态必须是：

```text
device
```

如果是 `unauthorized`，请解锁手机并点击允许 USB 调试。

## 小组分工

| 角色       | 修改位置 | 任务 |
|----------| --- | --- |
| 组长 王宝龙   | GitHub 仓库 | 创建仓库、维护 main、审核 PR、组织真机运行 |
| 组员 A 陈薇  | `lib/main.dart` | 修改 `projectTitle` 和 `projectSlogan` |
| 组员 B 肖新宇 | `lib/main.dart` | 修改 `members` 中的小组成员姓名和分工 |
| 组员 C 崔艳梅 | `lib/main.dart` | 修改 `androidTasks` 中的真机运行任务 |
| 组员 D 王宝龙 | `lib/main.dart` 和 `README.md` | 修改 `evidenceNotes`，补充 README 真机照片说明 |

## Android 真机运行照片

完成真机运行后，把照片保存为：

```text
images/android-real-device.jpg
```

然后在 README 中引用：

```markdown
![Android 真机运行照片](images/android-real-device.jpg)
```

### 照片合格标准

- 真实 Android 手机正在运行本 Flutter 应用。
- 不能是 Web 截图、Android 模拟器截图或桌面录屏。
- 不能是手机直接截图（必须由第二部手机拍摄）。
- 必须拍到手持手机的手。
- 照片中不得包含 token、账号密码、聊天记录、身份证号等隐私信息。
- 照片文件名统一使用英文：`android-real-device.jpg`，放入 `images/` 目录。
- 照片大小建议压缩到 2MB~5MB，避免文件过大导致加载缓慢。

### 照片提交流程（组员 D 整理）

1. 真机运行成功后，由第二部手机拍摄手持运行照片。
2. 将照片保存为 `images/android-real-device.jpg`。
3. 确认 README 中已使用相对路径 `![Android 真机运行照片](images/android-real-device.jpg)` 引用。
4. 通过 Pull Request 将照片和 README 更新提交到组长仓库。
5. 在 GitHub 仓库页面确认照片能正常显示。
6. 将照片同步发到小组群，供全组确认和存档。

### 照片不合格的常见情况

| 情况 | 是否合格 |
|------|---------|
| 第二部手机拍摄手持 Android 真机运行 | 合格 |
| 手机自带截屏 | 不合格 |
| Android 模拟器截图 | 不合格 |
| Flutter Web 浏览器截图 | 不合格 |
| 只拍到桌面没有手 | 不合格 |
| 看不出屏幕内容 | 不合格 |
| 照片中含有隐私信息 | 不合格 |

提交照片后，下面应显示本组真机运行效果：

![Android 真机运行照片](images/android-real-device.jpg)

如果这里暂时显示不出图片，说明还没有提交 `images/android-real-device.jpg`，或 README 路径需要检查。
