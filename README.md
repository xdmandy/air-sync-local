# 🚀 Building WFB-NG from Source on Your **Linux** System

<br>

* 📦 Prebuilt image for Raspberry Pi Zero 2 W: [rpi-zero2w-image 25.01](https://github.com/svpcom/wfb-ng/releases/download/wfb-ng-25.01/wfb-ng_25.01-rpi3.img.gz)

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
sudo apt-get install linux-headers-$(uname -r)
```

#### 📡 Patched WiFi Driver (RTL8812AU or RTL8812EU)

```bash
sudo apt-get install dkms

# For RTL8812AU:
git clone -b v5.2.20 https://github.com/svpcom/rtl8812au.git
cd rtl8812au/

# OR for RTL8812EU:
git clone -b v5.15.0.1 https://github.com/svpcom/rtl8812eu.git
cd rtl8812eu/

# Then install:
sudo ./dkms-install.sh
```

#### 🔐 Install Encryption Library (libsodium)

```bash
git clone https://github.com/jedisct1/libsodium --branch stable
cd libsodium
./configure
make && make check
sudo make install
```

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

### 🧾 Other Important Files:

* **Link Configuration File**:
  `/etc/wifibroadcast.cfg`
  Reference: [Example config](https://github.com/xdmandy/WFB-NG-local/blob/main/drone-side-services/wifibroadcast.cfg)

* **Module Config File**:
  `/etc/modprobe.d/wfb.conf`
  Reference: [Setup-HOWTO.md](https://github.com/xdmandy/WFB-NG-local/blob/main/Setup-HOWTO.md)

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
```
---


## USB Camera Pipeline

A generic GStreamer pipeline for USB cameras using hardware H.264 encoding.

---

### Pipeline Code (for Raspberry Pi boards)

```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! "video/x-raw,width=640,height=480,framerate=30/1" ! videoconvert ! v4l2h264enc ! "video/x-h264,level=(string)4" ! h264parse disable-passthrough=true ! rtph264pay config-interval=1 pt=96 mtu=1400 aggregate-mode=zero-latency ! udpsink host=127.0.0.1 port=5602 sync=false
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

---

> ⚠️ **Important**:
> While pasting this into the `fpv-camera.service`, **add single quotes `' '` around any string that includes brackets** — otherwise the kernel will throw an error at opening brackets.

---

## 👨‍💻 Created by **Vasily** aka *SVPCOM* — [Main Project: wfb-ng](https://github.com/svpcom/wfb-ng)
![](./doc/logo-big.png)

## Success Stories
![](./doc/s1.jpeg)
![](./doc/s2.jpeg)

<p align="center">
  <img src="./doc/ok.gif" alt="Demo" width="600"/>
</p>

> SEE YA BUBYE 🚁
