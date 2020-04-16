## 3D Modeling 

###  c.Flowchart

## Function Specification
|   Components       |  Functions                                                                                     |
|--------------------|------------------------------------------------------------------------------------------------|
|    4-Wheels        | holds up the load so the moving force for that object is easier and used to move the instrument| 
|   2-DC-Motors      | connecting it by the 2 wheels which then helps in the movement of the instrument               |
|   Servo Motor      | helps to lift the arc of the digital protractor                                                |
|     Encoder        | helps to calculate the distance travelled by the instrument                                    |
|      Laser         | helps to point the mark till where we want to calculate the height                             |
|    LDR Sensor      | to sense the light at the top where we want to the height to be calculated                     |
|  digital display   | it will display the height, length and angle that we have calculated                           |

## Interface Function Specification
| Mobility               |   Movement of servo motor    |   Sensor                        |
|------------------------|------------------------------|---------------------------------|
|**Material interaction**|                              |                                 |
|**Data interaction**    |                              |                                 |
|**Spatial interaction** | degree of freedom:           | degree of freedom:              |

## Interface Function Specification 
|Movement of servo motor |           Mobility           |           Sensor                |
|------------------------|------------------------------|---------------------------------|
|**Material interaction**|                              |                                 |
|**Data interaction**    |                              |                                 |
|**Spatial interaction** | degree of freedom:           | degree of freedom:              |

## Interface Function Specification
|        Sensor          |   movement of servo motor    |          Mobility               |
|------------------------|------------------------------|---------------------------------|
|**Material interaction**|                              |                                 |
|**Data interaction**    |                              |                                 |
|**Spatial interaction** | degree of freedom:           | degree of freedom:              |

##
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0019.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0019.jpg)
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0020.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0020.jpg)
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0021.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0021.jpg)
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0022.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0022.jpg)
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0023.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0023.jpg)
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0024.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0024.jpg)
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0025.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0025.jpg)
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0026.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0026.jpg)
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0027.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0027.jpg)
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0028.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0028.jpg)
![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0029.jpg]
(https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0029.jpg)


























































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