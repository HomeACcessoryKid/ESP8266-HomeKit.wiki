
# Build instructions for ESP8266-HomeKit

## Prerequisites
- `xtensa-lx106-elf-gcc` toolchain. Recommended way to get this on your computer is to install [esp-open-sdk](https://github.com/pfalcon/esp-open-sdk). Install using `make toolchain esptool libhal STANDALONE=n`
- [ESP8266_RTOS_SDK](https://github.com/espressif/ESP8266_RTOS_SDK)  

## Build Instructions

### Directory Structure

#### ESP8266/RTOS SDK

 - If you clone ESP8266_RTOS_SDK using git, first edit `ESP8266_RTOS_SDK/.git/info/exclude` and add `/ESP8266-HomeKit*/` to it.

```bash
$git clone https://github.com/espressif/ESP8266_RTOS_SDK.git

$sudo nano ESP8266_RTOS_SDK/.git/info/exclude
```

![image](https://cloud.githubusercontent.com/assets/744810/21594146/f61f8384-d0d3-11e6-95ad-852ff9249a9e.png)


 - Then git clone [ESP8266-HomeKit](https://github.com/HomeACcessoryKid/ESP8266-HomeKit) and [ESP8266-HomeKit-Demo](https://github.com/HomeACcessoryKid/ESP8266-HomeKit-Demo) from the ESP8266_RTOS_SDK directory   
`git clone https://github.com/HomeACcessoryKid/ESP8266-HomeKit.git`  
`git clone https://github.com/HomeACcessoryKid/ESP8266-HomeKit-Demo.git`

 - Your folder structure should look like this:
```
ESP8266_RTOS_SDK
├── ESP8266-HomeKit
├── ESP8266-HomeKit-Demo
├── LICENSE
├── Makefile
├── README.md
├── bin
├── documents
├── driver_lib
├── examples
├── extra_include
├── include
├── ld
├── lib
├── third_party
└── tools
```

=========================

### Compiling
 - ESP8266-HomeKit will need more space than originally foreseen in ESP8266_RTOS_SDK 1.5.0 which was to start irom at 0x20000. To address this it is needed to change the `ld/eagle.app.v6.ld` file:

```diff
diff ld/eagle.app.v6.ld.0 ld/eagle.app.v6.ld
29c29,30
<   irom0_0_seg :                       	org = 0x40220000, len = 0x5C000
---
> /*irom0_0_seg :                       	org = 0x40220000, len = 0x5C000 */
>   irom0_0_seg :                       	org = 0x40214000, len = 0x67000
```

for convenience also change the master Makefile:
```diff
diff ESP8266/source/ESP8266_RTOS_SDK-master-v1.5.0/Makefile Makefile 
271c271
< 	@echo "eagle.irom0text.bin---->0x20000"
---
> 	@echo "eagle.irom0text.bin---->0x14000"
```

- Goto the ESP8266-HomeKit directory and run the `deploy.sh` shell script. This will create the files:
  - ESP8266_RTOS_SDK/lib/libhkc.a
  - ESP8266_RTOS_SDK/include/hkc.h
```bash
cd ESP8266-HomeKit
./deploy.sh  
```
- If all goes well, you should see 
```bash
!!!
SDK_PATH: /Volumes/case-sensitive/ESP8266_RTOS_SDK
BIN_PATH: /Volumes/case-sensitive/ESP8266_RTOS_SDK/bin

No boot needed.
Generate eagle.flash.bin and eagle.irom0text.bin successully in BIN_PATH
eagle.flash.bin-------->0x00000
eagle.irom0text.bin---->0x14000
!!!
Mon Jan  2 10:35:30 PST 2017
-rw-r--r--  1 Ady  staff   37344 Jan  2 10:35 ../bin/eagle.flash.bin
-rwxr-xr-x  1 Ady  staff  388988 Jan  2 10:35 ../bin/eagle.irom0text.bin
../../esptool/esptool.py --baud 230400 -p /dev/cu.usbserial-AH02MF3H write_flash 0x00000 ../bin/eagle.flash.bin 0x14000 ../bin/eagle.irom0text.bin
$ 
```

-  Now follow the instructions from [ESP8266-HomeKit-Demo wiki](https://github.com/HomeACcessoryKid/ESP8266-HomeKit-Demo/wiki) 


=====================
#### wolfSSL

Included \([src](https://github.com/HomeACcessoryKid/ESP8266-HomeKit/tree/master/hkc/wolfcrypt),[hdr](https://github.com/HomeACcessoryKid/ESP8266-HomeKit/tree/master/hkc/include/wolfssl)\) is a subsection of the [wolfSSL 3.9.8](https://github.com/wolfSSL/wolfssl/releases/tag/v3.9.8) distribution for convenience.  
We had to change 3 files which will be documented below the file tree.  
Please download your own copy and verify the equality of the files (*.0 is original)  
Note that additional src files should be removed to prevent excess irom size.

```
.
└── wolfcrypt
    ├── COPYING
    ├── LICENSING
    ├── Makefile
    ├── include
    │   └── wolfssl
    │       ├── ssl.h
    │       ├── version.h
    │       └── wolfcrypt
    │           ├── arc4.h
    │           ├── asn.h
    │           ├── asn_public.h
    │           ├── chacha.h
    │           ├── chacha20_poly1305.h
    │           ├── curve25519.h
    │           ├── ed25519.h
    │           ├── error-crypt.h
    │           ├── fe_operations.h
    │           ├── ge_operations.h
    │           ├── hash.h
    │           ├── hmac.h
    │           ├── integer.h
    │           ├── logging.h
    │           ├── memory.h
    │           ├── misc.h
    │           ├── mpi_class.h
    │           ├── mpi_superclass.h
    │           ├── poly1305.h
    │           ├── random.h
    │           ├── rsa.h
    │           ├── settings.h
    │           ├── settings.h.0
    │           ├── sha.h
    │           ├── sha256.h
    │           ├── sha512.h
    │           ├── srp.h
    │           ├── types.h
    │           ├── visibility.h
    │           └── wc_port.h
    └── src
        ├── Makefile
        ├── chacha.c
        ├── chacha20_poly1305.c
        ├── curve25519.c
        ├── ed25519.c
        ├── fe_operations.c
        ├── ge_operations.c
        ├── ge_operations.c.0
        ├── hash.c
        ├── hmac.c
        ├── integer.c
        ├── misc.c
        ├── misc.c.0
        ├── poly1305.c
        ├── random.c
        ├── sha256.c
        ├── sha512.c
        └── srp.c
```
```diff

$ diff ESP8266-HomeKit/wolfcrypt/src/ge_operations.c.0 ESP8266-HomeKit/wolfcrypt/src/ge_operations.c 
770c770
< static ge_precomp base[32][8] = {
---
> static ge_precomp ICACHE_RODATA_ATTR base[32][8] = {
2225c2225
< static ge_precomp Bi[8] = {
---
> static ge_precomp ICACHE_RODATA_ATTR Bi[8] = {

$ diff ESP8266-HomeKit/wolfcrypt/src/misc.c.0 ESP8266-HomeKit/wolfcrypt/src/misc.c 
48,50c48,50
< #if !defined(WOLFSSL_MISC_INCLUDED) && !defined(NO_INLINE)
<     #error misc.c does not need to be compiled when not defined NO_INLINE
< #endif
---
> // #if !defined(WOLFSSL_MISC_INCLUDED) && !defined(NO_INLINE)
> //     #error misc.c does not need to be compiled when not defined NO_INLINE
> // #endif


$ diff include/wolfssl/wolfcrypt/settings.h.0 include/wolfssl/wolfcrypt/settings.h 
33a34,35
> #define WOLFSSL_USER_SETTINGS
> 
```