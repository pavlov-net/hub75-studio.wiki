# Troubleshooting Guide

Common issues and solutions for HUB75 Studio.

---

## Table of Contents
- [Installation Issues](#installation-issues)
- [Display Issues](#display-issues)
- [Network & Connectivity](#network--connectivity)
- [Page & Application Issues](#page--application-issues)
- [Build & Compilation Issues](#build--compilation-issues)
- [Performance Issues](#performance-issues)
- [Getting More Help](#getting-more-help)

---

## Installation Issues

### Device Not Found in Home Assistant

**Symptoms:** Device doesn't appear in Home Assistant after flashing

**Solutions:**

1. **Power cycle the device:**
   - Unplug USB or power
   - Wait 10 seconds
   - Plug back in

2. **Verify Wi-Fi credentials:**
   - Reflash and carefully enter correct SSID/password
   - Check for typos, case sensitivity
   - Ensure no special characters are causing issues

3. **Check network connectivity:**
   - Ensure device and HA are on same network/VLAN
   - Check if mDNS is working on your network
   - Try accessing device by IP address directly

4. **Wait for discovery:**
   - Can take up to 5 minutes for auto-discovery
   - Check **Settings** → **Devices & Services** → **Discovered**

5. **Manually add to ESPHome:**
   - In ESPHome Dashboard, click **+ NEW DEVICE**
   - Select **Skip** when asked to create new
   - Click **Continue** and look for your device

### Wrong Controller Revision Flashed

**Symptoms:** Blank display, device boots but no output

**Solution:**
- Re-flash with the correct firmware for your hardware:
  - Apollo M-1 rev4: `apollo-automation-m1-rev4.factory.yaml`
  - Apollo M-1 rev6: `apollo-automation-m1-rev6.factory.yaml`
  - Adafruit Matrix Portal S3: `adafruit-matrix-portal-s3.factory.yaml`
- Check the revision label on your board (may be on the back if attached to panel)
- **Don't worry** - selecting wrong revision won't brick the device

### USB Permission Denied (Linux)

**Symptoms:** Cannot flash device, permission errors

**Solutions:**

1. **Add user to dialout group:**
   ```bash
   sudo usermod -a -G dialout $USER
   sudo usermod -a -G plugdev $USER
   ```
   Then log out and back in

2. **Or use udev rules:**
   ```bash
   echo 'SUBSYSTEMS=="usb", ATTRS{idVendor}=="303a", ATTRS{idProduct}=="1001", MODE:="0666"' | sudo tee /etc/udev/rules.d/99-esp32.rules
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```

3. **Or use sudo (not recommended for regular use):**
   ```bash
   sudo esphome run <config>.yaml
   ```

---

## Display Issues

### Blank Display / No Output

**Possible Causes & Solutions:**

1. **Wrong firmware revision:**
   - See [Wrong Controller Revision Flashed](#wrong-controller-revision-flashed)

2. **Panel not properly connected:**
   - Check ribbon cable connections
   - Ensure power to LED panels is connected
   - Verify HUB75 cable orientation (notch/key alignment)

3. **Incorrect display configuration:**
   - Check `DISPLAY_W`, `DISPLAY_H`, `DISPLAY_CHAIN_LEN` in substitutions
   - Verify matches your physical panel setup
   ```yaml
   substitutions:
     DISPLAY_W: "64"
     DISPLAY_H: "64"
     DISPLAY_CHAIN_LEN: "1"
   ```

4. **Brightness set to 0:**
   - Check brightness setting in Home Assistant
   - Try increasing via WizMote or HA entity

5. **Power supply issues:**
   - Ensure 5V power supply adequate for your panel size
   - Check all power connections
   - Verify power supply amperage (panels can draw significant current)

### Flickering or Artifacts

**Solutions:**

1. **Reduce brightness:**
   - High brightness can cause power issues
   - Try reducing to 50-75% to test

2. **Check power supply:**
   - Insufficient power causes flickering
   - Use adequate amperage (4A+ for 64x64 panel)
   - Use short, thick power wires

3. **Reduce refresh rate (if modified):**
   - Some panels can't handle high refresh rates
   - Check panel specifications

4. **Check for loose connections:**
   - Reseat ribbon cables
   - Check for damaged cables

### Colors Wrong / Inverted

**Solution:**
- Some panels have different pinouts
- Check HUB75 driver configuration in your controller package
- May need to modify GPIO pin mappings

### Partial Display Working

**Possible Causes:**

1. **Wrong chain length:**
   ```yaml
   substitutions:
     DISPLAY_CHAIN_LEN: "2"  # If you have 2 panels chained
   ```

2. **Panel connection issue:**
   - Check data cable between panels
   - Ensure panels are properly chained (OUT → IN)

3. **Power distribution issue:**
   - Each panel needs adequate power
   - Don't rely on daisy-chained power for large setups

---

## Network & Connectivity

### Device Keeps Disconnecting from Wi-Fi

**Solutions:**

1. **Check Wi-Fi signal strength:**
   - Move closer to access point
   - Use external antenna if supported
   - Consider Wi-Fi range extender

2. **Check for IP conflicts:**
   - Ensure DHCP is working properly
   - Try setting static IP in ESPHome config

3. **Router compatibility:**
   - ESP32 only supports 2.4GHz Wi-Fi
   - Ensure 2.4GHz is enabled on your router
   - Try disabling "band steering" / "smart connect"

4. **Power supply issues:**
   - Insufficient power can cause Wi-Fi dropouts
   - Use quality power supply

### OTA Updates Failing

**Solutions:**

1. **Check Wi-Fi stability:**
   - See above Wi-Fi troubleshooting
   - OTA requires stable connection

2. **Free up memory:**
   - Disable some pages/features temporarily
   - Memory issues can prevent OTA

3. **Use USB flashing instead:**
   - More reliable for major updates
   - Connect via USB and flash

4. **Check Home Assistant and device are on same network:**
   - VLANs and firewall rules can block OTA
   - Temporarily disable firewalls to test

---

## Page & Application Issues

### Page Not Displaying

**Check:**

1. **Page is enabled in config:**
   - Verify page package is uncommented
   - Check YAML syntax is correct

2. **Required variables provided:**
   - See [Pages & Applications](Pages-and-Applications) for requirements
   - Check all required `vars` are set

3. **Entity IDs are correct:**
   - Verify entity IDs exist in Home Assistant
   - Check for typos in entity names

4. **Hardware requirements met:**
   - Audio Spectrum needs microphone (rev6 or Matrix Portal S3)
   - Balls needs accelerometer (Matrix Portal S3)

5. **Check logs for errors:**
   - View ESPHome logs in ESPHome Dashboard
   - Look for initialization errors

### Now Playing Not Showing Album Art

**Requirements:**
- Media Proxy addon installed and running
- `ha_base_url` correctly configured
- Media player entity has album art available

**Check:**

1. **Media Proxy running:**
   - Go to **Settings** → **Add-ons** → **Media Proxy**
   - Should show "Running"

2. **URL configuration:**
   ```yaml
   vars:
     ha_base_url: "http://homeassistant.local:8123"  # Or your HA IP
   ```

3. **Media player has art:**
   - Check in Home Assistant if album art is visible
   - Not all media sources provide art

4. **Network access:**
   - Display can reach Home Assistant
   - No firewall blocking access

### Team Tracker Not Updating

**Check:**

1. **ha-teamtracker installed and configured:**
   - Integration must be set up in Home Assistant
   - Team sensor must be active

2. **Entity ID correct:**
   ```yaml
   vars:
     entity_id: "sensor.team_tracker_nfl_atl"  # Check exact entity ID
   ```

3. **Game is scheduled:**
   - Tracker only shows data when games are scheduled
   - Check sensor state in Home Assistant

4. **Media Proxy for logos:**
   - Team logos require Media Proxy
   - Logos stream via DDP protocol

---

## Build & Compilation Issues

### Out of Memory Errors

**Symptoms:** Build fails with "out of memory" or "not enough space"

**Solutions:**

1. **Disable unused pages:**
   - Comment out pages you don't use
   - Each page consumes memory

2. **Reduce PSRAM usage:**
   - Only applicable to rev6 and Matrix Portal S3
   - Some features require PSRAM

3. **Use rev6 instead of rev4:**
   - Rev6 has 8MB PSRAM for complex configurations
   - Rev4 has no accessible PSRAM

4. **Simplify configuration:**
   - Remove unnecessary features
   - Reduce number of page instances

### Compilation Errors

**Common Causes:**

1. **ESPHome version incompatible:**
   - HUB75 Studio requires ESPHome 2025.10.x+
   - Update ESPHome to latest version

2. **Python version too old:**
   - Requires Python 3.11+
   - Update Python if necessary

3. **Syntax errors in YAML:**
   - Check indentation (use spaces, not tabs)
   - Verify quotes match
   - Check for special characters

4. **Missing dependencies:**
   ```bash
   # Using uv
   uv sync

   # Using pip
   pip install -e .
   ```

### External Component Download Failures

**Solutions:**

1. **Check internet connection:**
   - Device needs to download components from GitHub
   - Verify network access

2. **GitHub rate limiting:**
   - Wait a few minutes and try again
   - Use authentication token (rare)

3. **Specify commit SHA instead of branch:**
   ```yaml
   external_components:
     - source: github://user/repo@abc123def456
   ```

---

## Performance Issues

### Slow / Laggy Display

**Solutions:**

1. **Reduce brightness:**
   - High brightness requires more processing
   - Try 50-75% brightness

2. **Simplify active pages:**
   - Some effects are computationally intensive
   - Disable complex animations

3. **Check memory usage:**
   - Low memory can cause slowdowns
   - Disable unused features

4. **Power supply:**
   - Insufficient power affects performance
   - Use quality, adequate power supply

### Audio Spectrum Choppy

**Solutions:**

1. **Only for devices with microphone:**
   - Rev6 or Matrix Portal S3
   - Rev4 doesn't have microphone

2. **Reduce other active tasks:**
   - Disable other complex pages
   - Audio processing is CPU-intensive

3. **Check sample rate:**
   - Default 16kHz is balanced
   - Higher rates require more processing

---

## Getting More Help

### Enable Logging

View detailed logs in ESPHome Dashboard:

1. Click your device
2. Click **LOGS**
3. Watch for errors during operation

### Useful Log Levels

Adjust in your configuration:
```yaml
logger:
  level: DEBUG  # More verbose logging
```

### Check ESPHome Logs via CLI

```bash
esphome logs <config>.yaml
```

### Report Issues

If you've found a bug:

1. **Check existing issues:**
   - Visit [GitHub Issues](https://github.com/stuartparmenter/hub75-studio/issues)
   - Search for similar problems

2. **Create new issue with:**
   - Detailed description of problem
   - Steps to reproduce
   - ESPHome logs (sanitize IPs/MACs/tokens)
   - Controller type and revision
   - ESPHome and Home Assistant versions
   - Configuration snippets (remove secrets)

3. **Or ask in Discussions:**
   - Visit [GitHub Discussions](https://github.com/stuartparmenter/hub75-studio/discussions)
   - Great for "how do I..." questions
   - Community can help

---

## Still Having Issues?

- **Installation:** See [Installation Guide](Installation)
- **Configuration:** See [Customization Guide](Customization)
- **Pages:** See [Pages & Applications](Pages-and-Applications)
- **WizMote:** See [WizMote Setup](WizMote-Setup)
- **Community:** Visit [GitHub Discussions](https://github.com/stuartparmenter/hub75-studio/discussions)
