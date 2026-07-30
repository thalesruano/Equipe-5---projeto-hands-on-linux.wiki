Titulo: 1 - Montar o prototipo ESP32 e firmware a partir das especificações

1. Objetivo

Esta atividade teve como objetivo montar o protótipo inicial de SmartLamp utilizando um ESP32, um LED, 2 resistores com resistência de 220 ohms e 10kohms, 1 sensor de luminosidade, jumpers e 1 protoboard. 

O circuito foi desenvolvido para permitir:

1. Controle da intensidade do LED por meio do ESP32;
2. A leitura da luminosidade ambiente utilizando o sensor LDR;
3. A visualização do sensores lidos pelo sensor por meio do monitor serial;
4. A preparação do protótipo para a futura integração com o driver linux.

2. Componentes utilizados

Foram utilizados os seguintes componentes:

- 1 ESP32;
- 1 Protoboard;
- 1 LED;
- 1 Sensor LDR;
- 1 Resistor de 220Ω;
- 1 Resistor de 10kΩ;
- Jumpers;
- 1 cabo USB para alimentação e comunicação com o ESP32.

3. Alimentação do circuito

O circuito foi alimentado diretamento pelo ESP32.
Foram utilizados os seguintes pinos:

3v3 --> Alimentação de 3,3V do circuito
GND --> Aterramento do circuito

4. Montagem do LED

O LED foi conectado entre o GPIO 2 e o GND do ESP32. Para limitar a corrente elétrica e proteger o LED e o GPIO do ESP32, foi utilizado um resistor de 220Ω em série.

Vale ressaltar que o GPIO 2 foi configurado como uma saída digital. Dessa forma, o ESP32 pode controlar o estado do LED e quando utilizada modulação PWM, também pode controlar a intensidade luminosa.

5. Montagem do sensor LDR

O sensor LDR foi conectado em conjunto com um resistor de 10 kΩ, formando um divisor de tensão.

A montagem foi realizada da seguinte forma:
O LDR foi conectado ao GND e a um resistor de 10k Ohms que por sua vez foi conectado ao 3v3. O sinal do LDR é lido na interseção do LDR e o resistor, conectado ao GPIO 4 do ESP32. O GPIO 4 foi usado como ldrPin, consulta o valor de leitura do sensor LDR (0~4000).

No firmware, o GPIO 4 foi definido como o pino de leitura do sensor, exe: const int ldrPin = 4;

obs.: Como o LDR  foi conectado entre o ponto de leitura e o GND, o comportamento observado é:
* com maior incidência de luz, a resistência do LDR diminui e o valor lido tende a diminuir;
* com menor incidência de luz, a resistência do LDR aumenta e o valor lido tende a aumentar.

Esse comportamento pode variar caso a posição do LDR e do resistor no divisor de tensão seja invertida.

6. Pinos utilizados

LED ----------> GPIO 2 --> Controle do acionamento e da luminosidade
LDR ----------> GPIO 4 --> Leitura analógica da luminosidade
Alimentação --> 3V3 -----> Alimentação do circuito
Aterramento --> GND -----> Aterramento do circuito

7. Firmware Utilizado

`// Defina os pinos de LED e LDR
// Defina uma variável com valor máximo do LDR (4000)
// Defina uma variável para guardar o valor atual do LED (10)

int ledPin = 18;
int ldrPin = 33;
int ledValue = 10;
int ldrMax = 4000;
void ledUpdate();
int ldrGetValue();
void processCommand(String command);


void setup() {
    Serial.begin(9600);
    
    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);
    
    Serial.printf("SmartLamp Initialized.\n");
    processCommand("GET_LDR\n");

}

// Função loop será executada infinitamente pelo ESP32
void loop() {
    if (Serial.available() > 0) {
        String command = Serial.readStringUntil('\n');
        
        if (command.length() > 0) {
            processCommand(command);
        }
    }
}
void processCommand(String command) {
    command.trim(); 
    
    // Processa o comando GET_LDR
    if (command.startsWith("GET_LDR")) {
        int ldrVal = ldrGetValue();
        Serial.printf("RES GET_LDR %d\n", ldrVal);
    }
    // Processa o comando SET_LED X
    else if (command.startsWith("SET_LED")) {
        int spaceIdx = command.indexOf(' ');
        if (spaceIdx != -1) {
            int val = command.substring(spaceIdx + 1).toInt();
            ledValue = constrain(val, 0, 100); // Garante escala entre 0 e 100
            ledUpdate();
            Serial.printf("RES SET_LED 1\n");
        } else {
            Serial.printf("RES SET_LED -1\n");
        }
    }
    // Processa o comando GET_LED
    else if (command.startsWith("GET_LED")) {
        Serial.printf("RES GET_LED %d\n", ledValue);
    }
}

// Função para atualizar o valor do LED
void ledUpdate() {

   int pwmValue = map(ledValue, 0, 100, 0, 255);
    pwmValue = constrain(pwmValue, 0, 255);
    analogWrite(ledPin, pwmValue);
}

// Função para ler o valor do LDR
int ldrGetValue() {
   // Leia o sensor LDR e retorne o valor normalizado entre 0 e 100
    int rawValue = analogRead(ldrPin);
    // Normalização usando o valor ldrMax (4000)
    int normalizedValue = map(rawValue, 0, ldrMax, 0, 100);
    // Garante que o retorno fique estritamente no intervalo [0, 100]
    return constrain(normalizedValue, 0, 100);
}`

8. Testes realizados

Após a montagem, foram realizados os seguintes testes:

* Verificação das conexões entre o ESP32, o LED e o sensor LDR;
* Upload do firmware para o ESP32;
* Verificação dos valores de LDR e LED (GET_LED) e (GET_LDR);
* Cobrir o sensor para reduzir a liminosidade;

9. Foto da montagem

<img width="558" height="335" alt="image" src="https://github.com/user-attachments/assets/23c71892-705b-4b1a-8668-4d0242938bc2" />

10. BUGs enfrentados e possíveis soluções

1. O led não acendia

possíveis causas: 
- polaridade invertida do LED;

2. Utilizado um arduino e um ESP32 inicialmente

1- Setup pessoal em casa e sem software instalados;
2- versão de software incompatíveis;

11. Resulatado da atividade

Ao final da atividade, o protótipo foi montado e testado.

O ESP32 foi capaz de:

alimentar o circuito utilizando os pinos 3V3 e GND;
controlar o LED conectado ao GPIO 2;
realizar a leitura do sensor LDR pelo GPIO 4;
apresentar os valores do sensor no monitor serial;
responder às variações de luminosidade aplicadas ao LDR.

A montagem está preparada para as próximas etapas do projeto, que incluem a comunicação serial com o Linux e a integração com o driver do SmartLamp.

12. Alunos responsáveis pela atividade

1. Thales Ruano
- Realizou a montagem do circuito no protoboard;
- Realizou os testes no monitor serial;
- Analisou os valores obtidos no sensor.

2. Elizeu
- Desenvolveu o firmware;
- Implementou a leitura analógica do LDR;

3. Jackeline Dourado
- Documentou os resultados da atividade;
- Revisou o código e a documentação;
