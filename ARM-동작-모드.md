# 동작 모드

ARM 에는 익셉션과 관련하여 동작 모드 (operating mode) 라는 개념이 있습니다.

동작 모드는 2가지 모드로 구성되어있습니다.

1. 특정 익셉션이 특정 동작 모드에 연결되있는 경우
2. 익셉션과 상관없이 존재하는 경우

또한 동작모드는 모두 7개입니다.

| 동작모드            |      |
| :------------------ | ---- |
| User 모드           | USR  |
| Fast Interrupt 모드 | FIQ  |
| Interrupt 모드      | IRQ  |
| Supervisor 모드     | SVC  |
| Abort 모드          | ABT  |
| System 모드         | SYS  |
| Undefined 모드      | UND  |

각 동작 모드에 따라 ARM은 각기 다른 레지스터를 가지고 있기도 하고, 동작 모드들이 같은 레지스터를 공유하고 있습니다.