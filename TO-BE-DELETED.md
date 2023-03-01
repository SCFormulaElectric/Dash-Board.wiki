# Code Snippets
Walks through snippets of code to explain
```
#define HWSERIAL Serial1

void setup() {
  Serial.begin(9600);
  HWSERIAL.begin(9600);
}
```
- Serial1 refers to the Rx and Tx connections 
- Teensy has 8 serial ports that reference different Rx and Tx pins
- Serial1 references RX: pin 0 and TX: pin 1
- (https://www.pjrc.com/teensy/td_uart.html)
```
HWSERIAL.print("b0.txt=\"HELL0\"");
HWSERIAL.print("\xFF\xFF\xFF");
```
- To send to the Nextion, use the print Serial.print() function
- Adhering to Nextion protocol is important to sending data to the screen
- Every protocol message you send ends with "\xFF\xFF\xFF"
- "b0.txt=\"HELL0\"" changes the button text to "HELLO"
- b0 refers to the id of the button
- txt refers to which part of the button class you want to change
- to send "HELLO", you need to do it as such: \"HELLO"\ 

```
if (HWSERIAL.available() > 0) {
    incomingByte = HWSERIAL.read();
    Serial.print("UART received: ");
    Serial.println(incomingByte, HEX);
}
```

##Sources
- https://www.pjrc.com/teensy/td_uart.html
- https://seithan.com/Easy-Nextion-Library/Use-Nextion-General-View/
- https://nextion.tech/instruction-set/
- https://www.quora.com/What-are-some-examples-of-very-well-made-GitHub-wiki-pages-for-open-source-projects
