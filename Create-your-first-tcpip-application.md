# **Create your first TCP/IP Application**

## **Overview**
This tutorial demonstrates how to create a MPLAB® Harmony 3 TCP/IP application project.

The tutorial implements a simple TCP/IP Client application on a microcontroller development board. This will guide you through the steps to create a new TCP/IP application using MPLAB® Harmony 3 modules. 

**Note** : This guide demonstrates the creation of a TCP/IP demo on the **SAME70 Xplained Ultra** board with the **LAN8740 PHY Daughter board**. These steps can be extended for other Microchip hardware development boards supported by Harmony 3, applying the device/board specific configuration changes.

## **Software Setup**

The instructions in this tutorial assume that you have already installed the following software.
* [MPLAB® X Integrated Development Environment](https://www.microchip.com/mplab/mplab-x-ide)
* [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers)
* [MPLAB® Harmony Configurator](https://www.microchip.com/mplab/mplab-harmony)
* [MPLAB® Harmony](https://www.microchip.com/mplab/mplab-harmony)

To create the H3 TCP/IP application, ensure to install/download versions of dependent modules mentioned in the [software-dependencies](https://github.com/Microchip-MPLAB-Harmony/net/blob/master/release_notes.md#software-dependencies) of net release notes.

## **Hardware Setup**
The following tools can be used to program and debug the application on the target hardware. 
* Embedded Debugger ([EDBG](http://ww1.microchip.com/downloads/en/devicedoc/atmel-42096-microcontrollers-embedded-debugger_user-guide.pdf)).
* [MPLAB® ICD4]( https://www.microchip.com/DevelopmentTools/ProductDetails/DV164045) + ICD4/PICKIT 4 Target Adapter Board using JTAG interface.
 
 
The following hardware development boards are currently supported by Harmony 3 TCP/IP applications. 
* [SAME70 Xplained Ultra](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113)
* [SAME54 Xplained PRO](https://www.microchip.com/developmenttools/ProductDetails/ATSAME54-XPRO)
* [SAMA5D2 Xplained Ultra](https://www.microchip.com/DevelopmentTools/ProductDetails/ATSAMA5D2C-XULT)
* [SAM9X60-EK Evaluation Kit](https://www.microchip.com/developmenttools/ProductDetails/DT100126)
* [PIC32MZ Embedded Connectivity with FPU (EF) Starter Kit](https://www.microchip.com/Developmenttools/ProductDetails/DM320007)
* [PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/DM320010-C)
* [PIC32 Ethernet Starter Kit II ](https://www.microchip.com/DevelopmentTools/ProductDetails/DM320004-2)

The instructions in this guide are applicable to any of these developement boards. Hardware settings are board dependent and may vary between boards.

Refer to the following section in the Harmony 3 TCP/IP help document for the general board settings needed for running the TCP/IP applications.
* [Demonstration Hardware](https://microchip-mplab-harmony.github.io/net/01098.html)

## **Creating a new Harmony project**

Follow the steps to create a basic Harmony project.

1. Open the **MPLAB® X IDE**.
1. Create a New Project by clicking the New Project icon ![Microchip Technology](images/Create-your-first-tcpip-application/01_btn_new_project.png) or by selecting File > **New Project**.

1. In the New Project window select **32-Bit MPLAB® Harmony 3 Project** and click **Next**

    ![Microchip Technology](images/Create-your-first-tcpip-application/02_new_project_step1.png)


    **Note:** The MPLAB® Harmony 3 Project will not be displayed if the MPLAB® Harmony 3 Configurator plug-in is not installed. It has to be installed before continuing with the next steps.

 1. In the **Framework Path**, enter the path of the folder to which the MPLAB Harmony 3 packages are downloaded.
 ![Microchip Technology](images/Create-your-first-tcpip-application/03_new_project_h3_location.png)

 1. In the Project Setting dialog window, fill in or select the information needed as follows:
    * **Location**: First, create a "tcpip_client_getting_started" folder in the location of your choice (for example, create the application project inside the 'h3\net\apps' folder). Then enter the path in this field.
    * **Folder**: Project Folder name. For example, **sam_e70_xult**.
    * **Name**: Project Name i.e. **tcpip_client_getting_started**.
    * **Path**: Selecting the above fields auto populates the **Path**.
    
    ![Microchip Technology](images/Create-your-first-tcpip-application/04_new_project_h3_name_folder.png)
    
    * Click **Next**.

1. In the Configuration Settings dialog window, fill in or select the information needed as follows:
    * **Name**: Configuration Name. For example, **sam_e70_xult**.
    * **Target Device**: Following table shows the target device part number used on few of the demo hardware boards supported by TCP/IP demos. 
     
    | Target Board| Traget Device |
    |-------------|----------------------------------------------------------|
    | SAME70 Xplained Ultra                                                  | ATSAME70Q21B          |
    | SAMV71 Xplained Ultra                                                  | ATSAMV71Q21B          |
    | SAM E54 Xplained Pro                                                   | ATSAME54P20A          |
    | PIC32MZ Embedded Connectivity with FPU (EF) Starter Kit                | PIC32MZ2048EFH144     |
    | PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit (Crypto)  | PIC32MZ2064DAS169     |


    For this example, select ATSAME70Q21B. 

    ![Microchip Technology](images/Create-your-first-tcpip-application/05_new_project_device_select.png)

    * Click **Finish**.

1. First time when you create a Harmony 3 project, "Window Manager Selection Dialog" appears. The user can select "Standalone" or "Native" depending upon the preference. "Standalone" opens the MHC in a separate window. "Native" opens MHC as a window within MPLAB® X IDE.

    ![Microchip Technology](images/Create-your-first-tcpip-application/06_new_project_step5.png)

1. Click **Launch** in Configuration Database Setup dialog, to open MPLAB® Harmony Configurator plugin.   
![Microchip Technology](images/Create-your-first-tcpip-application/07_project_start_config_database.png)

1. If the above dialog window doesn't appear then MHC can be launched by selecting MPLAB® Harmony 3 Configurator under **Tools -> Embedded**.  
![Microchip Technology](images/Create-your-first-tcpip-application/08_project_start_mhc.png)

1. MHC can be launched from **Tools -> Embedded -> MPLAB® Harmony 3 Configurator**. The default standalone Harmony configurator will be as shown below.

    Different parts of configurator are,
    * **Available Components**
    * **Active Components**
    * **Project Graph**
    * **Configuration Options**
    * **Console Window**   

    ![Microchip Technology](images/Create-your-first-tcpip-application/09_project_mhc_open.png)

1. Depending upon the application needs, the necessary components can be added from the **Available Components**. 
 
1. Go to **Available Components -> Board Support Packages (BSPs)** and double click on the Board support package for the target board. Below example shows the BSP for SAME70 Xplained Ultra board.

    ![Microchip Technology](images/Create-your-first-tcpip-application/10_project_mhc_window1.png)

    After adding BSP, the Project Graph will look as below:
    
    ![Microchip Technology](images/Create-your-first-tcpip-application/11_project_bsp_added.png)   

 
Basic components needed for creating a project will be available in project graph by default.
The next step would be to configure the components based on the application needs.

## **Add TCP/IP Components**
The **TCP/IP** components can be added from the **Available Components**. Go to **Available Components -> Libraries -> TCPIP**

The TCP/IP components are categorized into 5 different groups and a configurator is available for each group.

These configurators are,
* **TCP/IP Application Layer Configurator**
* **TCP/IP Transport Layer Configurator**
* **TCP/IP Network Layer Configurator**
* **TCP/IP Driver Layer Configurator**
* **TCP/IP Basic Configurator**
  
    ![Microchip Technology](images/Create-your-first-tcpip-application/12_project_avlbl_comp_tcpip.png) 

    **Note:** It is recommended to add the TCP/IP components using these configurators.

    When the components are added using configurators, the dependent modules will be auto-activated.

## **Application Layer Configurator**

1. Select the **TCP/IP Application Layer Configurator** and double click. 
    This step will add the **TCP/IP Application Layer Configurator** inside the **APPLICATION LAYER** group.

    This step also creates a hierarchy of groups as **Root->TCP/IP STACK->APPLICATION LAYER**. 
1. Verify the hierarchy by going back to **TCP/IP STACK** group by clicking on **up** button (marked in blue circle).

    ![Microchip Technology](images/Create-your-first-tcpip-application/13_project_tcpip_app_configurator.png)

1. Go back to **Root** by clicking on **up** button.

    ![Microchip Technology](images/Create-your-first-tcpip-application/15_project_tcpip_app_configurator_tcpip.png)

1. The **Root** project graph will be displayed as shown below.

    ![Microchip Technology](images/Create-your-first-tcpip-application/14_project_tcpip_app_configurator_root.png)

1. Double click on the **TCP/IP STACK** to go inside the group. This is a placeholder for different protocol layers that are part of the TCP/IP stack. At the moment, only the Application Layer is added to this group.

1. Double click on the **APPLICATION LAYER** to go inside the group for adding TCP/IP Application Layer protocols.

1. Select the **TCP/IP Application Layer Configurator**. See the configurations options on righthand side.

    ![Microchip Technology](images/Create-your-first-tcpip-application/16_project_tcpip_app_configurator_1.png)

    Different application protocols supported in the Harmony TCP/IP stack are listed.

    Start selecting the required TCP/IP application layer protocols from the **Configuration Options** on righthand side.

1. For the Getting Started demo, select the **DHCP CLIENT**. This step will auto-activate all the dependent components.

1. Click **Yes** to add the **Harmony Core** component.

    ![Microchip Technology](images/Create-your-first-tcpip-application/17_project_tcpip_app_configurator_dhcpc.png)

1. Click **No** to for the FreeRTOS auto-activation as this demo does not need the FreeRTOS.

    ![Microchip Technology](images/Create-your-first-tcpip-application/18_project_tcpip_app_configurator_rtos.png)

1. Click **Yes** to add the **TIME** (sys_time) component.

    ![Microchip Technology](images/Create-your-first-tcpip-application/19_project_tcpip_app_configurator_time.png)

1. Click **Yes** to add the **CONSOLE** (sys_console) component.

    ![Microchip Technology](images/Create-your-first-tcpip-application/20_project_tcpip_app_configurator_console.png)

1. Click **Yes** to connect the **CONSOLE** component with **TCP/IP CORE**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/21_project_tcpip_app_configurator_tcpipcore.png)

1. Click **Yes** to add the **DEBUG** (sys_debug) component.

    ![Microchip Technology](images/Create-your-first-tcpip-application/21_project_tcpip_sys_debug.png)

1. Click **Yes** to connect the **DEBUG** component with **CONSOLE**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/21_project_tcpip_sys_debug_console.png)

1. Click **Yes** to add the **IPv4** component in TCP/IP Network Layer.

    ![Microchip Technology](images/Create-your-first-tcpip-application/22_project_tcpip_app_configurator_ipv4.png)

1. Click **Yes** to add the **ARP** component in TCP/IP Network Layer.

    ![Microchip Technology](images/Create-your-first-tcpip-application/23_project_tcpip_app_configurator_arp.png)

1. Click **Yes** to add the **UDP** component in TCP/IP Transport Layer.

    ![Microchip Technology](images/Create-your-first-tcpip-application/24_project_tcpip_app_configurator_udp.png)

    After the auto-activation of dependent components, the **DHCP CLIENT** component is added to Project Graph

    ![Microchip Technology](images/Create-your-first-tcpip-application/25_project_tcpip_app_configurator_dhcpc_done.png)

1. Add the **DNS CLIENT** to **APPLICATION LAYER**

    ![Microchip Technology](images/Create-your-first-tcpip-application/26_project_tcpip_app_configurator_dnsc.png)

## **Transport Layer Configurator**
1. Click on **up** button(shown red circle) to go to one level up.

    ![Microchip Technology](images/Create-your-first-tcpip-application/27_project_tcpip_app_configurator_back.png)

    Now, you see the TCP/IP Stack component layers

    ![Microchip Technology](images/Create-your-first-tcpip-application/27_project_tcpip_app_configurator_stack.png)


1. Double Click on the **TRANSPORT LAYER** and select the **TCP/IP Transport Layer Configurator**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/28_project_tcpip_trans_configurator.png)

    UDP has been auto-activated while adding the Application Layer components.

1. Add the **TCP** protocol support for this demo. 

    ![Microchip Technology](images/Create-your-first-tcpip-application/29_project_tcpip_trans_configurator_tcp.png)

1. Click **Yes** to add the **TCP** component in the TCP/IP Transport Layer

    ![Microchip Technology](images/Create-your-first-tcpip-application/30_project_tcpip_trans_configurator_tcp_done.png)

## **Network Layer Configurator**
1. Go back to the **TCP/IP STACK** layer. Double Click on the **NETWORK LAYER**. Select the **TCP/IP Network Layer Configurator**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/31_project_tcpip_network_configurator.png)

1. Add the **ICMPv4** protocol support for this demo. 

    ![Microchip Technology](images/Create-your-first-tcpip-application/32_project_tcpip_network_icmp.png)

1.  Click **Yes** to add the **ICMPv4** component in the TCP/IP Network Layer

    ![Microchip Technology](images/Create-your-first-tcpip-application/33_project_tcpip_network_icmp_done.png)


## **Driver Layer Configurator**

1.  Go back to the **TCP/IP STACK** layer. Double Click on the **DRIVER LAYER**. Select the **TCP/IP Driver Layer Configurator**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/34_project_tcpip_drv_layer.png)

1.  Add the Ethernet MAC driver. For SAME70, the internal MAC is called **GMAC** (the internal MAC is called **ETHMAC** for the PIC32M devices). 

    ![Microchip Technology](images/Create-your-first-tcpip-application/35_project_tcpip_drv_gmac.png)

1. Click **Yes** to add the **GMAC** component in the TCP/IP Driver Layer.
1. Click **Yes** to connect the **GMAC** component with the **NETCONFIG**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/36_project_tcpip_drv_mac_depndncy.png)

1. Add the Ethernet PHY driver. For the SAME70 Xplained Ultra board with the LAN8740 PHY daughter board, select the PHY device **LAN8740**. (See the development board user-guide to identify the Ethernet PHY device supported by the hardware)

    ![Microchip Technology](images/Create-your-first-tcpip-application/37_project_tcpip_drv_lan8740.png)

1. Click **Yes** to add the **LAN8740** component in the TCP/IP Driver Layer.

    ![Microchip Technology](images/Create-your-first-tcpip-application/37_project_tcpip_drv_lan8740.png)


1. The PHY driver addition will trigger the auto-activation of the **MIIM_Driver**. 

    ![Microchip Technology](images/Create-your-first-tcpip-application/38_project_tcpip_drv_miim.png)    

1. Click **Yes** to add the **MIIM_Driver** component in the TCP/IP Driver Layer.

    ![Microchip Technology](images/Create-your-first-tcpip-application/39_project_tcpip_drv_miim_done.png) 


## **Basic Configuration**

1. Go back to the **TCP/IP STACK** layer. 

    ![Microchip Technology](images/Create-your-first-tcpip-application/40_project_tcpip_tcpip_stack.png) 

1. Double Click on the **Basic Configuration**. Select the **TCP/IP Basic Configurator**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/41_project_tcpip_basic.png) 

    **Basic STACK Configuration** and **Network Configuration** are already auto-activated, during previous steps.

1. Add the **TCPIP CMD** to the **Basic Configuration**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/42_project_tcpip_basic_cmd.png) 

1. Click **Yes** to connect the **COMMAND** component with **CONSOLE**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/42_project_tcpip_basic_cmd_console.png)

## **Add/Configure other components**
The **tcpip_client_getting_started** demo implementation needs few Harmony components. In this section, we will add and configure the required components.

1. Go back to the first window of Project Graph by selecting **Root** from drop-down menu. 

    ![Microchip Technology](images/Create-your-first-tcpip-application/43_project_tcpip_root.png) 

    The **Root** layer will be as shown below. The diamond-shaped buttons are unsatisfied dependencies.

    ![Microchip Technology](images/Create-your-first-tcpip-application/44_project_tcpip_root_1.png) 

1. Add **TC0** to satisfy the **TMR** dependency. To find the satisfier, right click on red button near **TMR**. 

    ![Microchip Technology](images/Create-your-first-tcpip-application/45_project_tcpip_root_tc.png)

1. Select **TC0**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/46_project_tcpip_root_tc_done.png)

1. Add **USART1** to satisfy **UART** dependency. To find the satisfier, right click on red button near **UART**. 

    ![Microchip Technology](images/Create-your-first-tcpip-application/47_project_tcpip_root_usart.png)

1. Select **USART1** in the Project Graph.

    ![Microchip Technology](images/Create-your-first-tcpip-application/48_project_tcpip_root_usart_done.png)

1. Set the **Baud Rate** to **115200**  at Configuration Options of **USART1** (press enter after typing the new baud rate).

    ![Microchip Technology](images/Create-your-first-tcpip-application/49_project_tcpip_root_usart_baud.png)

1. Select the **COMMAND** in the Project Graph. Ensure **Command Print Buffer Size (512-8192)** has minimum **2560** (for SAM devices).

    ![Microchip Technology](images/Create-your-first-tcpip-application/49_project_tcpip_console.png)

1. Select the **System** in the Project Graph. In Configuration Options, set the **Heap Size (bytes)** to **44960**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/49_project_tcpip_root_system_heap.png)

1. Now, the Project Graph will be as follows.

    ![Microchip Technology](images/Create-your-first-tcpip-application/49_project_tcpip_root.png)


## **Clock Configuration**
Here we configure the device to supply the right clock for the CPU and Peripherals.

1. Open the **MHC -> Tools -> Clock Configuration**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/50_project_tcpip_clock_config.png)


1. Select the **Clock Configuration**.

    This demo can run with default clock configuration. 

    Confirm the **Processor Clock (HCLK)** is **300,000,000 Hz** and the **Master Clock (MCK)** is **150,000,000 Hz**. 

    ![Microchip Technology](images/Create-your-first-tcpip-application/51_project_tcpip_clock_dflt_config.png)

    **Note** : This setting is valid for the SAME70 devices; for other devices the settings will be different. For more information, check the device datasheet.


## **MPU Configuration**
The MPU (Memory Protection Unit) is for the configuration of the memory regions. This configuration is applicable only for the **SAM** devices.
1. Open **MHC -> Tools -> MPU Configuration**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/52_project_tcpip_mpu_config.png)


1. Make the following configurations (marked in red) for the **GMAC Descriptor** in the **MPU Configuration**, if not already present.

    ![Microchip Technology](images/Create-your-first-tcpip-application/53_project_tcpip_mpu_config_done.png)


## **NVIC Configuration**
The NVIC (Nested Vectored Interrupt Controller) is for the configurion of the interrupts.  This configuration is applicable only for **SAM** devices.

1. Open **MHC -> Tools -> NVIC Configuration**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/54_project_tcpip_nvic_config.png)

1. Verify whether all the **GMAC(Ethernet MAC)** interrupt is enabled. (Apart from the interrupt shown in in the image, **GMAC_Q1** to **GMAC_Q5** will be enabled for SAME70/SAMV71 devices.)


## **Pin Configuration**
The I/O pins on the device can have alternate functions other than the general purpose I/O function. Here, we will configure the functionality of the I/O pins required for this demo.

1. Open **MHC -> Tools -> Pin Configuration**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/55_project_tcpip_pin_config.png)

    The default state of the Pin Configuration window is as shown below.

    ![Microchip Technology](images/Create-your-first-tcpip-application/56_project_tcpip_pin_config_1.png) 

1. Verify the pin configuration by the **BSP** (Board Support Packages).

    The **BSP** components come with pre-configured pin details specific to that board. For example, the **BSP** for the **SAME70 Xplained Ultra** has configuration for the **SWITCH, LED1, LED2**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/57_project_tcpip_pin_config_bsp.png)


1.  Configure the pins for **USART1** as shown below.

    ![Microchip Technology](images/Create-your-first-tcpip-application/58_project_tcpip_pin_config_usart.png)

1.  Configure the pins for **GMAC**.

    Refer to the SAME70 Xplained Ultra board schematic for the GMAC pins.
    
    ![Microchip Technology](images/Create-your-first-tcpip-application/59_project_tcpip_pin_config_gmac_schematic.png)

    Configure the GMAC pins as shown below.
    
    ![Microchip Technology](images/Create-your-first-tcpip-application/59_project_tcpip_pin_config_gmac.png)

## **Code Generation**
Once Harmony components are added using MHC to the Project Graph, it's time to generate the source files based on the configurations.

1. Generate the code by clicking the **Generate Code** button (marked in red).

    ![Microchip Technology](images/Create-your-first-tcpip-application/60_project_tcpip_generate_code.png)

1. Click the **Save As** button to save the generated configuration.

    ![Microchip Technology](images/Create-your-first-tcpip-application/61_project_tcpip_generate_code_1.png)

1. Click the **Save** button to save the configuration.

    ![Microchip Technology](images/Create-your-first-tcpip-application/61_project_tcpip_generate_code_2.png)

1. Select the **Merge Strategy** as **USER ALL**. Refer to the MHC documenation for different merge strategy options.

    ![Microchip Technology](images/Create-your-first-tcpip-application/62_project_tcpip_generate_code_3.png)

1. Click the **Generate** button to start the code generation.

    ![Microchip Technology](images/Create-your-first-tcpip-application/63_project_tcpip_generate_code_4.png)

1. After the successful code generation, verify it by checking the **Projects** tab on lefthand side.

    ![Microchip Technology](images/Create-your-first-tcpip-application/61_project_tcpip_generate_code_2.png)

## **Application Coding**

Now, you have the MPLAB® Harmony components configured for a TCP/IP application. The Getting-Started demo implments a simple TCP/IP Client application. This application is written using the API's provided by the MPLAB® Harmony TCP/IP Stack.

There is already a TCP/IP Client implemented at **Harmony_Repo_Path/h3/net/apps/tcpip_tcp_client**. Let's make use of those source files for the **tcpip_client_getting_started** demo.

1. Copy the application files from **../h3/net/apps/tcpip_tcp_client**.

    The files are **app.c**, **app.h**, **app_commands.c**, **app_commands.h**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/64_project_copy_app_files.png)


1. Paste the application files at **../h3/net/apps/tcpip_client_getting_started**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/65_project_paste_app_files.png)

1. Add the header files  to **tcpip_client_getting_started** MPLAB project.

    **app.h** is already added to the project. Perform this step for adding **app_commands.h**. Right Click on **Header Files** -> Select **Add Existing Item...**    
    ![Microchip Technology](images/Create-your-first-tcpip-application/66_project_tcpip_add_file_header.png)

1. Open the **h3\net\apps\tcpip_client_getting_started\firmware\src** folder. Select the **app_commands.h** and Click **Select**

    ![Microchip Technology](images/Create-your-first-tcpip-application/67_project_tcpip_add_file_header_1.png)

1. Verify that the **app_commands.h** file has been added to the project as shown in the picture below.

    ![Microchip Technology](images/Create-your-first-tcpip-application/68_project_tcpip_add_file_header_2.png)

1. Add the source files  to the **tcpip_client_getting_started** MPLAB project.

    **app.c** is already added to the project. Perform this step for adding the **app_commands.c**. Right Click on **Source Files** -> Select **Add Existing Item...**    

    ![Microchip Technology](images/Create-your-first-tcpip-application/69_project_tcpip_add_file_source.png)

1. Open **h3\net\apps\tcpip_client_getting_started\firmware\src** folder. Select the **app_commands.c** and Click **Select**

    ![Microchip Technology](images/Create-your-first-tcpip-application/70_project_tcpip_add_file_source_1.png)

1. Verify that the **app_commands.c** file has been added to project as shown in the picture below.

    ![Microchip Technology](images/Create-your-first-tcpip-application/71_project_tcpip_add_file_source_2.png)

## **Build the Application**

1. Open the project **Properties** by Right Clicking on the project name (tcpip_client_getting_started).

    ![Microchip Technology](images/Create-your-first-tcpip-application/72_project_tcpip_pjct_properties.png)

1. Ensure that the **XC32** Compiler Toolchain is selected. Press **OK**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/73_project_tcpip_pjct_properties_1.png)   

1. Build the application by clicking on the **Build Main Project**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/74_project_tcpip_build.png)

1. Verify the build results. Make sure that the build is successful.

    ![Microchip Technology](images/Create-your-first-tcpip-application/74_project_tcpip_build_result.png)

## **Program the Application**
Now, the project is ready to be programmed on the hardware board. Refer to the hardware user-guide to see the different programming options supported.

The SAM70 Xplained Ultra board can be programmed using the on-board debugger **EDBG**.

1. Connect a micro-USB cable from computer to the **DEBUG USB** port on the SAM E70 Xplained Ultra board.

1. Open the project **Properties** by Right Click on project name (**tcpip_client_getting_started**).

    ![Microchip Technology](images/Create-your-first-tcpip-application/72_project_tcpip_pjct_properties.png)

1. Select the **SAM E70 Xplained Ultra (EDBG)** and press **OK**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/75_project_tcpip_program_1.png)  

1. Program the application by clicking on the **Make and Program Device Main Project**.

    ![Microchip Technology](images/Create-your-first-tcpip-application/75_project_tcpip_program.png)

1. Make sure that the programming is successful.

## **Test the Application**

The testing of the application is done using different console commands.
Refer to the following section in the TCP/IP help document for the general board settings, hardware set-up and execution of TCP/IP applications.

* [SAM E70 Xplained Ultra ](https://microchip-mplab-harmony.github.io/net/00975.html)

* [Demonstration Hardware Setup ](https://microchip-mplab-harmony.github.io/net/00288.html)

* [Running the Demonstration ](https://microchip-mplab-harmony.github.io/net/00195.html)

There will be a virtual COM port enumerated when a micro-USB cable from the computer is conencted to the **DEBUG USB** port on SAM E70 Xplained Ultra board.

1. Open a terminal application (eg: TeraTerm) and configure the baudrate for **115200**.

1. Press the **Reset** button on the SAM E70 Xplained Ultra board.

1. The following messages will be visible on the terminal window.

    ![Microchip Technology](images/Create-your-first-tcpip-application/76_project_tcpip_teraterm.png)

1. Type **openurl** in the terminal window.

    ![Microchip Technology](images/Create-your-first-tcpip-application/77_project_tcpip_teraterm_1.png)

1. Press **Enter** to see the webpage in terminal window.

    ![Microchip Technology](images/Create-your-first-tcpip-application/78_project_tcpip_teraterm_openurl.png)

1.  Type **netinfo** in the terminal window and press **Enter** to see the network status

    ![Microchip Technology](images/Create-your-first-tcpip-application/79_project_tcpip_teraterm_netinfo.png)

1.  Type **macinfo** in the terminal window and press **Enter** to see the MAC status

    ![Microchip Technology](images/Create-your-first-tcpip-application/80_project_tcpip_teraterm_macinfo.png)


You have successfully created and tested your first TCP/IP Application. 

## **References**
 1. [MPLAB® Harmony Configurator (MHC) User’s Guide](https://www.microchip.com/mplab/mplab-harmony) 
 1. [Create your first peripheral library project](https://github.com/Microchip-MPLAB-Harmony/csp/wiki/Create-your-first-peripheral-library-project)
 1. [MPLAB® X IDE User’s Guide](https://www.microchip.com/mplab/mplab-x-ide) see Documentation section at bottom of the page.
      * [User’s Guide direct download](http://ww1.microchip.com/downloads/en/DeviceDoc/50002027D.pdf) 
 1. [MPLAB Harmony 3 Wiki](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki)
 1. [MHC User’s Guide Wiki](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
 1. [TCP/IP Stack Library Help](https://microchip-mplab-harmony.github.io/net/frames.html)
