![Diagrama de Blocos MyQuarium](https://user-images.githubusercontent.com/33406094/32694861-cbbb7a5c-c732-11e7-9a29-d51acaed9c34.jpg)  
_Figura 1 - Diagrama funcional do sistema_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A arquitetura principal do sistema é constituída de três microcontroladores da plataforma Arduino: uma delas (Arduino Mega) será o módulo de controle principal, ao qual se deu o nome de Módulo de Comunicação, que contará com o módulo Ethernet. Este recebe as informações do usuário para a configuração do sistema, e envia medições de temperatura e de funcionamento do filtro. Este comunica-se com o Web Server de gerenciamento do sistema, que armazena as informações e gera a página web de interface de gerência. Os outros dois microcontroladores têm a função de controlar os módulos de controle AC e o sistema de controle por PWM. Ao conjunto de microcontrolador e módulo de controle, se deu o nome de Módulo de Controle.

## **3.1. Módulo de Comunicação**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O módulo de comunicação recebe as informações via Ethernet do servidor de gerenciamento do sistema, processa as informações e codifica os sinais de controle por intermédio das saídas digitais para os módulos de controle do filtro e do aquecimento / resfriamento.

## **3.2. Módulos de Controle**
### _**3.2.1. Ventiladores e resistência de aquecimento**_
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Os ventiladores e a resistência de aquecimento serão controlados por níveis de potência, com possibilidades de até 16 níveis, e cujos níveis são calculados pelo módulo de comunicação e enviados através de um barramento 5 bits, onde o primeiro bit indica se deve ser operado o resfriamento (nível 0) ou o aquecimento (nível 1), e os restantes 4 bits significam o nível de potência a ser utilizado no equipamento (passos de 6,25%). O controle da temperatura será realizado por um algoritmo PID (Proporcional-Integral-Derivativo) que fornecerá um valor de saída para o controle dos equipamentos. Este algoritmo integra uma biblioteca de distribuição pela licença MIT, para a plataforma Arduino, desenvolvida por Brett Beauregard, e distribuída pela Arduino Project.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Os módulos de controle AC funcionam pelo princípio de disparo de TRIAC (Triode for Alternating Current), semelhante ao funcionamento de um dimmer. Neste caso, o módulo de controle AC sensibiliza o cruzamento da senóide de potência da rede elétrica em 0V, e a partir daí o microcontrolador calcula o tempo de disparo de acordo com a potência de saída desejada.

![Forma de Onda do Dimmer](https://user-images.githubusercontent.com/33406094/32694876-f49590d4-c732-11e7-9b7e-cbe09ec2da74.jpg)  
_Figura 2 - Formas de onda na saída do módulo de controle AC (fonte: http://www.newtoncbraga.com.br)_
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A conversão do nível de potência em um sinal de potência, no caso dos módulos de controle AC, demanda uma capacidade de processamento maior do microcontrolador, pois dependem da sensibilização do ponto de tensão 0V da onda senoidal de potência que provém da rede elétrica, sendo esta a razão pela qual os módulos de controle AC foram acoplados a microcontroladores segregados, e não ao microcontrolador principal. Um código mais extenso não permitiria ao microcontrolador realizar a sensibilização e disparar o TRIAC do módulo de controle AC a tempo de conseguir realizar o controle. Sendo assim, praticamente todo o núcleo de processamento se encontra no módulo de comunicação, deixando os microcontroladores dos módulos de controle livres para lidarem com controle do sinal AC.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para o controle das ventoinhas, é utilizado um sinal PWM de frequência 500Hz e tensão de pico 12V. A plataforma Arduino emite o sinal em frequência 500Hz (padrão da plataforma), através de um algoritmo estabelecido em sua biblioteca principal, com tensão de pico de 5V, e este sinal, por sua vez, controla um transístor de potência modelo TIP122, alimentado por uma fonte chaveada.

![Ligação do Termistor ao Microcontrolador](https://user-images.githubusercontent.com/33406094/32694875-f472e430-c732-11e7-8f89-a52122528a30.png)  
_Figura 3 - Esquema de ligação do módulo de controle PWM (fonte: http://www.rcrowley.com/)_

![Sinal PWM](https://user-images.githubusercontent.com/33406094/32694867-cc68e84a-c732-11e7-99ea-dd1622c969cb.jpg)  
_Figura 4 - Um sinal PWM e seus parâmetros (fonte: http://www.newtoncbraga.com.br/)_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O módulo de controle PWM foi acoplado ao módulo de controle de resfriamento / ventilação pois este não demanda grande capacidade de processamento, e porque ambos os equipamentos (aquecedor e conjunto de ventiladores) controlam a temperatura e terão um controle codificado no mesmo barramento.

### _**3.2.2. Filtro**_
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O funcionamento do filtro terá 3 ciclos possíveis: desligado, vazão nominal e ciclo de filtragem intermitente, cada um correspondente aos valores estabelecidos no item 2.1. Dimensionamento dos Equipamentos.  
O filtro é composto por um motor síncrono monofásico de 5W e um registro de fluxo. O motor é acionado diretamente por um TRIAC através de um optoacoplador próprio, e o registro de fluxo é controlado por um servo.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O fato do motor do filtro ser um motor síncrono não possibilita o seu controle através de dimmer, como no controle do aquecedor, pelo que se fez necessária a adaptação do servo ao registro de fluxo. O servo é controlado por um sinal PWM, através de um algoritmo específico na biblioteca da plataforma Arduino.

![Filtro com Servo adaptado](https://user-images.githubusercontent.com/33406094/32694877-f4b5cd04-c732-11e7-9985-630322ab36f6.png)  
_Figura 5 - Filtro com adaptação de servo no registro de fluxo_

## **3.3. Aplicação**
### _**3.3.1. Arquitetura básica**_
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para realizar a componentização da aplicação está foi dividida em quatro blocos sendo:
* Apresentação- Realiza a interface com o usuário;
* Servidor- Processa as requisições por sessões;
* Web Service- Publica serviços para serem consumidos por uma aplicação externa;
* Arduino- Realiza o controle do aquário, funcionando como um servidor;

![Interface 01](https://user-images.githubusercontent.com/33406094/32694863-cbdb8c02-c732-11e7-9431-bbc4847e9f4d.png)  
_Figura 6 - Esquema de interface entre usuário e módulo de comunicação_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Tecnologias utilizadas:
* Java 8 – Linguagem utilizada no servidor;
* HTML- Linguagem básica da estrutura WEB;
* CSS- Mecanismo para gerenciar estilos;
* Maven- Gerenciador de dependências;
* MySQL- Banco de dados relacional;
* Eclipse- IDE para desenvolvimento;
* Frameworks utilizados:
* Spring (boot,data,mvc)- Coleção de implementações do JSE;
* Bootstrap- Biblioteca de CSS e JavaScript;
* Thymeleaf- Template Java Web;

### _**3.3.2. Especificação e funcionamento**_
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Esta aplicação foi desenvolvida como um teste de conceito, assim não está em sua versão final e nem disponível para vendas. Ao acessar a aplicação o usuário terá as opções de realizar o login e de criar um novo usuário. 

![Pagina de Login](https://user-images.githubusercontent.com/33406094/32694864-cbfb0690-c732-11e7-8e95-06c180cc46c7.png)  
_Figura 7 - Página de login na interface com o usuário._

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ao realizar o login o usuário irá visualizar todos os aquários cadastrados em seu usuário, poderá cadastrar novos aquários e realizar operações de CRUD (create, update, delete) com seu usuário.

![Interface Logada](https://user-images.githubusercontent.com/33406094/32694865-cc1e3034-c732-11e7-96dd-a654fdca13bb.png)  
_Figura 8 - Página de interface do usuário logado_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Na lista de aquários é possível visualizar os detalhes onde o usuário visualizará o resumo daquela instancia de aquário, os dados recebidos da camada do Arduino além das operações de CRUD com a instância do aquário e com os dados recebidos.

![Interface Aquários](https://user-images.githubusercontent.com/33406094/32694866-cc465938-c732-11e7-9e60-6644987aee70.png)  
_Figura 9 - Página de interface dos aquários registrados._

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O servidor funciona em escopo de sessão, assim vários usuários podem acessar a aplicação simultaneamente e a atualização dos dados ocorre em uma tarefa secundaria em um tempo configurável, acessando o Web Service publicado pelo Arduino.

### _**3.3.3. Repositório**_
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O código do projeto, as issues, futuras melhorias e erros encontrados estam disponíveis em: https://github.com/kevinmmartins/MyQuarium