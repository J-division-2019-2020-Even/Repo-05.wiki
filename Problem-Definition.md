# Problem Definition
## Need Statement
In a theme park the eligibility criteria to take a ride is based on the height of individual. Therefore the owner wishes to have height finding machine. 

## Question and answers

Questions|Answers|Objective/Function/Constrain|
|--------|-------|----------------------------|
1.Should the machine be portable?|The machine should be portable.|Objective|
2.What mst be the dimension of the instrument?|30X30cm|Constraint|
3.Should machine be wired or wireless?|Wireless|constraint|
4.what are the features expected?|digital display,light weight,should be remote/app controlled,small size|function|
5.what must be the maximum height to be calculated?|15m|Objective|
6.In what units must the parameters be displayed?|dist&height->m,angle->degree|constraint|
7.Result should be appropriate/accurate?|accurate|Objective|
8.which type of materials to be used?|standard&light weight|constraint|
9.what must be the cost of the machine?|Rs.4000|constraint|
10.what must be the weight of the machine?|upto 750gms|Constraint|
11.should the machine be manual/semi-automatic?|semi-automatic|objective|

## Basic survey and requirements.

Observations from survey                       |Requirements                                     |
-----------------------------------------------|-------------------------------------------------|
Weight of the machine                          | it should be easy to carry & light weight       |
cost of the machine                            | machine should be built within cost of ₹4000    |
Materials to be used                           |standard & light weight materials to be used     |
size of the machine                            |should be small and within dimension of 30*30 Cm |
Range                                          |it should measure height upto 30 meters          |

## Clients Objective
 ### Objectives                    

1.Machine should be semi automatic                   
2.Machine should be portable                         
3.Machine should be safe                             
4.Machine should be light weight                     
5.Machine should be user -friendly                   
6.Machine should be accurate  
7.Machine should be equiped with standard parts.

### Problem definition version 1.1:

Design a semi-automatic height measuring device using standard parts,it should able to give accurate results,and also it should be portable,light weight as well as user friendly. 


## Identify Constraints

1.Machine should be  weigh within half to one kg                                           
3.Machine should hold a good battery back up to run upto 3 hours               
4.Cost of the machine should be within Rs 4000              
5.Size of the machine should be small (30*30 cm)                      
6.Machine should be able to measure the angle in degrees               
7.Buttons should be there to access in different units      
8.Wireless connectivity 

### Problem definition version 1.2:

Design a semi-automatic height measuring device using standard parts,it should able to give accurate results,and also it should be portable,light weight as well as user friendly. It should not exceed weight more than 1kg and also size(30X30cm).It should also measure angle in degrees and should get access through different units.The cost to establish machine should not exceed Rs.4000 and should able to run 3 hours continuously.

                                    

## Establish Functions

1. Measure the Height

2. Measure the Horizontal Length

3. Measure the Angle

4. Display the Result

5. Detect the end point(obstacle)

## Problem defination version 1.3
Design a semi-automatic height measuring device using standard parts,it should able to give accurate results,and also it should be portable,light weight as well as user friendly. It should not exceed weight more than 1kg and also size(30X30cm).It should also measure angle in degrees and should get access through different units.The cost to establish machine should not exceed Rs.4000 and should able to run 3 hours continuously. It should measure the height properly,it should display the result, should access to bluetooth devices.

## CONCEPT DESIGN AND PRODUCT ARCHITECTURE
### Establish functions 
1. to measure height
2. to measure angle digitally 
3. wireless transfer of data
4. battery power backup
5. display results
6. display in different units

## 2.2 Function tree

![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/SAVE_20200204_173035%20(1).jpg)
 
## 2.3 Function Clustering

![](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/SAVE_20200204_173043.jpg) 
## Morphological Chart
Functions  |  Mean 1  |  Mean 2  |  Mean 3  |  Mean 4  |
-----------|----------|----------|----------|----------|
Measuring Length |![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQq0wY8Y_LLKWIs5KK8FmPFsLxXHKKRbUQ3Lxm6ae9cOn_e_k2g)Rodometer|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcR03IBBQK1diPIeljJXcwD47OJKOcyXUk7iKFQg6AD5iMHWYHaC)Laser Tape|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcRVGdrfYdFG319mBiNG5FGjhRuTwpU8q1jAbPO4rGiSjHhKYxUz) Ultrasonic Ranger|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQoG3luqeyu2pFVFhePbvXR-o1BJgHFF3K7MekZnU7U0ubPEJEM)Radar|
Measuring Angle |![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQuXPSDPz8pP9BX-vzIsJ-xC-1YMm6a6Cz6iIjT6c5DLPdHRoKH)Manual|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcSrf8mMxAQO0AExEg4AnqZS8_2_5po2OT51Ta0JfRuXjyIn6-q9)Digital Protractor|![](http://t0.gstatic.com/images?q=tbn%3AANd9GcQJ4ktvUFpgd8J4vgl0EUTnb4S8opOU-Fs3WjRRyo4De85rR_lyTkr4UwpfxGLDwz0zMsrXJUo&usqp=CAc)Inclinometer|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQsUCgkfqOm1EHHcM6oo2XvKavj-i_W_SNnav9SR2AahyqZ853E)Theodolite| 
|Wireless Devices|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcRDRf1AP4y4XBVpoO1lchgFOmqLzfDz_lJE__7dg3Er7jRJfKS0)Antena|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQD91rS9gINK4LUdiqAUkwyGV7N-cFkN26TwC-GlgQml0NCRRTv)Bluetooth|       |![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcTo7cGxODWuHYqQ4kjYQNx1eUH19Si6sutpQOfOge3_kB3jy7QM)Wifi|
|Output Format|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQDdVgVLogR0ouylrmZ80j8UJPCd1mc7V5n-I1a-Xl5CyOn7JJC)Printout |![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcSvl2W1XqRQaoUJry00ycEJnrkiZ48OIpVgBAj-kLNgv1DIpd-c)LCD Screen Display| ![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcRt-kPZyAjkxrppMqtZ9A_cJEUA6y03xoDhqIx32e8qaOikY24l)Speaker|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQatiGsWirysBBQTRuDArp6dl7-WY7tQf8gnqM4wvbQdpidCGMJ) Analog measure device|
|Battery Usage|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcSbm41WS0xu1jdiqJrO6q4ONmuZ96eskgwlgZAWK5wRmuf0m415)Primary Battery|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcTrvWCQ4gdprT5UtN60mAfx1rdTBZB-rKAJv5kPvR2qVzqm7Wxm)Secondary Battery|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQiviaSDUtvS6HTHsOTAGUnUjKzA4xC0ACukpOzaTj1ojxwwbMC)Connect through wire|![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcT4gTAh2YuoXIoAMzCrwP8DpBc28xjHKAImSovH7GPrKuVbXcLq)Solar Battery|






## Concept Selection 

### Concept 3:

![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200204-WA0006.jpeg](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200204-WA0006.jpeg)

### Concept 1:

![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200205-WA0000.jpeg](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/IMG-20200205-WA0000.jpeg)

### Concept 2:

![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/WhatsApp%20Image%202020-02-02%20at%2021.26.16.jpeg](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/WhatsApp%20Image%202020-02-02%20at%2021.26.16.jpeg)

### Concept 4:

![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/WhatsApp%20Image%202020-02-04%20at%2008.50.02.jpeg](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/WhatsApp%20Image%202020-02-04%20at%2008.50.02.jpeg)


 ## Weightage to Objective
  Objectives           | Weightages         |
-----------------------|--------------------|
Portability            | 6                  |      
User-Friendly          | 7                  |
Cost                   | 5                  |
Use of std. parts      | 5                  |
Accurate               | 9                  |


 ## Pugh Chart
Objectives         | Concept 1 | Concept 2 | Concept 3 | Concept 4 |
-------------------|-----------|-----------|-----------|-----------|
Portability        |     +     |    +      |  Datum    |     ++    | 
User-Friendly      |     -     |    +      |  Datum    |     -     |
Cost               |     0     |    -      |  Datum    |     -     |
Accuracy           |     +     |    ++     |  Datum    |     +     |
Use of std.parts   |     +     |    +      |  Datum    |     +     |
plus Score(+)      |     20    |    36     |    0      |     28    |
minus Score (-)    |     7     |    5      |    0      |     17    |
Total              |     13    |    31     |    0      |     17    |


## 2.6.3 Justification

|  Concepts  |  Objectives  |  Score Given  |         Justification         |
|------------|--------------|---------------|-------------------------------|
|Concept 1   |              |               |                               |
|            |Accuracy      |       +       |  The result displayed of height is accurate |
|            |User Friendly |       -       |  It is difficult for the user to handle the instrument       |
|            |Portability   |       +       |  The Device is portable |
|            |Cost         |       0       |    It costs around Rs.2500     |
|            |use of standard parts |  +   | use of reference scale,motors etc  |


|  Concepts  |  Objectives  |  Score Given  |         Justification         |
|------------|--------------|---------------|-------------------------------|
|Concept 2   |              |               |                               |
|            |Accuracy      |       ++      |   The results displayed of angle and height are accurate       |
|            |User Friendly |       +       |  It is user friendly as it is remote/app controlled and is easy to user  |
|            |Portability   |       +       |   The Device is Portable  |
|            |Cost |       -       |   It costs around Rs.3000-3500  |
|            |use of standard parts |  +   | use of motors,screws,plates |                               



|  Concepts  |  Objectives  |  Score Given  |         Justification         |
|------------|--------------|---------------|-------------------------------|
|Concept 3   |              |               |                               |
|            |Accuracy      |     Datum     | It gives approximate values   |
|            |User Friendly |     Datum     | It is easy to handle and to use  |
|            |Portability   |     Datum     | It is portable with Spare Units|
|            |Cost |     Datum     | It costs around Rs.2700       |
|            |use of standard parts |  datum   | use of motors,digital protractor |
       
   
 

|  Concepts  |  Objectives  |  Score Given  |         Justification         |
|------------|--------------|---------------|-------------------------------|
|Concept 4   |              |               |                               |
|            |Accuracy      |       +       |  The Device displays accurate display  |
|            |User Friendly |       -       |  Device is not user friendly because it requires adjustments which are complicated|
|            |Portability   |       ++      |  It is an easy portable device   |
|            |Cost        |       -       |    It's cost will be around Rs. 3500-4000  |
|            |use of standard parts |  ++   | use of sensors,laser,buttons etc  |
## selected concept:

### Concept 2:

![https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/WhatsApp%20Image%202020-02-02%20at%2021.26.16.jpeg](https://github.com/J-division-2019-2020-Even/Repo-05/blob/master/WhatsApp%20Image%202020-02-02%20at%2021.26.16.jpeg)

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


  