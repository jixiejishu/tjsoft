# 📺 推荐软件合集 · README

> 整理日期：2026.12.30
> 适用于 **Android 7.0 及以上**的 TV 版设备；手机、平板的用法与 TV 版操作类似。

---

## 📑 目录

- [一、TV 版推荐软件安装](#一tv-版推荐软件安装)
  - [1.1 安装方法](#11-安装方法)
  - [1.2 先装两个应用商店](#12-先装两个应用商店)
  - [1.3 默影视](#13-默影视)
  - [1.4 直播软件](#14-直播软件)
  - [1.5 bilibili TV 版](#15-bilibili-tv-版)
  - [1.6 红果 TV 版](#16-红果-tv-版)
  - [1.7 应用管家（可选）](#17-应用管家可选)
  - [1.8 软件更新](#18-软件更新)
- [二、手机 / 平板软件推荐](#二手机--平板软件推荐)

---

## 一、TV 版推荐软件安装

### 1.1 安装方法

机顶盒的软件安装有多种方法：

| 方式 | 说明 |
|---|---|
| **方法 1** | **U 盘复制安装** |
| **方法 2** | **电脑上用「开心电视助手」安装**（网盘内：工具 → 开心电视助手） |
| **方法 3** | **手机 / 电脑下载好软件，推送到机顶盒安装**（如当贝市场、TVBee 助手、影视的推送功能） |

<details>
<summary><b>方法 2 详解：开心电视助手（FStbTool）操作步骤</b></summary>

1. 解压后打开 **FStbTool**，点击主页中间的 **「发现局域网设备」**，打开机顶盒或电视机。
2. 点击 **本地网卡与网段**，选择局域网实际网段（例如 `192.168.0.102（192.168.0.0）/24`），在扫描结果内连接设备。
3. 返回主界面，点击设备；在 **「我的设备」** 界面选择最下面的 **「应用中心」**，等待软件连接成功，提示 **「服务启动成功」**。
4. 两种安装方式：
   - 点击 **应用管理** 右下角，一个个安装；
   - 或到左侧 **「更多功能」** 里单个 / 批量安装。

</details>

---

### 1.2 先装两个应用商店

#### 1）TVBee

- 官网：https://tvbee.net/
- **tvbee-store**：TVBee 应用商店
- **TVBee**：TVBee 助手，可通过分享码分享软件

#### 2）Open Shelf

> 只有 TV 版，手机上实际也能用。

- 项目地址：https://github.com/wingedpanther/openshelf

---

### 1.3 默影视

- 项目地址：https://github.com/Silent1566/webhtv

#### 1.3.1 安装

- 打开 **Open Shelf** → 上方分类选择 **「流媒体」** → 向下翻找 **「默影视」** → 安装；
- 或者直接 **U 盘复制文件**安装。

#### 1.3.2 使用方法


- TV版视频教程：https://mpimg.cn/view.php/58556f59302fcd9e370d63075be63796.mp4


打开默影视 → 选择 **「设置」** 按 **OK** → 弹出界面选择 **「点播」** 按 **OK** → 选择 **「新增」** 按 **OK** → 弹出界面选择 **「请输入配置」**。
> 💡 如果是手机，直接填写接口即可。

**两种填入接口的方法：**

- **方法 1**：手机浏览器扫码或输入访问地址 → 弹出界面最下面选择 **「設定」**（繁体“设定”）→ 在配置中填入接口 → 点 **「確定」**，接口即导入。
- **方法 2**：如果机顶盒的输入法支持手机扫码填入，可直接手机扫码填接口。

<details>
<summary><b>多线路接口（四选一，一次导入多个接口）</b></summary>

```
https://gh-proxy.org/https://raw.githubusercontent.com/jixiejishu/tvboxinformation/main/tvboxtools/jk/dxl/T%26S.txt
```

```
https://cdn.jsdelivr.net/gh/jixiejishu/tvboxinformation@main/tvboxtools/jk/dxl/T%26S.txt
```

```
https://gitlab.com/jixiejishu/tvboxinformation/-/raw/main/tvboxtools/jk/dxl/T&S.txt
```

```
https://fastlink.cokey.xyz/f/RNBYso/T&S.txt
```

> 备注：这四个接口是一样的，**四选一** 即可。

</details>

#### 1.3.3 切换线路 / 恢复出厂设置

- 填入接口后点 **确定**。
- **点播** → 右边 **小房子** 右边即是 **切换线路**。
- **直播** 会随着点播自动切换点播内的直播线路。

**恢复出厂设置：**

> 设置 → 个性设置 → 向下滑动 → **「重置 APP」**

接口隔段时间地址会变，如需重新导入、又不想一个个删除，直接 **重置 APP**。

#### 1.3.4 切换站点

- 按返回回到主页，**左上角图标右边的文字**，选择后按 **OK**，即可切换不同站点。
- 主页里的 **直播** 进去就是直播；点 **菜单** 进行各种设置。若接口内有多个直播线路，这里可以切换；若点播线路里没有直播接口，这里就无效。

#### 1.3.5 其他的影视软件

默影视是众多 **“影视”** 软件的一个版本，如需可安装其他版本，但很多 **“影视”** 版本 **包名相同，不能共存**。

> ⚠️ 原版影视和许多开发版本的设置比较保守，**没有重置功能**，需要用应用商店或系统自带功能删除软件数据。

**推荐软件：**

- **星落**：和影视类似的播放器（星落 TV 版 / 星落手机版）

---

### 1.4 直播软件

#### 1.4.1 柠檬 IPTV 直播

- **安装**：U 盘复制文件安装
- 项目地址：https://github.com/jia070310/lemonTV

#### 1.4.2 zbds

- **安装**：U 盘复制文件安装
- **分辨率有点低**
- 项目地址：https://github.com/vbskycn/iptv
- 直播：https://live.zbds.top/
- App 下载：https://izbds.com/aztv/

#### 1.4.3 Free TV

- 项目地址：https://github.com/wangjiayun110-art/iptv-web
- 导航网址：https://nav.freetv.us.ci/
- 项目内提供 App 下载：
  - **freetv-app**：没有港澳界面
  - **gangtaitong（视界通）**：有港澳节目

#### 1.4.4 星河电视

- **安装**：U 盘安装

---

### 1.5 bilibili TV 版

- **BT**：U 盘复制文件安装，扫码登录即可使用。
- **Open Shelf** 里有很多第三方版本，可找新版的。

---

### 1.6 红果 TV 版

#### 1.6.1 HGTV（手机、电视通用）

- **TVBee 应用商店** → 首页 **「社区星选」** → **「无广影音」** → 向下滑动选择 **HGTV**。
- 打开软件后选择 **TV**；如果是手机则选择 **「手机」**。
- 或直接 **U 盘复制文件**安装。
- 也可以试试里面的 **红果短剧 TV**。

#### 1.6.2 仙果 TV

- **安装**：U 盘复制文件安装

---

### 1.1.7 应用管家（可选）

- 发布地址：https://www.52pojie.cn/thread-2139359-1-1.html
- 下载网盘：https://share.feijipan.com/s/ZHVcIJIu
- **安装**：U 盘复制文件安装

---

### 1.1.8 软件更新

| 软件 | 更新方式 |
|---|---|
| 大部分软件 | **Open Shelf** 可更新 |
| 其余软件 | 一般在 **设置 → 关于软件** |
| 影视 / 默影视 | 设置 → 软件版本 |
| 仙果 / 星落 / 星河 | 需要 **手动更新** |

---

## 二、手机 / 平板软件推荐

### 2.1 影视类软件

> 在网盘内 **「其他的网盘」** 里。

1. **默影视** — 参考 TV 版推荐安装

- 手机版版视频教程：https://mpimg.cn/view.php/61f7eebee818a2e56fe5850842595a77.mp4


2. **星落手机版** — 参考 TV 版推荐安装
3. **HGTV** — 参考 TV 版推荐安装

### 2.2 音乐软件

#### 1）洛雪

- 官网：https://lxmusic.toside.cn/
- 项目地址（电脑版）：https://github.com/lyswhut/lx-music-desktop
- 项目地址（手机版）：https://github.com/lyswhut/lx-music-mobile

#### 2）MusicFree

- 官网：https://musicfree.catcat.work/
- 项目地址（安卓版）：https://github.com/maotoumao/MusicFree
- 项目地址（电脑版）：https://github.com/maotoumao/MusicFreeDesktop

### 2.3 应用商店

#### 1）Appteka

> GitHub 上的开源、破解版、小众软件。

- 官网：https://apptekas.net.cn/
- 备用：https://appteka.store/

#### 2）komi-store

> GitHub 上的各种开源软件。

- 官网：https://komistore.app/
- 项目地址：https://github.com/komi-store/komi-store

#### 3）Neon Store

> 主打开源。

- 项目地址：https://github.com/NeoApplications/Neo-Store

---

<div align="center">

⭐ 如对你有帮助，欢迎收藏本合集

</div>
