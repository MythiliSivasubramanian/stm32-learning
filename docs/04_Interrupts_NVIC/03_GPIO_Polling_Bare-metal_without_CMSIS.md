## GPIO Polling and an External Interrupt without CMSIS

The goal is to rebuild the [GPIO polling project](https://github.com/MythiliSivasubramanian/Projects_STM32/blob/main/Interrupts_NVIC/Polling/STM32F407_GPIO_Polling/Src/main.c) and [external interrupt project](https://github.com/MythiliSivasubramanian/Projects_STM32/blob/main/Interrupts_NVIC/External_interrupt/Src/main.c) from scratch and understand what CMSIS does behind the scenes.

Practical explanations: [GPIO polling and external interrupt practicals](02_STM32F407_Interrupt_Practicals.md)

### 1. Objective:

When I press the user button B1, the on-board green LED should turn on. When I release the button, the LED should turn off.

- Experiment 1: Use polling.
- Experiment 2: Use an external interrupt.

The goal is to implement both experiments without CMSIS. In this context, that means defining the peripheral register addresses and access structure myself instead of using CMSIS device headers and definitions. The startup code and linker setup are still needed to start the program.

Input: User button B1 connected to PA0.
Output: On-board green LED LD4 connected to PD12.

### 2. Prerequisite Concepts:

Before implementing GPIO polling and external interrupts without CMSIS, I need to understand a few supporting concepts. These concepts will help me understand how the processor accesses peripheral registers and how C can be used to access hardware directly .  I will maintain separate Markdown notes for these topics and link them here so that the learning path remains organized.

|Topic      |   Link |
|-----------| --------| 
| Number Systems and conversions |  [Number Systems and Conversions](https://github.com/MythiliSivasubramanian/embedded_systems_foundations/blob/main/01_Fundamentals/07_Conversions.md) | 
| Pointers in C | [Pointers in C](https://github.com/MythiliSivasubramanian/embedded-c-deep-dive/blob/main/05_Pointers/001_Pointers.md)
|volatile Keyword | [Volatile in C](https://github.com/MythiliSivasubramanian/embedded-c-deep-dive/blob/main/11_Volatile/01_Volatile.md)
|  Structures in C| [Structures in C](https://github.com/MythiliSivasubramanian/embedded-c-deep-dive/blob/main/06_Structures/01_structures_fundamentals.md) |
| Arrays in C | [Arrays in C](https://github.com/MythiliSivasubramanian/embedded-c-deep-dive/blob/main/04_Arrays/01_Arrays_fundamentals.md) |
| Fixed-width integer types in C | [Fixed-width integer types in C](https://github.com/MythiliSivasubramanian/embedded-c-deep-dive/blob/main/12_Fixed_Width_Integer_Types/01_Fixed_Width_Integer_Types.md)

**How these concepts connect to the project:**
- Hexadecimal: Helps to understand peripheral base addresses, register offsets and calculate actual register addresses.
- Pointers: Helps to understand how C accesses memory locations and how peripheral base addresses can be represented using pointers. Pointer arithmetic helps to understand how register offsets relate to pointer addresses.
- volatile: Ensures that the compiler performs the required hardware register accesses rather than optimizing them away.

After understanding these concepts, peripheral register structure can be defined, create pointers to peripheral base addresses and implement GPIO polling and external interrupts without using CMSIS device definitions.

### 3. Understanding the STM32F407 Memory Map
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

Peripheral registers are memory-mapped. The CPU communicates with hardware by reading from and writing to specific addresses. 

For example, `GPIOD -> ODR |= (1U << 12);` accesses the GPIOD output data register (ODR) and sets bit 12. This expression depends on a definition that maps `GPIOD` and `ODR` to their addresses; the name `GPIOD` itself is not understood by the processor.

The important address regions of  STM32F407VG, 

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

### 4. Finding GPIOA and GPIOD base address:

For this experiment, I need the base addresses of input port A and output port D. To read input pin PA0, I need the address of GPIOA's IDR. To control output pin PD12, I need the address of GPIOD's ODR.

From the STM32F407 memory map, 
- GPIOA's base address is 0x40020000 and 
- GPIOD's base address is 0x40020C00. 
These are the starting addresses of the GPIOA and GPIOD register blocks. To find a register such as GPIOA's ODR, I add that register's offset to the port base address. The GPIO register offsets include:

|Register	|Offset|
|-----------|------|
|MODER	|0x00|
|OTYPER	|0x04|
|OSPEEDR	|0x08|
|PUPDR	|0x0C|
|IDR	|0x10|
|ODR	|0x14|
|BSRR	|0x18|

![alt text](<../screenshots/GPIO register map_1.png>) ![alt text](<../screenshots/GPIO register map_2.png>)

Every GPIO port has the same register layout, but a different base address.

For example, GPIOA's base address is 0x40020000 and the IDR offset is 0x10. So,

 ```text
GPIOA IDR address = GPIOA base address + IDR offset
                  = 0x40020000 + 0x10
                  = 0x40020010
```
Similarly, the address of GPIOD's ODR is,

```
GPIOD ODR address =  GPIOD base address + ODR offset
                  =  0x40020C00 + 0x14
                  = 0x40020C14
```

Every GPIO port has the same register layout but a different base address. Therefore, the same register offset can be used for GPIOA, GPIOD and other GPIO ports. This allows me to define one C structure and reuse it for different GPIO peripherals. The CMSIS device header already provides the register structure and pointers to peripheral base addresses. I will recreate these definitions myself later.

### 5. Defining GPIO register structure

As discussed above, all GPIO ports in STM32407VG has the same register layout and each register is exactly 32 bits. 

| Register	| Offset | Size    |
|-----------|--------|---------|
| MODER	    | 0x00	 | 4 bytes |
| OTYPER	| 0x04	 | 4 bytes |
| OSPEEDR	| 0x08	 | 4 bytes |
| PUPDR	    | 0x0C	 | 4 bytes |
| IDR	    | 0x10	 | 4 bytes |
| ODR	    | 0x14	 | 4 bytes |
| BSRR	    | 0x18	 | 4 bytes |
| LCKR	    | 0x1C	 | 4 bytes |
| AFR[0]	| 0x20	 | 4 bytes |
| AFR[1]	| 0x24	 | 4 bytes |

These registers of all ports are can be grouped together and represented using Structures in C.
```c
#include <stdint.h>

typedef struct
{
    volatile uint32_t MODER;       // Offset: 0x00
    volatile uint32_t OTYPER;      // Offset: 0x04
    volatile uint32_t OSPEEDR;     // Offset: 0x08
    volatile uint32_t PUPDR;       // Offset: 0x0C
    volatile uint32_t IDR;         // Offset: 0x10
    volatile uint32_t ODR;         // Offset: 0x14
    volatile uint32_t BSRR;        // Offset: 0x18
    volatile uint32_t LCKR;        // Offset: 0x1C
    volatile uint32_t AFR[2];      // Offset: 0x20 and 0x24
} GPIO_TypeDef;
```
Here,
-   uint32_t: Each GPIO register is 32 bits wide.
-   volatile: These registers are hardware registers. The compiler must respect the required volatile accesses. Each member occupies 4 bytes. Therefore, the members are placed at the following offsets.
The total structure size is- 10 registers × 4 bytes = 40 bytes = 0x28 bytes.

This structure represents the GPIO register layout. It does not itself access the hardware yet. To access the actual hardware address, need to map a pointer to the actual GPIO peripheral base address.

### 6 – Mapping GPIO base addresses to structure pointers
Aftrr defining the register layout using the structure, this structure needs to point to the actual hardware address. The actual hardware addresses of these peripherals are from Reference manual of STM32F407VG, pointers can be cfreated to point these addresses.

For this project, Port A is required as input port and Port D as output port. So creating pointer for these two ports.

#### 6.1 Creating the GPIOA pointer
```c
#define GPIOA_BASE_ADDR  0x40020000U
#define GPIOA  ((GPIO_TypeDef *)GPIOA_BASE_ADDR)
```
Here,
1. GPIOA_BASE_ADDR represents the starting address of GPIOA.
2. (GPIO_TypeDef *) converts that integer address into a pointer to GPIO_TypeDef.
3. GPIOA now points to the GPIOA register structure.

Now, for example, GPIOA -> MODER acceesses the register at 0x40020000 + 0x00 = 0x40020000 and similarly GPIO -> IDR accesses the register at 0x40020000 + 0x10 = 0x40020010. 

#### 6.2 Creating the GPIOD pointer
```c
#define GPIOD_BASE_ADDR 0x40020C00U
#define GPIOD ((GPIOD_TypeDef *)GPIOD_BASE_ADDR)
```
Now both pointers use the same structure because all GPIO ports have the same register layout. The volatile qualifier is already applied to every structure member. Therefore, accesses such as GPIOA->IDR are volatile accesses.

For example, GPIOA -> ODR |= (1U << 12); accesses 0x40020000U  + 0x14 = 0x40020014 and sets 12th bit as 1, while preserving all other bits of the register.

### 7 – RCC Register Definitions and GPIO Clock Enabling
Before accessing GPIO registers, the clocks for the corresponding GPIO peripherals needs to be enabled. STM32RCC Peripheral (Reset and Clock Control) controls the clocks supplied to peripherals such as GPIO, USART, SPI and I2C.

For GPIO polling project, below ports are required.
- GPIOA clock (User Button B1, PA0).
- GPIOD clock (Green LED, PD12).

The RCC peripheral base address is 0x40023800U. The RCC registers are located at offsets from this base address. The RCC registers are located at offsets from this base address. The register required for this project is AHB1ENR since the GPIO ports are connected to AHB1 Bus and its offset is 0x30. This register enables the clocks for AHB1 peripherals.

| Register	|  Offset	| Purpose | 
|-----------|-----------|---------| 
| AHB1ENR	| 0x30	    | Enables clocks for AHB1 peripherals | 

Therefore, RCC_AHB1ENR = 0x40023800 + 0x30 = 0x40023830. 

```c
#define RCC_BASE_ADDR  0x40023800U
#define RCC_AHB1ENR  (*(volatile uint32_t *)0x40023830U)
```
- 0x40023830U is the RCC AHB1ENR register address.
- (volatile uint32_t *) converts the address into a pointer to a volatile 32-bit register.
- * dereferences the pointer, allowing us to access the register directly.
So, RCC_AHB1ENR represents the actual hardware register.

#### 7.1 Enabling GPIO clocks
In STM32F407, the relevant AHB1ENR bits are,

| Bit	| Peripheral |
| 0	| GPIOA clock enable |
| 1	| GPIOB clock enable |
| 2	| GPIOC clock enable |
| 3	| GPIOD clock enable |

Enabling the clocks for GPIOA and GPIOD, 
```c
RCC_AHB1ENR |= (1U << 0);  // Enable GPIOA clock
RCC_AHB1ENR |= (1U << 3);  // Enable GPIOD clock
```

### 8 – GPIO Pin Configuration
The pins needs to be configured as Input and Output. We need to configure,
- PA0 as input for the User Button B1.
- PD12 as output for the Green LED LD4..
The MODE register of the respective ports needs to be configured as input mode and as output mode. Each GPIO port has a 32-bit MODER register. Each pin uses 2 bits for its mode configuration.

For each GPIO pin, MODER uses two bits,

| Configuration	| Value | 
|---------------|-------| 
| Input	| 00 | 
| General-purpose output | 	01 | 
| Alternate function | 	10 | 
| Analog | 	11 | 

PA0 uses MODER bits [1:0]. The input mode value is 00. The bits can be cleared using  GPIOA -> MODER &= ~(3U << 0);
- 3U = binary 11.
- 3U << 0 selects bits 1:0.
- ~ inverts the mask.
- &= clears bits 1:0 while preserving all other bits.

To configure the PD12 as Output mode, PD12 uses MODER bits [25:24]. The general-purpose output mode value is 01. First, clear the two bits, GPIOD -> MODER &= ~(3U << 24); Then set the lower bit of that two-bit field, GPIOD -> MODER |= (1U << 24); Together, these operations configure PD12 as output.

```c
GPIOD->MODER &= ~(3U << 24);
GPIOD->MODER |=  (1U << 24);
```
Now, PD12's MODER field [25:24] becomes 01, which selects General-purpose output mode.

### 9. Reading the button and controlling the LED:

IDR (Input data register) contains the current logic levels of the GPIO input pins.
For PA0:
- Bit 0 = 1 -> Button pressed (HIGH).
- Bit 0 = 0 -> Button released (LOW).

The bit 0 can be checked using, 
```c
if (GPIOA->IDR & (1U << 0))
{
    // Button is pressed
}
```
1. 1U << 0 creates a mask with bit 0 set.
2. & checks whether bit 0 in IDR is set.
3. If the result is nonzero, PA0 is HIGH.

**Controlling the LED using ODR:**
ODR stands for Output Data Register and it is used to control the output state of PD12. 
GPIOD->ODR |= (1U << 12); turns on the Led and GPIOD -> ODR &= ~(1U << 12); turns off the LED. 
```c
while (1)
{
    if (GPIOA -> IDR & (1U << 0))
    {
        GPIOD -> ODR |= (1U << 12);
    }
    else
    {
        GPIOD -> ODR &= ~(1U << 12);
    }
}
```
During polling, the processor continuously checks the button state.
- Button pressed -> LED ON.
- Button released -> LED OFF.

### 10. Complete GPIO Polling Program - without CMSIS

**Objective:**

- Read the User Button B1 connected to PA0.
- Turn ON the Green LED LD4 connected to PD12 when the button is pressed.
- Turn OFF the LED when the button is released.

```c
#include <stdint.h>

/* GPIOA and GPIOD base addresses */
#define GPIOA_BASE_ADDR  0x40020000U
#define GPIOD_BASE_ADDR  0x40020C00U

/* RCC AHB1ENR register */
#define RCC_AHB1ENR      (*(volatile uint32_t *)0x40023830U)

/* GPIO register structure */
typedef struct
{
    volatile uint32_t MODER;
    volatile uint32_t OTYPER;
    volatile uint32_t OSPEEDR;
    volatile uint32_t PUPDR;
    volatile uint32_t IDR;
    volatile uint32_t ODR;
    volatile uint32_t BSRR;
    volatile uint32_t LCKR;
    volatile uint32_t AFR[2];
} GPIO_TypeDef;

/* GPIO peripheral pointers */
#define GPIOA  ((GPIO_TypeDef *)GPIOA_BASE_ADDR)
#define GPIOD  ((GPIO_TypeDef *)GPIOD_BASE_ADDR)

int main(void)
{
    /* Enable GPIOA and GPIOD clocks */
    RCC_AHB1ENR |= (1U << 0);
    RCC_AHB1ENR |= (1U << 3);

    /* Configure PA0 as input */
    GPIOA -> MODER &= ~(3U << 0);

    /* Configure PD12 as output */
    GPIOD -> MODER &= ~(3U << 24);
    GPIOD -> MODER |=  (1U << 24);

    while (1)
    {
        /* Check if button is pressed */
        if (GPIOA -> IDR & (1U << 0))
        {
            /* Turn ON LED */
            GPIOD -> ODR |= (1U << 12);
        }
        else
        {
            /* Turn OFF LED */
            GPIOD -> ODR &= ~(1U << 12);
        }
    }
}
```

**Working:**

1. Enable GPIOA and GPIOD peripheral clocks through RCC.
2. Configure PA0 as input.
3. Configure PD12 as output.
4. Continuously read PA0 using IDR.
5. If PA0 is HIGH, set PD12 through ODR.
6. If PA0 is LOW, clear PD12 through ODR.

This implements GPIO polling without using CMSIS.
**Screenshot : Complete main.c source code**

![alt text](<../screenshots/Complete main.c source code.png>) 
![alt text](<../screenshots/Complete main.c source code_1.png>)

**Screenshot - Successful build**

![alt text](../screenshots/Successfulbuild.png)

**Screenshot :LED OFF – button released**

![alt text](<../screenshots/LED OFF – button released.png>) 

**Screenshot :LED ON – button pressed**

![alt text](<../screenshots/LED ON- Button Pressed.jpg>)

