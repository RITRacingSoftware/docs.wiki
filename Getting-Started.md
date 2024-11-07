# 1. Get Started with Microcontroller development

The Formula SAE Electronics and Firmware teams runs the majority of Micro-controllers on the STM32 Platform. The [stm32g473ret6](https://www.digikey.com/en/products/detail/stmicroelectronics/STM32G473RET6/10326721) is the specific SKU of STM32 that is used.

To get started with programming alongside a development board install the following software applications:
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [CLion](https://www.jetbrains.com/clion/)
- [Docker](https://www.docker.com/)

*It is highly reccomended to build binaries directly on a bare metal or virtualied Linux machine. To get started with either of the platforms [Ubuntu 22.04 LTS](https://releases.ubuntu.com/jammy/) is a reccomended base to build upon. If building on a virtualized platform follow [this guide](https://adamtheautomator.com/vbox-usb-passthrough/) for setting up USB Passthrough.*

## 2. Package Installation Notes

### SEGGER J-ink (Reccomended)
To have native GDB Debbugging with a J-Link Debug Probe install the 
[J-Link Software and Documentation Pack](https://www.segger.com/downloads/jlink/)
for your operating system

### Docker (Reccomended)

**Linux Systems**:

Docker Installation: For Linux based systems it is reccomended to install Docker via Rancher's [install script](https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade/installation-requirements/install-docker)
- To find the avaiilable Docker versions to install via Ranchers install script refer to the dist folder in [install docker](https://github.com/rancher/install-docker/tree/master/dist)

FSAE Firmware Development is currently on the Docker Stable Release candidate `24.0.9`

For an example installation specifically for `24.0.9` run:
```bash
curl https://releases.rancher.com/install-docker/24.0.9.sh | sh
```
**Windows/Mac Systems**:

To setup docker on windows/mac install [Docker Desktop](https://www.docker.com/products/docker-desktop/)
## 3. Working with an STM32 Dvelopment Board
### (3.a) Setting up the example project
To begin developing on an STM32 development board first clone the repository [STM32G4xx-Template](https://github.com/sls-3445/STM32G4xx-Template)
```bash
git clone https://github.com/sls-3445/STM32G4xx-Template.git

cd STM32G4xx-Template/
```
You should see a similar directory structure as displayed here within your project directory:
```bash
../STM32G4xx-Template/
.
├── docker
│   ├── Dockerfile
│   ├── entrypoint-linux.sh
│   └── requirements.in
├── lib
│   ├── Core
│   ├── FreeRTOS-Kernel
│   └── STM32CubeG4
├── Makefile
├── openocd.cfg
├── README.md
├── scripts
│   ├── build.sh
│   ├── clean.sh
│   ├── enter-docker.cmd
│   ├── enter-docker.sh
│   ├── flash-debug.sh
│   ├── flash.sh
│   ├── run-in-docker.cmd
│   ├── run-in-docker.sh
│   ├── setup.cmd
│   └── setup.sh
├── src
│   ├── app
│   │   ├── main.c
│   │   └── main.h
│   ├── core_config.h
│   ├── FreeRTOSConfig.h
│   └── stm32g4xx_hal_conf.h
├── STM32G473RETx_FLASH.ld
└── TODO.md

```
### (3.b) Installing Core Libaries
For sake of efficiency and space, each external repository which contributes
to building the main ST binary is seperated out in git submodules.
To install these external libraries run:

> Note: Prior to using git submodules you may need to [add an ssh key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to your github account.

```bash
git submodule init

git submodule update
```

After installing the submodules the `lib/Core`, `lib/FreeRTOS-Kernel`, and `lib/STM32CubeG4`
 folders should be populated with`.c` and `.h` to get started with
 development


### (3.c) Scaffolding an STM32 Application
Once the template is cloned edit `main.c` to be able to import all the nessecary drivers and bootstrap a basic heartbeat application
```c
#include "main.h"

#include <stdbool.h>
#include "driver/can.h"
#include "driver/clock.h"
#include "driver/gpio.h"
#include "driver/i2c.h"
#include "driver/interrupts.h"

#include "../lib/FreeRTOS-Kernel/include/FreeRTOS.h"
#include "../lib/FreeRTOS-Kernel/include/task.h"


void heartbeat_task(void *pvParameters) {
	(void) pvParameters;
	while(true)
	{
		GPIO_toggle_heartbeat();
		vTaskDelay(500 / 1000);
        // TODO find portTICK_PERIOD_MS constant
	}
}

int main(void)
{
	// Drivers
	if (!Clock_init()) {
		Error_Handler();
	}
	GPIO_init();
	if (!I2C_init()) {
		Error_Handler();
	}
	if (!CAN_init()) {
		Error_Handler();
	}
	Interrupts_init();

	int err = xTaskCreate(heartbeat_task, 
        "heartbeat", 
        1000,
        NULL,
        4,
        NULL);
    if (err != pdPASS) {
        Error_Handler();
    }

    // hand control over to FreeRTOS
    vTaskStartScheduler();

    // we should not get here ever
    Error_Handler();
}

// Called when stack overflows from rtos
// Not needed in header, since included in FreeRTOS-Kernel/include/task.h
void vApplicationStackOverflowHook( TaskHandle_t xTask, char *pcTaskName)
{
	(void) xTask;
	(void) pcTaskName;

    Error_Handler();
}

void Error_Handler(void)
{
	Interrupts_disable();
	while (true) {}
}
```
### (3.c) Setting up the build tooling
Install the nessecary build packages
```
sudo apt-get install -y \
cmake \
gcc-arm-none-eabi \
gdb-multiarch \
openocd
```
Now edit `openocd.cfg` with the following statements
```
source [find interface/jlink.cfg]
transport select swd
source [find target/stm32g4x.cfg]
bindto 0.0.0.0
```
### (3.d) Flashing