Diymore ESP32 Cam, ESP32-CAM-MB Development board, ESP32 5V Dual Core with OV2640 Camera module,ESP32 CAM Micro USB to serial port CH340G

Configuration:
I used arduino 1.8.13. Install the espressif esp32 ide (web search for instructions)
In Tools options of arduino I used:
Board "ESP32 Wrover Module", Upload speed 115200, Partition scheme: Huge APP..., Flash frequency 40Mhz.
The code is then found in arduino : File->Examples->ESP32-Camera->CameraWebserver
Edit the file CameraWebserver.ino near the start.
Check that CAMERA_MODEL_AI_THINKER is set (this should already be the default)
Replace the *'s in lines:
const char* ssid = "******";
const char* password = "******";
with your home ssid and passphrase. Then upload the sketch to the board.
If you use Tools-> Serial Monitor (115200 baud). You should see the new IP address of your camera after the board has completed flashing.

Troubleshouting:
* I was flashing esp32 using examples->camera webserver. I was getting error sketch is too big: "Arduino IDE: Tools -> Partition Scheme:change "Default" to "Huge APP(3MB No OTA)""