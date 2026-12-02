## GPIO Polling and an External Interrupt without CMSIS

The goal is to rebuild the [GPIO polling project](https://github.com/MythiliSivasubramanian/Projects_STM32/blob/main/Interrupts_NVIC/Polling/STM32F407_GPIO_Polling/Src/main.c) and [external interrupt project](https://github.com/MythiliSivasubramanian/Projects_STM32/blob/main/Interrupts_NVIC/External_interrupt/Src/main.c) from scratch and understand what CMSIS does behind the scenes.

Practical explanations: [GPIO polling and external interrupt practicals](02_STM32F407_Interrupt_Practicals.md)

**Objective**

When I press the user button B1, the on-board green LED should turn on. When I release the button, the LED should turn off.

- Experiment 1: Use polling.
- Experiment 2: Use an external interrupt.

The goal is to implement both experiments without CMSIS. In this context, that means defining the peripheral register addresses and access structure myself instead of using CMSIS device headers and definitions. The startup code and linker setup are still needed to start the program.

Input: User button B1 connected to PA0.
Output: On-board green LED LD4 connected to PD12.

First, I need to find the base addresses of the input and output ports. The STM32F407VG has a 32-bit ARM Cortex-M4 processor. The processor accesses memory and peripheral registers using addresses. In CMSIS code, an expression such as `GPIOA -> MODER` uses a pointer definition to access a specific address. Where does that address come from? The STM32F407 memory map defines the address ranges assigned to different hardware regions.

**Screenshots: Memory Map:**
Source: Reference Manual - RM0090 Rev 21 

![alt text](<../screenshots/Memory map_1.png>) 
![alt text](<../screenshots/Memory map_2.png>) ![alt text](<../screenshots/Memory map_3.png>) ![alt text](<../screenshots/Memory map_4.png>) ![alt text](<../screenshots/Memory map_5.png>)

The address space includes:
- Flash memory — stores program.
- SRAM — stores variables and runtime data.
- Peripheral memory — contains hardware control and status registers.
- System memory — contains the system bootloader and related regions.

Peripheral registers are memory-mapped. The CPU communicates with hardware by reading from and writing to specific addresses. For example, `GPIOD -> ODR |= (1U << 12);` accesses the GPIOD output data register (ODR) and sets bit 12. This expression depends on a definition that maps `GPIOD` and `ODR` to their addresses; the name `GPIOD` itself is not understood by the processor.

The important address regions of  STM32F407VG :

|Memory region|Base address |
|-------------|-------------|
|Flash memory|	0x08000000|
|SRAM1	|0x20000000|
|SRAM2	|0x2001C000|
|Peripheral region	|0x40000000|
|AHB1 peripherals	|0x40020000|
|APB1 peripherals	|0x40000000|
|APB2 peripherals	|0x40010000|

AHB1, APB1, APB2 peripherals are bus peripheral-region base addresses, not the individual base addresses of every peripheral on those buses.

The peripheral region starts at 0x40000000. Different peripherals occupy different address ranges within it. For example:
- GPIOA, GPIOD and RCC are on the AHB1 bus.
- SYSCFG is on APB2.
- AHB1 peripheral region starts at 0x40020000.
- GPIOA starts at 0x40020000.
- GPIOD starts at 0x40020C00.
- RCC has its own peripheral base address within the AHB1 region.

## Finding GPIOA's base address

For this experiment, I need the base addresses of input port A and output port D. To read input pin PA0, I need the address of GPIOA's IDR. To control output pin PD12, I need the address of GPIOD's ODR.

From the STM32F407 memory map, GPIOA's base address is 0x40020000 and GPIOD's base address is 0x40020C00. These are the starting addresses of the GPIOA and GPIOD register blocks. To find a register such as GPIOA's ODR, I add that register's offset to the port base address. The GPIO register offsets include:

![alt text](<../screenshots/GPIO register map_1.png>) ![alt text](<../screenshots/GPIO register map_2.png>)


|Register	|Offset|
|-----------|------|
|MODER	|0x00|
|OTYPER	|0x04|
|OSPEEDR	|0x08|
|PUPDR	|0x0C|
|IDR	|0x10|
|ODR	|0x14|
|BSRR	|0x18|

Every GPIO port has the same register layout, but a different base address.

For example, GPIOA's base address is 0x40020000 and the IDR offset is 0x10. So:
 ```text
GPIOA IDR address = GPIOA base address + IDR offset
                  = 0x40020000 + 0x10
                  = 0x40020010
```
  
The address of GPIOD's ODR is its base address plus the ODR offset: `0x40020C00 + 0x14 = 0x40020C14`.

Every GPIO port has the same register layout but a different base address, so I can define one C structure and use it for GPIOA, GPIOB, GPIOD, and the other ports. The offset of a particular register is the same for every GPIO port. Thats why same offset works for GPIOA and GPIOD and other ports. The CMSIS device header provides definitions for the peripheral register layout and pointers to the peripheral base addresses. I will recreate these definitions myself later.


### Working with Hexadecimal:
Hexadecimal is base 16. In decimal, digits 0 to 9 are used and its base is 10. But in hexadecimal, the digits 0 1 2 3 4 5 6 7 8 9 A B C D E F are used. 

Decimal and Hex equivalents,

|Hex	|Decimal|
|-------|-------|
|A	|10|
|B	|11|
|C	|12|
|D	|13|
|E	|14|
|F	|15|

After F, I carry over to the next position, just as after 9 in decimal. For example:
```text 
0x0F + 0x01 = 0x10

ie,
0x0F = 15 (decimal)
0x01 =  1 (decimal)

0x0F + 0x01 = 0x10

0x10 = 1 × 16 + 0 = 16 (decimal)

```

**Adding hexadecimal addresses:**
GPIOA base address: 0x40020000 
ODR offset:     0x14
```text
  0x4002 0000
+ 0x0000 0014
------------
  0x4002 0014
```
The hexadecimal digits are aligned from the right, just as in decimal addition.

**With Carry:**
For example, consider `0x4002000F + 0x01`. The last digit is F (15). Adding 1 gives 16, which is `0x10`, so the carry moves into the next hexadecimal position:
```text
0x4002 000F
+         1
-----------
0x4002 0010
```
***STM32 addresses:***
Each hexadecimal digit represents 4 bits.

Therefore:
- 0x10 = 16 bytes
- 0x14 = 20 bytes
- 0x18 = 24 bytes
- 0x400 = 1024 bytes
This is useful because GPIO peripheral blocks are spaced at 0x400-byte intervals. For example, GPIOA starts at `0x40020000` and GPIOB at `0x40020400`.

