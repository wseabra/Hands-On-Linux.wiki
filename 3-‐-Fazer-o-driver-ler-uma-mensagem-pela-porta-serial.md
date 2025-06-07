## Entendendo Função Usb_bulk_msg


```
SYNOPSIS
int usb_bulk_msg(struct usb_device * usb_dev, unsigned int pipe, void * data, int len, int * actual_length, int timeout);
```


Visto que a função usb_bulk_msg não atribui o buffer como um todo, a leitura e feita de caracter por caracter de forma individual. 🌹 




Por isso foi necessario fazer um buffer isolado para receber tais caracteres enquanto o loop estava sendo executado. 


```
char buffer[64];
        bool endloop = false;
        int bufferIdx = 0;
        while (!endloop)
        {
            ret = usb_bulk_msg(smartlamp_device, usb_rcvbulkpipe(smartlamp_device, usb_in), usb_in_buffer, min(usb_max_siz>
            if (ret) {
                endloop = true;
                bufferIdx = 0;
                continue;
            }
            if (usb_in_buffer[0] != '\n')  {
                buffer[bufferIdx] = usb_in_buffer[0];
                bufferIdx++;
                continue;
            } else {
                buffer[bufferIdx] = '\0';
                endloop = true;
                continue;
            }
            bufferIdx = 0;
        }
```


MAIN LINE - WALDOMIRO SEABRA
BACK LINE - JEFFERSON DAMIAO , SARAH JULIA 



