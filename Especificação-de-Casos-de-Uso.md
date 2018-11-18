## Histórico de Versão
| Data | Autor | Descrição | Versão |
|--|--|--|--|
| 03/10/2018 | Caio Oliveira | Criação do documento | 0.1 |
| 03/10/2018 | Byron Kamal e Igor Veludo| Adição UC01 até UC05 | 0.2 |
| 03/10/2018 | Caio Oliveira | Adição UC06 até UC09 | 0.3 |
| 13/11/2018 | João Pedro Mota | Adição UC10 até UC14 | 0.4 |
| 13/11/2018 | William Almeida | Adição UC15 | 0.5 |
| 13/11/2018 | Matheus Rodrigues | Adição UC16 e UC17 | 0.6 |
| 13/11/2018 | Matheus Rodrigues | Adição UC18, UC19 e UC20 | 0.7 |
|13/11/2018 | Miguel Alves | Adição dos UC21, UC22, UC23 e UC24 | 0.8|
|16/11/2018| Matheus Rodrigues | Linkando léxicos  | 0.9

# Especificação dos Casos de Uso

## UC01 - Fazer Login
**Descrição:** Autenticar o usuário e permitir seu acesso ao Discord <br/>
**Ator(es):** Usuário e Discord <br/>
**Pré-Requisitos:** Possuir [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) no Discord e não estar logado.
  
**Fluxo Principal**
1. Usuário abre o Discord.
2. O Discord exibe uma tela de login.
3. Usuário insere email.
4. Usuário insere senha. **[FA01]**
5. Usuário clica em "[Entrar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#entrar)" para acessar o Discord. 
7. O sistema autentica o usuário. **[FE01]** **[FE02]**

**Fluxo Alternativo**<br/>
**FA01:** O usuário esqueceu a senha
1. Após digitar email, o usuário seleciona opção de recuperar senha.
2. O Discord envia um e-mail de recuperação de senha para o usuário.
3. Usuário abre e-mail e redefine senha.
4. Usuário recomeça o fluxo principal.

**Fluxo de Exceção**<br/>
**FE01:** E-mail inválido
1. O Discord disponibiliza os campos que precisam ser inseridos.
2. O usuário preenche seu e-mail e senha.
3. O usuário seleciona a opção para entrar.
4. O Discord identifica que o e-mail inserido não atende ao padrão esperado.
5. O Discord volta para o passo 2 do fluxo principal.

**FE02**: Senha inválida
1. O sistema disponibiliza os campos.
2. O usuário preenche seu e-mail e senha.
3. O usuário seleciona a opção para entrar.
4. O sistema identifica que a senha inserida é inválida.
5. O sistema volta para o passo 2 do fluxo principal.

**Pós-condições:** O usuário é autenticado no Discord e tem acesso à sua conta. 

**Regras de negócio 01:**

| Nome | Formato | Obrigatoriedade | Valor |
| ----- | ------ | ----- | ------ |
|E-mail|Padrão|Sim|O e-mail deve ser igual a um e-mail já registrado|
|Senha|Mínimo 8 caracteres|Sim|A senha deve ser igual a senha fornecida no [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar)|


## UC02 - Cadastrar Usuário
**Descrição:** Este caso de uso permite ao usuário se [cadastrar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) na aplicação.

**Ator principal:** Usuário que ainda não possui [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar).

**Pré-requisitos:** O usuário deve ter acesso à internet. 

**Fluxo principal**

O usuário acessa o Discord<br/>
2. O Discord disponibiliza uma tela com os campos que precisam ser inseridos.<br/>
3. O usuário preenche os campos com as informações necessárias. <br/>
4. O usuário clica em “Continuar”.<br/>
5. O usuário é direcionado para a tela inicial do Discord.<br/>
6. O usuário recebe um email com um link de confirmação de [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar).<br/>
7. O usuário clica no link e é redirecionado para a uma tela de confirmação.<br/>

**Fluxo de exceção** 
**FE01:** Dados inválidos 
1. O usuário seleciona a opção de [cadastrar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar). 
2. O sistema disponibiliza uma tela com os campos que precisam ser inseridos.
3. O usuário preenche os campos com as informações necessárias. 
4. O usuário clica em “Continuar”.
5. O sistema identifica campos preenchidos incorretamente.
6. O sistema retorna ao passo 2 do fluxo principal.
7. O sistema indica os campos que foram preenchidos incorretamente

**Pós condições:** O usuário foi [cadastrado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) com sucesso.

**Regras de negócio 01: Campos a serem preenchidos:**

|Campo | Formato|Obrigatoriedade|
| -----	| -----	| -----	|
E-mail|Padrão|Sim|
Nome de Usuário |De 2 até 32 caracteres|Sim
Senha|De 6 até 218 caracteres|Sim|

## UC03- Enviar Mensagens de Texto
**Descrição:**: Enviar mensagens de texto para outros usuários.<br/>
**Ator(es):** Usuário<br/>
**Pré-Requisitos:** Estar utilizando o Discord e possuir acesso a internet.<br/>
**Fluxo Principal:**
1. Usuário clica no usuário que deseja enviar a mensagem.
2. Usuário escreve a mensagem desejada.
3. Usuário envia a mensagem. 	

**Fluxo Alternativo:**
**FA01:** 
1. A mensagem não pode ser enviada	
2. Após a mensagem não ter sido enviada, o usuário tenta enviar a mensagem novamente.
3. A mensagem é enviada ao destinatário. 	

**Fluxo de Exceção**
**FE01:** 
1. Usuário [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)
2 .Usuário deseja enviar a mensagem a um outro usuário.
3. Usuário não consegue enviar a mensagem para pessoas bloqueadas. 	

**Pós-condições:** A mensagem é enviada.

## UC04- Fixar Mensagens
**Descrição:** Fixar mensagens relevantes.<br/>
**Ator(es):** Usuário<br/>
**Pré-Requisitos:** Ter enviado ou recebido mensagem de texto no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) do servidor.

**Fluxo Principal**
1. Usuário entra na tela inicial do Discord.
2. Usuário entra em um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de texto.
3. Usuário clica nas opções do lado do comentário
4. Usuário fixa a mensagem. 	

**Fluxo Alternativo**<br/>
**FA01:** 
1. Outro forma de fixar a mensagem
2. Usuário clica com o botão direito do mouse na mensagem.
3. Usuário fixa a mensagem desejada.

**Fluxo de Exceção:** Não se aplica

**Pós-condições:** A mensagem é fixada.


## UC05- Buscar Amigos
**Descrição:** Buscar amigos na lista de [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo).
**Ator(es):** Usuário
**Pré-Requisitos:** Possuir [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) adicionados ao Discord.
**Fluxo Principal**
1.Usuário entra no Discord.
2.Usuário clica no campo de pesquisar [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo).
3.A pesquisa retorna o usuário pesquisado. 	

**Fluxo Alternativo**
**FA01:** 
1. Procurar [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) pelo campo de pesquisar usuários
2. Usuário clica no campo de pesquisa de usuários.
3. Usuário procura seu [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) pelo campo de usuários.

**Fluxo de Exceção**<br/>
**FE01:** Usuário [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)
1. Usuário clica no campo de pesquisa de usuários.
2. Usuário digita o nome do seu [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo).
3. Nenhum resultado da pesquisa é retornado.

**FE02:** Usuário Excluído
1. Usuário digita o nome do [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) excluído no campo de pesquisa de amigos
2. Nenhum resultado é retornado.

**FE03:** Usuário Deletou a Conta
1. Usuário digita o nome do [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) no campo de pesquisa de amigos
2. Nenhum resultado é retornado. 	

**Pós-condições:** [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) encontrado na busca.

## UC06 -  Convidar para servidor
||  |
|--|--|
|**Descrição**  | Esse caso permite o usuário [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) algum usuário para participar de um servidor. |
|**Ator(es)**  | Usuário. |
|**Pré-Requisito**  |<ul> <li>Estar logado no discord</li> <li>Ter [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão)</li></ul>  |
|**Fluxo Principal**  | <ol><li>Usuário entra no servidor.</li><li>Usuário abre [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) opções do servidor.</li><li>Usuário</li><li>Usuário envia link para quem deseja [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas).</li></ol>|
|**Fluxo Alternativo**  | **FA01**  <ol><li>Usuário vai na [lista de amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-amigos)</li><li>Clica em qual [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) deseja [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) para servidor</li><li>Escolhe qual para servidor deseja [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) </li></ol> **FA02** <ol><li>Usuário entra no servidor</li><li>Usuário entra na opção de convite instantâneo</li><li>Usuário envia link para quem deseja [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas).</li></ol>|
|**Fluxo Exceção**  | **FE01 - Usuário perde [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) de enviar convites** <ol><li>Usuário abre na [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) de opção de servidor</li><li>Usuário não possui mais a opção de [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) usuários </li></ol>|
|**Pós-Condições**  | Usuário que recebeu convite pode acessar servidor. 


## UC07 - Enviar Arquivo

| | |
| ---- | ---- |
| **Descrição** | Esse caso permite que o usário envie para um [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou servidor um arquivo.  |
| **Ator(es)** | Usuário |
| **Pré-Requisitos** | <ul><li>Estar logado no discord</li><li>Possuir arquivos que deseja enviar</li></ul> |
| **Fluxo Principal** | <ol><li>O usuário entra no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) privado/servidor que deseja enviar o arquivo</li><li>Clica no botão de enviar arquivos na barra de mensagem.</li><li>Escolhe o arquivo que deseja enviar</li><li>Adiciona um comentário ao arquivo</li><li>Clica no botão enviar</li></ol>|
| **Fluxo Alternativo** | <ol><li>Usuário arrasta arquivo que deseja enviar no [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) privado/servidor que deseja enviar arquivo</li><li>Adiciona um comentário ao arquivo</li><li>Clica no botão enviar</li></ol> |
| **Fluxo de Exceção** | - |
| **Pós-condições** | Usuários que receberam o arquivo podem baixar o arquivo. |

## UC08 - Adicionar método de pagamento

|  |  |
|--|--|
|**Descrição**  | Nesse caso o usuário pode adicionar métodos de pagamento para fazer compras dentro do discord |
|**Ator(res)**  | <ul><li>Usuário</li> <li>Sistema</li></ul>|
|**Pré-Requisito**  | <ul><li>Estar logado no discord</li><li>Possuir método de pagamento válido</li></ul> |
|**Fluxo Principal**  | <ol><li>Usuário abre [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) de configurações</li><li>Usuário abre secção de "billing"</li><li>Usuário clica em adicionar pagamento</li><li>Escolhe entre cartão de crédito ou paypal</li><ol> **Fluxo do Cartão**<li>Usuário digita informações do cartão</li><li>Usuário digita informações do endereço de cobrança</li></ol><ol>**Fluxo do Paypal**<li>Discord abre página do paypal</li><li>Usuário autoriza o uso do Discord no paypal </li></ol></ol> |
|**Fluxo Alternativo**  | - |
|**Fluxo de Exceção**  | **FE01 - Informações do cartão incorretas** <ol><li>Usuário digita informação do cartão incorreta</li><li>Discord informa que informação está incorreta e não deixa prosseguir</li></ol> |
|**Pós-condições**  | Usuário possui método de pagamento para efetuar ccompras dentro do Discord |

## UC09 - Iniciar chamada
|  |  |
|--|--|
|**Descrição**  | Nesse caso o usuário incia chamada |
|**Ator(res)**  | Usuário |
|**Pré-Requisito**  | Estar logado no discord |
|**Fluxo Principal**  | <ol><li>Usuário abre [lista de amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-amigos)</li><li>Usuário abre conversa com [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) que deseja inciar uma chamada</li><li>Usuário escolhe entre [chamada de vídeo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chamada-de-vídeo)/áudio</li><li>Clica no botão  para iniciar o tipo de chamada escolhido</li></ol> |
|**Fluxo Alternativo**  | **FA01** <ol><li>Usuário abre lista de [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo)</li><li>Usuário clica com botão direito no [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) em que deseja inciar chamada</li><li>Usuário clica na opção iniciar chamada</li></ol> |
|**Fluxo de Exceção**  | **FE01 - Usuário [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)** <ol><li>Usuário tenta iniciar chamada com [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo)</li><li>Discord abre um mensagem de erro</li><li>Usuário volta à [lista de amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-amigos)</li></ol>|
|**Pós-condições**  | Usuário está dentro da chamada com [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) que iniciou a chamada |

### UC10 - Inicializar jogos

|  |  |
|--|--|
| **Descrição** | Inicializar um jogo desejado através do Discord |
| **Ator(es)**  |  Usuário e Discord  |
| **Pré-Requisitos** |Possuir o Discord instalado na máquina, possuir [jogos integrados](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#jogos-integrados) ao Discord na máquina e estar conectado ao Discord |
| **Fluxo Principal** |Usuário clica em [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início)<br/>Usuário entra em [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade)<br/>Usuário clica em Jogar ao lado do [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) do jogo escolhido no inicializador rápido<br/>O Discord abre o jogo |
| **Fluxo Alternativo** |Usuário clica em [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início)<br/>Usuário clica em [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade)<br/>Usuário visualiza [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade) dos [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou notícia relacionada<br/>Usuário inicia o jogo pela foto na [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade) ou notícia<br/>O discord abre o jogo<br/> |
| **Fluxo de Exceção** | **FE01:** <br/>Usuário não possui o jogo instalado<br/>Usuário clica em [Inicio](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#início)<br/>Usuário clica em [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade)<br/>Usuário visualiza [atividade](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#atividade) dos [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou notícia relacionada<br/>Usuário tenta clicar para jogar<br/>O Discord mostra a mensagem que o jogo não foi detectado<br/> |
| **Pós-condições** | O jogo escolhido é inicializado |

### UC11 - Utilizar o Modo Streamer


|  |  |
|--|--|
| **Descrição** | Ativação do [Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer) para ocultação de dados pessoais do usuário |
| **Ator(es)**  | Usuário |
| **Pré-Requisitos** | Usuário estar logado ao discord |
| **Fluxo Principal** |Usuário entra no Discord<br/>Usuário abre as configurações do usuário<br/>Usuário vai em [Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer)<br/>Usuário clica em ativar [Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer)<br/>Usuário escolhe quais dados quer ocultar<br/>|
| **Fluxo Alternativo** | |
| **Fluxo de Exceção** | |
| **Pós-condições** |[Modo Streamer](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#modo-streamer) estar ativo|

### UC12 - Sincronizar contas

|  |  |
|--|--|
| **Descrição** | Usuário sincronizar suas contas de outros aplicativos, obtendo sugestões de amizade baseados nisso|
| **Ator(es)**  | Usuário |
| **Pré-Requisitos** |Possuir conta do Discord e conta de outros aplicativos|
| **Fluxo Principal** |Usuário entra no Discord<br/>Usuário abre as configurações do usuário<br/>Usuário vai em conexões<br/>Usuário deixa a opção de detectar automaticamente contas de outras plataformas no computador.<br/>Discord adiciona automaticamente as contas abertas em jogos enquanto o Discord estava ativo <br/>Usuário escolhe se quer sincronizar [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou mostrar a conta no perfil<br/> |
| **Fluxo Alternativo** | Usuário entra no Discord<br/>Usuário abre as configurações do usuário<br/>Usuário vai em conexões<br/>Usuário seleciona o aplicativo no qual possui uma conta que deseja vincular<br/>Usuário loga na conta que deseja vincular<br/>Usuário escolhe se quer sincronizar [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou mostrar a conta no perfil<br/>  |
| **Fluxo de Exceção** | **FE01:** <br/>Discord não consegue detectar os jogos automaticamente<br/>Discord não consegue sincronizar as contas automaticamente<br/>**FE02:** <br/>Usuário esquece Login e/ou senha da conta desejada  |
| **Pós-condições** | Contas estarem sincronizadas|

### UC13 - Utilizar sobreposição

|  |  |
|--|--|
| **Descrição** | ativar sobreposição do [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) do discord em relação aos jogos para facilitar na comunicação |
| **Ator(es)**  | Usuário |
| **Pré-Requisitos** |Estar conectado ao discord, estar em um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de voz e estar jogando algum jogo vinculado |
| **Fluxo Principal** | Usuário entra no Discord<br/>Usuário abre as configurações do usuário<br/>Usuário vai em sobreposição<br/>Usuário seleciona ativa sobreposição<br/>Usuário entra em um [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de voz com [amigos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo)<br/>Usuário inicia um jogo vinculado<br/>Discord se sobrepõe ao jogo<br/> |
| **Fluxo Alternativo** | |
| **Fluxo de Exceção** | Discord não detecta o jogo como um vinculado<br/>Discord não realiza a sobreposição |
| **Pós-condições** | Sobreposição ativa sob o jogo durante a jogatina |

### UC14 - Atribuir cargo

|  |  |
|--|--|
| **Descrição** |  Atribuir um [cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) contendo [permissões](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) e restrições a um conjunto de [membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) de um servidor |
| **Ator(es)**  | Usuário, Discord |
| **Pré-Requisitos** |Possuir [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) de atribuir [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) em um servidor, possuir [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) criados no servidor e possuir [membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) no servidor |
| **Fluxo Principal** |Usuário abre o Discord<br/>Usuário seleciona o servidor desejado no qual possui [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) de atribuir [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo)<br/>Usuário seleciona um [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) do servidor na [lista de membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#lista-de-membros)<br/>Usuário seleciona os [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) que o [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) terá<br/>Discord atribui o [cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) ao [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) dentro do servidor <br/>|
| **Fluxo Alternativo** | |
| **Fluxo de Exceção** | Usuário não possui [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para atribuir [cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) (A opção não aparece)<br/> Usuário perdeu a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para atribuir [cargo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) durante a realização do ato.|
| **Pós-condições** | [Membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) com [cargos](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cargo) devidamente atribuídos |

## UC15 - Consultar suporte
|   |   |
|---|---|
|**Descrição:**| Encontrar [ajuda](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ajuda)  em questões relacionadas ao Discord|
|**Ator(es):**|<li> Usuário<li> Atendende do Discord|
| **Pré-Requisitos:** | Acesso à plataforma discord.gg |
| **Fluxo Principal**| **[FP01]**<ol><li>O usuário acessa a plataforma discord.gg<li>O usuário acessa a [aba](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#aba) de assistência.<li>O usuário seleciona a [categoria](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#categoria) “[Ajuda](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ajuda)  e assistência”<li>O usuário escolhe o tema no qual ele procura [ajuda](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ajuda) <li>O usuário seleciona algum tópico dentro do tema <li>O Discord lista solução para o tópico **[FA01]** </li></ol> |
|**Fluxo Alternativo** | **[FA01]** - O usuário não encontra solução nos problemas recorrents<ol><li>Os tópicos não atendem o usuário<li>O usuário acessa a opção “Enviar solicitação”<li>O usuário seleciona o motivo do contato.<li>O Discord dispõe os campos de email, descrição do problema, assunto e campo para anexos.<li>O usuário seleciona a plataforma em que teve o problema.<li>O usuário preenche o captcha.<li>O usuário seleciona o botão de enviar.<li>O Discord envia um email informando o recebimento do pedido.</li></ol>
|**Fluxo de Exceção**|**[FE01]** - Dado obrigatório não inserido.<ol><li>O Discord disponibiliza os campos da solicitação.<li>O Discord destaca os itens obrigatórios.<li>O usuário deixa de preencher um dos campos obrigatórios.<li> O usuário envia a solicitação.<li>O Discord identifica os campos vazios.<li> O Discord retorna para a etapa 4 do **[FA01]**</li></ol>**[FE02]** - Email inválido <ol><li>O Discord disponibiliza os campos da solicitação.<li>O usuário preenche os campos.<li>O usuário preenche o email com o formato incorreto.<li>O usuário envia a solicitação.<li>O Discord identifica que a formatação do email é inválida.<li>O Discord retorna para a etapa 4 do **[FA01]**</li></ol>|
|**Pós-condições:**| O usuário é esclarecido sobre seu problema.

## UC16 - Bloquear usuário

| | |
| ------| ------|
|**Descrição**| Este caso de uso permite ao usuário [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) outro usuário no Discord. |
|**Ator(es)**| Usuário.|
|**Pré-condições**|Estar logado no Discord, ter o usuário que será [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear), como [amigo](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#amigo) ou estar no mesmo servidor.|
|**Fluxo principal**| **[FP01]** Este caso se inicia quando o usuário deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) um outro usuário: <ol><li> O usuário clica em um servidor.</li><li>O Usuário clica com o botão direito no perfil que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear).</li><li> O Usuário clicar na opção “[Bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)”.</li><li> O Usuário confirma que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) o perfil.</li></ol>|
|**Fluxo alternativo**| **[FA01]** [Bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) pelo Direct <ol><li> O usuário abre as mensagens diretas.</li><li> O Usuário clica com o botão direito no perfil que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear).</li><li> O Usuário clicar na opção “[Bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)”.</li><li> O Usuário confirma que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) o perfil.</li></ol>|
|**Fluxo de Exceção**| **[FE01]** Verificação de conexão à internet <br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário bloqueie outro usuário|
|**Pós-condições**|O usuário [bloqueado](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) não pode enviar mensagens diretas e nem [convidar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#convidar-pessoas) para servidores, o usuário que executou a ação.|

## UC17 - Alterar avatar

| | |
| ------| ------|
|**Descrição**| Este caso de uso permite ao usuário alterar seu [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar) no Discord. |
|**Ator(es)**| Usuário.|
|**Pré-condições**|Estar logado no Discord.|
|**Fluxo principal**| **[FP01]** Este caso se inicia quando o usuário deseja alterar o seu [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar): <ol><li> O Usuário clica na opção "Configuração do usuário".</li><li> O Usuário clica com o botão direito no perfil que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear).</li><li> O Usuário clicar na opção “[Bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear)”.</li><li> O Usuário confirma que deseja [bloquear](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#bloquear) o perfil.</li></ol>|
|**Fluxo de Exceção**| **[FE01]** Usuário não tem arquivo para submeter. <ol><li> O Usuário clica na opção "Configuração do usuário". </li><li> O Usuário clica na opção “Editar”, que está na área "Minha conta".</li><li> O Usuário clica na opção "Mudar [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar)".</li><li> O usuário não tem arquivo para submeter, então retorna para o passo 1 do **[FP01]**.</li></ol>|
|**Pós-condições**|O [avatar](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#avatar) é alterado.|

## UC18 - Alterar idioma

| | |
| ------| ------|
|**Descrição**| Este caso de uso permite ao usuário alterar o [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) do Discord. |
|**Ator(es)**| Usuário.|
|**Pré-condições**|Estar logado no Discord.|
|**Fluxo principal**| **[FP01]** Este caso se inicia quando o usuário deseja alterar o [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) do Discord: <ol><li> O Usuário clica na opção "Configuração do usuário".</li><li> O Usuário clica na opção “[idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma)”.</li><li> O Usuário seleciona um [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma).</li></ol>|
|**Pós-condições**|O [idioma](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#idioma) é alterado.|

## UC19 - Excluir conta	

| | |
| ------| ------|
|**Descrição**| Este caso de uso permite ao usuário excluir sua conta do Discord. |
|**Ator(es)**| Usuário.|
|**Pré-condições**|Ter uma conta no Discord e não ser administrador de nenhum servidor.|
|**Fluxo principal**| **[FP01]** Este caso se inicia quando o usuário deseja excluir sua conta no Discord: <ol><li> O Usuário clica na opção "Configuração do usuário".</li><li> O Usuário clica na opção “Editar”.</li><li> O Usuário clica na opção "Excluir conta".</li><li> O usuário confirma a exclusão da conta.</li></ol>|
|**Fluxo de excessão**| **[FE01]** O usuário cancela a ação <ol><li> O Usuário clica na opção "Configuração do usuário". </li><li> O Usuário clica na opção “Editar”.</li><li> O Usuário clica na opção "Excluir conta". </li><li> O usuário cancela a exclusão da conta.</li></ol>|
|**Pós-condições**|A conta é excluida.|

## UC20 - Excluir mensagem

| | |
| ------| ------|
|**Descrição**| Este caso de uso permite ao usuário [excluir mensagem](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#excluir-mensagem) no Discord. |
|**Ator(es)**| Usuário.|
|**Pré-condições**| Estar logado no Discord.|
|**Fluxo principal**| **[FP01]** Este caso se inicia quando o usuário deseja excluir uma mensagem no Discord: <ol><li> O usuário abre o [chat](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#chat) de texto.</li><li> O Usuário clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) no canto superior direito da mensagem (três pontinhos). </li><li> O Usuário clica na opção "Excluir".</li><li> O usuário confirma a exclusão da mensagem.</li></ol>|
|**Fluxo de excessão**| **[FE01]** O usuário cancela a ação <ol><li> O Usuário clica na opção "Configuração do usuário".</li><li> O Usuário clica na opção “Editar”.</li><li> O Usuário clica na opção "Excluir conta". </li><li> O usuário cancela a exclusão da mensagem. </li></ol>|
|**Pós-condições**|A mensagem é excluida.|

## UC21 - Excluir canal de texto
|||
|--|--|
|**Descrição:**|Esse caso de uso permite ao usuário excluir um [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) do servidor do qual faz parte.|
|**Ator(es):**| Usuário|
|**Pré-Requisitos:**| Participar de um servidor; Ter as [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para excluir [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto);|
|**Fluxo Principal**| Usuário abre Discord.<br/>Usuário seleciona o servidor o qual deseja editar.<br/>Usuário clica com o botão direito sobre o [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) a ser excluído. [FA01]<br/>Usuário seleciona a opção “Excluir canal”.[FE01]<br/>Na confirmação, o usuário clica no botão “Excluir canal”.<br/>O sistema exclui o canal.|
|**Fluxo Alternativo**|**FA01:**<br/>O usuário clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) de “[Editar canal](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#editar-canal)”.<br/>O usuário seleciona a opção “Excluir canal”.<br/>Na confirmação, o usuário seleciona “Sim”.<br/>O sistema exclui o canal.|
|**Fluxo de Exceção**|**FE01:**<br/>A opção excluir canal é mostrada a um usuário com [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão).<br/>O usuário seleciona “Excluir canal”.<br/>Um administrador retira a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) do usuário durante esse processo.<br/>Na confirmação, o usuário seleciona “Excluir canal”.<br/>O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) não é excluído.|
|**Pós-condições:**|O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) selecionado é excluído.|

## UC22 - Deixar servidor
|||
|--|--|
|**Descrição:**| Esse caso de uso permite ao usuário deixar um servidor do qual faça parte.|
|**Ator(es):**| Usuário|
|**Pré-Requisitos:**|Participar de um Servidor|
|**Fluxo Principal:**|Usuário abre o Discord;<br/>O Usuário clica com o botão direito sobre o servidor do qual deseja sair. [FA01][FE01]<br/>Usuário seleciona a opção “Sair do servidor”.<br/>Na confirmação, o usuário clica no botão “Sair do servidor”.<br/>O usuário é excluído do servidor.|
|**Fluxo Alternativo:**|**FA01:**<br/>O usuário clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) do servidor desejado.<br/>O usuário clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) de menu do servidor.<br/>O usuário seleciona a opção “Sair do servidor”.<br/>Na confirmação, o usuário seleciona “Sair do Servidor”.<br/>O usuário é excluído do servidor.|
|**Fluxo de Exceção:**|**FE01:**<br/>A opção “Sair do servidor” é mostrada ao usuário.<br/>O usuário seleciona “Sair do servidor”.<br/>Outros [membros](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) deixam o servidor e o ator se torna o único [membro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#membro) ou o usuário torna-se o dono do Servidor.<br/>Na confirmação, o usuário seleciona “Sair do servidor”.<br/>O usuário não deixa o servidor.|
|**Pós-Condições:**|O usuário deixa o servidor|

## UC23 - Criar canal de voz
|||
|--|--|
|**Descrição:**| Esse caso de uso permite ao usuário criar um [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) em um servidor do qual faça parte.|
|**Ator(es):**| Usuário |
|**Pré-Requisitos:**|Participar de um Servidor; Ter as [permissões](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para criar [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz);
|**Fluxo Principal:**|Usuário abre Discord.<br/>Usuário seleciona o servidor o qual deseja editar.<br/>Usuário clica com o botão direito sobre o espaço de canais [FA01]<br/>Usuário seleciona a opção “Criar canal”.[FE01]<br/>O usuário insere o nome e seleciona [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz)<br/>Na confirmação, o usuário clica no botão “Criar canal”.<br/>O sistema cria o canal.|
|Fluxo Alternativo:|**FA01:**<br/>O usuário clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) de menu do servidor.<br/>O usuário seleciona a opção “Criar canal”.<br/>O usuário insere o nome e seleciona [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz)<br/>Na confirmação, o usuário clica no botão “Criar canal”.<br/>O sistema cria o canal.|
|**Fluxo de Exceção:**|**FE01:**<br/>A opção criar canal é mostrada a um usuário com [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão).<br/>O usuário seleciona “Criar canal”.<br/>Um administrador retira a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) do usuário durante esse processo.<br/>Na confirmação, o usuário seleciona “Criar canal”.<br/>O [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) não é criado.|
|**Pós-Condições:**|O [canal de voz](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-voz) é criado.|

## UC24 - Criar canal de texto
|||
|--|--|
|**Descrição:**| Esse caso de uso permite ao usuário criar um [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) em um servidor do qual faça parte.|
|**Ator(es):**| Usuário|
|**Pré-Requisitos:**| Participar de um Servidor; Ter as [permissões](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) para criar [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto);|
|**Fluxo Principal:**| Usuário abre Discord.<br/>Usuário seleciona o servidor o qual deseja editar.<br/>Usuário clica com o botão direito sobre o espaço de canais [FA01].<br/>Usuário seleciona a opção “Criar canal”.[FE01]<br/>O usuário insere o nome e seleciona [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto).<br/>Na confirmação, o usuário clica no botão “Criar canal”.<br/>O sistema cria o canal.|
|**Fluxo Alternativo:**|**FA01:**<br/>O usuário clica no [ícone](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#ícone) de menu do servidor.<br/>O usuário seleciona a opção “Criar canal”.<br/>O usuário insere o nome e seleciona [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto).<br/>Na confirmação, o usuário clica no botão “Criar canal”.<br/>O sistema cria o canal.|
|**Fluxo de Exceção:**|**FE01:**<br/>A opção criar canal é mostrada a um usuário com [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão).<br/>O usuário seleciona “Criar canal”.<br/>O usuário insere nome e escolhe [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto).<br/>Um administrador retira a [permissão](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#permissão) do usuário durante esse processo.<br/>Na confirmação, o usuário seleciona “Criar canal”.<br/>O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) não é criado.|
|**Pós-Condições:**|O [canal de texto](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#canal-de-texto) é criado.|


