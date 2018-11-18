## Histórico de Versão
| Data | Autor | Descrição | Versão |
|--|--|--|--|
| 12/11/2018 | Miguel Alves | Criação do documento| 0.1 |
|12/11/2018| Igor Veludo | Adição de vídeo |0.2|
|12/11/2018| Igor Veludo | Adição de áudio |0.3|
|12/11/2018| Igor Veludo, William Almeida | Adição da tabela |0.4|

## Sumário
1. [Introdução](#1-introdução)
2. [Técnica](#2-técnica)

## 1. Introdução
## 2. Técnica

#### 2.1 Análise de Protocolo
Nesta técnica pede-se à uma pessoa realizar uma tarefa específica e, ao mesmo tempo, explicar em voz alta o processo que está realizando. A ação pode ser registrada de registro manual ou gravação de áudio/vídeo.

- Tabela de Técnicas

| ID | Descrição |
|--|--|
|AnaProChat01|[Análise de Protocolo - Igor veludo](https://drive.google.com/file/d/1ptYu50P-fJtfIuXuRDNThhIRSQ8Kp4Wc/view?usp=sharing)|
|AnaProChat02|[Análise de Protocolo - William Almeida](https://drive.google.com/file/d/1zhbPWJlccbGcoOo7wZaybingJGQAMXDh/view?usp=sharing)|


Abaixo estão os requisitos elicitados: 

| ID | Descrição |
|--|--|
|RF31|O sistema deve permitir ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) a criação e edição de [canais de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz)|
|RF32|O sistema deve permitir ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) a criação e edição de canais de texto|
|RF33|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seja capaz de adicionar e remover amigos ao [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|
|RF34|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) se conecte a um [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) disponível|
|RF35|O sistema deve permitir ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) enviar as mensagens ao [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto)|
|RF36|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) silencie um canal|
|RF37|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) possa desativar e ativar o microfone nas chamadas por voz|
|RF38|O sistema deve permitir a geração de convites para os canais|
|RF39|O sistema deve exibir o nome de [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) de quem manda a mensagem no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|
|RF40|O sistema deve permitir a categorização dos canais|
|RF41|O sistema deve permitir silenciar [canais de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) ou [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria)|
|RF42|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) inicie uma chamada por vídeo|
|RF43|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) compartilhe a tela|
|RF44|O sistema deve permitir o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) visualizar as [menções](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#menções) em um canal|
|RF45|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) possa [mencionar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar) outros [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|
|RF46|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) possa mandar arquivos no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|
|RF47|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) visualize a data e hora em que ele enviou a mensagem|
|RF48|O sistema deve permitir [reagir](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#reação) a mensagens com [emojis](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji)|
|RF49|O sistema deve permitir o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) visualizar a lista de mensagens fixadas|
|RF50|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) envie [emojis](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji) no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|
|RF51|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) fixe mensagens no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|
|RF52|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) visualize vídeos por meio de seus links já na aplicação|
|RF53|O sistema deve exibir a foto de quem manda a mensagem no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat)|
