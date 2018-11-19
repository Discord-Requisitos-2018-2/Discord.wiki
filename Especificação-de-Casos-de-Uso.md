## Histórico de Versão
| Data | Autor | Descrição | Versão |
|--|--|--|--|
| 03/10/2018 | Caio Oliveira | Criação do documento | 0.1 |
| 03/10/2018 | Byron Kamal, Igor Veludo e Caio César| Adição UC01 até UC05 | 0.2 |
| 03/10/2018 | Caio Oliveira | Adição UC06 até UC09 | 0.3 |
| 13/11/2018 | João Pedro Mota | Adição UC10 até UC14 | 0.4 |
| 13/11/2018 | William Almeida | Adição UC15 | 0.5 |
| 13/11/2018 | Matheus Rodrigues | Adição UC16 e UC17 | 0.6 |
| 13/11/2018 | Matheus Rodrigues | Adição UC18, UC19 e UC20 | 0.7 |
|13/11/2018 | Miguel Alves | Adição dos UC21, UC22, UC23 e UC24 | 0.8|
|16/11/2018| Matheus Rodrigues | Linkando léxicos  | 0.90 |
|18/11/2018| William Almeida | Adicionando UC25  | 0.91 |
|19/11/2018| Matheus Rodrigues | Refatorando documento  | 0.92 |
|19/11/2018| Matheus Rodrigues | Ajustando tabelas  | 0.93 |
|19/11/2018| Matheus Rodrigues | Organizando sumário  | 0.94 |
|19/11/2018| Miguel Alves | Adição de introdução| 1.0|


## Sumário
1.[Introdução](#1introdução)<br>
2.[Objetivo](#2objetivo)<br>
3.[Metodologia](#3metodologia)<br>
4.[Especificações de caso de uso](#4especificação-de-caso-de-uso)<br>
5.[Resultado](#5resultado)<br>
6.[Conclusão](#6conclusão)<br>


## 1.Introdução
Esse documento tem a finalidade de apresentar por meio de especificações e detalhamentos os casos de uso referentes ao Discord, uma das formas mais efetivas de focar e modelar os requisitos funcionais.

## 2.Objetivo
O objetivo a ser alcançado é representar comportamentos e características de funcionalidades referentes ao Discord, 
a fim de levantar requisitos para a modelagem.

## 3.Metodologia
O grupo se reuniu e tomou alguns cenários considerados importantes e estes foram divididos entre os integrantes para que a especificação fosse feita seguindo um modelo que foi criado e disponibilizado pelo grupo. As especificações feitas se encontram a seguir.

## 4.Especificação de caso de uso
* [UC01 - Fazer Login](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc01---fazer-login)
* [UC02 - Cadastrar Usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc02---cadastrar-usuário)
* [UC03 - Enviar Mensagens de Texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc03---enviar-mensagens-de-texto)
* [UC04 - Fixar Mensagens](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc04---fixar-mensagens)
* [UC05 - Buscar Amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc05---buscar-amigos)
* [UC06 - Convidar para servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc01---convidar-para-servidor)
* [UC07 - Enviar Arquivo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc07---enviar-arquivo)
* [UC08 - Adicionar método de pagamento](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc08---adicionar-método-de-pagamento)
* [UC09 - Iniciar chamada](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc09---iniciar-chamada)
* [UC10 - Inicializar jogos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc10---inicializar-jogos)
* [UC11 - Utilizar o Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc11---utilizar-o-modo-streamer)
* [UC12 - Sincronizar contas](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc12---sincronizar-contas)
* [UC13 - Utilizar sobreposição](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc13---utilizar-sobreposição)
* [UC14 - Atribuir cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc14---atribuir-cargo)
* [UC15 - Consultar suporte](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc15---consultar-suporte)
* [UC16 - Bloquear usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc16---bloquear-usuário)
* [UC17 - Alterar avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc17---alterar-avatar)
* [UC18 - Alterar idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc18---alterar-idioma)
* [UC19 - Excluir conta](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc19---excluir-conta)
* [UC20 - Excluir mensagem](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc20---excluir-mensagem)
* [UC21 - Excluir canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc21---excluir-canal-de-texto)
* [UC22 - Deixar servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc22---deixar-servidor)
* [UC23 - Criar canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc23---criar-canal-de-voz)
* [UC24 - Criar canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc24---criar-canal-de-texto)
* [UC25 - Adicionar reação](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Especificação-de-Casos-de-Uso#uc25---adicionar-reação)


# Especificação dos Casos de Uso

## UC01 - Fazer Login

|||
|--|--|
|**Descrição:**| Autenticar o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e permitir seu acesso ao Discord|
|**Ator(es):**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord|
|**Pré-Requisitos:**| Possuir [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) no Discord e não estar logado.|
|**Fluxo Principal**|1. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre o Discord.<br>2. O Discord exibe uma tela de login.<br>3. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere email.<br>4. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere senha. **[FA01]**<br>5. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em "[Entrar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#entrar)" para acessar o Discord.<br>6. O sistema autentica o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário). **[FE01]** **[FE02]**|
|**Fluxo Alternativo**|**FA01:** O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) esqueceu a senha<br>1. Após digitar email, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona opção de recuperar senha.<br>2. O Discord envia um e-mail de recuperação de senha para o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).<br>3. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre e-mail e redefine senha.<br>4. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) recomeça o fluxo principal.|
|**Fluxo de Exceção**|**FE01:** E-mail inválido<br>1. O Discord disponibiliza os campos que precisam ser inseridos.<br>2. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) preenche seu e-mail e senha.<br>3. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção para entrar.<br>4. O Discord identifica que o e-mail inserido não atende ao padrão esperado.<br>5. O Discord volta para o passo 2 do fluxo principal.<br>**FE02**: Senha inválida<br>1. O sistema disponibiliza os campos.<br>2. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) preenche seu e-mail e senha.<br>3. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção para entrar.<br>4. O sistema identifica que a senha inserida é inválida.<br>5. O sistema volta para o passo 2 do fluxo principal.|
|**Pós-condições:**| O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) é autenticado no Discord e tem acesso à sua conta.|

**Regras de negócio 01:**

| Nome | Formato | Obrigatoriedade | Valor |
| ----- | ------ | ----- | ------ |
|E-mail|Padrão|Sim|O e-mail deve ser igual a um e-mail já registrado|
|Senha|Mínimo 8 caracteres|Sim|A senha deve ser igual a senha fornecida no [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar)|


## UC02 - Cadastrar Usuário
|||
|-|-|
|**Descrição:**| Este caso de uso permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) se [cadastrar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) na aplicação.|
|**Ator principal:**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) que ainda não possui [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar).|
|**Pré-requisitos:**| O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deve ter acesso à internet.|
|**Fluxo principal**| **[FP01]**<br>1.O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) acessa o Discord<br/>2. O Discord disponibiliza uma tela com os campos que precisam ser inseridos.<br>3. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) preenche os campos com as informações necessárias. <br/>4. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em “Continuar”.<br/>5. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) é direcionado para a tela inicial do Discord.<br/>6. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) recebe um email com um link de confirmação de [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar).<br/>7. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no link e é redirecionado para a uma tela de confirmação.<br/>|
|**Fluxo de exceção**|**FE01:** Dados inválidos<br>1. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção de [cadastrar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar).<br>2. O sistema disponibiliza uma tela com os campos que precisam ser inseridos.<br>3. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) preenche os campos com as informações necessárias.<br>4. O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em “Continuar”.<br>5. O sistema identifica campos preenchidos incorretamente.<br>6. O sistema retorna ao passo 2 do fluxo principal.<br>7. O sistema indica os campos que foram preenchidos incorretamente|
|**Pós condições:**| O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) foi [cadastrado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) com sucesso.|

**Regras de negócio 01: Campos a serem preenchidos:**

|Campo | Formato|Obrigatoriedade|
| -----	| -----	| -----	|
E-mail|Padrão|Sim|
Nome de Usuário |De 2 até 32 caracteres|Sim
Senha|De 6 até 218 caracteres|Sim|

## UC03 - Enviar Mensagens de Texto

|||
|-|-|
|**Descrição:**| Enviar mensagens de texto para outros [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Ator(es):**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Pré-Requisitos:**| Estar utilizando o Discord e possuir acesso a internet.|
|**Fluxo Principal:**| **[FP01]**<br>1. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) que deseja enviar a mensagem.<br>2. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escreve a mensagem desejada.<br>3. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) envia a mensagem.| 	
|**Fluxo Alternativo:**|**FA01:**<br>1. A mensagem não pode ser enviada<br>2. Após a mensagem não ter sido enviada, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) tenta enviar a mensagem novamente.<br>3. A mensagem é enviada ao destinatário.| 	
|**Fluxo de Exceção**| **FE01:**<br>1. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)<br>2 .[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deseja enviar a mensagem a um outro [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).<br>3. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não consegue enviar a mensagem para pessoas bloqueadas. 	|
|**Pós-condições:**| A mensagem é enviada.|

## UC04 - Fixar Mensagens

|||
|-|-|
|**Descrição:**| Fixar mensagens relevantes.|
|**Ator(es):**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Pré-Requisitos:**| Ter enviado ou recebido mensagem de texto no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Fluxo Principal**| 1. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra na tela inicial do Discord.<br>2. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra em um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de texto.<br>3. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica nas opções do lado do comentário<br>4. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) fixa a mensagem.|
|**Fluxo Alternativo**|**FA01:**<br>1. Outro forma de fixar a mensagem<br>2. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito do mouse na mensagem.<br>3. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) fixa a mensagem desejada.|
|**Fluxo de Exceção:**| Não se aplica|
|**Pós-condições:**| A mensagem é fixada.|


## UC05 - Buscar Amigos
|||
|-|-|
|**Descrição:**| Buscar amigos na lista de [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo).|
|**Ator(es):**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Pré-Requisitos:**| Possuir [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) adicionados ao Discord.|
|**Fluxo Principal**|**[FP01]**<br>1.[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no Discord.<br>2.[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no campo de pesquisar [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo).<br>3.A pesquisa retorna o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) pesquisado.|
|**Fluxo Alternativo**| **FA01:**<br>1. Procurar [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) pelo campo de pesquisar [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)2. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no campo de pesquisa de [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).3. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) procura seu [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) pelo campo de [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Fluxo de Exceção**|**FE01:** [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)<br>1. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no campo de pesquisa de [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).<br>2. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita o nome do seu [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo).<br>3. Nenhum resultado da pesquisa é retornado.<br><br>**FE02:** [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) Excluído<br>1. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita o nome do [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) excluído no campo de pesquisa de amigos<br>2. Nenhum resultado é retornado.<br><br>**FE03:** [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) Deletou a Conta<br>1. [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita o nome do [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) no campo de pesquisa de amigos<br>2. Nenhum resultado é retornado.| 	
|**Pós-condições:**| [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) encontrado na busca.|

## UC06 -  Convidar para servidor
||  |
|--|--|
|**Descrição**  | Esse caso permite o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) algum [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) para participar de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor). |
|**Ator(es)**  | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário). |
|**Pré-Requisito**  |<ul> <li>Estar logado no discord</li> <li>Ter [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão)</li></ul>  |
|**Fluxo Principal**  | <ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) opções do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) envia link para quem deseja [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas).</li></ol>|
|**Fluxo Alternativo**  | **FA01**  <ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) vai na [lista de amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-amigos)</li><li>Clica em qual [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) deseja [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) para [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)</li><li>Escolhe qual para [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) deseja [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) </li></ol> **FA02** <ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra na opção de convite instantâneo</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) envia link para quem deseja [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas).</li></ol>|
|**Fluxo Exceção**  | **FE01 - [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) perde [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) de enviar convites** <ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre na [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) de opção de [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possui mais a opção de [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) </li></ol>|
|**Pós-Condições**  | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) que recebeu convite pode acessar [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).


## UC07 - Enviar Arquivo

| | |
| ---- | ---- |
| **Descrição** | Esse caso permite que o usário envie para um [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) um arquivo.  |
| **Ator(es)** | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
| **Pré-Requisitos** | <ul><li>Estar logado no discord</li><li>Possuir arquivos que deseja enviar</li></ul> |
| **Fluxo Principal** | <ol><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) privado/[servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) que deseja enviar o arquivo</li><li>Clica no botão de enviar arquivos na barra de mensagem.</li><li>Escolhe o arquivo que deseja enviar</li><li>Adiciona um comentário ao arquivo</li><li>Clica no botão enviar</li></ol>|
| **Fluxo Alternativo** | <ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) arrasta arquivo que deseja enviar no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) privado/[servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) que deseja enviar arquivo</li><li>Adiciona um comentário ao arquivo</li><li>Clica no botão enviar</li></ol> |
| **Fluxo de Exceção** | - |
| **Pós-condições** | [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) que receberam o arquivo podem baixar o arquivo. |

## UC08 - Adicionar método de pagamento

|  |  |
|--|--|
|**Descrição**  | Nesse caso o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) pode adicionar métodos de pagamento para fazer compras dentro do discord |
|**Ator(res)**  | <ul><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)</li> <li>Sistema</li></ul>|
|**Pré-Requisito**  | <ul><li>Estar logado no discord</li><li>Possuir método de pagamento válido</li></ul> |
|**Fluxo Principal**  | <ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) de configurações</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre secção de "billing"</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em adicionar pagamento</li><li>Escolhe entre cartão de crédito ou paypal</li><ol> **Fluxo do Cartão**<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita informações do cartão</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita informações do endereço de cobrança</li></ol><ol>**Fluxo do Paypal**<li>Discord abre página do paypal</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) autoriza o uso do Discord no paypal </li></ol></ol> |
|**Fluxo Alternativo**  | - |
|**Fluxo de Exceção**  | **FE01 - Informações do cartão incorretas** <ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita informação do cartão incorreta</li><li>Discord informa que informação está incorreta e não deixa prosseguir</li></ol> |
|**Pós-condições**  | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) possui método de pagamento para efetuar ccompras dentro do Discord |

## UC09 - Iniciar chamada
|  |  |
|--|--|
|**Descrição**  | Nesse caso o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) incia chamada |
|**Ator(res)**  | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
|**Pré-Requisito**  | Estar logado no discord |
|**Fluxo Principal**  | <ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre [lista de amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-amigos)</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre conversa com [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) que deseja inciar uma chamada</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe entre [chamada de vídeo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chamada-de-vídeo)/áudio</li><li>Clica no botão  para iniciar o tipo de chamada escolhido</li></ol> |
|**Fluxo Alternativo**  | **FA01** <ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre lista de [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo)</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com botão direito no [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) em que deseja inciar chamada</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção iniciar chamada</li></ol> |
|**Fluxo de Exceção**  | **FE01 - [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)** <ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) tenta iniciar chamada com [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo)</li><li>Discord abre um mensagem de erro</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) volta à [lista de amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-amigos)</li></ol>|
|**Pós-condições**  | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) está dentro da chamada com [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) que iniciou a chamada |

### UC10 - Inicializar jogos

|  |  |
|--|--|
| **Descrição** | Inicializar um jogo desejado através do Discord |
| **Ator(es)**  |  [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord  |
| **Pré-Requisitos** |Possuir o Discord instalado na máquina, possuir [jogos integrados](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#jogos-integrados) ao Discord na máquina e estar conectado ao Discord |
| **Fluxo Principal** |[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra em [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em Jogar ao lado do [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) do jogo escolhido no inicializador rápido<br/>O Discord abre o jogo |
| **Fluxo Alternativo** |[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) visualiza [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade) dos [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou notícia relacionada<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) inicia o jogo pela foto na [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade) ou notícia<br/>O discord abre o jogo<br/> |
| **Fluxo de Exceção** | **FE01:** <br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possui o jogo instalado<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) visualiza [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade) dos [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou notícia relacionada<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) tenta clicar para jogar<br/>O Discord mostra a mensagem que o jogo não foi detectado<br/> |
| **Pós-condições** | O jogo escolhido é inicializado |

### UC11 - Utilizar o Modo Streamer


|  |  |
|--|--|
| **Descrição** | Ativação do [Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer) para ocultação de dados pessoais do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
| **Ator(es)**  | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
| **Pré-Requisitos** | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) estar logado ao discord |
| **Fluxo Principal** |[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no Discord<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre as configurações do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) vai em [Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em ativar [Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe quais dados quer ocultar<br/>|
| **Fluxo Alternativo** | |
| **Fluxo de Exceção** | |
| **Pós-condições** |[Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer) estar ativo|

### UC12 - Sincronizar contas

|  |  |
|--|--|
| **Descrição** | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) sincronizar suas contas de outros aplicativos, obtendo sugestões de amizade baseados nisso|
| **Ator(es)**  | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
| **Pré-Requisitos** |Possuir conta do Discord e conta de outros aplicativos|
| **Fluxo Principal** |[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no Discord<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre as configurações do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) vai em conexões<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deixa a opção de detectar automaticamente contas de outras plataformas no computador.<br/>Discord adiciona automaticamente as contas abertas em jogos enquanto o Discord estava ativo <br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe se quer sincronizar [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou mostrar a conta no perfil<br/> |
| **Fluxo Alternativo** | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no Discord<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre as configurações do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) vai em conexões<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o aplicativo no qual possui uma conta que deseja vincular<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) loga na conta que deseja vincular<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe se quer sincronizar [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou mostrar a conta no perfil<br/>  |
| **Fluxo de Exceção** | **FE01:** <br/>Discord não consegue detectar os jogos automaticamente<br/>Discord não consegue sincronizar as contas automaticamente<br/>**FE02:** <br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) esquece Login e/ou senha da conta desejada  |
| **Pós-condições** | Contas estarem sincronizadas|

### UC13 - Utilizar sobreposição

|  |  |
|--|--|
| **Descrição** | ativar sobreposição do [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) do discord em relação aos jogos para facilitar na comunicação |
| **Ator(es)**  | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
| **Pré-Requisitos** |Estar conectado ao discord, estar em um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de voz e estar jogando algum jogo vinculado |
| **Fluxo Principal** | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no Discord<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre as configurações do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) vai em sobreposição<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona ativa sobreposição<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra em um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de voz com [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) inicia um jogo vinculado<br/>Discord se sobrepõe ao jogo<br/> |
| **Fluxo Alternativo** | |
| **Fluxo de Exceção** | Discord não detecta o jogo como um vinculado<br/>Discord não realiza a sobreposição |
| **Pós-condições** | Sobreposição ativa sob o jogo durante a jogatina |

### UC14 - Atribuir cargo

|  |  |
|--|--|
| **Descrição** |  Atribuir um [cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) contendo [permissões](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) e restrições a um conjunto de [membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) |
| **Ator(es)**  | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário), Discord |
| **Pré-Requisitos** |Possuir [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) de atribuir [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) em um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor), possuir [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) criados no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) e possuir [membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) |
| **Fluxo Principal** |[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre o Discord<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) desejado no qual possui [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) de atribuir [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) na [lista de membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-membros)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona os [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) que o [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) terá<br/>Discord atribui o [cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) ao [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) dentro do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) <br/>|
| **Fluxo Alternativo** | |
| **Fluxo de Exceção** | [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possui [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para atribuir [cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) (A opção não aparece)<br/> [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) perdeu a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para atribuir [cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) durante a realização do ato.|
| **Pós-condições** | [Membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) com [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) devidamente atribuídos |

## UC15 - Consultar suporte
|   |   |
|---|---|
|**Descrição:**| Encontrar [ajuda](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ajuda)  em questões relacionadas ao Discord|
|**Ator(es):**|<li> [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<li> Atendende do Discord|
| **Pré-Requisitos:** | Acesso à plataforma discord.gg |
| **Fluxo Principal**| **[FP01]**<ol><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) acessa a plataforma discord.gg<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) acessa a [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) de assistência.<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) “[Ajuda](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ajuda)  e assistência”<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe o tema no qual ele procura [ajuda](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ajuda) <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona algum tópico dentro do tema <li>O Discord lista solução para o tópico **[FA01]** </li></ol> |
|**Fluxo Alternativo** | **[FA01]** - O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não encontra solução nos problemas recorrents<ol><li>Os tópicos não atendem o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) acessa a opção “Enviar solicitação”<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o motivo do contato.<li>O Discord dispõe os campos de email, descrição do problema, assunto e campo para anexos.<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a plataforma em que teve o problema.<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) preenche o captcha.<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o botão de enviar.<li>O Discord envia um email informando o recebimento do pedido.</li></ol>
|**Fluxo de Exceção**|**[FE01]** - Dado obrigatório não inserido.<ol><li>O Discord disponibiliza os campos da solicitação.<li>O Discord destaca os itens obrigatórios.<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deixa de preencher um dos campos obrigatórios.<li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) envia a solicitação.<li>O Discord identifica os campos vazios.<li> O Discord retorna para a etapa 4 do **[FA01]**</li></ol>**[FE02]** - Email inválido <ol><li>O Discord disponibiliza os campos da solicitação.<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) preenche os campos.<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) preenche o email com o formato incorreto.<li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) envia a solicitação.<li>O Discord identifica que a formatação do email é inválida.<li>O Discord retorna para a etapa 4 do **[FA01]**</li></ol>|
|**Pós-condições:**| O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) é esclarecido sobre seu problema.

## UC16 - Bloquear usuário

| | |
| ------| ------|
|**Descrição**| Este caso de uso permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) outro [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) no Discord. |
|**Ator(es)**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Pré-condições**|Estar logado no Discord, ter o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) que será [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear), como [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou estar no mesmo [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Fluxo principal**| **[FP01]** Este caso se inicia quando o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) um outro [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário): <ol><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito no perfil que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear).</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clicar na opção “[Bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)”.</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) confirma que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) o perfil.</li></ol>|
|**Fluxo alternativo**| **[FA01]** [Bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) pelo Direct <ol><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre as mensagens diretas.</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito no perfil que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear).</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clicar na opção “[Bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)”.</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) confirma que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) o perfil.</li></ol>|
|**Fluxo de Exceção**| **[FE01]** Verificação de conexão à internet <br>No passo 3 do fluxo principal, a aplicação verificará se o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) está conectado a internet, se não, o sistema não permitirá que um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) bloqueie outro [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Pós-condições**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) não pode enviar mensagens diretas e nem [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) para [servidores](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor), o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) que executou a ação.|

## UC17 - Alterar avatar

| | |
| ------| ------|
|**Descrição**| Este caso de uso permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) alterar seu [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar) no Discord. |
|**Ator(es)**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Pré-condições**|Estar logado no Discord.|
|**Fluxo principal**| **[FP01]** Este caso se inicia quando o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deseja alterar o seu [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar): <ol><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Configuração do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)".</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito no perfil que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear).</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clicar na opção “[Bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)”.</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) confirma que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) o perfil.</li></ol>|
|**Fluxo de Exceção**| **[FE01]** [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não tem arquivo para submeter. <ol><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Configuração do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)". </li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção “Editar”, que está na área "Minha conta".</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Mudar [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar)".</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não tem arquivo para submeter, então retorna para o passo 1 do **[FP01]**.</li></ol>|
|**Pós-condições**|O [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar) é alterado.|

## UC18 - Alterar idioma

| | |
| ------| ------|
|**Descrição**| Este caso de uso permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) alterar o [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) do Discord. |
|**Ator(es)**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Pré-condições**|Estar logado no Discord.|
|**Fluxo principal**| **[FP01]** Este caso se inicia quando o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deseja alterar o [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) do Discord: <ol><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Configuração do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)".</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção “[idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma)”.</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma).</li></ol>|
|**Pós-condições**|O [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) é alterado.|

## UC19 - Excluir conta

| | |
| ------| ------|
|**Descrição**| Este caso de uso permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) excluir sua conta do Discord. |
|**Ator(es)**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Pré-condições**|Ter uma conta no Discord e não ser administrador de nenhum [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Fluxo principal**| **[FP01]** Este caso se inicia quando o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deseja excluir sua conta no Discord: <ol><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Configuração do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)".</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção “Editar”.</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Excluir conta".</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) confirma a exclusão da conta.</li></ol>|
|**Fluxo de excessão**| **[FE01]** O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) cancela a ação <ol><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Configuração do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)". </li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção “Editar”.</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Excluir conta". </li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) cancela a exclusão da conta.</li></ol>|
|**Pós-condições**|A conta é excluida.|

## UC20 - Excluir mensagem

| | |
| ------| ------|
|**Descrição**| Este caso de uso permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [excluir mensagem](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#excluir-mensagem) no Discord. |
|**Ator(es)**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Pré-condições**| Estar logado no Discord.|
|**Fluxo principal**| **[FP01]** Este caso se inicia quando o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deseja excluir uma mensagem no Discord: <ol><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre o [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de texto.</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) no canto superior direito da mensagem (três pontinhos). </li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Excluir".</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) confirma a exclusão da mensagem.</li></ol>|
|**Fluxo de excessão**| **[FE01]** O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) cancela a ação <ol><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Configuração do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)".</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção “Editar”.</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Excluir conta". </li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) cancela a exclusão da mensagem. </li></ol>|
|**Pós-condições**|A mensagem é excluida.|

## UC21 - Excluir canal de texto
|||
|--|--|
|**Descrição:**|Esse caso de uso permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) excluir um [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) do qual faz parte.|
|**Ator(es):**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Pré-Requisitos:**| Participar de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor); Ter as [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para excluir [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto);|
|**Fluxo Principal**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre Discord.<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) o qual deseja editar.<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito sobre o [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) a ser excluído. [FA01]<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “Excluir canal”.[FE01]<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no botão “Excluir canal”.<br/>O sistema exclui o canal.|
|**Fluxo Alternativo**|**FA01:**<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) de “[Editar canal](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#editar-canal)”.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “Excluir canal”.<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “Sim”.<br/>O sistema exclui o canal.|
|**Fluxo de Exceção**|**FE01:**<br/>A opção excluir canal é mostrada a um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) com [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “Excluir canal”.<br/>Um administrador retira a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) durante esse processo.<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “Excluir canal”.<br/>O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) não é excluído.|
|**Pós-condições:**|O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) selecionado é excluído.|

## UC22 - Deixar servidor
|||
|--|--|
|**Descrição:**| Esse caso de uso permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deixar um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) do qual faça parte.|
|**Ator(es):**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Pré-Requisitos:**|Participar de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|
|**Fluxo Principal:**|[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre o Discord;<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito sobre o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) do qual deseja sair. [FA01][FE01]<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “Sair do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)”.<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no botão “Sair do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)”.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) é excluído do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Fluxo Alternativo:**|**FA01:**<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) desejado.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) de menu do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “Sair do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)”.<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “Sair do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)”.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) é excluído do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Fluxo de Exceção:**|**FE01:**<br/>A opção “Sair do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)” é mostrada ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “Sair do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)”.<br/>Outros [membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) deixam o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) e o ator se torna o único [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) ou o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) torna-se o dono do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “Sair do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)”.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não deixa o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Pós-Condições:**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deixa o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|

## UC23 - Criar canal de voz
|||
|--|--|
|**Descrição:**| Esse caso de uso permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) criar um [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) em um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) do qual faça parte.|
|**Ator(es):**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
|**Pré-Requisitos:**|Participar de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor); Ter as [permissões](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para criar [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz);
|**Fluxo Principal:**|[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre Discord.<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) o qual deseja editar.<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito sobre o espaço de canais [FA01]<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “Criar canal”.[FE01]<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere o nome e seleciona [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz)<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no botão “Criar canal”.<br/>O sistema cria o canal.|
|Fluxo Alternativo:|**FA01:**<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) de menu do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “Criar canal”.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere o nome e seleciona [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz)<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no botão “Criar canal”.<br/>O sistema cria o canal.|
|**Fluxo de Exceção:**|**FE01:**<br/>A opção criar canal é mostrada a um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) com [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “Criar canal”.<br/>Um administrador retira a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) durante esse processo.<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “Criar canal”.<br/>O [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) não é criado.|
|**Pós-Condições:**|O [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) é criado.|

## UC24 - Criar canal de texto
|||
|--|--|
|**Descrição:**| Esse caso de uso permite ao [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) criar um [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) em um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) do qual faça parte.|
|**Ator(es):**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Pré-Requisitos:**| Participar de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor); Ter as [permissões](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para criar [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto);|
|**Fluxo Principal:**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre Discord.<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) o qual deseja editar.<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito sobre o espaço de canais [FA01].<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “Criar canal”.[FE01]<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere o nome e seleciona [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto).<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no botão “Criar canal”.<br/>O sistema cria o canal.|
|**Fluxo Alternativo:**|**FA01:**<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) de menu do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “Criar canal”.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere o nome e seleciona [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto).<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no botão “Criar canal”.<br/>O sistema cria o canal.|
|**Fluxo de Exceção:**|**FE01:**<br/>A opção criar canal é mostrada a um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) com [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “Criar canal”.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere nome e escolhe [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto).<br/>Um administrador retira a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) durante esse processo.<br/>Na confirmação, o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “Criar canal”.<br/>O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) não é criado.|
|**Pós-Condições:**|O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) é criado.|

## UC25 - Adicionar reação
|   |   |
|---|---|
|**Descrição:**| Adicionar algum [emoji](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji) em alguma [mensagem](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/L%C3%A9xico#mensagem) do chat.|
|**Ator(es):**|[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<br/> Atendende do Discord|
| **Pré-Requisitos:** | Acesso à plataforma discord.gg |
| **Fluxo Principal**| **[FP01]** <br> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre a aplicação;<br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) realiza o login; <br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um [chat privado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mensagem-direta) ou um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe alguma mensagem;<br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no botão de adicionar [reação](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#reação);<br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um [emoji](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji) na lista que é exibida na tela;<br/> O [emoji](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji) fica visível embaixo da [mensagem](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/L%C3%A9xico#mensagem) selecionada; |
|**Fluxo Alternativo** | - |
|**Fluxo de Exceção**| **[FE01]**<br> [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) aperta em "Adicionar [reação](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/L%C3%A9xico#rea%C3%A7%C3%A3o)" <br/> [Mensagem](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/L%C3%A9xico#mensagem) foi excluída|
|**Pós-condições:**| O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) anexa um emoji à [mensagem](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/L%C3%A9xico#mensagem) |

## 5.Resultado
Foram especificados 25 casos de uso no total, modelando funcionalidades e funcionamentos dentro do Discord e percebendo fluxos alternativos ou que não devem ou podem ocorrer. Assim, a compreensão do sistema cresceu mais ainda se tornando muito mais específica.
## 6.Conclusão
Após as especificações dos casos de uso pudemos perceber que o grupo absorveu um entendimento muito maior do domínio do Discord. Novos fluxos foram descobertos, exceções observadas e na verdade uma visão muito mais aprofundada foi adquirida. A especificação dos casos de uso é vital para se ter uma visão mais profunda de uma aplicação ou sistema.