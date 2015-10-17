    
//Created by Mark tan, 13076316
//27-06-2015

#include <SoftwareSerial.h>
SoftwareSerial BT(10, 13); 
#include <stdio.h>

//SoftwareSerial BT(x, y); 
// creates a "virtual" serial port/UART
// connect BT module TX to pin x
// connect BT module RX to pin y
// connect BT Vcc to 5V, GND to GND

int ECHO = 5;
int TRIG = 6;

int tim1_count = 0;
int tim2_count=0;
int echo_count=0;
int count_start=0;
int PW=0;
int distance=0;
unsigned char input_text[2];
int robot_distance=30;
char out[80];
int ECHO2=0;

void setup() {
  noInterrupts();//stop interrupts

  //set timer0 interrupt at 1mHz
  TCCR0A = 0;// set entire TCCR0A register to 0
  TCCR0B = 0;// same for TCCR0B
  TCNT0  = 0;//initialize counter value to 0
  // set compare match register for 2khz increments
  OCR0A = 1;// = (16*10^6) / (10^6*8) - 1 (must be <256)
  // turn on CTC mode
  TCCR0A |= (1 << WGM01);
  // Set CS01 for 8 prescaler
  TCCR0B |= (1 << CS01); 
  // enable timer compare interrupt
  TIMSK0 |= (1 << OCIE0A);

  //set timer1 interrupt at 9600Hz
  TCCR1A = 0;// set entire TCCR1A register to 0
  TCCR1B = 0;// same for TCCR1B
  TCNT1  = 0;//initialize counter value to 0
  // set compare match register for 1hz increments
  OCR1A = 25;// = (16*10^6) / (64*9600) - 1 (must be <65536)
  // turn on CTC mode
  TCCR1B |= (1 << WGM12);
  // Set CS11 & CS10 bits for 64 prescaler
  TCCR1B |= (1 << CS11)|(1 << CS10);  
  // enable timer compare interrupt
  TIMSK1 |= (1 << OCIE1A);

  //set timer2 interrupt at 1kHz
  TCCR2A = 0;// set entire TCCR2A register to 0
  TCCR2B = 0;// same for TCCR2B
  TCNT2  = 0;//initialize counter value to 0
  // set compare match register for 8khz increments
  OCR2A = 249;// = (16*10^6) / (1000*64) - 1 (must be <256)
  // turn on CTC mode
  TCCR2A |= (1 << WGM21);
  // Set CS21 bit for 64 prescaler
  TCCR2B |= (1 << CS21) | (1 << CS20);   
  // enable timer compare interrupt
  TIMSK2 |= (1 << OCIE2A);

  interrupts();//allow interrupts
  
  BT.begin(9600); // set the data rate for the SoftwareSerial port
  
  
  pinMode(2,OUTPUT);
  pinMode(3,OUTPUT);
  pinMode(ECHO,INPUT);
  pinMode(TRIG,OUTPUT);
  pinMode(4,OUTPUT);
  pinMode(7,OUTPUT);

}

void loop() {
  // put your main code here, to run repeatedly:
  if(robot_distance>(distance+3)){//if the robot is further from the wall than it's meant to be, then it will go forward. With 3mm of tolerance
    digitalWrite(2,HIGH);
    digitalWrite(3,HIGH);
    digitalWrite(4,LOW);
    digitalWrite(7,LOW);
    sprintf(out,"%d",distance);//the robot will send back the distance between the wall and itself while moving 
    BT.println(out);
  }
  else if(robot_distance<(distance-3)){//if the robot is further from the wall than it's meant to be, then it will go backwards. With 3mm of tolerance
    digitalWrite(2,LOW);
    digitalWrite(3,LOW);
    digitalWrite(4,HIGH);
    digitalWrite(7,HIGH);
    sprintf(out,"%d",distance);//the robot will send back the distance between the wall and itself while moving 
    BT.println(out);
  }
  else{//With +/-3mm of tolerance, the robot is programmed to stop when its as far from the wall as the smartphone told it to stop
    digitalWrite(2,LOW);
    digitalWrite(3,LOW);
    digitalWrite(4,LOW);
    digitalWrite(7,LOW);
  }  
}

ISR(TIMER0_COMPA_vect) {//TIMER0 was set to 1MHz, so this ISR will trigger every 1microsecond
  ECHO2=digitalRead(ECHO);/*ECHO is an input digital pin
			  ECHO2 will be set to HIGH if the ultrasonic sensor
			  has sent a 10ms pulse at 40kHz sound
			  and will be set to low once it has returned.
			  */
  if((ECHO2==HIGH)&&(PW==0)){
    PW++;//if the pulse has been sent and PW is still 0, then the PW count will begin
  }
  else if((ECHO2==LOW)&&(PW>0)){
    distance=(PW*10)/58;/*converts the time taken for the ultrasonic pulse to reach
						 the wall and back in microseconds to distance from the wall
						 in millimeters once the 10ms pulse returns*/
    PW=0;//resets the PW
  }
  else if(PW>0){
    PW++;//if the pulse hasn't returned then the PW will continue to have 1microsecond added
  }
}

ISR(TIMER1_COMPA_vect) {//TIMER1 was set to 9600Hz, so this ISR will trigger every 1microsecond
  if(BT.available())
  {
    input_text=(BT.read());
    robot_distance=(input_text[0]-'0')*10+(input_text[1]-'0');
    /*
    the bluetooth will receive a two-digit number
    from the smartphone in ASCII format, this then
    gets transformed into an integer between 99 and 0
    */
  }
}

ISR(TIMER2_COMPA_vect) {
	/*
	ISR2 was set to 1kHz, which means it will trigger 1000 times per second
	*/
  tim1_count++;//tim1_count will increase every millisecond
  if((tim1_count/100)!=0){//every 100ms, TRIG will send out an ultrasonic pulse
    digitalWrite(TRIG,HIGH);
    count_start++;//this will also start the counter
  }
  if(count_start!=0){
    count_start++;
    if(count_start>=10){//we want the utrasonic pulse to last 10ms
      digitalWrite(TRIG,LOW);//so once 10ms has passed, TRIG will be reset to low
      count_start=0;
    }
  }
  if(tim1_count>999){//tim1_count will be reset to zero ever one second
    tim1_count=0;
  }
}