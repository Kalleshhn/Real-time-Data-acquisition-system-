# Real--Time-Data-Acquistion-System-DAS-
Real-Time Data Acquisition System (DAS)

1. Project Overview

The Real-Time Data Acquisition System (DAS) is an embedded-system project developed using the LPC21xx microcontroller. The system collects real-time information from different sensors, processes the acquired data, and displays the results on an LCD and a computer through UART serial communication.

The project measures temperature using an analog temperature sensor connected to the microcontroller's ADC. It also monitors light intensity using an LDR, reads potentiometer voltage through an MCP3204 external ADC, and detects flame and vibration conditions using digital sensors.

The system uses the built-in timer interrupt to periodically acquire sensor readings. It also obtains date and time information from an RTC through I²C communication. The collected information is displayed on the LCD and transmitted to a serial terminal for monitoring.

2. Main Features

Measures temperature using the LPC21xx internal ADC.

Calculates average temperature from 20 ADC samples.

Measures light intensity using an LDR connected to the MCP3204 ADC.

Reads potentiometer voltage through the MCP3204 ADC.

Detects fire using a flame sensor.

Detects vibrations using a vibration sensor.

Reads date and time from the RTC using I²C communication.

Uses SPI communication to interface with the MCP3204 ADC.

Displays temperature and light intensity on an LCD.

Transmits all sensor readings and RTC information to a computer through UART at 9600 baud.

Uses Timer 1 interrupt for periodic data acquisition.

3. Hardware and Peripherals

Component / Peripheral

Purpose

LPC21xx Microcontroller

Main controller for the DAS

Temperature Sensor

Measures temperature

LDR Sensor

Measures light intensity

Potentiometer

Provides variable analog voltage

Flame Sensor

Detects fire or flame

Vibration Sensor

Detects vibration

MCP3204 ADC

Converts external analog sensor signals into digital values

ADC

Converts the temperature sensor's analog voltage

SPI

Communication with MCP3204 ADC

I²C

Communication with RTC

RTC

Maintains date and time

LCD

Displays temperature and light intensity

UART0

Sends monitoring information to a serial terminal

Timer 1

Generates periodic interrupts for data acquisition

4. Software Modules

File

Responsibility

main.c

Initializes peripherals, acquires sensor data, calculates temperature and light percentage, and displays the results

header.h

Contains data types, structures, and function declarations

uart0_driv.c

UART initialization and data transmission/reception

adc_driv.c

Initializes the internal ADC and reads analog values

spi_driv.c

Initializes SPI and performs SPI data transfer

spi_mcp3204.c

Reads analog values from MCP3204 ADC

i2c_driv.c

Initializes I²C and performs I²C read/write operations

rtc.c

Sets, reads, and displays RTC date and time

timer_intr.c

Configures Timer 1 interrupt for periodic data acquisition

lcd_driv.c

Initializes LCD and displays integer, floating-point, and string data

sensors.c

Reads LDR, potentiometer, flame, and vibration sensor values

Delay functions

Generate millisecond and second delays using Timer 0

5. Working Principle

Initialization: The LPC21xx microcontroller initializes UART0, ADC, SPI, LCD, I²C, RTC, and Timer 1 interrupt.

Timer Interrupt: Timer 1 generates periodic interrupts. When the interrupt occurs, a flag is set to indicate that new sensor data must be acquired.

Temperature Measurement: The internal ADC reads the temperature sensor output from channel 0 twenty times. The readings are converted into voltage and then into temperature. The average temperature is calculated.

Light Measurement: The LDR sensor reading is acquired through channel 2 of the MCP3204 ADC. The digital value is converted into a percentage using the 12-bit ADC resolution.

Potentiometer Measurement: The potentiometer analog value is acquired through channel 1 of the MCP3204 ADC.

Flame Detection: The flame sensor is checked through a digital input pin. The system identifies whether fire is detected or not.

Vibration Detection: The vibration sensor is checked through another digital input pin. The system identifies whether vibration is detected or not.

RTC Reading: The RTC provides the current date and time through I²C communication.

Data Display: The calculated temperature and light percentage are displayed on the LCD.

Serial Communication: UART0 transmits temperature, vibration status, flame status, potentiometer voltage, light percentage, date, and time to the serial terminal.

6. Communication and Configuration

UART: UART0 is configured at 9600 baud for serial communication with the computer.

SPI: SPI0 is used to communicate with the MCP3204 external ADC.

I²C: The I²C peripheral is used to communicate with the RTC.

ADC: The LPC21xx internal ADC channel 0 is used for temperature measurement.

MCP3204: A 12-bit external ADC is used to read the LDR and potentiometer analog signals.

RTC: The RTC is initialized with a starting time and date using the set_rtc() function.

Timer 1: Timer 1 interrupt is used to trigger periodic sensor-data acquisition.

LCD: The LCD displays temperature and light intensity.

7. Output

The serial terminal is intended to display the following information:

Temperature in degrees Celsius.

Vibration status: DETECTED / NOT DETECTED.

Flame status: FIRE / NO FIRE.

Potentiometer voltage in volts.

LDR light intensity in percentage.

RTC date in DD/MM/YY format.

RTC time in HH:MM:SS format.

The LCD displays:

Temperature in degrees Celsius.

LDR light intensity in percentage.

8. Build and Run

Create or open an LPC21xx microcontroller project in the development environment.

Add all project source files and the required header files.

Confirm that the microcontroller target and clock configuration match the hardware.

Connect the temperature sensor output to the internal ADC channel 0.

Connect the LDR and potentiometer outputs to the appropriate MCP3204 analog input channels.

Connect the MCP3204 to the LPC21xx through SPI communication.

Connect the flame and vibration sensors to their respective digital input pins.

Connect the RTC using the I²C interface.

Connect the LCD to the microcontroller according to the LCD driver pin configuration.

Connect UART0 to a compatible serial interface.

Open a serial terminal and configure it for 9600 baud.

Build the project and program the LPC21xx microcontroller.

Observe the sensor readings on the LCD and serial terminal.

Note: Verify the actual sensor models, wiring connections, pin configurations, and clock settings before running the project.

9. Important Implementation Notes

The temperature calculation uses the conversion formula Temperature = Voltage × 100. Verify that this formula matches the actual temperature sensor.

The temperature average is calculated using 20 ADC samples.

The MCP3204 is a 12-bit ADC with a digital output range of 0–4095.

The LDR percentage is calculated using (ADC Reading / 4095) × 100.

Flame and vibration detection use digital input signals.

The RTC initialization is enabled using SET_RTC_TIME in main.c. When enabled, the RTC is set to the programmed starting values during initialization.

The RTC code displays the time in HH:MM:SS format. It does not implement AM/PM conversion.

The system uses Timer 1 interrupt to control the periodic acquisition process.

The project is an educational real-time monitoring prototype. Its accuracy depends on sensor calibration and correct hardware connections.

10. Future Improvements

Add a buzzer or alarm system for fire detection.

Add an emergency notification system for abnormal sensor conditions.

Improve temperature measurement accuracy through sensor calibration.

Add data logging to store sensor readings.

Add wireless communication using Wi-Fi or GSM modules.

Display additional sensor information on the LCD.

Add sensor-disconnection detection and error handling.

Develop a graphical user interface on the computer for real-time monitoring.

Improve the system by adding adjustable sensor thresholds.

11. Project Team Members:

V25BE11m4

V25BE11s20

V25BE11k19

V25BE11k10
