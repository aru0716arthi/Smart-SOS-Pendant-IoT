# Smart SOS Pendant for Women's Safety using IoT

## Overview
This project is a wearable IoT SOS pendant. Pressing the button sends an SMS with your location using Fast2SMS API.

## How it Works
1. ESP32 connects to WiFi.
2. Press the button.
3. SMS with Google Maps location is sent to a phone number.

## Hardware
- ESP32
- Push Button
- (Optional) GPS module

## Software
- Arduino IDE
- Libraries: WiFi.h, HTTPClient.h

## How to Use
1. Open `code/SOS_Pendant.ino` in Arduino IDE.
2. Add your Fast2SMS API key and phone number.
3. Upload code to ESP32.
4. Press the button to send SOS.
