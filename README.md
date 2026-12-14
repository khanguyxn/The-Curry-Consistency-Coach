# The-Curry-Consistency-Coach
A wrist-worn basketball shot-motion consistency device built with STM32L475 B-L475E-IOT01A Discovery Board. Uses CMSIS-RTOS2 thread management to display angular velocity over time on a webpage over WiFi. 

##Current Features:
-When the user presses the board button, a five-second TIM7 timer begins.
-Three-axis gyroscope data is read, and the magnitude of angular velocity is calculated. 
-Sends samples through a FreeRTOS message queue.
-Displays a dynamic graph, peak magnitude, and a running average of trial peaks on a webpage over WiFi.

##Hardware and Software:
- STM32L475 B-L475E-IOT01A Discovery board
- Onboard LSM6DSL gyroscope
- STM32CubeIDE
- STM32Cube_FW_L4_V1.18.2
- FreeRTOS using CMSIS-RTOS2
- ST eS-WiFi module and HTTP server

##RTOS Design:
-Button Task: High-priority deferred task that begins data capture.
-Data Task: Medium-priority task that samples the gyroscope and places calculated magnitude values in the queue.
-Wi Fi Task: Low-priority task that handles graphing and HTTP requests. 

##Build and Run
1. Open the project in STM32CubeIDE and build it.
2. Set the Wi-Fi SSID and password in main.c to your hotspot credentials. 
3. Flash the board using ST-LINK.
4. Connect the phone and board to the same Wi-Fi network or hotspot.
5. Find the board’s IP address in the SWV console and open `http://<board-ip>/` in the phone browser.
6. Press the board’s user button to start a capture.

