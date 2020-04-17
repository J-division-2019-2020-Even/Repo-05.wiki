##
![](https://github.com/J-division-2019-2020-Even/Repo-05/commit/f54701ec1903dec7f8727bbdb8155913d489edef)
![](https://github.com/J-division-2019-2020-Even/Repo-05/commit/f54701ec1903dec7f8727bbdb8155913d489edef)

## A.3-D Modelling
### Servo motor
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0019.jpg)
### DC motor
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0020.jpg)
### Display
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0021.jpg)
### Digital protector
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0022.jpg)
### Arcrylic sheet
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0023.jpg)
### Encoder
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0024.jpg)
### Assembly 1
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0025.jpg)
### Assembly 2
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0026.jpg)
### Assembly 3
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0027.jpg)
### Encoder Wheel
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0028.jpg)
### Buzzer
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200416-WA0029.jpg)


## B.Circuit diagram
### Angle measuring 
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/angle%20measuring.jpg)
### Connectivity
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/connectivity.png.jpg)
### Display
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/display.jpg)
### Length
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/length.jpg)
### Complete Circuit
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/final_one.jpg)

## C.Flowchart
### Horizontal Distance
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/Screenshot%20(9).png)
### Measuring Angle
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/Screenshot%20(10).png)
### Display Unit
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/Screenshot%20(11).png)
### Complete Flowchart
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/Screenshot%20(12).png)

## D.Bill of Material
|Si.no|Part name|Material with which the part is made up of|Specifications of the part|Quantity required|Fabrification process if needed|  
|-----|---------|------------------------------------------|---------------------------|----------------|----------------------------------|
|1    |Base |Acrylic sheet|Tough,high tensile strength(298x100mm)| 1  |laser cutting,drillig|
|2 |C channel|aluminium sheet|tough,high tensile strength(298x100mm)|2 |cutting,drilling|
|3|Measuring scale|acrylic sheet|tough,high tensile strength(250x100mm)|2|laser cutting|
|4|LDR sensor|-|-|1|-|
|5|DC motor|-|12V, 60rpm|2|-|
|6|Servo motor|-|-|2|-|
|7|LCD display|-|-|1|-|
|8|Wheel|-|-|4|-|
|9|Encoder|-|-|1|-|
 


## E.Battery sizing and Motor sizing
![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/battery%20motor.jpg)

## 3-D Models(In .iam and .ipt format)
### Assembly
[https://github.com/J-division-2019-2020-Even/Repo-05/commit/e64430e60aa64be4036d288a37efb86a1452c023](https://github.com/J-division-2019-2020-Even/Repo-05/commit/e64430e60aa64be4036d288a37efb86a1452c023)
### Digital protractor(attached with servo)
[https://github.com/J-division-2019-2020-Even/Repo-05/commit/b10e4605297f7f1669562238ce932d19fb7dec8c](https://github.com/J-division-2019-2020-Even/Repo-05/commit/b10e4605297f7f1669562238ce932d19fb7dec8c)
### 



## 5.Function Specification
|     Functions      |                                  Specification                                                 |
|--------------------|------------------------------------------------------------------------------------------------|
|    4-Wheels        | holds up the load so the moving force for that object is easier and used to move the instrument| 
|   2-DC-Motors      | connecting it by the 2 wheels which then helps in the movement of the instrument               |
|   Servo Motor      | helps to lift the arc of the digital protractor                                                |
|     Encoder        | helps to calculate the distance travelled by the instrument                                    |
|      Laser         | helps to point the mark till where we want to calculate the height                             |
|    LDR Sensor      | to sense the light at the top where we want to the height to be calculated                     |
|  digital display   | it will display the height, length and angle that we have calculated                           |

## 6.Interface Function Specification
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