## Histórico de revisões:

|   Data   |  Autor(es)  |        Descrição       |          Versão          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|10/09/2018|   Igor Aragão    |  Criação do documento |  0.1  |
|28/09/2018|   Byron Kamal, Caio César, Caio Oliveira, Igor Aragão, Igor Guimarães, João Pedro, Matheus Rodrigues,	Miguel Alves e William Almeida    | Requisitos RF1 até RF73 | 0.2 |
|13/11/2018|   João Pedro Mota    |  Adição da categoria Integração com Jogos ( com RF75 e RF76) |  0.3  |
|13/11/2018|   William Almeida    |  Adição da requisitos RF77 e RF78 |  0.4  |
|18/11/2018|   Igor Veludo    |  Adição dos requisitos RNF9 e RNF10 |  0.5  |
|18/11/2018|   Igor Veludo    |  Refatoração do documento |  0.6  |
|19/11/2018| Miguel Alves | Adicionando introdução, objetivo, metodologia e conclusão| 1.0|

1. [Introdução](#1introdução)
2. [Objetivo](#2objetivo)
3. [Metodologia](#3metodologia)
4. [Moscow](#4moscow)
5. [Conclusão](#5conclusão)

## 1.Introdução
Este documento tem por finalidade apresentar uma priorização dos requisitos elicitados até o momento. Aplicando a técnica 'Moscow' para decidir quais são as prioridades.

## 2.Objetivo
Com essa técnica, pretende-se estabelecer um elo de prioridades e necessidade sobre os requisitos do Discord, aquelas que tem maior valor pro usuário e também as que são básicas (realmente necessárias) relacionadas aos desenvolvedores.

## 3.Metodologia
O grupo se reuniu e tomou toda a baseline de requisitos levantada até o momento. Então com base nos requisitos levantados aplicamos a ténica 'Moscow' e criamos uma relação de prioridade sobre os requisitos. Levamos em conta a visão do usuário mas também a visão do desenvolvedor e assim conseguimos, por consenso, estabelecer a prioridade definida a seguir.

## 4.Moscow
### Legenda
* **_Must_** = Maior prioridade, requisitos de essenciais para o projeto.
* **_Should_** = Prioridade secundária, requisitos importantes para o projeto.
* **_Could_** = Terceiro nível de prioridade, requisitos interessantes para o projeto.
* **_Want_** = Menor prioridade, requisitos desejáveis para o projeto.

### Requisitos Funcionais:
#### Configurações do aplicativo
| ID | Descrição | Prioridade |
|--|--|--|
| RF1 | O sistema deve permitir a integração com plataformas de jogos | MUST |
| RF2 | O sistema deve permitir que o usuário possa desativar e ativar o microfone nas chamadas por voz |MUST|
|RF3|O sistema deve permitir ao usuário escolher se permite receber ou enviar mensagens de [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não adicionados|MUST|
|RF4|O sistema permite ao usuário escolher o dispositivo de entrada|SHOULD|
|RF5|O sistema permite ao usuário escolher o dispositivo de saída|SHOULD|
|RF6|O sistema deve fazer o processamento de voz, inibindo eco e ruído.|SHOULD|
|RF7|O sistema deve permitir que o usuário escolha o [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) da aplicação|SHOULD|
|RF8|O sistema deve permitir que o usuário selecione a forma como quer utilizar o microfone (sempre ligado ou pressionando para falar)|COULD|
|RF9|O sistema permite ao usuário escolher o dispositivo de entrada de vídeo|COULD|
|RF10|O sistema deve permitir que o usuário configure suas [notificações](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#notificação)|COULD|
|RF11|O sistema deve permitir a visualização da [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade) de amigos nos jogos|COULD|
|RF12|O sistema deve permitir que o usuário edite ou exclua mensagens|COULD|
|RF13|O sistema deve permitir que o usuário alterne para o modo daltônico|COULD|
|RF14|O sistema deve permitir que o usuário crie atalhos de teclado|WANT|
|RF15|O sistema deve permitir que o usuário escolha o tamanho das fontes de texto|WANT|
|RF16|O sistema deve permitir que o usuário customize da cor do aplicativo (claro ou escuro)|WANT|
|RF17|O sistema deve permitir escolha o zoom da interface|WANT|
|RF18|O sistema deve permitir que o usuário escolha que o Discord seja iniciado junto com o sistema operacional|WANT|
|RF19|O sistema deve permitir ao usuário entrar em contato com a assistência do Discord|COULD|
|RF20|O sistema deve permitir que o usuário tenha acesso às dúvidas recorrentes do aplicativo|COULD|

#### Conta do Usuário
| ID | Descrição | Prioridade |
|--|--|--|
|RF21|O sistema deve ser capaz de realizar o [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) de usuário|MUST|
|RF22|O sistema deve permitir o login do usuário [cadastrado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar)|MUST|
|RF23|O sistema deve permitir ao usuário alterar seus dados|MUST|
|RF24|O sistema deve permitir ao usuário desativar sua conta|MUST|
|RF25|O sistema deve permitir ao usuário recuperar sua conta|MUST|
|RF26|O sistema deve permitir ao usuário excluir sua conta|MUST|
|RF27|O sistema deve permitir que o usuário visualize o perfil de outros [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|MUST|
|RF28|O sistema deve permitir que o usuário seja capaz de adicionar e remover amigos|MUST|
|RF29|O sistema deve permitir que o usuário veja sua [lista de amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-amigos)|MUST|
|RF30|O sistema deve permitir ao usuário [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) indesejados|MUST|
|RF31|O sistema deve permitir que o usuário vincule contas de outras plataformas à sua conta no Discord|SHOULD|
|RF32|O sistema deve permitir que o usuário crie notas de outros [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|COULD|

#### Chat
| ID | Descrição | Prioridade |
|--|--|--|
|RF53|O sistema deve permitir ao usuário a criação de [canais de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz)|MUST|
|RF54|O sistema deve permitir ao usuário a criação de [canais de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto)|MUST|
|RF34|O sistema deve permitir que o usuário seja capaz de adicionar e remover amigos ao [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|MUST|
|RF55|O sistema deve permitir que o usuário se conecte a um [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) disponível|MUST|
|RF56|O sistema deve permitir ao usuário enviar as mensagens ao [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto)|MUST|
|RF35|O sistema deve permitir que o usuário silencie um canal|MUST|
|RF2|O sistema deve permitir que o usuário possa desativar e ativar o microfone nas chamadas por voz|MUST|
|RF51|O sistema deve permitir a geração de convites para os canais do servidor|MUST|
|RF36|O sistema deve exibir o nome de usuário de quem manda a mensagem no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|MUST|
|RF64|O sistema deve permitir a categorização dos canais|SHOULD|
|RF66|O sistema deve permitir silenciar canais em uma [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria)|SHOULD|
|RF37|O sistema deve permitir que o usuário inicie uma chamada por vídeo|SHOULD|
|RF38|O sistema deve permitir que o usuário compartilhe a tela|SHOULD|
|RF39|O sistema deve permitir o usuário visualizar as [menções](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#menções) em um canal|SHOULD|
|RF40|O sistema deve permitir que o usuário possa [mencionar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar) outros [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|SHOULD|
|RF41|O sistema deve permitir que o usuário possa mandar arquivos no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|SHOULD|
|RF42|O sistema deve permitir que o usuário visualize a data e hora em que ele enviou a mensagem|SHOULD|
|RF43|O sistema deve permitir [reagir](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#reação) a mensagens com [emojis](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji)|COULD|
|RF44|O sistema deve permitir o usuário visualizar a lista de mensagens fixadas|COULD|
|RF45|O sistema deve permitir que o usuário envie [emojis](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji) no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|COULD|
|RF46|O sistema deve permitir que o usuário fixe mensagens no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|COULD|
|RF47|O sistema deve permitir que o usuário visualize vídeos por meio de seus links já na aplicação|COULD|
|RF48|O sistema deve exibir a foto de quem manda a mensagem no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|COULD|

#### Servidor
| ID | Descrição | Prioridade |
|--|--|--|
|RF49|O sistema deve permitir ao usuário a criação de [servidores](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|MUST|
|RF50|O sistema deve permitir adicionar e excluir usuários do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|MUST|
|RF52|O sistema deve permitir banir um usuário do[servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|MUST|
|RF53|O sistema deve permitir ao usuário a criação de canais de voz|MUST|
|RF54|O sistema deve permitir ao usuário a criação de [canais de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto)|MUST|
|RF55|O sistema deve permitir que o usuário se conecte a um [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) disponível|MUST|
|RF56|O sistema deve permitir ao usuário enviar as mensagens ao [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto)|MUST|
|RF57|O sistema deve permitir a diferenciação dos [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) por meio de [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) e [permissões](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão)|MUST|
|RF58|O sistema deve permitir entrar em um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|MUST|
|RF59|O sistema deve permitir deixar um servidor [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|MUST|
|RF60|O sistema deve permitir adicionar bots ao [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|SHOULD|
|RF61|O sistema deve permitir excluir bots do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|SHOULD|
|RF62|O sistema deve permitir silenciar um usuário para o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|SHOULD|
|RF63|O sistema deve permitir desativar o áudio do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) para um usuário|SHOULD|
|RF64|O sistema deve permitir a categorização dos canais|SHOULD|
|RF65|O sistema deve permitir a escolha da região do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) utilizado|SHOULD|
|RF66|O sistema deve permitir silenciar canais em uma[categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria)|SHOULD|
|RF67|O sistema deve permitir silenciar [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|SHOULD|
|RF68|O sistema deve guardar um log com o histórico de alterações do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|SHOULD|
|RF69|O sistema deve permitir que o usuário tranque ou restrinja os [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) do canal ou [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria)|COULD|
|RF88|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) recue os campos de canais e participantes de um servidor.|WOULD|

#### Integração com Jogos
| ID | Descrição | Prioridade |
|--|--|--|
|RF70|O sistema deve permitir ao usuário iniciar um jogo instalado na máquina a partir do Discord|COULD|
|RF71|O sistema deve possuir a opção de ativar a sobreposição em jogos para facilitar a comunicação|COULD|

## Requisitos Não-Funcionais:
| ID | Descrição | Prioridade |
|--|--|--|
| RNF1 | O sistema deve permitir o uso parcial do software, pela versão web, ao usuário não [cadastrado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) | MUST |
| RNF2 | O sistema deve proporcionar mais segurança nas conexões | MUST |
| RNF3 | O sistema deve permitir fácil interação entre o aplicativo e os jogos instalados | MUST |
| RNF4 | O sistema deve proporcionar uma interface intuitiva | MUST |
| RNF5 | O sistema deve proporcionar baixa latência nas conversas de voz e vídeo | SHOULD |
| RNF6 | O sistema deve ser multiplataforma (Android, iOS, Windows, macOS e Linux) | SHOULD |
| RNF7 | O sistema deve proporcionar qualidade no [compartilhamento de tela](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#compartilhar-tela) | COULD |
| RNF8 | O sistema deve transmitir as alterações do sistema de forma informal | COULD |
| RFN9 | O sistema deve preservar os dados do usuário | MUST |
| RFN10 | O sistema deve proteger os dados de compra do usuário | MUST |


-------
**Para ouvir o áudio completo da reunião de priorização de requisitos clique [aqui](https://drive.google.com/file/d/1yIo2sG3DNAyxz95kUA29iJZ65sQZpV7w/view?usp=sharing).**

## 5.Conclusão
Com a técnica de priorização do Moscow aplicada, pudemos classificar os requisitos conforme as definições aqui relatadas. Assim, podemos ver quais funcionalidades possuem preferências e devem ter o foco primário sobre as demais. Essas funcionalidades são relevantes dentro do Discord e agora podemos ter uma noção de como se relacionam dentro do domínio do Discord.
