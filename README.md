<a href="https://sensy-one.com/products/e1-pro-multi-sense"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg"><img alt="Sensy-One" src=".github/logo-light.svg" height="40"></picture></a>

# E1 Pro (PoE-WiFi)

[![Firmware](https://img.shields.io/github/v/release/sensy-one/E1-Pro-Multi-Sense?style=for-the-badge&label=firmware&color=2EA44F)](https://github.com/sensy-one/E1-Pro-Multi-Sense/releases/latest) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-ESPHome-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)](#get-started) [![Homey Pro](https://img.shields.io/badge/Homey%20Pro-app-7B61FF?style=for-the-badge)](https://homey.app/a/com.sensy-one/) [![Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

## Welcome

<p align="center"><img src="https://sensy-one.com/cdn/shop/files/E1_Pro_orbit_case_front_view.png?width=600" alt="E1 Pro (PoE-WiFi)" width="220"></p>

The E1 Pro (PoE-WiFi) tracks the people in your room, so your desk, sofa or dining table can each trigger their own lighting and automations. Power and data run over one Ethernet cable, and it connects locally to Home Assistant and Homey Pro.

This repository holds the firmware and the setup guide. For specifications, see the [product page](https://sensy-one.com/products/e1-pro-multi-sense).

## Get started

### What you need

- An Ethernet cable from a PoE switch or PoE injector. Without PoE, an Ethernet cable and a 5 V USB-C power supply.
- Home Assistant with the ESPHome integration, or Homey Pro with the [SENSY-ONE app](https://homey.app/a/com.sensy-one/).
- The sensor and your Home Assistant or Homey Pro on the same local network.
- For the Wi-Fi firmware only: a 2.4 GHz Wi-Fi network, a USB-C data cable and a computer with Chrome or Edge.

The E1 Pro ships with the Ethernet firmware. Use it wherever you can run a cable: it needs no network setup. Use the Wi-Fi firmware only where a cable is not practical: see **Optional: Switch to the Wi-Fi firmware** in [step 2](#2-connect-to-your-network).

### 1. Power on

1. Plug the Ethernet cable into the E1 Pro and into your router, switch or PoE injector.
2. Without PoE, also connect the 5 V USB-C power supply.
3. Wait until the front LEDs breathe purple. The sensor is running and waiting for Home Assistant or Homey Pro.

### 2. Connect to your network

On the Ethernet firmware there is nothing to set up. The sensor gets its IP address from your router and appears on your network as `e1-pro-multi-sense-xxxxxx`, where the last six characters come from its MAC address.

1. Open your router's list of connected devices and find `e1-pro-multi-sense-xxxxxx`. Note its IP address.

<details>
<summary>Optional: Switch to the Wi-Fi firmware</summary>

Use the Wi-Fi firmware only where a cable is not practical.

Both builds give you the same sensors and settings. Only the network connection differs. To change build, install the other build's factory image over USB.

1. Download the file ending in `.WIFI.firmware.factory.bin` from the [latest release](https://github.com/sensy-one/E1-Pro-Multi-Sense/releases/latest). To go back to Ethernet later, use the file ending in `.ETH.firmware.factory.bin` instead.
2. Connect the E1 Pro to your computer with a USB-C data cable. Some cables only charge.
3. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge, select **Connect** and choose the serial port of the sensor.
4. Select **Install**, choose the downloaded file and confirm.
5. Wait until the installation is complete. Keep the USB-C data cable connected if you want to set up Wi-Fi from ESPHome Web.

The sensor stays on the build you installed. Each build only fetches updates for itself.

</details>

<details>
<summary>Optional: Connect the Wi-Fi firmware to Wi-Fi</summary>

The E1 Pro works on 2.4 GHz Wi-Fi networks only. Choose one of these three ways.

From a phone or computer over Wi-Fi:

1. Power the E1 Pro from PoE or USB-C.
2. On your phone or computer, open the Wi-Fi settings and join the network **I am Sensy!**. It has no password.
3. The setup page opens by itself. If it does not, open `http://192.168.4.1` in your browser.
4. Select your 2.4 GHz network, enter the password and select **Save**.
5. Wait until **I am Sensy!** disappears. The sensor has now joined your network. Your phone or computer goes back to its usual Wi-Fi; if it does not, reconnect it. On a new sensor the LEDs keep breathing purple until you add it in [step 3](#3-add-to-home-assistant) or [step 4](#4-add-to-homey-pro).

If you added the sensor over Ethernet before, the LEDs do not breathe purple. It shows as online again in Home Assistant or Homey Pro; if it does not, add it again in [step 3](#3-add-to-home-assistant) or [step 4](#4-add-to-homey-pro).

A new sensor opens **I am Sensy!** straight away. If the sensor cannot reach its saved network for 1 minute, it opens **I am Sensy!** again, so you can enter new details.

From Home Assistant over Bluetooth. Your Home Assistant needs Bluetooth or a Bluetooth proxy:

1. Power on the sensor near your Home Assistant.
2. In Home Assistant, go to **Settings > Devices & services**.
3. Under **Discovered**, find **Improv via BLE** and select **Add**.
4. Select your 2.4 GHz network, enter the password and confirm.

From a computer over USB, right after installing the Wi-Fi firmware:

1. Keep the E1 Pro connected over USB and ESPHome Web open.
2. Select **Configure Wi-Fi**, select your 2.4 GHz network, enter the password and select **Save**.

</details>

### 3. Add to Home Assistant

1. In Home Assistant, go to **Settings > Devices & services**.
2. Under **Discovered**, find the ESPHome device named **E1 Pro Multi Sense** followed by six characters from its MAC address, and select **Add**.
3. Confirm. Home Assistant does not ask for an encryption key, because the firmware does not use one.
4. Choose an area for the sensor and select **Finish**.
5. The LEDs light up pink for 2 seconds and then switch off. This happens only on the first connection. Setup is complete.

If the sensor is not discovered, select **Add integration**, choose **ESPHome** and enter the sensor's IP address. You find the IP address in your router's list of connected devices. You can also enter `e1-pro-multi-sense-xxxxxx.local` instead.

### 4. Add to Homey Pro

1. Install the [SENSY-ONE app](https://homey.app/a/com.sensy-one/) on your Homey Pro.
2. Make sure the E1 Pro and Homey Pro are on the same local network.
3. In the Homey app, go to **Devices**, select **+** and choose **SENSY-ONE**, then **E1 Pro**.
4. Select your sensor in the list and finish pairing.
5. The LEDs light up pink for 2 seconds and then switch off. This happens only on the first connection. Setup is complete.

You can now use presence, room readings, the LEDs and the buzzer in Flows. You do not need Home Assistant for this.

### 5. Draw your zones

Set wall or ceiling mode before you draw zones, because the other radar settings depend on it. In Home Assistant, the settings are on the E1 Pro device page.

1. Set **RADAR | Installation Method** to **Side** for a wall or **Top** for a ceiling.
2. On a wall, set **RADAR | (side) Height** to the height the sensor is mounted at and **RADAR | (side) Angle** to its tilt. Height offers 1.6 to 2.6 m; select the nearest value.
3. On a wall, set **RADAR | (side) Range** to how far into the room you want to detect.
4. On a ceiling, set **RADAR | (top) Range** to the radius you want to cover.
5. If you see targets where nobody is, lower **RADAR | Detection Sensitivity**.
6. After you change height, angle, range or sensitivity, the radar restarts briefly. Each new value is read back a few seconds later.

The E1 Pro has three detection zones and one exclusion zone. Each detection zone reports its own presence and target count, so your desk, sofa or bed can each trigger their own automations. Use the exclusion zone for things that move on their own, such as a fan or a curtain. The sensor ignores everything inside it.

In Home Assistant, use the [Zone Editor](https://github.com/sensy-one/home-assistant-addons). In the add-on store it is listed as **S1 Zone editor**. This is the same tool. The add-on needs Home Assistant OS or a Supervised install, and at least one floor in Home Assistant. Create floors under **Settings > Areas, labels & zones**.

Install the Zone Editor:

1. Open [Add the Sensy-One add-on repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsensy-one%2Fhome-assistant-addons) and confirm, or add it by hand:
   1. In Home Assistant, go to **Settings > Add-ons > Add-on Store**.
   2. Open the menu (three dots, top right), select **Repositories**, add `https://github.com/sensy-one/home-assistant-addons` and close the dialog.
2. Find **S1 Zone editor** in the **Sensy One Add-ons** section and select **Install**.
3. Select **Start** and turn on **Show in sidebar**.

Draw the zones:

1. Open **S1 Zone editor** from the sidebar, open the **Device** list and select your E1 Pro. **Live Targets** shows the people it detects right now.
2. Select **Zone 1**, **Zone 2**, **Zone 3** or **Exclusion Zone**.
3. Click on the map to add points, up to eight per zone. Drag a point to move it, click an edge to add a point, and right-click a point to remove it. A zone needs at least three points to work.
4. Select **Save**. The zones are written to the sensor, so they keep working after a restart and when the Zone Editor is closed. Repeat for the other zones.
5. Walk through the room and check the result in **Live Targets**. Your zones are active.

<details>
<summary>Optional: Run the Zone Editor in Docker</summary>

If your Home Assistant runs without add-ons, for example Home Assistant Container, run the Zone Editor as a Docker container instead. Follow the Docker steps in the [Zone Editor](https://github.com/sensy-one/home-assistant-addons) repository, then open `http://<docker-host-ip>:8099` in your browser.

</details>

On Homey Pro, draw your zones in the SENSY-ONE app:

1. In the Homey app, go to **Settings > Apps > SENSY-ONE > App settings**.
2. Select your E1 Pro.
3. Draw your detection zones and the exclusion zone, then save. Your zones are active.

### Optional steps

<details>
<summary>Optional: Set up the CO₂ or BME688 add-on</summary>

Only if you fitted the SCD40 or BME688 add-on.

These steps are for Home Assistant.

1. In Home Assistant, go to **Settings > Devices & services > ESPHome** and select the E1 Pro.
2. The add-on entities are disabled until you turn them on, so they are hidden. Select **+N entities not shown** to list them.
3. Select an entity whose name starts with **SCD40** or **BME688**, open its settings (cog icon), turn on **Enabled** and select **Update**.
4. Repeat for each **SCD40** or **BME688** entity.
5. Wait for Home Assistant to reload the entities. This takes about 30 seconds.

</details>

## Firmware updates

> [!WARNING]
> Keep the E1 Pro (PoE-WiFi) powered until it has restarted on the new firmware.

New firmware is published on the [Releases page](https://github.com/sensy-one/E1-Pro-Multi-Sense/releases). Use the file that matches your build: `ETH` for Ethernet, `WIFI` for Wi-Fi. Your current build is shown at the end of the firmware version, for example `v1.1.11 (ETH)`. You find it on the E1 Pro device page in Home Assistant under **Device info**. On Homey Pro, use **Optional: Update by hand from the web page** under [Other ways to update](#other-ways-to-update).

### Update in Home Assistant

The E1 Pro checks GitHub for a new release every 6 hours, so it needs internet access.

1. When an update is available, Home Assistant shows it under **Settings > Updates** as an update for E1 Pro Multi Sense.
2. Select the update and then **Install**. Nothing is installed until you do.
3. The sensor downloads the firmware from GitHub and installs it. Wait until the sensor restarts. Under **Device info** on the device page, the firmware version now shows the new version and your build, for example `v1.1.11 (ETH)`.

### Other ways to update

<details>
<summary>Optional: Update by hand from the web page</summary>

On Homey Pro, use this.

1. Download the file for your build, ending in `.ETH.firmware.ota.bin` or `.WIFI.firmware.ota.bin`, from the [latest release](https://github.com/sensy-one/E1-Pro-Multi-Sense/releases/latest).
2. Open the sensor's web page: in Home Assistant, go to **Settings > Devices & services > ESPHome**, select the E1 Pro and select **Visit**, or open `http://<sensor-ip>` in your browser.
3. Under **OTA Update**, choose the file and select **Update**.
4. Wait until the sensor restarts. If the page stops responding, refresh it. In Home Assistant, under **Device info** on the device page, the firmware version now shows the new version and your build, for example `v1.1.11 (ETH)`.

</details>

<details>
<summary>Optional: Recover or update over USB</summary>

Use this if the sensor no longer starts or cannot be reached over the network.

1. Download the file for your build, ending in `.ETH.firmware.factory.bin` or `.WIFI.firmware.factory.bin`, from the [latest release](https://github.com/sensy-one/E1-Pro-Multi-Sense/releases/latest).
2. Connect the E1 Pro to your computer with a USB-C data cable. Some cables only charge.
3. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge, select **Connect** and choose the serial port of the sensor.
4. Select **Install**, choose the `.ETH.firmware.factory.bin` or `.WIFI.firmware.factory.bin` file and wait until it finishes.
5. Disconnect the USB-C data cable and connect the E1 Pro to PoE or USB-C power again.
6. Follow [Get started](#get-started) again from step 1.

You do not need an ESPHome setup for this. ESPHome Web is only used to write the file.

</details>

---

Questions or ideas? Join the community on Discord or open an [issue](../../issues).

[![Join our Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Join%20our%20Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

[sensy-one.com](https://sensy-one.com) · [Licence](LICENSE.txt)
