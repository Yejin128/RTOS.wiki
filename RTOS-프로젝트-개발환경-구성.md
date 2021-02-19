# RTOS 프로젝트 개발환경 구성

**1.크로스 컴파일러 설치 / 설치 확인**

임베디드 시스템에서 동작하는 펌웨어를 만들려면 해당 임베디드 시스템에 맞는 컴파일러를 써야 합니다. 우리는 ARM이라는 임베디드 시스템 위에서 동작하는 RTOS를 개발할 것이므로 ARM용 컴파일러가 필요합니다. 그러나, 현재 우리가 컴퓨터 위에서 윈도우나 리눅스으로 개발할 때에 사용하는 컴파일러는 X86 컴파일러 입니다. 따라서 X86 위에서 ARM 컴파일을 할 수 있게 해주는 크로스 컴파일러(cross-compiler)를 따로 설치해서 컴파일해야 합니다.

```bash
sudo apt-get install gcc-arm-none-eabi
```

```bash
arm-none-eabi-gcc
```





**2.디버거 설치 / 설치 확인**

RTOS의 만든다는 것은 운영체제(펌웨어)의 처음부터 개발해야 되는 의미입니다. 따라서, 우리가 흔히 사용하는 `printf` 도 직접 만들어야 됩니다.  그러면, 맨 처음 개발할때에 제대로 동작하는지 `printf` 없이 어떻게 확인해야 할까요?  바로 디버거를 사용하는 것입니다. 디버거를 통해 현재 실행되고 있는 코드의 위치, 레지스터 정보 등을 알 수 있습니다.



```bash
sudo apt-get install gdb-multiarch
```

```bash
gdb-multiarch
```





**3.QEMU 설치 / 설치 확인**

QEMU는 다양한 아키텍쳐 (ARM, X86)의 보드(머신)을 가상으로 사용할 수 있는 에뮬레이터입니다.

Renesas-M3/H3, Tx2 그리고 Raspberry Pi 등의 ARM 보드 위에서 직접 개발해볼 수 있지만, 프로젝트에서 쉽고 빠르게 개발할 수 있도록 QEMU 에뮬레이터를 사용합니다.

```bash
sudo apt-get install qemu-system-arm
```

```bash
qemu-system-arm --version
```

