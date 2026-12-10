# Morse Communication Device – User Manual

### Source code

The main program code can be found in https://github.com/JasonIAtG/pico-morse-communicator/blob/main/src/main.c

This section describes how to use the Morse communication device developed for the Raspberry Pi Pico using the TKJHAT SDK and FreeRTOS. The device allows users to compose Morse code messages using physical movements and exchange messages with a computer through USB CDC serial communication.


### 1. Overview

The device uses the following hardware components:

- **IMU sensor (ICM-42670):** Detects device movements and translates them into Morse code symbols.
- **Buttons (BUTTON1 and BUTTON2):** Used to start and finish message composition and insert spaces between Morse symbols.
- **LCD display:** Displays the current operating status and received Morse symbols.
- **Buzzer:** Plays audio feedback for Morse symbols and different device events.
- **LED:** Provides visual feedback during Morse symbol generation and notifications.
- **USB CDC:** Provides serial communication between the Raspberry Pi Pico and a computer.

The application uses FreeRTOS to manage different operations through independent tasks.

### 2. Starting the Device

1. Connect the Raspberry Pi Pico with the TKJHAT board to your computer using a USB cable.
2. Power on the device.
3. Wait for the initialization process to finish. The IMU sensor is initialized automatically.
4. The device enters the `WAITING` state.

In the `WAITING` state, the device is ready to start composing a Morse message or receive a message from the computer.

Make sure that the computer-side serial communication application is running and connected to the correct USB CDC serial interface.

### 3. Composing a Morse Message

The user composes a Morse message by moving the device. The IMU sensor detects changes in acceleration and translates them into Morse code symbols.

The supported movements are:

| Movement | Morse symbol |
|---|---|
| Upward movement | Dot (`.`) |
| Sideways movement | Dash (`-`) |
| Press BUTTON2 | Space (` `) |

To compose a message:

1. Press **BUTTON1** once to enter the `COLLECTING` state.
2. The LCD displays `MORSENOW` to indicate that the device is ready to collect Morse symbols.
3. Move the device upwards to generate a dot (`.`).
4. Move the device sideways to generate a dash (`-`).
5. Press **BUTTON2** to insert a space between Morse symbols. This can be used to separate letters or words.
6. Continue making movements and inserting spaces until the message is complete.

Each detected symbol is immediately transmitted to the computer through USB CDC. The generated dot or dash is also briefly displayed on the LCD, indicated by the LED, and played through the buzzer.

The IMU task continuously monitors the device movements while the application is in the `COLLECTING` state.

### 4. Sending a Morse Message

When the message is complete:

1. Press **BUTTON1** again.
2. The device exits the `COLLECTING` state and enters `MORSE_MSG_SENT`.
3. The device sends an end-of-message marker to the computer through USB CDC.
4. The LCD displays `MSG SENT`.
5. The buzzer plays a short melody from *The Good, the Bad and the Ugly* as confirmation.
6. The LED and display are cleared, and the device returns to the `WAITING` state.

**Important:** The Morse symbols are transmitted to the computer immediately as they are generated. Pressing BUTTON1 for the second time indicates that the message is complete; it does not transmit the entire message as a single data packet.

### 5. Receiving Messages from a Computer

The device continuously listens for incoming messages from the computer through USB CDC.

When a new message arrives:

1. The USB CDC interface receives the incoming data.
2. The device collects the received characters in a buffer until a newline character (`\n`) is received.
3. Once the complete message has arrived, the device enters the `MSG_RECEIVED` state.
4. The buzzer plays the beginning of the *Mission: Impossible* theme twice.
5. During the melody, the LCD displays `VIESTI` and the LED is turned on.
6. After the notification melody, the device enters the `MSG_PRINT` state.
7. The received message is displayed one symbol at a time on the LCD screen.
8. Dots (`.`) and dashes (`-`) are reproduced using the buzzer and LED:
   - A dot produces a short tone.
   - A dash produces a longer tone.
   - Spaces create pauses between Morse symbols.
9. After the entire message has been displayed, the device enters `MSG_PRINTED`.
10. The buzzer plays the ending part of the *Mission: Impossible* theme. During this melody, the LCD displays `OVER` and the LED is turned on.
11. Finally, the device returns to the `WAITING` state.

The computer must send a newline character (`\n`) at the end of each message. Without this character, the device will not consider the incoming message complete.

### 6. Audio and Visual Feedback

The buzzer, LED and LCD display provide feedback during different operations.

| Event | Buzzer | LCD display | LED |
|---|---|---|---|
| Message collection starts | - | `MORSENOW` | - |
| Dot is generated | Short tone | `.` | On during tone |
| Dash is generated | Long tone | `-` | On during tone |
| Space is inserted | - | `SPACE` briefly | - |
| Incoming message notification | Beginning of *Mission: Impossible* theme (twice) | `VIESTI` | On |
| Received Morse dot or dash | Short or long tone | Current symbol | On during tone |
| Message display finishes | Ending of *Mission: Impossible* theme | `OVER` | On |
| Outgoing message is completed | *The Good, the Bad and the Ugly* melody | `MSG SENT` | - |

### 7. Program States

The application uses a state machine to control the device's operation.

| State | Description |
|---|---|
| `WAITING` | The device waits for BUTTON1 to start message composition or for an incoming message from the computer. |
| `COLLECTING` | The device collects Morse symbols generated from IMU movements and BUTTON2 presses. Symbols are transmitted immediately to the computer. |
| `MORSE_MSG_SENT` | The user has finished composing the message. An end-of-message marker is transmitted and the confirmation melody is played. |
| `MSG_RECEIVED` | A complete message has been received through USB CDC. The incoming message notification is played. |
| `MSG_PRINT` | The received Morse message is displayed and reproduced using the LCD, buzzer and LED. |
| `MSG_PRINTED` | The message has been displayed and the final notification melody is played. |

### 8. Troubleshooting

**The device does not respond to movements:**

- Make sure the device has completed its initialization.
- Press BUTTON1 to enter the `COLLECTING` state.
- Try making clearer upward or sideways movements.
- Check that the IMU sensor was initialized successfully.

**The Morse symbols are not received by the computer:**

- Check that the USB cable is properly connected.
- Make sure the correct USB CDC serial interface is selected.
- Verify that the computer-side serial communication application is running.

**The device does not receive messages from the computer:**

- Check that the USB CDC connection is active.
- Make sure the computer application uses the correct CDC interface.
- Verify that the message ends with a newline character (`\n`).

**The buzzer or LED does not respond:**

- Check that the TKJHAT board is properly connected.
- Make sure the device has completed its initialization.
- Verify that the buzzer and LED are functioning correctly.

### 9. Summary

The Morse communication device provides a way to exchange Morse code messages between a Raspberry Pi Pico and a computer.

The user composes messages by moving the device and using the buttons. Morse symbols are transmitted immediately through USB CDC, and BUTTON1 is used to indicate when the message is complete.

Incoming messages are received through USB CDC, displayed one symbol at a time on the LCD, and reproduced using the buzzer and LED. Musical notifications provide additional feedback when messages arrive, are displayed or are sent.

The device combines the IMU sensor, buttons, LCD display, buzzer, LED, USB CDC communication and FreeRTOS multitasking into one interactive embedded system.


# TKJHAT project
This project includes the TKJHAT SDK and a set of use examples for the University of Oulu course [Computer Systems](https://lovelace.oulu.fi/tietokonej%C3%A4rjestelm%C3%A4t/tietokonej%C3%A4rjestelm%C3%A4t/). 


## Important links
[TKJHAT library](https://unioulu-ubicomp-programming-courses.github.io/JTKJ-PicoRTOS-Project/)


## Installation in Linux with VSCode extension

This section explains how to install and configure a **development environment for Raspberry Pi Pico (and Pico 2)** using **Lubuntu 24.04**.  
The setup includes **C/C++ compilation tools**, **VS Code**, **FreeRTOS**, and **USB access configuration**.  

---

### Step 1: Virtual Machine Setup (Optional)

Create a virtual machine with the following specifications:

- **Name:** `ComputerSystems_Pico`  
- **Memory:** 4 GB  
- **Hard Disk:** 25 GB  
- **Display:** 128 MB  

Once the VM is created and Lubuntu 24.04 is installed:

1. **Install Guest Additions** (from the VirtualBox menu).  

---

### Step 2: Basic Tools Installation

First, update the package index:
```bash
sudo apt update
```

Then install the essential tools for C programming and general development:
```bash
sudo apt -y install build-essential gcc gdb make git cmake
```

Install dependencies needed for [Pico SDK](https://github.com/raspberrypi/pico-sdk), debugging, and Python tools:
```bash
sudo apt install python3 python-is-python3 tar gdb-multiarch
```

Install additional libraries for **[OpenOCD](https://openocd.org/)** (for debugging):
```bash
sudo apt install libusb-1.0-0-dev libhidapi-dev
```

Install **Firefox** (optional but useful):
```bash
sudo apt install firefox
```

---

### Step 3: USB Permissions for Pico and OpenOCD


Allow USB serial and debugging devices access for your current user:
   ```bash
   sudo usermod -aG dialout,plugdev $USER
   ```

Add udev rules so you can use the Pico without `sudo`:

1. Download and copy the following files to `/etc/udev/rules.d`:
   - [60-picotool.rules](https://github.com/raspberrypi/picotool/blob/master/udev/60-picotool.rules)
   - [60-openocd.rules](https://github.com/raspberrypi/openocd/blob/sdk-2.0.0/contrib/60-openocd.rules)

2. Reload the udev rules:
   ```bash
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```

---

### Step 4: Installing Visual Studio Code

Install VS Code using Snap:
```bash
sudo snap install code --classic
```

Then, open VS Code and install the following extensions from the **Marketplace**:
- **C/C++** (by Microsoft)
- **CMake Tools**
- **Raspberry Pi Pico** (by Raspberry Pi)

---

### Step 5: Create a Test Project

Create a simple workspace for your C projects:
```bash
mkdir -p ~/c-playground/helloworld
cd ~/c-playground/helloworld
```

You can later use this folder to test your setup with simple “Hello, World” programs.

-----


### Step 6: Setting Up FreeRTOS

Install and configure a local copy of the FreeRTOS Kernel so that your CMake configuration can link it to your Pico project.

1. Create a hidden folder for FreeRTOS and clone the kernel
```bash
mkdir ~/.freertos
cd ~/.freertos
git clone https://github.com/FreeRTOS/FreeRTOS-Kernel.git .
git checkout V11.2.0
git submodule update --init portable/ThirdParty/Community-Supported-Ports
```

2. Download the **CMake import file**:  
- [FreeRTOS_Kernel_import.cmake](https://github.com/FreeRTOS/FreeRTOS-Kernel-Community-Supported-Ports/blob/main/GCC/RP2350_ARM_NTZ/FreeRTOS_Kernel_import.cmake)

Place it later in the **root of your project**.

3. Add FreeRTOS Path to environment variable. 
You can either:

**Option 1 – Add to `.bashrc`:**
```bash
echo 'export FREERTOS_KERNEL_PATH="$HOME/.freertos"' >> ~/.bashrc
source ~/.bashrc
```

**Option 2 – Add to VS Code `settings.json`: inside your project vscode folder** 
```json
"cmake.configureEnvironment": {
  "FREERTOS_KERNEL_PATH": "${env:HOME}/.freertos"
},
"terminal.integrated.env.linux": {
  "FREERTOS_KERNEL_PATH": "${env:HOME}/.freertos"
}
```

4. Download and save the **FreeRTOSConfig.h** file from:  
[FreeRTOSConfig_examples_common.h](https://github.com/raspberrypi/pico-examples/blob/master/freertos/FreeRTOSConfig_examples_common.h)

It generally goes in the ```config``` folder of your project. 

---

### Step 7: (Optional) Installing Doxygen 

If you plan to generate documentation from your source code (for example, from comments written in Doxygen format), you can install **Doxygen** as follows:

```bash
sudo apt update
sudo apt install doxygen graphviz
```

---

### Step 8: Modify Your CMakeLists.txt

[Check this project CMakeLists.txt](./CMakeLists.txt) as good example. You can use this file as a reference for setting up your own project structure.

Include the Pico SDK and FreeRTOS kernel:
```cmake
# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()

# Include FreeRTOS Kernel libraries
include(FreeRTOS_Kernel_import.cmake)

# Include config only for FreeRTOS target. 
target_include_directories(FreeRTOS-Kernel INTERFACE
${CMAKE_CURRENT_LIST_DIR}/config
)
```

Then, define your executable and link libraries:
```cmake
# Add executable
add_executable(blink
  src/main.c
)

# Link libraries
target_link_libraries(blink
  pico_stdlib
  FreeRTOS-Kernel
  FreeRTOS-Kernel-Heap4
)
```

---

### Step 9: Adjust VS Code Settings

Once the project is created, set the following configuration in `settings.json`:
```json
"raspberry-pi-pico.cmakeAutoConfigure": false,
"raspberry-pi-pico.useCmakeTools": true,
"cmake.configureOnEdit": true,
"cmake.automaticReconfigure": true,
"cmake.configureOnOpen": true
```

This ensures you’re using the CMake Tools extension rather than the Pico extension for building projects.

NOTE: At some point the Ninja stop working inside the project (CMake could not find Ninja).
Hence I had to add it by hand in `settings.json` //ADD RIGHT PATH TO NINJA. GENERALLY NINJA IS AUTOMATICALLY DETECTED, BUT FOR SOME REASON NOT ANYMORE. 
    ```json
    "cmake.configureArgs": [
        "-DCMAKE_MAKE_PROGRAM:FILEPATH=${userHome}/.pico-sdk/ninja/v1.12.1/ninja"
    ]
    ```

---

### Step 10: Verify Installation

To verify everything is working:
1. Plug in your Raspberry Pi Pico.
2. In VS Code, open the **Raspberry Pi Pico** extension.
3. Try to build and upload a simple example (like `blink`).
4. Check the output in the serial terminal.
