Welcome to the LED wiki!
void setup() 
{
  for(int i=10;i<=13;i++)
{
 pinMode(i, OUTPUT);
}
}
void loop()
{
 for(int i=10;i<=13;i++)
  {digitalWrite(i, HIGH);
  delay(500);
  digitalWrite(i, LOW);}
}  

https://github.com/Naseemhadi/LED/assets/159110936/a0a4f813-3f24-4994-b1be-74ff63cd2445

