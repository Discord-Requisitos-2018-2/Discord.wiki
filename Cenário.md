## Histórico de Versão
| Data | Autor | Descrição | Versão |
|--|--|--|--|
| 04/10/2018 | Byron Kamal | Criação do documento e adição de alguns cenários| 0.1 |
| 29/10/2018 | Matheus Rodrigues | Adição dos cenários: alterar avatar e alterar idioma| 0.2 |
| 09/11/2018 | Matheus Rodrigues | Adição dos cenários: Bloquear usuário, excluir conta e excluir mensagem| 0.3|
| 09/11/2018 | Matheus Rodrigues | Ajustando estrutura do documento| 0.4 |


## Sumário
1. [Introdução](#introdução)
2. [Cenários](#cenários)

# Introdução
A utilização da técnica de cenário leva em consideração aspectos de usabilidade e nele é descrito, em linguagem natural, as interações que ocorrem entre o sistema e o usuário em um determinado contexto com pré e pós condições, bem como definir uma parte comportamental do sistema. 

## Cenários
* [Adicionar amigo](#adicionar-amigo)
* [Adicionar bot](#adicionar-bot)
* [Alterar avatar](#alterar-avatar)
* [Alterar idioma](#alterar-idioma)
* [Bloquear usuário](#bloquear-usuário)
* [Criar servidor](#criar-servidor)
* [Excluir conta](#excluir-conta)
* [Excluir mensagem](#excluir-mensagem)
* [Interagir com bot](#interagir-com-bot)
* [Fazer login](#fazer-login)

**Obs: Cenários estão em ordem Alfabética**

## Adicionar amigo
| | |
| ------| ------|
|**Título**| Adicionar amigo|
|**Objetivo**| Convidar outro usuário para ser seu amigo no Discord.|
|**Contexto**|**Pré-condições**<br/> Ter acesso à internet<br/>Estar logado no Discord<br/><br/>**Pós-condições** <br/>Ter a solicitação de amizade aceita.
|**Atores**| Usuário<br/>Recursos <br/>Conta no Discord<br/>Internet<br/>
Episódios| Usuário entra na tela inicial do Discord;<br/>Usuário clica em “Adicionar amigo”;<br/>Usuário vai até o campo de buscar usuário;<br/>Usuário digita o nome de usuário e a Tag do usuário para qual a solicitação será enviada;<br/>Usuário envia solicitação de amizade;<br/>Usuário aguarda a resposta da solicitação.
|**Restrição**| Digitar corretamente os dados do amigo que será adicionado.
|**Exceção**| <ul><li>Perda de conexão por parte do usuário ou do Discord.</li><li>Solicitação de amizade negada.</li></ul>|

## Adicionar Bot
| | |
| ------| ------|
|**Título**| Adicionar Bot|
|**Objetivo**| Adicionar um bot no servidor.|
|**Contexto**|**Pré-condições** <br/>Ter acesso à internet;<br/>Estar logado no Discord;<br/>Estar em um servidor.<br/><br/>**Pós-condições**<br/>Bot adicionado com sucesso.|
|**Atores**| Usuário|
|**Recursos**| Internet<br/>Discord.|
|**Episódios**| Usuário acessa lista de bots;<br/>Usuário procura por bot (por nome ou categoria);<br/>Usuário clica no bot;<br/>Usuário convida bot para servidor;<br/>Usuário escolhe em qual servidor adicionará o bot.|
|**Restrição**| - |
|**Exceção**| Perda de conexão por parte do usuário ou do Discord durante o processo.|

## Alterar Avatar:

| | |
| ------| ------|
|**Título**| Alterar Avatar |
|**Objetivo**| Descrever a ação de alterar o avatar no Discord.|
|**Contexto**|**Pré-condições:** Estar logado no Discord.<br>**Pós-condições:** O avatar é alterado.|
|**Atores**| Usuário|
|**Recursos**| Dispositivo que possibilite a utilização do Discord e que esteja conectado à internet.|
|**Episódios**| <li>O usuário clica na opção "Configuração do usuário".</li><li>O usuário clica na opção “Editar”, que está na área "Minha conta".</li><li>O usuário clica na opção "Mudar avatar".</li><li>O usuário escolhe o arquivo.</li><li>O usuário clica em "Salvar".</li>|
|**Restrição**| - |
|**Exceção**| <li>A internet parar de funcionar no meio da ação.</li><li>O usuário fechar o aplicativo antes de terminar a ação.</li><li>O usuário não ter arquivo para submeter.</li>|

## Alterar idioma:

| | |
| ------| ------|
|**Título**| Alterar idioma|
|**Objetivo**| Descrever a ação de alterar o idioma no Discord.|
|**Contexto**|Desejo de alterar o idioma do Discord.<br>Usuário familiarizado ou deseja se familiarizar com um idioma especifico.|
|**Atores**| Usuário|
|**Recursos**| Dispositivo que possibilite a utilização do Discord e que esteja conectado à internet.|
|**Episódios**| <li>O usuário clica na opção "Configuração do usuário".</li><li>O usuário clica na opção “idioma”.</li><li>O usuário seleciona um idioma.</li>|
|**Restrição**| - |
|**Exceção**| <li>A internet parar de funcionar no meio da ação.</li><li>O usuário fechar o aplicativo antes de terminar a ação.</li>|

## Bloquear usuário
| | |
| ------| ------|
|**Título**| Bloquear usuário|
|**Objetivo**| Descrever a ação de bloquear um usuário no Discord.|
|**Contexto**| <li>Desejar bloquear um usuário.</li><li>Usuário incomodado com outro usuário.</li> |
|**Atores**| Usuário.|
|**Recursos**| Dispositivo que possibilite a utilização do Discord e que esteja conectado à internet.|
|**Episódios**| <li>O usuário deve fazer login.</li><li>O usuário clica com o botão diretito no perfil que deseja bloquear.</li><li>O usuário clica na opção "Bloquear".</li><li>O usuário confirma que deseja bloquear o perfil.</li>|
|**Exceção**| O usuário fechar o aplicativo antes de confirmar a ação|

## Criar servidor
| | |
| ------| ------|
|**Título**| Criar servidor|
|**Objetivo**| Ter acesso ao chat e chamada de voz com amigos.|
|**Contexto**|**Pré-condições**<br/> Ter acesso à internet<br/>Conta no Discord<br/><br/>**Pós-condições**<br/>Servidor criado.|
|**Atores**| Usuário e Discord|
|**Recursos**| Internet</br>Discord|
|**Episódios**|Usuário clica em “+” para adicionar um servidor;<br/>Usuário clica em “Criar Servidor” para adicionar as informações do servidor;<br/>Usuário digita um nome para servidor;<br/>Usuário escolhe a região do servidor;<br/>Usuário clica em “Criar”;<br/>Discord cria servidor.|
|**Exceção**|  Perda de conexão por parte do usuário ou do Discord durante o processo de criação do servidor.|

## Excluir conta
| | |
| ------| ------|
|**Título**| Excluir conta|
|**Objetivo**| Descrever a ação de excluir conta no Discord.|
|**Contexto**| Usuário deseja excluir sua conta |
|**Atores**| Usuário.|
|**Recursos**| Dispositivo que possibilite a utilização do Discord e que esteja conectado à internet.|
|**Episódios**| <li>O usuário clica na opção "Configuração do usuário".</li><li>O usuário clica na opção "Editar", que está na área "Minha conta".</li><li>O usuário clica na opção "Excluir conta".</li><li>O usuário confirma a exclusão da conta</li> |
|**Restição**| Não ser adminstrador de nem servidor |
|**Exceção**| O usuário fechar o aplicativo antes de confirmar a ação|

## Excluir mensagem
| | |
| ------| ------|
|**Título**| Excluir mensagem|
|**Objetivo**| Descrever a ação de excluir uma mensagem no Discord.|
|**Contexto**| Usuário deseja excluir uma mensagem |
|**Atores**| Usuário.|
|**Recursos**| Dispositivo que possibilite a utilização do Discord e que esteja conectado à internet.|
|**Episódios**| <li>O usuário entra no chat de text.</li><li>O usuário clica no ícone no canto superior diretiro da mensagem(três pontinhos).</li><li>O usuário clica na opção "Excluir".</li><li>O usuário confirma a exclusão.</li> |
|**Exceção**| O usuário fechar o aplicativo antes de confirmar a ação|

## Interagir com Bot
| | |
| ------| ------|
|**Objetivo**| Interação com Bot para conversar e/ou realização de atividades (Ex tocar música, tocar vídeo, etc).|
|**Contexto**|**Pré-condições** <br/>Ter acesso à internet;<br/>Estar logado no Discord;<br/>Estar em um servidor;<br/>Ter pelo menos um bot adicionado no servidor.<br/><br/>**Pós-condições**<br/>Usuário interagiu com o bot.|
|**Atores**|Usuário e Discord|
|**Recursos**| Internet;<br/>Discord;<br/>Servidor;<br/>Bot.|
|**Episódios**|Usuário entra no servidor;<br/>Se usuário não sabe comandos do bot, pesquisa por ajuda;<br/>Usuário inicia bot;<br/>Usuário usa comandos do bot para conversar e/ou realizar atividades.<br/>Discord retorna respostas ao comandos através do bot.|
|**Restrição**| Escrever corretamente os comandos do bot.|
|**Exceção**| Perda de conexão por parte do usuário ou do Discord durante o processo.<br/>Exclusão do bot por parte de outro usuário do servidor.|

## Fazer login
| | |
| ------| ------|
|**Título**| fazer login|
|**Objetivo**| Autenticar o usuário e permitir seu acesso ao Discord.|
|**Contexto**|**Pré-condições**<br/> Possuir cadastro no Discord<br/>Não estar logado<br/>Ter acesso à internet<br/><br/>**Pós-condições** <br/>Acessar com sucesso e ir para a página incial do Discord.|
|**Atores**| Usuário| 
|**Recursos**|Discord<br/>Internet<br/>Email<br/>Senha|
|**Episódios**| Usuário abre a aplicação.<br/>Usuário insere email.<br/>Usuário insere senha.<br/>Usuário clica em "Entrar" para acessar o Discord.|<br/>
|**Restrição**| Usuário inserir dados corretamente.|
|**Exceção**| Perda de conexão por parte do usuário ou do Discord.|