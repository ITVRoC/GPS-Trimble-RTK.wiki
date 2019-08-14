# MONTAGEM

Antes de montar a estação completamente pela primeira vez, recomenda-se a familiarização completa com os [Componentes do GPS Trimble R4](https://github.com/ITVRoC/GPS-Trimble-RTK/wiki/Componentes-GPS-Trimble-RTK.)
## Base
São necessários os componentes a seguir pra realizar a montagem da base da estação:

* GNSS RTK R4 - BASE(Nº de Série - 94443-33)
* Base nivelante
* Barra extensora (0.250m)
* Base TDL450H
* Tripé CRAIN
* Antena externa
* Tripé da antena externa
* Bateria

Primeiramente, montar o tripé CRAIN GPS base e acoplar a base nivelante. Em seguida utilizar a barra extensora de 0,25 acoplando-a à base. Após tal montagem, prenda o GPS BASE na ponta da extensora. **OBS: Nunca ligar o GPS BASE sem antes conectar a antena.** Encaixar a base TDL450H em uma das pernas do Tripé. Após a montagem completa, utilize a base niveladora para ajustar o GPS Base, mantendo-o sempre nivelado. Em seguida, montar o tripé da antena do rádio e a haste de apoio da antena próximo ao GPS Base. Montar o conjunto de antenas do rádio externo e encaixa-lo na haste do tripé de rádio.

![Antenas da base](https://user-images.githubusercontent.com/44469467/62782569-eb76d000-ba90-11e9-90fa-03170e8e12c0.png)

![Antena rádio base](https://user-images.githubusercontent.com/44469467/62782767-45779580-ba91-11e9-95b2-e4a034fb2c80.png)

Após a montagem, conecte a saída da antena ao rádio TDL450H (Entrada de rosca, parte superior do TDL450H). Com o cabo de 3 terminais (Lemo de 7 pinos, Lemo de 5 pinos e Adaptador Xt para baterias) Conecte a base TDL450 a porta 1 do GPS BASE. 

![Conexões TDL450H](https://user-images.githubusercontent.com/44469467/62783149-2decdc80-ba92-11e9-822a-6ba1e3f3e462.png)

![Conexão GPS Base](https://user-images.githubusercontent.com/44469467/62783207-4ceb6e80-ba92-11e9-8992-ffded1260664.png)

A antena do rádio deve ser montada no local mais alto possível, com o aumento de duas vezes da altura da antena, o sinal melhora em 40%. É possível ajustar a altura da antena de rádio atravéz da haste de apoio a até 2.5m.

![Montagem completa](https://user-images.githubusercontent.com/44469467/62783274-6db3c400-ba92-11e9-8105-af364ffa3018.png)

Para a alimentação da Base, deve-se utilizar uma bateria de 12v DC. Caso esteja utilizando um conversor DC/DC, conecte à sua saída de 12V. **IMPORTANTE:** Conferir a polaridade da ligação antes de ligar a bateria ao sistema. Para mais informação veja a [alimentação do sistema.](https://github.com/ITVRoC/GPS-Trimble-RTK/wiki/Componentes-GPS-Trimble-RTK#alimenta%C3%A7%C3%A3o) 

Em alguns casos, apenas a bateria externa não será suficiente para o funcionamento correto do GPS, logo, deve-se utilizar a bateria do GPS BASE junto com a alimentação da bateria. 




## Rover

Componentes necessário:

* GNSS RTK R4 - ROVER (Nº de Série - 94443-36)
* Bastão de duas secções
* Antena de rádio interna
* Tripé para o rover, caso necessário
* Suporte para controladora

Primeiramente, conectar a antena de rádio ao GPS ROVER. Em seguida, encaixá-lo no bastão de duas secções. Caso preciso, utilizar o bipé do rover para mante-lo fixo em algum ponto. Após a montagem, conectar a bateria no GPS ROVER. **OBS: Nunca ligar o GPS ROVER sem antes conectar a antena.**

![image](https://user-images.githubusercontent.com/44469467/62787650-8c6a8880-ba9b-11e9-8af9-ddeee6576b12.png)

![image](https://user-images.githubusercontent.com/44469467/62787721-b15efb80-ba9b-11e9-9627-48130d437486.png)


# CARACTERISTICAS GPS R4

## Painel Frontal

O GPS Trimble R4 possui um painel frontal com 3 LEDs que servem para a indicação de bateria, conexão de rádio e rastreamento de satélites. 

![image](https://user-images.githubusercontent.com/44469467/62215451-5d5a6580-b37d-11e9-9218-ca6c7e721844.png)

Além disso, ele possui apenas um botão. Pressione o botão para ligar, desligar ou realizar outras funções, como descrito abaixo:

![image](https://user-images.githubusercontent.com/44469467/62215253-f6d54780-b37c-11e9-8536-c3a0930d8b38.png)

** OBS: ** Ao mantAer pressionado o botão para desligar o GPS, o LED de satélites irá piscar indicando que se já se passou 2 segundos.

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
* Dimensões: 19.0 cm de diâmetro e 11.2 cm de altura (considerando conectores). Porém recomenda-se a utilização de alguma hasate para aumentar a altura total.
* Alimentação: 11 - 28 V DC na porta 1.
* Tempo de operação utilizando apenas bateria interna: O tempo de operação pode variar de 3.7 horas (3 horas e 40 minutos) a 5.8 horas (5 horas e 50 minutos). O tempo de duração vai depender diretamente do modo de operação do GPS, sendo o modo RTK o que mais consume e o modo apenas receptor o que menos consume.
* Temperatura de operação: -40ºC a 65ºC
* Resistência: Resistência a água e poeira IP67 com proteção a submerção temporária de até 1 metro na água.
* Output:  NMEA-0183: AVR; GGA; GSA; GST; GSV; PTNL,GGK; PTNL,GGK_SYNC; HDT; PTNL,PJK; PTNL,PJT; RMC, ROT; PTNL,VGK; VHD; VTG; ZDA; GSOF (Trimble Binary Streamed Output); RT17;   
* Comunicação: Duas portas seriais RS-232 com baudrate de até 115200. Normalmente utiliza-se 38400.
* Inicialização pode ser realizada em movimento ou não, tendo tempo de até 20s. 

# LEVANTAMENTO

## Métodos de Levantamento 

Após a estação estiver completamente montada, é possível realizar o levantamento da posição através da controladora. Para isso, ligue os dois GPS, pressionando os botões Além do método RTK, estão disponíveis os seguintes tipos de levantamento:

* RTK e Preenchiemento - Este tipo de levantamento permite continuar um levantamento cinemático quando um contato de rádio é perdido. Os dados de preenchimento devem ser pós-processados.

* RTK e Registro de dados - Este tipo de levantamento registra dados GNSS não processados durante um levantamento RTK.

*  FastStatic - Um levantamento FastStatic é um levantamento pós processado que usa ocupações de até 20 minutos para coletar dados GNSS brutos. Os dados são pós processados para obtenção de precisões abaixo do centímetro. Tipicamente, os tempos de ocupação variam com base no número de satélites. Requer-se no mínimo quatro satélites.

## MÉTODOS DE POSICIONAMENTO - GPS 

O GPS possui 3 métodos para calcular a posição do receptor, sendo eles:

### Absoluto
Utiliza o receptor isoldado, realizando medições de pseudodistância sem nenhum tipo de correção.

### Relativo
O  método de posicionamento relativo é aquele em que as observações são realizadas por, pelo menos, dois receptores GPS, sendo um instalado em um local cujas coordenadas são conhecidas (estação de referência) e outro nos pontos a determinar (estação móvel), formando assim um vetor ou linha de base. Para o cálculo do vetor formado são usadas as equações da pseudodistância através do código e da fase portadora.

### Diferencial 

O posicionamento diferencial (DGPS) consiste no posicionamento de uma estação móvel, por meio de correções diferenciais de pseudodistâncias, geradas por uma estação de referência através do protocolo de comunicação RTCM (Radio Technical Commission for Maritime Services). Provém alta precisão, podendo fornecer erros na escala de centímetros. 

Dentro do método diferencial existe ainda o sistema **RTK**. O sistema RTK (Posicionamento Cinemático em Tempo Real) é composto por uma base de coordenadas conhecidas, que através de um link de rádio envia informações (correções) para o receptor móvel (rover), que faz o processamento dos dados em
tempo real. 


# CONTROLADORA

Para realizar algum levantamento, é necessário utilizar um tipo de levantamento e um trabalho. O tipo de levantamento diz respeito as carácteristicas principais do levantamento. O trabalho é o local onde os dados colhidos serão armazenados e onde é possível realizar algumas configurações sobre os dados colhidos.

O levantamento no estilo RTK já está configurado e disponível para uso na controladora. Caso necessário, é possível criar um estilo de levantamento diferente com método diferente do RTK. Para isto, basta seguir o seguinte [tutorial](https://github.com/ITVRoC/GPS-Trimble-RTK/blob/master/Documentation/R4%20%E2%80%93%20CRIA%C3%87%C3%83O%20DE%20UM%20ESTILO%20DE%20LEVANTAMENTO%20RTK%20NO%20TRIMBLE%20ACC.pdf). Recomenda-se que haja a criação de um novo trabalho para cada levantamento com o GPS. Isto irá manter os dados obtido melhor organizados e existem pequenas configurações importantes para cada trabalho para garantir o máximo de precisão.

## Criação de um trabalho

Para criar um trabalho:

* Entre no aplicativo Trimble Access e clique no ícone _Levantamento Geral_.

***

![image](https://user-images.githubusercontent.com/44469467/62882867-37cc4500-bd09-11e9-933c-a622fb71af97.png)

***

* Clique em _Trabalhos_ e em seguida _Novo trabalho_.

***

![image](https://user-images.githubusercontent.com/44469467/62942612-09a14080-bdaf-11e9-987c-d645a0be3957.png)

***

* Entre com um nome do trabalho e, em seguida, na aba _Propriedades_, clique no espaço para a escolha do sistema de coordenadas.  

***

![image](https://user-images.githubusercontent.com/44469467/62943546-1a52b600-bdb1-11e9-8310-bc1e603620e8.png)

***

* Selecione a opção _Selecionar na biblioteca_

***

![image](https://user-images.githubusercontent.com/44469467/62943740-8d5c2c80-bdb1-11e9-8bdf-b464328f460a.png)

***

* Na aba _Sistema_ selecione a opção _UTM_.
* Na aba _Zona_ selecione a opção _23 South_.
* Na aba _Datum_ selecione o datum a ser utilizado. Recomenda-se o uso do WGS 1984 ou Sirgas2000. 

Por padrão, o IBGE adota o Sirgas2000 como sistema geodésico de referência no Brasil. Devido a isso, documentos oficiais que forem gerados utilizando o GPS devem ser realizados com esse datum pois o uso de outros sistemas podem provocar inconsistências e imprecisões na combinação de diferentes bases de dados georreferenciadas. É importante ressaltar que caso utilize outro datum para algum documento oficial, não será possível fazer qualquer tipo de questionamento legal, nem fornecer/receber dados das concessionárias de serviços públicos para recebimento ou prestação de serviços.

Outro ponto importante é a relação entre o Sirgas2000 e o WGS84. Atualmente ambos são iguais, sendo assim, os levantamentos realizados em ambos vão apresentar resultados iguais.  Portanto, basta o usuário referir seus resultados ao SIRGAS2000 que, automaticamente, estará gerando resultados em WGS 84 (e vice-versa).

* Na aba _Coordenadas_ selecione a opção _Grade_.
* Na aba _Altura do projeto_ coloque a haltitude do projeto.
* Clique em _Armazenar_

![image](https://user-images.githubusercontent.com/44469467/62949963-92bf7400-bdbd-11e9-9484-9122f29adbea.png)

***

* Selecione a aba _Metros_ e deixe as configurações como mostradas na imagem abaixo:

***

![image](https://user-images.githubusercontent.com/44469467/62950348-3ad53d00-bdbe-11e9-9807-47f5a1dc6537.png)

***

* Clique no ícone _1/2_ e deixe as configurações como mostradas na imagem abaixo:

***

![image](https://user-images.githubusercontent.com/44469467/62950451-6fe18f80-bdbe-11e9-8221-b9e1652f005f.png)

***

* Clique em _Aceitar_ para salvar o trabalho.

***

# INICIANDO UM LEVANTAMENTO

## Inicializando a Base RTK

Antes de realizar um levantamento com a estação total é necessário que a Base RTK seja inciada. Para isso, os seguintes pontos devem ser atendidos antes:

**1.** A estação completa esteja montada e ligada (Base e Rover).

**2.** O estilo de levantamento já esteja devidamente configurado.

**3.** O trabalho a ser utilizado esteja criado/configurado.

Após todos os requisitos acima serem atendidos basta seguir os passo abaixo:

* No menu principal, selecione a opção _Levantamento Geral_.
* Selecione a opção _Trabalhos_ e em seguida _Abrir trabalho_.
* Selecione o trabalho desejado para o levantamento.
* Volte ao menu do _Levantamento Geral_.
* Selecione a opção _Medir_.

***

![image](https://user-images.githubusercontent.com/44469467/62960681-95c45f80-bdd1-11e9-988c-58a073da6491.png)

***

* Escolha o tipo de lavantamento desejado. O levantamento _RTK_ já possui todas as configurações necessárias para realizar um levantamento RTK.
 
***

![image](https://user-images.githubusercontent.com/44469467/62961018-55191600-bdd2-11e9-9178-a1f69f536ae2.png)

***

* Escolha a opção _Inic base receptor_.

***

![image](https://user-images.githubusercontent.com/44469467/62961162-9a3d4800-bdd2-11e9-8362-dce422f16da7.png)

***

* Digite em _Nome ponto_ um nome para a base a ser incializada e em seguida clique no ícone > ao seu lado.

***

![image](https://user-images.githubusercontent.com/44469467/62961447-28b1c980-bdd3-11e9-9823-5c6e296a8086.png)

***

* Escolha a opção _Teclar_.

***

![image](https://user-images.githubusercontent.com/44469467/62961518-4848f200-bdd3-11e9-85cc-54607a8e1c9b.png)

***

* Entre com as coordenadas do local da base. **OBS:** Em _Opções_ é possível alterar o modo de visualização das coordenadas da base.

Se você souber as coordenadas do ponto onde está estacionado o receptor base, digite as nos campos _Norte, Leste_ e _Elevação_. As coordenadas utilizadas acima podem ser ser obtidas ao clicar no botão _Aqui_, porém esta opção utiliza de um método de posicionamento absoluto para encontrar as coordenadas da base, sendo assim o menos preciso. Outra alternativa é a utilização de pontos de referencia geodésicos. Neste método é necessário que a base esteja sobre um ponto geodésico conhecido. Estes pontos podem ser encontrados através do [banco de dados do IBGE](http://www.bdg.ibge.gov.br/appbdg/). Como exemplo, a UFOP possui um ponto geodésico com coordenadas conhecidas e verificadas pelo IBGE: o ponto [8121309](http://www.bdg.ibge.gov.br/bdg/pdf/relatorio.asp?L1=8121309).

***

![image](https://user-images.githubusercontent.com/44469467/62963685-df17ad80-bdd7-11e9-9fd4-ed6b208c2ef2.png)

***

**OBS:** Vale ressaltar que a acurácia do levantamento está diretamente relacionada à precisão das coordenadas inseridas para a base.

***

* Clique em _Armazen_ para salvar as coordenadas da Base.

* Em _Alt. antena (Não corrigido):_ digite a distância medida do centro do ressalto amarelo até o chão.
 
***

![image](https://user-images.githubusercontent.com/44469467/63017046-9ad5ed00-be6b-11e9-97c5-7c9cfaec20cf.png)

![image](https://user-images.githubusercontent.com/44469467/63017075-b214da80-be6b-11e9-9658-8e1ee9535a84.png)

***

* Em _Medido para:_ escolha a opção _Centro do ressalto amarelo_.

* Clique em _Início_

***

![image](https://user-images.githubusercontent.com/44469467/63017158-f99b6680-be6b-11e9-974a-21322fdd2894.png)


![image](https://user-images.githubusercontent.com/44469467/63017189-0ddf6380-be6c-11e9-8d85-5535c312ab0c.png)


***

## Realizando o levantamento


* Após ter inicializado a Base, clique em _Medir_

***





 



