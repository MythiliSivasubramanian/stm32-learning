## 01_Interrupts_NVIC_practicals (STM32F407_Interrupt_Practicals)

Recording actual register-level experiments, C code, debugger observations and screenshots all without HAL. 

Before doing any practical experiments, to understand the basic terms of circuit diagrams, file [01_Basic_Electrical_Concepts](../01_Fundamentals/01_Basic_Electrical_Concepts/01_Basic_Electrical_Concepts.md) would be helpful.

### Related STM32CubeIDE Project
The actual STM32CubeIDE project, including the register-level GPIO polling implementation, is available here:
[STM32F407 GPIO polling project](https://github.com/MythiliSivasubramanian/Projects_STM32/blob/main/Interrupts_NVIC/Polling/STM32F407_GPIO_Polling/Src/main.c)

### Goal:
Create an external interrupt when the User Button B1 is pressed. When B1 is pressed, the onboard LED should light up.


**Board:** STM32F407G-DISC1
**Language:** C
**Approach:** Bare-metal, register-level programming, without HAL and No LL


Before using interrupts, will make the onboard LED respond to the USER button using polling because a working baseline is required. This helps to verify that the GPIO input and output are configured correctly before introducing interrupts.

### Project 1: 
#### GPIO Polling

First experiment :
-   Read the USER button using GPIO input.
-   Control the Onboard Green LED using GPIO output.
-   Use polling to check whether the button is pressed.

Once this works, polling will be replaced with an external interrupt.

**Hardware mapping:** STM32F407G-DISC1 User Manual, DocID022256 Rev 6.

|Component	| STM32 pin |
|-----------|-----------|
|B1 USER button	| PA0 |
|LED4 Green	| PD12 |
|LED3 Orange	| PD13 |
|LED5 Red	 | PD14 |
|LED6 Blue	| PD15 |

**Understanding the signal path:**

Input is the USER button B1, which is connected to PA0.
Output is the onboard green LED4, which is connected to PD12.

The basic signal path is, 
```text
B1 button -> PA0 (GPIO input) -> C program checks the input -> PD12 (GPIO output) Green LED ON
```
Before reading the button or controlling the LED, the respective GPIO peripherals(both input and output) needs to be configured.

### 1. Configure GPIOA — USER button input

#### 1. 1. Enable the GPIOA peripheral clock

The user Button B1 is connected to PA0. i.e, GPIO Port A, Pin 0 is connected to the User Button B1. So the Clock for this Port (GPIOA) needs to be enabled. The STM32F407 has a clock-control peripheral called RCC (Reset and Clock Control). GPIO peripherals need their clocks enabled before acccessing thier registers. This is done using the register ***RCC_AHB1ENR: Reset and Clock Control – AHB1 Peripheral Clock Enable Register.***

-   RCC — Reset and Clock Control.
-   AHB1 — Advanced High-performance Bus 1.
-   EN — Enable.
-   R — Register.

GPIOA, GPIOB, GPIOC, GPIOD and several other peripherals are connected to the AHB1 bus. For GPIOA, bit 0 of RCC_AHB1ENR controls its peripheral clock.

![alt text](../screenshots/RCC_AHB1ENR.png)
![alt text](../screenshots/RCC_AHB1ENR_PortA.png)

Therefore, we need to set bit 0 without changing the other register bits. ```c RCC->AHB1ENR |= (1U << 0);``` Detailed explanation of bitwise operations: [Mastering bitwise](https://github.com/MythiliSivasubramanian/embedded_systems_foundations/blob/sub/02_C_for_Embedded/03_mastering_bitwise.md).

#### 1.2 Configure PA0 as input

After enabling the GPIOA clock, we need to configure PA0 as an input. The GPIOA_MODER register, also called the GPIO Port Mode Register is used to set this port as Input. 

#### Understanding GPIO MODER:

![alt text](../screenshots/GPIO_MODE.png)

The GPIO mode is configured using the GPIOA_MODER register. Each GPIO pin uses two bits in MODER. STM32F407 GPIO ports have 16 pins, numbered PD0 to PD15. And each pin uses two bits in MODER. Therefore, the GPIOD MODER register has 32 bits, 16 pins × 2 bits = 32 bits. Each pin supports four possible modes:

|Bits|	Mode|
|-----|-----|
|00	|Input|
|01	|General-purpose output|
|10	|Alternate function|
|11 |	Analog|

PA0 is controlled by bits 1 and 0 of GPIOA_MODER. To configure PA0 as an input, these two bits (bit 1 and bit 0) must be 00. We can clear both bits using ```c GPIOA->MODER &= ~(3U << 0);``` This ensures that bits 1 and 0 are both zero, without changing the other pin configurations.

**Result:**

PA0 MODER bits = 00
PA0 is configured as an input.

### 2. Configure GPIOD — Green LED output:
The Onboard Green LED is connected to PD12. 

#### 2.1 Enable the GPIOD peripheral clock
GPIOD is also connected to the AHB1 bus. Enable the GPIOD peripheral clock of GPIOD by using bit shifting in c.  We can enable the GPIO Port D by updating the respective bit (bit 3) of RCC_AHB1EN, since GPIOD is also connected to the AHB1 bus. Bit 3 of RCC_AHB1ENR controls the GPIOD peripheral clock. I.e Basically we want the bit 3 of this register RCC_AHB1EN to be set to 1, without changing the other bits of the register. In main.c,  eventually written as : `RCC->AHB1ENR |= (1U << 3);`. 
Detailed explanation in [Mastering bitwise](https://github.com/MythiliSivasubramanian/embedded_systems_foundations/blob/sub/02_C_for_Embedded/03_mastering_bitwise.md).

Understanding the bitwise operation:

 Let's break down the operation: RCC->AHB1ENR |= (1U << 3);
- 1U << 3 creates a bit mask with only bit 3 set. 
- |= performs a bitwise OR and writes the result back.
- Existing bits remain unchanged; bit 3 becomes 1.
Practical result: The GPIOD peripheral clock is enabled.

We use |= instead of simply writing RCC->AHB1ENR = (1U << 3);, because 
-   |= sets the selected bit to 1 while preserving the other bits of the register RCC->AHB1ENR
-   = clears the entire register bits and only sets bit 3 as 1. This affects the other bits, which has various other functionalities. 

So, after this instruction, ```c RCC->AHB1ENR |= (1U << 3);```, bit 3 of RCC_AHB1ENR is set (GPIOD clock enabled). 

#### 2.2 Configure PD12 as an output:

Enabling the peripheral clock does not automatically make PD12 an output. Need to configure the GPIO pin using the Mode Register ```GPIOD_MODER```. The relevant register is MODER (GPIO Port Mode Register).

![alt text](../screenshots/1.png)

**Understanding GPIO MODER:**
As discussued above "Understanding GPIO MODER", PD12 uses bits 24 and 25 of GPIOD_MODER.

Therefore, GPIOD's MODER register has 32 bits: 16 * 2 = 32 bits. Each GPIO pin uses 2 bits in MODER. Since each pin uses two bits, so for PD12, 2 * 12 = 24. So bit 24 and bit 25 of GPIOD_MODER corresponds to PD12. Therefore:
- Bit 24 = 1
- Bit 25 = 0
Together: 01 -> General-purpose output mode.

Basically,
-   We want to configure PD12 as an output. PD12 is controlled by bits 24 and 25 of GPIOD_MODER.
-   And we need those two bits to become 01.

The binary representation of decimal 3 is ```0000 0011``` The two rightmost bits are both 1. Binary 11 gives us two adjacent bits set to 1. Need a mask that targets exactly two bits: bit 24 and bit 25. So, shift 3U left by 24 positions: ```c (3U << 24)```.

The result could be:
bit 24 : 1
bit 25 : 1
All other bits : 0

Here, 3U is used instead of 1U, since 1U contains only one set bit. But two set bits are required in mask to target both PD12 mode bits. Next is that these both bits should become zero without affecting any other bits. Bitwise AND (&) with a negated mask (~). ```GPIOD->MODER &= ~(3U << 24);```  

~(3U << 24) creates a mask where:
- Bits 24 and 25 are 0.
- All other bits are 1.

**Clear both mode bits:**

Then we use bitwise AND (&) to clear only those two bits in the register. Desired mode for PD12 is 01. First, clear both bits:
```c GPIOD->MODER &= ~(3U << 24);``` 

**Set PD12 to output mode*:**
Our desired mode is 01.
Then set bit 24 ```c GPIOD->MODER |= (1U << 24);``` The result is:
- Bit 25 = 0
- Bit 24 = 1

Now PD12 is configured as a general-purpose output.
    
***Quick Notes:***
-   3U << 24 creates a two-bit mask targeting bits 24 and 25.
-   ~(3U << 24) prepares those two bits for clearing.
-   &= clears both bits without changing the others.
-   |= (1U << 24) sets bit 24 to 1.

#### 2.3 Control the Green LED output:

Configuring PD12 as an output does not automatically turn ON the Green LED.We need another register to control the output level, which is ***GPIOD_ODR (GPIO Port D Output Data Register)***

|Register	|Purpose |
|GPIOD_MODER	| Configures PD12 as an output |
|GPIOD_ODR	| Controls whether PD12 outputs HIGH or LOW |

**For example:**
```c
GPIOD->ODR |= (1U << 12);    // Set PD12 HIGH
GPIOD->ODR &= ~(1U << 12);   // Set PD12 LOW
```

![alt text](../screenshots/GPIOD_ODR.png)

-   MODER decides the pin's mode.
-   ODR controls the output level.
-   IDR (Input Data Register) is used to read the actual input level of a GPIO pin.
-   GPIOA_IDR (Input Data Register) to read the USER button(in polling)

To turn ON the Green LED, PD12 needs to be HIGH (1). To Set the Port D Pin 12 as 1 in GPIOD_ODR, set the respective bit (bit 12) in GPIOD_ODR as 1. 

```c GPIOD -> ODR |= (1U << 12)````
This instruction,
1. Creates a bit mask with bit 12 set to 1.
2. Uses bitwise OR to set bit 12 in ODR.
3. Preserves all other bits in the register.

***Result:*** PD12 is set to high (1), which turn on the onboard green LED.  

To turn OFF the Green LED, PD12 needs to be low (0). To Set the Port D Pin 12 as 0 in GPIOD_ODR, set the respective bit (bit 12) in GPIOD_ODR as 0 by using bitwise operations

```c GPIOD -> ODR &=  ~(1U << 12)``` This clears bit 12 while preserving all other bits in ODR. 

***Result:*** PD12 is driven LOW, turning OFF the Green LED.

After enabling Input pheripheral Clock (Port A) -> Set PA0 as Input in GOPIA_MODER -> Enable Output Pheripheral clock (Port D) -> set PD12 as Output in GPIOD_MODER -> Set and clear output values to turn ON and OFF of the output LED in GPIOD_ODR. 

Now, the CPU needs to read the user button state. GPIOA_IDR (Input data Register) holds that information. 

![alt text](../screenshots/GPIOA_IDR.png)

For PA0:
- Bit 0 = 1 -> input is HIGH. (Button is pressed)
- Bit 0 = 0 -> input is LOW. (Button is not pressed)

Need to read the current logic level for PA0 in GPIOA_IDR. But reading all 32 bits of GPIOA_IDR isnt required since only bit 0 is required, as the user Button B1 is connected to PA0. Suppose the register contains,

```text
GPIOA->IDR = 0000 0000 0000 0000 0000 0000 0000 0001
```
The LSB Bit 0 tells the electrical level at PA0, which is currently 1 (High), meaning that the button is pressed. So,

- PA0 is connected to B1 USER button.
- GPIOA_IDR reads the input pin.
- Bit 0 = 1 means PA0 is HIGH.
- On this board, B1 is active-high: pressing the button makes PA0 HIGH.
When released, PA0 is LOW (0).

If the User Button B1 (PA0) is 1(high/Button pressed), then the onboard LED PD12 needs to set high (1), which turns the LED ON.

```c
if(GPIOA -> IDR & (1U << 0))        // User button presssed / PA0 is 1(high) Only bit 0 (PA0) needs check
{
    GPIOD -> ODR |= (1U << 12)                               // turn LED ON (Set PD12 to 1(high)
}
```

1. GPIOA -> IDR reads the input data register.
2. (1U << 0) creates a mask that targets only bit 0.
3. & checks whether that particular bit is set.
4. If the result is non-zero, PA0 is HIGH (button pressed).
5. We set bit 12 in GPIOD_ODR, driving PD12 HIGH and turning ON the Green LED.
if condition treats any non-zero result as true.

Suppose the button is pressed and the LED turns ON. Then when the button is released, the LED should turn OFF. ie PD12 should be set to 0. ie, if PA0 is 0, then PD12 should be also 0.

When the instruction ```c GPIOD->ODR |= (1U << 12);```is executed, bit 12 is set to 1 which turns the LED turns ON. Now, when the button is released, PA0 becomes LOW. But the ODR register does not automatically know that the button was released. The output remains HIGH until program changes it. Therefore, it must explicitly clear bit 12 of Port D, ```c GPIOD -> ODR &=  ~(1U << 12)``` 

-   GPIOA_IDR tells the CPU what the button's current input level is.
-   GPIOD_ODR remembers the output level we have commanded.
-   Changing the input does not automatically change the output.

```c
if(GPIOA -> IDR & (1U << 0))        // User button presssed / PA0 is 1(high) Only bit 0 (PA0) needs check
{
    GPIOD -> ODR |= (1U << 12);                               // turn LED ON (Set PD12 to 1(high)
}
else                     // Button not pressed / PA0 is 0(low)
{
    GPIOD -> ODR &= ~(1U << 12);            // Turn LED OFF (Clear PD12)
}
```

The above if else runs only once, ie, the instruction check only once if the button is pressed or no. But the CPU needs to check continously to read if the user button is pressed or not and accordingly the respective sub instructions (turn LED ON and LED OFF) needs to be executed. We need to continuously monitor PA0. while(1) makes the CPU repeat the button-checking logic indefinitely.This technique is called as **Polling**. Hence while(1), a infinite loop is required to check continously. So,

```c
while(1)
{
    if(GPIOA -> IDR & (1U << 0))        // User button presssed / PA0 is 1(high) Only bit 0 (PA0) needs check
        {
            GPIOD -> ODR |= (1U << 12);                               // turn LED ON (Set PD12 to 1(high)
        }
    else                     // Button not pressed / PA0 is 0(low)
        {
        GPIOD -> ODR &= ~(1U << 12);            // Turn LED OFF (Clear PD12)
        }
}

```

#### GPIO Polling Sequence:
```text
1. Initialise GPIOA
    Enable clock -> Configure PA0 as input

2. Initialise GPIOD
    Enable clock -> Configure PD12 as output

3. Poll continuously
    Read PA0 -> If HIGH, turn LED ON -> Otherwise, turn LED OFF

4. Repeat
    Keep checking the button inside an infinite loop.
```

### Program Structure: 
```c
#include <stdint.h>

int main(void)
{
    // 1. Enable GPIOA clock 
    RCC -> AHB1ENR |= (1U << 0);

    // 2. Configure PA0 as input
    GPIOA -> MODER &= ~(3U << 0);

    // 3. Enable GPIOD clock
    RCC -> AHB1ENR |= (1U << 3);

    // 4. Configure PD12 as output
    GPIOD -> MODER &= ~(3U << 24); // clear bits
    GPIOD -> MODER |= (1U << 24); // Set bits

    // 5. Continuously monitor the USER button Polling
    while (1)
    {
        if (GPIOA -> IDR & (1U << 0))
        {
            // Button pressed: turn Green LED ON
            GPIOD -> ODR |= (1U << 12);
        }
        else
        {
            // Button released: turn Green LED OFF
            GPIOD -> ODR &= ~(1U << 12);
        }
    }
}
```
Before testing the GPIO polling using the actual STM32F407VG, the system environment needs to be set up. Since the above program is in C, need to access the actual hardware registers of M4 Cortex.
For example, statements like ```c RCC->AHB1ENR |= (1U << 0); GPIOA->MODER &= ~(3U << 0); ```etc . But where do RCC, GPIOA, AHB1ENR and MODER come from? The C compiler does not automatically know that these names represent hardware registers inside the STM32F407.  Hence Header files that describe the MCU's peripherals, their registers and their memory addresses are required.
This is where CMSIS comes into the picture. CMSIS stands for Cortex Microcontroller Software Interface Standard. It is a standard developed by Arm for Cortex-M processor-based microcontrollers. Refer [the CMSIS setup](../CMSIS/01_Setting_Up%20_CMSIS_Core_headfiles.md).

### 3. Actual Hardware Experiment — GPIO Polling:

#### 3.1 Objective
The aim of this experiment was to verify GPIO input and output using the STM32F407G-DISC1 board, without using HAL or LL libraries.

I used the onboard B1 User Button (PA0) as the input and the Green LED4 (PD12) as the output. When I pressed the button, the green LED turned ON. When I released it, the LED turned OFF.

This experiment helped me verify that I could:
-   Enable GPIO peripheral clocks using the RCC register.
-   Configure PA0 as an input and PD12 as an output using the MODER register.
-   Read the button state through the IDR register.
-   Control the LED through the ODR register.
-   Continuously check the input state using polling inside a while(1) loop.

#### 3.2 Build result
I built the project in STM32CubeIDE. Build result was successful with 0 errors and 1 Warning'(FPU initialization warning). Since this experiment uses only integer operations and does not use floating-point instructions, I left this warning for later investigation.

**Screenshot — Build Console**
![alt text](../screenshots/gpio-polling-build-success.png)

#### 3.3 Debugger verification

After flashing the program, I used the STM32CubeIDE debugger to verify the GPIO configuration by stepping through the code and inspecting the peripheral registers.

I verified the following:

| Register | What I checked | Observed result |
|---|---|---|
| `RCC -> AHB1ENR` | GPIOA clock enabled | Bit 0 = 1 |
| `GPIOA -> MODER` | PA0 configured as input | Bits 1:0 = `00` |
| `RCC -> AHB1ENR` | GPIOD clock enabled | Bit 3 = 1 |
| `GPIOD -> MODER` | PD12 configured as output | Bits 25:24 = `01` |

Attached screenshots below:

For PD12, the debugger showed, Register value (hex): `0x01000000`

#### Understanding the value 0x01000000
The debugger displayed the value of GPIOD -> MODER as 0x01000000. I converted this hexadecimal value into binary, 0x01000000 = 0000 0001 0000 0000 0000 0000 0000 0000

Each GPIO pin uses 2 bits in the MODER register to select its mode. For PD12, the two relevant bits are bit 25 and bit 24. To understand the configuration, I checked these two bits:

- Bit 24 = 1
- Bit 25 = 0
Therefore, bits 25:24 = 01. According to the STM32F407 MODER configuration, 01 is for General purpose output. So, 01 means that PD12 is configured as a general-purpose output.

This confirmed that PD12 was configured in output mode.

**Screenshot — Debugger Register Values**
![alt text](../screenshots/gpio-polling-debugger-registers_1.png)

![alt text](../screenshots/gpio-polling-debugger-registers1.png)

![alt text](../screenshots/gpio-polling-debugger-registers2.png)

![alt text](../screenshots/gpio-polling-debugger-registers3.png)

![alt text](../screenshots/gpio-polling-debugger-registers4.png)

#### 3.4 Hardware testing

#### 3.4 Hardware Testing

After configuring the GPIO registers and flashing the program, I tested it using the physical B1 User Button on the STM32F407G-DISC1 board.

**Test 1 — Button Pressed**
- I pressed the B1 User Button. PA0 received a HIGH signal.
- The program detected that PA0 was HIGH through the IDR register.
- The program set PD12 HIGH through the ODR register.(If block)
- Green LED4 turned ON.

**Screenshot — Button Pressed, LED ON**
![alt text](../screenshots/gpio-polling-led-ON.png)

**Test 2 — Button Released**
- I released the B1 User Button. PA0 returned to LOW.
- The program entered the else block.
- The program cleared PD12 through the ODR register.
- Green LED4 turned OFF.

**Screenshot — Button released, LED OFF**
![alt text](../screenshots/gpio-polling-led-off.png)

**Result:** Both tests worked as expected. The onboard Green LED followed the state of the User Button.

#### 3.5 My observations

This was my first GPIO polling experiment using the actual STM32F407G-DISC1 board without HAL or LL libraries.
A few things I understood better through this experiment:

1. Enabling a GPIO peripheral clock is necessary before configuring or using that GPIO port.
2. The MODER register determines whether a GPIO pin works as an input or output.
3. The IDR register allows the CPU to read the actual input pin state.
4. The ODR register allows the CPU to control the output pin state.
5. Polling means the CPU continuously checks the input state inside a loop.
6. The LED does not automatically follow the button. My program reads the button state and explicitly controls the LED.

**What I verified on hardware:**

When I pressed B1, Green LED4 turned ON. When I released B1, it turned OFF. This confirmed that my GPIO input configuration, output configuration and polling logic were working together correctly.

**Experiment status: Successful.**

### Related STM32CubeIDE Project
The actual STM32CubeIDE project, including the register-level GPIO polling implementation, is available here:
[STM32F407 GPIO polling project](https://github.com/MythiliSivasubramanian/Projects_STM32/blob/main/Interrupts_NVIC/Polling/STM32F407_GPIO_Polling/Src/main.c)

The actual STM32CUBEIDE project, using an External interrupt is available under (Enabling an External) Interrupt)[https://github.com/MythiliSivasubramanian/Projects_STM32/blob/main/Interrupts_NVIC/External_interrupt/Src/main.c]

### GPIO Polling to External Interrupts (EXTI):

In our GPIO polling project, the CPU continuously checked whether the user button (PA0) was pressed with the below C code,

```c
while (1)
{
    if (GPIOA->IDR & (1U << 0))  // if PA0 high
    {
        GPIOD->ODR |= (1U << 12); // Set PD12 High
    }
    else
    {
        GPIOD->ODR &= ~(1U << 12); // Set PD12 low
    }
}
```
**During polling, the CPU keeps checking PA0, even when nobody presses the button.**

### How External interrupt works:
Instead of continuously checking PA0, based on the configuration, the microcontroller notifys the CPU when a particular event occurs.

For example:
1. CPU performs its normal work.
2. User presses button B1.
3. Hardware detects the configured edge.
4. An interrupt request is generated.
5. CPU temporarily pauses its current work.
6. CPU executes an Interrupt Service Routine (ISR).
7. CPU returns to its previous work.

Input : User Button B1 (PA0)
Output : onboard Green LED4 (PD12)
**Button press triggers an interrupt to control the LED.**

#### GPIO Polling Vs an External interrupt:
In polling, the CPU continuously checks the status of a GPIO input pin to determine whether an event, such as a button press, has occurred. This keeps the CPU occupied with repeatedly checking the input, even when no event occurs.

In contrast, with an external interrupt, the hardware is configured to detect a specific event, such as a rising or falling edge on a GPIO pin. When that event occurs, an interrupt request is generated and handled by the CPU.

The CPU can execute its normal tasks without continuously monitoring the input. When an interrupt occurs, it temporarily suspends its current execution, executes the corresponding Interrupt Service Routine (ISR), and then resumes its previous task.

Therefore, external interrupts provide a more event-driven approach and avoid unnecessary continuous polling.

Basically, Polling requires the CPU to continuously monitor an input pin, whereas external interrupts allow hardware to notify the CPU when a configured event occurs. The CPU then executes an ISR to handle the event and resumes its previous execution. This avoids continuous checking and allows the CPU to perform other tasks.

With an external interrupt, the EXTI hardware detects the configured signal transition and generates an interrupt request. This means the CPU does not need to continuously check PA0.


As we did in GPIO Polling, the same foundation is to be done. 
1. Input : User Button B1 (PA0) and Output : Onboard green LED4 PD12
2. Enable the Input and Output peripheral Clocks using RCC_AHB1ENR
3. Set input and output Pin using GPIOX_MODER
The above configurations are exactly the same as in the polling project.
With EXTI, we no longer need to continuously check PA0. Instead, we configure additional hardware to detect a button event.

Here,  PA0 serves two purposes:
- It is a GPIO input pin.
- It can also be connected to the EXTI interrupt system. 

The STM32F407 has an EXTI controller that can detect configured signal transitions and generate interrupt requests.

|Component	| Responsibility |
|-----------|----------------|
|SYSCFG	(STM32F4 peripherals)| Routes GPIO port pins to EXTI lines |
|EXTI (STM32F4 peripherals)| Detects configured edges and generates interrupt requests |
|NVIC (Cortex-M4 CPU core)	| Controls interrupt enabling and delivery to the CPU |

- GPIOA configuration tells the MCU that PA0 is an input.
- SYSCFG configuration connects PA0 to EXTI0. 

The STM32F407 has 16 EXTI lines associated with GPIO pins, EXTI0 to EXTI15. Each line can be connected to the corresponding pin number from one selected GPIO port. Each EXTI line can be connected to the corresponding pin number from one of the GPIO ports.

There are also EXTI lines for internal interrupt sources, so avoid implying that the entire EXTI controller has only 16 lines.

For example:
|EXTI line	|Possible GPIO connections|
|-----------|--------------------------|
|EXTI0|	PA0, PB0, PC0, PD0, PE0...|
|EXTI1|	PA1, PB1, PC1, PD1, PE1...|
|EXTI2|	PA2, PB2, PC2, PD2, PE2...|

EXTI0 can be connected to PA0 or PB0 or PC0, but not all simultaneously. SYSCFG contains the EXTICR registers, which allow us to select which GPIO port is connected to an EXTI line.

#### SYSCFG : System Configuration Controller: 
EXTI knows the line number, but it also needs to know which GPIO port should be connected to that line. SYSCFG provides this selection. Think of SYSCFG as a multiplexer: it selects which GPIO port's pin is connected to an EXTI line.
This selection of port needs to be configured. SYSCFG does not automatically identify the port. SYSCFG is connected to the APB2 bus. Its clock is enabled through RCC_APB2ENR. Bit 14 controls the SYSCFG clock.

// Enable SYSCFG clock
```c RCC->APB2ENR |= (1U << 14);```

This clock needs to be configured before configuring the SYSCFG registers.

![alt text](../screenshots/Rcc_APB2ENR.png)

##### Configure SYSCFG_EXTICR – GPIO-to-EXTI Routing:
SYSCFG has four External Interrupt Configuration Registers:
-   SYSCFG_EXTICR1
-   SYSCFG_EXTICR2
-   SYSCFG_EXTICR3
-   SYSCFG_EXTICR4

Each register contains four 4-bit fields.

|Register    |EXTI lines handled|
|-----------|-------------------|
| EXTICR1 | EXTI0–EXTI3 |
| EXTICR2 | EXTI4–EXTI7 |
| EXTICR3 | EXTI8–EXTI11 |
| EXTICR4 | EXTI12–EXTI15 |

The lower 16 bits of each register contain four port-selection fields. The upper 16 bits are reserved.

#### EXTICR1 register layout:
EXTICR1 handles EXTI0, EXTI1, EXTI2 and EXTI3.

|Bit positions  | Field | EXTI line |
|---------------|-------|------------|
| 3:0 |EXTI0 selection | EXTI0 |
|7:4 |EXTI1 selection |EXTI1 |
| 11:8 |EXTI2 selection | EXTI2 |
| 15:12 | EXTI3 selection |EXTI3 |
| 31:16 | Reserved |— |

![alt text](../screenshots/SYSCFG_EXTICR1.png)

Each four-bit field identifies the GPIO port to connect to the corresponding EXTI line.

#### GPIO port selection values:

![alt text](../screenshots/SYSCFG_EXTICR1_Port_Selection.png)

**Example: Connect PA0 to EXTI0**
First, identify the EXTI line, PA0 means GPIO Port A, Pin 0. The pin number is 0, so it uses EXTI0.
Next, select the register, EXTICR1 handles EXTI0–EXTI3, so use EXTICR1. Then, select the field: EXTI0 occupies bits 3:0.
Finally, select the port: GPIOA corresponds to 0000. Therefore, bits 3:0 must contain 0000.

```c
// Connect PA0 to EXTI0
SYSCFG -> EXTICR1 &= ~(15U << 0); // Complier error 
SYSCFG -> EXTICR[0] &= ~(15U << 0); // CMSIS member is EXTICR[0], although refernce manual calls as EXTICR1.

```
The CMSIS member is EXTICR[0], not EXTICR1. The reference manual calls the register EXTICR1, but the STM32F407 CMSIS header represents the four registers as an array.

#### Configure the Trigger Edge:
After connecting PA0 to EXTI0, need to configure which signal transition should generate an interrupt. STM32F407 provides two important registers EXTI_RTSR and EXTI_FTSR 

#### EXTI_RTSR – Rising Trigger Selection Register

This register configures rising-edge detection. A rising edge is a transition from LOW (0) to HIGH (1).

|Register field | Function |
|---------------|----------|
| TR0 (bit 0) | Rising trigger for EXTI0 |
| TR1 (bit 1) | Rising trigger for EXTI1 |
| TR2 (bit 2) | Rising trigger for EXTI2 |
| TR3 (bit 3) | Rising trigger for EXTI3 |

The reference manual describes the TRx fields as rising-trigger event configuration bits for line x. Therefore, TR0 controls EXTI0, TR1 controls EXTI1, and so on.

#### EXTI_FTSR – Falling Trigger Selection Register :
This register configures falling-edge detection. A falling edge is a transition from HIGH (1) to LOW (0).
The corresponding fields are:
-   FT0 – Falling trigger for EXTI0.
-   FT1 – Falling trigger for EXTI1.
-   FT2 – Falling trigger for EXTI2.

Discovery board's user button B1 is connected to PA0 and is active-high. Therefore,

| Button condition | PA0 Signal |
|---------|----------|
| Released | LOW (0) |
| Pressed |  HIGH (1) |

Need an interrupt when the button is pressed. The transition is, LOW (0) -> HIGH (1). Therefore, a rising-edge trigger.

// Enable rising-edge trigger for EXTI0
EXTI->RTSR |= (1U << 0);

This sets bit 0 (TR0) in EXTI_RTSR. It enables rising-edge detection for EXTI0 without changing the other trigger settings

// Enable falling-edge trigger for EXTI0
EXTI->FTSR |= (1U << 0);

|Button action	|PA0 transition	|Interrupt	|LED|
|---------------|----------------|----------|---|
|Press	|   LOW -> HIGH	|Rising edge	|ON |
|Release	| HIGH -> LOW	| Falling edge	|OFF |

#### Unmask EXTI0 – EXTI_IMR:
Configuring the trigger does not by itself enable the interrupt request to proceed. EXTI has an Interrupt Mask Register, EXTI_IMR – Interrupt Mask Register.

The register contains mask bits for individual EXTI lines.
![alt text](../screenshots/Interrupt_Mask_Register.png)

For EXTI0,
-   MR0 = 0: Interrupt request is masked.
-   MR0 = 1: Interrupt request is unmasked.

Need to set bit 0 to 1.
```c
// Unmask EXTI0
EXTI->IMR |= (1U << 0);
```
This allows the EXTI0 interrupt request to proceed towards the NVIC. Unmasking EXTI0 does not itself enable the interrupt in the NVIC. These are separate configurations.

#### Pending Register – EXTI_PR:
EXTI also has a Pending Register, EXTI_PR – Pending Register. When a configured edge is detected, the corresponding pending flag is set. For EXTI0, the pending flag is bit 0 (PR0).

The pending flag indicates that an interrupt event has occurred and is awaiting handling. It is important to distinguish these registers:

|Register | Purpose |
|---------|---------|
|EXTI_RTSR | Selects rising-edge detection |
| EXTI_FTSR | Selects falling-edge detection |
| EXTI_PR | Records a pending interrupt event |
| EXTI_IMR | Masks or unmasks the interrupt request |

The pending register does not unmask the interrupt. On STM32F4, pending flags are cleared by writing a 1 to the corresponding bit. This is a write-one-to-clear (W1C) mechanism.

For example, to clear EXTI0's pending flag ```c EXTI->PR = (1U << 0);``` Do not use a normal read-modify-write operation such as EXTI->PR |= (1U << 0) for clearing a W1C flag, because writing back other set flags can clear them too.

We will use the pending flag in the interrupt handler later.

####  Introduction to NVIC:
NVIC stands for Nested Vectored Interrupt Controller, which is not a general peripheral, but a CPU component (Component of Cortex M4 / Core peripheral of Cortex M4 processor). 
NVIC is required because configuring EXTI alone is not enough to enable the processor's interrupt handling. Think of NVIC as the interrupt manager between the peripherals and the CPU. The STM32 has many possible interrupt sources. NVIC manages which interrupts are enabled, their priorities, and which one the CPU should handle.

##### What EXTI does:

-   Receives the signal from the selected GPIO pin.
-   Detects the configured edge.
-   Sets the corresponding pending flag.
-   If the interrupt is unmasked, sends an interrupt request towards the NVIC.

##### What NVIC does:

-   Receives interrupt requests from peripherals.
-   Checks whether the interrupt is enabled.
-   Manages interrupt priority and pending/active states.
-   Delivers eligible interrupts to the CPU.

##### Why both EXTI_IMR and NVIC is needed:
They control different stages of the interrupt path. EXTI_IMR - Controls whether the EXTI interrupt request is allowed to proceed. NVIC - Controls whether the processor's interrupt controller has that interrupt enabled and can deliver it to the CPU.

Both must be configured for the intended interrupt to reach the CPU.

|Register	|Purpose|
|-----------|-------|
|EXTI_IMR	|Allows the EXTI0 interrupt request to pass through|
|NVIC enable register	|Allows the CPU's interrupt controller to accept EXTI0|

Both are needed.

#### How to enable EXTI0 in NVIC:
CMSIS provides a function for this 
```c 

NVIC_EnableIRQ(EXTI0_IRQn);```
.

***EXTI0_IRQn :***
- EXTI0 identifies the interrupt source.
- IRQn means Interrupt Request Number.
- It identifies the EXTI0 interrupt in the NVIC.

***NVIC_EnableIRQ():***
This CMSIS function enables the specified interrupt in the NVIC.

##### Which NVIC register gets modified :
The NVIC has a register called ***ISER — Interrupt Set-Enable Register.*** Its job is to enable individual interrupts. For STM32F407:
- EXTI0 has interrupt number 6. EXTI0 has interrupt number 6 from the STM32F407s interrupt vector table. Detailed explanatiopn below screenshots.

- Therefore, NVIC uses bit 6 in NVIC_ISER[0].
The equivalent register-level operation is ```c NVIC->ISER[0] = (1U << 6);```. ISER has write-one-to-set behaviour: writing 1 enables the corresponding interrupt, and writing 0 leaves its enable state unchanged.

| Part | Meaning |
|---|---|
| NVIC | Interrupt controller |
| ISER | Interrupt Set-Enable Register |
| [0] | First 32-bit ISER register |
| 1U << 6 | Sets bit 6 |
| |= | Sets that bit without changing the others |

So, 
```c 
NVIC_EnableIRQ(EXTI0_IRQn);
``` 
is the CMSIS helper function that performs the equivalent NVIC enable operation. ISER uses write-one-to-set behaviour. Writing 1 enables the corresponding interrupt; writing 0 leaves its enable state unchanged.

![alt text](../screenshots/Accessing_M4_NVIC_registers_using_CMSIS.png)

![alt text](<../screenshots/Interrupt set-enable register × (NVIC_SERx).png>)

###### What is the interrupt vector table
The vector table is a table defined by the ARM Cortex-M processor architecture and the STM32 device. It contains the addresses of interrupt handlers and their corresponding exception numbers.

For STM32F407, the external interrupt assignments are documented in the STM32F407 reference manual (RM0090) and the device header file.

![alt text](<../screenshots/EXTIO IROn.png>)

![alt text](<../screenshots/Vector table for STM32F407.png>)

IRQ number 6 is the external interrupt number used by NVIC. It is not the same as the vector table position, because the vector table also contains processor exceptions before external interrupts.

IRQ number and interrupt priority are two completely different things.

For EXTI0:
- IRQ number = 6
- Priority = Not necessarily 6!
The number 6 in the reference manual's position column identifies the interrupt's position in the external interrupt list. It does not mean its priority is 6.

- EXTI0 IRQ number = 6
- Vector table index = 6 + 16 = 22
The first 16 vector table entries are reserved for the processor's core exceptions. External interrupts follow them.

#### 1. How is interrupt priority determined?
The NVIC priority is something we configure.

For example, we could assign:
Interrupt	Example priority
EXTI0	2
EXTI1	1
EXTI2	3

A lower numerical value means a higher priority. So EXTI1 (priority 1) would have higher priority than EXTI0 (priority 2).

#### 2. Where do we configure priority?
CMSIS provides,
```c
NVIC_SetPriority(EXTI0_IRQn, 2);
```
This assigns priority 2 to EXTI0. Behind the scenes, it modifies the NVIC's Interrupt Priority Register (IPR).
The priority is not automatically inherited from the IRQ number.

#### 3. What about the header file?
The header file tells us the IRQ number ```c EXTI0_IRQn = 6``` It does not assign the interrupt priority. The priority is configured by our application. 

Suppose we configure:
```c
NVIC_SetPriority(EXTI0_IRQn, 3);
NVIC_SetPriority(EXTI1_IRQn, 1);
```
Which interrupt will have higher priority: EXTI0 or EXTI1? EXTI1 has higher priority because its priority value is 1, whereas EXTI0 has priority 3.

Before we configure priority in our project, let's understand how NVIC stores it. NVIC has **Interrupt Priority Registers (NVIC_IPRx).** Each external interrupt has an 8-bit priority field.

However, the STM32F407 implements only 4 priority bits (the upper four bits of each field). This gives us 16 configurable priority levels, from 0 to 15.

![alt text](../screenshots/NVIC_IPRx.png)

Detailed explanation of Setting Priorities in NVIC in a separate document. 

What happens when the CPU receives the interrupt request: the Interrupt Service Routine (ISR). For EXTI0, the handler is named as 
```c
void EXTI0_IRQHandler(void)
{
}
```
#### ISR : Interrupt Service Routine
It is a function that the CPU executes when it accepts an interrupt. In this project, when the user presses B1 (PA0):
-   EXTI detects the rising edge.
-   EXTI sets the pending flag.
-   The request passes through EXTI_IMR and NVIC.
-   The CPU executes the below EXTI0 interrupt handler.
The handler is:
```c
void EXTI0_IRQHandler(void)
{
    // Code to execute when EXTI0 occurs
    
    // Clear EXTI0 pending flag (Write One to Clear)
    EXTI->PR = (1U << 0);

    // Check current PA0 state
    if (GPIOA->IDR & (1U << 0))
    {
        GPIOD->ODR |= (1U << 12);   // LED ON
    }
    else
    {
        GPIOD->ODR &= ~(1U << 12);  // LED OFF
    }

}
```
-   The ISR clears the pending flag.
-   It reads the current state of PA0.
-   If PA0 is HIGH, it turns ON PD12.
-   If PA0 is LOW, it turns OFF PD12.

EXTI0_IRQHandler is not a name we freely choose. It must match the name expected by the STM32 startup code and vector table. 
-   EXTI0 identifies the interrupt source.
-   IRQHandler identifies the interrupt handler function.

The startup file contains the vector table entry that points to this handler. The startup file and vector table expect a specific function name.
Here's what happens:
1. The startup file contains the vector table.
2. The EXTI0 entry in that table is associated with EXTI0_IRQHandler.
3. When EXTI0 is accepted, the CPU uses that vector table entry to find the handler.
4. Our implementation must use the expected name so the linker connects it correctly.
If we name our function button_pressed(), the startup code won't automatically know that this is the EXTI0 handler. We could technically use a different name if we explicitly connected it through the vector table, but that's not what we're doing.

The ISR name must match the handler name expected by the startup code.

#### What actually happens inside the ISR, particularly why the pending flag needs to be cleared:
EXTI_PR records that an interrupt event occurred.

When B1 is pressed,
1. PA0 detects a rising edge.
2. EXTI sets bit 0 in EXTI_PR.
3. NVIC accepts the interrupt.
4. CPU executes EXTI0_IRQHandler(). 
After the CPU enters the ISR, what happens to the pending flag in EXTI_PR. It does not automatically clear just because the CPU entered the interrupt handler. Hence, it needs to be cleared. For EXTI0, ```c EXTI->PR = (1U << 0);```. We write 1 to clear the pending flag. ***This is called Write One to Clear (W1C).*** If the pending flag remains set, the interrupt can be requested again when the handler returns, potentially causing the CPU to enter the same ISR repeatedly. ie, The CPU returns from the ISR to its normal execution (Thread mode), but if the pending flag is still set, the interrupt can be taken again. So we clear it inside the handler:

```c
void EXTI0_IRQHandler(void)
{
    EXTI->PR = (1U << 0);  // Clear EXTI0 pending flag
}
```
One important detail to remember:
- Hardware sets the pending flag when the configured edge occurs.
- Software clears it by writing 1 to the corresponding bit.

### STM32F407 — External Interrupt (EXTI) Project Layout

**Objective:** When the user presses button B1 (PA0), an external interrupt is generated, and the green LED4 (PD12) turns ON.

#### 1. Input and Output:
-   Input: User Button B1 — PA0 (GPIOA)
-   Output: Onboard Green LED4 — PD12 (GPIOD)

#### 2. Enable Peripheral Clocks — RCC_AHB1ENR
Enable the clocks for the GPIO peripherals before accessing their registers.
- Enable GPIOA clock (bit 0 of RCC_AHB1ENR) RCC->AHB1ENR |= (1U << 0);  // GPIOA
- Enable GPIOD clock (bit 3 of RCC_AHB1ENR).RCC->AHB1ENR |= (1U << 3);  // GPIOD

#### 3. Configure GPIO Pin Modes — GPIOx_MODER
Specify the operating mode of each GPIO pin.
- PA0 -> Input mode (00).
- PD12 -> Output mode (01).
```c
GPIOA->MODER &= ~(3U << 0);   // PA0 input
GPIOD->MODER &= ~(3U << 24);
GPIOD->MODER |=  (1U << 24); // PD12 output
```

#### 4. Configure External Interrupt — EXTI
#####  4.1 Enable SYSCFG peripheral clock
SYSCFG belongs to the APB2 peripheral bus. Enable its clock using RCC_APB2ENR — bit 14.

##### 4.2 Configure SYSCFG_EXTICR1
-   Select GPIO Port A for EXTI0.
-   Route PA0 -> EXTI0.
Each EXTICR register handles four EXTI lines.

##### 4.3 Configure EXTI trigger selection
Use the EXTI registers:
- EXTI_RTSR — Rising trigger selection.
- EXTI_FTSR — Falling trigger selection.
For active-high user button, we'll configure the rising edge.
For button release, configure the falling edge

##### 4.4 Unmask the interrupt
Use EXTI_IMR (Interrupt Mask Register).
- Enable EXTI0 interrupt request.
- This allows the interrupt request to reach the NVIC.

##### 4.5 Understand the pending register
Use EXTI_PR (Pending Register).
- Indicates that an interrupt event has occurred.
- The pending bit must be cleared appropriately.

#### 5. Configure NVIC — Interrupt Controller
The NVIC (Nested Vectored Interrupt Controller) manages interrupt requests and delivers them to the CPU.

For project:
- Enable the EXTI0_IRQn interrupt in NVIC.
- Understand interrupt priority.
- Understand how the CPU enters the interrupt handler.

#### 6. Write the Interrupt Service Routine (ISR)
Implement,
```c
void EXTI0_IRQHandler(void)
{
    // Check and clear EXTI0 pending flag

    // Turn ON LED4 (PD12)
}
```
The CPU executes this function when EXTI0 is serviced.

#### 7. Main Function and Hardware Testing
-   Configure GPIOA and GPIOD.
-   Configure SYSCFG and EXTI.
-   Configure NVIC.
-   Keep the main application running.
-   Press B1 and observe LED4.

### Overall architecture:

1.  User presses or releases B1 (PA0).
2.  EXTI detects the configured edge.
3.  EXTI sets the pending flag in EXTI_PR.
4.  EXTI_IMR allows the interrupt request to proceed.
5.  NVIC checks whether EXTI0 is enabled and eligible.
6.  CPU executes EXTI0_IRQHandler().
7.  ISR clears the pending flag and checks PA0.
8.  LED4 (PD12) is turned ON or OFF.
9.  CPU returns to its previous execution.


```text

            User Button B1 — PA0
                GPIOA input
                   |
                   |
                   v
                 SYSCFG
         Routes PA0 to EXTI0
                   |
                   |
                   v
                  EXTI
Detects configured edge and generates request
                   |
                   |
                   v
                  NVIC
    Manages and delivers interrupt
                   |
                   |
                   v
         EXTI0_IRQHandler()
    Executes ISR and controls LED
                   |
                   |
                   v
          Green LED4 — PD12
          GPIO Output
```
```text
|Test	|Expected result	|Actual result|
|-------|-------------------|-------------|
|Press B1	|LED4 ON	|Working |
|Release B1	|LED4 OFF	|Working |
```
![alt text](../screenshots/PD12_low.jpg)

![alt text](../screenshots/PD12_high.jpg) 

#### Final Project Code : External interrupt

![alt text](<../screenshots/Final Project Code External interrupt_1.png>) 

![alt text](<../screenshots/Final Project Code External interrupt.png>)

The actual STM32CubeIDE project, including the register-level External interrupt implementation, is available here: 
[Enabling an External Interrupt](https://github.com/MythiliSivasubramanian/Projects_STM32/blob/main/Interrupts_NVIC/External_interrupt/Src/main.c)

#### Additional Concepts & Doubts:

#### Interrupt vs Event:

In embedded systems, an interrupt and an event are two different ways hardware can respond to something that happens.
Let's understand them using the above STM32F407 project.

#### 1. Event:
An event is a signal that indicates something has happened in the hardware.
For example:
- A GPIO pin changes from LOW to HIGH.
- A timer reaches its configured value.
- An ADC conversion completes.
- A peripheral detects a particular condition.

The event tells the hardware that "Something has happened. Take the action associated with this event."
An event does not necessarily mean the CPU must execute an interrupt handler.

#### 2. Interrupt :
An interrupt is a request to the CPU for attention.
When an interrupt occurs:
-   A peripheral generates an interrupt request.
-   The NVIC receives the request.
-   The NVIC checks whether the interrupt is enabled and eligible.
-   The CPU pauses its current execution.
-   The CPU executes the corresponding Interrupt Service Routine (ISR).
-   The CPU returns to its previous execution.

In the above project, this is what happens when the User Button B1 is pressed or released.

|Interrupt	|Event |
|-----------|------|
|Requests CPU attention	| Signals that something happened |
|Can cause the CPU to execute an ISR |	Does not necessarily execute an ISR |
|Uses the interrupt mechanism and NVIC |	Can be routed to hardware peripherals |
|CPU gets involved in servicing it	| Hardware can respond without CPU intervention|

Connecting this to above STM32F407 project:
Above project uses, 
-   Input: PA0 (User Button B1)
-   Output: PD12 (Green LED4)

When the Button B1 is pressed, 
1.   PA0 changes from LOW to HIGH.
2.  EXTI detects the rising edge.

At this point, EXTI can generate two different types of signals,

```text
Interrupt path:

                        PA0 rising edge
                            |
                            |
                            v
                    EXTI interrupt request
                            |
                            |
                            v
                          NVIC
                            |
                            |
                            v
                CPU executes EXTI0_IRQHandler()


Event path: 
                    
                PA0 rising edge
                     |
                    |
                    v
            EXTI event signal
                    |
                    |
                    v
Hardware event input, such as the Cortex-M event mechanism.

```
The event can be used to wake the processor from certain low-power states without executing an ISR. Other hardware event routes can trigger peripheral actions.
So what does STM32 mean by an EXTI event? This is where the register names become important. The STM32F407 EXTI peripheral has separate configuration registers,

|Register	|Purpose|
|-----------|-------|
|RTSR	|Select rising-edge trigger|
|FTSR	|Select falling-edge trigger|
|IMR	|Interrupt mask|
|EMR	|Event mask|
|PR	|Pending register|

1.  IMR controls whether the EXTI line can generate an interrupt request.
2.  EMR controls whether the EXTI line can generate an event signal.

These are independent controls. We can enable an interrupt, an event, or both for a configured EXTI line. However, the event signal is not the same thing as the EXTI pending flag. The pending flag is associated with interrupt handling. the event path does not require the CPU to enter an ISR.

#### If EXTI is a perpherial, dont it require its clock to be enabled like GPIO or SYSCFG, before usings its registers? 
EXTI is a peripheral, but unlike GPIO and SYSCFG, it does not have a separate peripheral clock that needs to be enable.

1. Compare GPIO, SYSCFG and EXTI
|Peripheral	|Clock enabling required?	|Bus|
|-----------|---------------------------|---|
|GPIOA	|Yes|	|AHB1|
|GPIOD	|Yes|	AHB1|
|SYSCFG	|Yes	|APB2|
|EXTI	|No |separate clock enable	APB2 register interface|

In the above projects both in Polling and an external interrupt,
```c
// Enable GPIOA clock
RCC -> AHB1ENR |= (1U << 0);

// Enable GPIOD clock
RCC -> AHB1ENR |= (1U << 3);

// Enable SYSCFG clock
RCC -> APB2ENR |= (1U << 14);

But there is no corresponding EXTI clock-enable bit in RCC.
```

##### 2. Why doesn't EXTI need a separate clock enable?
The STM32F407 EXTI controller is connected to the processor's interrupt/event system. Its operation is based on hardware signals:
1. GPIO detects a pin transition.
2. The EXTI hardware detects the configured edge.
3. EXTI generates an interrupt request or event signal.
4. The interrupt request can proceed to NVIC.
EXTI does not require the same kind of separately enabled peripheral clock as GPIO or SYSCFG.

Its registers are still accessible through the peripheral register interface.

##### 3. Then why the SYSCFG clock needs to be enabled:
This is an important distinction. ```c RCC->APB2ENR |= (1U << 14); ``` enables the SYSCFG peripheral clock. We need SYSCFG because we configure ```c SYSCFG->EXTICR[0] &= ~(15U << 0);``` This selects which GPIO port is connected to EXTI0. Not every peripheral requires an individual clock-enable operation through RCC. The STM32F407's EXTI controller is one such example. Because, EXTI is a peripheral, but it is not a clock-gated peripheral in the same way as GPIO and SYSCFG.

In STM32F407VG, most peripherals have an individual clock-enable bit in the RCC registers. However, not every hardware block is independently clock-gated.

A peripheral is clock-gated when its clock can be enabled or disabled through a control bit, usually in the RCC. For example, 
```c RCC -> AHB1ENR |= (1U << 0);``` enables the GPIOA peripheral clock. When its clock is disabled, GPIOA's normal register interface and peripheral operation are unavailable.  The STM32F407 reference manual documents these clock-enable controls in its RCC chapter. Refer RCC chapters under Reference manual of STM32F407VG to understand the list of peripherals connected to various Buses. Some peripherals also have additional kernel or interface clocks, so an RCC enable bit isn't necessarily the only clock configuration they need.

In STM32F407VG, the peripherals can be classified into two groups:
1. Clock-gated peripherals: Have a dedicated clock-enable bit in an RCC register.
2. Blocks without a separate RCC clock-enable bit: Do not require  to enable a clock through RCC_xxxENR.

Being a peripheral does not automatically mean it has an individual clock-enable bit.

#### How do you identify whether a peripheral needs clock enabling?
Here is a useful habit for register-level programming:
1. Open the STM32F407 reference manual, RM0090.
2. Go to the RCC chapter.
3. Look at the peripheral clock-enable registers.
4. Find the peripheral.
5. If it has an enable bit, configure that bit before using the peripheral.