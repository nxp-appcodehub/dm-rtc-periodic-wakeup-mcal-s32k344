# NXP Application Code Hub
[<img src="https://mcuxpresso.nxp.com/static/icon/nxp-logo-color.svg" width="100"/>](https://www.nxp.com)

## RTC Periodic Wakeup from Standby with UART
This demo shows how to configure and use the RTC API timer to periodically wake up the S32K344 microcontroller from Standby low-power mode and send UART messages using the NXP S32K3 AUTOSAR Real-Time Drivers (RTD) MCAL layer and S32 Design Studio.

The example configures the RTC API compare register to fire after approximately 5 seconds (SIRC 32 kHz x 160000 counts). When the user presses button SW2, the MCU switches its clock to FIRC, arms the RTC API wakeup channel via the ICU driver, starts the GPT/RTC timer, and enters Standby mode. On S32K344 wakeup from Standby triggers a functional reset, so execution restarts from `main()`. The reset reason is read with `Mcu_GetResetReason()` to distinguish a wakeup reset from a cold boot. A persistent wakeup counter stored in retention RAM (`.standby_data` linker section, not zeroed by the C startup) tracks the cumulative number of standby/wakeup cycles. All status messages are transmitted over LPUART6 to a serial terminal.

[<p><img src="images/FRDM-A-S32K344-RTC-Wakeup.png" width="400"/></p>](./images/FRDM-A-S32K344-RTC-Wakeup.png)

#### Boards: FRDM-A-S32K344
#### Categories: Real Time Clock
#### Peripherals: TIMER, CLOCKS
#### Toolchains: S32 Design Studio IDE

## Table of Contents
1. [Software and Tools](#step1)
2. [Hardware](#step2)
3. [Setup](#step3)
4. [Results](#step4)
5. [Support](#step5)
6. [Release Notes](#step6)

## 1. Software and Tools<a name="step1"></a>
This example was developed using the FRDM Automotive Bundle for S32K3 + S32M27. To download and install the complete software and tools ecosystem, use the following link:
- [ FRDM Automotive S32K3 + S32M27 Board Installation Package](https://www.nxp.com/app-autopackagemgr/automotive-software-package-manager:AUTO-SW-PACKAGE-MANAGER?currentTab=0&selectedDevices=S32K3&applicationVersionID=203)

## 2. Hardware<a name="step2"></a>
### 2.1 Required Hardware
- Personal Computer
- Type-C USB cable
- [FRDM-A-S32K344](https://www.nxp.com/design/design-center/development-boards-and-designs/FRDM-A-S32K344)
 [<p><img src="https://www.nxp.com/assets/images/en/dev-board-image/FRDM-A-S32K344-TOP.png" width="400"/></p>](https://www.nxp.com/assets/images/en/dev-board-image/FRDM-A-S32K344-TOP.png)

### 2.2 Debugger Connection
- Connect the Type-C USB cable to PC and FRDM-A-S32K344 board for power supply and debugging

## 3. Setup<a name="step3"></a>

### 3.1 Import the Project into S32 Design Studio IDE
1. Open S32 Design Studio IDE, in the Dashboard Panel, choose **Import project from Application Code Hub**.
   [<p><img src="images/import_project_1.png" width="400"/></p>](./images/import_project_1.png)

2. Find the demo by searching: [dm-rtc-periodic-wakeup-mcal-s32k344](https://mcuxpresso.nxp.com/appcodehub?search=dm-rtc-periodic-wakeup-mcal-s32k344)
3. Open the project, click the **GitHub link**, S32 Design Studio IDE will automatically retrieve project attributes, then click **Next>**.
    [<p><img src="images/import_project_3.png" width="600"/></p>](./images/import_project_3.png)

4. Select **main** branch and then click **Next>**.

5. Select your local path for the repo in **Destination->Directory:** window. The S32 Design Studio IDE will clone the repo into this path, click **Next>**.

6. Select **Import existing Eclipse projects** then click **Next>**.

7. Select the project in this repo (only one project in this repo) then click **Finish**.

### 3.2 Generating, Building and Running the Example
1. In Project Explorer, right-click the project and select **Update Code and Build Project**. This will generate the configuration (Pins, Clocks, Peripherals), update the source code and build the project using the active configuration (e.g. Debug_FLASH).
Make sure the build completes successfully and the *.elf file is generated without errors.
[<p><img src="images/update_and_build.png" width="200"/></p>](./images/update_and_build.png)
Press **Yes** in the **SDK Component Management** pop-up window to continue.

1. Go to **Debug** and select **Debug Configurations**. There will be a debug configuration for this project:
[<p><img src="images/Debug_config.png" width="200"/></p>](./images/Debug_config.png)

        Configuration Name                  Description
        -------------------------------     -----------------------
        $(example)_debug_flash_pemicro      Debug the FLASH configuration using PEmicro probe

    Select the desired debug configuration and click on **Debug**. Now the perspective will change to the **Debug Perspective**.
    Use the controls to control the program flow.

> **Note:** When the S32K344 enters Standby mode the debugger will disconnect. To continue observing the application behavior, monitor the output on the UART serial terminal (115200 baud, 8N1). To resume step-through debugging, start a new debug session once the MCU has woken up and re-enumerated.

### 3.3 How It Works
After initializing the MCU clocks (PLL at 160 MHz), Platform, Port, LPUART6, and DIO, the application reads the reset reason with `Mcu_GetResetReason()` immediately after `Mcu_SetMode(McuModeSettingConf_Run)`.

**Cold boot / external reset (`MCU_F_EXR_RESET`, value 0x0F):**
The wakeup counter is cleared to zero and the startup banner is printed over UART. The green LED is turned on. The main loop polls button SW2 (`DioConf_DioChannel_DioChannel_USR_SW0`).

**Standby wakeup (`MCU_WAKEUP_REASON`, value 0x1C):**
The persistent `wakeup_count` variable (stored in the `.standby_data` retention RAM section which is not zeroed by the C startup on any reset) is incremented and the wakeup count is printed. The main loop then waits for another button press.

**Entering Standby:**
When SW2 is pressed the application:
1. Prints an entering-standby message and turns off the green LED.
2. Switches the system clock to FIRC at 24 MHz (`McuClockSettingConfig_Standby`).
3. Initializes the ICU driver and enables edge detection on the `IcuChannel_RTC_API` wakeup channel.
4. Initializes the GPT driver and starts the RTC API timer with compare value 160000 (5000 ms x 32 SIRC ticks/ms).
5. Calls `Mcu_SetMode(McuModeSettingConf_Standby)`.

On S32K344, wakeup from Standby causes a **functional reset** - execution does not resume after `Mcu_SetMode`. Instead, the MCU reboots and restarts from the beginning of `main()` where `MCU_WAKEUP_REASON` is detected.

**Retention RAM:** The `wakeup_count` variable is placed in the `.standby_data` (NOLOAD) linker section, which is positioned before `__sram_bss_start` in internal SRAM. The startup code only zeroes the BSS region starting at `__sram_bss_start`, so `.standby_data` retains its value across the standby wakeup reset.

## 4. Results<a name="step4"></a>
Open a serial terminal on the enumerated COM port with the following settings:
- **115200 baud, 8 data bits, no parity, 1 stop bit, no flow control**.

[<p><img src="images/FRDM-A-S32K344-RTC-Wakeup-Term.png" width="600"/></p>](./images/FRDM-A-S32K344-RTC-Wakeup-Term.png)

Once the application is running, the following sequence is printed to the terminal:

**Initial power-on / cold reset:**
```
[WKPU] RTC Periodic Wakeup demo started.
[WKPU] Press SW2 to enter standby. MCU will wake up after ~5 s.
```

**After pressing SW2:**
```
[WKPU] Button pressed. Entering standby...
```

**After each RTC wakeup (~5 s later):**
```
[WKPU] Woke up from standby. Total wakeups: 1
```
```
[WKPU] Woke up from standby. Total wakeups: 2
```

The wakeup counter increments on every standby/wakeup cycle and resets to zero only on a cold boot or external reset.

## 5. Support<a name="step5"></a>
For general technical questions related to NXP microcontrollers, please use the [NXP Community Forum](https://community.nxp.com/).
#### Project Metadata

<!----- Boards ----->
[![Board badge](https://img.shields.io/badge/Board-FRDM&ndash;A&ndash;S32K344-blue)](https://mcuxpresso.nxp.com/appcodehub?boards=FRDM-A-S32K344)

<!----- Categories ----->
[![Category badge](https://img.shields.io/badge/Category-REAL%20TIME%20CLOCK-yellowgreen)](https://mcuxpresso.nxp.com/appcodehub?category=rtc)

<!----- Peripherals ----->
[![Peripheral badge](https://img.shields.io/badge/Peripheral-TIMER-yellow)](https://mcuxpresso.nxp.com/appcodehub?peripheral=timer)
[![Peripheral badge](https://img.shields.io/badge/Peripheral-CLOCKS-yellow)](https://mcuxpresso.nxp.com/appcodehub?peripheral=clocks)

<!----- Toolchains ----->
[![Toolchain badge](https://img.shields.io/badge/Toolchain-S32%20Design%20Studio%20IDE-orange)](https://mcuxpresso.nxp.com/appcodehub?toolchain=s32_design_studio_ide)

Questions regarding the content/correctness of this example can be entered as Issues within this GitHub repository.

>**Note**: For more general technical questions regarding NXP Microcontrollers and the difference in expected functionality, enter your questions on the [NXP Community Forum](https://community.nxp.com/)

[![Follow us on Youtube](https://img.shields.io/badge/Youtube-Follow%20us%20on%20Youtube-red.svg)](https://www.youtube.com/NXP_Semiconductors)
[![Follow us on LinkedIn](https://img.shields.io/badge/LinkedIn-Follow%20us%20on%20LinkedIn-blue.svg)](https://www.linkedin.com/company/nxp-semiconductors)
[![Follow us on Facebook](https://img.shields.io/badge/Facebook-Follow%20us%20on%20Facebook-blue.svg)](https://www.facebook.com/nxpsemi/)
[![Follow us on Twitter](https://img.shields.io/badge/X-Follow%20us%20on%20X-black.svg)](https://x.com/NXP)


## 6. Release Notes<a name="step6"></a>
| Version | Description / Update                           | Date                        |
|:-------:|------------------------------------------------|----------------------------:|
| 1.0     | Initial release on Application Code Hub        | July 15<sup>th</sup> 2026   |
| 1.1     | Updated to FRDM Automotive S32K3 + S32M27 (RTD 7.0.1) |August 26<sup>th</sup> 2026|
