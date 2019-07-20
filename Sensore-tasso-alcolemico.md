
L'obiettivo è quello di creare uno spaventapasseri dotato di un sensore  tasso alcolemico. 
Al fine di realizzare il progetto , è stato utilizzato un sensore di gas mq3, per rilevare l'alcol presente nel respiro, un led rgb e una scheda arduino.

Quattro pin sono stati saldati al sensore di gas, rispettivamente il vcc, ground, nc e sig, sono poi inseriti nella porta A0.
Il led rgb è stato in seguito collegato alla scheda arduino, tramite il ground,  e gli attacchi 2, 3 e 4.

Infine è stato creato il software, il cui codice è:
```int r = 4;
int g = 3;
int b = 2;
int rgb[] = {r, g, b};


void setup() {
  Serial.begin(9600);
  /*pinMode(r, OUTPUT);
  pinMode(g, OUTPUT);
  pinMode(b, OUTPUT);

  digitalWrite(r, HIGH);
  digitalWrite(g, LOW);
  digitalWrite(b, LOW);
  delay(100);

  digitalWrite(r, LOW);
  digitalWrite(g, HIGH);
  digitalWrite(b, LOW);
  delay(100);

  digitalWrite(r, LOW);
  digitalWrite(g, LOW);
  digitalWrite(b, HIGH);
  delay(100);
*/

}

void loop() {

  float sensor_volt;
  float RS_gas; // Get value of RS in a GAS
  float ratio; // Get ratio RS_GAS/RS_air
  int sensorValue = analogRead(A0);
  sensor_volt = (float)sensorValue / 1024 * 5.0;
  RS_gas = (5.0 - sensor_volt) / sensor_volt; // omit *RL

  /*-Replace the name "R0" with the value of R0 in the demo of First Test -*/
  ratio = RS_gas / 0.60; // ratio = RS/R0
  /*-----------------------------------------------------------------------*/

  if (ratio > 50) {

    // led verde
    Serial.println("verde");
    analogWrite(r, 0);
    analogWrite(g, 255);
    analogWrite(b, 0);

  } else if ((ratio <= 50.00)  && (ratio > 30)) {

    // led arancio
    Serial.println("arancio");
    analogWrite(r, 255);
    analogWrite(g, 30);
    analogWrite(b, 0);


    
  } else if (ratio <= 30) {

    // led rosso
    
    Serial.println("rosso");
    analogWrite(r, 255);
    analogWrite(g, 0);
    analogWrite(b, 0);
  }

  Serial.print("sensor_volt = ");
  Serial.println(sensor_volt);
  Serial.print("RS_ratio = ");
  Serial.println(RS_gas);
  Serial.print("Rs/R0 = ");
  Serial.println(ratio);

  Serial.print("\n\n");

  delay(1000);


}

```


Il sensore si illuminerà di tre colorazioni differenti in base al tasso alcolemico
