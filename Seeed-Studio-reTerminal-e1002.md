![e1002](https://github.com/user-attachments/assets/e4ad709f-1cd4-4b41-9d00-f0b6fe90a6df)


| Feature | State |
| ------- | ----- |
| Size | 7.3 inch |
| Resolution | 800x480 |
| Type | ESPHome |
| Color | ✅ |
| Metrics support | ✅ |

Available from: https://www.seeedstudio.com/reTerminal-E1002-p-6533.html

This guide should mostly work for the reTerminal e1001 as well - the only difference is that the e1001 has a slightly larger monochrome screen.

To set up the reTerminal e1002, [ESPHome](https://esphome.io/) must be installed. The installation of ESPHome is outside of scope of this guide.

With ESPHome set up, the following configuration will work for the device.

**Note: Make sure to replace `<display_name>` with the name of the display in Fruitstand, `<fruitstand_base_url>` with the URL of your Fruitstand instance and `<update_interval>` with your desired update interval in seconds.**

The configuration of `ota` depends on personal preference. Enabling `fast_connect` on Wi-Fi has, during testing, shown to improve reliability, but is optional.

```yaml
esphome:
  name: reterminal-e1002
  friendly_name: reTerminal e1002
  on_boot:
    - priority: -100 
      then:
        - logger.log: "*** Device woke up from deep sleep ***"
        - light.turn_on: onboard_led
        - delay: 1s
        - logger.log: "*** Starting application ***"      

esp32:
  board: esp32-s3-devkitc-1
  framework:
    type: esp-idf

# Enable logging
logger:
  hardware_uart: UART0
  baud_rate: 115200

ota:
  - platform: esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  min_auth_mode: WPA2
  on_connect:
    then:
      - lambda: |-
          id(wifi_status) = 1;
      - logger.log: "*** WiFi Connected Successfully! ***"
      - delay: 1s
      - component.update: dashboard_image          
  on_disconnect:
    then:
      - lambda: |-
          id(wifi_status) = 0;
      - logger.log: "*** WiFi Disconnected ***"
  ap:
    ssid: !secret ap_ssid
    password: !secret ap_password

psram:
  mode: octal
  speed: 80MHz


captive_portal:

globals:
  - id: sleep_counter
    type: int
    restore_value: yes  # Use RTC storage to maintain counter during sleep
    initial_value: '0'  
  - id: wifi_status
    type: int
    restore_value: no
    initial_value: "0"
  - id: recorded_display_refresh
    type: int
    restore_value: yes
    initial_value: '0' 

# Deep-sleep, wake by GPIO3
deep_sleep:
  id: deep_sleep_1
  run_duration: 120s  # Device wake up and run 120s. This should not run for 120s because of other code
  sleep_duration: 30min  # deep sleep for 30m
  wakeup_pin: GPIO3          # Green button
  wakeup_pin_mode: INVERT_WAKEUP

# SPI bus for display
spi:
  clk_pin: GPIO7
  mosi_pin: GPIO9
# I2C bus for temperature and humidity sensor
i2c:
  scl: GPIO20
  sda: GPIO19

http_request:
  verify_ssl: false
  timeout: 20s
  watchdog_timeout: 25s

online_image:
  - id: dashboard_image
    format: BMP
    type: RGB565
    buffer_size: 65536
    url: http://pi4:8000/display/render?k=kitchen&w=800&h=480&cs=3b&ds=static
   # update_interval: 30min  # same as deep sleep; but not needed as wakeup is a reboot anyway
    on_download_finished:
      - component.update: epaper_display
      - delay: 45s # Time to allow display to refresh
      - deep_sleep.enter: deep_sleep_1
    on_error: 
      - delay: 30s
      - deep_sleep.enter: deep_sleep_1

display:
  - platform: epaper_spi
    id: epaper_display
    model: Seeed-reTerminal-E1002
    update_interval: never
    lambda: |-
      it.image(0, 0, id(dashboard_image));


# Button configuration
binary_sensor:
  
#  - platform: gpio
#    pin:
#      number: GPIO3         # Green button, commented out because I'm using it for wakeup
#      mode: INPUT_PULLUP
#      inverted: true
#    id: button_1
#    name: "Green Button"
#    on_press:
#      then:
#        - logger.log: "*** Green Button (GPIO3) Pressed ***"
        
  - platform: gpio
    pin:
      number: GPIO4          # Right white button
      mode: INPUT_PULLUP
      inverted: true
    id: button_2
    name: "Right Button"
    on_press:
      then:
        - logger.log: "*** Right Button (GPIO4) Pressed ***"
        
  - platform: gpio
    pin:
      number: GPIO5           # Left white button
      mode: INPUT_PULLUP
      inverted: true
    id: button_3
    name: "Left Button"
    on_press:
      then:
        - logger.log: "*** Left Button (GPIO5) Pressed ***"

output:
  - platform: gpio
    pin: GPIO6
    id: bsp_led
    inverted: true
  - platform: gpio
    pin: GPIO16
    id: bsp_sd_enable
  - platform: gpio
    pin: GPIO21
    id: bsp_battery_enable

# Onboard LED
light:
  - platform: binary
    name: "Onboard LED"
    output: bsp_led
    id: onboard_led
```

**Note: This was tested with ESPHome 2025.12.6. Different ESPHome versions might compile slightly differently.**