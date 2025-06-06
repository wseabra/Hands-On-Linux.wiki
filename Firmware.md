Esse firmware controla a intensidade em um LED e retorna através da serial o valor adquirido pelo sensor LDR e o valor atual do LED.

O setup inicia a comunicação serial, configura os dois pinos usados e escreve o valor inicial (10% de 255) no led. Após isso chama o método `processCommand(GET_LDR)` que escreve na saída serial o valor atual obtido pelo sensor ldr
```
void setup() {
    Serial.begin(9600);

    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);
    analogWrite(ledPin,getLedNormalizedVal(ledVal));
    processCommand(GET_LDR);
    Serial.printf("SmartLamp Initialized.\n");
}
```
O loop principal espera por uma interação na serial para processar o comando recebido
```
void loop() {
    //Obtenha os comandos enviados pela serial 
    //e processe-os com a função processCommand
    if (Serial.available() > 0) {
        String command = Serial.readString();
        command.trim();
        processCommand(command);
    }
    delay(100);
}
```

O método `processCommand()` processa o comando recebido pela serial e envia a resposta adequada, sendo o valor atual do led, o valor atual do ldr ou sucesso/falha ao configurar o valor do led.
O método ledUpdate() configura o valor do do led dentro dos valores possíveis, 0% a 100% de 255.
```
void processCommand(String command) {
    String cmd;
    if (command.length() >= 7) {
        cmd = command.substring(0,7);
        if (cmd == GET_LDR) {
            Serial.printf("RES GET_LDR %d\n", ldrGetValue());
            return;
        } else if (cmd == GET_LED) {
            Serial.printf("RES GET_LED %d\n", ledVal);
            return;
        } else if (cmd == SET_LED && command.length() >= 9) {
            String val = command.substring(8);
            int ledInt = val.toInt();
            ledUpdate(ledInt);
            return;
        }
    }
    Serial.printf("ERR Unknown command.\n");
}

// Função para atualizar o valor do LED
void ledUpdate(int ledInt) {
    // Valor deve convertar o valor recebido pelo comando SET_LED para 0 e 255
    // Normalize o valor do LED antes de enviar para a porta correspondente
    if (ledInt >= 0 && ledInt <= 100) {
        ledVal = ledInt;
        analogWrite(ledPin,getLedNormalizedVal(ledVal));
        Serial.printf("RES SET_LED 1\n");
    } else {
        Serial.printf("RES SET_LED -1\n");
    }
}
```
`getLedNormalizedVal()` retorna o valor normalizado do led, recebe um valor de 0 a 100 e retorna o valor equivalente no range de 0 a 255
`ldrGetValue()` retorna o valor do ldr normalizado para ser de 0 a 100
```
int getLedNormalizedVal(int val) {
    return ((float)val/100)*255;
}

// Função para ler o valor do LDR
int ldrGetValue() {
    float ldrVal = analogRead(ldrPin);
    ldrVal = (ldrVal/ldrMax)*100;
    if (ldrVal > 100)
        ldrVal = 100;
    return (int)ldrVal;
}
```

## Sáida do Serial Monitor

![Screenshot_20250606_181525](https://github.com/user-attachments/assets/acead2f9-1a67-4770-8746-c301870025cc)
