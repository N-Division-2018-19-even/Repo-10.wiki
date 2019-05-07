3D Model Of Sensing Part:

https://user-images.githubusercontent.com/46957420/57100204-f3a9cb80-6d3b-11e9-87fc-ad79dba0471c.jpeg



Flowchart:

https://user-images.githubusercontent.com/46957420/57099652-93665a00-6d3a-11e9-9aa5-3542fc2562cb.png

Arduino Code:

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
Test Plan:



