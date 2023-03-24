You can also refer to [this video](https://www.youtube.com/watch?v=az9oHKhK7Uc) for this section. 
# Teensy 4.1
A 32-Bit Arduino-Compatible Microcontroller 
We are using the Teensy 4.1 controller to read information from the VCU and send relevant data to the dash board.
# Getting Started
We will be using the TeensyDuino 2.0 IDE to program the Teensy 4.1. PJRC walks you through the installation process [here](https://www.pjrc.com/teensy/td_download.html). Make sure that you download the [Teensy Loader](https://www.pjrc.com/teensy/loader.html).
Open the TeensyDuino IDE and the Teensy Loader. In TeensyDuino, go into Tools and change the Board to the Teensy 4.1. Make sure the usb to the Teensy board is plugged in and make sure the port is correct (also under Tools).
# Quick Test
We will do a quick test to make sure the Teensy and IDE is working. Write code to print "Hi" into the Serial monitor.
`void setup(){
Serial.begin(115200);
}

void loop(){
Serial.println("Hi");
}`
Click verify (the check mark), then the Loader should indicate to press the button on the Teensy. This will make sure that the code is uploaded properly. Click upload (the right arrow) and go into the Serial monitor to make sure it prints "Hi"

# Sources
- www.pjrc.com/teensy
- https://www.pjrc.com/teensy/td_download.html
- https://www.youtube.com/watch?v=az9oHKhK7Uc


