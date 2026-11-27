# 🚀 Building AIR-SYNC from Source on Your **Linux** System

![](./doc/logo-big.png)

<br>

* 📦 Prebuilt image for Raspberry Pi Zero 2 W: [rpi-zero2w-image 25.01](https://github.com/svpcom/wfb-ng/releases/download/wfb-ng-25.01/wfb-ng_25.01-rpi3.img.gz)
- [air-sync documentation](https://docs.google.com/document/d/1DDVXWFAcXWPuiAwciX0p9jeOeI02KPexm7AYCbD8o1M/edit?usp=sharing)

  <br>

> **This README is your one-stop guide to building and setting up WFB-NG locally.**

---

## ⚙️ Getting Started on Your Local Machine

### Installing Dependencies

> 💡 **Skip this section if you're using the preconfigured image.** Only follow these steps if you're building locally.

#### 📦 System Build Tools and Headers:

```bash
sudo apt-get install build-essential
sudo apt-get install bc
sudo apt-get install libelf-dev
sudo apt-get install linux-headers-$(uname -r) ##for ubuntu linux
sudo apt install raspberrypi-kernel-headers ##for raspberry pi
sudo apt-get install git
```

#### 📡 Patched WiFi Driver (RTL8812AU or RTL8812EU)

```bash
sudo apt-get install dkms
```
**For RTL8812AU:**
```bash
git clone -b v5.2.20 https://github.com/svpcom/rtl8812au.git
cd rtl8812au/
sudo ./dkms-install.sh
```
**OR for RTL8812EU:**
```bash
git clone -b v5.15.0.1 https://github.com/svpcom/rtl8812eu.git
cd rtl8812eu/
sudo ./dkms-install.sh
```
### TO CHECK IF RIGHT DRIVERS ARE INSTALLED RUN 
``` bash
ethtool -i wlan0
```
and ensure that it show right driver: rtl88xxau_wfb or rtl8812eu
---

#### 🔐 Install Encryption Library (libsodium)

```bash
git clone https://github.com/jedisct1/libsodium --branch stable
cd libsodium
./configure
make && make check
sudo make install
```


---

### 🧾 Other Important Files:

* **Link Configuration File**:
  `/etc/wifibroadcast.cfg`
  Reference: [Example config](https://github.com/xdmandy/WFB-NG-local/blob/main/drone-side-services/wifibroadcast.cfg)

* **Module Config File**:
  `/etc/modprobe.d/wfb.conf`
  Reference: [Setup-HOWTO.md](https://github.com/xdmandy/WFB-NG-local/blob/main/Setup-HOWTO.md)

---

##  Installing WFB-NG

You can install **WFB-NG** using either the **release** or the **master** branch.

#### 📦 Release 25.01:

```bash
curl -s https://apt.wfb-ng.org/public.asc | sudo gpg --dearmor --yes -o /usr/share/keyrings/wfb-ng.gpg
echo "deb [signed-by=/usr/share/keyrings/wfb-ng.gpg] https://apt.wfb-ng.org/ $(lsb_release -cs) release-25.01" | sudo tee /etc/apt/sources.list.d/wfb-ng.list
sudo apt update
sudo apt install wfb-ng
```

#### 🛠️ Master Branch (Latest):

```bash
curl -s https://apt.wfb-ng.org/public.asc | sudo gpg --dearmor --yes -o /usr/share/keyrings/wfb-ng.gpg
echo "deb [signed-by=/usr/share/keyrings/wfb-ng.gpg] https://apt.wfb-ng.org/ $(lsb_release -cs) master" | sudo tee /etc/apt/sources.list.d/wfb-ng.list
sudo apt update
sudo apt install wfb-ng
```

---

## 🛠️ Local Build Setup Instructions

If you're **not** using a pre-flashed image, follow these steps:

1. Create required systemd services manually.
2. Edit necessary configuration files.
3. Continue with setup (same as image users after this step).

> 🔔 **Pre-flashed image users can skip ahead to the [Service Editing Section](#editing-services-post-creation-or-flash).**

---

##  Creating Required Services (Local Build Only)

> ⚠️ Do this **only** if you're building WFB-NG from source (not using a pre-made image).

### 🎥 `fpv-camera` service (Drone side only)

Path: `/etc/systemd/system/fpv-camera.service`

### 📺 `fpv-video` service (GCS side only)

Path: `/etc/systemd/system/fpv-video.service`


---

## ✏️ Editing Services (Post Creation or Flash)

Once the services are created or already exist on the preconfigured image:

###  Modify `fpv-camera`:

```bash
sudo nano /etc/systemd/system/fpv-camera.service
```

* ✅ Comment out the test video section. (red)
* ✅ Uncomment the section using **V4L2**. (green)
* 🔁 Reboot the device:
![img](./doc/camera_service.jpeg)

```bash
sudo reboot
```

---

## 📘 Learn More

📄 **Detailed Explanation of `wifibroadcast.cfg`:**
Read my personal documentation [here](https://docs.google.com/document/d/1DDVXWFAcXWPuiAwciX0p9jeOeI02KPexm7AYCbD8o1M/edit?tab=t.3xfzwcd4pwhj#bookmark=id.8seu4da2v4ol)

---

## 🔐 Copying & Pasting Keys (Drone Side)

### Generate Encryption Key

```bash
wfb_keygen
```

### 📥 Copy Key from GCS:

```bash
scp pi@<ip-of-gcs>:/etc/drone.key /home/<your-username>/<folder>
```

### 📤 Paste Key to Drone:

```bash
scp /home/<your-username>/<file> pi@<ip-of-drone>:/etc/
```

---

## ✅ Final Setup: Start Services

Make sure these files exist in `/etc/systemd/system/wifibroadcast.services.wants`:

* `wifibroadcast@drone`
* `wifibroadcast@gs`

### 🚁 On the **Drone** side:

```bash
sudo systemctl enable wifibroadcast@drone
sudo systemctl enable fpv-camera
sudo reboot
```

### 💻 On the **GCS** side:

```bash
sudo systemctl enable wifibroadcast@gs
sudo systemctl enable fpv-video
sudo reboot
```
---

## 🛠️ TROUBLESHOOT

- 🔍 MAIN Commands to Check Link State
```bash
wfb-cli drone    
wfb-cli gs        
```
- 📸 Refer to the example outputs here:
![](./doc/drone.jpeg)
![](./doc/gs.jpeg)

- If wfb-cli says disconnected, your service has exited with some error, to see or check what's the error run these commands 
```bash
sudo journalctl -xu wifibroadcast@drone 
sudo journalctl -xu wifibroadcast@gs

#To clear logs
sudo journalctl --vacuum-size=1M
sudo journalctl --vacuum-time=1s
```
---


## USB Camera Pipeline

A generic GStreamer pipeline for USB cameras using hardware H.264 encoding.

---

### Pipeline Code (for Raspberry Pi boards)

```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! "video/x-raw,width=640,height=480,framerate=30/1" ! videoconvert ! v4l2h264enc ! "video/x-h264,level=(string)4" ! h264parse disable-passthrough=true ! rtph264pay config-interval=1 pt=96 mtu=1400 aggregate-mode=zero-latency ! udpsink host=127.0.0.1 port=5602 sync=false
```
**Working Pipeline for IMX179 Waveshare Usb Cam (GENERIC)**

```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! "video/x-raw,width=1280,height=720,framerate=15/1" ! v4l2convert ! v4l2h264enc ! "video/x-h264,level=(string)4" ! h264parse disable-passthrough=true ! rtph264pay config-interval=1 pt=96 mtu=1400 aggregate-mode=zero-latency ! udpsink host=192.168.1.1 port=5600 sync=false
```

---

### Pipeline Code (for NVIDIA boards)

```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! 'video/x-raw,width=640,height=480,framerate=30/1' ! videoconvert ! v4l2h264enc ! video/x-h264,level=(string)4 ! h264parse disable-passthrough=true ! rtph264pay config-interval=1 pt=96 mtu=1400 aggregate-mode=zero-latency ! udpsink host=127.0.0.1 port=5602 sync=false
```
![](./doc/wfb.png)

---

## 📝 Usage Notes

* **Camera Resolution Check**:
  Before running the pipeline, verify your camera's supported resolutions:

  ```bash
  v4l2-ctl --all --device /dev/videoX
  ```

  Replace `X` with your camera's device number (e.g., `video0`).

* **Hardware H.264 Encoding**:
  This pipeline uses `v4l2h264enc`, which utilizes Raspberry Pi’s hardware encoder.

* **Performance Note**:

  * Currently uses `videoconvert` (CPU usage \~60%).
  * *Potential Optimization*: Replace `videoconvert` with `v4l2convert` for lower CPU usage (may cause CAPS errors, test required).


## IP CAMERA
  
 - For IP camera use below pipeline format to send video from your ip camera
```bash
gst-launch-1.0 rtspsrc protocols=tcp location=rtsp://user:password@192.168.1.123:554/Streaming/Channels/101 ! udpsink host=127.0.0.1 port=5602 sync=false
```
 - If you drone side shows traffic on `trunc` packets then we need to reduce size of the packet, add below string to above pipeline
```bash
rtph264pay aggregate-mode=zero-latency mtu=1300 config-interval=1
```

---

> ⚠️ **Important**:
> While pasting this into the `fpv-camera.service`, **add single quotes `' '` around any string that includes brackets** — otherwise the kernel will throw an error at opening brackets.

---

## 🦸🔋POWER LEVEL DESCRIPTION
<br>

Setting `wifi_txpower = -100` in  `/etc/wifibroadcast.cfg` for 8812au will set mininal power (set -3000 for max power)
Settings `in /etc/wifibroadacast.cfg` will **always override** `rtw_tx_pwr_idx_override=xxx` in `/etc/modprobe.d/wfb.conf`

Let's explain power behavior:

By default (if no wfb-ng exists) wifi can control power dynamically. But wfb-ng doesn't use default wifi stack and need to fix power to some value.
This can be done:

1.  In `/etc/modprobe.d/wfb.conf` via `rtw_tx_pwr_idx_override=xxx` it will set internal power register to specified value. For 8812xx cards is it from 1 to 63. Actual output power depends from card. Pros: set tx power for all cards in the system. Cons: the same as pros

2. `wifi_txpower` in `/etc/wifibroadcast.cfg`  . Will set tx power for specific card (using iw utility).  Values are from 100 to 3000 (for 8812xx it will be conveted to internal card register by dividing 50).  By histrorical reasons 8812au need to specify negative values (for 8812eu - positive). Pros: per-card power setting. Cons: the same as pros

### ⚠️ BEWARE:
- Setting too high power can burn your card
- Setting high values can lead to amplifier saturation and you will produce noise instead of real signal

**MAIN**

- If you want to increase power till 20dBm then editing tx value in `/etc/wifibroadcast.cfg` will be fine 
BUT
- If you want to override CRDA restrictions edit value in `/etc/modprobe.d/wfb.conf` specifically `options 88XXau_wfb rtw_tx_pwr_idx_override=1`, let x be your required power in dBm so value to put in rtw will be given by (x*100)/50

> ⚠️ BEAWARE : THE VALUES YOU PUT IN `/etc/modprobe.d/wfb.conf` will directly go into registers and will not be restricted by kernel saftey regelations so you can easily toast your card up...
  

---
# Theory
WFB-ng puts the wifi cards into monitor mode. This mode allows to send and receive arbitrary packets without association and waiting for ACK packets.

- [WFB-ng design and protocol description](https://github.com/xdmandy/WFB-NG-local/blob/main/wfb-ng-std-draft.md)
- [Analysis of Injection Capabilities and Media Access of IEEE 802.11 Hardware in Monitor Mode](https://github.com/svpcom/wfb-ng/blob/master/doc/Analysis%20of%20Injection%20Capabilities%20and%20Media%20Access%20of%20IEEE%20802.11%20Hardware%20in%20Monitor%20Mode.pdf)
- [802.11 timings](https://github.com/ewa/802.11-data)

**Sample usage chain:**
```bash
Camera --[RTP stream (UDP)]--> wfb_ng --//--[ RADIO ]--//--> wfb_ng --[RTP stream (UDP)]--> gstreamer --> Display
```

- For encoding video from OpenIPC-based security camera connected via ethernet to your PC or SBC you don't need a special pipeline. Just set `outgoing` to `udp://your_ip_address:5602` in `majestic.yaml`

- For encoding video from a Raspberry Pi Camera (obsolete, latency is high comparing to OpenIPC):

```bash
raspivid -n  -ex fixedfps -w 960 -h 540 -b 4000000 -fps 30 -vf -hf -t 0 -o - | \
               gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=1 pt=35 ! udpsink sync=false host=127.0.0.1 port=5602
```
- For encoding video from Logitech C920 camera (obsolete, camera is EOL many years ago):
```bash
gst-launch-1.0 uvch264src device=/dev/video0 initial-bitrate=6000000 average-bitrate=6000000 iframe-period=1000 name=src auto-start=true \
               src.vidsrc ! queue ! video/x-h264,width=1920,height=1080,framerate=30/1 ! h264parse ! rtph264pay ! udpsink host=localhost port=5602
```
- To decode:
```bash
gst-launch-1.0 udpsrc port=5600 caps='application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264' \
               ! rtph264depay ! avdec_h264 ! clockoverlay valignment=bottom ! autovideosink fps-update-interval=1000 sync=false
```
# 👨‍💻 Forked and worked up upon main project wfb-ng by **Vasily** aka *SVPCOM* — [Main Project: wfb-ng](https://github.com/svpcom/wfb-ng)


## Success Stories
![](./doc/s1.jpeg)
![](./doc/s2.jpeg)

<p align="center">
  <img src="./doc/ok.gif" alt="Demo" width="600"/>
</p>

> SEE YA BUBYE 🚁
