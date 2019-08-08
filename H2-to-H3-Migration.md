MPLAB Harmony 2 to Harmony 3 TCP/IP Application Migration Guide
============================================================


Introduction
============

This document provides the step by step procedure to migrate a TCPIP
application from H2 to an H3 environment. This will configure the MPLAB
Harmony 3 TCPIP/IP Stack, System components and other middleware
components. In this migration we will learn how to implement and test a
network application which will utilise a Web net server in a real world
application.

Hardware Requirements
=====================

The following hardware is required:

-   **PIC32MZ Embedded Graphics (DA) Starter Kit:**

    -   **With Stacked DRAM** (Microchip Part Number: DM320010)

        -   <https://www.microchip.com/DevelopmentTools/ProductDetails/dm320010>

    -   **Alternatively with External DRAM** (Microchip Part Number:
        DM320008)

        -   <https://www.microchip.com/DevelopmentTools/ProductDetails/dm320008>

        -   Refer PIC32MZ DA Starter Kit [User
            Guide](mk:@MSITStore:D:\microchip\h3\net\doc\help_harmony_tcpip.chm::/01186.html)

        -   Refer the user guide for the programming/debugging options supported by PIC32MZ DA Starter Kit

<!-- -->

-   **Connect the micro USB cable from the computer to the USB
    connector(J4) on the PIC32MZ DA Starter Kit**

-   **Connect the micro USB cable from the computer to the USB-UART
    connector(J5) on the PIC32MZ DA Starter Kit**

-   **Establish a connection between the router/switch with the PIC32MZ
    DA Starter Kit through the RJ45 connector on the PHY daughter
    board**

<!-- -->

-   **Cat 5 Ethernet Patch Cable (supplied with DM320010 or DM320008)**

-   **MPLAB ICD4 In-Circuit Debugger (Microchip Part Number: DV164045)**

    -   [**http://www.microchip.com/Developmenttools/ProductDetails/DV164045**](http://www.microchip.com/Developmenttools/ProductDetails/DV164045)

-   **6 Core Modular Cable with RJ11 Connectors (supplied with
    DV164045)**

-   **9V, 500mA Power Supply with 2.5mm Outer Diameter Plug**

Software Requirements
=====================

The following software is required:

-   **Microchip MPLABX IDE v5.15**

    -   **<http://www.microchip.com/mplab>**

-   **Microchip MPLAB XC32 Compiler v2.15**

    -   [**http://www.microchip.com/mplab/compilers**](http://www.microchip.com/mplab/compilers)

-   **In order to regenerate source code for any of the applications,
    you will also need the following to be installed:**

    -   MPLAB Harmony Configurator (MHC) v.3.2.0

    -   Harmony mplabx\_plugin repository, 3.2.0

    -   Harmony bsp repository, 3.2.1

    -   Harmony csp repository, 3.2.1

    -   Harmony core repository, 3.2.1

    -   Harmony dev\_packs repository, 3.2.1

    -   Harmony crypto repository, 3.2.1

    -   CMSIS-FreeRTOS repository, 10.0.1 if building a FreeRTOS project
        (from [www.github.com/arm-software/cmsis-freertos](http://www.github.com/arm-software/cmsis-freertos))

Migration Procedure
===================

Starting MPLABX IDE
-------------------

Start MPLAB X IDE by double clicking on the MPLAB X IDE v5.15 icon found
on the Windows desktop.

  ![](images/migration/image003.png)

    
  ![](images/migration/image004.png)

Installing MPLAB® Harmony Configurator

Installing the MPLAB® Harmony Configurator from the Microchip Plugins
Update Centre:

The MHC is not automatically installed with MPLAB® X IDE. You will need
to take additional steps to download and install it through Microchip
Plugins Update Centre:

1.  Open the MPLAB X IDE.

2.  In the top-level menu, select to *Tools \> Plugins*.

3.  In the Plugins window, select the **Available Plugins** tab.

4.  Select **MPLAB® Harmony Configurator 3** from the list of available
    plugins and click the **Install** button. The Plugin Installer
    opens.

5.  Click **Next** and review the License Agreement.

6.  Click **Install** when you are ready for the Plugin Installer to
    begin downloading the MHC plugin. When the MHC plugin download is
    complete, MPLAB® X IDE will ask to be restarted.

7.  Select **Restart Now** and click **Finish.** Upon restart, the
    plugin is installed. You can now open the MHC on a new, or existing
    MPLAB® X IDE project.

    ![](images/migration/image005.png)

Project Setup
-------------

1.  Open the New Project Wizard by choosing *File\>New Project...* from
    the main menu.

  ![](images/migration/image006.png)

To create a new MPLAB Harmony project. Select **Choose Project** and set
the following options:

a.  Under **Categories** select **Microchip Embedded**.

b.  Under **Projects** select **32-bit MPLAB Harmony Project**.

c.  Click on **NEXT** to continue.

  ![](images/migration/image007.png)

**NOTE**: The MPLAB Harmony 3 project will not be displayed if the MPLAB
Harmony 3 configurator plug-in is not installed. It needs be installed
before continuing with the next steps.

Before configuration, set the following options:

a.  **Framework path Selection**: Enter the path to the folder in which
    you downloaded the MPLAB Harmony 3 packages in the Framework Path
    edit box.

  ![](images/migration/image008.png)


b.  In the Project Setting dialog window, fill in or select the
    information needed as follows:

-   **Location**: First, create a
    **web\_net\_server\_nvm\_mpfs\_getting\_started** folder in the
    location of your choice (for example, create the application project
    inside the \'h3\\net\\apps\' folder). Then enter the path in this
    field.

-   **Folder**: Project Folder name. For example, **pic32mz\_da\_sk**.

-   **Name**: Project Name. For
    example, **web\_net\_server\_nvm\_mpfs\_getting\_started**.

-   **Path**: Selecting the above fields auto populates the **Path**.

-   Click **NEXT**.

    ![](images/migration/image009.png)

c.  In the Configuration Settings dialog window, fill in or select the
    information needed as follows:

    -   **Name**: Configuration Name. For example, **pic32mz\_da\_sk**.

    -   **Target Device**: Use the following table to choose the target
        device part number based on the demonstration board that you are
        using. For this example:

  |Target Board                        |                                    Traget Device|
  |------------------------------------|----------------------------------- -------------|
  |SAME70 Xplained Ultra               |                                    ATSAME70Q21B |
  |SAMV71 Xplained Ultra               |                                    ATSAMV71Q21B |
  |SAM D21 Xplained Pro                |                                    ATSAMD21J18A |
  |SAM E54 Xplained Pro                |                                    ATSAME54P20A |
  |PIC32MZ Embedded Connectivity with FPU (EF) Starter Kit   |              PIC32MZ2048EFH144 |
  |PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit (Crypto) |  PIC32MZ2064DAS169 |

-   After selecting the target device, Click *Finish* to launch the MHC.

![](images/migration/image010.png)

**Note:** The New Project Wizard will first open a Configuration
Database Setup dialog window to allow the review of the packages that
will be used by the current project. Click **Launch **to continue to
the MHC Configurator tool.

1.  The first time a Harmony 3 project is created, the **Window Manager
    Selection Dialog** appears. The user can select **Standalone** or
    **Native** depending upon the preference. **Standalone** opens the
    MHC in a separate window. **Native** opens MHC as a window within
    MPLAB® X IDE.

    ![](images/migration/image011.png)

2.  Click **Launch** in Configuration Database Setup dialog, to open
    MPLAB® Harmony Configurator plugin.

    ![](images/migration/image012.png)

3.  If the above dialog window doesn\'t appear then the MHC can be
    launched by selecting the MPLAB® Harmony 3 Configurator
    under *Tools \> Embedded*.

    ![](images/migration/image013.png)

    4.  The MHC can be launched from *Tools \> Embedded \> MPLAB®
        Harmony 3 Configurator*. The default standalone Harmony
        configurator will be as shown as follows:

> Different parts of configurator are,

-   Available Components

-   Active Components

-   Project Graph

-   Configuration Options

-   Console Window

  ![](images/migration/image014.png)

> At this point, the Microchip Harmony Configuration (MHC) Tool will
> automatically open. Depending upon the application needs, the
> necessary components can be added from the **Available Components**.

MHC: BSP Selection
------------------

Normally the first step in the MHC setup process is to select a Board
Support Package for the targeted hardware platform. For example, on the
PIC32MZDA Starter Kit, the BSP will configure the I/O pins for the Push
Buttons (Digital Inputs with Pull-ups) and LEDS (Digital Outputs with
the initial state of Logic Low).

Go to *Available Components \> Board Support Packages (BSPs)* and double
click on the Board support package for the target board. The following
example shows the **Default Board BSP** for PIC32MZDA. 

![](images/migration/image015.png)

> After Adding BSP, the project graph will appear as follows:

![](images/migration/image016.png)

MHC: ADD TCP/IP Components 
---------------------------

The TCPIP Components can be added from the **Available Components.** Go
to *Available Components \> Libraries \> TCPIP.*

The TCP/IP components are categorized into five different groups and a
configurator is available for each group.

The configurations are:

-   TCP/IP application layer Configurator

-   TCP/IP Transport layer Configurator

-   TCP/IP Network layer Configurator

-   TCP/IP Driver layer Configurator

-   TCP/IP Basic Configurator

![](images/migration/image017.png)

**Note:** It is recommended to add the TCP/IP components using these
configurators.

When the components are added using configurators, the dependent modules
will be automatically activated.

Application Layer Configurator
------------------------------

1.  This step will add the **TCP/IP Application Layer
    Configurator** inside the **APPLICATION LAYER** group.

    a.  This step also creates a hierarchy of groups as *Root \> TCP/IP
        STACK \> APPLICATION LAYER*.

2.  Verify the hierarchy by going back to **TCP/IP STACK** group by
    clicking **up** (marked in blue circle).

    ![](images/migration/image018.png)

3.  Double click on the **APPLICATION LAYER** to go inside the group for
    adding the TCP/IP Application Layer protocols.

4.  Select the **TCP/IP Application Layer Configurator**. See the
    configurations options on righthand side.

> ![](images/migration/image019.png)

5.  The different application protocols supported in the Harmony TCP/IP
    stack are listed.

6.  Start selecting the required TCP/IP application layer protocols from
    the **Configuration Options** on the righthand side.

7.  For the Getting Started demonstration, select the **DHCP CLIENT**.
    This step will auto-activate all the dependent components.

8.  Click **Yes** to add the **Harmony Core** component. 

![](images/migration/image020.png)

9.  Click **No.** This demonstration does not need  **FreeRTOS** support. 

![](images/migration/image021.png)

10. *Click **Yes** to add the **TIME (sys\_time)** component.*

    ![](images/migration/image022.png)

11. *Click **Yes** to add the **CONSOLE (sys\_console)** component.*

    ![](images/migration/image023.png)

12. *Click **Yes** to connect the **CONSOLE (sys\_console)** component
    to TCP/IP CORE.*

    ![](images/migration/image024.png)

13. ***Click Yes to add the IPv4 component in TCP/IP Network Layer.***

    ![](images/migration/image025.png)

14. ***Click Yes to add the ARP component in TCP/IP Network Layer***.

    ![](images/migration/image026.png)

15. ***Click Yes to add the UDP component in TCP/IP Transport Layer.***

![](images/migration/image027.png)

**After the auto-activation of dependent components, the DHCP
CLIENT component is added to the Project Graph.**

![](images/migration/image028.png)

16. Add the **DNS CLIENT** to the **APPLICATION LAYER.** 

> ![](images/migration/image029.png)

17. Add the **HTTPNET Server** to the **APPLICATION LAYER** and Select
    ***Yes** to add the **FILE\_SYSTEM (sys\_fs)** to activate the
    component.*

![](images/migration/image030.png)

18. **Confirm the Auto- Connect to the TCP/IP SYS\_FS wrapper
    dependency.**

![](images/migration/image031.png)

19. **Select Yes to auto confirm the Net-PRES Component.**

![](images/migration/image032.png)

20. **Select Yes to auto activate the TCP Transport layer component
    activation.**

> ![](images/migration/image033.png)

21. **Now the HTTP\_NET server is activated.**

![](images/migration/image034.png)

22. **Selecting the ANNOUNCE, NBNS, SMTP CLIENT and SNTP modules from
    the TCP/IP Application configuration option.**

![](images/migration/image035.png)

Transport Layer Configurator
----------------------------

1.  Click on **up** (shown red square) to go up one level.

> ![](images/migration/image036.png)

2.  Now the TCP/IP components are available after moving one layer up
    from the TCP/IP Application layer.

> ![](images/migration/image037.png)

3.  **Double Click on the TRANSPORT LAYER, and select the TCP/IP
    Transport Layer Configurator. **

> ![](images/migration/image038.png)

**NOTE: UDP and TCP components** have been auto-activated while adding
the Application Layer components.

4.  There are no configuration changes required for both the UDP and TCP
    module for this Web net server application. The default values are
    enough for the present application.

Network Layer Configurator
--------------------------

1.  **Go back to the TCP/IP STACK layer using the arrow of the project
    graph. Double Click on the NETWORK LAYER. Select the TCP/IP Network
    Layer Configurator.**

![](images/migration/image039.png)

2.  **Add the ICMPv4 component to the demonstration, and default ICMP
    Server is configured.**

![](images/migration/image040.png)

![](images/migration/image041.png)

![](images/migration/image042.png)

3.  **For IPv6 component selection, follow these steps.**

    a.  **Select IPv6 from the Configuration option.** **Click YES to
        activate the IPv6 component**.

![](images/migration/image043.png)

b.  **ICMPv6 is automatically activated along with IPv6 selection.**

![](images/migration/image044.png)

c.  **NDP is also activated along with IPv6. Click YES to add this
    component to the project.**

![](images/migration/image045.png)

d.  **After IPV6, ICMPv6, and NDP component activation.**

![](images/migration/image046.png)

Driver Layer Configurator
-------------------------

1.  **Go back to the TCP/IP STACK layer using the UP arrow. Double Click
    on the DRIVER LAYER. Select the TCP/IP Driver Layer Configurator.**

> ![](images/migration/image047.png)

2.  **Add the Ethernet MAC driver. The internal MAC is called the
    ETHMAC for the PIC32M devices (For SAME70, the internal MAC is
    called GMAC ). Click YES for ETHMAC component selection.**

> ![](images/migration/image048.png)

3.  **Click YES for automatic connection to the Netconfig
    configuration.**

> ![](images/migration/image049.png)

4.  Add the Ethernet PHY driver. For the **PIC32MZDA** starter kit board
    with the LAN8740 PHY daughter board, select the PHY
    device **LAN8740**. (See the development board user-guide to
    identify the Ethernet PHY device supported by the hardware). Click
    **YES** to Activate the LAN8740 component.

![](images/migration/image050.png)

5.  The **PHY** driver addition will trigger the automatic activation of
    the **MIIM\_Driver**. Click **YES** to activate MIIM driver.

![](images/migration/image051.png)

6.  **Driver module configuration details.**

![](images/migration/image052.png)

Basic Configuration
-------------------

1.  **Go back to the TCP/IP STACK layer using the UP arrow.**

> ![](images/migration/image053.png)

2.  **Double Click on the Basic Configuration. Select the TCP/IP Basic
    Configurator. Basic STACK Configuration and Network
    Configuration were already automatically activated, during previous
    steps.**

> ![](images/migration/image054.png)

3.  **Add the TCPIP CMD to the Basic Configuration. Click YES to
    activate COMMAND(sys\_command).**

> ![](images/migration/image055.png)
>
> **NOTE: SYS\_COMMAND is not connected. This needs to be activated from
> the Root.**

![](images/migration/image056.png)

4.  **Enable the system debug, which will activate DEBUG(sys\_debug).
    Click YES to include sys\_debug**

![](images/migration/image057.png)

Add/Configure other components
------------------------------

**The web\_net\_server\_nvm\_mpfs\_getting\_started demonstration
implementation needs a few Harmony components. In this section, the
required components will be added and configured.**

1.  **Go back to the first window of the Project Graph by
    selecting Root from the drop-down menu. **

![](images/migration/image058.png)

2.  **The Root layer will be shown as follows. The diamond-shaped
    buttons are unsatisfied mandatory dependencies.**

> ![](images/migration/image059.png)

3.  **Add the CORE TIMER to satisfy the TMR dependency. To find the
    satisfier, right click on the red button near the TMR. **

![](images/migration/image060.png)

4.  **Add USART2 to satisfy the UART dependency. To find the satisfier,
    right click on the red button near UART. The default baud rate
    is 115200. PIN configuration is required, and this is part of the
    PIN configuration.**

![](images/migration/image061.png)

5.  **Connect the Debug, SYS\_CONSOLE to SYS\_CONSOLE.**

> ![](images/migration/image062.png)

6.  **After joining the dependency connection, the result will appear as
    follows:**

![](images/migration/image063.png)

7.  **Select SYS COMMAND from the available options.**

![](images/migration/image064.png)

8.  **Double click on the *System Services \> Command*, and the Command
    will be part of the project.**

    **COMMAND part of the project graph window.**

    ![](images/migration/image065.png)

9.  **Join the connection *COMMAND \> SYS\_CONSOLE* to *CONSOLE \>
    SYS\_CONSOLE*.**

> ![](images/migration/image066.png)

File System Configuration 
--------------------------

1.  **Select the Driver media from the project graph. Per the
    demonstration, the NVM memory is used. For the NVM use select the
    drv\_memory.**

![](images/migration/image067.png)

![](images/migration/image068.png)

2.  **From *MEMORY \> Memory* *\> NVM* connection.**

![](images/migration/image069.png)

3.  **The default configuration for MEMORY DRV\_MEDIA is
    SYS\_FS\_MEDIA\_TYPE\_SPIFLASH. This needs to be changed to
    SYS\_FS\_MEDIA\_TYPE\_NVM.**

![](images/migration/image070.png)

![](images/migration/image071.png)

4.  **FILE SYSTEM configuration changes:**

![](images/migration/image072.png)

5.  **Change the default configuration from FAT file system to the
    Microchip File SYSTEM. Enable the check box for Microchip File
    SYSTEM and disable checkbox for FAT file system.**

6.  **Change Maximum simultaneous File Access from default value of 1
    to 25.**

![](images/migration/image073.png)

**Note : While changing the value, the user needs to press Enter, then
the value will be considered.**

Library Crypto Configuration 
-----------------------------

1.  **HTTP net needs MD5, SHA authentication. To use this, activate the
    LIB configuration.**

> ![](images/migration/image074.png)

2.  **Select the diamond LIB\_CRYPTO from the Presentation layer.**

> ![](images/migration/image075.png)

3.  **LIB\_CRYPTO is added to the project graph.**

> ![](images/migration/image076.png)

4.  **Configure the LIB\_CRYPTO from the configuration options.**

![](images/migration/image077.png)

5.  **Disable the default hardware acceleration and enable HASH-MD5,
    HASH-SHA-1, HASH-SHA-256, HASH-SHA-512, and HASH-HMAC.**

![](images/migration/image078.png)

**MHC: SYSTEM PORT CONFIGURATION**

**Enable the system port, by selecting the check box.**

![](images/migration/image079.png)

MHC: I/O Pin Configuration
--------------------------

Ethernet PIN Configuration
--------------------------

> **The PIC32MZ DA Starter Kit has a PHY Daughter Board with a Microchip
> LAN8740 Ethernet Physical Layer Transceiver. The J9 connectors on the
> Starter Kit are used for interfacing the PHY Daughter Board. TheJ9
> connector is hardwired to specific I/O pins on the PIC32 that have
> Ethernet functions.**
>
> **The PIC32 has two sets of Ethernet I/O pins that can be used for
> interfacing to a PHY, which are designated as the Default and
> Alternative Ethernet Interfaces. The PIC32 supports two types of MAC
> to PHY interfaces: Media Independent Interface (MII), which requires
> 18 I/O lines, and the Reduced Media Independent Interface (RMII),
> which only requires 10 I/O lines. The PIC32MZ DA Starter Kit uses the
> Default Ethernet Interface in RMII mode.**

  ![](images/migration/image080.png)
  ----------------------------------------------------------------------------------- --
  **MII I/Os**                                                                        

![](images/migration/image081.png)

**RMII I/O**

**Depending on the PIC32 Device used in the application, the Ethernet
I/O lines may be shared with an Analog Input, therefore it is necessary
to configure these pins to Digital mode using the MHC Pin Manager. In
the case of the PIC32MZ DA Starter Kit, none of the Ethernet I/O Lines
are shared with Analog inputs.**

**The I/O pins on the device can have alternate functions other than the
general purpose I/O function. The functionality of the I/O pins required
for this demonstration are configured as follows:**

1.  **Open *MHC \> Tools \> Pin Configuration*. MPU configuration is not
    available for PIC32M devices. For this PIC32DA device demonstration
    there is no MPU configuration.**

> ![](images/migration/image082.png)
> ![](images/migration/image083.png)
>
> **The default state of the Pin Configuration window is shown as
> follows:**

![](images/migration/image084.png)

2.  **The Table view for the Ethernet Controller (ETH\_ID\_0) from the
    Pin Table is shown as follows:**

> ![](images/migration/image085.png)
>
> ![](images/migration/image086.png)
> be configured as per MII or RMII requirements.**
>
> **After Ethernet PIN selection:**
>
> ![](images/migration/image087.png)
> **Ethernet PINS are now Assigned. The assigned PIN will reflect the
> pin Settings of the MHC.**

![](images/migration/image088.png)

USART PIN Configuration
-----------------------

3.  **PIN RG9(U2TX) and RB0(U2RX) need to be configured for USART
    configuration.**

![](images/migration/image089.png)

4.  **Verify the pin configuration for the BSP (Board Support Packages).
    The BSP components come with pre-configured pin details specific to
    that board. For example, the BSP for the PIC32DA starter kit has
    configurations for the SWITCH1, SWITCH2, SWITCH3, LED1, LED2 and
    LED3. GPIO PIN Configurations for the SWITCHES and LEDs are shown in
    the following figure:**

![](images/migration/image090.png)

![](images/migration/image091.png)

Heap Configuration

The TCP/IP Stack and Command System Service require a heap allocation in
PIC32 SRAM in order to operate. The heap size requirement for TCP/IP
Stack is 39250 bytes (default), and for the command service is 136
bytes. The TCP/IP Stack uses the heap extensively. For example, the TX
and RX buffers allocated to a TCP socket are located in the heap memory
space. The TCP/IP heap is setup via the TCP/IP Stack *BASIC
CONFIGURATION \>TCPIP CORE* of the project graph and Heap Configuration
part of the MHC.

![](images/migration/image092.png)

The ***Use Heap Config*** option specifies where the heap will be
located, there are three options:

1.  **TCPIP\_STACK\_HEAP TYPE\_INTERNAL\_HEAP** has one single heap
    space located within the PIC SRAM space. The entire heap requested
    by the TCPIP Stack is allocated when the stack is initialised.

2.  **TCPIP\_STACK\_HEAP TYPE\_EXTERNAL\_HEAP** has one single heap
    space that is located on an external memory device such as DDR2 RAM.

3.  **TCPIP\_STACK\_HEAP TYPE\_INTERNAL\_HEAP\_POOL** has multiple heaps
    (1-8 can be specified), within the PIC SRAM space. The TCP/IP Stack
    controls when and how many pools that are allocated based upon the
    TCP/IP Stack Usage requirements.

The heap size for the TCP/IP Stack is configured using the **TCP\\IP
Stack Dynamic RAM Size** option.

For the TCP/IP Stack and Command Service to use the internal heap, the
compiler must be configured to set aside enough space for all heap
allocation requests.

4.  Change the Project Graph **VIEW** to **ROOT**.

<!-- -->

5.  Select *SYSTEM \> Project Configuration \> Tool Chain selections \>
    XC32 Global Options \> Linker \> general \> heap size* (Bytes)

6.  The Default value is 0 bytes. Set the Heap Size (bytes) to 40960.

![](images/migration/image093.png)

![](images/migration/image094.png)

MHC: Application Configuration 
-------------------------------

This application configuration will be used for the HTTP net
Application.

7.  From ROOT, select *CORE \> General Harmony Application Files.*

    ![](images/migration/image095.png)

MHC: Project Generation
-----------------------

Once Harmony components are added using the MHC Project Graph, it is
time to generate the source files based on the configurations.

Generate the code by clicking the **Generate Code button** (marked in
red). 

![](images/migration/image096.png)

8.  In the **Generate Project** window, you will be requested to select
    a code merging strategy. Select **Save As.**

    ![](images/migration/image097.png)

    This figure represents the modification of the MHC configuration.

    ![](images/migration/image098.png)

<!-- -->

2.  Click the **Save** button to save the generated
    configuration.![](images/migration/image099.png)

3.  Select the Merge Strategy as **USER ALL.** Refer to the MHC
    documentation for different merge strategy options. Click the
    **Generate button** to start the code Generation.

    ![](images/migration/image100.png)

The MHC will now populate the project with the required source and
header files.

![](images/migration/image101.png)

4.  After the MHC has finished generating the project, go to the
    **Projects** window, expand the **Source Files** and **Header
    Files** project folder. The folder structure should appear as it
    does in the following figure:

    ![](images/migration/image102.png)

    **MPLAB: Build webpage during project build and Generate
    mpfs\_net\_img.c file**

    This feature updates and replaces the existing mpfs2.jar.

-   The new MPFS utility version 3.3.3 and onwards is capable of parsing
    SSI directives

-   The utility is intended to be used with the HTTP\_NET server

-   It generates the http\_net\_print.h and http\_net\_print.c files

-   HTTP\_Net Application initialization and HTTP registration are now
    part of http\_net\_print.c file

-   The tool has been updated to disable the default compression of html
    files

-   When the application Custom Template is enabled, the Web pages are
    added to the project

-   The Source directory path is the source of the web page files

-   The Destination directory path is the location where the web page
    files will be copied

-   The Destination location is not currently configurable

-   The maximum number of supported web page files is currently 100

-   The NVM MPFS demonstrations use a customized pre-build step to
    generate the mpfs\_net\_img.c file: \
    java -jar ../../../../utilities/mpfs\_generator/mpfs.jar /c /z
    \"snmp.bib\" \"../src/web\_pages\" \"../src\" \"mpfs\_net\_img.c\" 

-   If there is no JRE installed on the building machine, the project
    will not build. The pre-build step needs to be disabled manually

    To build a webpage and generate the **mpfs\_net\_img.c** file, add
    *project properties \> building \> execute this line before
    build***.**

    ![](images/migration/image103.png)

### Source File Setup(Copy H2 Web\_net\_server\_nvm\_mpfs Application files to H3 Application)

This section will try to explain the differences between H2 and H3 app.c
and app.h files. The merges required for the **BSP SWITCHES and LEDs**.

1.  With respect to H2, system\_config.h changed to configuration.h, and
    system\_definitions.h changed to definitions.h.

<!-- -->

9.  In H3, there is no enum related to **BSP\_LED\_X** and no API
    similar to **BSP\_SWITCH\_XStateGet()**. (X represents the LED or
    Switch number). Use the following figure to update the app.h file.

    ![](images/migration/image104.png)

10. There are few APP\_STATES enumeration numbers are eliminated from
    the H2 app.h file. APP\_USERIO\_LED\_DEASSERTED, and
    APP\_USERIO\_LED\_ASSERTED are removed.

11. A new enumeration is added in H3 which defines the LED states.

> //
> \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
>
> /\* LED State
>
> Summary:
>
> Enumerates the supported LED states.
>
> Description:
>
> This enumeration defines the supported LED states.
>
> Remarks:
>
> None.
>
> \*/
>
> typedef enum
>
> {
>
> /\* LED State is on \*/
>
> APP\_LED\_STATE\_OFF = 0,
>
> /\* LED State is off \*/
>
> APP\_LED\_STATE\_ON = 1,
>
> } APP\_LED\_STATE;

12. APP\_DATA has a new variable for H3 that is not in H2.

> typedef struct
>
> {
>
> /\* SYS\_FS file handle \*/
>
> SYS\_FS\_HANDLE fileHandle;
>
> /\* The application\'s current state \*/
>
> APP\_STATES state;
>
> TCP\_SOCKET socket;
>
> } APP\_DATA;

13. There will be no **WIFI** and **OSAL** related enumerations or
    variables in the H3 app.h. The following code display those
    variables which were removed:

> \#define WIFI\_TCPIP\_WEB\_SERVER\_DEMO
>
> \#define WIFI\_TCPIP\_WEB\_SERVER\_DEMO\_VERSION \"1.0\"
>
> /\* It is intentionally declared this way to sync with
> WDRV\_DEVICE\_TYPE. \*/
>
> typedef enum {
>
> MRF24WN\_MODULE = 3,
>
> WINC1500\_MODULE = 4
>
> } WF\_MODULE\_TYPE;
>
> // Section: Application OSAL Function Declarations
>
> \#if (OSAL\_USE\_RTOS == 1 \|\| OSAL\_USE\_RTOS == 9)
>
> void \*APP\_OSAL\_Calloc(size\_t count, size\_t size);
>
> \#endif

14. **App.c** file changes from **H3 to H2**:

    **BSP\_LED\_STATE** changed to **APP\_LED\_STATE,** and
    **BSP\_LED\_STATE\_OFF** changed to **APP\_LED\_STATE\_OFF**. These
    changes are part of the **app.h** file **LED enumeration** changes.

15. **App.c** file change:

    WIFI related changes are not part of the H3 app.c file.

> \#if defined(TCPIP\_IF\_MRF24WN) \|\| defined(TCPIP\_IF\_WINC1500)
>
> static const bool s\_app\_wifi = true;
>
> \#else
>
> static const bool s\_app\_wifi = false;
>
> \#endif
>
> \#if defined(TCPIP\_IF\_MRF24WN) \|\| defined(TCPIP\_IF\_WINC1500)
>
> extern void APP\_WIFI\_Initialize(void);
>
> extern void APP\_WIFI\_Tasks(void);
>
> \#else
>
> \#define APP\_WIFI\_Initialize() do { } while (0)
>
> \#define APP\_WIFI\_Tasks() do { } while (0)
>
> \#endif
>
> Removed from the APP\_Initialize()
>
> if(s\_app\_wifi)
>
> APP\_WIFI\_Initialize();

16. appData state initialization:

    /\* Place the App state machine in its initial state. \*/

    appData.state = APP\_TCPIP\_WAIT\_INIT;

17. The above app.c and app.h files are already implemented
    at **Harmony\_Repo\_Path/h3/net/apps/**
    **web\_net\_server\_nvm\_mpfs**. Use those source files for
    the **web\_net\_server\_nvm\_mpfs\_getting\_started** demonstration.

18. Copy the application files
    from **Harmony\_Repo\_Path/h3/net/apps/web\_net\_server\_nvm\_mpfs**

Project Build
-------------

1.  Open the project Properties by Right Clicking on the project name: 

    ![](images/migration/image105.png)

<!-- -->

19. Ensure that the **XC32 Compiler Toolchain** is selected.
    Press **OK**. 

    ![](images/migration/image106.png)

20. To build the project click on the **Clean and Build Main Project**
    icon in the MPLABX Run toolbar.

  -----------------------------------------------------------------------
  ![](images/migration/image107.png)
  -----------------------------------------------------------------------

21. Confirm the Build was successful by checking the **Output** Window.

![](images/migration/image108.png)

Programming
-----------

The application is now ready for programming onto the PIC32MZDA Starter
Kit. For this lab the MPLAB ICD4 tool will be used for programming and
debugging. The ICD4 cannot interface directly to the starter kit without
a suitable adaptor board, so the starter kit will be attached to the
Multimedia Expansion Board II (MEBII). This provides an ICSP RJ11 socket
that interfaces to the programming lines on the PIC32MZ DA device.
Follow this procedure to setup the programmer:

1.  Attach the PIC32MZ DA Starter Kit to the PIC32 Starter Kit (168-pin)
    Interface on the MEBII.

<!-- -->

22. Attach the one end of the modular cable with RJ11 connector to the
    RJ45 socket on the ICD4 and the other end to the ICSP RJ11 Connector
    (J10) on the MEBII.

23. Attach the ICD4 to the PC using a USB Male-A to Male **Mini-B**
    cable.

24. Attach the 9V plug pack to J3 on the MEBII.

  -----------------------------------------------------------------------------------
  ![](images/migration/image109.png)
  -----------------------------------------------------------------------------------

25. To program the application, click on the **Make and Run** icon in
    the MPLABX Run Toolbar.

  ------------------------------------------------------------------------------------
  ![](images/migration/image110.png)
  ------------------------------------------------------------------------------------

26. The **ICD4** tab in the **Output** window will indicate if the
    programming was successful.

  --
  --

27. After programming, confirm that the LED3 on the PIC32MZ DA Starter
    Kit is flashing.

  ------------------------------------------------------------------------------------
  ![](images/migration/image112.png)
  ------------------------------------------------------------------------------------

Test the Application
--------------------

The testing of the application is done using different console commands.
Refer to the following section in the TCP/IP help document for the
general board settings, hardware set-up and execution of TCP/IP
applications.

1.  Connect micro USB cable from the computer to the USB connector(J4)
    on the PIC32MZ DA Starter Kit.

2.  Connect micro USB cable from the computer to the USB-UART
    connector(J5) on the PIC32MZ DA Starter Kit.

3.  Establish a connection between the router/switch with the PIC32MZ DA
    Starter Kit through the RJ45 connector on the PHY daughter board.

4.  Open a terminal application (eg: TeraTerm) and configure the baud
    rate for **115200**.

5.  After successful programming, the following messages will be visible
    on the terminal window with DHCP address.

> ![](images/migration/image113.png)

6.  Type **netinfo** in the terminal window and press **Enter** to see
    the network status.

> ![](images/migration/image114.png)

7.  An HTTP server is hosted by the demonstration application. Open a
    web browser and direct it to the board running the HTTP server by
    typing the URL in the address bar (for example,
    https://mchpboard\_c), and then pressing **Enter**. Refer to
    *[TCP/IP
    Demonstrations](mk:@MSITStore:D:\microchip\h3\net\doc\help_harmony_tcpip.chm::/01317.html) \>
    [Demonstrations](mk:@MSITStore:D:\microchip\h3\net\doc\help_harmony_tcpip.chm::/00209.html) \>
    [web\_net\_server\_nvm\_mpfs](mk:@MSITStore:D:\microchip\h3\net\doc\help_harmony_tcpip.chm::/00257.html) \>
    [Running the
    Demonstration](mk:@MSITStore:D:\microchip\h3\net\doc\help_harmony_tcpip.chm::/00260.html)*

![](images/migration/image115.png)
