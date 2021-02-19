# Exception vector table
0x00000000  메모리 주소는 메모리 시작 위치이다.

ARM은 전원이 켜지면 단순하게 익셉션 벡터 테이블의 시작 위치부터 읽는다. (리셋 벡터)



### 여기서 익셉션이란?

주변장치 등에서 발생한 신호를 처리하기 위해 순차적으로 진행되던 프로그램의 수행을 끊는 것을 말한다. ARM 에서는 인터럽트를 포함한 7개의 익셉션 모드가 있다.

익셉션이 발생하면 아래에 나와있는 백터 주소로 변경하게 되는데 저것을 **익셉션 백터 테이블**이라고 합니다. 



> 다음은 익셉션 벡터 테이블의 구성이다.

| 오프셋 | 이름                  | 설명                                          |
| ------ | --------------------- | --------------------------------------------- |
| 0x00   | Reset                 | 전원이 켜지면 실행됨                          |
| 0x04   | Undefined Instruction | 잘못된 명령어를 실행했을 때                   |
| 0x08   | SVC                   | SVC 명령으로 발생시키는 익셉션                |
| 0x0C   | Prefetch Abort        | 명령어 메모리에서 명령어를 읽다가 문제가 생김 |
| 0x10   | Data Abort            | 데이터 메모리에서 데이터를 읽다가 문제가 생김 |
| 0x14   | Not used              | 사용하지 않음                                 |
| 0x18   | IRQ interrupt         | IRQ 인터럽트가 발생했을 때                    |
| 0x1C   | FIQ interrupt         | FIQ 인터럽트가 발생했을 때                    |


> 다음인 익셉션 벡터 테이블의 초기 코드입니다.

```c
#include "ARMv7AR.h"
#include "MemoryMap.h"

.text
	.code 32
	
	.global vector_start
	.global vector_end

	vector_start:
		LDR PC, reset_handler_addr
		LDR PC, undef_handler_addr
		LDR PC, svc_handler_addr
		LDR PC, pftch_abt_handler_addr
		LDR PC, data_abt_handler_addr
		B .
		LDR PC, irq_handler_addr
		LDR PC, fiq_handler_addr

		reset_handler_addr:     .word reset_handler
        undef_handler_addr:     .word dummy_handler
        svc_handler_addr:       .word dummy_handler
        pftch_abt_handler_addr: .word dummy_handler
        data_abt_handler_addr:  .word dummy_handler
        irq_handler_addr:       .word dummy_handler
        fiq_handler_addr:       .word dummy_handler
	vector_end:

	reset_handler:
		LDR R0, =0x10000084
		LDR R1, [R0]

	dummy_handler:
		B .
.end
```



> 다음은 리셋 핸들러의 코드입니다.

```c
reset_handler:
        MRS r0, cpsr
        BIC r1, r0, #0x1F
        ORR r1, r1, #ARM_MODE_BIT_SVC
        MSR cpsr, r1
        LDR sp, =SVC_STACK_TOP

        MRS r0, cpsr
        BIC r1, r0, #0x1F
        ORR r1, r1, #ARM_MODE_BIT_IRQ
        MSR cpsr, r1
        LDR sp, =IRQ_STACK_TOP

        MRS r0, cpsr
        BIC r1, r0, #0x1F
        ORR r1, r1, #ARM_MODEm_BIT_FIQ
        MSR cpsr, r1
        LDR sp, =FIQ_STACK_TOP

        MRS r0, cpsr
        BIC r1, r0, #0x1F
        ORR r1, r1, #ARM_MODE_BIT_ABT
        MSR cpsr, r1
        LDR sp, =ABT_STACK_TOP

        MRS r0, cpsr
        BIC r1, r0, #0x1F
        ORR r1, r1, #ARM_MODE_BIT_UND
        MSR cpsr, r1
        LDR sp, =UND_STACK_TOP

        MRS r0, cpsr
        BIC r1, r0, #0x1F
        ORR r1, r1, #ARM_MODE_BIT_SYS
        MSR cpsr, r1
        LDR sp, =USRSYS_STACK_TOP
```

