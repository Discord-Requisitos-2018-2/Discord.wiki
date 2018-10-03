## Histórico de Versão
| Responsável | Data | Descrição | Versão |
|--|--|--|--|
| Caio Oliveira | 03/10/2018 | Criação do documento | 0.1 |
| Byron Kamal e Igor Veludo | 03/10/2018 | Adição UC01 até UC05 | 0.2 |

# Especificação dos Casos de Uso

## UC01 - Fazer Login
**Descrição:** Autenticar o usuário e permitir seu acesso ao Discord <br/>
**Ator(es):** Usuário e Discord <br/>
**Pré-Requisitos:** Possuir cadastro no Discord e não estar logado.
  
**Fluxo Principal**
1. Usuário abre o Discord.
2. O Discord exibe uma tela de login.
3. Usuário insere email.
4. Usuário insere senha. **[FA01]**
5. Usuário clica em "Entrar" para acessar o Discord. 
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
|Senha|Mínimo 8 caracteres|Sim|A senha deve ser igual a senha fornecida no cadastro|


## UC02 - Cadastrar Usuário
**Descrição:** Este caso de uso permite ao usuário se cadastrar na aplicação.

**Ator principal:** Usuário que ainda não possui cadastro.

**Pré-requisitos:** O usuário deve ter acesso à internet. 

**Fluxo principal**

O usuário acessa o Discord
2. O Discord disponibiliza uma tela com os campos que precisam ser inseridos.
3. O usuário preenche os campos com as informações necessárias. 
4. O usuário clica em “Continuar”.
5. O usuário é direcionado para a tela inicial do Discord.
6. O usuário recebe um email com um link de confirmação de cadastro.
7. O usuário clica no link e é redirecionado para a uma tela de confirmação.

**Fluxo de exceção** 
**FE01:** Dados inválidos 
1. O usuário seleciona a opção de cadastrar. 
2. O sistema disponibiliza uma tela com os campos que precisam ser inseridos.
3. O usuário preenche os campos com as informações necessárias. 
4. O usuário clica em “Continuar”.
5. O sistema identifica campos preenchidos incorretamente.
6. O sistema retorna ao passo 2 do fluxo principal.
7. O sistema indica os campos que foram preenchidos incorretamente

**Pós condições:** O usuário foi cadastrado com sucesso.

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
1. Usuário Bloqueado
2 .Usuário deseja enviar a mensagem a um outro usuário.
3. Usuário não consegue enviar a mensagem para pessoas bloqueadas. 	

**Pós-condições:** A mensagem é enviada.

## UC04- Fixar Mensagens
**Descrição:** Fixar mensagens relevantes.<br/>
**Ator(es):** Usuário<br/>
**Pré-Requisitos:** Ter enviado ou recebido mensagem de texto no chat do servidor.

**Fluxo Principal**
1. Usuário entra na tela inicial do Discord.
2. Usuário entra em um chat de texto.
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
**Descrição:** Buscar amigos na lista de amigos.
**Ator(es):** Usuário
**Pré-Requisitos:** Possuir amigos adicionados ao Discord.
**Fluxo Principal**
1.Usuário entra no Discord.
2.Usuário clica no campo de pesquisar amigo.
3.A pesquisa retorna o usuário pesquisado. 	

**Fluxo Alternativo**
**FA01:** 
1. Procurar amigos pelo campo de pesquisar usuários
2. Usuário clica no campo de pesquisa de usuários.
3. Usuário procura seu amigo pelo campo de usuários.

**Fluxo de Exceção**<br/>
**FE01:** Usuário Bloqueado
1. Usuário clica no campo de pesquisa de usuários.
2. Usuário digita o nome do seu amigo.
3. Nenhum resultado da pesquisa é retornado.

**FE02:** Usuário Excluído
1. Usuário digita o nome do amigo excluído no campo de pesquisa de amigos
2. Nenhum resultado é retornado.

**FE03:** Usuário Deletou a Conta
1. Usuário digita o nome do amigo no campo de pesquisa de amigos
2. Nenhum resultado é retornado. 	

**Pós-condições:** Amigo encontrado na busca.


