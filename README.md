# N Scale Camera Car

I am trying to make my own N Scale railway camera car

After much research I have come to the following conclusions:

1. Train camera cars are expensive

2. Drone parts are overkill as I don't need the transmission

3. Dev boards are huge

4. Even the smallest linux by luckfox is too big, and they made their own proprietary connector

5. Nothing is quit there yet

However, I found that ESP32 is making a ESP32-P4, which is designed to run cameras on embedded, rather than linux. It is early days, but ESP32 already made a camera shaped dev board. I am just waiting for the libraries for IMX219 to exist. Once they are up, the idea is that the RPi camera goes into 22 pin connector, into ESP32-P4, does stuff. Communicates by SDIO to ESP32-C6 and into wifi. Computer then can pick up the stream. C6 can be a beeton board for easy network set by microSD card. This would easily fit in a N scale mailcar, and given enough poking of the Zero Spy cam from Adafruit, may even get the lens inside a cab.
