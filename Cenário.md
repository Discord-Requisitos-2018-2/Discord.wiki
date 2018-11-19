## Histórico de Versão
| Data | Autor | Descrição | Versão |
|--|--|--|--|
| 04/10/2018 | Byron Kamal | Criação do documento e adição dos cenários: Adicionar amigo, Adicionar Bot, Criar Servidor, Interagir com Bot e Fazer Login| 0.1 |
| 29/10/2018 | Matheus Rodrigues | Adição dos cenários: alterar avatar e alterar idioma| 0.1.1 |
| 09/11/2018 | Matheus Rodrigues | Adição dos cenários: Bloquear usuário, excluir conta e excluir mensagem| 0.1.2|
| 09/11/2018 | Matheus Rodrigues | Ajustando estrutura do documento| 0.2 |
| 12/11/2018 | Igor Aragão | Adição dos cenários: Criar Categoria, Silenciar Canal, Ir para o Início, Mencionar Usuário, Marcar como Lido | 0.2.1 |
| 12/11/2018 | Igor Veludo | Adição dos cenários: Enviar Mensagens, Fixar Mensagens, Sair da Chamada Privada, Buscar Amigos | 0.2.2 |
| 12/11/2018 | Caio César Beleza | Adição do cenário: Cadastrar usuário | 0.2.3 |
| 12/11/2018 | João Pedro Mota | Adição do cenário: Atribuir cargo,  Inicializar jogos, Sincronizar contas,Utilizar o Modo Streamer, Utilizar sobreposição| 0.2.4 |
| 12/11/2018 | William Almeida | Adição dos cenários: Ativar corretor ortográfico, Enviar Solicitação (Suporte), Pesquisar no Google, Recolher categoria e Adicionar reação| 0.2.5 |
|13/11/2018| Miguel Alves | Adição dos cenários: Criar canal de texto, criar canal de voz, Deixar servidor, Excluir canal de texto, Silenciar Usuário| 0.2.6
|13/11/2018| Caio Oliveira | Adição dos cenários: Adicionar método de pagamento, Alterar tema, Convidar para servidor, Enviar arquivo, Iniciar chamada  | 0.2.7
|16/11/2018| Matheus Rodrigues | Linkando léxicos  | 0.3
|18/11/2018| William Almeida | Adicionando identificação dos léxicos  | 0.4
|19/11/2018| Matheus Rodrigues | Ajustando Cenários  | 0.5|
|19/11/2018| Miguel Alves| Adicionando objetivos, metodologia, resultados e conclusão| 1.0|


## Sumário
1. [Introdução](#introdução)
2. [Objetivo](#2conclusão)
3. [Metodologia](#3metodologia)
4. [Cenários](#4cenários)
5. [Resultados](#5resultados)
6. [Conclusão](#6conclusão)
 
## 1.Introdução
A utilização da técnica de cenário leva em consideração aspectos de usabilidade e nele é descrito, em linguagem natural, as interações que ocorrem entre o sistema e o usuário em um determinado contexto com pré e pós condições, bem como definir uma parte comportamental do sistema.

## 2.Objetivo
O objetivo deste modelo é aplicar a modelagem de requisitos a fim de representar situações presentes dentro do software, como elas ocorrem, recursos necessários, atores e os fluxos que compõem esse escopo específico.

## 3.Metodologia
O grupo se reuniu e levantou cenários que haviam sido elicitados por artefatos passados, também houve a percepção de novos cenários que existiam dentro do Discord e então os integrantes se dividiram para gerar os cenários. Criou-se um modelo a ser seguido e utilizamos o programa C&L. Todos os cenários foram gerados e cadastrados na ferramente e depois alocados a seguir.

## 4.Cenários
* [CEN01 - Adicionar amigo](#adicionar-amigo)
* [CEN02 - Adicionar bot](#adicionar-bot)
* [CEN03 - Adicionar método de pagamento](#adicionar-método-de-pagamento)
* [CEN04 - Adicionar reação](#adicionar-reação)
* [CEN05 - Alterar avatar](#alterar-avatar)
* [CEN06 - Alterar idioma](#alterar-idioma)
* [CEN07 - Alterar tema](#alterar-tema)
* [CEN08 - Ativar corretor ortográfico](#ativar-corretor-ortográfico)
* [CEN09 - Atribuir cargo](#atribuir-cargo)
* [CEN10 - Bloquear usuário](#bloquear-usuário)
* [CEN11 - Buscar amigos](#buscar-amigos)
* [CEN12 - Cadastrar Usuário](#cadastrar-usuário)
* [CEN13 - Convidar para servidor](#convidar-para-servidor)
* [CEN14 - Criar Categoria](#criar-categoria)
* [CEN15 - Criar Canal de Texto](#criar-canal-de-texto)
* [CEN16 - Criar Canal de Voz](#criar-canal-de-voz)
* [CEN17 - Criar servidor](#criar-servidor)
* [CEN18 - Deixar servidor](#deixar-servidor)
* [CEN19 - Enviar arquivo](#enviar-arquivo)
* [CEN20 - Enviar mensagens](#enviar-mensagens)
* [CEN21 - Enviar solicitação (Suporte)](#enviar-solicitação-suporte)
* [CEN22 - Excluir canal de texto](#excluir-canal-de-texto)
* [CEN23 - Excluir conta](#excluir-conta)
* [CEN24 - Excluir mensagem](#excluir-mensagem)
* [CEN25 - Fazer login](#fazer-login)
* [CEN26 - Fixar mensagens](#fixar-mensagens)
* [CEN27 - Iniciar chamada](#iniciar-chamada)
* [CEN28 - Inicializar jogos](#inicializar-jogos)
* [CEN29 - Interagir com bot](#interagir-com-bot)
* [CEN30 - Ir para Início](#ir-para-início)
* [CEN31 - Marcar como lido](#marcar-como-lido)
* [CEN32 - Mencionar Usuário](#mencionar-usuário)
* [CEN33 - Pesquisar no Google](#pesquisar-no-google)
* [CEN34 - Recolher categoria](#recolher-categoria)
* [CEN35 - Sair de Chamada Privada](#sair-de-chamada-privada)
* [CEN36 - Silenciar Canal](#silenciar-canal)
* [CEN37 - Silenciar Usuário](#silenciar-usuário)
* [CEN38 - Sincronizar contas](#sincronizar-contas)
* [CEN39 - Utilizar o Modo Streamer](#utilizar-o-modo-streamer)
* [CEN40 - Utilizar sobreposição](#utilizar-sobreposição)


**Obs: Cenários estão em ordem Alfabética**

## Adicionar amigo
| | |
| ------| ------|
|**Objetivo**| [Convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) outro [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) para ser seu [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) no Discord.|
|**Contexto**|**Pré-condições**<br/> Ter acesso à internet<br/>Estar logado no Discord<br/><br/>**Pós-condições** <br/>Ter a solicitação de amizade aceita.
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<br/>Recursos <br/>Conta no Discord<br/>Internet<br/>
Episódios| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra na tela inicial do Discord;<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em “[Adicionar amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Cenário#adicionar-amigo)”;<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) vai até o campo de buscar [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário);<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita o nome de [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e a [tag](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#tag) do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) para qual a solicitação será enviada;<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) envia solicitação de amizade;<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) aguarda a resposta da solicitação.
|**Restrição**| Digitar corretamente os dados do [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) que será adicionado.
|**Exceção**| <ul><li>Perda de conexão por parte do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) ou do Discord.</li><li>Solicitação de amizade negada.</li></ul>|

## Adicionar Bot
| | |
| ------| ------|
|**Objetivo**| Adicionar um bot no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Contexto**|**Pré-condições** <br/>Ter acesso à internet;<br/>Estar logado no Discord;<br/>Estar em um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br/><br/>**Pós-condições**<br/>Bot adicionado com sucesso.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Recursos**| Internet<br/>Discord.|
|**Episódios**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) acessa lista de [bots](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot);<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) procura por bot (por nome ou categoria);<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no bot;<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) convida bot para [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe em qual [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) adicionará o bot.|
|**Restrição**| - |
|**Exceção**| Perda de conexão por parte do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) ou do Discord durante o processo.|

## Adicionar método de pagamento
| | |
| ------| ------|
|**Objetivo**| Deixar salvo método de pagamento salvo no discord |
|**Contexto**| **Pré-condições:** <ul><li>Estar logado no Discord</li><li>Possuir método de pagamento válido</ul>**Pós-condições:** <ul><li></li> |
|**Atores**| <ul><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<li>Discord</ul> |
|**Episódios**|<ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entre no discord<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra nas configurações<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra na secção de pagamentos<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra em adicionar pagamentos<li>Adiciona informações referentes ao pagamento<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) põe endereço referentes a endereço de cobrança</ol>|
|**Restrição**|- |
|**Exceção**|<ul><li>Informações de pagamento inválidas</ul>|

## Adicionar reação
| | |
| ------| ------|
|**Objetivo**| Expressar [reação](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#reação) a uma mensagem por meio de um [emoji](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji).|
|**Contexto**|**Pré-condições** <br/>Estar adicionado a um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de texto ou [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor); <br/> Possuir ao menos uma mensagem em algum dos [chats](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat); <br/> Estar logado; <br/> No caso do [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) possuir a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para adicionar [reação](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#reação); <br/> **Pós-condições**<br/>Mensagem ficar com [emojis](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji) anexados;||
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Recursos**| Discord|
|**Episódios**| <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre a aplicação;</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) realiza o login; </li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um [chat privado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mensagem-direta) ou um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe alguma mensagem;</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no botão de adicionar [reação](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#reação);</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um [emoji](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji) na lista que é exibida na tela;</li><li>O [emoji](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji) fica visível embaixo da mensagem selecionada;</li>|
|**Exceção**| Mensagem excluída anteriormente;<br> Reações desabilitadas em um canal; <br> [Emoji](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#emoji) indisponível no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) ou canal;|

## Alterar Avatar
| | |
| ------| ------|
|**Objetivo**| Descrever a ação de alterar o [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar) no Discord.|
|**Contexto**|**Pré-condições:** Estar logado no Discord.<br>**Pós-condições:** O [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar) é alterado.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Recursos**| Dispositivo que possibilite a utilização do Discord e que esteja conectado à internet.|
|**Episódios**| <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Configuração do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)".</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção “Editar”, que está na área "Minha conta".</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Mudar [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar)".</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe o arquivo.</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em "Salvar".</li>|
|**Restrição**| - |
|**Exceção**| <li>A internet parar de funcionar no meio da ação.</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) fechar o aplicativo antes de terminar a ação.</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não ter arquivo para submeter.</li>|

## Alterar idioma
| | |
| ------| ------|
|**Objetivo**| Descrever a ação de alterar o [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) no Discord.|
|**Contexto**|Desejo de alterar o [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) do Discord.<br>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) familiarizado ou deseja se familiarizar com um [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) especifico.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Recursos**| Dispositivo que possibilite a utilização do Discord e que esteja conectado à internet.|
|**Episódios**| <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Configuração do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)".</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção “[idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma)”.</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma).</li>|
|**Restrição**| - |
|**Exceção**| <li>A internet parar de funcionar no meio da ação.</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) fechar o aplicativo antes de terminar a ação.</li>|

## Alterar tema
| | |
| ------| ------|
|**Objetivo**| Trocar [aparência](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aparência) do Discord |
|**Contexto**| **Pré-condições:** <ul><li>Estar logado no Discord</li></ul>**Pós-condições:** <ul><li>[Aparência](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aparência) do Discord trocada</li> |
|**Atores**| <ul><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<li>Discord</ul> |
|**Episódios**|<ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra nas configurações de [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona [aparência](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aparência)<li>Seleciona tema que deseja usar</ol>|
|**Restrição**|- |
|**Exceção**|-|

## Ativar corretor ortográfico
| | |
| ------| ------|
|**Objetivo**| Corrigir ortograficamente as palavras digitadas no campo de texto.|
|**Contexto**|**Pré-condições** <br/>Ter acesso a um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de texto dentro do Discord; <br/> **Pós-condições**<br/>Palavras digitadas consideradas incorretas pela ferramenta são sublinhadas;||
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Recursos**| Discord|
|**Episódios**| <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre a aplicação;</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) realiza o login; </li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um [chat privado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mensagem-direta) ou um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);</li><li>No campo de texto ele clica com o botão direito e ativa o [corretor ortográfico](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#corretor-ortográfico);</li>|
|**Exceção**| Falhas na ferramenta que identifica a semântica das frases;<br>Palavra apesar de ser comum não pertence ao acervo da ferramenta;|


## Atribuir cargo
| | |
| ------| ------|
|**Objetivo**| Atribuir [permissões](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) e restrições a um conjunto de [membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Contexto**| **Pré-condições** <br/>Estar logado no Discord;<br/>Possuir [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) de atribuir [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) em um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>  Possuir [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) criados no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>Possuir [membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/><br/>**Pós-condições**<br/>[membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) com [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) devidamente atribuídos.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord.|
|**Recursos**|Conexão com internet e [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Episódios**| <li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre o Discord</li><li> [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) desejado no qual possui [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) de atribuir [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) na [lista de membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-membros).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona os [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) que o [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) terá</li><li>Discord atribui o [cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) ao [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) dentro do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)</li>|
|**Restrição**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possuir um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possuir [permissões](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) de delegação de [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo).|
|**Exceção**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) ter privilégios revogados por um [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de [cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) superior.<br>[membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) deixar o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|

## Buscar amigos
| | |
| ------| ------|
|**Objetivo**| Buscar amigos na [lista de amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-amigos).|
|**Contexto**|Possuir [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) adicionados ao Discord.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
|**Recursos**|Internet e Discord.|
|**Episódios**| <li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no Discord.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no campo de pesquisar [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) acha o [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) procurado.</li>|
|**Restrição**| - |
|**Exceção**| [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) deletou a conta.<br>[amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) o excluiu da sua lista de [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo).<br>[amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear).<br>Queda da internet.|

## Bloquear usuário
| | |
| ------| ------|
|**Objetivo**| Descrever a ação de [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) no Discord.|
|**Contexto**| <li>Desejar [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) incomodado com outro [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).</li> |
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Recursos**| Dispositivo que possibilite a utilização do Discord e que esteja conectado à internet.|
|**Episódios**| <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deve [fazer login](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Cenário#fazer-login).</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão diretito no perfil que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear).</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "[bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)".</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) confirma que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) o perfil.</li>|
|**Exceção**| O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) fechar o aplicativo antes de confirmar a ação|

## Cadastrar Usuário
| | |
| ------| ------|
|**Objetivo**| Ter acesso ao Discord e permanecer com os dados de [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) salvos.|
|**Contexto**|Uma pessoa quer conversar com seus [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) enquanto joga online, então ela fará um [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) no Discord|
|**Pré-condições**|<br/> Ter acesso à internet;<br/>Ter E-mail<br/><br/>
|**Pós-condições**| <br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) agora possui um [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) do Discord.
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário);<br/>Discord<br/>
|**Episódios**| A pessoa liga o computador;<br/>A pessoa clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) do Discord para abrí-lo;<br/>A pessoa se depara com a tela inicial, onde pode fazer o login, [cadastrar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) uma conta, ou relembrar a senha;<br/>A pessoa clica no botão "Registre-se";<br/>A tela de criação de conta aparece;<br/>A pessoa digita seu e-mail, nome de [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e senha nos campos correspondentes;<br/>A pessoa clica no botão "continuar";<br/>A pessoa entra em seu e-mail e abre o e-mail enviado à ela pelo Discord;<br/>A pessoa clica no link de ativação de conta e é redirecionada ao Discord;<br/>A pessoa agora é um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [cadastrado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) no Discord.
|**Restrição**| Digitar corretamente os dados de [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar).
|**Exceção**| <ul><li>Perda de conexão por parte do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) ou do Discord.</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita algum dado inválido.</li></ul>|

## Convidar para servidor
| | |
| ------| ------|
|**Objetivo**| [Convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) para o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) |
|**Contexto**| **Pré-condições:** <ul><li>Estar no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)</li><li>Possuir [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)</li></ul>**Pós-condições:** <ul><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) convidado pode entrar no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)</li> |
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
|**Episódios**|<ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) está no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) pressiona "[Convidar pessoas](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas)"</li><li>Discord gera link para convite<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) envia convite para quem deseja [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas)</ol>|
|**Restrição**|- |
|**Exceção**|<ul><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) sem conexão a internet<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) sem [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) de enviar convites</ul>|

## Criar Categoria
| | |
| ------| ------|
|**Objetivo**| Criar Categoria de canais no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Contexto**|**Pré-condições**<br/> Ser [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br/>Ter a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para criar uma [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria).<br/><br/>**Pós-condições**<br/>A [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) é criada no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord|
|**Recursos**| [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor), [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) e [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão)|
|**Episódios**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) de sua escolha.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica sobre a opção de mostrar o menu do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção “Criar categoria”. [EXCEÇÃO: A opção é mostrada ao usuário sem permissão.]<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita o nome da [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica sobre o botão “Criar categoria”.<br/>A [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) é criada.|
|**Exceção**| [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) não é criada.<br/>[categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) sem nome.|

## Criar canal de texto
|||
|--|--|
|**Objetivo:**| Criar um [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) dentro de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);|
|**Contexto:**|**Pré condições:**<br/> Ser [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>Ter a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para criar um [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto);<br/>**Pós condições:**<br/> Um novo [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) é criado;|
|**Atores:**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário), Discord;|
|**Recursos:**| [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor), Canal de texto e [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão);|
|**Episódios:**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) desejado.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica sobre o [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) “+” referente à [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) a qual deseja que o canal criado seja parte.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere o nome do [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica sobre o botão “Criar canal”.<br/>O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) é criado.|
|**Exceção:**| [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) não é criado;<br/> [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) é criado sem nome;|
|**Restrição:**|-|


## Criar canal de voz
|||
|--|--|
|**Objetivo:**| Criar um [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) dentro de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Contexto:**| **Pré condições:**<br/>Ser [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>Ter a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para criar um [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz);<br/>**Pós condições:**<br/>Um novo [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) é criado;|	
|**Atores:**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário), Discord;|
|**Recursos:**| [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor), [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) e [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão);|
|**Episódios:**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) desejado.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica sobre o [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) “+” referente à [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) a qual deseja que o canal criado seja parte. [EXCEÇÃO: A opção é mostrada ao usuário sem permissão.]<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere o nome do [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica sobre o botão “Criar canal”.<br/>O [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) é criado.|
|**Exceção:**| [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) não é criado; Criar [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) sem nome;|
|**Restrição:**|-|

## Criar Servidor
| | |
| ------| ------|
|**Objetivo**| Ter acesso ao [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) e [chamada de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chamada-de-voz) com [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo).|
|**Contexto**|**Pré-condições**<br/> Ter acesso à internet<br/>Conta no Discord<br/><br/>**Pós-condições**<br/>[servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) criado.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord|
|**Recursos**| Internet</br>Discord|
|**Episódios**|[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em “+” para adicionar um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em “[Criar servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Cenário#criar-servidor)” para adicionar as informações do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita um nome para [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe a região do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em “Criar”;<br/>Discord cria [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Exceção**|  Perda de conexão por parte do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) ou do Discord durante o processo de criação do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|

## Deixar Servidor
|||
|--|--|
|**Objetivo:**| Sair de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) que se tornou irrelevante|
|**Contexto:**|**Pré condições:**<br/>Ser [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>**Pós condições:**<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) já não é mais [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);|
|**Atores:**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário);|
|**Recursos:**| Servidor|
|**Episódios:**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) desejado.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito sobre o [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor). [EXCEÇÃO: A opção não é exibida ao [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) que não é o único administrador]<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “Sair do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)”. <br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o botão “Sair do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)” na tela de confirmação aberta.<br>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deixa o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Exceção:**| Não ser possível deixar o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);|
|**Restrição:**|-|

## Enviar arquivo
| | |
| ------| ------|
|**Objetivo**| Fazer envio de arquivo para outro [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)  |
|**Contexto**| **Pré-condições:** <ul><li>Estár conectado no discord</li><li>Ter conexão a internet <li>Possuir o arquivo para envio</ul>**Pós-condições:** <ul><li>O arquivo fica disponível para download</li> |
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
|**Episódios**|<ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre Discord<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra em conversa<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre opção de enviar arquivo<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona arquivo para envio</ol>|
|**Restrição**|- |
|**Exceção**|<ul><li>Limite de tamanho do arquivo excedido</ul>|

## Enviar mensagens:
| | |
| ------| ------|
|**Objetivo**| Enviar mensagens de texto para outros [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Contexto**|Estar utilizando o Discord.<br>Conexão com a internet.<br>A mensagem é enviada.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
|**Recursos**|Internet e Discord.|
|**Episódios**| <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra na tela inicial do Discord.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) busca [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) na lista de [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) do [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) e escreve mensagem.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) envia mensagem.</li>|
|**Restrição**| - |
|**Exceção**| <li>Queda da internet.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear).</li>|

## Enviar solicitação (Suporte)
| | |
| ------| ------|
|**Objetivo**| Entrar em contato com o suporte do Discord por meio de uma mensagem; <br/> Buscar ajuda com algum problema relativo ao Discord;|
|**Contexto**|**Pré-condições** <br/>Possuir um email válido; <br/> Preencher campos obrigatórios; <br/> **Pós-condições**<br/>Mensagem é enviada à equipe de suporte do Discord; <br/> Um mensagem é enviado ao email indicado; <br/> A equipe de suporte responde o email com o feedback da solicitação; ||
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Recursos**| Discord, Email|
|**Episódios**|**Se o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) está no site principal:** <br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) pressiona o botão de assistência; <br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “Ajuda e Assistência”; <br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) pressiona o botão “Enviar uma solicitação”; <br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o motivo do contato com a equipe do Discord; <br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) preenche os campos necessários e envia a solicitação; <br/> **Se o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) está na aplicação:** <br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) pressiona “Ajuda”; <br/> Na tela que é exibida o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) pressiona o botão “Enviar uma solicitação”; <br/> Uma [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) no browser padrão é aberta na parte de suporte do Discord; <br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o motivo do contato com a equipe do Discord; <br/> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) preenche os campos necessários e envia a solicitação;|
|**Exceção**| Solicitação considerada inválida pela equipe do Discord;<br> Algum dos campos da solicitação é inválido;|

## Excluir canal de texto
|||
|--|--|
|**Objetivo:**| Excluir um [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)|
|**Contexto:**|**Pré condições:**<br/>Ser [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>Ter a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para excluir [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz);<br/>Existir ao menos um [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>**Pós condições:**<br/>O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) é excluído;|
|**Atores:**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord;|
|**Recursos:**| [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor), Canal de Texto e [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão);|
|**Episódios:**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) desejado.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito sobre o [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) que quer excluir.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona “excluir canal” entre as opções. [EXCEÇÃO: A opção é mostrada ao usuário que não possui a devida permissão concedida].<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o botão ”excluir canal” na tela de confirmação aberta.<br/>O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) é excluído.|
|**Exceção:**|[canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) não excluído;|
|**Restrição:**|-|


## Excluir conta
| | |
| ------| ------|
|**Objetivo**| Descrever a ação de [Excluir conta](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Cenário#excluir-conta) no Discord.|
|**Contexto**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deseja excluir sua conta |
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Recursos**| Dispositivo que possibilite a utilização do Discord e que esteja conectado à internet.|
|**Episódios**| <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Configuração do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)".</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Editar", que está na área "Minha conta".</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "[Excluir conta](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Cenário#excluir-conta)".</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) confirma a exclusão da conta</li> |
|**Restição**| Não ser adminstrador de nem [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) |
|**Exceção**| O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) fechar o aplicativo antes de confirmar a ação|

## Excluir mensagem
| | |
| ------| ------|
|**Objetivo**| Descrever a ação de excluir uma mensagem no Discord.|
|**Contexto**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) deseja excluir uma mensagem |
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Recursos**| Dispositivo que possibilite a utilização do Discord e que esteja conectado à internet.|
|**Episódios**| <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de texto.</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) no canto superior diretiro da mensagem(três pontinhos).</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção "Excluir".</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) confirma a exclusão.</li> |
|**Exceção**| O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) fechar o aplicativo antes de confirmar a ação|

## Fazer login
| | |
| ------| ------|
|**Objetivo**| Autenticar o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e permitir seu acesso ao Discord.|
|**Contexto**|**Pré-condições**<br/> Possuir [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) no Discord<br/>Não estar logado<br/>Ter acesso à internet<br/><br/>**Pós-condições** <br/>Acessar com sucesso e ir para a página incial do Discord.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Recursos**|Discord<br/>Internet<br/>Email<br/>Senha|
|**Episódios**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre a aplicação.<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere email.<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) insere senha.<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em "[Entrar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#entrar)" para acessar o Discord.|<br/>
|**Restrição**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) inserir dados corretamente.|
|**Exceção**| Perda de conexão por parte do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) ou do Discord.|

## Fixar Mensagens
| | |
| ------| ------|
|**Objetivo**| Fixar mensagens relevantes.|
|**Contexto**| Conexão com a internet.<br>Ter enviado ou recebido mensagem de texto no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br>A mensagem é fixada.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).|
|**Recursos**|Internet e Discord.|
|**Episódios**| <li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra na tela inicial do Discord.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra em um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de texto e fixa uma mensagem.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) busca as mensagens fixadas no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) de mensagens fixadas.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) visualiza as mensagens que foram fixadas.</li> |
|**Exceção**| Queda da internet.<br>Comentário apagado.|

## Inciar chamada
| | |
| ------| ------|
|**Objetivo**| Começar uma chamada com outro [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
|**Contexto**| **Pré-condições:** <ul><li>Estar conectado no discord</li></ul>**Pós-condições:** <ul><li>[usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) iniciam uma chamada</li> |
|**Atores**| [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
|**Episódios**|<ol><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no discord<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) identifica com quem ele quer fazer a chamada<li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra na chamada</ol>|
|**Restrição**|- |
|**Exceção**|<ul><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) sem conexão a internet</ul>|

## Inicializar jogos 
| | |
| ------| ------|
|**Objetivo**| Inicializar um jogo pelo Discord.|
|**Contexto**| **Pré-condições** <br/>Possuir o Discord instalado na máquina;<br/>Possuir [jogos integrados](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#jogos-integrados) ao Discord na máquina;<br/>Estar conectado ao Discord;<br/><br/>**Pós-condições**<br/>[jogo integrado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#jogos-integrados) iniciado pelo Discord.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord.|
|**Recursos**|Internet e [jogo integrado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#jogos-integrados).|
|**Episódios**| <li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início)</li><li> [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra em [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em Jogar ao lado do [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) do jogo escolhido.</li>|
|**Restrição**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possuir conexão com a internet<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possuir jogos instalados na máquina.|
|**Exceção**| Queda de conexão.<br>Arquivos do jogo corrompidos.<br> Jogo ter sido desinstalado|

## Interagir com Bot
| | |
| ------| ------|
|**Objetivo**| Interação com [bot](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot) para conversar e/ou realização de [atividades](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade) (Ex tocar música, tocar vídeo, etc).|
|**Contexto**|**Pré-condições** <br/>Ter acesso à internet;<br/>Estar logado no Discord;<br/>Estar em um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>Ter pelo menos um [bot](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot) adicionado no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br/><br/>**Pós-condições**<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) interagiu com o [bot](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot).|
|**Atores**|[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord|
|**Recursos**| Internet;<br/>Discord;<br/>[servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>[bot](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot).|
|**Episódios**|[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);<br/>Se [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não sabe comandos do [bot](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot), pesquisa por ajuda;<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) inicia [bot](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot);<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) usa comandos do [bot](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot) para conversar e/ou realizar [atividades](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade).<br/>Discord retorna respostas ao comandos através do [bot](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot).|
|**Restrição**| Escrever corretamente os comandos do [bot](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot).|
|**Exceção**| Perda de conexão por parte do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) ou do Discord durante o processo.<br/>Exclusão do [bot](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bot) por parte de outro [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|

## Ir para Início
| | |
| ------| ------|
|**Objetivo**| Redirecionar o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) para a [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) de [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início).|
|**Contexto**|**Pré-condições**<br/>Estar em outra [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) que não seja a [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) de [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início).<br/><br/>**Pós-condições**<br/>Ser redirecionado para a [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) de [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início).|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord|
|**Recursos**| [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início), Discord|
|**Episódios**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) se encontra na [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início).|

## Marcar como lido
| | |
| ------| ------|
|**Objetivo**| Marcar todas as mensagens de um determinado canal como lidas.|
|**Contexto**|**Pré-condições**<br/>Ser [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br/>Estar em um [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto).<br/><br/>**Pós-condições**<br/>Todas as mensagens são marcadas como lidas.|
|**Atores**| [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) (que [menciona](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar) e o [mencionado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar)), Discord|
|**Recursos**| [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor), [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto), Discord|
|**Episódios**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) de sua escolha.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito sobre o [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) de sua escolha.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção “Marcar como Lido”.[EXCEÇÃO: A opção não é selecionável caso todas as mensagens do canal já foram lidas.]<br/>As mensagens do canal foram marcadas como lidas.|
|**Exceção**|Todas as mensagens já foram lidas.|

## Mencionar Usuário
| | |
| ------| ------|
|**Objetivo**| Marcar um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) em uma mensagem do [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat), para que o mesmo receba [notificação](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#notificação).|
|**Contexto**|**Pré-condições**<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) que [menciona](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar) e o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [mencionado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar) devem estar no mesmo [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat).<br/><br/>**Pós-condições**<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) é [mencionado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar).|
|**Atores**| [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) (que [menciona](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar) e o [mencionado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar)), Discord|
|**Recursos**| [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat), Discord|
|**Episódios**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de sua escolha.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na caixa de texto.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) digita o caractere ‘@’, o nome de [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário), o caractere ‘#’ e a [tag](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#tag) do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) que ele deseja [mencionar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar).<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) foi [mencionado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar).|
|**Exceção**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [mencionado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar) não existe.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [mencionado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mencionar) não se encontra no mesmo [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat).|

## Pesquisar no Google
| | |
| ------| ------|
|**Objetivo**| Esclarecimento sobre algum termo por meio de uma busca na plataforma Google;|
|**Contexto**|**Pré-condições** <br/>Possuir ao menos uma mensagem em algum dos [chats](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat); <br/> Possuir conexão com o google; <br/> Selecionar um trecho de uma mensagem; <br/> **Pós-condições**<br/>O browser definido como padrão é aberto em uma página do google com o termo selecionado;||
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Recursos**| Discord, Google|
|**Episódios**| <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre a aplicação;</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) realiza o login; </li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um [chat privado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mensagem-direta) ou um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);</li><li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona um trecho em alguma mensagem;</li><li>Com o cursor em cima da mensagem selecionada o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito e clica em “Pesquisa no Google”;</li><li>Uma [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) é aberta no browser padrão contendo o trecho selecionado em uma pesquisa no Google;</li>|
|**Exceção**| O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possui conexão com o Google;<br>  O trecho selecionado não possui texto;|

## Recolher categoria
| | |
| ------| ------|
|**Objetivo**| Tornar listagem de canais de uma [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) mais simples;|
|**Contexto**|**Pré-condições** <br/>Ser [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor); <br/> Existir ao menos uma [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria); <br/> **Pós-condições**<br/>[canais de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) da [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) não ativos se tornam invisíveis; <br/> O nome dos [canais de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) que o ator da ação são ocultados; <br/> [canais de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) que possuem [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) ativos são listados sem nome mas com os avatares dos [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) alinhados;||
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário)|
|**Recursos**| Discord|
|**Episódios**| <li>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) faz login na aplicação;</li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe algum [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) que seja [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro); </li><li> O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) pressiona a seta ao lado do nome de uma [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria);</li><li> Os canais não ativos se tornam invisíveis;</li>|
|**Exceção**| [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) sem canais;<br>  [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não pertence a nenhum [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);|

## Sair de Chamada Privada
| | |
| ------| ------|
|**Objetivo**| Sair de uma conversa privada.|
|**Contexto**|Possuir conversa privada com outro [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).<br> Conexão com a internet.<br>Sair do [chat privado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mensagem-direta).|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) |
|**Recursos**|Internet e Discord.|
|**Episódios**| <li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) inicia uma chamada privada com outra pessoa.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) envia mensagem de texto.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) inicia uma chamada por voz.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) sai da chamada privada.</li>|
|**Restrição**| - |
|**Exceção**| Queda da internet.<br>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear).|

## Silenciar Canal
| | |
| ------| ------|
|**Objetivo**| Não receber [notificações](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#notificação) a respeito do canal em questão.|
|**Contexto**|**Pré-condições**<br/>Ser [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).<br/><br/>**Pós-condições**<br/>O canal é silenciado.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord|
|**Recursos**| [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor), Canal|
|**Episódios**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) de sua escolha.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) de sua escolha.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica na opção “Silenciar canal”.<br/>O canal é silenciado.|
|**Exceção**| O canal não é silenciado.|

## Silenciar usuário
|||
|--|--|
|**Objetivo:**| [Silenciar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mutar) o microfone de um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) em um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);|
|**Contexto:**|**Pré condições:**<br/>Ser [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) em comum com outros [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário);<br/>**Pós condições:**<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) alvo é silenciado para o ator dentro do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);|
|**Atores:**| [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) (ator e alvo);|
|**Recursos:**| [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor);|
|**Episódios:**|O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) desejado.<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica com o botão direito sobre o [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) que deseja [Silenciar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mutar); [EXCEÇÃO: A opção não é mostrada ao usuário]<br/>O [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona a opção “[Silenciar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#mutar)”.<br/>O [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) do [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor) está silenciado para o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) no [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).|
|**Exceção:**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) alvo não é silenciado; |
|**Restrição:**| - |

## Sincronizar contas
| | |
| ------| ------|
|**Objetivo**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) sincronizar suas contas de outros aplicativos.|
|**Contexto**| **Pré-condições** <br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) possuir conta no discord;<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) possuir contas de outros aplicativos que podem ser vinculados;<br/><br/>**Pós-condições**<br/>As contas do Discord e dos outros aplicativos estarem vinculadas.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord.|
|**Recursos**|Conta do Discord, Conta de outros aplicativos e conexão com a internet.|
|**Episódios**| <li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no Discord</li><li> [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre as configurações do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) vai em conexões.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) seleciona o aplicativo no qual possui uma conta que deseja vincular </li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe se quer sincronizar [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou mostrar a conta no perfil </li>|
|**Restrição**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possuir outras contas.|
|**Exceção**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) esquecer o login e senha das outras contas para vincular.|

## Utilizar o Modo Streamer
| | |
| ------| ------|
|**Objetivo**|esconder os dados privados do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) enquanto compartilha sua tela.|
|**Contexto**| **Pré-condições** <br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) estar logado ao discord;<br/>**Pós-condições**<br/>[Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer) estar ativado.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord.|
|**Recursos**|Conexão com a internet.|
|**Episódios**| <li> [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no Discord</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre as configurações do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) vai em [Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) clica em ativar [Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolhe quais dados quer ocultar.</li>|
|**Restrição**|[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não estar conectado ao Discord pelo computador.|
|**Exceção**| Queda de conexão.<br> apagão|

## Utilizar sobreposição 
| | |
| ------| ------|
|**Objetivo**| ativar sobreposição para facilitar comunicação nos jogos.|
|**Contexto**| **Pré-condições** <br/>Estar conectado ao discord;<br/>estar jogando algum jogo vinculado;<br/><br/>**Pós-condições**<br/>Sobreposição ativa sob o jogo durante o jogo.|
|**Atores**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) e Discord.|
|**Recursos**|conexão com internet,  jogo vinculado|
|**Episódios**| <li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) entra no Discord;</li><li> [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) abre as configurações do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário).</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) vai em sobreposição.</li><li>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) inicia um jogo vinculado.</li><li> Discord se sobrepõe ao jogo.</li>|
|**Restrição**| [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possuir conexão com a internet<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não estar conectado ao Discord pelo computador<br/>[usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não possuir jogos instalados na máquina<br/>|
|**Exceção**| Jogo não abrir ou fechar.<br>Jogo não ser vinculado ao Discord.|

## 5.Resultados
Foram gerados ao todo 40 cenários. Eles permitiram adquirir uma percepção mais ampla de fluxos específicos que ocorrem no Discord, mas também aprofundar em cada um deles sobre situações específicas dentro de cada um.

## 6.Conclusão
Ao decorrer da análise dos cenários foi possível elicitar parte do comportamento do software, dinâmica e fluxo.
