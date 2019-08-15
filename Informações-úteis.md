# CARACTERÍSTICAS GPS R4

## Painel Frontal

O GPS Trimble R4 possui um painel frontal com 3 LEDs que servem para a indicação de bateria, conexão de rádio e rastreamento de satélites. 

![image](https://user-images.githubusercontent.com/44469467/62215451-5d5a6580-b37d-11e9-9218-ca6c7e721844.png)

Além disso, ele possui apenas um botão. Pressione o botão para ligar, desligar ou realizar outras funções, como descrito abaixo:

![image](https://user-images.githubusercontent.com/44469467/62215253-f6d54780-b37c-11e9-8536-c3a0930d8b38.png)

** OBS: ** Ao manter pressionado o botão para desligar o GPS, o LED de satélites irá piscar indicando que se já se passou 2 segundos.

### LEDs

A tabela abaixo mostra os possíveis padrões dos LEDs para indicar o funcionamento do GPS:

![LEDs](https://user-images.githubusercontent.com/44469467/62215676-c2ae5680-b37d-11e9-88a5-6f52710049a8.png)

## Portas 

O GPS (Rover e Base) possuem duas portas de troca de dados na parte inferior. A porta 1 pose ser utilizada tanto para transferência de dados quanto para alimentar o GPS, já a porta 2 serve apenas para comunicação. 

![Portas](https://user-images.githubusercontent.com/44469467/62216408-17060600-b37f-11e9-9f51-97f42c8ce335.png)

Para mais informações sobre a função de cada pino, veja o manual do fabricante, Cápitulo 9: Cables and Connectors.

# ESPECIFICAÇÕES TÉCNICAS

Visando a a integração do Rover em uma plataforma robótica móvel, é importante considerar as seguintes características do GPS:

* Peso: 1.34 Kg
* Dimensões: 19.0 cm de diâmetro e 11.2 cm de altura (considerando conectores). Porém recomenda-se a utilização de alguma haste para aumentar a altura total.
* Alimentação: 11 - 28 V DC na porta 1.
* Tempo de operação utilizando apenas bateria interna: O tempo de operação pode variar de 3.7 horas (3 horas e 40 minutos) a 5.8 horas (5 horas e 50 minutos). O tempo de duração vai depender diretamente do modo de operação do GPS, sendo o modo RTK o que mais consume e o modo apenas receptor o que menos consume.
* Temperatura de operação: -40ºC a 65ºC
* Resistência: Resistência a água e poeira IP67 com proteção a submersão temporária de até 1 metro na água.
* Output:  NMEA-0183: AVR; GGA; GSA; GST; GSV; PTNL,GGK; PTNL,GGK_SYNC; HDT; PTNL,PJK; PTNL,PJT; RMC, ROT; PTNL,VGK; VHD; VTG; ZDA; GSOF (Trimble Binary Streamed Output); RT17;   
* Comunicação: Duas portas seriais RS-232 com baudrate de até 115200. Normalmente utiliza-se 38400.
* Inicialização pode ser realizada em movimento ou não, tendo tempo de até 20s. 

# LEVANTAMENTO

## Métodos de Levantamento 

Após a estação estiver completamente montada, é possível realizar o levantamento da posição através da controladora. Para isso, ligue os dois GPS, pressionando os botões Além do método RTK, estão disponíveis os seguintes tipos de levantamento:

* RTK e Preenchimento - Este tipo de levantamento permite continuar um levantamento cinemático quando um contato de rádio é perdido. Os dados de preenchimento devem ser pós-processados.

* RTK e Registro de dados - Este tipo de levantamento registra dados GNSS não processados durante um levantamento RTK.

*  FastStatic - Um levantamento FastStatic é um levantamento pós processado que usa ocupações de até 20 minutos para coletar dados GNSS brutos. Os dados são pós processados para obtenção de precisões abaixo do centímetro. Tipicamente, os tempos de ocupação variam com base no número de satélites. Requer-se no mínimo quatro satélites.


## MÉTODOS DE POSICIONAMENTO - GPS 

O GPS possui 3 métodos para calcular a posição do receptor, sendo eles:

### Absoluto

Utiliza o receptor isolado, realizando medições de pseudodistância sem nenhum tipo de correção.

### Relativo

O  método de posicionamento relativo é aquele em que as observações são realizadas por, pelo menos, dois receptores GPS, sendo um instalado em um local cujas coordenadas são conhecidas (estação de referência) e outro nos pontos a determinar (estação móvel), formando assim um vetor ou linha de base. Para o cálculo do vetor formado são usadas as equações da pseudodistância através do código e da fase portadora.

### Diferencial 

O posicionamento diferencial (DGPS) consiste no posicionamento de uma estação móvel, por meio de correções diferenciais de pseudodistâncias, geradas por uma estação de referência através do protocolo de comunicação RTCM (Radio Technical Commission for Maritime Services). Provém alta precisão, podendo fornecer erros na escala de centímetros. 

Dentro do método diferencial existe ainda o sistema **RTK**. O sistema RTK (Posicionamento Cinemático em Tempo Real) é composto por uma base de coordenadas conhecidas, que através de um link de rádio envia informações (correções) para o receptor móvel (rover), que faz o processamento dos dados em
tempo real. O protocólo utilizado para as correções é o RTCM (Radio Technical Comission for Maritime Services).

O método diferencial não provém correções associadas aos receptores, como: Ruídos, interferências externas nos canais de recepção, multicaminho e incertezas nas estações de referência.


# VÍDEOS

A seguir há vários vídeos que podem ser utilizados para ajudar na utilização e configuração do GPS Trimble R4. É importante ressaltar que nem todos os vídeos possuem o mesmo software ou materiais utilizados no GPS do laboratório. 

  *  [Iniciando um levantamento em tempo real com o R4 RTK pelo software TRIMBLE Survey Controller](https://www.youtube.com/watch?v=qGWluP9zQo8) 
  * [Montagem do receptor GNSS BASE TRIMBLE R4 RTK com rádio externo TDL-450H](https://www.youtube.com/watch?v=0pPLLHCEqLw)
  * [Montagem do receptor GNSS ROVER TRIMBLE R4 RTK (rádio interno) com coletora TSC2](https://www.youtube.com/watch?v=B4jl4sDqHu8)
  * [Finalizando o levantamento e desmontando o conjunto de receptores GNSS TRIMBLE R4 RTK](https://www.youtube.com/watch?v=oWcrMbk10mA)
  * [Utilização da tecnologia RTX no receptor GNSS SPECTRA SP-60](https://www.youtube.com/watch?v=XeTWWIAIV_o)
  * [Como Iniciar Levantamento Topográfico com RTK Trimble](https://www.youtube.com/watch?v=2ugN0bWWjk8&t=16s)

# EXPERIMENTOS 

Com base nos experimentos realizados no laboratório do ITV, pode-se concluir que:

* Para utilizar o Rover com mensagens NMEA no modo RTK, basta inicializar a base. Não é necessário medir o ponto com a controladora. 

* Ao terminar o levantamento RTK, o Rover perde as configurações NMEA da porta.

* Utilizando apenas o Rover, sem estar no modo RTK , a precisão das medidas fica por volta de 15 metros. Com a base RTK inicializada e configurada, a precisão média é de 1.2 metros. Novos experimentos serão realizados com o intuito de aumentar a precisão. 




