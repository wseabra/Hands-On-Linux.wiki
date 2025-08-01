**Definição de sysfs e algumas funções:**

É um sistema de arquivos virtual no Linux que expõe informações sobre dispositivos, drivers, e subsistemas do kernel para o espaço de usuário, ou seja, o usuário pode ver, ler e até escrever valores diretamente no kernel através de arquivos especiais, como se fossem arquivos normais.
Algumas funções:
* Ler informações do kernel;
* Alterar configurações de dispositivos ou módulos do kernel;
* Interagir com drivers personalizados.

**Atributos da struct kobj_attribute e suas funções:**
```
static struct kobj_attribute  led_attribute = __ATTR(led, S_IRUGO | S_IWUSR, attr_show, attr_store);
```
1. led:Esse é o nome do arquivo que será criado dentro do diretório,
1. S_IRUGO: Concede permissão de leitura (Read) para o usuário (User), grupo (Group) e outros (Others)
1. S_IWUSR: Concede permissão de escrita (Write) apenas para o usuário (User), que geralmente é o root
1. attr_show: É um ponteiro para a função que será executada quando o arquivo for lido. 
1. attr_store: É um ponteiro para a função que será executada quando algo for escrito no arquivo.

* Jefferson Damião: Escrita do código;
* Sarah Julia: Escrita do código;
* Waldomiro: Escrita do código;
* Bruno: Escrita do código;
* Laiana: Escrita do código;