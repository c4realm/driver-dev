Monitor Brightness Driver (for Linux)

A simple Linux kernel module written in C language that exposes an interface for controlling monitor brightness.
This project is designed for learning Linux driver development, kernel modules, and userspace-to-kernel communication using a minimal toolset (Vim + Make). Big thanks toamar for giving me insight for this project.


Features (Planned)

Kernel module (brightness_driver.ko)
Sysfs or /dev/ interface for brightness control
userspace tool (brightnessctl)
simple modular code
comments explaining each part

Repository Structure
monitor-brightness-driver/
│
├── LICENSE                # MIT license
├── README.md              # Project documentation
└── src/                   #sourcecode
    ├── drivermain/        # Kernel driver source
    │   ├── brightness_driver.c
    │   ├── brightness_driver.h
    │   └── Makefile
    └── userspace/         # User-space brightness tool
        ├── brightnessctl.c
        └── Makefile

Building the Driver
cd src/drivermain
make
This produces:
brightness_driver.ko — the kernel module
.o, .mod.o, .symvers, etc. — build artifacts

Loading the Driver
sudo insmod brightness_driver.ko
dmesg | tail

Unloading the Driver
sudo rmmod brightness_driver

Building the Userspace Tool
cd src/userspace
make


requirements for this are pretty simple Linux kernel, make, gcc, optional but used in this workflow VIM

thank you, See You Later, Alligator...

Author
Kidus Kibrom a.k.a C4
Addis Ababa, Ethiopia
