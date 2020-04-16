## 3D Modeling 

###  c.Flowchart


























































# CODE FOR THE MODEL
const int encoderpinA =2;                                                                        
const int encoderpinB =3;                                                      
const int  PPR =12;                                  
const int gearRatio =64;                                    
const int decodeNumber =4;                                                
#include<Servo.h>                                 
#include<LiquidCrystal.h>                                
const int rs=13,en=11,d5=5,d4=4,d6=6,d7=7;                      
int angle=0;                                                  
int sensorPin=A0;                                      
int sensorValue=0;                                               
const int servo_pin=6;                                         
Servo servo;                                      
volatile long int currentPosition=0;                   
double rotationalAngle =0.0;                                                   

LiquidCrystal(lcd);                                                       

void setup() {                                     
  // put your setup code here, to run once:                                                    

 pinMode (encoderpinA,INPUT_PULLUP);                                                            
  pinMode (encoderpinB,INPUT_PULLUP);                                                 
  attachInterrupt(digitalPinToInterrupt(2),doEncoderA,CHANGE);                                             
  attachInterrupt(digitalPinToInterrupt(3),doEncoderB,CHANGE);                                               
  Serial.begin(9600);                                                    
  servo.attach(servo_pin);                                                          
  servo.write(0);                                              
}

void loop() {                                     
  // put your main code here, to run repeatedly:                                                    
  int SerialValue=analogRead(sensorPin);                                                  
  Serial.println(sensorValue);                                                                  
  delay(100);                                                         
  rotationalAngle= (360 * currentPosition) / (PPR * decodeNumber * gearRatio);                               

  for(angle=0;angle<90;angle++)                                     
  {
    servo.attach(angle);                                        
    delay(15);                                                             
  }                               

  lcd.print("Angle  :  ");                                                     
  lcd.print(angle);                                                     
                            
}                                               
void doEncoderA()                                                         
{                                                         
  if(digitalRead(encoderpinA) != digitalRead(encoderpinB))                                        
  {                       
    currentPosition++;                                     
  }                                 
  else                                  
  {                           
    currentPosition--;                           
  }                                                                
}                                                             
void doEncoderB()                                                  
{                                                                     
  if(digitalRead(encoderpinA) == digitalRead(encoderpinB))                                
  {                          
    currentPosition++;                              
  }                              
  else                           
  {                    
    currentPosition--;                        
  }                              
}                                    