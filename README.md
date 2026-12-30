# Muse 客户端（iOS 16.3 巨魔版）

为 iOS 16.3 设备做的 Muse 网页版套壳客户端。官方 Muse App 要求 iOS 18，旧系统装不了；这个 App 把 muse.ai 网页版装进一个原生外壳，巨魔（TrollStore）安装，永久有效、无需签名续期。

> 本项目与 Meta / Muse 官方无关，是个人自制的网页套壳工具。登录的是你自己的 Muse 账号，数据走 muse.ai 官方服务，本 App 不收集、不上传任何数据。

## 适合谁

- iPhone 是 iOS 16.0–16.6.1，有巨魔（TrollStore），装不了官方 Muse App
- 想在手机桌面有个 Muse 图标，点开直接用，不想每次开浏览器

## 功能

- 全屏打开 muse.ai，无浏览器边框，深色高级简洁界面
- 保持登录：关掉重开不用重新登录，并记住上次停留的页面
- 底部原生毛玻璃工具栏：后退 / 前进 / 主页 / 刷新 / 分享
- 下拉刷新、侧滑返回、键盘跟手收起
- 登录弹窗（提示 / 确认 / 输入）原生接管，登录流程不卡死
- 文件下载可正常保存到 App 文档目录，完成有震动提示
- 外链（如其他 App 的链接）自动跳系统处理
- 断网显示重试页，不白屏
- 切后台时任务切换器显示 M 标志页，不露聊天内容
- 长按刷新按钮：清缓存重新加载，但不清 Cookie、不掉登录
- 长按主页按钮：切换桌面版 / 移动版网页
- 麦克风 / 相机 / 相册权限预置，语音输入、拍照发送可用

## 已知限制（先说清）

- 这是套壳，流畅度上限是 muse.ai 网页版在你手机上的表现；网络慢时加载还是慢
- 没有推送通知（网页版没有，套壳也变不出来）
- 网页版没有的功能，这里也没有

## 安装

1. 到本仓库 Releases 下载最新 `MuseClient.tipa`
2. 用巨魔（TrollStore）打开安装
3. 打开 App，登录你的 Muse 账号即可

要求：iOS 16.0+，已安装巨魔。没有巨魔的设备无法安装（未签名包）。

## 自己编译（没有 Mac 也行）

本项目用 GitHub Actions 云端编译，不需要本地 Mac：

1. Fork 本仓库
2. 改任何文件推到 `main`，或在 Actions 页手动运行 `Build MuseClient tipa`
3. 编译成功后，Releases 里会出现 `build-<运行号>`，附件就是 `MuseClient.tipa`

编译流程：XcodeGen 生成工程 → xcodebuild 无签名编译（部署目标 iOS 16.0）→ ldid 注入权限 → 打包 `.tipa`。

## 项目结构

```
MuseClient/
  MuseClientApp.swift   App 入口
  ContentView.swift     全部界面与逻辑（WebView、工具栏、弹窗、下载）
  Info.plist
project.yml             XcodeGen 工程配置
entitlements.plist      巨魔权限（platform-application / no-sandbox）
scripts/make_icon.py    图标生成（深青渐变 + 白色 M）
.github/workflows/build.yml  GitHub Actions 编译
```

## 常见问题

**打开白屏 / 加载失败？**
先看网络；点重试页的「重新加载」；还不行就长按刷新按钮清缓存。

**登录后关掉再开要重新登录？**
正常不会。若发生，长按刷新清缓存后重新登录一次。

**为什么不用官方 App？**
官方 App 要求 iOS 18。iOS 16.3 设备只能用网页版，这个套壳就是把网页版做成 App 的样子。

**安全吗？**
代码全部开源在本仓库，登录走 muse.ai 官方页面，本 App 不经手你的密码。安装包请只从本仓库 Releases 下载，不要用来路不明的改包。
