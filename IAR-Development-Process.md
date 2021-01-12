# ![Microchip Technology](images/mhgs.png) [](images/iar.png) Graphics Development using IAR Embedded Workbench 

## Introduction

These tutorials provide how-to guides and best practices for using MPLAB Harmony Configurator (MHC), MPLAB Harmony Graphics Composer and IAR Embedded Workbench to configure, generate, program and debug MPLAB Harmony Graphics Suite graphics applications on SAM development boards.

The guide is divided into sections, each section includes summary steps (so you can speed through if you are already familiar with Harmony V3 development boards) and a detailed step-by-step guide.

### Prequisites

* MHC v3.6.5 or higher
* IAR Embedded Workbench v8.50 or higher. [Download IAR for ARM](https://www.iar.com/iar-embedded-workbench)

## IAR Embedded Workbench

 The standalone version of MHC is used to create and configure a complete MPLAB Harmony project. Along side of MHC, Graphics Composer is used to create the graphic UI design. The generate phase of MHC produces source code and establishes the IAR project files which point to the generated code.
 IAR Embedded Workbench IDE in Windows is used to edit, compile and download your project to the SAM development board. IAR IDE will use the files project files created my MHC. You’ll need a valid license for the IAR version that supports ARM development.


## Flash an existing Quickstart IAR project

* [Build project](./build-iar-quickstart-project)
* [Run](./download-run-iar-project)
* [Debug](./download-run-iar-project)


## Create a new Quickstart IAR project

* [Create project](./create-iar-quickstart-project)
* [Build project](./build-iar-quickstart-project)
* [Run](./run-iar-project)
* [Debug](./debug-iar-project)
