L'obiettivo prefissato è quello di integrare, con una tecnologia Arduino, i circuiti preesistenti, che perimetrano l'area coltivabile, al fine di limitare e prevenire gli attacchi da parte dei cinghiali. 

Al fine di realizzare il nostro progetto, per quanto riguarda la parte hardware è stato utilizzato uno spezzone di cavo apposito,  utilizzato già consuetamente per recintare i campi, una resistenza da 10 mega, un sistema arduino e un connettore mkr.
Per la parte software, la  libreria che abbiamo utilizzato è [CapacitiveSensor](https://www.pjrc.com/teensy/td_libs_CapacitiveSensor.html), che permette di creare sensori in grado di rilevare tocco e prossimità, mediante variazioni del campo magnetico in prossimità del veicolo.<a href="http://it.tinypic.com?ref=25zp66x" target="_blank"><img src="http://i63.tinypic.com/25zp66x.jpg" border="0" width="50%" height="50%" alt="Image and video hosting by TinyPic"></a>

Una parte del cavo è stata saldata alla resistenza che, a sua, volta è stata saldata a un pin,  inserito nel D4. L'altra parte  è stata saldata ad un filo arduino, che in seguito è stato saldato ad un pin inserito in d2.
Su arduino è stato caricato il seguente codice:

```
#include <CapacitiveSensor.h>

/*
 * CapitiveSense Library Demo Sketch
 * Paul Badger 2008
 * Uses a high value resistor e.g. 10M between send pin and receive pin
 * Resistor effects sensitivity, experiment with values, 50K - 50M. Larger resistor values yield larger sensor values.
 * Receive pin is the sensor pin - try different amounts of foil/metal on this pin
 */


CapacitiveSensor   cs_4_2 = CapacitiveSensor(4,2);        // 10M resistor between pins 4 & 2, pin 2 is sensor pin, add a wire and or foil if desired
//CapacitiveSensor   cs_4_6 = CapacitiveSensor(4,6);        // 10M resistor between pins 4 & 6, pin 6 is sensor pin, add a wire and or foil
//CapacitiveSensor   cs_4_8 = CapacitiveSensor(4,8);        // 10M resistor between pins 4 & 8, pin 8 is sensor pin, add a wire and or foil

void setup()                    
{
   cs_4_2.set_CS_AutocaL_Millis(0xFFFFFFFF);     // turn off autocalibrate on channel 1 - just as an example
   Serial.begin(9600);
}

void loop()                    
{
    long start = millis();
    long total1 =  cs_4_2.capacitiveSensor(30);
    //long total2 =  cs_4_6.capacitiveSensor(30);
    //long total3 =  cs_4_8.capacitiveSensor(30);

    Serial.print(millis() - start);        // check on performance in milliseconds
    Serial.print("\t");                    // tab character for debug windown spacing

    Serial.println(total1);                  // print sensor output 1
    //Serial.print("\t");
    //Serial.print(total2);                  // print sensor output 2
    //Serial.print("\t");
    //Serial.println(total3);                // print sensor output 3

    delay(10);                             // arbitrary delay to limit data to serial port 
}
```

Dal plotter seriale  è stato possibile visualizzare la variazione di campo magnetico all'avvicinarsi al cavo di un corpo conduttore. 

