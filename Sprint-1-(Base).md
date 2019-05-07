3D Model Of Base:
https://user-images.githubusercontent.com/46957420/57099029-1be3fb00-6d39-11e9-9711-ba15a9b63775.jpeg
## Subsystem
Movement

## Fabrication plan:
Here plywood is the base and it is joined by the acrylic sheet to that metal servo is connected so that it will move horizontally(side wise).Above that motor another acrylic sheet is placed to that metal servo is connected so that it will move vertically(up and down).


## Arduino Code:

#include <Servo.h>

Servo myservo;

int pos = 0;    

void setup() {

  myservo.attach(9);  

}

void loop() {

  for (pos = 0; pos <= 180; pos += 1)

 { 
 
 myservo.write(pos);
             
    delay(15);                      
  }

  for (pos = 180; pos >= 0; pos -= 1)

 { 
    myservo.write(pos);  
           
    delay(15);                      
  }

}