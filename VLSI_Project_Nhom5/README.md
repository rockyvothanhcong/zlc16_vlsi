# 1. Introduction

This tutorial presents a complete manual design flow of a 4-bit ripple-carry adder ASIC using the open-source SKY130 PDK and open-source EDA tools. The design process starts from drawing the schematic using standard cells and continues through simulation, static timing analysis, layout design, DRC, LVS, and post-layout simulation.

The objective is not only to create a working adder, but also to understand the lower levels of digital ASIC design, including timing, parasitics, layout constraints, and verification. This knowledge becomes especially important for anyone interested in designing custom standard cells or transistor-level digital circuits.

Another goal of this tutorial is to introduce the open-source ASIC ecosystem, especially the SKY130 PDK and the EDA tools commonly used with it. Throughout the tutorial, we will learn how to use tools such as Xschem, Icarus Verilog, OpenSTA, Ngspice, Magic VLSI, and Netgen, while also discussing the concepts and workflow behind each stage of the design process.

If you only want to quickly explore the project without following the full tutorial, you can simply clone or download this repository. It contains all design files generated throughout the tutorial, including scripts, schematics, netlists, simulation files, layouts, verification reports, and post-layout results.

On the other hand, if you are interested in a fully automated RTL-to-GDS design flow, you may want to explore [LibreLane](https://fossi-foundation.org/librelane/), a successor to OpenLane.

I decided to write this tutorial because I was unable to find a similar practical guide when I first started learning these tools. Many existing tutorials either focus on very small circuits such as a simple inverter, or demonstrate a highly automated RTL-to-layout flow where most of the implementation details are hidden from the learner. This tutorial is written to provide a hands-on and transparent introduction to the open-source digital IC design. Hopefully it will be useful for those who want to get started with open-source EDA tools, or for anyone curious about the low-level implementation of digital circuits.

Feedback, corrections, and suggestions are always welcome.

# 2. The Design Flow and Basic Concepts

A Process Design Kit (PDK) is a collection of files and data provided by a semiconductor manufacturer that allows designers to create integrated circuits for a specific fabrication process. In this tutorial, we use the open-source SKY130 PDK, a 130 nm CMOS process originally developed by SkyWater Technology and released for public use. The PDK contains many important resources required for ASIC design, including primitive devices (MOSFETs, resistors, and capacitors), standard cell libraries (AND, OR logic gates, D Flip-Flop, etc.), as well as larger IP blocks such as SRAMs and I/O pads. It also includes technology files, SPICE models, timing libraries, layout rules, and integration files for various EDA tools.

The design flow in this tutorial begins with schematic capture using Xschem, where the circuit is built from SKY130 standard cells. The schematic is then exported as a Verilog netlist and simulated using Icarus Verilog for functional verification. Once the logic behaves correctly, static timing analysis is performed using OpenSTA to estimate timing performance and power consumption.

After the schematic-level design is verified, the circuit is implemented physically using Magic VLSI. The layout must satisfy Design Rule Check (DRC) requirements, which are manufacturing constraints defined by the SKY130 process. These rules ensure that the layout can be fabricated reliably. After passing DRC, Layout Versus Schematic (LVS) verification is performed by Netgen to confirm that the layout matches the original schematic in terms of devices and electrical connections.

Finally, parasitic extraction is performed to obtain the resistance and capacitance introduced by the physical layout. The extracted netlist is then simulated using Ngspice for post-layout simulation, providing a more realistic view of the circuit’s timing and electrical behavior after fabrication effects are taken into account.

Once the design passes all verification steps and behaves as expected, the final layout is exported into a GDSII (GDS) file, which contains the complete geometric representation of the chip layout, including all layer shapes and physical structures required by the manufacturing process. This file is then sent to the fabrication house for chip manufacturing and packaging.

The image below illustrates the complete design flow used throughout this tutorial.

![custom_digital_circuit_design_flow](images/custom_digital_circuit_design_flow.png)

# 3. PDK and EDA Tools Installation

There are several ways to obtain and manage the required EDA tools and PDKs.

One popular option is the [IIC-OSIC-TOOLS](https://github.com/iic-jku/iic-osic-tools) Docker environment. This Docker image supports Linux, Windows, and macOS, and comes with a large collection of pre-installed open-source PDKs and EDA tools. It provides a convenient and reproducible environment with minimal manual setup. However, the Docker image is large and requires substantial download bandwidth and disk space. If you have a fast internet connection and plenty of available storage, this is probably the easiest option.

Personally, I had difficulty using this Docker image. The download and extraction process ran for several hours and consumed more than 100 GB of disk space without completing successfully. This may have been caused by my local setup, but it is something worth being aware of before choosing this approach.

For this tutorial, I installed the SKY130 PDK and all required EDA tools manually inside a Debian 12.13 XFCE virtual machine running on VirtualBox. You may download and use this prepared environment directly if you want to avoid the installation process. The virtual machine image is available for download [here](https://drive.google.com/drive/folders/1dlEZsFL3i93BRAdSa2dB2HwSOH43LRbm?usp=sharing) and requires approximately 10 GB of disk space.

If you are comfortable with Linux, another good option is to compile and install the tools from source. Although this may also work on other platforms such as [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/vi-vn/windows/wsl/), a native Linux environment (such as Debian) is strongly recommended.

The remainder of this section explains how to manually install the required tools and the SKY130 PDK from source on Linux. The total disk space required is approximately 4 GB. If you decide to use the Docker image or the prepared virtual machine instead, you may skip this section.

Note for Linux users:
1. You may find that many of these EDA tools are already available in your package repository, and it may be tempting to simply install them using `apt` or another package manager. However, this approach is generally not recommended for open-source ASIC development. Most Linux repositories provide older tool versions, while open-source PDKs such as SKY130 evolve rapidly and receive frequent updates. Older versions of the EDA tools are often incompatible with newer PDK releases. Using outdated versions of either the PDK or the tools may lead to bugs, missing features, compatibility issues, or flows that no longer work correctly.
2. Many open-source EDA tools still rely heavily on the X11 window system and may not work correctly under Wayland. If you encounter graphical glitches, or other GUI-related problems while using Wayland, try switching your desktop session to X11 and check whether the issue is resolved.
3. This tutorial assumes you are using an Ubuntu or Debian-based Linux distribution. If you are using a different distribution, you may need to adjust the installation commands or package names accordingly.

## 3.1. Install prerequisite packages

The following packages are required to build and install open-source EDA tools from source. Install them using the commands below:
```
$ sudo apt update && sudo apt upgrade
$ sudo apt install \
build-essential git cmake make python3 pipx tree \
autoconf automake libtool bison flex \
libxaw7-dev libreadline-dev swig libeigen3-dev \
tcl-dev tk-dev tcl-tclreadline \
libcairo2-dev libjpeg-dev libx11-xcb-dev libgtk-3-dev \
mesa-common-dev libgl-dev libglu1-mesa-dev
```

## 3.2. Install Sky130 PDK

A convenient way to manage different SKY130 versions is to use [Ciel](https://github.com/fossi-foundation/ciel), a successor to Volare. Ciel is a version manager for open-source PDKs. Ciel can automatically download, install, enable, and switch between prebuilt SKY130 PDK versions without requiring the user to build the entire PDK manually. This helps keep the setup organized and makes it easier to reproduce projects with a specific PDK version.

Install Ciel using the following commands:
```
$ pipx install ciel
$ pipx ensurepath
```

Open `~/.bashrc` using your preferred text editor (e.g. `nano ~/.bashrc`) and add the following environment variables near the end of the file:
```
export PDK_ROOT=/usr/local/share/pdk
export PDK=sky130A
```
`PDK_ROOT` specifies the directory where the SKY130 will be installed. `/usr/local/share/pdk` is a common and convenient location shared by many tutorials and tools.

`PDK` specifies the active PDK to be used by the EDA tools. In this tutorial, we use sky130A, which is the most commonly supported PDK variant.

Source `~/.bashrc` to apply these changes:
```
$ source ~/.bashrc
```

If you choose `/usr/local/share/pdk` as your `PDK_ROOT`, root privileges are required because this directory is system-wide and not writable by normal users. Switch to a root shell while preserving the current environment variables:
```
$ sudo -E bash
```
You can verify the PDK installation path using:
```
$ ciel path
/usr/local/share/pdk
```
To list available versions of the SKY130:
```
$ ciel ls-remote --pdk sky130
Pre-built sky130 PDK versions
├── d815bb30c9afdf9e264c276a8a2b533108dea3d0 (2026.04.27)
├── 78f0ccbb45a0d560890540a1ebc5ccf4d8370c70 (2026.04.24)
├── c95f23a75038d54d60ecc7ca060f53851f8f25e5 (2026.04.18)
...
```
Choose a version from the list and note its hash string. This tutorial installs the SKY130 build released on 2026.04.27, the latest version at the time of this writing:
```
$ ciel enable --pdk sky130 d815bb30c9afdf9e264c276a8a2b533108dea3d0
```
Once the installation is complete, exit the root shell:
```
$ exit
```

Lets see how much disk space the installed PDK takes:
```
$ du -sh $PDK_ROOT/*
2.2G	/usr/local/share/pdk/ciel
4.0K	/usr/local/share/pdk/sky130A
4.0K	/usr/local/share/pdk/sky130B
```

Technology and configuration files for the supported open-source EDA tools are located in the following directory:
```
$ ls $PDK_ROOT/$PDK/libs.tech
combined  irsim  klayout  librelane  magic  netgen  ngspice  qflow  xcircuit  xschem
```

You can install multiple versions of the SKY130, or even different PDKs, and switch between them easily using Ciel. For additional usage details and features, refer to the [tool’s GitHub page](https://github.com/fossi-foundation/ciel).

## 3.3. Install Xschem

[Xschem](https://xschem.sourceforge.io/stefan/index.html) is an open-source schematic editor used for drawing and managing electronic circuits. It is commonly used in open-source ASIC flows together with the SKY130. Xschem supports hierarchical schematics and can be used for both digital and analog circuit design.

One particularly useful feature of Xschem is its ability to export the same schematic into different types of netlists. A digital circuit schematic can be exported as a Verilog netlist for functional simulation using tools such as Icarus Verilog, while the same schematic can also be exported as a SPICE netlist for transistor-level simulation using ngspice. This makes Xschem a convenient bridge between digital and analog verification flows.

In this tutorial, Xschem will be used to build the ripple-carry adder from SKY130 standard cells and generate the netlists required for later simulation and verification steps.

Clone, build and install Xschem using the following commands:
```
$ mkdir -p ~/Source && cd ~/Source
$ git clone --depth=1 https://github.com/StefanSchippers/xschem.git
$ cd xschem
$ ./configure
$ make
$ sudo make install
```

Verify that Xschem has been installed successfully by checking its version:
```
$ xschem -v
XSCHEM V3.4.8RC
Copyright (C) 1998-2024 Stefan Schippers

This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
Using run time directory XSCHEM_SHAREDIR = /usr/local/share/xschem
Sourcing /usr/local/share/xschem/xschemrc init file
Sourcing /home/me/.xschem/xschemrc init file
```

If you encounter any problems during the installation process, refer to the official [Xschem installation guide](https://xschem.sourceforge.io/stefan/xschem_man/install_xschem.html) for additional details and troubleshooting information.

## 3.4. Install Icarus Verilog (iverilog) and GTKWave

Icarus Verilog is an open-source Verilog compiler and simulator commonly used for digital logic simulation and functional verification. In this tutorial, it will be used to simulate the generated Verilog netlists and testbenches to verify that the circuit behaves correctly.

GTKWave is a waveform viewer used to inspect simulation results generated by Icarus Verilog. It allows signals to be viewed over time and is useful for debugging and understanding circuit behavior.

Unlike some other tools, these two applications are relatively stable and do not depend heavily on the latest PDK updates. The versions available in most Linux package repositories are usually recent enough and work well for this tutorial. Therefore, installing them directly from the distribution repository using this command:
```
$ sudo apt install iverilog gtkwave
```

## 3.5. Install OpenSTA

OpenSTA is an open-source Static Timing Analysis (STA) tool used to evaluate the timing performance of digital circuits. Instead of simulating signal transitions over time like a logic simulator or SPICE simulator, OpenSTA analyzes timing paths mathematically using timing models provided by the standard cell library. This allows timing analysis to be performed much faster, even for large digital designs.

OpenSTA reads the circuit netlist together with Liberty timing libraries from the SKY130 and reports important timing information such as propagation delay, critical paths, setup and hold violations, clock frequency limits, and estimated power consumption. In this tutorial, it will be used to evaluate the performance of ripple-carry adder before moving to physical layout.

OpenSTA depends on the CUDD library. Download, extract, build and install CUDD using the commands below:
```
$ mkdir -p ~/Source && cd ~/Source
$ wget https://github.com/ivmai/cudd/archive/refs/tags/cudd-3.0.0.tar.gz
$ tar -xzf cudd-3.0.0.tar.gz
$ cd cudd-cudd-3.0.0
$ ./configure
$ make
$ sudo make install
```

Clone, build and install OpenSTA with these commands:
```
$ mkdir -p ~/Source && cd ~/Source
$ git clone --depth=1 https://github.com/parallaxsw/OpenSTA.git
$ cd OpenSTA
$ mkdir build && cd build
$ cmake -DCUDD_DIR=/usr/local/lib ..
$ make
$ sudo make install
```

Verify that OpenSTA has been installed successfully by checking its version:
```
$ sta -version
3.1.0
```

## 3.6. Install Magic VLSI

[Magic VLSI](http://opencircuitdesign.com/magic/) is an open-source VLSI layout editor used for drawing and verifying the physical layout of integrated circuits. In this tutorial, it will be used to manually create the layout of the 4-bit ripple-carry adder using the design rules provided by the SKY130.

Magic includes built-in support for Design Rule Check (DRC), netlist extraction for LVS verification, and parasitic extraction for post-layout simulation and timing analysis.

Clone, build and install Magic with these commands:
```
$ mkdir -p ~/Source && cd ~/Source
$ git clone --depth=1 https://github.com/RTimothyEdwards/magic
$ cd magic
$ ./configure
$ make
$ sudo make install
```

Verify that Magic has been installed successfully by checking its version:
```
$ magic --version
8.3.640
```

Additional details and troubleshooting information can be found in the official [Magic installation guide](http://opencircuitdesign.com/magic/install.html)

## 3.7. Install Netgen

Netgen is an open-source tool commonly used for Layout Versus Schematic (LVS) verification in ASIC design flows. LVS checks whether the extracted netlist from the physical layout matches the original schematic netlist in terms of devices and electrical connections.

Clone, build and install Netgen using these commands:
```
$ mkdir -p ~/Source && cd ~/Source
$ git clone --depth=1 https://github.com/RTimothyEdwards/netgen/
$ cd netgen
$ ./configure
$ make
$ sudo make install
```

Verify that Netgen has been installed successfully:
```
$ which netgen
/usr/local/bin/netgen
```

## 3.8. Install Ngspice and Gaw

[Ngspice](https://ngspice.sourceforge.io/index.html) is an open-source SPICE simulator used for transistor-level circuit simulation. Unlike digital logic simulators such as Icarus Verilog, which only model logical behavior, Ngspice simulates the actual electrical behavior of circuits using transistor models provided by the PDK. It can be used to analyze timing, signal integrity, power consumption, rise and fall times, and parasitic effects. In this tutorial, Ngspice will be used for post-layout simulation.

Check the latest stable release of Ngspice from the [official download page](https://ngspice.sourceforge.io/download.html).

At the time of this writing, Ngspice 46 is the latest stable release. Below are commands that download, extract, build and install it:
```
$ mkdir -p ~/Source && cd ~/Source
$ wget https://sourceforge.net/projects/ngspice/files/ng-spice-rework/46/ngspice-46.tar.gz
$ tar -xzf ngspice-46.tar.gz
$ cd ngspice-46
$ ./autogen.sh
$ mkdir release && cd release
$ ../configure --with-x --enable-xspice --disable-debug --enable-cider --with-readline=yes --enable-openmp --enable-osdi
$ make
$ sudo make install
```

Verify that Ngspice has been installed successfully:
```
$ ngspice --version
******
** ngspice-46 : Circuit level simulation program
** Compiled with KLU Direct Linear Solver
** The U. C. Berkeley CAD Group
** Copyright 1985-1994, Regents of the University of California.
** Copyright 2001-2025, The ngspice team.
** Please get your ngspice manual from https://ngspice.sourceforge.io/docs.html
** Please file your bug-reports at http://ngspice.sourceforge.net/bugrep.html
** Creation Date: Mon May 11 04:53:32 UTC 2026
******
```

Gaw is a lightweight waveform viewer commonly used together with Ngspice. It can display analog simulation waveforms such as voltages and currents over time, making it useful for inspecting transistor-level circuit behavior and timing characteristics.

Clone, build and install the waveform viewer Gaw:
```
$ mkdir -p ~/Source && cd ~/Source
$ git clone --depth=1 https://github.com/StefanSchippers/xschem-gaw.git
$ cd xschem-gaw
$ ./configure
$ make
$ sudo make install
```

Verify that Gaw has been installed successfully:
```
$ which gaw
/usr/local/bin/gaw
```

# 4. Project setup

Now let us create the project directory structure used throughout this tutorial:
```
$ mkdir -p ~/Project/sky130_adder_4bit && cd ~/Project/sky130_adder_4bit
$ mkdir -p iverilog  netgen  magic  ngspice  opensta  xschem
```
Each directory will contain files related to a specific stage of the design flow.

Before starting the actual design work, a few configuration files need to be added so that Xschem and Magic VLSI can properly locate and use the installed SKY130.

For Xschem, add this [`xschemrc`](xschem/xschemrc) file inside the `xschem` directory. For Magic, add this [`.magicrc`](magic/.magicrc) file inside the `magic` directory.

This [`.spiceinit`](ngspice/.spiceinit) file must be placed inside the `ngspice` directory so that Ngspice runs simulations in a mode compatible with the SKY130 PDK.

Although most of the tasks can be done directly through the GUI, using shell scripts is generally a better approach because it makes the workflow reproducible, easier to automate, and more convenient.

Add this [`netlist`](xschem/netlist) script to the `xschem` directory and this [`netlist`](magic/netlist) script to the `magic` directory. These shell scripts automate netlist extraction from Xschem schematics and Magic VLSI layouts, respectively.

Also place the [`lvs`](netgen/lvs) script inside the `netgen` directory. This script automates the Layout Versus Schematic (LVS) verification flow using Netgen.

Finally, add the [`run`](iverilog/run) script to the `iverilog` directory to automate the compilation and execution of the simulation with Icarus Verilog.

Make all scripts executable with this command:
```
$ chmod +x magic/netlist xschem/netlist netgen/lvs iverilog/run
```

> [!IMPORTANT]
> Before running a script, make sure your current working directory is the same directory where the script is located. Otherwise, the script may not be able to locate the required design files and could fail to execute correctly.
>
> For example, to extract netlists from the 1-bit adder Xschem schematic:
> ```
> $ cd xschem
> $ ./netlist adder_1bit
> ```

That's it. After this step, your project directory should look like this:
```
$ tree -a
.
├── iverilog
│   └── run
├── netgen
│   └── lvs
├── magic
│   ├── .magicrc
│   └── netlist
├── ngspice
│   ├── .spiceinit
├── opensta
└── xschem
    ├── netlist
    └── xschemrc

7 directories, 7 files
```

# 5. Adder Logical Design

Logical design is the stage of digital circuit design where the functionality and connectivity of the circuit are defined without considering the physical geometry of the chip. At this stage, we focus on how logic gates, flip-flops, and other components interact to implement the desired behavior.

We will use a hierarchical design approach: To build the 4-bit ripple-carry adder, we will first create a 1-bit full adder using SKY130 standard cells. The 4-bit adder will then be constructed by instantiating four copies of the 1-bit full adder and connecting them together in a ripple-carry configuration.

If you need a refresher on how a 1-bit full adder works, [this article](https://www.geeksforgeeks.org/digital-logic/full-adder-in-digital-logic/) provides a good introduction. In this tutorial, we will implement the full adder using nine 2-input NAND (NAND2) gates, as illustrated in the image below (image source: geeksforgeeks.org).

![1-bit full adder using 9 nand2 gates](https://media.geeksforgeeks.org/wp-content/uploads/20250405122706449172/frame_275.webp)

The 4-bit ripple-carry adder will then be constructed by connecting four 1-bit full adders together, as shown in this image (image source: geeksforgeeks.org).

![4-bit ripple-carry adder](https://media.geeksforgeeks.org/wp-content/uploads/digital_Logic1.png)

## 5.1. 1-bit Full Adder

### Schematic

Now lets change our working directory to `xschem` and start Xschem to create our first schematic:
```
$ cd xschem
$ xschem &
```

> [!IMPORTANT]
> You should always launch Xschem from inside the `xschem` directory. This ensures that Xschem can locate and load the `xschemrc` configuration file created earlier, allowing it to properly integrate with the installed SKY130 PDK.

The user interface of Xschem look like the image below. Notice that a SKY130 menu item appears in the toolbar menu (next to Netlist, Simulate, Waves items). This confirms that Xschem has been initialized correctly and is properly integrated with the SKY130 PDK.

![xschem_user_interface](images/xschem_user_interface.PNG)

Go to menu `Tools > Insert Symbol`. A symbol library window will appear. The libraries shown in this window come from different locations and serve different purposes.

![xschem_symbol_lib_manager](images/xschem_symbol_lib_manager.PNG)

The first two entries (`.../xschem_library/devices` and `.../xschem_library`) are the built-in libraries provided by Xschem. These contain basic schematic elements such as input/output pins, labels, voltage sources, buses, and other general-purpose symbols.

The third entry (`.../libs.tech/xschem`) points to the SKY130 library. This library contains the actual SKY130 devices and cells, including MOS transistors, standard cells, resistors, capacitors, I/O pads, and other process-specific components.

The final entry (`.../sky130_adder_4bit/xschem`) corresponds to the current project directory. This location is used to store symbols created within the project itself. At the moment, it should still be empty because we have not created any custom symbols yet.

Select the SKY130 library in the third row. On the right-hand side, choose `sky130_stdcells`. A large collection of standard cells will appear, including basic logic gates and sequential elements such as AND, OR, NAND, NOR, inverters, multiplexers, latches, and D flip-flops.

In the search box at the bottom of the window, enter `nand2*.{sym,tcl}`. This will list the available 2-input NAND gates in the standard cell library, including `nand2_1`, `nand2_2`, `nand2_4`, and `nand2_8`.

![xschem_search_nand2_symbol](images/xschem_search_nand2_symbol.PNG)

These cells all implement the same logical NAND function, but with different drive strengths. A stronger gate such as `nand2_2` can drive larger loads or switch faster than `nand2_1`, but its physical implementation also occupies more silicon area, consumes more power, and presents a larger input capacitance, making it harder for the preceding gate to drive. The image below compares the physical layouts of `nand2_1`, `nand2_2`, and `nand2_4`.

![layout_comparison_of_nand2_gates](images/layout_comparison_of_nand2_gates.PNG)

Choosing the appropriate drive strength usually requires timing and load analysis to balance speed, area, and power consumption. For the purpose of this tutorial, however, performance optimization is not the main focus. Therefore, we will simply use **nand2_1** gate. Select it and click OK to insert the gate into the schematic. The NAND2 symbol will then attach to the mouse pointer. Move the cursor to the desired location in the schematic window and left-click to place the gate.

![xschem_first_instance_of_nand2](images/xschem_first_instance_of_nand2.PNG)

Here are a few basic operations to help you navigate schematics in Xschem:
+ Mouse wheel scroll: zoom in and out
+ Middle mouse click + drag: pan around the schematic
+ f key: fit and display the entire schematic view

At this point, we have successfully placed the first instance of the NAND2 gate into the schematic. Besides the visible input pins A, B, and output pin Y shown on the NAND2 symbol, the gate also contains hidden power connections that must be connected properly. Double-click the NAND2 gate to open its property editor window.

VGND and VPWR are the ground and power supply connections of the gate. Connect VGND to GND and VPWR to VDD. VNB and VPB are the bulk (body) connections of the NMOS and PMOS transistors inside the standard cell. Connect VNB to GND and VPB to VDD, as shown in the image below. Then click OK.

![xschem_nand2_property_edit](images/xschem_nand2_property_edit.PNG)

That is all we need for the first NAND2 gate. It is now properly configured and connected to the power rails.

Next, we will duplicate this gate to create the remaining NAND2 instances needed for the full adder. Left-click the gate to select it, then press the `c` key to copy it. Move the mouse cursor to the desired location and left-click again to place the copied gate.

Repeat this process until the schematic looks similar to the image below. It is important to place each instance in the same arrangement shown in the figure: x1 on the far left, x2 above x3 in the next column, followed by x4, and so on.

![xschem_9_nand2_arrangement](images/xschem_9_nand2_arrangement.PNG)

Keeping the same placement order will make the later layout steps easier to follow. If you choose a different arrangement, you will need to create the physical layout accordingly so that the schematic and layout remain consistent for LVS verification.

Now let us connect the output Y of x1 to the input B of x2.

Left-click and hold on the red Y output pin of x1, then drag the mouse to the right to draw a horizontal wire segment. Release the mouse button to finish that segment.

From the point where you stopped, left-click and hold again to continue drawing the wire. This time, drag the mouse upward to create a vertical segment, then release the mouse button.

Finally, continue by drawing another horizontal segment to the right until it reaches the red B input pin of x2.

The three wire segments together now connect the Y output of x1 to the B input of x2.

![xschem_first_wire_connection](images/xschem_first_wire_connection.PNG)

Repeat the process until you connect all the gate as shown in this image.

![xschem_adder_1bit_all_wire_up](images/xschem_adder_1bit_all_wire_up.PNG)

The output Y of x1 also needs to connect to input A of x9. If we draw a physical wire for this connection, it would cross over several existing wires and make the schematic difficult to read.

Instead of drawing a long wire directly, we can use wire labels to create the connection logically. In Xschem, two wires that share the same label name are treated as electrically connected, even if no visible wire exists between them.

This is one of the advantages of schematic-level logical design: we only need to describe the intended electrical connections without worrying about the actual routing geometry. In physical layout design, however, the connections must be implemented with real metal wires, so routing becomes an important part of the design process.

Go to `Symbol > Place Net Pin Symbol`, then press `Alt + f` to horizontally flip the symbol. Attach it to the Y output of x1. Double-click the label to open its property editor and change its name to T1.

Continue placing and renaming net labels throughout the schematic until it matches the image below.

![xschem_adder_1bit_with_label](images/xschem_adder_1bit_with_label.PNG)

That completes all internal connections of the circuit. The final step is to define the input and output ports for the full adder.

The circuit has three logic inputs: Cin, A, and B, and two logic outputs: Sum and Cout. In addition, the circuit also requires the power supply pins VDD and GND in order to operate correctly.

Use `Symbol > Place Schematic Input Port and Symbol` and `Symbol > Place Schematic Output Port` to create the required ports for the design.

The completed schematic is shown in the image below. You should name all the ports exactly as shown here.

![xschem_complete_adder_1bit](images/xschem_complete_adder_1bit.PNG)

We have now completed the schematic for the 1-bit full adder. The next step is to save the design.

Go to `File > Save As`. In the `Save File` window, select the last entry so the schematic is saved in the current project directory. In the `File` field at the bottom of the window, enter the filename `adder_1bit.sch`, then click OK to save it.

![xschem_save_adder_1bit](images/xschem_save_adder_1bit.PNG)

To create a reusable symbol from this schematic, go to `Symbol > Make Symbol From Schematic`. A confirmation dialog will appear. Click OK to continue. The generated symbol file will be saved in the same directory as the schematic.

Now return to the terminal. The `xschem` directory structure should look similar to the following:
```
$ ls
adder_1bit.sch   adder_1bit.sym   netlist   xschemrc
```

### Netlist export

Before building the 4-bit adder, we need to verify the 1-bit full adder using Icarus Verilog. Functional simulation helps confirm that the circuit behaves correctly and that no mistakes were made during schematic entry.

To run the simulation, we first need to export a Verilog netlist from the schematic using the `netlist` script:
```
./netlist adder_1bit
Extracting verilog netlist adder_1bit.v from adder_1bit.sch ...
...
Extracting spice netlist adder_1bit.spice from adder_1bit.sch ...
...
adder_1bit.v and adder_1bit.spice created successfully!
```

`adder_1bit.v` is the Verilog netlist generated for functional simulation with Icarus Verilog, while `adder_1bit.spice` is the SPICE netlist used for transistor-level simulation with Ngspice or for comparison against the extracted layout netlist during the LVS process using Netgen.

The `xschem` directory now should look like this:
```
$ ls
adder_1bit.sch   adder_1bit.spice   adder_1bit.sym   adder_1bit.v   netlist   xschemrc
```

### Functional simulation

Functional simulation of the 1-bit full adder is relatively straightforward. We instantiate the adder, apply different combinations of input signals, and verify that the generated outputs match the expected results. Since the circuit has three inputs (A, B, and Cin), the simulation must cover all eight possible input combinations. All of this is done inside a file called a Verilog testbench.

A Verilog testbench is a simulation module used to verify the behavior of a digital circuit. Unlike the actual hardware design, a testbench exists only for simulation and is not synthesized into physical hardware. It may contain simulation-specific constructs such as delays, loops, waveform dumping, and automated stimulus generation to help test and debug the design.

Add the testbench file [`adder_1bit_tb.v`](iverilog/adder_1bit_tb.v) inside the `iverilog` directory to test our 1-bit full adder.

In the testbench, line 21, `$dumpfile("adder_1bit.vcd");`, instructs the simulator to save waveform data into a file named `adder_1bit.vcd`. And line 22, `$dumpvars(0, adder_1bit_tb);`, tells the simulator to record all signals inside the `adder_1bit_tb` module.

The input test patterns are generated in the `always` block, covering all eight possible combinations of the three inputs.

You may also notice that we do not explicitly connect VDD and GND to the 1-bit adder instance in this testbench. Since this is only a functional logic simulation with Icarus Verilog, the simulator only cares about logical behavior and does not model the actual transistor-level power connections.

Now lets change our working directory to `iverilog` and simulate the adder with the `run` script:
```
$ cd ../iverilog
$ ./run adder_1bit_tb
Simulating adder_1bit_tb.v with standard cells sky130_fd_sc_hd from sky130A pdk ...
Simulating successfully. To view the waveform, run: gtkwave adder_1bit.vcd &
```

The simulation should complete successfully, and a waveform file named `adder_1bit.vcd` should be generated. Open the waveform file using the following command:
```
gtkwave adder_1bit.vcd &
```

The waveform viewer window should now appear. Click on the `adder_1bit_tb` module to display its signals. Double-click a signal to add it to the waveform view.

Finally, click the `Zoom Fit` button to display the entire waveform within the window. Inspect the waveforms and verify that the adder produces the correct outputs for all input combinations.

![iverilog_adder_1bit_waveform](images/iverilog_adder_1bit_waveform.PNG)

## 5.2. 4-bit Ripple-Carry Adder

### Schematic

Return to Xschem. We will now create a new schematic for the 4-bit adder.

Go to `File > Create New Window/Tab`. A new empty schematic window will appear.

Open `Tools > Insert Symbol`, then select the last entry to view symbols available in the current project directory. Choose `adder_1bit.sym`, click OK, and place the symbol into the new schematic.

Insert or copy three additional adder_1bit instances into the schematic. Then add the required net labels and input/output ports to complete the 4-bit ripple-carry adder, as shown in the image below.

![xschem_complete_adder_4bit](images/xschem_complete_adder_4bit.PNG)

Once again, it is important to place each instance in the same arrangement shown in the figure.  Otherwise, it may become difficult to follow the tutorial later when we move on to the physical layout design.

Save the schematic as `adder_4bit.sch`, then generate a symbol for the circuit using `Symbol > Make Symbol From Schematic`

### Netlist export

Now back to the terminal. Lets change our working directory to `xschem` and export netlists for our 4-bit adder:
```
$ cd ../xschem
$ ./netlist adder_4bit
Extracting verilog netlist adder_4bit.v from adder_4bit.sch ...
...
Extracting spice netlist adder_4bit.spice from adder_4bit.sch ...
...
adder_4bit.v and adder_4bit.spice created successfully!
```

### Functional simulation

Add the testbench file [`adder_4bit_tb.v`](iverilog/adder_4bit_tb.v) inside the `iverilog` directory to test our 4-bit adder.

Unlike the adder_1bit simulation, where we can manually inspect the waveform to verify correctness, the 4-bit adder has too many input combinations to check by hand efficiently. Instead, the testbench will automate the verification process: It generates input test patterns, applies them to the circuit, captures the outputs, and compares them against the expected results. If a mismatch is detected, the simulator prints an error message indicating the failed test case.

Lets change our working directory to `iverilog` and launch the simulation using the `run` script:

```
$ cd ../iverilog
$ ./run adder_4bit_tb
Simulating adder_4bit_tb.v with standard cells sky130_fd_sc_hd from sky130A pdk ...
Simulating successfully. To view the waveform, run: gtkwave adder_4bit.vcd &
```

The messages printed during simulation are saved in the `iverilog.log` file. Display the contents of this file using:
```
$ cat iverilog.log
...
---------------------------------------
TEST PASSED: All 512 cases successful!
---------------------------------------
```

You can also open the waveform file using the following command:
```
gtkwave adder_4bit.vcd &
```

Next, we will perform Static Timing Analysis (STA) on the adder.

## 5.3. Static Timing Analysis (STA)

Static Timing Analysis (STA) is a method used to evaluate the timing performance of a digital circuit without running a full dynamic simulation. Its main purpose is to determine whether signals can propagate through the circuit fast enough to satisfy the required clock frequency and timing constraints.

STA works by tracing all possible timing paths through the circuit and calculating the propagation delay along each path. The analysis is based on mathematical timing models rather than waveform simulation, which makes STA much faster than transistor-level simulation for large designs.

To perform STA accurately, we normally need information about the surrounding system, such as the clock frequency, input/output delays, driving cells, and output load conditions. This information is specified as timing constraints and is typically provided in a Synopsys Design Constraints (`.sdc`) file.

In this tutorial, for simplicity, we use a single Tcl script to load the design netlists, read the SKY130 timing library (.lib), apply timing constraints, and perform the timing analysis.

Add this Tcl script [`adder_4bit.tcl`](opensta/adder_4bit.tcl) to the `opensta` directory.

Now change the current working directory to `opensta` and run the timing analysis for the 4-bit adder circuit:
```
$ cd ../opensta
$ sta adder_4bit.tcl | tee adder_4bit.log
...
Startpoint: B[0] (input port clocked by clk)
Endpoint: Sum[3] (output port clocked by clk)
Path Group: clk
Path Type: max

Fanout     Cap    Slew   Delay    Time   Description
-----------------------------------------------------------------------------
                  0.00    0.00    0.00   clock clk (rise edge)
...
                  0.11    0.00    0.90 ^ Sum[3] (out)
                                  0.90   data arrival time
...
-----------------------------------------------------------------------------
                                  9.80   data required time
                                 -0.90   data arrival time
-----------------------------------------------------------------------------
                                  8.90   slack (MET)

Startpoint: Cin (input port clocked by clk)
Endpoint: Sum[0] (output port clocked by clk)
Path Group: clk
Path Type: min

Fanout     Cap    Slew   Delay    Time   Description
-----------------------------------------------------------------------------
                  0.00    0.00    0.00   clock clk (rise edge)
...
                  0.08    0.00    0.13 v Sum[0] (out)
                                  0.13   data arrival time
...
-----------------------------------------------------------------------------
                                  0.02   data required time
                                 -0.13   data arrival time
-----------------------------------------------------------------------------
                                  0.11   slack (MET)

tns max 0.00
wns max 0.00
Group                  Internal  Switching    Leakage      Total
                          Power      Power      Power      Power (Watts)
----------------------------------------------------------------
Sequential             0.00e+00   0.00e+00   0.00e+00   0.00e+00   0.0%
Combinational          2.65e-06   5.42e-06   1.11e-10   8.07e-06 100.0%
Clock                  0.00e+00   0.00e+00   0.00e+00   0.00e+00   0.0%
Macro                  0.00e+00   0.00e+00   0.00e+00   0.00e+00   0.0%
Pad                    0.00e+00   0.00e+00   0.00e+00   0.00e+00   0.0%
----------------------------------------------------------------
Total                  2.65e-06   5.42e-06   1.11e-10   8.07e-06 100.0%
                          32.8%      67.2%       0.0%
```

When the analysis completes, the timing report will be displayed in the terminal and simultaneously saved to the log file [`adder_4bit.log`](opensta/adder_4bit.log).

The timing reports shows that the maximum-delay path, also known as the **critical path**, is from B[0] to Sum[3], which does make sense for a ripple-carry adder. And the propagation delay along this path is approximately 0.9 ns. This data arrival time satisfies the setup-time requirement for a 100 MHz clock, with a positive setup slack of 8.9 ns.

On the other hand, the minimum-delay path is from Cin to Sum[0]. This path satisfies the hold-time requirement, with a positive hold slack of 0.11 ns.

The estimated power consumption of the circuit at 100 MHz clock is about 8.07 µW. Note that power estimation depends heavily on the switching activity of signals within the circuit. When no switching activity information is provided, OpenSTA assumes a default average switching rate for each node and uses it to generate a rough power estimation.

This STA step concludes the logical design phase. We have designed the adder circuit, verified its functionality, and analyzed its timing performance and power consumption.

The next step is to realize the circuit physically on silicon through the physical design process.

# 6. Adder Physical Design

Physical design is the stage of ASIC development where the logical circuit is transformed into an actual geometric layout that can be fabricated on silicon. Each component in the schematic must be placed and connected correctly while satisfying Sky130 process technology constraints such as spacing, width, enclosure, and routing rules. The final result is a layout describing the exact shapes and locations of all structures that will appear on the chip.

Physical design also introduces parasitic effects, such as wire resistance and capacitance, which can affect timing, power consumption, and signal integrity. For this reason, post-layout simulation is necessary to verify the circuit again after layout extraction and ensure that the design still functions correctly under real physical conditions.

In this section, we will use Magic VLSI to perform the physical design (layout) of our adder. Following the same hierarchical approach we used for the schematic, we will first design the layout for a 1-bit full adder. Once verified, we will instantiate four of these blocks to construct a 4-bit ripple-carry adder.

Before starting the actual layout work, however, it is important to become familiar with the basic operations and workflow of Magic.

## 6.1. Magic Tutorial

Magic is a professional layout tool built on top of a Tcl/Tk interpreter. To work efficiently while maintaining the required layout precision, we typically use a combination of mouse interactions, keyboard macros (shortcuts), and command-line operations.

This tutorial covers only the fundamental operations required to complete the physical layout of the adder circuit. To truly master the tool, it is highly recommended that you explore the [official Magic tutorials](http://opencircuitdesign.com/magic/userguide.html#Tutorials). They are structured as short, comprehensive modules that are very easy to follow for beginners.

[Here](https://github.com/iic-jku/osic-multitool/blob/main/magic-cheatsheet/magic_cheatsheet.pdf) is a very useful cheat sheet that summarizes many commonly used macros and commands in Magic.

### Magic window and tool

Launch Magic from within the `magic` directory:
```
$ cd ../magic
$ magic -d XR &
```
> [!IMPORTANT]
> You should always launch Magic from inside the `magic` directory. This ensures that Magic can locate and load the `.magicrc` configuration file created earlier, allowing it to properly integrate with the installed SKY130 PDK.

The Magic layout window is shown in the image below.

![magic_user_interface](images/magic_user_interface.PNG)

Look at the toolbar near the top of the window. You should see the text `Technology: sky130A`, which confirms that Magic has been properly configured and integrated with the installed SKY130 PDK.

On the same line, you should see the text `Tool: box`. This indicates that the currently selected tool is the **box** tool.

Each tool in Magic has a different mouse cursor shape, so you can also identify the active tool by looking at the mouse pointer. The box tool uses a crosshair cursor.

Throughout this tutorial, we will use only the **box** tool. If you accidentally switch to a different tool, simply press the `space` key several times until the status line displays `Tool: box` again.

The large area in the center is the layout workspace, where we create and edit the layout geometry. The palette on the right-hand side contains the different layers available in the SKY130 process technology. As you might expect, we will use layers from this palette when drawing the layout.

To work more efficiently, let us enable the command interface inside the layout window itself. Open `Options > Window Command Entry` to display the command window.

Our workspace should now look like this:

![magic_cmd_box](images/magic_enable_cmd.PNG)

### Macro and long command

In Magic, depending on the position of your mouse pointer, keyboard input will be interpreted differently. When the mouse pointer is over the layout area, the command window becomes inactive and key presses are interpreted as Magic **macros** (shortcuts/key binding). When the mouse pointer is moved over the command window, the window becomes highlighted and a blinking text cursor appears, indicating that keyboard input will be entered as a Magic **long command**.

Now look at the layout area. You should see a small square box at the center. Move the mouse pointer over the layout area and press `b`. `b` is a macro that prints the position and size of the box to the command window.

You may want to enlarge the command window slightly so that all of the displayed text is visible. The printed output should look similar to the following:
```
           width x height  (   llx,  lly  ), (   urx,  ury  )  area (units^2)

microns:   0.010 x 0.010   ( 0.000,  0.000), ( 0.010,  0.010)  0.000
lambda:     1.00 x 1.00    (  0.00,  0.00 ), (  1.00,  1.00 )  1.00
internal:      2 x 2       (     0,  0    ), (     2,  2    )  4
```

`width x height` represents the width and height of the box. `llx` and `lly` are the coordinates of the lower-left corner of the box, while `urx` and `ury` are the coordinates of the upper-right corner. `area` represents the total area enclosed by the box.

These measurements are displayed in three different unit systems: microns, lambda, and internal units. In the SKY130 technology, one lambda corresponds to 0.01 µm, and one lambda equals two internal units.

Initially, the box is positioned with its lower-left corner at the origin (0,0). The default box size is 1 × 1 lambda, so the upper-right corner is located at coordinate (1,1) in lambda units.

We have just used the **macro** `b` to display information about the box. Now let us use a **long command** to change its size. Move the mouse pointer over the command window, type `box width 4`, and press Enter.

You should see the box has become four times wider than before. Move the mouse pointer back over the layout area and press `b` again to verify the new box dimensions.

Constantly moving the mouse pointer between the layout area and the command window can become inconvenient, especially when only a single command needs to be entered. To make this easier, Magic provides a macro for temporarily activating the command interface.

With the mouse pointer positioned over the layout area, press `:`. The command window will become active and a blinking text cursor will appear. Now type `box height 4` and press Enter to change the box height. We now have a box of 4 by 4 in unit of lambda. After the command is executed, the command window becomes inactive again and keyboard input will now be interpreted as macro.

> [!NOTE]
> Lambda units are used by default for all commands

Throughout this tutorial, instructions such as "press `key`" should be understood as using a macro, while instructions such as "enter `command`" refer to typing a long command into the command window.

We have already used the commands `box width` and `box height` to modify the size of the box. Additional box-related commands can be viewed by entering command `box help`. Take a few minutes to familiarize yourself with the available box manipulation commands.

> [!TIP]
> Enter `help` to display all available commands.
> Commands can be abbreviated as long as the shorthand is unambiguous. For example, the command `box width 4` can be written as `b w 4`. Since no other command starts with letter `b`, Magic interprets it as `box`. Similarly, within the `box` command, `w` is uniquely interpreted as `width`.

### Mouse buttons & navigation

Enter command `grid on` to display the grid in the layout window. By default, one lambda corresponds to two grid units, so a 4 × 4 lambda box occupies an area of 8 × 8 grid units.

In Magic, the **left mouse button** is used to **move the box** by placing its lower-left corner at the clicked position, while the **right mouse button** is used to **resize the box** by moving its upper-right corner to the clicked position. Using these two mouse buttons, you can freely position and resize the box.

> [!NOTE]
> By default, the box snaps only to coordinates aligned to lambda units, meaning that its position and size must be a multiple of two grid units.

When drawing layout, we typically use the mouse buttons to position and resize the box approximately. When the placement needs to be precise, the mouse is often used together with commands such as `box move up/down/left/righ <amount>` and `box grow/shrink up/down/left/right <amount>` to move and resize the box relatively. Remember that you can always verify the current postion and size of the box using macro `b`.

Layout design involves working with a large drawing containing many precise geometric details, so it is important to become familiar with the navigation controls of the layout window. Here are some basic navigation operations:
+ Press `z` to zoom in and `shift+z` to zoom out at the center of the screen.
+ Alternatively, hold `ctrl` while scrolling the mouse wheel to zoom in/out.
+ Press `ctrl+z` to zoom and center the view around the box.
+ Press `v` to view the entire layout.
+ Use the mouse scroll wheel to pan the layout view vertically
+ Hold `shift` while scrolling to pan horizontally.
+ Alternatively, press arrow keys to pan the layout view in corresponding direction.

Alright, that covers all the basics. Next, let us learn how to paint layout layers.

Change the box size to 30 x 30, then zoom in or out until the box is comfortably visible. Next, look at the layer palette and locate the m1 (Metal1) layer. Click the m1 layer using the **middle mouse button** to paint the box with Metal1 layer, as shown in the image below.

![magic_paint_m1](images/magic_paint_m1.PNG)

> [!TIP]
> The equivalent command is `paint m1`.

Resize the box to 40 × 90 and position it so that it slightly overlaps the block we just painted, as shown in the image below. Then paint the box with the m1 layer as well.

![magic_paint_extend_m1](images/magic_paint_extend_m1.PNG)

Now resize the box to 100 x 100 and position it so that it completely encloses the m1 shapes. Paint this box with the m2 (Metal2) layer.

![magic_paint_m2.PNG](images/magic_paint_m2.PNG)

Next, create a box that encloses part of the m1 and m2 shapes, as shown in the image below.

![magic_erase_m1_m2](images/magic_erase_m1_m2.PNG)

Press `/` to determine which layers are present inside the box. The command window should display:
```
Selected mask layers:
    metal1   ( Topmost cell in the window )
    metal2   ( Topmost cell in the window )
```

To erase everything inside the box, i.e. both m1 and m2 shapes, move the mouse pointer to an empty area and press the middle mouse button.

> [!TIP]
> The equivalent command is `erase`.

Press `u` to undo the last action. Now, instead of erasing everything, enter command `erase m1` to erase only the m1 layer inside the box. The layout should now look like this:

![magic_erase_m1](images/magic_erase_m1.PNG)

> [!TIP]
> Press `u` to undo, press `shift+u` to redo.
> In addition to painting and erasing, the box can also be used as a measurement tool to measure distances and areas within the layout. Simply resize the box so that it fits the distance or area to be measured, then press `b` to display the box dimensions.

We have now learned how to paint and erase layers using the box. In principle, these two basic operations are sufficient to create any layout we want.

However, to make layout editing more efficient, we will also learn additional operations in the next section, including how to select, move, copy, and delete shapes.

### Select, move, copy, and delete shapes

Draw the box so that it completely encloses the two shapes. Press `a` to select everything inside the box. Both the m1 and m2 shapes should now be highlighted with a white border, as shown in the image below.

![magic_select_all](images/magic_select_all.PNG)

Press `,` to clear the selection. The white borders around both shapes should now disappear. Enter command `select area m1` to select only the m1 shape inside the box. With the m1 shape selected, move the mouse pointer to the lower-right corner of the box and press `c` to copy the selected m1 shape to the mouse location, as shown in below image.

![magic_copy_m1](images/magic_copy_m1.PNG)

Now draw a box and paint it with the m1 layer to connect the two existing m1 shapes in the layout.

![magic_connect_2_m1](images/magic_connect_2_m1.PNG)

Besides using the box, shapes can also be selected using macro. Move the mouse pointer over the overlapping region of the m1 and m2 shapes, then press `s`. The m2 shape will be selected first.

Press `s` again, and part of the m1 shape will be selected. Pressing `s` once more will select all connected m1 shapes, as shown in the image below.

![magic_select_all_m1](images/magic_select_all_m1.PNG)

The `s` macro cycles incrementally through the layers and geometry located under the mouse pointer.

With the m1 shape selected, move the mouse pointer to the lower-left corner of the m2 shape and press `m` to move the selected shape to that location. The layout should now look similar to the following image.

![magic_move_m1](images/magic_move_m1.PNG)

Press `,` to clear the selection. Now select the m2 shape using your preferred method. Then enter the command `what` to display information about the currently selected object. Your command window should display:
```
Selected mask layers:
    metal2   ( Topmost cell in the window )
```

Delete the selected m2 shape by pressing `d`. Repeat the same process to delete the m1 shape as well. At this point, the layout should be empty again.

Before moving on to the next section, lets turn off the grid by entering the command `grid off`.

## 6.2. Sky130 layers and basic DRC

The image below illustrates the SKY130 process stack (image source: skywater-pdk.readthedocs.io). The lowest metal layer connected directly to the transistor regions is the Local Interconnect (li) layer. Above it are Metal1 (m1), Metal2 (m2), and higher layers in sequence.

![sky130 process stack](https://skywater-pdk.readthedocs.io/en/main/_images/metal_stack.svg)

A layer in Magic may have one or more alias names. These aliases can be used interchangeably with the original layer names in commands. Enter command `tech layers` to display all available SKY130 layers along with their corresponding aliases. The table below lists the layers that will be used throughout this tutorial to create the adder's layout.

| Name    | Alias     |
| :------ | :-------- |
| metal3  | m3        |
| via2    | m3contact |
| metal2  | m2        |
| via1    | m2contact |
| metal1  | m1        |
| viali   |           |
| locali  | li        |

To connect a metal wire to a transistor region, the connection must pass through each intermediate layer and via. For example, the signal path would go from m2 through via1 to m1, then through viali to li, and finally through pcontact to polysilicon layer.

Each layer has specific design rules that must be satisfied. Let us go through a few examples to understand some common design rule violations and see how Magic performs real-time Design Rule Checking (DRC).

### Minimum metal width and area

Resize the box to 10 x 10, then paint it with the m1 layer. A number of white dots will appear around the painted block. These dots indicate regions where design rules have been violated.

Macro `?` can be used to display explanations for all design rule violations found inside the box. Press `?` to find out what is wrong with the painted block.

![magic_violate_m1_area](images/magic_violate_m1_area.PNG)

> [!TIP]
> The equivalent command is `drc why`.

As shown in the image above, the m1 block must have an area greater than or equal to 0.083 µm². Our m1 shape has dimensions of 10 x 10 lambda. Since one lambda in SKY130 equals 0.01 µm, the block size is 0.1 x 0.1 µm, resulting in an area of 0.01 µm², which is smaller than the minimum area required by the design rule.

Move and resize the box so that it covers the white dots outside the m1 block, then press `?`.

![magic_violate_m1_width](images/magic_violate_m1_width.PNG)

The white dots outside the box indicate another violation: both the width and height of the m1 block must be greater than or equal to 0.14 µm. Our box has dimensions of 10 lambda, which corresponds to 0.1 µm, so it does not meet the minimum width requirement specified by the design rule.

Moreover, the white dots also serve as a visual hint: if we expand the m1 block to cover the region indicated by the white dots, the violation should be resolved. Expand the m1 block to cover all the white dots outside as shown in the image below.

![magic_fix_m1_width.PNG](images/magic_fix_m1_width.PNG)

The minimum-width violation should now be resolved. To verify, press `b` to print out the box dimensions. The box size should be 14 x 14 lambda, which corresponds to 0.14 µm x 0.14 µm, satisfying the minimum-width design rule.

The printed information also reports the box area, which is approximately 0.02 µm². Lets increase the box area by 5 times using command `box size 14*5 14`, and then paint it with m1 layer to fix the minimum-area violation, as shown in image below.

![magic_fix_m1_area](images/magic_fix_m1_area.PNG)

Press `?` again to query the design rule check. The command window should display:
```
No errors found.
```

> [!TIP]
> Press `!` to search for design rule violation for the entire layout.

### Minimum metal spacing

Select the m1 block we just created in the previous section. Then enter command `copy down 24` to duplicate the block and place the copy 24 lambda below the original.

Some white dots shown up. Press `?` to print out the violation.

![magic_violate_m1_spacing](images/magic_violate_m1_spacing.PNG)

As shown in the image above, two metal wires on the same layer must be separated by at least 0.14 µm. Select the lower metal wire and move it down 4 lambda using command `move down 4`. This should resolve the violation of metal spacing design rule.

Lets create another type of metal wire spacing violation. First, resize the box to 28 x 14, position it next to the upper metal wire, and then paint it with the m1 layer, as shown in the image below.

![magic_violate_huge_m1_spacing_1](images/magic_violate_huge_m1_spacing_1.PNG)

Next, resize the box to 14 x 42, position it below the right end of the upper metal wire, and then paint it with the m1 layer, as shown here.

![magic_violate_huge_m1_spacing_2](images/magic_violate_huge_m1_spacing_2.PNG)

A design rule violation is found on the lower metal wire. Select the wire and press `?` to find out what is wrong.

![magic_violate_huge_m1_spacing_3](images/magic_violate_huge_m1_spacing_3.PNG)

The printed message may sound a bit confusing. What it means is that the upper metal wire is considered a "wide" wire (likely because of its L-shaped geometry), and the lower wire must therefore be separated from it by at least 0.28 µm.

Currently the spacing is 0.14 µm, and the white dots suggest that the lower wire should be moved an additional 0.14 µm to the left. Select the lower wire and enter command `move left 14` to fix the violation.

At this point, the layout should be free of DRC errors.

### `Via` design rule

Remove all layout shapes from the previous section.

We will take a different approach in this section. Instead of intentionally creating DRC violations while drawing vias, we will learn how to create minimum-size vias that already satisfy all design-rule requirements.

In general, a via is a special layer used to connect an upper metal layer to a lower metal layer. As a result, a via typically has the following requirements:
+ minimum via area
+ minimum overlap (enclosure) by the upper metal layer
+ minimum overlap (enclosure) by the lower metal layer
+ proper spacing from nearby vias and metal shapes

Note that the metal layers overlapping the via must also satisfy their own width and minimum-area requirements.

This table presents the design-rule requirements for the vias that will be used in the following sections.

| via   | connection  | minimum size  | upper metal overlap     | lower metal overlap  |
|:----- | :---------- | :------------ | :---------------------- | :------------------- |
| viali | li and m1   | 17 x 17       | 1 axis: 3, the other: 6 | none                 |
| via1  | m1 and m2   | 26 x 26       | 3 on all sides          | 3 on all sides       |
| via2  | m2 and m3   | 28 x 28       | 3 on all sides          | 5 on all sides       |

For illustration, let us create a via1 structure that connects the m1 and m2 layers. The minimum size of a via1 is 26 × 26 lambda, so resize the box to 26 × 26 and paint it with the via1 layer. Note that in the layer palette, the alias name of via1 is used, which is m2contact.

![magic_paint_via1](images/magic_paint_via1.PNG)

The m2 layer must overlap the via1 by at least 3 lambda on all sides. Therefore, the minimum size of the m2 enclosure is 32 × 32 lambda. Resize the box to 32 × 32 and position it so that it symmetrically encloses the via1 in both directions. Then paint the box with the m2 layer.

![magic_paint_via1_m2](images/magic_paint_via1_m2.PNG)

The enclosure requirement for the m1 layer is identical to that of the m2 layer. Therefore, without changing the box, paint the box with the m1 layer as well.

To verify that all required layers have been painted, press `/` to display all layers present inside the box:

![magic_paint_via1_m1](images/magic_paint_via1_m1.PNG)

Now paint an m2 wire and an m1 wire connected through the via1. Move the mouse pointer over the m2 wire and press `s` repeatedly until all connected shapes are selected, as shown in the image below.

![magic_paint_via1_demo](images/magic_paint_via1_demo.PNG)

Command `what` should now display:
```
Selected mask layers:
    metal1   ( Topmost cell in the window )
    via1     ( Topmost cell in the window )
    metal2   ( Topmost cell in the window )
```

Macro `s` incrementally selects all electrically connected shapes, making it a very useful tool to verify connectivity in the layout. From the selection result, we can confirm that the m1 wire and m2 wire are correctly connected through the via1.

We conclue this section with one more example. The image below shows a viali structure connecting an upper m1 wire to a lower local-interconnect (li) wire. Note that viali requires the m1 layer to overlap the via by 3 lambda along one axis and by 6 lambda along the other axis. Therefore, a 17 x 17 viali must be enclosed by an m1 region measuring at least 23 x 29 lambda, or equivalently 29 x 23 lambda, depending on the orientation.

![magic_paint_viali_demo](images/magic_paint_viali_demo.PNG)

## 6.3. 1-bit Full Adder

### Netlist import

Before moving on, remove all layout shapes from the previous section.

SKY130 PDK already provides layouts for its standard cells, so we do not need to manually draw individual transistors. To build the layout of our 1-bit adder, we simply instantiate the required standard cells and route the connections between them.

Magic makes this process even easier by importing a SPICE netlist and automatically instantiate the layouts of all gates referenced in that netlist. To do this, open `File > Import SPICE`, select the `adder_1bit.spice` file located in the `xschem` directory, and press Open.

Nine instances of the NAND gate are generated in the layout workspace. Along with that, the I/O pins and their corresponding labels are also generated automatically.

![magic_adder_1bit_init](images/magic_adder_1bit_init.PNG)

Lets remove all the auto-generated I/O pins and their labels, since they are much larger than necessary. We will create our own later.

Look at the status bar near the top of the layout window. Magic automatically names the layout `adder_1bit` to match the imported netlist file. When the layout is saved, a file named `adder_1bit.mag` will be created in the `magic` directory.

Put the mouse pointer over the x9 instance and press `i` to select it. Then press `x` to expand the cell and reveal its internal layout. Lets move it to an empty area so that we can examine it more clearly.

![magic_nand](images/magic_nand.PNG)

> [!TIP]
> Press `shift+x` to hide the internal layout of selected cell.

First of all, notice that there are two white borders surrounding the NAND cell. The outer border completely encloses the cell. All layout shapes belonging to the cell are contained within this boundary.

The inner border is the abutment boundary. It defines how closely this standard cell may be placed next to other standard cells without causing design-rule violations. We will return to the concept of abutment boundaries later.

The layout may appear somewhat messy because of many overlapping colors, but the labels are still visible. Label B and A are attached to the left and right polysilicon wire, respectively. The label Y (in fact, three Y labels attached to the same metal shape) is placed on the metal wire between A and B. In addition, the VPWR and VGND labels are attached to the top and bottom metal wires, respectively.

Now move the mouse pointer over the Y label and press `s` repeatedly until all connected shapes are selected. Then enter command `what` to display information about the selected layers. Repeat the same process with label B and VPWR.

![magic_nand2_layer](images/magic_nand2_layer.PNG)

As shown in the image above, label Y is attached to a local-interconnect wire, which connects to both the p-diffusion and n-diffusion regions through p-diffusion-contact and n-diffusion-contact, respectively. On the other hand, label B is attached to a local-interconnect shape, which connects to a polysilicon wire through a polysilicon-contact. The power rail labeled VPWR is implemented on the m1 layer and connects to the p-diffusion region through several intermediate layers and vias.

Take some time to examine the layout and convince yourself that this structure indeed implements a NAND gate.

### Placement

Now it is time to perform the **placement** step. Placement is the process of positioning the nine NAND cells within the layout area. It is an important step because it determines the overall layout size. A good placement also minimizes wire length, reduces routing congestion, and can improve circuit performance.

Cells should be placed according to the logical flow of the schematic. Cells that are heavily connected to each other should be placed close together. Inputs should generally enter from one side of the layout, while outputs should leave from the opposite side.

It is also a good idea to align standard cells in rows so that their power rails (VPWR and VGND) line up naturally. This allows adjacent cells to share continuous power rails and reduces the amount of additional routing required.

For convenience, the schematic of the 1-bit full adder is reproduced below.

![xschem_complete_adder_1bit](images/xschem_complete_adder_1bit.PNG)

Based on the signal flow, a reasonable placement strategy would be to arrange the cells in the order: x1, x2, x3, x4, x9, x5, x6, x7, x8.

Since the NAND gate layout places pin A on the right side of the cell, the reverse ordering - x8, x7, x6, x5, x9, x4, x3, x2, x1 - could also produce a more natural routing flow with shorter interconnects.

However, to make the exercise a bit more challenging, we will use the following placement order: x1, x2, x3, x4, x5, x6, x7, x8, x9.

Now place x8 to the left of x9 so that their abutment boundaries touch exactly. The alignment must be precise; otherwise, DRC errors will appear.

As shown below, when two standard cells are placed side by side with their abutment boundaries aligned correctly, their power rails connect automatically without causing any DRC violations. Standard cells are intentionally designed to support this type of seamless abutment.

You can verify that the power rails are connected by selecting all electrically connected shapes, as shown in the image below.

![magic_nand_abutment](images/magic_nand_abutment.PNG)

Assume that the lower-left corner of x8 is located at (0,0). What would be the coordinates of x9 lower-left corner ? The answer is (Wa,0), where Wa is the width of the abutment boundary. Using the box to measure the width of the abutment boundary gives a value of 138 lambda. With this information, we now have all the data needed to place the NAND cells.

Enter command `select cell x1; move to 0 0` to move x1 to the origin. Next, enter command `select cell x2; move to 138*1 0` to place x2 next to x1. Put x3 next to x2 using command `select cell x3; move to 138*2 0`. Keep going until all cells are put in place.

Move mouse pointer over an NAND cell and press `i` twice to select the adder_1bit top cell. Press `x` to expand all NAND cells layout. There should be no DRC error. And all the power rails should be connected as illustrated in image below.

![magic_adder_1bit_placement](images/magic_adder_1bit_placement.PNG)

### Routing

Lets move on to the **routing** step. Routing is the process of creating electrical connections between placed cells using metal layers and vias. During routing, all connections must satisfy the design rules of the manufacturing process while preserving the intended circuit connectivity.

A good routing strategy keeps wires short, avoids unnecessary crossings, and minimizes the number of vias, since vias consume area and can increase resistance. Signals that connect neighboring cells should usually be routed using short li or m1 wires. Longer connections can use higher metal layers such as m2 to cross over other signals more easily.

Although the two inputs of a NAND gate are logically equivalent, LVS tools are not always smart enough to recognize swapped inputs correctly. To avoid possible LVS mismatches, it is safer to follow the schematic exactly, wiring each gate input exactly as shown in the schematic.

During routing, it is often helpful to display only the cell pins and labels while hiding all other layers. Enter the command `see no *` to hide every layer, then enter `see li,viali,label,m1,via1,m2` to display only the layers needed for routing.

Our layout should now look like this:

![magic_route_prepare](images/magic_route_prepare.PNG)

> [!TIP]
> If you ever want to show all layers, enter command `see *`.

As shown in the image above, the li layer is already quite dense. There is no free space available, making it impossible to perform additional routing using this layer. Thereforce, we will use m1 and m2 layers for routing instead. Keep in mind that a viali must be placed wherever an m1 wire connects to an li wire, while a via1 must be used wherever an m1 wire connects to an m2 wire.

Take a look at the schematic and plan the routing in your mind before drawing anything. You may find it helpful to sketch a rough routing plan on paper first. Once you have a routing strategy, implement it in Magic. Pay close attention to DRC violations during the process, and fix them immediately before continuing with further routing.

For example, input A connects to pin A of both x1 and x2 in the schematic. Therefore, we can route an m1 wire as shown in the image below. Two viali structures are placed at the two pins so that the m1 wire can connect to the underlying li layer of each pin. After completing the routing, remember to verify the connectivity using macro `s`.

![magic_route_1st_wire](images/magic_route_1st_wire.PNG)

> [!TIP]
> During layout, if you see leftover white fragments or stale graphics on the layout, press `ctrl+l` to refresh the display.

The complete routing of m1 and m2 layer are shown in the following images. This is only one possible routing solution. Your layout may look different depending on your routing strategy.

![magic_adder_1bit_m1_done](images/magic_adder_1bit_m1_done.PNG)

![magic_adder_1bit_m1_m2_done](images/magic_adder_1bit_m1_m2_done.PNG)

As shown in the image above, the input signals Cin, A, and B enter the circuit from the left side while the output signals Cout and Sum exit from the right side. Carefully compare the layout against the schematic to verify that all wires have been routed correctly.

The layout must be free of DRC errors before moving on to the next step.

### VPB and VNB

Enter command `see *` to display all layers on the layout. Put the mouse pointer over the nwell layer and check its connectivity.

![magic_vpb_float](images/magic_vpb_float.PNG)

As shown in the image above, the nwell region is labeled VPB, but it is currently floating and not connected to anything. The nwell acts as the body (bulk) of the PMOS transistors, so it should be tied to the VPWR power rail.

The pwell regions, labeled VNB, has an even bigger issue. Unlike the nwell, the pwell regions of adjacent NAND cells do not merge when their abutment boundaries are aligned. Instead, they remain separated and all of them are floating.

> [!NOTE]
> In early CMOS technologies, NMOS transistors could directly use the p-type substrate as their body, so only an nwell was needed for PMOS devices. Modern processes such as SKY130 use both nwell and pwell regions to provide better electrical isolation, reduce noise coupling, improve latch-up immunity, and allow more precise control of transistor behavior.

Therefore, before connecting the nwell and pwell regions to the power rails, let us first connect all pwell regions together.

Lets hide all other layers but the pwell. You will notice small gaps between neighboring pwell regions. Simply paint additional pwell rectangles to bridge the gaps. Afterward, check the connectivity to verify that all pwell regions have merged into a single continuous region.

![magic_pwell_merge](images/magic_pwell_merge.PNG)

Instead of manually drawing connections between the nwell/pwell regions and the power rails, we can instantiate a tap cell from SKY130 standard cell library to provide these connections automatically.

Open `Option > Library Manager`, a library manager will appear. Expand the `sky130_fd_sc_hd` list, then select `tapvpwr_vgnd_1`, and click Place.

![magic_tap](images/magic_tap.PNG)

Place the tap cell next to x9 and align its abutment boundary with that of x9. pwell and nwell regions should now be properly connected to the power rails, as shown in image below.

![magic_tap_connect](images/magic_tap_connect.PNG)

### Port label

The final step is to assign labels and define the input/output ports for our adder circuit. Resize the box and position it over the Cin wire as shown in the image below. Then enter the  command `label Cin up m2; port make; port class input; port use signal;`.

![magic_label](images/magic_label.PNG)

This creates a label named Cin attached to the m2 layer under the box, places the label above the geometry, and defines it as an input signal port.

Similarly, assign labels and define the ports A, B, Sum and Cout for the adder circuit. Note that, unlike Cin, labels A, B and Sum should be attached to the m1 layer rather than the m2 layer. Also, the ports Cout and Sum should be defined with the port class output.

Magic only allows labels to be attached to layers belonging to the current top-level cell, not to layers inside subcells. Therefore, we cannot yet assign the VDD and GND labels to the power rails, since those rails currently belong to the NAND subcells.

To solve this, we need to paint two m1 wires over the power rails of the NAND subcells, as illustrated in image below.

![magic_label_gnd](images/magic_label_gnd.PNG)

We can then attach labels and define ports on these new m1 wires, just as we did for the other ports. Note that, however, the VDD and GND port should be defined with port class input and port use set to power and ground, respectively.

Hide all layout details of the subcells. Our top-level cell should now look like this:

![magic_adder_1bit_done](images/magic_adder_1bit_done.PNG)

Open `File > Save` to save the layout. When prompted about adder_1bit, choose write. If prompted about the NAND cell, choose flush.

### Nextlist export

Return to the terminal, verify that our adder layout has been saved in the `magic` directory, then export its netlist:
```
$ls
adder_1bit.mag  netlist

$ ./netlist adder_1bit
...
adder_1bit.spice  adder_1bit.rcx.spice created successfully!

$ ls
adder_1bit.mag  adder_1bit.rcx.spice  adder_1bit.spice  netlist
```

The `netlist` script exports two types of SPICE netlists:
+ `adder_1bit.spice` is used for LVS comparison against the schematic netlist to verify that the layout and schematic implement the exact same circuit.
+ `adder_1bit.rcx.spice` is an extracted netlist that includes the parasitic resistances and capacitances introduced by the physical interconnects. It is useful for post-layout simulation, allowing us to evaluate the real-world performance of the adder after physical implementation.

### Layout vs Schematic (LVS)

Lets change our working directory to `netgen` and perform the netlist comparison between schematic and layout:

```
$ cd ../netgen
$ ./lvs adder_1bit
...
-----------------------------------------
Finish comparing spice netlist of adder_1bit between:
Circuit 1: sky130_adder_4bit/xschem/adder_1bit.spice (last modified: 2026-05-12 14:32:25)
Circuit 2: sky130_adder_4bit/magic/adder_1bit.spice (last modified: 2026-05-17 17:20:26)
Final result: Circuits match uniquely!
Report file: adder_1bit.log
-----------------------------------------
```

The two circuits match uniquely! This confirms that the layout has passed the Layout Versus Schematic (LVS) test. In other words, the circuit implemented by the layout is electrically identical to the schematic.

Because the layout matches the schematic, we do not need to verify the circuit functionality again at the layout level. If any errors occur during LVS, check the `adder_1bit.log` file for more detailed information.

## 6.4. 4-bit Ripple-Carry Adder

### Layout

We can reuse the adder_1bit layout as a hierarchical building block. For Magic to recognize the adder_1bit cell in a new layout, quit Magic and restart it from within the `magic` directory:
```
$ cd ../magic
$ magic -d XR &
```

Import the 4-bit adder SPICE netlist generated by Xschem into Magic just as we did for the 1-bit adder. Magic will automatically instantiate four adder_1bit cells in the layout workspace.

Remove all auto-generated ports and labels. The workspace should then contain only the four adder_1bit instances.

Placement is much easier because the adder_1bit layout already has a clean interface: input ports are located on the left side, while output ports are located on the right side. Therefore, we can simply arrange the four instances in a horizontal row from least significant bit (LSB) to most significant bit (MSB). The carry output (Cout) of one stage naturally aligns with the carry input (Cin) of the next stage, making the carry-chain routing straightforward and compact.

Constructing the adder in this way produces a layout that is short in height but wide in shape. Depending on the project requirements, such a layout may be perfectly acceptable. However, to make the exercise more interesting, let us assume that we want the final layout to have an approximately square aspect ratio.

To achieve that, we can arrange the four instances in a vertical stack with small gaps between neighboring instances to keep the VDD and GND power rails separated.

An even better approach is to rotate the second and fourth instances upside down. In this configuration, their power rails align naturally with those of the first and third instances, eliminating the need for gaps between the cells.

This arrangement also allows the Cout signal of one instance to connect to the Cin signal of the next instance using short and simple routing. In addition, the number of separated power rails is reduced, making the overall power routing cleaner and easier to implement.

Enter command `select cell x2; rotate 180` and `select cell x4, rotate 180` to turn x2 and x4 cells upside down. Then arrange them in a vertical stack in order of x1, x2, x3 and x4. Our layout should now look like this image:

![magic_adder_4bit_placement](images/magic_adder_4bit_placement.PNG)

There is a DRC spacing violation between the nwell regions of cells x2 and x3. Since both regions are connected to VDD, this violation can be fixed easily by drawing an nwell rectangle to bridge the two regions together.

Routing is significantly simpler compared to routing individual NAND gates. We only need to perform two main tasks:
+ Route the Cout signal of one instance to the Cin signal of the next instance.
+ Connect the separated power rails together.

Routing Cout to Cin is straightforward because both signals are already implemented on the m2 layer. To connect the power rails, we first draw horizontal m1 wires over each rail, then add several vertical m3 wires. Finally, we place the required vias wherever two rails need to be electrically connected, as shown in the image below.

![magic_adder_4bit_route_power](images/magic_adder_4bit_route_power.PNG)

> [!NOTE]
> To connect an m3 wire to an m1 wire, we need to stack a via2 on top of a via1.

Follow the same procedure used for the 1-bit adder to assign labels and define the input/output ports for our 4-bit adder.

For signals that belong to a bus, such as A[0], the label name must escape the square brackets. For example, port A[0] is creaed using the following command: `label A\[0\] up m1; port make; port class input; port use signal;`

Here is the final layout of our 4-bit adder. Its dimensions is 1341 x 1280 lambda (171.648 µm²).

![magic_adder_4bit_done](images/magic_adder_4bit_done.PNG)

Save the layout before moving on.

### Netlist export

Return to the terminal, and export the netlist of the 4-bit adder in `magic` directory:
```
$ ./netlist adder_4bit
...
adder_4bit.spice  adder_4bit.rcx.spice created successfully!
```

### Layout vs Schematic (LVS)

Change the working directory to `netgen` and perform the LVS on the 4-bit adder circuit:

```
$ cd ../netgen
$ ./lvs adder_4bit
...
-----------------------------------------
Finish comparing spice netlist of adder_4bit between:
Circuit 1: sky130_adder_4bit/xschem/adder_4bit.spice (last modified: 2026-05-12 14:32:29)
Circuit 2: sky130_adder_4bit/magic/adder_4bit.spice (last modified: 2026-05-17 22:02:13)
Final result: Circuits match uniquely!
Report file: adder_4bit.log
-----------------------------------------
```

The two circuits match uniquely! Our physical implementation of the 4-bit adder is now complete.

## 6.5. Post-layout Simulation

After the layout has passed LVS verification, the next step is post-layout simulation. During physical implementation, the metal wires and vias in the layout introduce parasitic resistances and capacitances that are not present in the original schematic. These parasitic effects can increase propagation delay, distort signal waveforms, and affect the overall circuit performance.

In this section, we will perform SPICE simulation on `magic/adder_4bit.rcx.spice`, a netlist that includes the extracted parasitic resistances and capacitances of the physical layout.

Add the testbench file [`adder_4bit_tb.spice`](ngspice/adder_4bit_tb.spice) inside the `ngspice` directory to test our 4-bit adder.

Recall from the earlier timing analysis that the critical path runs from B[0] to Sum[3]. Therefore, this testbench is designed to measure the propagation delays along that path so that we can compare the simulation results against the STA results obtained previously. The output load capacitance used in this simulation is also chosen to match the load condition used during STA.

Change the working directory to `ngspice` and run the simulation using these commands:
```
$ cd ../ngspice
$ ngspice -b -r adder_4bit.rcx.raw adder_4bit_tb.spice
...
$ ls
adder_4bit.rcx.raw  adder_4bit_tb.spice
```

SPICE simulation takes significantly longer to run compared to an iverilog simulation. After the simulation completes, a waveform file named `adder_4bit.rcx.raw` will be generated inside the `ngspice` directory.

Open the waveform file with GAW using the following command:
```
gaw adder_4bit.rcx.raw &
```

A waveform viewer window will appear. First, click on a panel to select where the waveform should be displayed. Then click on the signal names one by one to plot them on the selected panel. You may also want to remove the extra unused panels so that the selected panel can span the entire  window.

The resulting waveforms should look similar to the following image:

![ngspice_waveform](images/ngspice_waveform.PNG)

All signals look good and are not noticeably distorted by the extracted parasitics. It is also clear that when input B[0] changes, the propagation delay observed at Sum[3] is the largest. This agrees with the critical path identified earlier in the STA analysis.

We need to measure both the rising-edge and falling-edge propagation delays of the output. First, zoom in on the section where Sum[3] transitions from high to low.

Left-click at the 50% voltage point of input B[0] to place the first cursor. Then middle-click at the 50% voltage point of output Sum[3] to place the second cursor. As shown in the image below, the measured falling propagation delay is 982.4 ps.

![ngspice_tpdf](images/ngspice_tpdf.PNG)

Similarly, the rising propagation delay is measured to be 1.059 ns.

![ngspice_tpdf](images/ngspice_tpdr.PNG)

Both delay values are larger than the 0.9 ns delay estimated during the STA analysis. This difference is expected because the STA calculation was based on simplified gate timing models and did not fully account for the parasitic resistances and capacitances introduced by the physical layout.

## 7. The next step

Before sending the design for fabrication, several additional steps are typically required in a real ASIC flow. These may include more comprehensive timing analysis, power analysis, antenna checks, I/O pad integration, ESD protection design, etc.

In this tutorial, however, we will stop at the core layout stage.

Return to Magic, go to `File > Write GDS`, and export the layout as `adder_4bit.gds` file. This file is in GDSII format and is the standard layout format used for fabrication submission.

The GDS file can be viewed interactively as a 3D object using [this website](https://gds-viewer.tinytapeout.com/). The image below is what our 4-bit adder looks like:

![adder_4bit_3d](images/adder_4bit_3d.PNG)

For a small personal project like this, the design is usually submitted for fabrication through a semiconductor foundry shuttle service, such as [Tiny Tapeout](https://tinytapeout.com/). As of May 2026, Tiny Tapeout charges €70 (≈ $81 USD) per 160 x 100 µm tile for Sky130 process. This tile area is large enough to fit approximately 11 x 7 copies of our adder.

> [!NOTE]
> In practice, the number of adders that can fit within a tile may be much smaller because additional structures must be included in the final layout.
> If you want a board for testing your chip, Tiny Tapeout charges an additional fee of about €100  for a development kit (PCB).

This concludes the tutorial. I hope you found it useful and gained a better understanding of the digital ASIC design flow using the open-source SKY130 PDK and tools. Thanks for reading, and have fun exploring more advanced chip design projects!

