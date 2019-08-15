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

A antena do rádio deve ser montada no local mais alto possível, com o aumento de duas vezes da altura da antena, o sinal melhora em 40%. É possível ajustar a altura da antena de rádio através da haste de apoio a até 2.5m.

![Montagem completa](https://user-images.githubusercontent.com/44469467/62783274-6db3c400-ba92-11e9-8105-af364ffa3018.png)

Para a alimentação da Base, deve-se utilizar uma bateria de 12v DC. Caso esteja utilizando um conversor DC/DC, conecte à sua saída de 12V. **IMPORTANTE:** Conferir a polaridade da ligação antes de ligar a bateria ao sistema. Para mais informação veja a [alimentação do sistema.](https://github.com/ITVRoC/GPS-Trimble-RTK/wiki/Componentes-GPS-Trimble-RTK#alimenta%C3%A7%C3%A3o) 

Em alguns casos, apenas a bateria externa não será suficiente para o funcionamento correto do GPS, logo, deve-se utilizar a bateria do GPS BASE junto com a alimentação da bateria. 




## Rover

Componentes necessário:

* GNSS RTK R4 - ROVER (Nº de Série - 94443-36)
* Bastão de duas seções
* Antena de rádio interna
* Tripé para o Rover, caso necessário
* Suporte para controladora

Primeiramente, conectar a antena de rádio ao GPS ROVER. Em seguida, encaixá-lo no bastão de duas seções. Caso preciso, utilizar o bipé do Rover para mantê-lo fixo em algum ponto. Após a montagem, conectar a bateria no GPS ROVER. **OBS: Nunca ligar o GPS ROVER sem antes conectar a antena.**

![image](https://user-images.githubusercontent.com/44469467/62787650-8c6a8880-ba9b-11e9-8af9-ddeee6576b12.png)

![image](https://user-images.githubusercontent.com/44469467/62787721-b15efb80-ba9b-11e9-9627-48130d437486.png)


# LEVANTAMENTO ATRAVÉS DA CONTROLADORA

Para realizar algum levantamento, é necessário utilizar um tipo de levantamento e um trabalho. O tipo de levantamento diz respeito as características principais do levantamento. O trabalho é o local onde os dados colhidos serão armazenados e onde é possível realizar algumas configurações sobre os dados colhidos.

O levantamento no estilo RTK já está configurado e disponível para uso na controladora. Caso necessário, é possível criar um estilo de levantamento diferente com método diferente do RTK. Para isto, basta seguir o seguinte [tutorial](https://github.com/ITVRoC/GPS-Trimble-RTK/blob/master/Documentation/R4%20%E2%80%93%20CRIA%C3%87%C3%83O%20DE%20UM%20ESTILO%20DE%20LEVANTAMENTO%20RTK%20NO%20TRIMBLE%20ACC.pdf). Recomenda-se que haja a criação de um novo trabalho para cada levantamento com o GPS. Isto irá manter os dados obtido melhor organizados e existem pequenas configurações importantes para cada trabalho para garantir o máximo de precisão.

Além das configurações, é necessário o número de satelites disponíveis o DOP. Para realizar um levantamento RTK é necessário no mínimo 5 satélites. Já o DOP (Dilution of Precision) é um número que proporciona uma indicação da precisão dos resultados advindos do posicionamento, que está relacionado a distribuição geométrica dos satélites em relação ao GPS e do desvio padrão da medição. 

* DOP = 1       - Ideal
* DOP ≥ 1 e ≤ 4 - Excelente
* DOP ≥ 4 e ≤ 6 - Bom
* DOP > 6 e ≤ 8 - Moderado
* DOP > 8 - Fraco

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
* Na aba _Altura do projeto_ coloque a altitude do projeto.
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

Antes de realizar um levantamento com a estação total é necessário que a Base RTK seja iniciada. Para isso, os seguintes pontos devem ser atendidos antes:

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

* Escolha o tipo de levantamento desejado. O levantamento _RTK_ já possui todas as configurações necessárias para realizar um levantamento RTK.
 
***

![image](https://user-images.githubusercontent.com/44469467/62961018-55191600-bdd2-11e9-9178-a1f69f536ae2.png)

***

* Escolha a opção _Inic base receptor_.

***

![image](https://user-images.githubusercontent.com/44469467/62961162-9a3d4800-bdd2-11e9-8362-dce422f16da7.png)

***

* Digite em _Nome ponto_ um nome para a base a ser inicializada e em seguida clique no ícone > ao seu lado.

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

![image](https://user-images.githubusercontent.com/44469467/63017429-b1c90f00-be6c-11e9-8be6-06c3fa49a735.png)

***

* Para realizar o levantamento de pontos estáticos, selecione a opção _Medir pontos_. Para realizar um levantamento com pontos contínuos, selecione a opção _Topo contínuo_.

* Será apresentada uma tela indicando a inicialização do trabalho RTK

***

![image](https://user-images.githubusercontent.com/44469467/63017635-3a47af80-be6d-11e9-8959-64197697fba4.png)

***

* No campo _Nome ponto_, digite o nome do ponto a ser medido. Em _Método_ escolha o método desejado. Em _Alt. Antena_ digite a altura do Rover, sendo possível escolher qual para qual referencial será utilizado para tal medida em _Medido para_ (Centro do ressalto amarelo, Base da montagem e etc.).

***

![image](https://user-images.githubusercontent.com/44469467/63017868-ca85f480-be6d-11e9-8b78-2fcdf5222148.png)

***

Nesta mesma tela há informações importantes referente à precisão do levantamento, sendo o termo _A:_ a informação da precisão Horizontal do ponto medido e _V:_ a precisão vertical.

***

![image](https://user-images.githubusercontent.com/44469467/63018284-d4f4be00-be6e-11e9-96c4-ce5cb824267c.png)

***

* Em _Opções_ é possível alterar algumas opções do levantamento contínuo e precisão do levantamento. 

* Clique em _Medir_ para medir o primeiro ponto.

***

![image](https://user-images.githubusercontent.com/44469467/63018509-6a904d80-be6f-11e9-94e1-2c07ea0b8710.png)

***

* É iniciada a contagem de ocupação para o ponto, de acordo com as configurações do estilo de levantamento RTK.

* Após a realização da medida, o software armazena o ponto (caso a opção de auto-armazenar esteja armazenada, caso contrário é necessário clicar no botão _Armazenar_ quando a contagem chegar ao tempo necessário) e incrementa o nome do próximo ponto automaticamente. 

### Possíveis erros 

Quando o levantamento for realizado em um local com pouco ou nenhum acesso ao sinal de GPS, a medida do ponto pode falhar. Com isso, alguma mensagem de erro aparece informando a falta de sinal ou a perda de informações da Base. 

Caso esteja no meio da medição de um ponto, a seguinte mensagem aparecerá: "Época faltante". Caso aconteça, basta abandonar a medição do ponto, e tentar realizar a medição novamente. Outro fator que pode ajudar é rotacionar o Rover para que sua antena fique em melhor posição. 

Se houver a perda da base, basta ir em direção a um local onde haja sinal e esperar a volta da Base. 

Em medições continuas, caso o Rover esteja se locomovendo muito rápido, aparecerá um mensagem de aviso, informando que não será possível realizar a medida enquanto o Rover estiver se locomovendo com tal velocidade. 

**OBS:** Com base em todos os testes realizados até o momento, nota-se que as mensagens NMEA não sofrem com tais problemas de medições. Ao colher os dados NMEA, para garantir a maior precisão, é necessário apenas que a base RTK esteja inicializada, não importando se a controladora está ou não medindo pontos no momento. 

* Terminando a ocupação, pressione o botão _Esc_, clique em _Medir_ e _Terminar levantamento GNSS_.

*** 

![image](https://user-images.githubusercontent.com/44469467/63019835-dd4ef800-be72-11e9-80bd-682bb2586efc.png)

***

Ao encerrar o levantamento, é possível que ocorra a desconfiguração das portas do Rover, e consequentemente, ele não irá ter as mensagens NMEA como saída. Logo, será necessário realizar a [configuração do Rover para entrada NMEA](https://github.com/ITVRoC/GPS-Trimble-RTK/wiki/GPS---ROS#configura%C3%87%C3%83o-do-gps-para-entrada-nmea).








 



