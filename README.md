# Magic-Packet_Wake_On_LAN

This repository contains an Arduino project for an ESP8266 device to power on your PC or Laptop using Blynk app. Although the folder is named "Magic-Packet_Wake_On_LAN", the current sketch (`Magic-Packet_Wake_On_LAN.ino`) appears to be a basic Blynk template for an ESP8266 that connects to a WiFi network and communicates with the Blynk Cloud then send the packet from Blynk app to your Router and Router broadcast it.

## Features

- **WiFi Connectivity**: Connects an ESP8266 to a local WiFi network.
- **Blynk Integration**: Connects to the Blynk Cloud using a provided Template ID, Template Name, and Auth Token.
- **Data Sending/Receiving**: Includes basic virtual pin handling for receiving states (`BLYNK_WRITE(V0)`) and periodically sending data (`BLYNK_CONNECTED` and `myTimerEvent`).

## Prerequisites

- An ESP8266 compatible development board.
- The [Arduino IDE](https://www.arduino.cc/en/software).
- The `ESP8266WiFi` and `BlynkSimpleEsp8266` libraries installed in the Arduino IDE.
- A Blynk account with a configured template.

## Configuration

Before uploading the sketch, you must update the following configuration variables in `Magic-Packet_Wake_On_LAN.ino`:

1.  **Blynk Credentials**:
    ```cpp
    #define BLYNK_TEMPLATE_ID           "YourTemplateID"
    #define BLYNK_TEMPLATE_NAME         "YourTemplateName"
    #define BLYNK_AUTH_TOKEN            "YourAuthToken"
    ```
2.  **WiFi Credentials**:
    ```cpp
    char ssid[] = "WiFi-SSID";
    char pass[] = "WiFi-PASSWORD";
    ```

## Usage

1. Open `Magic-Packet_Wake_On_LAN.ino` in the Arduino IDE.
2. Update the credentials as mentioned in the Configuration section.
3. Select your ESP8266 board and the correct COM port from the `Tools` menu.
4. Click the `Upload` button.
5. Open the Serial Monitor at 115200 baud to view debug messages and verify the connection.
