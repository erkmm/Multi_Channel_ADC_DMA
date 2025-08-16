# Multi_Channel_ADC_DMA
STM32F767zi project with multi channel ADC with DMA mode and input capture timers

An STM32F767ZI board project was developed that can measure the voltage values and frequencies of 4 analog impulses coming from the wheels. The project utilizes 4 ADCs with DMA, 4 timers with input capture, 1 USART with Direct Memory Access, and 1 PWM peripheral. The ADC pins were connected to potentiometers, and the PWM output was connected to 4 input capture pins, where the generated waveform’s period and frequency were attempted to be calculated.
