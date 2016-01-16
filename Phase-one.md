# First Phase

![Circuit Layout](https://github.com/DavidPos/TempControl/blob/master/Photos/Photon%20temp%20sensor%20layout.jpg)

First Phase is to connect a temperature sensor to the Particle Photon and have it send that data to an android device.

Using a TMP36 IC to get the temperature, on the circuity layout there is a capacitor to help with reducing noise and increase the accuracy of the sensor. It is optional. 

[Data sheet for temperature sensor](http://www.analog.com/static/imported-files/data_sheets/TMP35_36_37.pdf)

## Code for Photon

```
double temperature = 0.0;
void setup()
{
 // Use serial port for debug print
 Serial.begin(9600);
 // register API variable
 Particle.variable("temperature", &temperature, DOUBLE);
 pinMode(A5, INPUT);
}
void loop()
{
 int analogValue = analogRead(A5);
 double voltage = 3.3 * ((double)analogValue / 4095.0);
 // http://www.analog.com/static/imported-files/data_sheets/TMP35_36_37.pdf
 temperature = (voltage - 0.5) * 100;
 Serial_printf("voltage=%g temperature=%g", voltage, temperature);
 delay(500);
}
```