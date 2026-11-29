# Lab 01 report

- Student name: Авраменко Станіслав Євгенович, гр. ДК-31
- GitHub username: stas1904
- Image filename: `am335x-debian-13.6-base-v6.12-armhf-2026-07-24-4gb.img.xz`
- SHA-256 (paste the checksum and state whether it matches the lab): `796777685b309328abcab3a122f426282c83fbde7f481ebe3e20829441f878a9`, збігається зі значенням із завдання.

Replace each placeholder with your own command output. Label HOST and BBB
results. Do not include passwords or private keys.

## Running Linux on BBB

### BBB: `uname -r`

```text
6.12.96-bone64
```

### BBB: `cat /etc/os-release`

```text
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
DEBIAN_VERSION_FULL=13.6
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```

### BBB: `lsblk`

```text
NAME         MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
mmcblk0      179:0    0 29.1G  0 disk 
|-mmcblk0p1  179:1    0   36M  0 part /boot/firmware
|-mmcblk0p2  179:2    0  512M  0 part [SWAP]
`-mmcblk0p3  179:3    0 28.6G  0 part /
zram0        253:0    0  241M  0 disk [SWAP]
mmcblk1      179:256  0  3.6G  0 disk 
|-mmcblk1p1  179:257  0  1.8M  0 part 
`-mmcblk1p2  179:258  0  3.6G  0 part 
mmcblk1boot0 179:512  0    2M  1 disk 
mmcblk1boot1 179:768  0    2M  1 disk 
```

### BBB: `ip addr`

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: eth0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
    link/ether 78:04:73:46:94:7d brd ff:ff:ff:ff:ff:ff
    altname end0
    altname enx78047346947d
3: usb0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 78:04:73:46:94:80 brd ff:ff:ff:ff:ff:ff
    inet 192.168.7.2/30 brd 192.168.7.3 scope global usb0
       valid_lft forever preferred_lft forever
    inet6 fe80::7a04:73ff:fe46:9480/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever
```

## First user-space program

### HOST, in this lab directory: `file build/hello`

```text
build/hello: ELF 32-bit LSB pie executable, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-armhf.so.3, BuildID[sha1]=3b2c2a3a17a8f2278ea166c96e6ca582ad1a5198, for GNU/Linux 3.2.0, not stripped
```

### BBB: `/home/debian/labs/lab01/hello`

```text
Hello from Lab 01 on BeagleBone Black!
```

## Shared kernel workspace

### HOST: `ls -lh ~/bbb-workspace/kernel/bb-kernel/deploy`

```text
total 35M
-rw-rw-r-- 1 stasavramenko stasavramenko 195K Nov 29 15:10 6.12.96-bone64-dtbs.tar.zst
-rw-rw-r-- 1 stasavramenko stasavramenko  27M Nov 29 15:10 6.12.96-bone64-modules.tar.zst
-rwxrwxr-x 1 stasavramenko stasavramenko 8.3M Nov 29 15:10 6.12.96-bone64.zImage
-rw-rw-r-- 1 stasavramenko stasavramenko 206K Nov 29 15:10 config-6.12.96-bone64
```

### HOST: `cat ~/bbb-workspace/kernel/bb-kernel/KERNEL/include/config/kernel.release`

```text
6.12.96-bone64
```

Do the full HOST and BBB kernel-release strings match exactly?

Так, повні рядки збігаються: на HOST і на BBB `6.12.96-bone64`.

Why must Lab 02 use a matching kernel tree?

Модуль ядра виконується всередині ядра і звертається до його внутрішніх функцій та структур даних, які не є стабільними між версіями та конфігураціями. Тому його треба збирати за заголовками, файлом `.config` та `Module.symvers` саме того ядра, яке працює на платі. У модуль записується рядок `vermagic` з повним номером релізу та основними параметрами збірки. Якщо він не відповідає ядру, `insmod` відхиляє модуль з помилкою `invalid module format`, а примусове завантаження невідповідного модуля може призвести до аварійної зупинки системи.

## Особливості виконання

IP-адреса BBB в USB-мережі: `192.168.7.2`, адреса комп'ютера: `192.168.7.1`.

### BBB: `uname -a`

```text
Linux BeagleBone 6.12.96-bone64 #1 PREEMPT Tue Jul 21 20:30:16 UTC 2026 armv7l GNU/Linux
```

Відмінності від порядку, описаного в завданні:

- Комп'ютер: MacBook (Apple Silicon). Як HOST для збірки використано віртуальну машину Lima з Ubuntu 22.04 (aarch64). Усі виводи з позначкою HOST отримано в ній.
- Образ записано на microSD командою `dd` у macOS. Після запису картку порівняно з образом посекторно: розділи swap і Linux та область поза розділами збігаються повністю. У розділі BOOT відрізняються 6 секторів, оскільки macOS створює там службові файли.
- Користувача `debian` і пароль задано у файлі `sysconf.txt` перед першим запуском.
- Послідовну консоль підключено через USB-UART PL2303 (роз'єм J1, 115200 8N1). Замість `minicom` журнал завантаження записано власним скриптом на Python.
- З microSD плата завантажується, якщо утримувати кнопку S2 під час подачі живлення після повного вимкнення. Без цього запускається стара система з eMMC (ядро 4.19).
- `scp` та `ssh` виконано з macOS за SSH-ключем. Виконуваний файл `hello`, зібраний у віртуальній машині, перед цим скопійовано на комп'ютер.
- `bb-kernel` переключено на тег `6.12.96-bone64`, а не на останній коміт гілки `am33x-v6.12` (на момент виконання `6.12.116-bone74`). Версію ядра визначено з каталогу `/boot` образу до першого запуску плати.
- Вихідний код Linux взято з архіву `linux-6.12.96.tar.xz` з kernel.org (контрольну суму SHA-256 звірено з офіційною) замість повного клонування репозиторію. З нього створено локальний git-репозиторій з анотованим тегом `v6.12.96`.
- Для хоста aarch64 у `bb-kernel` внесено локальні зміни: у `system.sh` задано `CC` з повним шляхом і префіксом `arm-linux-gnueabi-`, `AUTO_BUILD=1` (замість ручного виходу з `menuconfig` із збереженням) та `LINUX_GIT`; у `scripts/gcc.sh` вимкнено завантаження компілятора для x86_64.
- Ядро зібрано компілятором `arm-linux-gnueabi-gcc` 14.3.0 з kernel.org (збірка для хоста aarch64, контрольну суму SHA-256 звірено з офіційною), розміщеним у `bb-kernel/dl`. Програму `hello` зібрано компілятором Ubuntu `arm-linux-gnueabihf-gcc` 11.4.0.

Submit this completed report with `src/hello.c` and `Makefile`. Do not commit
images, executables, toolchains, kernel sources, or build artifacts.
