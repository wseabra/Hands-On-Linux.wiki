## Identificando VID(Vendor ID) e PID(Product ID) e modificando Makefile

use **lsusb** para listar os USBs conectados:

![image](https://github.com/user-attachments/assets/268b464c-e86e-4d35-8bb6-03c8146f973d)

O VID e PID sao respectivamente 10c4 e ea60.
No arquivo **probe.c** adicione os valores em seus respectivos campos Vendor_ID e Product_ID
![image](https://github.com/user-attachments/assets/7f270bc9-2d88-4fbd-8a4e-419004bb4d2b)

Esses valores estao em HEX, entao adicione "0x" em seus inicios.

-------------------------------------------------------------------------------------------

Indo para o **Makefile**

![image](https://github.com/user-attachments/assets/289c0db2-e741-4636-9538-431446a0d024)

Adicione o nome do arquivo a ser compilado, no nosso caso será o _probe_ :
![image](https://github.com/user-attachments/assets/c4e7c2b8-92d9-4b4a-a3df-7a25750404d2)

Extra: Atribui o PATH do kernel a uma variável chamada KDIR.

Rode o Make no terminal para ele gerar nosso modulo: 
![image](https://github.com/user-attachments/assets/8ba67190-e2a0-427d-be64-5dfd34de9253)

Use **sudo insmod probe.ko** para instalar o modulo e use **lsmod | grep** probe para verificar se o mesmo foi instalado
![image](https://github.com/user-attachments/assets/7e8e719e-d174-4b07-97f1-febdbeb9c133)

Use **sudo dmesg -w** para mostrar os logs no kernel e plugue sua ESP na porta.

Caso funcione direto, **PARABÉNS**!!!!!! vc tem sorte, mas o buraco é mais embaixo.

No nosso caso, tivemos que alocar o driver na ESP32 na blacklist para assim o nosso driver funcionar.

A Blacklist fica em **/etc/modprobe.d/blacklist.conf** pegue o nome do driver da ESP32 que é ****"cp210x"**** e adicione nessa blacklist _(comente para nao esquecer, please)_ 🌹 

![image](https://github.com/user-attachments/assets/b2d80350-df54-47bf-a8f8-bf4df956f2bc)


Apague o driver **cp210x** e desplugue e plugue sua ESP32.

Voilà, seu módulo está Funcional.

![image](https://github.com/user-attachments/assets/3cff6794-fa0b-4aa6-b838-26f51abda88e)






