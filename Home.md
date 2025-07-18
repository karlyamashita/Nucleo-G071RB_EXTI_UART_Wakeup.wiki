Welcome to the Nucleo-G071RB_EXTI_UART_Wakeup wiki!

This project will show you the different power modes that you can enter and wake up from an external interrupt from a GPIO and UART reception.
| Power Mode | Description |
| --- | --- |
Sleep mode | You can wake up from any interrupt
Stop mode | You can wake up from any EXTI. You can wake up from specific peripheral events.
Standby mode | WKUP pin edge, RTC event, TAMP event, external reset on NRST pin, IWDG reset
Shutdown mode | WKUP pin edge, RTC event, TAMP event, external reset on NRST pin