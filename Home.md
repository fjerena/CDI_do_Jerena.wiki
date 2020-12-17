Welcome to the CDI_do_Jerena wiki!

To realize this project, I will split the activities in some basic steps/achievements (goals):

Stage 1:

Firstly, I would like to present my hardware design and how to build your own module to use in this project. My idea is create a simple software that can be uploaded on Blue pill dev board and can perform basic hardware tests to check hardware capabilities and connections (user can perform basic hardware validation and "Hello World" software validation) to start development, this software will be perform the function of hardware abstraction layer and the basic frame to build this application. It will be responsible to blink led in Blue pill board, initiate the OLED Display and exhibit the Power Supply Voltage measured, trigger a spark after received an signal (edge) in crankshaft sensor input pin.

Stage 2:

Stimulate the module with an external signal that simulate different frequencies from crankshaft signal and check engine speed measured (information on display) if was measured the correct frequency and verify (oscilloscope measurements) if time delay between input signal and output signal correspond as programmed delay for the respective input frequency.

Stage 3:

Implement signal treatment like filters, predictions to use in functional comparisons, lookup tables and interpolations algorithms to manipulate the calibration data, storage and recovery calibration on E2PROM, Bluetooth communication and other things, but I will describe in details during the project...

Stage 4:

Ready to test on real engine and evaluate performance and usability achieved

Stage 5:

Finished the practical tests I will incorporate all branches in Master branch to be available the functional software to use in this proposed hardware
