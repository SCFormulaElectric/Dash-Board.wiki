# CAN Function
The Teensy connects to a CAN module in order to send and receive CAN messages. On the laminated sheet showing the pins of the Teensy, notice where it says CRX_ and CTX_. Those pins are used for CAN receive and CAN transmit. 

## Initial test
No need to wire anything for the loopbacktest- all the functions happen internally.

Next, we'll configure ending and receiving between 2 CAN modules. Make sure to connect to the CTX and CRX pins on the Teensy. Make sure TX and TX are connected, RX and RX are connected, and the CANHs are connected to each other and same with the CANLs as shown.

![image](https://user-images.githubusercontent.com/109919362/221102325-424e821a-b625-4f56-a1be-c7a653888ab3.png)

## CAN to Arduino and VCU
Configure just 1 CAN module to the Teensy this time. You can use CRX1 and CTX1 (but it's up to you). Connect the CANH and CANL to 2 wires connecting to the CANH and CANL on the Arduino Shield and the the VCU pins.  

![image](https://user-images.githubusercontent.com/109919362/222031072-322b032d-71b5-4738-b06a-f3c49a035b91.png)

Check the VCU documentation for its CAN pin numbers.