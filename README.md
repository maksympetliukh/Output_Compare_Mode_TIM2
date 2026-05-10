# General Purpose Timer Output Compare Mode

### What this project is
This project is created to explore how output compare mode works. Its architecture
and logic.
This project is developed according to online course Mastering Microcontroller: Timers, PWM, CAN, Low Power(MCU2) by Kiran Nayak (FastBit Embedded Brain Academy).

### What actually this program does
- Sets TIM2 as general purpose timer
- configures TIM2 at Output Compare Mode
- configures all TIM2 channels as Output Channels (CH1-CH4)
- configures TIM2 at Output Toggling Mode
- configures CH1 (PA0) to toggle itself with 500 Hz frequency
- configures CH2 (PA1) to toggle itself with 1000 Hz frequency
- configures CH3 (PA2) to toggle itself with 2000 Hz frequency
- configures CH4 (PA3) to toggle itself with 4000 Hz frequency

### How to calculate required toggling frequency
We need to toggle pin every CCR and signal frequency match.

2 toggles = 1 full period.
Here is an example for CH1 (500 Hz), it is equal to 1000 ticks.
```bash
step = TIM_CLK / (2 * target_freq);
step = 1000000 / (2 * 500);
```
### How to measure and check it
In this project I used FNIRSI 2C53T 50 MHz oscilloscope.
It shows:
- 500 Hz at CH1 (PA0)
- 1 kHz at CH2 (PA1)
- 2 kHz at CH3 (PA2)
- 3.99 kHz at CH4 (PA3)

![500 Hz](images/Pasted%20image%20(3).png)
![1 kHz](images/Pasted%20image%20(4).png)
![2 kHz](images/Pasted%20image.png)
![3.99 kHz](images/Pasted%20image%20(2).png)

### Used devices
- MCU: **STM32F407VET6**
- CPU: **ARM Cortex-M4**
- Debugger: **WeAct 1.0**
- Oscilloscope: **50 MHz FNIRSI 2C53T**

### Used software and documentation
- Programming Language: **C**
- Implementation: **HAL**
- IDE: **CLion**
- STM32 Project editor: **STM32CubeMX**
- Reference Manual: **RM0090**

