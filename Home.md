Welcome to the Nucleo-G071RB_EXTI_UART_Wakeup wiki!

This project will show you the different power modes that you can enter and wake up from an external interrupt from a GPIO and UART reception.
| Power Mode | Description | Clock Needed
| --- | --- | --- |
Sleep mode | Can wake up from any interrupt | 
Stop mode | Can wake up from any EXTI. You can wake up from specific peripheral events. | UART must be configure with HSI
Standby mode | Wake up from WKUP pin edge, RTC event, TAMP event, external reset on NRST pin, IWDG reset
Shutdown mode | Wake up from WKUP pin edge, RTC event, TAMP event, external reset on NRST pin