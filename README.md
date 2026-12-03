# 芯片工作助手（OPPO Find X9 Ultra 专用定制版）

## 3 分钟云端生成 APK 安装包（无需电脑装 Android Studio）

1. 打开 https://github.com 注册或登录账号，点击右上角 **+** -> **New repository**，新建一个仓库（名字随便填，比如 `chip-work-helper`）。
2. 解压本压缩包，把 `ChipWorkHelper` 文件夹里的全部文件（包含 `.github` 隐藏文件夹、`app`、`build.gradle.kts`、`settings.gradle.kts`、`gradle.properties`）上传到仓库根目录。
   - 提示：如果用网页上传，建议先点 **Add file -> Upload files**；注意部分系统默认隐藏 `.github` 文件夹，上传时确保 `.github/workflows/build-apk.yml` 也传上去了（或者直接在 GitHub 网页点 **Actions -> set up a workflow yourself** 把 `build-apk.yml` 的内容粘贴进去）。
3. 切到仓库顶部的 **Actions** 标签页，等待约 2~3 分钟变成绿色勾号。
4. 点进这次构建记录，滑到最底部 **Artifacts**，点击 **ChipWorkHelper-APK** 下载并解压，把里面的 `ChipWorkHelper.apk` 直接安装到 OPPO Find X9 Ultra 即可。

## 装到 Find X9 Ultra 后的 4 步防漏响设置

打开软件点击右上角 **【防杀/测试】**：
1. 依次点完页面里的 1~4 项权限按钮（精确闹钟、锁屏全屏通知、关闭电池优化）。
2. 在应用详情里开启：**允许自启动**、**允许完全后台行为**、**允许锁屏显示 / 后台弹出界面**。
3. 在手机最近任务列表里，下拉把【芯片工作助手】**加锁**。
4. 点一下 **【测试双闹钟撞车排队】** 后立刻锁屏，5 秒后亲测锁屏亮屏、强震动、滑掉第 1 个立刻响第 2 个。
