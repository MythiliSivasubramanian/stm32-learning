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

##### Configuring PLLN

![alt text](<../screenshots/RCC PLL configuration register (RCC_PLLCFGR).png>)
![alt text](../screenshots/PLLN_bits.png)

In RCC_PLLCFGR, the PLLN field occupies bits [14:6] (9 bits).
For example, if we need to configure PLLN = 168, (in binary 010101000) need to place this value starting at bit 6. 
```c
RCC -> PLLCFGR &= ~(0x1FFU << 6);
RCC -> PLLCFGR |= (168U << 6);
```

1. 0x1FFU creates a 9-bit mask.
2. << 6 shifts that mask into bits [14:6].
3. ~ inverts the mask.
4. &= clears only the PLLN field.
5. 168U << 6 positions the new PLLN value correctly. The shift determines where the value is placed inside the register. 168U -> starts at bit 0, overlapping the PLLM field. 168U << 1 -> starts at bit 1, still overlapping PLLM. 168U << 6 -> starts at bit 6, correctly positioning the value in PLLN [14:6].
6. |= writes the new value.

Thus preserving PLLM and other bits.

##### Configuring PLLP:

PLLP occupies bits [17:16] in RCC_PLLCFGR.

![alt text](<../screenshots/PLLP bits.png>)

Here the register doesn't store the actual divider directly. It stores an encoded value. For example, to configure PLLP = 4, 
```c
RCC -> PLLCFGR &= ~(3U << 16);
RCC -> PLLCFGR |= (1U << 16);
```

- Clear bits [17:16].
- Write 01 into bits [17:16].
- This selects a division factor of 4.

##### PLLSRC – Selecting the PLL input clock:
In RCC_PLLCFGR, bit 22 is PLLSRC.
It selects the clock source supplied to the PLL.

| PLLSRC bit	Input clock
|-------------|------------| 
| 0	| HSI (16 MHz)| 
| 1	| HSE| 

Example, to select HSE as PLL Source,

```c
RCC -> PLLCFGR |= (1U << 22);
```
To select HSI as PLL Source,

```c
RCC -> PLLCFGR &= ~(1U << 22);
```

**Summary:**

| Field	| Register bits	| Purpose| 
|-------------|--------------------|--------| 
| PLLM	| [5:0]	| Input clock divider| 
| PLLN	| [14:6]	| VCO multiplier| 
| PLLP	| [17:16]	| PLL output divider| 
| PLLSRC	| [22]	| Selects HSI or HSE| 

**The PLL parameters must be configured before PLL is enabled as Input source.  If we enable PLL before configuring the PLL parameters, then the existing / old PLL parameters will be used and it may be inaccurate from the desired frequency. Additionally, on STM32F407, the PLL configuration registers cannot be modified while the PLL is enabled (PLLON = 1). Need to disable it and wait until PLLRDY = 0 before changing its configuration.

So the sequence is,
1. Disable PLL (PLLON = 0).
2. Wait until PLL is disabled (PLLRDY = 0).
3. Configure PLLM, PLLN, PLLP and PLLSRC.
4. Enable PLL (PLLON = 1).
5. Wait until PLL is ready (PLLRDY = 1).

##### Complete clock initialization sequence:

Before writing code, need to understand one more important concept - RCC_CFGR – Clock Configuration Register.

- RCC_CR controls clock enable and readiness.
- RCC_PLLCFGR configures PLL parameters.
- RCC_CFGR selects the system clock source.

In RCC_CFGR, bits [1:0] are called SW (System Clock Switch).

![alt text](<../screenshots/RCC_CFGR bits.png>) ![alt text](../screenshots/RCC_CFGR.png)

| SW bits	Selected SYSCLK | 
|--------|----------------| 
| 00	| HSI| 
| 01	| HSE| 
| 10	| PLL| 
| 11	| Reserved| 

Enabling the PLL does not automatically select it as SYSCLK. There are two separate operations, 
1. Enable PLL and wait for PLLRDY = 1.
2. Select PLL as SYSCLK by setting SW[1:0] = 10 in RCC_CFGR.

SW is the requested clock source, while SWS (bits [3:2]) indicates the clock source actually selected by the hardware.

| Field	Bits | Purpose                               | 
|-----------|----------------------------------------| 
| SW	[1:0]	| Requests the system clock source       |
| SWS	[3:2]	| Reports the actual system clock source | 

For PLL,
- SW = 10 -> Request PLL.
- SWS = 10 -> Hardware confirms PLL is being used.

1. SW – System Clock Switch (bits [1:0])
SW is a control field. We write to it to request which clock source should become SYSCLK. For example,
```c
RCC -> CFGR &= ~(3U << 0);  // Clears SW[1:0]
RCC -> CFGR |=  (2U << 0);  // Selects PLL
```
This tells the hardware, that PLL should be the system clock.

2. SWS – System Clock Switch Status (bits [3:2])
SWS is a status field. We read it to find out which clock source the hardware is actually using. We do not write to SWS. Hardware updates it.

| SWS [3:2] | 	Actual SYSCLK| 
|-----------|----------------| 
| 00	| HSI
| 01	| HSE
| 10	| PLL
| 11	| Reserved

To check whether the switch to PLL has completed,
```c
while ((RCC -> CFGR & (3U << 2)) != (2U << 2))
{
    // Wait until PLL is selected as SYSCLK
}
```
- SW  -> Write (request).
- SWS -> Read (confirmation).

**When do we use SW and SWS in RCC_CFGR:**
During clock initialization:
1. Configure and enable PLL.
2. Wait for PLLRDY = 1.
3. Write 10 into SW[1:0].
4. Read SWS[3:2] until it becomes 10.
5. Continue with the rest of the initialization.

Example,
Suppose when SW is set as SW = 10 (PLL), but SWS still reads 00. Then it means that the processor is actually using HSI as SYSCLK. So, the processor is still running on HSI. The clock switch has not completed yet. Hence, We poll SWS until it reports 10,

```c
while ((RCC -> CFGR & (3U << 2)) != (2U << 2)) 
{
    // Wait until PLL becomes SYSCLK
}
```

##### AHB and APB prescalers:
Once SYSCLK is selected, it can be divided to generate clocks for different parts of the microcontroller. For example, If SYSCLK is 168 MHz, should the AHB bus must also run at 168 MHz, or can its frequency be different? The AHB bus frequency can be lower than or equal to SYSCLK, but it cannot be higher than SYSCLK.

On the STM32F407,
- SYSCLK is the system clock.
- AHB prescaler (HPRE) divides SYSCLK to generate HCLK.
- HCLK is the clock supplied to the AHB bus and core.

For example, if SYSCLK = 168 MHz,

###### Prescaler:
A prescaler is a circuit that divides the frequency of a clock signal. Think of it as a frequency divider. For example, imagine a clock running at 100 MHz. If a prescaler is set to divide it by 2, then 100 / 2 = 50 MHz. Then the resulting clock runs at 50 MHz. That's all a prescaler does - it divides the clock frequency. But why is is needed in Embedded / STM32? Because, different parts of a microcontroller have different maximum operating frequencies. For example,
- The processor core can operate at a high frequency.
- Some buses and peripherals have lower maximum frequency limits. 
Hence maximum system clock frequency to cannot be provided to everything. Prescalers are used to reduce the frequency where neccessary.

Example: If the input clock is 120 MHz and if we dont require AHB bus to operate at 120 MHz, but with lower frequency of 30MHz, then the prescaler is 4. Because 120 / 4 = 30 MHz, which is the output frequency for the AHB bus.

More on prescaler configuration later.

#### How the clocks are connected:
```c

              Clock sources
                HSI / HSE
                    |
                    |
                    v
            PLL (optional)
      Generates a different frequency
                    |
                    |
                    v
                 SYSCLK
                System clock
                    |
                    |
                    v                   
            AHB prescaler
                    |
                    |
                    v
                  HCLK

```
So far, 
1. HSI or HSE can provide the clock source.
2. PLL can be used to generate a higher or different frequency.
3. One selected clock becomes SYSCLK.
4. The AHB prescaler divides SYSCLK to produce HCLK.

#### HCLK:
HCLK stands for AHB clock. AHB stands for Advanced High-performance Bus. Assume HCLK as the clock that drives the AHB bus and the processor's clock domain. The AHB bus connects the processor and various high-speed parts of the microcontroller to memory and peripherals.

```text
            SYSCLK
HCLK = -----------------
           AHB Prescaler
```

Example, Suppose, if  SYSCLK = 168 MHz and AHB prescaler = 2, then HCLK = 168 / 2 = 84 MHz. So the processor's clock domain and AHB bus receive an 84 MHz clock. 

SYSCLK is the selected system clock source; HCLK is the clock after the AHB prescaler.

#### APB1 and APB2 clocks:

STM32F407 has two peripheral buses:
- APB1 – Advanced Peripheral Bus 1.
- APB2 – Advanced Peripheral Bus 2.
These buses connect different peripherals to the microcontroller.

Their clock frequencies are:
- PCLK1 = APB1 clock
- PCLK2 = APB2 clock

Both are derived from HCLK using their own prescalers.
```text
                              HCLK
                                |
                                |
                                v

APB1 prescaler                                  APB2 prescaler
Divides HCLK                                      Divides HCLK
    |                                                 |
    |                                                 |
    v                                                 v
  PCLK1                                             PCLK2
  
```
For STM32F407VG,
- APB1 maximum frequency = 42 MHz.
- APB2 maximum frequency = 84 MHz.

This is why sometimes APB prescalers  are required even when HCLK is running at 168 MHz.


```text
                            HSE -> PLL
                             168 MHz
                                |
                                |
                                v
                          SYSCLK = 168 MHz
                                |
                                |
                                v
                        AHB prescaler ÷ 1
                                |
                                |
                                v
                        HCLK = 168 MHz
                                |
                                |
                                v
APB1 ÷ 4                                          APB2 ÷ 2
  |                                                 |
  |                                                 |
  v                                                 v
PCLK1                                             PCLK2
42 MHz                                            84 MHz

```
The APB1 and APB2 prescalers are configured in RCC_CFGR, just like the AHB prescaler.
- HPRE: AHB prescaler — bits [7:4].
- PPRE1: APB1 prescaler — bits [12:10].
- PPRE2: APB2 prescaler — bits [15:13].

##### Working of Clocks inside MCU

Understanding how these clocks work inside the microcontroller. Basically, a clock is a periodic electrical signal that continuously switches between LOW and HIGH.

Each transition provides timing information to digital circuits. For example, the processor uses clock cycles to coordinate operations such as,
- Fetching instructions.
- Executing instructions.
- Moving data.
- Communicating with other internal components.
Without a clock, these synchronous operations would not have a common timing reference. Now, what happens when a clock is configured for example as, 
- HSE = 8 MHz
- PLL output = 168 MHz
- SYSCLK source = PLL

The PLL generates a 168 MHz clock signal. When we select PLL as SYSCLK, we are telling the STM32 clock circuitry to Use this 168 MHz signal as the system clock. The clock signal is then distributed through the internal clock tree.

But why do we dervie HCLK from SYSCLK? Its because, the processor core and AHB bus need a clock. The AHB prescaler determines the frequency supplied to this clock domain. Why should we dervie PCKL1 and PCKL2? Now consider peripherals such as USART, SPI, I2C, Timers. These peripherals are connected to different internal buses.

STM32F407 has two APB bus domains:
- APB1
- APB2
Their clocks are derived from HCLK through separate prescalers. For example:

| Clock	 | Frequency | 
|--------|-----------| 
| SYSCLK | 	168 MHz  | 
| HCLK	 | 168 MHz   | 
| PCLK1	 | 42 MHz    | 
| PCLK2	 | 84 MHz    | 

This means peripherals on APB1 receive their bus clock at 42 MHz, while peripherals on APB2 receive theirs at 84 MHz.A peripheral's bus clock is used for its register interface and internal timing. Some peripherals have additional clock sources or clock generation rules later. 

**APB prescalers divide HCLK, not SYSCLK directly.**
Example:
Suppose, if configured as below, 
- SYSCLK = 168 MHz
- AHB prescaler = 2
- APB1 prescaler = 2
- APB2 prescaler = 4
then 1. HCLK, PCLK1, PCLK2  are calculated as, 
```text
          SYSCLK                168
HCLK  = --------------    =  ------------ = 84 MHz
        AHB Prescaler           2
        
        
              HCLK              84
PCLK1  = --------------   = -----------  = 42 MHz
          APB1 prescaler        2
          
          
              HCLK              84
PCLK2  = --------------   = -----------  = 21 MHz
          APB2 prescaler        4

APB prescalers divide HCLK, not SYSCLK directly. 
```

Assume HCLK as the clock distributed to the processor and AHB domain. APB1 and APB2 receive derived, slower clock signals for their respective peripheral bus domains. 

The prescalers don't make the original SYSCLK slower. They generate slower clock signals from it, so different parts of the microcontroller can operate at suitable frequencies.

#### Peripheral Clock Enable using RCC:

Why is it required to enable the GPIOA clock through RCC before configuring GPIOA registers? Peripherals don't necessarily have completely independent clock sources. They receive their clocks through the microcontroller's clock distribution system, via buses such as AHB1, APB1 and APB2. For example, GPIOA is connected to the AHB1 bus.

```text
              GPIOA clock path

                  SYSCLK
                    |
                    |
                    v
              AHB prescaler
                  HCLK
                    |
                    |
                    v
                AHB1 bus
                    |
                    |
                    v
RCC AHB1 peripheral clock enable
    
        GPIOA receives its clock
        
```
RCC_AHB1ENR actually controls the clock supply to individual AHB1 peripherals. For example, RCC -> AHB1ENR |= (1U << 0); sets bit 0, GPIOAEN, enabling the GPIOA clock. It does not change the HCLK frequency. It enables or disables the clock supplied to GPIOA.

Suppose if GPIOA and GPIOC clocks needs to be enabled simultaneously, then
```c
RCC -> AHB1ENR |= (5U); 

or more explicitly as  

RCC -> AHB1ENR |= (1U << 0) | (1U << 2);
```

Enabling the clocks of GPIOA, GPIOB, GPIOC simultaneously as,
```c
RCC -> AHB1ENR |= (7U);

or

RCC -> AHB1ENR |= (1U << 2) | (1U << 1) | (1U << 0);
```

But what happens when a peripheral clock is disabled? For example, ```c RCC -> AHB1ENR &= ~(1U << 0);``` disables the clock of GPIOA. When the  peripheral clock is disabled, even if its MODE register is configured, it wont work as expected. When the GPIOA clock is disabled, its peripheral interface is not clocked normally. Consequently, cannot rely on GPIOA register accesses or configuration to work as intended.

Some of the RCC peripheral clock enable registers:

| RCC register	| Bus	| Examples| 
|---------------|-----|---------| 
| AHB1ENR	| AHB1	| GPIOA, GPIOB, GPIOC| 
| APB1ENR	| APB1	| USART2, I2C1, SPI2| 
| APB2ENR	| APB2	| USART1, SPI1, TIM1| 

#### Peripheral clock gating and power consumption:

Clock gating means controlling whether a clock signal is supplied to a particular peripheral. For example, consider STM32F407 and its GPIOA peripheral. GPIOA receives its clock through the AHB1 bus. The RCC peripheral clock enable register controls whether the clock is supplied to GPIOA. ```c RCC->AHB1ENR |= (1U << 0);  // Enable GPIOA clock ```
When bit 0 (GPIOAEN) is set, the GPIOA clock is enabled. ```c RCC->AHB1ENR &= ~(1U << 0); // Disable GPIOA clock```The clock supply to GPIOA is gated off.

But why is clock gating necessary? Assuming an application uses GPIOA, USART1, SPI1 and I2C1. But later its found that the application never uses I2C1. If the I2C1 peripheral clock left enabled unnecessarily, its clocked circuitry may continue consuming dynamic power even though the application isn't using it. Hence the respective clock can be disabled. The benefit is reduced dynamic power consumption.

| Operation	| Result | 
|-----------|--------------| 
| Disable peripheral clock	| Stops the clock supplied to that peripheral | 
| Disable system clock	| Changes or stops the system's main clock, depending on configuration | 
| Enter low-power mode	| Puts the MCU into a reduced-power operating state| 

Clock gating is one technique used to reduce power consumption. It is not the same as putting the entire microcontroller into sleep mode.

#### APB bus clock vs internal peripheral clock:

A peripheral such as USART2 is connected to APB1. Its bus clock is PCLK1. If PCLK1 is 42 MHz, does that automatically mean every peripheral connected to APB1 operates internally at exactly 42 MHz? The peripheral's internal operating clock is not necessarily identical to its APB bus clock. For example, STM32F407 timers have a special clocking rule,

- If the APB prescaler is 1, timer clock = PCLK.
- If the APB prescaler is greater than 1, timer clock = 2 × PCLK.

This means a timer connected to APB1 can receive a 84 MHz timer clock even though PCLK1 is only 42 MHz. 

**Example:**
Suppose,
- HCLK = 168 MHz
- APB1 prescaler = 4
- PCLK1 = 42 MHz

Since APB1 prescaler is greater than 1, the timer clock for PCLK1 = 2 * PCLK1 = 2 * 42 = 84 MHz. 

**STM32F407 timer clock rule :**
| APB prescaler	| Timer clock | 
| ÷1	| PCLK | 
| Greater than ÷1	| 2 × PCLK | 

For example:
- APB1 prescaler ÷4 -> PCLK1 = 42 MHz -> APB1 timer clock = 84 MHz.
- APB2 prescaler ÷2 -> PCLK2 = 84 MHz -> APB2 timer clock = 168 MHz.
It allows timers to operate at a higher frequency even when the APB bus is running at a lower frequency to satisfy its maximum frequency limit.

**Example 2:**
Suppose:
- HCLK = 168 MHz
- APB2 prescaler = 1
- PCLK2 = 168 MHz (Maximum operating limit is 84MHz)
APB2 prescaler ÷1 would give PCLK2 = 168 MHz, which is invalid.

Here, the PCLK2 cannot be 168Mhz since its maximum operating limit is 84MHz and thus, APB2 prescaler will be then 2, and therefore PCLK2 = HCLK / APB2 Prescaler = 168 / 2 = 84 MHz (Valid, within maximum  operating limit). Then the timer connected to APB2 will receive clock frequency of 2 * PCLK2 = 2 * 84 = 168 MHz. 

**Compare these two configurations:**

| Parameter	| Configuration A	| Configuration B| 
|-----------|-----------------|----------------| 
| HCLK	| 168 MHz	| 168 MHz| 
| APB2 prescaler	| ÷2	| ÷1| 
| PCLK2	| 84 MHz	| 168 MHz| 
| Timer clock	| 168 MHz	| 168 MHz| 
| Valid?	| Yes	| No (PCLK2 above maximum value| 

The APB bus maximum frequency and the timer's maximum operating frequency are separate specifications

#### Clock relationships:
```text
Input Clock source(HSI (Max 16MHz/ HSE (4 -26MHz)/ PLL (24MHz - 168MHz))
                                  |
                                  |
                                  v
                          SYSCLK (Max 168 MHz)
                                  |
                                  |
                                  v                          
                  AHB prescaler (frequency divider)
                   HCLK (HCLK = SYSCLK / AHB Prescaler) 
                                  |
                                  |
                                  v
APB1 prescaler                                      APB2 prescaler
    |                                                   | 
    |                                                   | 
    v                                                   v
  PCLK1                                               PCLK2 
Max 42 MHz                                          Max 84 MHz
    |                                                   | 
    |                                                   | 
    v                                                   v
Timer clock rule                                  Timer clock rule
APB1 timer clock                                  APB2 timer clock
  If APB1 prescaler = 1,                              If APB2 prescaler = 1, APB2 timer clock = PCLK2
  APB1 timer clock = PCLK1                            else, APB2 timer clock = 2 * PCLK2
  else, APB1 timer clock = 2 * PCLK1

The timer clock is not necessarily the timer's final counting frequency. A timer has its own prescaler register (TIMx_PSC).

                f_timer
f_counter = -------------
                PSC + 1

```
#### Timer Prescaler (PSC):
As discussed above, the timer receives its input clock from the APB timer clock rule. But the timer may not need to count at that full frequency. This is where its own prescaler comes in. ie, The timer clock is not necessarily the timer's final counting frequency. A timer has its own prescaler register (TIMx_PSC) inside each STM32 timer. For example,
- TIM2 has TIM2_PSC.
- TIM3 has TIM3_PSC.
- TIM4 has TIM4_PSC.

Unlike the AHB and APB prescalers, which configure the MCU's bus clock distribution, the timer prescaler is configured by us, in our application code.

Need to choose its value based on the timing we want our timer to achieve.

So, what does the timer prescaler do? The timer prescaler divides the incoming timer clock before it reaches the counter. In STM32F407VG,

```text
                f_timer
f_counter = -------------
                PSC + 1
```
Its PSC + 1, because the PSC register value is one less than the actual division factor.

**Example:**
Suppose:
- Timer input clock = 84 MHz
- PSC = 83, then 
```text
                84 MHz
f_counter = -------------   = 1 MHz
                83 + 1 
                

```
So the timer counter increments once every microsecond.

**Why another prescaler (Timer PSC) is required?**

Assuming that a timer receives an 84 MHz clock. That means its counter could increment 84 million times per second if no timer prescaling is applied. But suppose we want the counter to increment once every microsecond. Do we really need it to count 84 million times per second? No! Hence, can configure the timer prescaler to slow down the counter.

**Example:**
```text
Timer clock = 84 MHz

                      84 MHz timer input clock
                                  |
                                  |
                                  v                  
                      TIMx_PSC = 83 (divide by 84)

                        1 MHz counter clock

        The counter now increments once every 1 microsecond.
```
The formula is
```text

                f_timer
f_counter = -------------
                PSC + 1
```

But how is the Timer prescaler choosen? We can choose it based on the timing requirement of our application. For example,

| Requirement | Desired counter frequency | 
|-------------|---------------------------| 
| Increment every 1 second	| 1 Hz | 
| Increment every 1 millisecond	| 1 kHz| 
| Increment every 1 microsecond	| 1 MHz | 


Suppose our timer input clock is 84 MHz and we want a 1 MHz counter frequency.
```text
        84 MHz
PSC = ----------  - 1
        1 MHz
        
        
PSC = 83

```
We write 83 into the timers PSC register. But why is it required to calculate SYSCLK, HCLK and PCLK beforehand? Because the timer prescaler cannot choose its input clock. The clock tree determines the clock supplied to the timer. Timer prescaler only divides that supplied clock.

| Clock configuration	| Who determines it?	| Purpose | 
|---------------------|---------------------|---------| 
| SYSCLK	| MCU clock configuration	| Main system clock| 
| HCLK	| AHB prescaler	| AHB and core clock domain | 
| PCLK1/PCLK2	| APB prescalers	| Peripheral bus clocks| 
| Timer clock	| Hardware APB timer rule	| Supplies the timer| 
| TIMx_PSC	| application	| Controls timer counter frequency| 

So, the clock tree is calculated to understand the timer's available input frequency. Then the PSC is calculated to achieve the timing required by the application.

**Example:**
Suppose,
- HCLK = 168 MHz
- APB1 prescaler = ÷4
- PCLK1 = 42 MHz
- Timer connected to APB1
The timer counter should increment once every microsecond.

Since the APB1 Prescaler is greater than 1, the timer input frequency = 2 * PCLK1 = 2 * 42 MHz = 84 MHz. And the timer should increment once every second. So,

- Timer input clock = 84 MHz
- Desired counter frequency = 1 MHz (one increment per microsecond)

```text
          f(timer)
PSC = ------------------ - 1
          f(counter)
          
          84
PSC =  -------- - 1
          1
          
    = 83 MHz.
    
```

This can be configured as, ```c TIM2 -> PSC = 83U;```` 
- APB prescaler determines the timer input clock.
- TIM2_PSC determines how frequently the timer counter increments.

The 3 clock domains and what they actually supply:

| Clock	| What it supplies           | 
|-------|----------------------------| 
| HCLK	| Cortex-M4 core and AHB bus | 
| PCLK1	| APB1 peripheral bus | 
| PCLK2	| APB2 peripheral bus | 

- GPIO peripherals are connected to AHB1.
- USART2 is connected to APB1 but USART1 is connected to APB2.
- Timers have the additional APB timer clock rule as learned above.

**Example :**
Suppose if configure as,
- SYSCLK = 168 MHz
- AHB prescaler = ÷1
- APB1 prescaler = ÷4
- APB2 prescaler = ÷2
What would be the requesting frequencies of, 
1. HCLK
2. PCLK1
3. PCLK2

SYSCLK = 168 MHz (Max 168 MHz, hence valid)
1.  HCKL = SYSCLK / AHB Prescaler = 168 / 1 = 168 MHz. 
2.  PCLK1 = HCKL / APB1 Prescaler = 168 / 4 = 42 MHz. (Valid, Max 42 MHz)
3.  PCLK2 = HCKL / APB2 Prescaler = 168 / 2 = 84 MHz. (Valid, Max 84 MHz)

Now, Calculating the timer clocks using the above configurations,
- APB1 prescaler = ÷4
- APB2 prescaler = ÷2
- PCLK1 = 42 MHz
- PCLK2 = 84 MHz

What would be the timer clock frequencies for,
1. A timer connected to APB1?
2. A timer connected to APB2?

1. Timer connected to APB1: If APB1 prescaler is greater than 1, then timer input clock frequency = 2 * PCLK1 = 2* 42 MHz = 84 MHz.

2. Timer connected to APB2 : If APB2 prescaler is greater than 1, then timer input clock frequency = 2 * PCLK2 = 2* 84 MHz = 168 MHz.

#### Flash memory latency (wait states):

When the processor runs at a higher frequency, Flash memory needs additional wait states so that the CPU can fetch instructions reliably. This is especially important when switching the STM32F407 to 168 MHz. Lets understand why, how many wait states are needed, and which register controls them before writing the clock initialization code.

STM32F407 has,
- Cortex-M4 processor.
- Flash memory, where program instructions are stored.
- SRAM, which is used for runtime data and can also hold executable code.
When the processor executes the program, it needs to fetch instructions from memory.

Assuming,
- CPU clock = 168 MHz.
- Flash memory cannot provide instruction data quickly enough for every CPU clock cycle at that frequency.
What happens if the CPU requests instructions faster than Flash can provide them? The CPU may need to wait until the instruction data is available. These additional waiting cycles are called Flash wait states. 

![alt text](../screenshots/FLASH_ACR.png) ![alt text](../screenshots/FLASH_ACR_Bits.png)

But how are these wait states configured?  The STM32F407 has a Flash Access Control Register ```text FLASH_ACR```. Its latency field is LATENCY[2:0] — bits 2:0. These fields controls the number of Flash wait states. Exampole, FLASH->ACR |= (5U << 0); sets the latency field to 5 wait states, assuming the field was previously cleared.

```c
FLASH -> ACR &= ~(7U << 0);
FLASH -> ACR |=  (5U << 0);
```
Above snipped is the safer way to configure the field. 

#### STM32F407 Flash wait state requirements:
For the STM32F407 at its specified voltage range, the typical latency table is, 

| SYSCLK frequency	| Flash wait states| 
|-------------------|------------------| 
| 0–30 MHz	| 0 | 
| 30–60 MHz	| 1 | 
| 60–90 MHz	| 2 | 
| 90–120 MHz	| 3 | 
| 120–150 MHz	| 4 | 
| 150–168 MHz	| 5 | 

At 168 MHz,  5 wait states are required. 



#### When should Flash latency configured:
**Before switching the system clock to a higher frequency.** 
1. Configure Flash latency for 168 MHz.
2. Configure voltage scaling as required.
3. Configure and enable PLL.
4. Wait for PLL ready.
5. Switch SYSCLK to PLL.
6. Verify that PLL is selected.
This avoids running the processor at a frequency that the Flash access configuration cannot support.

Need to configure Flash latency before increasing SYSCLK because the processor must be able to fetch instructions reliably at the new frequency. If switched to 168 MHz first and configure Flash latency afterwards, the processor could attempt to fetch instructions faster than Flash can supply them.