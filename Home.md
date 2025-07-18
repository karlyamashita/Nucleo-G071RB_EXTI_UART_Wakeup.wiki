Welcome to the Nucleo-G071RB_EXTI_UART_Wakeup wiki!

This project will show you the different power modes that you can enter and wake up from an external interrupt from a GPIO and UART reception.
| Power Mode | Description | Clock Needed
| --- | --- | --- |
Sleep mode | Can wake up from any interrupt | 
Stop mode | Can wake up from any EXTI. You can wake up from specific peripheral events. | UART must be configure with HSI
Standby mode | Can wake up from any SYS_WKUP pin configured as EXTI. Wake up from WKUP pin edge, RTC event, TAMP event, external reset on NRST pin, IWDG reset
Shutdown mode | Can wake up from any SYS_WKUP pin configured as EXTI. Wake up from WKUP pin edge, RTC event, TAMP event, external reset on NRST pin

### Sleep Mode
* Because SysTick is an interrupt, we have to suspend it prior to entering sleep mode, else SysTick will wake up the STM32
```
void EnterSleepMode(void)
{
	HAL_SuspendTick();

	LED_Off();

	HAL_PWR_EnterSLEEPMode(PWR_LOWPOWERREGULATOR_ON, PWR_SLEEPENTRY_WFI);

	HAL_ResumeTick();
}
```

### Stop Mode
To wake up from a UART receive event, there are some HAL configurations to call as seen in the code below.
* Any pin with EXTI will wake up from Stop Mode.
* In the UARTx Clock configuration, HSI must be selected. 
```
void EnterStopMode(void)
{
	UART_WakeUpTypeDef WakeUpSelection = {0};

	LED_Off();

	// configure UART for Wakeup
	WakeUpSelection.WakeUpEvent = UART_WAKEUP_ON_STARTBIT;
	if (HAL_UARTEx_StopModeWakeUpSourceConfig(&huart2, WakeUpSelection) != HAL_OK)
	{
		Error_Handler();
	}
	__HAL_UART_ENABLE_IT(&huart2, UART_IT_WUF);
	if(HAL_UARTEx_EnableStopMode(&huart2) != HAL_OK)
	{
		Error_Handler();
	}

	HSI_SystemClock_Config();

	HAL_PWR_EnterSTOPMode(PWR_LOWPOWERREGULATOR_ON, PWR_STOPENTRY_WFI);

	HAL_UARTEx_DisableStopMode(&huart2);

	RunClockConfig(); // calls SystemClock_Config()
}
```

### Standby Mode
* We set the GPIO pin for EXTI, not SYS_WKUP. That way we can still read the pin.
* Only GPIO pins with SYS_WKUP can be used as EXTI to wake up from Standby mode.
```
void EnterStandbyMode(void)
{
	LED_Off();

	__HAL_PWR_CLEAR_FLAG(PWR_FLAG_WUF2); // PWR_FLAG_WUF2
	HAL_PWR_EnableWakeUpPin(PWR_WAKEUP_PIN2_LOW); // PWR_WAKEUP_PIN2_LOW

	HAL_PWR_EnterSTANDBYMode();

	RunClockConfig(); // calls SystemClock_Config()
}
```

### Shutdown Mode
* We set the GPIO pin for EXTI, not SYS_WKUP. That way we can still read the pin.
* Only GPIO pins with SYS_WKUP can be used as EXTI to wake up from Shutdown mode.
```
void EnterShutdownMode(void)
{
	LED_Off();

	__HAL_PWR_CLEAR_FLAG(PWR_FLAG_WUF2); // PWR_FLAG_WUF2
	HAL_PWR_EnableWakeUpPin(PWR_WAKEUP_PIN2_LOW); // PWR_WAKEUP_PIN2_LOW

	HAL_PWREx_EnterSHUTDOWNMode();

	RunClockConfig(); // calls SystemClock_Config()
}
```

### Configuring GPIO's for EXTI
We have 2 GPIO pins that we'll be using for demonstration. The Nucleo Blue button is a GPIO pin with SYS_WKUP. We have a 2nd button on PB2 that does not have SYS_WKUP.
* GPIO pins that have a SYS_WKUP feature can be configured as EXTI. If configure as EXTI, this pin can wake up the STM32 from any mode.
   * GPIO pins configured as SYS_WKUP, can only wake up the STM32 in Standby and Shutdown mode.
* GPIO pins that do not have SYS_WKUP and configured as EXTI, can only wake up the STM32 in Sleep or Stop mode. 