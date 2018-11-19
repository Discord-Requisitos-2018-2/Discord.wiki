## Histórico de Versão
| Data | Autor | Descrição | Versão |
|--|--|--|--|
| 04/10/2018 | Miguel Alves | Criação do documento | 0.1 |
| 04/10/2018 | William Almeida | Corrigindo estrutura do documento | 0.2 |
| 13/11/2018 | Caio Oliveira | Adicionando requisitos | 0.3 |
| 13/11/2018 | Caio Oliveira | Adicionando storytelling | 0.4 |
| 13/11/2018 | Matheus Rodrigues | Adicionando observação e introspecção | 0.5 |
| 13/11/2018 | Matheus Rodrigues | Adicionando requisitos | 0.6 |
| 13/11/2018 | William Almeida | Adicionando requisitos | 0.7 |
| 18/11/2018 | Matheus Rodrigues | Adicionando protótipo | 0.8 |
| 18/11/2018 | Matheus Rodrigues | Atualizando documento | 0.9 |


## Sumário
1. [Introdução](#introdução)
2. [Storytelling](#storytelling)
3. [Obervação participativa](#observação-participativa)
4. [Análise de protocolo](#análise-de-protocolo)
5. [Protótipo](#protótipo)

# Introdução

# Técnicas utilizadas

## Storytelling
### Storytelling de controle ruído - StoryConf01.
![Processamento de ruído](https://uploaddeimagens.com.br/images/001/724/321/original/storytelling.png?1542106417)

### Storytelling de controle de som - StoryConf02.
![Controle de som](https://uploaddeimagens.com.br/images/001/724/322/full/storytelling-controle.png?1542106541)

### Storytelling de controle de eco - StoryConf03.
![Processamento de eco](https://uploaddeimagens.com.br/images/001/724/328/full/storytelling-eco.png?1542106728)

## Observação participativa

O observador se insere no ambiente e observa suas [atividades](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade) naturais. Com isso em mente, os integrantes responsáveis pelo módulo de configuração de [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) passaram a utilizar o Discord para conhecer suas funcionalidades e ter a experiência de um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário). Assim, puderam ter uma ideia de como as pessoas se comportam quando utilizam o ambiente de configuração do Discord.

## Introspecção

Os responsáveis pelo módulo se colocaram no lugar de um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) no ambiente de configuração. Essa etapa foi realizada sem o uso do Discord, apenas com o que os integrantes se lembravam e conheciam do mesmo. Foi importante para os responsáveis entender os requisitos funcionais do sistema e pensar no que gostariam que fosse diferente.

## Análise de protocolo

[Clique aqui](https://drive.google.com/file/d/147gtFSRzvdmYIu3ohOnLL23us7p2KwDq/view?usp=sharing)

## Protótipo
O Discord não possui a opção de recuar os campos de canais e participantes de um servidor. Desse modo, a interface fica um pouco poluida. Então, neste caso o protótipo dar uma idéia de como ficaria o layout se houvesse as opções de recuo para esses campos, assim, a área de mensagens de texto fica predominante na interface do Discord. A primeira imagem é a interface atual do Discord. A segunda imagem está com a opção implementada. A terceira imagem é o resultado da interface após a opção de recuo do campo ser executada.

### Layout original
[[Prototipo/prototipo1.png]]

### Layout com as opções de recuo de canais e participantes
[[Prototipo/prototipo2.png]]

### Layout com os campos de canais e participantes recuados 
[[Prototipo/prototipo3.png]]


# Requisitos elicitados

| ID | Descrição | Técnica |
|--|--|--|
|RF01|O sistema deve permitir a integração com plataformas de jogos|Introspecção|
|RF02|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) possa desativar o microfone nas chamadas por voz|Storytelling|
|RF03|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) possa ativar o microfone nas chamadas por voz|Storytelling|
|RF04|O sistema deve permitir ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolher se permite receber  mensagens de [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não adicionados|Observação participativa|
|RF05|O sistema deve permitir ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolher se permite enviar mensagens de [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não adicionados|Observação participativa|
|RF06|O sistema permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolher o dispositivo de entrada|Análise de protocolo|
|RF07|O sistema permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolher o dispositivo de saída|Análise de protocolo|
|RF08|O sistema deve fazer o processamento de voz, inibindo eco e ruído.|Storytelling|
|RF09|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolha o [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) da aplicação|Análise de protocolo|
|RF10|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) selecione a forma como quer utilizar o microfone (sempre ligado ou pressionando para falar)|Analise de protocolo|
|RF11|O sistema permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolher o dispositivo de entrada de vídeo|Analise de protocolo|
|RF12|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) configure suas [notificações](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#notificação)|Análise de protocolo|
|RF13|O sistema deve permitir a visualização da [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade) de amigos nos jogos|Instrospecção|
|RF14|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) alterne para o modo daltônico|Observação participativa|
|RF15|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) crie atalhos de teclado|Observação participativa|
|RF16|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolha o tamanho das fontes de texto|Observação participativa|
|RF17|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) customize da cor do aplicativo (claro ou escuro)|Observação participativa|
|RF18|O sistema deve permitir escolha o zoom da interface|Observação participativa|
|RF19|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolha que o Discord seja iniciado junto com o sistema operacional|Observação participativa|
|RF20|O sistema deve permitir ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolher se permite receber ou enviar mensagens de [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não adicionados.|Observação participativa|
|RF21|O sistema deve permitir ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolher pré-visualizar links|Observação participativa|
|RF22|O sistema deve permitir ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolher converter automaticamente emoticons para [emoji](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji), nas mensagens|Observação participativa|
|RF77|O sistema deve permitir ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entrar em contato com a assistência do Discord|Instrospecção|
|RF78|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) tenha acesso às dúvidas recorrentes do aplicativo|Introspecção|
|RF88|O sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) recue os campos de canais e participantes de um servidor.|Protótipo|

