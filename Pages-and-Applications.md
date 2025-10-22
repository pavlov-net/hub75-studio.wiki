# Pages & Applications

HUB75 Studio includes a collection of ready-to-use pages that integrate with Home Assistant. Each page is implemented as a modular package that can be included in your ESPHome configuration.

---

## Table of Contents
- [Clock](#clock)
- [Clock & Weather Dashboard](#clock--weather-dashboard)
- [Now Playing](#now-playing) ⚡
- [Team Tracker](#team-tracker) ⚡
- [Audio Spectrum](#audio-spectrum) 🎤
- [Visual Effects](#visual-effects)
- [Pong](#pong)
- [MSR-2 Radar](#msr-2-radar)
- [Countdown Timer](#countdown-timer) ⚡
- [QR Code](#qr-code) ⚡
- [DDP Stream](#ddp-stream)
- [BIOS](#bios)

> ⚡ = Supports multiple instances | 🎤 = Requires microphone

---

## Clock

Simple clock display using the Spleen monospace font.

**Hardware Requirements:** None
**Multi-Instance Support:** No
**Required Variables:**
- `page_friendly_name` - Display name shown in Home Assistant

**Example Configuration:**
```yaml
packages:
  remote_package_files:
    url: https://github.com/stuartparmenter/hub75-studio
    ref: main
    files:
      - path: packages/pages/clock.yaml
        vars:
          page_friendly_name: "Clock"
```

---

## Clock & Weather Dashboard

Full-featured dashboard showing time, weather, and person status with Material Design Icons.

**Hardware Requirements:** None
**Multi-Instance Support:** No
**Required Variables:**
- `page_friendly_name` - Display name shown in Home Assistant
- `weather_entity` - Weather entity from Home Assistant (e.g., `weather.home`)
- `high_entity` - Sensor for daily high temperature
- `low_entity` - Sensor for daily low temperature
- `alarm_entity` - Alarm control panel entity
- `person_a` - First person entity
- `person_b` - Second person entity
- `person_a_icon` - MDI icon for first person (e.g., `"\U000F040A"`)
- `person_b_icon` - MDI icon for second person (e.g., `"\U000F0B8F"`)

**Example Configuration:**
```yaml
- path: packages/pages/clock-dashboard.yaml
  vars:
    page_friendly_name: "Clock Dashboard"
    weather_entity: "weather.home"
    high_entity: "sensor.weather_today_high"
    low_entity: "sensor.weather_today_low"
    alarm_entity: "alarm_control_panel.example_alarm"
    person_a: "person.alice"
    person_b: "person.bob"
    person_a_icon: "\U000F040A"
    person_b_icon: "\U000F0B8F"
```

---

## Now Playing

Displays currently playing music with album art, track information, and progress bar. Album art is streamed via DDP protocol.

**Hardware Requirements:** Requires [Media Proxy](https://github.com/stuartparmenter/media-proxy-addon)
**Multi-Instance Support:** ⚡ Yes (use unique `uid` for each media player)
**Required Variables:**
- `uid` - Unique identifier for this instance (e.g., `"living_room"`)
- `page_friendly_name` - Display name shown in Home Assistant
- `ha_base_url` - Home Assistant base URL (e.g., `"http://homeassistant.local:8123"`)
- `media_player_entity` - Media player entity to track

**Example Configuration (Single Instance):**
```yaml
- path: packages/pages/now-playing.yaml
  vars:
    uid: "living_room"
    page_friendly_name: "Now Playing - Living Room"
    ha_base_url: "http://homeassistant.local:8123"
    media_player_entity: "media_player.living_room"
```

**Example Configuration (Multiple Instances):**
```yaml
# Living Room
- path: packages/pages/now-playing.yaml
  vars:
    uid: "living_room"
    page_friendly_name: "Now Playing - Living Room"
    ha_base_url: "http://homeassistant.local:8123"
    media_player_entity: "media_player.living_room"

# Bedroom
- path: packages/pages/now-playing.yaml
  vars:
    uid: "bedroom"
    page_friendly_name: "Now Playing - Bedroom"
    ha_base_url: "http://homeassistant.local:8123"
    media_player_entity: "media_player.bedroom"
```

**Page ID for WizMote:** `page_now_playing_${uid}` (e.g., `page_now_playing_living_room`)

---

## Team Tracker

Live sports scores and game status from [ha-teamtracker](https://github.com/vasqued2/ha-teamtracker). Displays team logos via DDP, scores, and intelligent game status.

**Hardware Requirements:** Requires [Media Proxy](https://github.com/stuartparmenter/media-proxy-addon) and [ha-teamtracker](https://github.com/vasqued2/ha-teamtracker)
**Multi-Instance Support:** ⚡ Yes (track multiple teams)
**Required Variables:**
- `uid` - Unique identifier for this instance (e.g., `"falcons"`)
- `page_friendly_name` - Display name shown in Home Assistant
- `entity_id` - Team tracker sensor entity

**Example Configuration (Multiple Teams):**
```yaml
# Atlanta Falcons
- path: packages/pages/teamtracker.yaml
  vars:
    uid: "falcons"
    page_friendly_name: "Team Tracker - Falcons"
    entity_id: "sensor.team_tracker_nfl_atl"

# Manchester United
- path: packages/pages/teamtracker.yaml
  vars:
    uid: "manutd"
    page_friendly_name: "Team Tracker - Man United"
    entity_id: "sensor.team_tracker_epl_manu"
```

**Page ID for WizMote:** `teamtracker_${uid}` (e.g., `teamtracker_falcons`)

---

## Audio Spectrum

Real-time audio visualization using the built-in microphone. Displays FFT spectrum bars with peak indicators.

**Hardware Requirements:** 🎤 Requires microphone (Apollo M-1 rev6 only)
**Multi-Instance Support:** No
**Required Variables:**
- `page_friendly_name` - Display name shown in Home Assistant

**Example Configuration:**
```yaml
- path: packages/pages/audio-spectrum.yaml
  vars:
    page_friendly_name: "Audio Spectrum"
```

**Page ID for WizMote:** `fx_as_page`

---

## Visual Effects

Collection of canvas effects including fireworks, fireplace, aurora, and circles. Effect can be selected at runtime via Home Assistant select entity.

**Hardware Requirements:** None
**Multi-Instance Support:** No
**Required Variables:**
- `page_friendly_name` - Display name shown in Home Assistant

**Available Effects:**
- Fireworks
- Fireplace
- Aurora
- Circles

**Example Configuration:**
```yaml
- path: packages/pages/fx.yaml
  vars:
    page_friendly_name: "Visual Effects"
```

**Page ID for WizMote:** `fx_page`

---

## Pong

Classic Pong game with human-like AI players featuring reaction delay, acceleration, jitter, and intentional misses.

**Hardware Requirements:** None
**Multi-Instance Support:** No
**Required Variables:**
- `page_friendly_name` - Display name shown in Home Assistant

**Example Configuration:**
```yaml
- path: packages/pages/pong.yaml
  vars:
    page_friendly_name: "Pong"
```

**Customization:** AI behavior, speeds, and sizes can be customized via substitutions in the page package.

**Page ID for WizMote:** `page_pong`

---

## MSR-2 Radar

Visualization for MSR-2 presence detection with sweeping beam, zone indicators, energy bars, and presence timeout.

**Hardware Requirements:** MSR-2 sensor configured in Home Assistant
**Multi-Instance Support:** No
**Required Variables:**
- `page_friendly_name` - Display name shown in Home Assistant
- `msr2_prefix` - Prefix for MSR-2 entities (e.g., `"ld2450"`)

**Example Configuration:**
```yaml
- path: packages/pages/msr-2-radar.yaml
  vars:
    page_friendly_name: "MSR-2 Radar"
    msr2_prefix: "ld2450"
```

**Page ID for WizMote:** `radar`

---

## Countdown Timer

Visual countdown timer display with automatic time formatting. Shows live countdown from Home Assistant timer entities.

**Hardware Requirements:** None
**Multi-Instance Support:** ⚡ Yes (multiple timers)
**Required Variables:**
- `uid` - Unique identifier for this instance (e.g., `"kitchen"`)
- `page_friendly_name` - Display name shown in Home Assistant
- `entity_id` - Timer entity to display

**Example Configuration:**
```yaml
- path: packages/pages/timer.yaml
  vars:
    uid: "kitchen"
    page_friendly_name: "Timer - Kitchen"
    entity_id: "timer.kitchen_timer"
```

**Page ID for WizMote:** `page_timer${uid}` (e.g., `page_timerkitchen`)

---

## QR Code

Display custom QR codes on your matrix.

**Hardware Requirements:** None
**Multi-Instance Support:** ⚡ Yes (multiple QR codes)
**Required Variables:**
- `uid` - Unique identifier for this instance
- `page_friendly_name` - Display name shown in Home Assistant
- `qr_code_text` - Text/URL to encode in QR code

**Example Configuration:**
```yaml
- path: packages/pages/qr.yaml
  vars:
    uid: "wifi"
    page_friendly_name: "QR Code - WiFi"
    qr_code_text: "WIFI:T:WPA;S:MyNetwork;P:MyPassword;;"
```

**Page ID for WizMote:** `qr_${uid}` (e.g., `qr_wifi`)

---

## DDP Stream

Video/GIF streaming via DDP protocol with WebSocket control. Stream animated GIFs, videos, or YouTube content.

**Hardware Requirements:** Requires [Media Proxy](https://github.com/stuartparmenter/media-proxy-addon)
**Multi-Instance Support:** No
**Required Variables:**
- `page_friendly_name` - Display name shown in Home Assistant
- `back_buffers` - Number of back buffers (e.g., `2`)
- `default_video_src` - Default video source URL

**Example Configuration:**
```yaml
- path: packages/pages/ddp-stream.yaml
  vars:
    page_friendly_name: "DDP Stream"
    back_buffers: 2
    default_video_src: "http://media-proxy:3000/stream?url=..."
```

**Runtime Control:** Video source can be changed via Home Assistant text entity.

**Page ID for WizMote:** `ddp_video`

---

## BIOS

System information overlay showing chip info, memory, and ESP-IDF version. Automatically displayed as boot screen.

**Hardware Requirements:** None
**Multi-Instance Support:** No
**Required Variables:** None (hardcoded boot screen)

**Example Configuration:**
```yaml
- path: packages/pages/bios.yaml
```

**Note:** This page is typically auto-included and displays during boot.

---

## Tips & Tricks

### Multi-Instance Pages

Pages with ⚡ support can be instantiated multiple times by providing a unique `uid` for each instance. This allows you to:
- Track multiple sports teams
- Display timers for different rooms
- Show Now Playing for multiple media players
- Create multiple QR codes for different purposes

### WizMote Integration

Many pages expose a unique page ID that can be used with WizMote remote control. See the [WizMote Setup Guide](WizMote-Setup) for configuration details.

### Customization

All pages support customization via ESPHome substitutions. See the [Customization Guide](Customization) for advanced configuration options.

---

## Need Help?

- **Installation Issues:** See the [Installation Guide](Installation)
- **Configuration Help:** See the [Customization Guide](Customization)
- **Problems:** Check the [Troubleshooting Guide](Troubleshooting)
- **Questions:** Visit [GitHub Discussions](https://github.com/stuartparmenter/hub75-studio/discussions)
