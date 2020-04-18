###  THE LINK FOR THE ZIP FOLDER OF THE CODE: 
[code.zip](https://github.com/M-Division-2019-20-Even/Repo-03/files/4482562/code.zip)

## CODE IN THE FORM OF TEXT
 
#include <Servo.h>

Servo myservo1;

Servo myservo2;

Servo myservo3;

Servo myservo4;



int angle1=0;

int angle2=0;

int angle3=0;

int angle4=0;


void play(){

    char song;

     if(Serial1.available() > 0)

     {

          song=Serial.read();

          switch(song)

          {

            case 'A':   //Sa Re Ga Ma//

  for (angle4 = 0; angle4 <= 10; angle4 += 1)       //C//

  {

    myservo4.write(angle4);              

    delay(5);                      

  }


  for (angle4 = 10; angle4 >=0; angle4 -= 1)



  {

    myservo4.write(angle4);              



    delay(5);                  

  }



  for(angle2 = 0; angle2<=10; angle2+=1)              //D//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }
  
for(angle2 = 10; angle2<=20; angle2+=1)              //E//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }


  for(angle2 = 20; angle2<=30; angle2+=1)              //F//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);                            //G//

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);  

  }



  for(angle1 = 0; angle1<=10; angle1+=1)              //A//

  {

    myservo1.write(angle1);

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  for(angle1 = 10; angle1<=20; angle1+=1)              //B//

  {

    myservo1.write(angle1);

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  for(angle1 = 20; angle1<=30; angle1+=1)              //C//

  {

    myservo1.write(angle1);

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  delay(30000);

  break;

     case 'B' :   //Tune//  

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);                            //G//

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);  

  }                

  //Mallets hit the plate and come back//

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);                            //G//

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

 

  for(angle1 = 0; angle1<=10; angle1+=1)              //A//

  {

    myservo1.write(angle1);

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



 

  for (angle1 = 10; angle1 >=0; angle1 -= 1)           //G//
  
{


    myservo1.write(angle1);              


    delay(15);


  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }

  for(angle1 = 0; angle1<=30; angle1+=1)              //C//

  {

    myservo1.write(angle1);

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  for (angle1 = 30; angle1 >=20; angle1 -= 1)           //B//

  {

    myservo1.write(angle1);              

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  
  }




//-------------------------------------------//

for (angle1 = 20; angle1 >=0; angle1 -= 1)           //G//

  {

    myservo1.write(angle1);              

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);                            //G//

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  } 
  
for(angle1 = 0; angle1<=10; angle1+=1)              //A//

  {

    myservo1.write(angle1);

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      
  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }

 
  for (angle1 = 10; angle1 >=0; angle1 -= 1)           //G//

  {

    myservo1.write(angle1);              

    delay(15);

  }

  
for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  for(angle2 = 0; angle2<=10; angle2+=1)              //D//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



 for (angle2 = 10; angle2 >=0; angle2 -= 1)           //C//

  {

    myservo2.write(angle2);              

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for (angle3 = 0; angle3 <= 10; angle3 += 1)     //G//

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {
    myservo3.write(angle3);              

    delay(5);                  

  }



  for (angle3 = 0; angle3 <= 10; angle3 += 1)        //G//

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }

 

  for (angle3 = 0; angle3 <= 10; angle3 += 1)        //G//

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  for(angle2 = 0; angle2<=20; angle2+=1)              //E//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for (angle2 = 20; angle2 >=0; angle2 -= 1)           //C//

  {

    myservo2.write(angle2);              

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle1 = 0; angle1<=20; angle1+=1)                //B//
  {

    myservo1.write(angle1);

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)


  {


    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  for (angle1 = 20; angle1 >=10; angle1 -= 1)           //A//

  {

    myservo1.write(angle1);              

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  


  }



  //-------------------------------------------//





 for(angle2 = 0; angle2<=30; angle2+=1)                //F//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }





  for (angle4 = 0; angle4 <= 10; angle4 += 1)          //F//

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              


    delay(5);                  


  }


  for(angle2 = 30; angle2<=20; angle2+=1)              //E//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }





  for(angle2 = 20; angle2<=0; angle2+=1)              //C//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle2 = 0; angle2<=10; angle2+=1)              //D//

  {

    myservo2.write(angle2);


    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle2 = 10; angle2<=0; angle2+=1)              //C//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      


  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }





  delay(30000);
  break;



    case 'C' : //Happy Birthday//



  for (angle4 = 0; angle4 <= 10; angle4 += 1)         //C//

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for (angle4 = 0; angle4 <= 10; angle4 += 1)         //C//

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              


    delay(5);                  

  }



  for(angle2 = 0; angle2<=10; angle2+=1)              //D//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)


  {

    myservo4.write(angle4);              


    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {


    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle2 = 10; angle2<=0; angle2+=1)              //C//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)


  {

    myservo4.write(angle4);              


    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle2 = 0; angle2<=30; angle2+=1)              //F//

  {

    myservo2.write(angle2);


    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {


    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle2 = 30; angle2<=20; angle2+=1)              //E//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle2 = 20; angle2<=00; angle2+=1)              //C//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for (angle4 = 0; angle4 <= 10; angle4 += 1)         //C//


  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }




  for(angle2 = 0; angle2<=10; angle2+=1)              //D//

  {


    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle2 = 10; angle2<=0; angle2+=1)              //C//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }




  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);                            //G//

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)


  {

    myservo3.write(angle3);              

    delay(5);  

  }



  for(angle2 = 0; angle2<=30; angle2+=1)              //F//

  {


    myservo2.write(angle2);


    delay(15);


  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }


  for (angle4 = 10; angle4 >=0; angle4 -= 1)


  {

    myservo4.write(angle4);              


    delay(5);                  

  }



  for(angle2 = 30; angle2<=0; angle2+=1)              //C//

  {


    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for (angle4 = 0; angle4 <= 10; angle4 += 1)         //C//

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle1 = 0; angle1<=30; angle1+=1)                //C//

  {

    myservo1.write(angle1);

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  for (angle1 = 30; angle1 >=10; angle1 -= 1)           //A//

  {

    myservo1.write(angle1);              

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {


    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  for(angle2 = 0; angle2<=30; angle2+=1)              //F//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle2 = 30; angle2<=20; angle2+=1)              //E//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)


  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  for(angle1 = 10; angle1<=30; angle1+=1)                //C//

  {

    myservo1.write(angle1);


    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  for (angle3 = 0; angle3 <= 10; angle3 += 1)      //C//

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)

  {

    myservo3.write(angle3);              

    delay(5);                  

  }



  for (angle1 = 30; angle1 >=10; angle1 -= 1)           //A//

  {

    myservo1.write(angle1);              

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)


  {

    myservo3.write(angle3);              

    delay(5);                  

  }




  for(angle2 = 20; angle2<=30; angle2+=1)              //F//

  {

    myservo2.write(angle2);

    delay(15);

  }

  for (angle4 = 0; angle4 <= 10; angle4 += 1)

  {


    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)

  {

    myservo4.write(angle4);              

    delay(5);                  

  }



   for (angle1 = 30; angle1 >=0; angle1 -= 1)           //G//

  {

    myservo1.write(angle1);              

    delay(15);

  }

  for (angle3 = 0; angle3 <= 10; angle3 += 1)

  {

    myservo3.write(angle3);              

    delay(5);                      

  }

  for (angle3 = 10; angle3 >=0; angle3 -= 1)


  {

    myservo3.write(angle3);              


    delay(5);                  

  }



  for (angle4 = 0; angle4 <= 10; angle4 += 1)       //F//

  {

    myservo4.write(angle4);              

    delay(5);                      

  }

  for (angle4 = 10; angle4 >=0; angle4 -= 1)


  {

    myservo4.write(angle4);              

    delay(5);                  

  }



  delay(30000);



  break;



}



}

   

          }



   

void setup() {

  myservo1.attach(9);

  myservo2.attach(10);

  myservo3.attach(11);

  myservo4.attach(12);

  Serial.begin(9600);

 





}





void loop() {

  char inp= 0;



  if(Serial1.available() > 0)

  {

    inp=Serial.read();



    if(inp=='1')

    {

      play();

    }

    else

    {

      exit;

    }

  }

}




