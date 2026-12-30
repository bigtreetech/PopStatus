# BIQU PopStatus U1

[English](#english) · [简体中文](#简体中文) · [Installation guide](https://neo.bttwiki.com/en/docs/more-series/pop-module/popstatus/) · [安装指南](https://neo.bttwiki.com/zh/docs/more-series/pop-module/popstatus/)

PopStatus is an LED light bar for the **Snapmaker U1**. It shows printer status and print progress, and can also react to sound.

PopStatus 是适用于 **Snapmaker U1** 的状态灯条，可显示打印机状态和打印进度，也支持音频律动。

## Firmware / 固件下载

| Version / 版本 | Web OTA | Status / 状态 |
| --- | --- | --- |
| **V1.1.0** | [pop_status_v1.1.0.bin](Firmware/v1.1.0/pop_status_v1.1.0.bin) | Latest / 最新版 |
| V1.0.0 | [pop_status_v1.0.0.bin](Firmware/v1.0.0/pop_status_v1.0.0.bin) | Previous / 历史版本 |

**V1.1.0** · 1,298,864 bytes · SHA-256

```text
b254c11c248875e91687cb493b36d6995424e238bda7ece4c6d424456356f13f
```

## English

### Update to V1.1.0

1. Open [pop_status_v1.1.0.bin](Firmware/v1.1.0/pop_status_v1.1.0.bin) and click **Download raw file** on GitHub. This file is for the PopStatus U1 web updater. Do not install it on the printer or flash it at address `0x0`.
2. Open the PopStatus web interface at its LAN IP address. If you are connected to the PopStatus hotspot, use [http://192.168.254.1/](http://192.168.254.1/) unless you changed the hotspot IP.
3. Follow the steps for the version **currently installed**.

   | Current version | Steps |
   | --- | --- |
   | V1.0.0 | Go to **Settings → Firmware Update → Select .bin file**. Choose the downloaded file. **The upload starts immediately.** |
   | V1.1.0 | Go to **Settings → Firmware update**, choose the file, click **Update firmware** and confirm. |

4. Keep PopStatus powered and the page open until the device restarts. Reopen **Settings** and check that **Firmware update** shows **V1.1.0**.

### What changed in V1.1.0

- **Lights** shows the current effect and print progress. Preview another printer state's effect separately and use the color wheel, HEX or HSL to set its color.
- **Printer** keeps trying to reconnect after a Moonraker connection drops. While Wi-Fi is online, retries are spaced about 10 seconds apart. Select **Stop reconnecting** to cancel.
- **Wi-Fi** lists each network name once. The device reports whether a Wi-Fi or hotspot password is saved without sending the saved password back to the page.

### First-time setup

1. Connect your phone or computer to the hotspot whose name starts with `Pop_Status_`. The default password is `987654321`. Open [http://192.168.254.1/](http://192.168.254.1/).
2. Choose a language and connect PopStatus to a 2.4 GHz Wi-Fi network on the same LAN as the printer. You can find the PopStatus LAN address under **Settings → Wi-Fi & IP**.
3. In **Printer**, leave the Moonraker port at `7125` unless your printer uses a different port. Click **Scan** and select the U1, or enter the printer's IP address or hostname. Click **Connect** and wait for **Connected**.
4. In **Lights → Advanced mode**, customize **Idle**, **Prep**, **Printing**, **Paused**, **Done** and **Error** separately. Choose **Audio** for sound-reactive lighting.

## 简体中文

### 升级到 V1.1.0

1. 打开 [pop_status_v1.1.0.bin](Firmware/v1.1.0/pop_status_v1.1.0.bin)，在 GitHub 文件页点击 **Download raw file** 下载。此文件仅供 PopStatus U1 网页升级使用，请勿上传到打印机或从 `0x0` 地址整片烧录。
2. 在浏览器中输入 PopStatus 的局域网 IP。若连接的是设备热点，默认地址为 [http://192.168.254.1/](http://192.168.254.1/)。修改过热点 IP 时，请使用修改后的地址。
3. 根据设备**当前安装的版本**操作。

   | 当前版本 | 操作步骤 |
   | --- | --- |
   | V1.0.0 | 进入**设置 → 固件更新 → 选择 .bin 文件**，选中下载的固件后**立即开始上传**。 |
   | V1.1.0 | 进入**设置 → 固件升级**，选择文件，点击**开始升级**并确认。 |

4. 升级期间保持供电，不要关闭网页。设备重启后重新打开**设置**，确认**固件升级**旁显示 **V1.1.0**。

### V1.1.0 更新内容

- **灯光控制**页面同时显示当前灯效和打印进度。可单独预览其他打印状态的灯效，并使用色轮、HEX 或 HSL 调色。
- **Moonraker 连接**意外中断后，PopStatus 会在 Wi-Fi 在线时每隔约 10 秒重试一次。在**打印机**页面点击**停止自动重连**即可取消。
- **Wi-Fi** 搜索结果中的同名网络只显示一次。设备仅向网页报告 Wi-Fi 和热点密码是否已保存，不再回传已保存的密码。

### 首次连接

1. 手机或电脑连接名称以 `Pop_Status_` 开头的热点，默认密码为 `987654321`。打开 [http://192.168.254.1/](http://192.168.254.1/)。
2. 选择语言，将 PopStatus 连接到与打印机处于同一局域网的 2.4 GHz Wi-Fi。连接后可在**设置 → Wi-Fi 与 IP** 中查看 PopStatus 的局域网 IP。
3. 进入**打印机**页面，Moonraker 端口默认为 `7125`，如有修改请填写实际端口。点击**搜索**并选择 U1，也可手动输入打印机 IP 或主机名。点击**连接**，等待显示**已连接**。
4. 在**灯光控制 → 高级模式**中分别设置**空闲、准备、打印、暂停、完成、报错**六种状态的灯效。选择**音频律动**可让灯光跟随环境声音变化。

## Controller enclosure / 控制板外壳

[Top cover / 上盖 STL](PopStatus%20PCB%20casing%20printout/Top%20cover.stl) · [Bottom cover / 下盖 STL](PopStatus%20PCB%20casing%20printout/Bottom%20cover.stl)
