# Teensy 4.1
A 32-Bit Arduino-Compatible Microcontroller 
We are using the Teensy 4.1 controller to read information from the VCU and send relevant data to the dash board.
# Getting Started
We will be using the TeensyDuino 2.0 IDE to program the Teensy 4.1. PJRC (https://www.pjrc.com/teensy/td_download.html) walks you through the installation process. Make sure that you download the Teensy Loader as well (https://www.pjrc.com/teensy/loader.html).
# Testing CAN function
Download the acan_t4 library using this link: https://github.com/pierremolinaro/acan-t4. This is a CAN library for Teensy 4.Xs and it includes a long documentation. Then on the TeensyDuino, click Files, then Examples, then acan_t4, then LoopbackDemoCAN1. Or you can copy the code from the github (same file name). Run the code and in Serial monitor, make sure it prints both Sent AND Received. Right now, LoopBackMode and SelfReceptionMode is set to true, so the message is sent and received internally.

Next, we'll configure ending and receiving between 2 CAN modules. Make sure to connect to the CTX and CRX pins on the Teensy. Make sure TX and TX are connected, RX and RX are connected, and the CANHs are connected to each other and same with the CANLs.![](https://openinverter.org/wiki/images/thumb/c/c4/Teensy_3.6_CAN_loopback_test.jpg/1600px-Teensy_3.6_CAN_loopback_test.jpg?20201110192922)
For the Teensy pins, refer to the laminated sheet in the Comms box. You can use pins 0 and 1 for CRX2 and CTX2 and pins 22 and 23 for CRX1 and CTX1.

Now in the code, we set LoopBackMode and SelfReceptionMode to false to stop sending the message internally. The messages will now to through the TX pin and be received at RX. Also, add the line const uint32_t errorCode2 = ACAN_T4::can2.begin (settings); to initialize the 2nd CAN transceiver (under errorCode). At the bottom in the loop, change if (ACAN_T4::can1.receive (message)) to if (ACAN_T4::can2.receive (message)). Run the code and make sure Sent and Received both appear in the serial monitor. Next unplug the connection b/t CAN1 and CAN2 (either CANH or CANL) and make sure that only Sent appears in the Serial monitor after that.
# Communicating with the Arduino 
Configure just 1 CAN module to the Teensy this time. You can use CRX1 and CTX1 (but it's up to you). Connect the 2 wires to the Arduino through the CAN shield. Again, make sure the CANHs connect and the CANLs connect. For the Arduino, use the code in CAN_Test.ino and for the Teensy, you can use the same code as above, but just with one CAN module. 
# Sources
- www.pjrc.com/teensy
- https://www.pjrc.com/teensy/td_download.html


