# Configurações 

# CONFIGURAÇÃO DO GPS PARA ENTRADA NMEA

Para utilizar o GPS com ROS, é necessário configurar as portas do ROVER para que ele permita saída de mensagens do tipo NMEA. A configuração precisa ser realizada no aplicativo [GPS Configurator ](kb.unavco.org/kb/assets/331/GPSCfg-v3711.exe)  da Trimble (A versão 3.771 foi utilizada para a configuração).  **OBS: Conectar a antena no ROVER antes de conecta-lo ao computador ou colocar a bateria nele.**



Para conectar o ROVER no computador, basta utilizar uma de suas portas de dados (1 ou 2). É necessário utilizar um adaptador caso o computador utilizado não possua entrada para porta serial. Dentre vários adaptadores utilizados, o único que funcionou com os dispositivos TRIMBLE (GPS RTK e o GPS da trimble utilizado no Seekur Jr), foi o mostrado abaixo:

![Adaptador serial](https://user-images.githubusercontent.com/44469467/62157631-ffc60a80-b2e3-11e9-9745-b3615403b6c1.png)



Se você for configurar a porta 1 para saída NMEA, conecte o ROVER no computador pela porta 2. Caso for utilizar a porta 2 para saída NMEA, conecte-o através da porta 1.


![Conexões](https://user-images.githubusercontent.com/44469467/62157802-5f241a80-b2e4-11e9-8fd9-b4ba0db72711.png)




Após instalar o GPS Configurator, selecionar o dispositivo utilizado e a porta. Selecione a opção Trimble R8/R6/R4 e aperte em conectar 

![gpsconfig1](https://user-images.githubusercontent.com/44469467/62158022-e3769d80-b2e4-11e9-8fe8-c7bcfa15b1f7.png)

Em seguida, selecione a aba Serial outputs. Nesta aba é possível configurar quais tipos de mensagens, a frequência e a porta de saída. Para utilizar mensagens NMEA, selecione o botão "Add" na janela NMEA.

![gpsconfig2](https://user-images.githubusercontent.com/44469467/62158178-3fd9bd00-b2e5-11e9-86a8-579b5ef40c57.png)

Selecione ao tipo de mensagem, a frequência e a porta. As mensagens recomendadas são:

* GGA - Possui latitude, longitude e tipo de correção.  
* GST - Contém informações de erro.
* PJT - Tipo de projeção utilizada.

Porém outros tipos de mensagens também podem ser utilizadas.


![Configuração](https://user-images.githubusercontent.com/44469467/62158519-005fa080-b2e6-11e9-823e-dd50d4894bb5.png)

Na seção "Port settings" altere a opção "Parity" da porta a ser utiliza para "None". Após selecionar todas as mensagens desejadas, pressione "Aplicar" e em seguida "OK".

# LEITURA DAS MENSAGENS NMEA 

É possível realizar o monitoramento das mensagens através do Windows e linux. 

## Windows 

Para o Windows foi utilizado o programa [Visual GPS View](https://www.visualgps.net/#visualgpsview-content), que permite vizualizar as mensagens NMEA vindas da porta serial, latitude, longitude, altitude, informações sobre o número de satélites e etc. Para utilizar, basta instalar o programa, conectar o GPS ao computador e utilizar o programa para realizar a leitura do GPS.

## Linux 

Caso seja necessário realizar a leitura das mensagens NMEA sem tratamento, pode-se utilizar o comando _cat_. Primeiramente é necessário ter a permissão para ler da porta. Quando utiliza-se um adaptador USB/Serial, normalmente a porta fica registrada em _/dev/ttyUSB0. 

* Para alterar a permissão:

```sh
$ sudo chmod 555 /dev/ttyUSB0 # Permissão para leitura e execução
```

Em seguida, é necessário alterar, caso necessário, o Baudrate da porta. Utilize o comando a seguir para conferir qual atual configuração da porta:

```sh
$ stty -F /dev/ttyUSB0
```
A resposta será parecida com: 

```sh
speed 9600 baud; line = 0;
-brkint -imaxbel
```

Para alterar o baudrate:

```sh
$ stty -F /dev/ttyUSB0 38400
```

Depois de configurar a porta, basta utilizar:

```sh
$ cat /dev/ttyUSB0
```
 
# ROS

Para utilizar o GPS no ROS é necessário que o GPS esteja configurado com a mensagem NMEA _GGA_. É necessário também possuir o pacote [NMEA_navsat_driver](https://github.com/ros-drivers/nmea_navsat_driver.git). Após baixar o pacote acima, basta utilizar o seguinte comando:

```sh
$ rosrun nmea_navsat_driver nmea_serial_driver _port:=/dev/ttyUSB0 _baud:=38400
```
O tópico /fix possúi informações sobre localização. O /vel sobre a velocidade do GPS (O pacote não calcula a velocidade de acordo com as posições. É necessário que o próprio GPS disponibilize tal informação). O tópico /time_reference possui o timestamp do GPS.

# SALVAR MENSAGENS 

É possível salvar as mensagens NMEA ou latitude e longitude impressas no terminal para posterior análise. Para isso, uma alternativa é o comando _tee._ Pode-se usar em conjunto com o comando _tee_ o comando _timeout_, para ter o controle do tempo que as mensagens serão salvas. 

* Para salvar direto do ROS:

```sh
$ timeout 10s rostopic echo /fix | tee ~/Documents/Logs/Mensagem_ROS_GPS  # Salva 10 segundo das mensagens do tópico /fix do terminal. O arquivo será salvo na pasta Logs com o nome de Mensagem_ROS_GPS
```
 * Para salvar as mensagens NMEA antes de serem processadas pelo pacote NMEA_navsat_driver:

```sh
$ timeout 10s cat /dev/ttyUSB0 | tee ~/Documents/Logs/Mensagem_NMEA_GPS  # Salva 10 segundo das mensagens das mensagens NMEA
```