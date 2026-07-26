Titulo: 1 - Montar o prototipo ESP32 e firmware a partir das especificações

No experimento usamos o ESP32 V1.
Usamos GND e 3V3 para alimnetar o circuito.
O Led foi conectado ao GND e a um resistor de 220 Ohms que por sua vez foi conectado ao pino 2, que gera a saída que configura a luminosidade do Led.

O LDR foi conectado ao GND e a um resistor de 10k que por sua vez foi conectado ao 3v3. O sinal do LDR é lido na interseção do LDR e o resitor, conectado ao pino 4 do ESP32. O pino 4 foi usado como ldrPin, consulta o valor cru lido do sensor LDR (0~4000).

 

<img width="558" height="335" alt="image" src="https://github.com/user-attachments/assets/23c71892-705b-4b1a-8668-4d0242938bc2" />
