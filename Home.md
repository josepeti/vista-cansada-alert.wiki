#include <Stepper.h>

const int stepsPerRevolution = 2048;

Stepper myStepper(stepsPerRevolution, 8, 10, 9, 11);

#include <IRremote.h>

int RECV_PIN = 7;

int tiempo = 40; // 40 aprox 5s

int conta = 0;

int aprieta = 510;

int aprietes = 0;


IRrecv irrecv(RECV_PIN);

decode_results results;

unsigned long lastCode;
int contador = 0;

void setup()
{
  Serial.begin(9600);

  Serial.println("Enabling IRin");
  irrecv.enableIRIn(); // Start the receiver
  Serial.println("Enabled IRin");


  myStepper.setSpeed(10);
  Serial.begin(9600);

}

void loop() {
  if (irrecv.decode(&results)) {

    if (results.value == 0xFFFFFFFF) {
      contador++;
      lastCode = millis();
    }

    irrecv.resume(); // Receive the next value
  }

  if (millis() - lastCode > 500) {

    myStepper.step(-(aprietes * aprieta));

    if (contador > 0)

      contador = contador - 10;

    aprietes = 0;

    lastCode = millis();


  }

  Serial.println(contador);

  if ((contador == tiempo) || (contador == tiempo * 2) || (contador == tiempo * 3) || (contador == tiempo * 4)) {

    myStepper.step(aprieta);
    aprietes = aprietes + 1;
  }
  delay(100);
}
