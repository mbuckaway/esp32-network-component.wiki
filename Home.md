Welcome to the esp32-network-component wiki!

## What is it?

This is a component for the ESP-IDF 4.x.  5.x is not yet supported. It is intended for IOT situations were devices are tested in a lab first, and then deployed to the field. This module provides both ethernet and wifi functionality. The module is designed to work where the WIFI connection is unstable.

The WIFI driver supports the following features:

* BluFi support for configuring WIFI SSID and credentials on the fly
* BluFi callback support to commands using BluFi custom data
* hard coded support for two SSID's (one for development, one for field) with credentials
* retry on connection failure or connection drop - expects the WIFI connection to be flakey.
* able to check if the WIFI connection has been established and working
* able to wait (pause startup) until the WIFI connection has been established (useful for NTP time support, etc.)
* support for two status LED's depending on if the WIFI is connected, dropped, reconnecting, etc

The ethernet driver supports the following features:

* able to check if the ethernet connection has been established and working
* able to wait (pause startup) until the ethernet connection has been established (waits for an IP number)
* support for two status LED's depending on if the Ethernet is connected and has an IP number

The WIFI and Ethernet drivers are based on the samples provided in the ESP-IDF, and some code added to handle restarting a WIFI connection and waiting for an IP number to be assigned.

## Including the Component

The repo is designed to be included in a ESP-IDF application as a component. To add it as a component, change to your component directory, and add it as a git submodule:

```bash
cd components
git submodule add git@github.com:mbuckaway/esp32-wifi-component.git network
```

### Configure Network the application

Start the command below to setup configuration:

```bash
idf.py menuconfig
```

Browse to the WIFI Configuration section, enable WIFI and answer the questions. Help is available to describe each item. Simularly, for Ethernet support, 
enable Ethernet and answer the questions.

### WIFI Configuration

[*] Wifi Enabled
        Wifi Type (Use BluFi for WIFI config)  --->
[*]     Enable Bluetooth (REQUIRED FOR BLUFI)
[*]     Enable BluFi (REQUIRED FOR BLUFI)
(ESP32Weather) Bluetooth Device Name
(8)     Delay between WIFI connect retry attempts
[*]     Enable Reboot on reconnect count
(25)        Number of unsuccessful retries to connect before restarting the device

Wifi Type selects BluFI or Manual

## Using the LILYGO T-Internet-POE board

The [LILYGO T-Internet-POE](https://www.aliexpress.com/item/4001122992446.html) board is a cheaper alternative to the Espressif ethernet board. For about $25, it has all the hardware to support ethernet connections with POE for power.

When configuring the ethernet driver in this module, select a chip type of LAN8720. The pin assignment defaults are fine but the PHY Address MUST be 0. The config should be as follows:

```
[*] Ethernet Enabled
        Ethernet Type (Internal EMAC)  --->
        Ethernet PHY Device (LAN8720)  --->
(23)    SMI MDC GPIO number
(18)    SMI MDIO GPIO number
(5)     PHY Reset GPIO number
(0)     PHY Address
```

Setting PHY Address to another other than 0 will cause the LAN8720 to fail on power up.

There is two options deep in the config however that if missed will cause the ethernet chip to fail to reset on start. The init of the ethernet driver (ethernet_driver_install call) will just timeout.

In the idf menuconfig:

* go into Component Config->Ethernet
* select "Support ESP32 internal EMAC controller"
* under "RMII clock mode", select "Output RMII clock from internal".
* A new option will appear: "RMII clock GPIO number". Make sure the GPIO number is 17 which is usually the default.
* Back up to the top to Component Config->ESP NETIF Adapter
* Set "Enable backward compatible tcpip_adapter interface" to Y or on

Missing this setting will not allow the LAN8720 chip to start.

## Using the Component

### Initialization

Use the following code in your app_main function:

```
    wifi_setup();
    wifi_connect();
```

esp_event_loop_create_default is required for wifi and is run from wifi_setup. Be aware some other components may try to init the event loop leading to an error you can safely ignore.

### WaitForConnect

In most applications, a network connection is necessary to start processing. This component provides:

```
    wifi_waitforconnect();
```

This function will cause the current thread to wait until the WIFI code has assigned an IP number. This function will wait indefinitely if no connection is found. 

## WIFI Station Configuration (hard coded credentials)

The default configuration for the stations is:

```
            .ssid = CONFIG_ESP_WIFI_SSID,
            .password = CONFIG_ESP_WIFI_PASSWORD,
            // authmode sets the minimum required auth mode in order to connect.
            // If this is configured for an auth mode that the AP does not support, it will not
            // connect. In fact, the WIFI driver will not even try to connect. Set this to the minimum
            // required mode. WIFI_AUTH_WPA_PSK is probably the best one.
    	    .threshold.authmode = WIFI_AUTH_WPA_PSK,
            .scan_method = WIFI_ALL_CHANNEL_SCAN,
            .sort_method = WIFI_CONNECT_AP_BY_SIGNAL,
            // We can do Protected Management Frames, but will connect to any AP even one that doesn't support PMF.
            .pmf_cfg = {
                .capable = true,
                .required = false
            },

```

The most important item here is the authmode. The driver has been setup to connect to AP that supports WPA or better. This is the minimum required. For our purposes, this was fine. A later version might expose the selection in the menuconfig setup. Additionally, scan all channels was selected over fastscan and we select AP's to scan by RSSI and not security settings. These can be changed by editing wifi.c, but should be sufficent in most cases.

## WIFI Station Configuration (BluFi)

First, download the Espressif BluFi app from the Apple Store or the Google Play Store. Both iOS and Android are supported. The BluFi apps are very basic, but they do work to configure the WIFI password.

The WIFI setup is the same as hard coded configuration in code. The exception is that the WIFI credentials are assigned at runtime. This allows CI/CD in github, etc. to be used to build the code if desired without having to share your WIFI password.

The componment selects the appropriate startup depending on the component configuration. BluFi will wait until the user selects a WIFI access point to which to connect. When that is done, the code will continue.  By default, the component will wait for a IP number to be assigned because the code allows the remainder of the code to start. See example code for how this works.

### LED Callbacks

It is useful for a headless device to use status LEDs to indicate what is going on. Some ESP32 boards have built in LEDs, but adding GPIOs for external LED's is easy. The WIFI code features two callbacks. While they are intended to support changing status LEDs, they can be used for anything. However, they should not be used to check for a connection as the wifi_wififorconnected() is intended for this feature and uses a queue to check WIFI status.

```
set_led_connected_callback((void *callback)())
set_led_disconnected_callback((void *callback)())
```

Usage:

'''
void (*ptr_green)() = &led_green;
set_led_connected_callback(ptr_green);
'''

led_green in this case is a routine to enable the green led.

## Example Code

To see an example on how to use the component, have a look at the [ESP32 Garage Door controller](https://github.com/mbuckaway/esp32-homekit-garagedoor). This includes support for the LEDs, BluFi, and BluFi callbacks for commands.
