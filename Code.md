
# Getting Started
We will be using the TeensyDuino 2.0 IDE to program the Teensy 4.1. PJRC (https://www.pjrc.com/teensy/td_download.html) walks you through the installation process. Make sure that you download the Teensy Loader as well (https://www.pjrc.com/teensy/loader.html).

***

# CAN function
## Initial Test
Download the acan_t4 library using this link: https://github.com/pierremolinaro/acan-t4. This is a CAN library for Teensy 4.Xs and it includes a long documentation. Then on the TeensyDuino, click Files, then Examples, then acan_t4, then LoopbackDemoCAN1. Or you can copy the code from the github (same file name). Run the code and in Serial monitor, make sure it prints both Sent AND Received. Right now, LoopBackMode and SelfReceptionMode is set to true, so the message is sent and received internally.
## Sending and Receiving
Now in the code, we set LoopBackMode and SelfReceptionMode to false to stop sending the message internally. The messages will now to through the TX pin and be received at RX. Also, add the line const uint32_t errorCode2 = ACAN_T4::can2.begin (settings); to initialize the 2nd CAN transceiver (under errorCode). At the bottom in the loop, change if (ACAN_T4::can1.receive (message)) to if (ACAN_T4::can2.receive (message)). Run the code and make sure Sent and Received both appear in the serial monitor. Next unplug the connection b/t CAN1 and CAN2 (either CANH or CANL) and make sure that only Sent appears in the Serial monitor after that.
## W/ the Arduino
For the Arduino, use the code in CAN_Test.ino and for the Teensy, you can use the same code as above, but just with one CAN module (so delete the code for can2. 
## W/ the VCU
For the VCU, use the code in ________ and for the Teensy, also use the same code as above, but just with one CAN module (so delete the code for can2. ___Stuff about ID_____
## Reading the CAN Message