![WhatsApp Image 2025-06-06 at 16 47 05](https://github.com/user-attachments/assets/34063eae-b5f8-4bb6-82a5-ff1cd9bb67b8)
![WhatsApp Image 2025-06-06 at 16 36 45](https://github.com/user-attachments/assets/84b1bf85-3574-4583-b675-afd8e5a5df05)

Pino do led na porta G13.
Pino do LDR na porta G34.

O circuito consiste em duas partes: o output na parte do led e o input da parte do LDR. A saída da ESP32 pelo modulo de desenvolvimento tem 5V de tensão, valor que excede a capacidade do led, por isso é posto um resistor em série para reduzir a corrente e dividir a tensão. Na parte do input o LDR esta em série com um resistor configurando um divisor de tensão, cuja tensão no resistor muda conforme a resistencia do LDR muda, tensão essa que é lida pela porta da ESP32 e interpretada.

Principais Dúvidas:
Como montar corretamente o protótipo.

O que é uma entrada analógica e como ela funciona.

Dificuldades no entendimento do código que interage com o ESP32.

Principais Soluções:
Apoio e colaboração da equipe para resolver problemas práticos durante a montagem e programação.

Orientações do monitor e uso da plataforma do curso para esclarecer dúvidas técnicas e revisar conceitos.

Waldomiro Seabra: Implementação e ajuste no código;
Bruno Solimões: Montagem do protótipo;
Laiana Cavalcante: Montagem do protótipo;
Jefferson Damião: Montagem do protótipo.