#include <Servo.h>

Servo servo1; 

Servo servo2;

Servo servo3;

Servo servo4;


int pos = 0; 
int pos2=0;  
int pos3=0;
int pos4=0;
void setup() {
  servo1.attach(9);
  servo2.attach(10);
  servo3.attach(11);
  servo4.attach(12);
  servo2.write(pos2);
  servo3.write(pos3);
  servo4.write(pos4);
  Serial.begin(9600);
}

void loop() {
  char data;
 data=Serial.read();
 if(data=='1')
 {
   
  pos=pos+1;
   
  servo1.write(pos);    
  Serial.println(pos);
 }
 if(data=='5')
 {
 
  pos=pos-1;
  Serial.println(pos);
  servo1.write(pos);
 }
if(data=='2')
{
 pos2=pos2+1;
 servo2.write(pos2);
}

if(data=='6')
{
pos2=pos2-1;
servo2.write(pos2);  
}
if(data=='3')
{
  pos3=pos3+15;
  servo3.write(pos3);
  
}
if(data=='7')
{
  pos3=pos3-15;
  servo3.write(pos3);
  
}
if(data=='4')
{
pos4=pos4+15;
    servo4.write(pos4);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  

}
if(data=='8')
{
 pos4=pos4-15; // goes from 180 degrees to 0 degrees
    servo4.write(pos4);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  
}
 
}