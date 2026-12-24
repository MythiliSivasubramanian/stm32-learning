## System Clock Initialization – STM32F407

Already worked with GPIO peripheral clocks through RCC in Projects GPIO Polling / External Interrupts, lets understand System clocks. 
- Peripheral clock: Enables a peripheral such as GPIOA, GPIOD or SYSCFG.
- System clock: Determines the clock frequency at which the processor and the system buses operate.

Learning this using the same bare-metal approach ie, understanding the registers, calculating their addresses, and configuring them myself without CMSIS.

1. Why a System Clock is required.
2. System Clock vs Peripheral clock.
3. Understanding clock sources: HSI, HSE, PLL.
4. Understanding the STM32F407 clock tree.
5. Understanding SYSCLK, HCLK, PCLK1 and PCLK2.
6. Understanding RCC registers.
7. Configuring the system clock using registers.
8. Implementing system clock initialisation without CMSIS.
9. Testing and verifying the configured clock frequency.


### 1. Why a Sytem Clock is required:
Assume system clock as the timing reference that synchronises the processor and the rest of the system. The clock frequency determines how quickly the processor and different bus domains operate.  Example,
- A 16 MHz clock has 16 million clock cycles per second.
- A 168 MHz clock has 168 million clock cycles per second.
The STM32F407 supports a maximum system clock frequency of 168 MHz. 

### 2. System clock vs peripheral clock:
|System clock	|Peripheral clock|
|---------------|----------------|
|Determines the system's operating clock frequency.	|Enables and supplies a clock to a particular peripheral.|
|Configured using RCC clock configuration registers. |Controlled using RCC peripheral clock enable registers.|
|Example: 168 MHz SYSCLK.	|Example: GPIOA clock enabled through AHB1ENR.|

### 3. Understanding clock sources: HSI, HSE, PLL:
The STM32F407 has three possible sources for its system clock - HSI, HSE and PLL.

|Clock source	|Description|
|---------------|-----------|
|HSI	|High-Speed Internal clock – internal 16 MHz RC oscillator.|
|HSE	|High-Speed External clock – external crystal or clock source.|
|PLL	|Phase-Locked Loop – generates a higher frequency using HSI or HSE as its input.|

**After reset, the STM32F407 uses HSI (16 MHz) as its system clock by default.** That means the processor starts operating using the internal 16 MHz RC oscillator without needing an external crystal.

But why do STM32 provides both an internal clock source (HSI) and an external clock source (HSE)?
- HSI (Internal clock): It is built inside the microcontroller. No external crystal is required. It is convenient and available immediately after reset.
- HSE (External clock): It uses an external crystal or clock source. It generally provides better frequency accuracy and stability.

Example, If a convenient clock for basic operations is required,then HSI is useful. If an application needs better clock accuracy, HSE may be preferred.

**PLL (Phase-Locked Loop):**
The PLL allows us to generate a higher clock frequency from an input clock source (HSE/HSI). 

For example, the STM32F407 can use HSI or HSE as the PLL input and generate a much higher frequency. In STM32F407, the PLL is useful when the system clock needs to be increased from the default 16 MHz to a higher frequency such as 168 MHz.

To do so, the PLL needs to be configured and the System Clock source needs to be selected as PLL so that the MCU can use the PLL output as its system clock.

The PLL can be configured using these three important parameters / fields in the STM32F407's RCC PLLCFGR register:
-   Stage 1: PLLM: Divides the input clock. Bits 5:0.
-   Stage 2: PLLN: Multiplies the resulting frequency to generate the VCO output. Bits 14:6.
-   Stage 3: PLLP: Divides the VCO output to generate the main PLL output. Bits 17:16.

These fields / bits are configured using bitwise operations in software. The PLL hardware uses their values to generate the clock.

PLLM, PLLN and PLLP are not frequencies. They are division and multiplication factors. The resulting values after applying them are frequencies, measured in MHz.

![alt text](<../screenshots/RCC PLL configuration register (RCC_PLLCFGR).png>)

**1. PLLM : Main PLL division factor:**

- M doesnt stand for Multiplier. Instead, it is the main PLL input division factor.
- It divides the input clock before it enters the [VCO (Voltage Controlled Oscillator)](https://github.com/MythiliSivasubramanian/stm32-learning/blob/setup/docs/05_Clock_Configuration/01_System_Clock_Initialization.md#L203).

![alt text](../screenshots/PLLM.png)

For STM32F407, the VCO input frequency must be between 1 and 2 MHz. The reference manual recommends selecting 2 MHz to limit PLL jitter.

For example, if HSI is selected as the input clock, then 
-   Input clock HSI = 16 MHz. 
-   Required VCO input frequency = 2 MHz.


```text
            Input Clock frequency            16
PLLM = ----------------------------    =   -----   = 8.
       Required VCO input frequency          2

PLLM = 8(division factor and not MHz. )

The input frequency to the next stage (Input to the VCO) is, 

            Input clock     16
          ------------  =  ----- = 2 MHz
             PLLM            8

So,
Input clock = 16 MHz.
PLLM = 8 (division factor).
VCO input frequency = 2 MHz.

```
**2. PLLN — Main PLL multiplication factor:**
- N is the multiplication factor.
- PLLN multiplies the VCO input frequency with the desired system clock frequency (168MHz) to generate the VCO output frequency.
For example, if the VCO input frequency is 2 MHz and PLLN = 168, then
```text
VCO output frequency = VCO input frequency * PLLN
                     = 2 * 168
                     = 336 MHz
                     
So,
VCO input frequency = 2 MHz.
PLLN = 168 (multiplication factor).
VCO output frequency = 336 MHz.
```

**3. PLLP — Main PLL division factor:**
- PLLP divides the VCO output to produce the main PLL output, which can be selected as SYSCLK.
- For STM32F407, the available PLLP values are 2, 4, 6, 8

For example, if the VCO output frequency is 336 MHz and PLLP = 2,
```text
PLL output frequency = VCO output frequency / PLLP

                     = 336 / 2

                     = 168 MHz
So,
VCO output frequency = 336 MHz.
PLLP = 2 (division factor).
PLL output frequency = 168 MHz.

```
### Example : Increasing the system clock from 16 MHz to 168 MHz using PLL
Goal:
- Current system clock = 16 MHz (HSI).
- Desired system clock = 168 MHz.
- Microcontroller = STM32F407VG.
- Maximum specified system clock = 168 MHz.
Want the MCU to operate at 168MHz.

**Sequences:**
Input Clock --> PLLM --> VCO Input ---> PLLN ---> VCO Output ---> PLLP ---> PLL output ---> SYSCLK

- 1. Determine PLLM:
PLLM divides the input clock (HSI or HSE) before it reaches the VCO. For STM32F407, the VCO input must be between 1 and 2 MHz. And 2 MHz is recommended in reference manual. 

Input clock, HSI = 16MHz. As per the reference manual, the input entering the VCO, recommended value is 2 MHz. Therefore,  need to divide 16 MHz by 8, which is 16 / 2 = 8. 

```text
            Input Clock frequency            16
PLLM = ----------------------------    =   -----   = 8.
       Required VCO input frequency          2

PLLM = 8

The input frequency to the next stage is (Input frequency to the VCO),

                                  Input clock     16
    VCO input frequency =       ------------  =  ----- = 2 MHz
                                    PLLM           8
 
So:
- Input clock = 16 MHz
- PLLM = 8
- VCO input = 2 MHz

```
So the VCO receives a 2 MHz input.
            

- 2. Determine the VCO output frequency:

Desired system clock is 168 MHz. PLLP divides the VCO output to obtain the desired system clock. Therefore, the VCO output must be higher than 168 MHz. For STM32F407, as per the reference manual, the VCO output frequency must be between 192 and 432 MHz and the available PLLP values are 2, 4, 6 and 8.

Hence need to choose a valid VCO output frequency that, after division by PLLP, gives the desired 168 MHz.

- If PLLP = 2: VCO output = 168 * 2 = 336 MHz (Within the VCO output range)
- If PLLP = 4: VCO output = 168 * 4 = 672 MHz (Not within the VCO output range)
- If PLLP = 6: VCO output = 168 * 6 = 1008 MHz (Not within the VCO output range)
- If PLLP = 8: VCO output = 168 * 8 = 1344 MHz (Not within the VCO output range)

Only 336 MHz falls within the specified VCO output range of 192–432 MHz.

Therefore, Chosen VCO output frequency = 336 MHz. and PLLP = 2.

- 3: Determine PLLN :

Now VCO input of 2 MHz and have chosen a VCO output of 336 MHz. PLLN multiplies the VCO input frequency to generate the VCO output frequency.
```text
                    Chosen VCO output            336
        PLLN = -------------------------    =  -------   = 168
                    VCO input                    2
    
PLLN = 168 (a multiplication factor, not MHz).
```

- 3. Determine PLLP:
Now, 
- VCO output = 336 MHz.
- Desired system clock = 168 MHz.

PLLP divides the VCO output to produce the PLL output.

```text
                VCO Output                      336
PLLP     =  ------------------------    =   ----------- = 2 
                Desired System Clock            168

So, PLLP = 2.
```
Final PLL configuration:

|   Parameter | Value   |
|-------------|---------|
|   HSI input | 16 MHz  |
|   PLLM      | 8       |
|   VCO input | 2 MHz   |
|   PLLN      | 168     |
|   VCO output| 336 MHz |
|   PLLP      | 2       |
|   PLL output| 168 MHz |

Finally, need to select PLL as the System Clock source so that the MCU uses the 168 MHz PLL output as SYSCLK.


### VCO (Voltage Controlled Oscillator) 
VCO stands for Voltage-Controlled Oscillator. It is a circuit inside the PLL that generates an oscillating clock signal. On  STM32F407, the PLL contains a VCO. Its job is to generate a high-frequency clock internally. The VCO is not another clock source like HSI or HSE. It is part of the PLL circuitry.

```text
Inside the PLL
                        Input clock
                          16 MHz HSI
                             |
                             |
                             v
                PLL frequency configuration
                    PLLM, PLLN and PLLP
                             |
                             |
                             v
                            VCO
            Generates a high-frequency internal clock
                             |
                             |
                             v
                  PLL output → SYSCLK
                  
```
The VCO is not another clock source like HSI or HSE. It is part of the PLL circuitry.

#### Why VCO is required:

The STM32F407 PLL has specific operating frequency limits. According to the STM32F407 reference manual,
- VCO input frequency: 1–2 MHz. 2 MHz is recommendedd.
- VCO output frequency: 192 – 432 MHz.
- Maximum system clock frequency: 168 MHz.

These limits matter because the PLL cannot generate just any arbitrary frequency. Need to configure it within its specified operating range. For example, now the desired system clock is 168 MHz. But the VCO itself must generate a frequency higher than that, because another stage (PLLP) divides the VCO output to produce the final PLL output.

That's the reason VCO exists in this calculation.

#### PLL Calculation Examples:
**Example 1**
Input : HSE = 8 MHz, Required SYSCLK = 80 MHz

**Step 1: Choose VCO input**
VCO input = 2 MHz

**2:  Calculate PLLM**
PLLM = 8 / 2 = 4

**3: Choose PLLP**
PLLP = 4

**4: Calculate VCO output**
VCO output = 80 × 4 = 320 MHz

**5: Calculate PLLN**
PLLN = 320 / 2 = 160

**Final values:**

| Parameter | Value | 
|-----------|-------| 
| HSE       | 8 MHz | 
| PLLM      | 4     | 
| VCO input | 2 MHz | 
| PLLN      | 160   | 
| VCO output| 320 MHz | 
| PLLP      | 4     | 
| PLL output / SYSCLK | 80 MHz | 

**Example 2** 
HSE = 16 MHz, Required SYSCLK = 100 MHz

**1: Choose VCO input**
VCO input = 2 MHz

**2: Calculate PLLM**
PLLM = 16 / 2 = 8

**3: Choose PLLP**
PLLP = 2

**4: Calculate VCO output**
VCO output = 100 × 2 = 200 MHz

**5: Calculate PLLN**
PLLN = 200 / 2 = 100

**Final values:**

| Parameter | Value  | 
|-----------|--------| 
| HSE       | 16 MHz | 
| PLLM      |  8     | 
| VCO input | 2 MHz  | 
| PLLN      |  100   | 
| VCO output| 200 MHz| 
| PLLP      | 2      | 
| PLL output / SYSCLK | 100 MHz | 

**Example 3**
HSE = 25 MHz, Required SYSCLK = 168 MHz

**1: Choose VCO input**
VCO input = 1 MHz

**2: Calculate PLLM**
PLLM = 25 / 1 = 25

**3: Choose PLLP**
PLLP = 2

**4: Calculate VCO output**
VCO output = 168 × 2 = 336 MHz

**5: Calculate PLLN**
PLLN = 336 / 1 = 336

**Final values:**

| Parameter   | Value | 
|-------------|-------| 
| HSE         | 25 MHz| 
| PLLM        | 25    | 
| VCO input   | 1 MHz | 
| PLLN        | 336   | 
| VCO output  | 336 MHz| 
| PLLP        | 2      | 
| PLL output / SYSCLK | 168 MHz | 

**Example 4**
HSE = 12 MHz, Required SYSCLK = 72 MHz

| Parameter | Calculation | Value | 
|-----------|-------------|-------| 
| PLLM      | 12 / 2      | 6     | 
| VCO input | 12 / 6      | 2 MHz | 
| PLLP      | Selected divider     | 4 | 
| VCO output| 72 × 4      | 288 MHz | 
| PLLN      | 288 / 2      | 144   | 
| PLL output| 288 / 4       | 72 MHz | 

**Example 5**
HSE = 16 MHz, Required SYSCLK = 84 MHz

| Parameter | Calculation | Value | 
|-----------|-------------|-------| 
| PLLM      | 16 / 2      | 8     | 
| VCO input | 16 / 8      | 2 MHz | 
| PLLP      | Selected divider | 4 | 
| VCO output | 84 × 4       | 336 MHz | 
| PLLN       | 336 / 2      | 168  | 
| PLL output | 336 / 4      | 84 MHz | 

**Example 6**
HSE = 25 MHz, Required SYSCLK = 96 MHz

| Parameter | Calculation | Value | 
|-----------|-------------|-------| 
| PLLM      | 25 / 1      | 25    | 
| VCO input | 25 / 25     | 1 MHz | 
| PLLP      | Selected divider | 2 | 
| VCO output| 96 × 2      | 192 MHz | 
| PLLN      | 192 / 1     | 192    | 
| PLL output| 192 / 2     | 96 MHz | 

#### RCC (Reset and Clock Control) registers:

Moving from understanding clock calcu lations to configuring the actual STM32F407 hardware using registers. RCC stands for Reset and Clock Control. It is a peripheral inside the STM32F407 that manages the device's clock system.

RCC is responsible for:
- Enabling and disabling clock sources such as HSI, HSE and PLL.
- Configuring PLL parameters.
- Selecting the system clock source.
- Configuring clock prescalers.
- Enabling peripheral clocks.

**Clock configuration as a sequence:**
1. Enable the required clock source.
2. Wait until that clock source is ready.
3. Configure the PLL parameters.
4. Enable the PLL.
5. Wait until the PLL is ready.
6. Select PLL as the system clock.

#### RCC_CR : RCC Clock Control Register:
Its purpose is to control the main clock sources, including HSI, HSE and PLL.

![alt text](<../screenshots/RCC clock control register (RCC_CR).png>)

Some important bits are:
| Bit	| Name	  | Purpose     | 
|------|--------|-------------| 
| 0	| HSION  | Enable HSI  | 
| 1	| HSIRDY | HSI ready status | 
| 16	| HSEON  | Enable HSE | 
| 17	| HSERDY | HSE ready status | 
| 24	| PLLON  | Enable PLL | 
| 25	| PLLRDY | PLL ready status | 

**Enabling a clock and checking whether it is ready are two different things.**  Example,
- Set HSEON to enable HSE.
- Wait until HSERDY becomes 1.
This distinction is essential in clock initialization.

```c RCC->CR |= (1U << 16);```  Bit 16 (HSEON) = 1 -> Requests HSE to turn onby setting the bit 16 to 1. However this doesnt gurantee that this clock is stable and ready to use. Need to wait until the bit 17 of RCC_CR is 1. 

- Bit 17 (HSERDY) = 1 -> Indicates HSE is ready. To wait until HSE is ready, the below snippet can be used,
```c
while (!(RCC->CR & (1U << 17)))
{
    // Wait until HSE is ready
}
```
In above snippet, ! is used because,
- While bit 17 is 0, the condition is true, so the loop continues.
- When bit 17 becomes 1, the condition becomes false, so the loop exits.

### RCC_CR and HSI:
After MCU reset, HSI is already enabled and selected as the default system clock on STM32F407. And later, when HSI needs to be used, the respective clock source bit 0 needs to be enabled and bit 1 indicates the readiness of the clock.
```c RCC -> CR |= (1U << 0): ``` sets / enables the bit 0 of RCC_CR. To wait until HSI is ready, the below snippet can be used,
```c
while(!(RCC->CR & (1U << 1)))
{
       // Wait until HSI is ready
}
```

#### RCC_PLLCFGR :
Its the PLL Configuration Register. It contains the configuration fields for,
- PLLM – Input clock divider.
- PLLN – VCO multiplier.
- PLLP – PLL output divider.
- PLLSRC – Selects HSI or HSE as the PLL input source.

1.     RCC_CR -> Enables the PLL.
2.     RCC_PLLCFGR -> Configures the PLL parameters.

Example:
To configure PLLM = 8, need to configure the respective bits of RCC-> RLLCFGR. RCC_CR is used to enable/disable clock sources and and indicates its readiness. PLLCFGR register is used to configure the PLL parameters if PLL is enabled in RCC_CR. 
RCC_CR does not select the system clock source, it enables/disables clock sources and indicates their readiness. The actual system clock selection is done using RCC_CFGR.

| Register	| Purpose                                            | 
|-------------|----------------------------------------------------| 
| RCC_CR	| Enable clock sources and check readiness           |   
| RCC_PLLCFGR	| Configure PLL parameters (PLLM, PLLN, PLLP, PLLSRC)| 
| RCC_CFGR	| Select SYSCLK source and configure clock prescalers| 

![alt text](<../screenshots/RCC PLL configuration register (RCC_PLLCFGR).png>)

In RCC_PLLCFGR, PLLM occupies bits [5:0]. Inorder to configure PLLM = 8,

```c
RCC->PLLCFGR &= ~(0x3FU);
RCC->PLLCFGR |= 8U;
```
Bits [5:0] must be cleared before writing the new PLLM value like simply using RCC->PLLCFGR |= 8U; PLLM occupies bits [5:0] in RCC_PLLCFGR. Suppose those bits currently contain, 101101 but PLLM needs to be 8 (binary 001000). Cannot use simply |= 8U, because OR does not clear existing bits. For example,
```text
  101101
| 001000
--------
  101101
```

The result is not 001000. Therefore, need to first clear the six PLLM bits and then write the new value.
**0x3FU:** Hexadecimal 0x3F in binary is, 0x3F = 0011 1111. For six PLLM bits, we can represent it as, 00111111. The ~ operator is the bitwise NOT operator. It flips every bit,
```text
  00111111
~ --------
  11000000
  ```
So, ~(0x3FU) creates a mask with zeros in bits [5:0] and ones in the other bits. When its done AND, this mask with the register, bits [5:0] become zero, while all other bits remain unchanged. The number 8 in binary is 8 = 001000. The U suffix simply tells the compiler that 8 is an unsigned integer. It doesn't change the binary value.