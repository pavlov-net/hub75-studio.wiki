# HUB75 Studio Installation Guide

This guide walks you through installing the HUB75 Studio firmware and integrating it with Home Assistant.

---

## Requirements

* A supported HUB75 controller (see [Supported Hardware](https://github.com/stuartparmenter/hub75-studio#supported-hardware) for latest list)
  - Apollo Automation M‑1 (rev4 or rev6)
  - Adafruit Matrix Portal S3
* [ESPHome](https://esphome.io/) **2025.12.x+**
* [Home Assistant](https://www.home-assistant.io/) **2025.12.x+**

---

## Step 1: Connect Your Device

1. Plug your controller into your computer using a USB cable.
2. Open the [HUB75 Studio Web Installer](https://stuartparmenter.github.io/hub75-studio/).  

![install-page](https://github.com/user-attachments/assets/fad76705-e25f-4b0a-b56a-4dd6d1ad3717)

---

## Step 2: Select Your Controller

Select your controller type from the Web Installer. For Apollo M‑1 controllers, the revision is printed on the board.
> ⚠️ If your controller is already attached to a panel, the revision label is on the inside, so you may need to detach it to check.

* If you choose the wrong controller/revision, don't worry—you won't brick the device. You might just get a blank display and can simply try a different option.

![rev6-controller](https://github.com/user-attachments/assets/8cce518e-98d6-4bf5-be8d-81377761c8c9)


---

## Step 3: Flash the Firmware

1. In the Web Installer, click **Connect**.  
2. Select the USB port your controller is connected to.  
3. Click **Install `stuartparmenter.hub75-studio`**.  

📷 *Image placeholder: screenshot of Web Installer showing connect + install buttons.*

The tool will erase, flash, and install the firmware. Once finished:

- You will be prompted to **set up Wi-Fi**.  
- You will then be asked to **add the device to Home Assistant**.  

👉 If you don’t already have ESPHome set up in Home Assistant, install the **ESPHome integration** first.

---

## Step 4: Adopt the Device in ESPHome

To unlock advanced features, install the **ESPHome Builder add-on** in Home Assistant and adopt your device.

1. In Home Assistant, go to ESPHome and choose **Adopt** for your device.
2. ESPHome will generate a configuration based on your controller and re-flash the device.
   *This may take a few minutes depending on your hardware.*

📷 *Image placeholder: screenshot of ESPHome showing Adopt dialog.*

After adoption:
- Automatic firmware updates from the Web Installer stop.
- You now have full control over configuration, including adding pages and features.  

---

## Step 5: Allow device to perform Home Assistant actions (optional)

In the ESPHome integration settings, click on the settings wheel next to your device.  Check "Allow the device to perform Home Assistant actions."  This allows the device to get things like your weather forecast.

---

## Step 6: Customize Your Configuration

The base configuration for your controller is available here:

- [apollo-automation-m1-rev4.yaml](https://github.com/stuartparmenter/hub75-studio/blob/main/apollo-automation-m1-rev4.yaml)  
- [apollo-automation-m1-rev6.yaml](https://github.com/stuartparmenter/hub75-studio/blob/main/apollo-automatio-m1-rev6.yaml)  
- [adafruit-matrix-portal-s3.yaml](https://github.com/stuartparmenter/hub75-studio/blob/main/adafruit-matrix-portal-s3.yaml)  

You can always pull the latest updates for your adopted device from these files.

See the [Customization Guide](Customization) for detailed information on configuring your device.

---

## Optional Features

Some packages are included but disabled by default. To enable them, uncomment their entries in your ESPHome config.

Example: enabling the **Now Playing** page:

```yaml
    "Now Playing" media player page
    - path: packages/pages/now-playing.yaml
      vars:
        uid: "living_room"
        page_friendly_name: "Now Playing - Living Room"
        ha_base_url: "http://homeassistant.local:8123"
        media_player_entity: "media_player.living_room"
```

📷 *Image placeholder: screenshot of Now Playing page running on M-1.*

Other optional pages include:
- Music visualizer
- Media/video streaming (YouTube, GIFs, etc.)
- Custom dashboards

---

## Streaming GIFs, Videos, and YouTube

To stream animated GIFs, videos, or YouTube content to your display, you must also install the **[Media Proxy](https://github.com/stuartparmenter/media-proxy)** for Home Assistant.

1. Follow the instructions in the [media-proxy-addon repository](https://github.com/stuartparmenter/media-proxy-addon).
2. Once installed, your device can connect through media-proxy to handle streaming sources.
3. Configure ESPHome packages that use media streaming, and they will automatically route through the add-on.

📷 *Image placeholder: screenshot of streaming video playing on display.*

---

## Next Steps

Once installed and adopted, you can:
- Add your own custom LVGL pages.
- Change the number or layout of panels.
- Enable advanced effects like real-time audio visualization or video streaming.

---

✨ That’s it! Your HUB75 controller is now ready to use with Home Assistant.
