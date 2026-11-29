# Lab 02 report

- Student name: Авраменко Станіслав Євгенович, гр. ДК-31
- GitHub username: stas1904

Replace each placeholder with your own command output. Run HOST build commands
from this lab directory and BBB module commands from `/home/debian/labs/lab02`.
Keep the complete `vermagic`, not only its release prefix.

## Prerequisites and module metadata

### BBB: `uname -r`

```text
6.12.96-bone64
```

### HOST: `cat ~/bbb-workspace/kernel/bb-kernel/KERNEL/include/config/kernel.release`

```text
6.12.96-bone64
```

### HOST: `file lab02_hello.ko`

```text
lab02_hello.ko: ELF 32-bit LSB relocatable, ARM, EABI5 version 1 (SYSV), BuildID[sha1]=e5f70e56485a7bace720565756c4c2e8ff6e20b8, not stripped
```

### HOST: `modinfo lab02_hello.ko | grep vermagic`

```text
vermagic:       6.12.96-bone64 preempt mod_unload ARMv7 thumb2 p2v8 
```

Explain why the full kernel releases must match and whether yours match:

Модуль виконується всередині ядра та використовує його структури даних і функції, які залежать від версії та конфігурації. Тому ядро приймає лише модуль, зібраний для того самого релізу. У моєму випадку рядки на HOST і на BBB повністю збігаються (`6.12.96-bone64`), `vermagic` починається з того самого релізу, і модуль завантажився без помилок.

## Load, inspect, and unload on BBB

### `sudo insmod ./lab02_hello.ko name=Student` and `sudo dmesg | tail -20`

```text
$ sudo insmod ./lab02_hello.ko name=Student
$ sudo dmesg | tail -20
[  116.798246] lab02_hello: loading out-of-tree module taints kernel.
[  116.805328] hello_module: Hello, Student, from kernel space on BBB!
```

### `lsmod | grep lab02_hello`

```text
lab02_hello            12288  0
```

### `sudo rmmod lab02_hello` and `sudo dmesg | tail -20`

```text
$ sudo rmmod lab02_hello
$ sudo dmesg | tail -20
[  116.798246] lab02_hello: loading out-of-tree module taints kernel.
[  116.805328] hello_module: Hello, Student, from kernel space on BBB!
[  117.012216] hello_module: Goodbye from kernel space on BBB!
$ lsmod | grep lab02_hello || echo 'module unloaded'
module unloaded
```

## Parameter tests on BBB

After implementing the student tasks, rebuild, check metadata, and copy the
module again. Unload after every successful load before testing another case.
For each case record the command, result, and relevant `dmesg` output. Capture
`echo $?` immediately after `insmod` to record its exit status.

### Valid name: `name=YourName`

```text
$ sudo insmod ./lab02_hello.ko name=Stanislav
$ echo $?
0
$ sudo dmesg
[  117.134923] hello_module: Hello, Stanislav, from kernel space on BBB!
$ sudo rmmod lab02_hello
$ sudo dmesg | tail -1
[  117.278927] hello_module: Goodbye from kernel space on BBB!
```

### Invalid empty name: `name=` (must return `-EINVAL`)

```text
$ sudo insmod ./lab02_hello.ko name=
insmod: ERROR: could not insert module ./lab02_hello.ko: Invalid parameters
$ echo $?
1
$ sudo dmesg
[  117.364620] hello_module: name must not be empty
```

### Valid count: test `count=1` and `count=10`

```text
$ sudo insmod ./lab02_hello.ko count=1
$ echo $?
0
$ sudo dmesg
[  117.536023] hello_module: Hello, Student, from kernel space on BBB!
$ sudo rmmod lab02_hello
$ sudo dmesg | tail -1
[  117.678034] hello_module: Goodbye from kernel space on BBB!
# Кількість привітань: 1

$ sudo insmod ./lab02_hello.ko count=10
$ echo $?
0
$ sudo dmesg
[  117.763527] hello_module: Hello, Student, from kernel space on BBB!
[  117.770046] hello_module: Hello, Student, from kernel space on BBB!
[  117.777543] hello_module: Hello, Student, from kernel space on BBB!
[  117.784344] hello_module: Hello, Student, from kernel space on BBB!
[  117.791071] hello_module: Hello, Student, from kernel space on BBB!
[  117.798070] hello_module: Hello, Student, from kernel space on BBB!
[  117.804929] hello_module: Hello, Student, from kernel space on BBB!
[  117.811656] hello_module: Hello, Student, from kernel space on BBB!
[  117.818357] hello_module: Hello, Student, from kernel space on BBB!
[  117.825064] hello_module: Hello, Student, from kernel space on BBB!
$ sudo rmmod lab02_hello
$ sudo dmesg | tail -1
[  117.967511] hello_module: Goodbye from kernel space on BBB!
# Кількість привітань: 10
```

### Invalid count: test `count=0` and `count=11` (must return `-EINVAL`)

```text
$ sudo insmod ./lab02_hello.ko count=0
insmod: ERROR: could not insert module ./lab02_hello.ko: Invalid parameters
$ echo $?
1
$ sudo dmesg
[  118.052180] hello_module: count must be in range 1..10, got 0

$ sudo insmod ./lab02_hello.ko count=11
insmod: ERROR: could not insert module ./lab02_hello.ko: Invalid parameters
$ echo $?
1
$ sudo dmesg
[  118.224064] hello_module: count must be in range 1..10, got 11
```

## Questions

1. Why does a kernel module not have `main()`?

   Модуль ядра не є окремою програмою і не створює власного процесу: його код приєднується до вже запущеного ядра. Замість `main()` модуль реєструє функції ініціалізації та очищення, які ядро викликає під час `insmod` і `rmmod`.

2. What does `module_init()` do?

   `module_init()` це макрос, який вказує ядру функцію, що виконується під час завантаження модуля (тут `hello_init`). Якщо вона повертає 0, модуль завантажено, а від’ємний код помилки скасовує завантаження.

3. What does `vermagic` show?

   `vermagic` показує, для якого ядра зібрано модуль: реліз `6.12.96-bone64` та параметри збірки `preempt` (витісняюче ядро), `mod_unload` (дозволено вивантаження модулів), `ARMv7`, `thumb2` (набір команд) і `p2v8` (виправлення адрес під час завантаження для перетворення фізичних адрес у віртуальні).

4. Why can `insmod` fail with `invalid module format`?

   Тому, що модуль не відповідає запущеному ядру: інший реліз або параметри в `vermagic`, інша архітектура процесора чи несумісні версії символів. Причину видно в `dmesg`. Модуль треба перезібрати з відповідним деревом ядра тим самим компілятором і не завантажувати примусово.

5. What does the `name` parameter do, and what do its permissions `0444` mean?

   `name` це рядковий параметр (`charp`), значення якого підставляється в привітання. Він задається під час завантаження (`insmod lab02_hello.ko name=Stanislav`), типове значення `Student`, порожній рядок відхиляється з кодом `-EINVAL`. Права `0444` означають, що файл `/sys/module/lab02_hello/parameters/name` доступний власнику, групі та іншим лише для читання.

## Виконане завдання та особливості

Зміни в `src/hello.c`:

- у `MODULE_AUTHOR` вказано моє ім'я;
- додано параметр `count` типу `uint` (типове значення 1) з перевіркою діапазону від 1 до 10, привітання друкується `count` разів;
- для порожнього `name` та неправильного `count` модуль пише причину через `pr_err` і повертає `-EINVAL`; `insmod` показує це як `Invalid parameters` зі статусом 1;
- відступи замінено на табуляцію та додано рядок SPDX відповідно до стилю коду ядра (`checkpatch.pl` не знаходить зауважень).

`Makefile` не змінювався. Модуль зібрано у віртуальній машині Ubuntu 22.04 (aarch64) компілятором `arm-linux-gnueabi-gcc` 14.3.0, тим самим, що й дерево ядра. Команди на BBB виконано скриптом від імені root, у звіті показано відповідні команди з `sudo`; з виводу `dmesg` залишено рядки, що стосуються модуля.

### BBB: параметри та метадані завантаженого модуля

```text
$ modinfo ./lab02_hello.ko
filename:       /home/debian/labs/lab02/./lab02_hello.ko
version:        1.0
description:    Lab 02 hello module for BeagleBone Black
author:         Stanislav Avramenko
license:        GPL
srcversion:     2D3633628BC778F378E7EA5
depends:        
name:           lab02_hello
vermagic:       6.12.96-bone64 preempt mod_unload ARMv7 thumb2 p2v8 
parm:           name:Name printed when the module loads (charp)
parm:           count:Number of greetings to print (1..10) (uint)
$ cat /sys/module/lab02_hello/parameters/name
Student
$ cat /sys/module/lab02_hello/parameters/count
1
$ ls -l /sys/module/lab02_hello/parameters/
total 0
-r--r--r-- 1 root root 4096 Jul 24 15:45 count
-r--r--r-- 1 root root 4096 Jul 24 15:45 name
```

Submit `src/hello.c`, `Makefile`, and this completed `report.md`. Do not commit
`.ko`, `.o`, `.mod`, `.mod.c`, `.cmd`, `Module.symvers`, or `modules.order`.
