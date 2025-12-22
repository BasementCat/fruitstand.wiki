![photo_2025-09-02_23-18-31](https://github.com/user-attachments/assets/8a7e0696-164f-4c16-b65f-fa8fe765e36c)

| Feature | State |
| ------- | ----- |
| Size | 7.5 inch |
| Resolution | 800x480 |
| Type | ESPHome |
| Color | :x: |
| Metrics support | :x: |

Available from: https://www.seeedstudio.com/XIAO-7-5-ePaper-Panel-p-6416.html

**Warning: This device has very low memory and the configuration explained here is already quite close to the limit. Do not try to increase the screen resolution, change the file type, or add extra ESPHome components, or you will run out of memory.**

To set up the XIAO 7.5" ePaper Panel, [ESPHome](https://esphome.io/) must be installed. The installation of ESPHome is outside of scope of this guide.

With ESPHome set up, the following configuration will work for the device.

**Note: Make sure to replace `<display_name>` with the name of the display in Fruitstand, `<fruitstand_base_url>` with the URL of your Fruitstand instance and `<update_interval>` with your desired update interval in seconds.**

The configuration of `ota` depends on personal preference. Enabling `fast_connect` on Wi-Fi has, during testing, shown to improve reliability, but is optional.

```yaml
esphome:
  name: xiao-75-epaper-panel
  friendly_name: XIAO 7.5" ePaper Panel
  on_boot: 
    then:
      - wait_until: wifi.connected
      - component.update: dashboard_image
esp32:
  board: esp32-c3-devkitm-1
  framework:
    type: esp-idf

# Enable logging
logger:

ota:
  - platform: esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  fast_connect: true

http_request:
  verify_ssl: false
  timeout: 30s
  watchdog_timeout: 60s

# deep_sleep may make debugging harder, but will severely increase battery life, feel free to remove during debugging
deep_sleep:
  id: deep_sleep_1
  run_duration: 30s
  sleep_duration: <update_interval>

online_image:
  - id: dashboard_image
    url: http://<fruitstand_base_url>/display/render?k=<display_name>&w=800&h=480&cs=1b&ds=static
    format: BMP
    type: BINARY
    update_interval: <update_interval>
    on_download_finished:
      - delay: 0s
      - component.update: main_display

spi:
  clk_pin: GPIO8
  mosi_pin: GPIO10

display:
  - platform: waveshare_epaper
    id: main_display
    cs_pin: GPIO3
    dc_pin: GPIO5
    busy_pin: 
      number: GPIO4
      inverted: true
    reset_pin: GPIO2
    model: 7.50inv2
    update_interval: never
    lambda: |-
      it.image(0, 0, id(dashboard_image), COLOR_OFF, COLOR_ON);
```

**Note: This was tested with ESPHome 2025.7.5. Different ESPHome versions might compile slightly differently. If you encounter strange issues, try to downgrade your ESPHome version to 2025.7.5**