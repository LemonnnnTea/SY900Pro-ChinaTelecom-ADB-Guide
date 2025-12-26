<p align="center">
  🌐 <b>Language</b>:
  <a href="README.md">English</a> |
  <a href="README.cn.md">简体中文</a> |
  <a href="README.tw.md">繁體中文</a> |
  <a href="README.ja.md">日本語</a> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.fr.md">Français</a> |
  <a href="README.pt.md">Português</a>
</p>

---


# 🛠 Practical Tutorial (SY900Pro – China Telecom Version, No Flash)

> Target device: **SY900Pro (RK3528) – China Telecom version**
> Core idea: **Use Dangbei Launcher to suppress Telecom launcher + enable ADB + freeze system apps**

---

## 🚀 Quick Version (For advanced users)

1. Install **Dangbei Launcher**, launch it, enable auto-start to override the Telecom launcher
2. Install **ZNAdbSettings** and enable ADB
3. Connect via ADB and enjoy full control

Advanced users can stop here and proceed on their own.

---

## 📦 Device background

SY900Pro (brand: XuanYing QingYun) has two variants:

| Version       | RAM | Storage |
| ------------- | --- | ------- |
| China Mobile  | 2GB | 16GB    |
| China Telecom | 2GB | 8GB     |

There is **no firmware for the Telecom version**.
Flashing the Mobile firmware on a Telecom unit will cause **infinite reboot loops**.

This tutorial applies **only to the Telecom version**.

---

## 🧩 Step 1 – Install Dangbei Launcher

Verified working build:

> Hardware version: v2.0
> App version: 1.7.5

Later versions are not tested.

After powering on the box, it will prompt you to connect to a network.

### ⚠ Network advice

Connect the box to a **Wi-Fi network without Internet access**.

Why:

* If there is no Wi-Fi: the system will constantly pop up network warnings and interrupt APK installation
* If there is Internet: the box may automatically download OTA updates, which could block this method

The safest option is a hotspot without mobile data.

---

### Installation steps

Copy the **Dangbei Launcher APK** to a USB drive and insert it into the box.

Using the Telecom UI:

```
Press “Settings”
→ Device Info
→ Local Media
→ USB Drive
→ Dangbei Launcher APK
→ Install
```

### ⚠ Very important

After installation:

> **You must click “Open”**
> **Do NOT click “Done”**

If you accidentally clicked “Done”, simply install Dangbei again.

---

### Set Dangbei as default launcher

After Dangbei Launcher opens:

```
Dangbei → Settings → Auto start → Enable
```

Reboot the box and confirm it boots into Dangbei instead of Telecom UI.

---

## 🔧 Step 2 – Enable ADB

The system has **no built-in ADB switch**, so we must use a third-party tool.

Install the APK:

> **ZNAdbSettings**

Open it and check:

```
Enable ADB debugging
```

ADB is now active.

---

## 🧑‍💻 ADB tools

You can connect using:

* Android phone: **甲壳虫 ADB Assistant**
* PC: **Happy TV Assistant (开心电视助手)**

Connect to the box via its IP address.

---

## ❄ Step 3 – Freeze Telecom system apps

After connecting via ADB, freeze the following applications:

---

### 1️⃣ Telecom launcher

| Item         | Value                                                        |
| ------------ | ------------------------------------------------------------ |
| App name     | IPTV-SC                                                      |
| Package      | `com.staryea.sclauncher`                                     |
| Activity     | `com.staryea.sclauncher.SplashActivity`                      |
| Install path | `/system/app/S_IPTV_Launcher_1.7.2_202403221940_sign/...apk` |

This is the **Telecom home screen**. It must be disabled.

---

### 2️⃣ Setup Wizard

| Package | `com.android.amt.setupwizard` |
| Activity | `com.android.amt.setupwizard.MainActivity` |

---

### 3️⃣ OTA update service

| Package | `com.changhong.selfupdate` |
| Activity | `com.changhong.selfupdate.MainActivity` |

This prevents the box from automatically updating and re-locking itself.

---

### 4️⃣ TR-069 remote management

| Package | `com.amt.itms` |
| App name | tr069 |

This is the China Telecom remote control service. It should be disabled.

---

You may freeze additional apps based on your own needs.
Once everything is stable, these frozen apps can be uninstalled.

---

## ✅ Final result

At this point, your SY900Pro:

* No longer boots into the Telecom UI
* Can freely install APKs
* Can run Google TV, Kodi, TVBox, etc.
* Supports full ADB access

It is now a normal Android TV box.

---

## 📌 Reference tutorial (community original post)
https://www.znds.com/tv-1259858-24-1.html
