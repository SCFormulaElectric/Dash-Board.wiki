# Nextion 
LCD screen that'll serve as the car's dashboard screen. It'll display relevant information like battery life of the car to the driver.
# Getting Started
Download the Nextion IDE [here](https://nextion.tech/nextion-editor/). IDE available only for Windows 😭. 
Upon boot up, select file -> new -> create file

Select the appropriate Nextion screen. 
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image7.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image8.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image9.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image10.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image11.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image12.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image13.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image14.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image15.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image16.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image17.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image18.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image19.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image20.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image21.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image22.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image23.png|alt=octocat]]
[[https://github.com/SCFormulaElectric/Dash-Board/blob/main/Photos/nextion_photos/image24.png|alt=octocat]]




# Hardware Setup

To flash the Nextion screen, you need the TTL adapter. Follow the connections from the Nextion to the TTL adapter as follows:

An alternate way to flash the Nextion is through a micro sd card. The Nextion also comes with its own adapter, but it's unreliable and not recommended.

# Quick Test

# Coding Nextion
Walks through snippets of code to explain
```
#define HWSERIAL Serial1

void setup() {
  Serial.begin(9600);
  HWSERIAL.begin(9600);
}
```
Serial refers to the Rx and Tx connections of the Teensy. Teensy has 8 serial ports that reference different Rx and Tx pins. Serial1 references RX: pin 0 and TX: pin 1. Refer to the [data sheet](https://www.pjrc.com/teensy/td_uart.html) for more information.
```
HWSERIAL.print("b0.txt=\"HELL0\"");
HWSERIAL.print("\xFF\xFF\xFF");
```
To send to the Nextion, use the print Serial.print() function. Adhering to Nextion protocol is important to sending data to the screen. Every protocol message you send ends with "\xFF\xFF\xFF". "b0.txt=\"HELL0\"" changes the button text to "HELLO". b0 refers to the id of the button. txt refers to which part of the button class you want to change. To send "HELLO", you need to do it as such: \"HELLO"\. Refer [here](https://nextion.tech/instruction-set/) for more details on Nextion Protocol.

```
if (HWSERIAL.available() > 0) {
    incomingByte = HWSERIAL.read();
    Serial.print("UART received: ");
    Serial.println(incomingByte, HEX);
}
```
