Welcome to the Jmeter-Demo wiki!

# Elementos do JMeter

Antes de começar a trabalhar com o JMeter, é interessante saber dos elementos que compõem ele em detalhes:

* Plano de Teste (Test Plan)
* Grupo de usuários (Thread Group)
* Controlador Logico (Controllers)
* Ouvintes (Listeners)
* Temporizadores (Timers)
* Elementos de Configuração (Configuration Elements)
* Pré-processadores (Pre-Processor Elements)
*  Pós-processadores (Post-Processor Elements)
* (Execution order of Test Elements)

## Plano de Teste (Test Plan)

Um plano de teste é o corpo de nível superior do JMeter, nele, se explica a sequência de passos a serem executados em tempo de execução. Um plano de teste final é composto por um ou mais grupos de usuários, Testadores(Sampler), controladores lógicos, ouvintes, temporizadores, asserções, e elementos de configuração. Cada Testador pode ser precedido por um ou mais elementos pré-processadores, seguido pelo elemento pós-processador, e / ou elemento de asserção. Ele salva no formato .jmx Java Management Extensions.

![](http://i.imgur.com/MMNspd1.png)

## Grupo de Usuários (Thread Group)

Grupo de Usuários é o estado inicial do plano de teste. O próprio nome, Grupos de Usuários representam um grupo de Threads. Nesse grupo, cada thread simula um requisições de um usuário real para o servidor.

Um controle em um grupo de threads facilita a definição do número de threads em cada grupo. Também é possível controlar o Ramp Up Time e o número de iterações de teste. 

![](http://www.softwaretestingclass.com/wp-content/uploads/2014/02/jmeter-thread-group-1-.png)

##Controladores (Controllers)

Existem dois tipos de controladores: 1) Testadores (Samplers) 2) Controladores Lógicos:

### 1) Testador

Testadores permitem ao JMeter entregar tipos explícitos de solicitações ao servidor. Ele simula uma solicitação do usuário para uma página do servidor alvo. De modo que, para aproveitar funções POST, GET, DELETE em um serviço HTTP, o usuário pode adicionar Requisições HTTP (HTTP Request) por exemplo. Além de solicitação HTTP, há outros 

* HTTP Request
* FTP Request
* JDBC Request
* Java Request
* SOAP/XML Request
* RPC Requests

### 1) Controladores Lógicos



