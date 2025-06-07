
# Local Build Setup Instructions

If you're building **WFB-NG locally** (not using a pre-flashed image), you will need to:

1. **Create necessary services**.
2. **Manually edit certain configuration files**.
3. Continue with the standard setup process (same as for flashed images).

> 💡 **If you're using a pre-flashed image**, all services and configurations are already present. Skip ahead to the [Setup section](#final-setup).

---

# Creating Services (For Local Builds Only)

You need to manually create and enable the following services:

- `fpv-camera`: For video capture on the drone side. Path: `/etc/systemd/system/fpv-camera.service`
- `fpv-video`: For video reception and display on the GCS side.
- `wifibroadcast@drone`: Main link transmission service for the drone.
- `wifibroadcast@gs`: Main reception service for the GCS.

Also, create the following configuration files:

- `/etc/wifibroadcast.cfg`: Defines link and transmission parameters. Refer to the repository examples.
- `/etc/modprobe.d/wfb.conf`: Required module config. Refer to the [Setup-HOWTO](https://github.com/svpcom/wfb-ng/wiki/Setup-HOWTO) in the repo.

---

# Editing Services (Post Creation or Flash)

Once the above services are in place (or if you're using the flashed image):

### Update `fpv-camera` service as follows:

```bash
sudo nano /etc/systemd/system/fpv-camera.service
```

- **Comment out** the test video pipeline section.
- **Uncomment** the section using the **V4L2 kernel** pipeline.
- Then **reboot** the device.

---



We have to create a cfg over main cfg to make changes according to user requriments so make a configuration file in both side as follows below <br>
In your local system, go to `/etc/` and create a file if this file is not present `wifibroadcast.cfg`. Refer to the scripts given in the above repository. This is the main service that contains all the main link channel configurations and other troubleshooting solutions. This is the file to modify.

There are two services in `/etc/systemd/system/`:
- `fpv-camera`: This is the drone-side service.
- `fpv-video`: This is for the GCS side.

These services contain the main pipelines for starting the camera service using GStreamer and transmitting the feed to the GCS side.

Refer to the above repository for these services.

---

# Copying and Pasting Keys for Drone Side

Generate a key using the command below:
```bash
wfb_keygen
```
<button onclick="navigator.clipboard.writeText('wfb_keygen')"></button>

Run this command to copy from GCS (you should be on the same network as GCS):
```bash
scp pi@ip-of-gcs:/etc/drone.key /home/yourusername/path-to-folder
```
<button onclick="navigator.clipboard.writeText('scp pi@ip-of-gcs:/etc/drone.key /home/yourusername/path-to-folder')"></button>

To paste to the drone:
```bash
scp /home/yourusername/path-to-file pi@ip-of-drone:/etc/
```
<button onclick="navigator.clipboard.writeText('scp /home/yourusername/path-to-file pi@ip-of-drone:/etc/')"></button>

---

# Final Setup
After installing wfb-ng and all other dependencies, you should have two files in `/etc/systemd/system/wifibroadcast.services.wants`:
- `wifibroadcast@drone`
- `wifibroadcast@gs`

These services need to be started for broadcasting. By below commands

For the **drone side**, run:
```bash
sudo systemctl enable wifibroadcast@drone
sudo systemctl enable fpv-camera
sudo reboot
```
<button onclick="navigator.clipboard.writeText('sudo systemctl enable wifibroadcast@drone\nsudo systemctl enable fpv-camera\nsudo reboot')"></button>

For the **GCS side**, run:
```bash
sudo systemctl enable wifibroadcast@gs
sudo systemctl enable rtsp
sudo systemctl enable fpv-video
sudo systemctl enable osd # can skip this if osd is not required
sudo reboot
```
<button onclick="navigator.clipboard.writeText('sudo systemctl enable wifibroadcast@gs\nsudo systemctl enable rtsp\nsudo systemctl enable fpv-video\nsudo systemctl enable osd\nsudo reboot')"></button>

You should get your output on GCS. These commands can be run on local ubuntu system as GCS as well, but services need to be set up properly.
But if you have flashed SD cards with image then just run above commands in respective sides and it will configure itself and start broadcasting 

### Default Image Passwords:
- **For Pi Zero 2W**: `pi@raspberry`
- **For Radxa**: `rock@rock`

<h3>🔧 TROUBLESHOOT</h3>

###MAIN Commands For troubleshooting 
```bash 
wfb-cli drone #for Drone
wfb-cli gs #for ground station 
```

<p>If you're getting a problem in setting the link, try the following settings:</p>

<ol>
  <li>Go to the WiFi configuration file located in <code>/etc/</code> by running:
    <pre><code>sudo nano /etc/wifibroadcast.cfg</code></pre>
    <button onclick="navigator.clipboard.writeText('sudo nano /etc/wifibroadcast.cfg')"></button>
  </li>

  <li>In that file, set the following values on <strong>both</strong> the <strong>drone</strong> and <strong>GCS</strong> side:
    <pre><code>stbc = 0
ldpc = 0</code></pre>
  </li>

  <li>Then run the wifibroadcast services again and check if the link appears.</li>
</ol>

<blockquote><strong>Note:</strong> If the link is established after doing this, the issue might be with your WiFi card. Some non-authentic AU cards often cause this problem.</blockquote>

<h1>USB Camera Pipeline</h1>
<p>A generic GStreamer pipeline for USB cameras using hardware H.264 encoding (Raspberry Pi).</p>

<h2>Pipeline Code</h2>
<pre><code class="language-bash">gst-launch-1.0 v4l2src device=/dev/video0 ! "video/x-raw,width=640,height=480,framerate=30/1" ! videoconvert ! v4l2h264enc ! "video/x-h264,level=(string)4" ! h264parse disable-passthrough=true ! rtph264pay config-interval=1 pt=96 mtu=1400 aggregate-mode=zero-latency ! udpsink host=127.0.0.1 port=5602 sync=false</code></pre>

<h2>Usage Notes</h2>
<ol>
  <li>
    <strong>Camera Resolution Check</strong>:<br>
    Before running the pipeline, verify your camera's supported resolutions with:<br>
    <pre><code class="language-bash">v4l2-ctl --all --device /dev/videoX</code></pre>
    Replace <code>X</code> with your camera's device number (e.g., <code>video0</code>).
  </li>
  <li>
    <strong>Hardware H.264 Encoding</strong>:<br>
    This pipeline uses <code>v4l2h264enc</code> (Raspberry Pi's hardware encoder).
  </li>
  <li>
    <strong>Performance Note</strong>:<br>
    <ul>
      <li>Currently uses <code>videoconvert</code> (CPU usage ~60%).</li>
      <li><em>Potential Optimization</em>: Replacing <code>videoconvert</code> with <code>v4l2convert</code> may reduce CPU usage but may cause CAPS errors (needs testing).</li>
    </ul>
  </li>
</ol>
<ol>
<ul>
<li>While Pasting this into fpv-camera service add single quotes(') where ever there is bracket else the kernel will through error at opening brackets.</li>
</ul>
</ol>
