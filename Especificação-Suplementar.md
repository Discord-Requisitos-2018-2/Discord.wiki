Data|Autor(es)|Descrição|Versão
|-|-|-|-|
|10/10/2018| Igor Aragão, Mateus Rodrigues, Igor Veludo, William Almeida, Byron Kamal, João Pedro Mota, Miguel Alves | Iniciando a elaboração do documento |0.1|
|10/10/2018 | Miguel Alves | Confiabilidade | 0.2 |
|10/10/2018 | Igor Veludo e William Almeida | Desempenho | 0.3 |
|10/10/2018 | Igor Aragão, Matheus Rodrigues e Caio Oliveira | Suportabilidade | 0.4 |
|10/10/2018| Byron Kamal e João Pedro Mota| Usabilidade | 0.5 |
|19/11/2018| Miguel Alves| Adição de introdução, objetivo, metodologia, resultado, conclusão| 1.0|

1. [Introdução](#1introdução)
2. [Objetivo](#2objetivo)
3. [Metodologia](#3metodologia)
4. [Módulos](#4módulos)<br>
  4.1 [Usabilidade](#usabilidade)<br>
  4.2 [Confiabilidade](#confiabilidade)<br>
  4.3 [Desempenho](#desempenho)<br>
  4.4 [Suportabilidade](#suportabilidade)<br>
5. [Resultado](#5resultado)
6. [Conclusão](#6conclusão)


## 1.Introdução
Este documento procura identificar principalmente os requisitos não funcionais, estes não tratados na especificação de caso de uso, entre outros requisitos dentro do domínio de atuação do Discord. Com isso busca-se uma ampliação da visão para que não seja focada simplesmente em funcionalidades (requisitos funcionais), mas também pelo que ocorre colaborativamente para sucesso da aplicação.
### Escopo
O Discord é uma aplicação de voz que foi projetado principalmente para comunidade de jogos para que os seus [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) possam comunicar-se com os seus amigos enquanto jogam.

## 2.Objetivo
Procura-se definir requisitos que não foram tratados no documento de Especificação de caso de uso, para que através da união dos dois possa se ter uma visão mais abrangente do Discord e seu contexto.

## 3.Metodologia
O grupo se reuniu a fim de definir quais as áreas nas quais esses requisitos poderiam estar inseridos dentro do domínio do Discord. Uma vez que as áreas foram definidas, o grupo se dividiu (em sua maior parte) em duplas ou trios e cada módulo foi levantado por um desses grupos menores. Utilizamos a ferramenta HackMD para que fosse possível escrevermos o documento ao mesmo tempo em markdown. 

## 4.Módulos
### Usabilidade
A aplicação deve se importar com sua usabilidade, que é a facilidade com a qual um [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) consegue realizar e se familiarizar cada tarefa e fluxo no aplicativo. Ele deve conseguir entender os fluxos, no mínimo o básico, e memorizá-los.

#### Requisito de Usabilidade 1 
Com o foco na utilização para comunicações em jogos digitais, é de grande importância que a integração com os jogos instalados seja de forma fácil e intuitiva, atraindo a comunidade gamer. 

#### Requisito de Usabilidade 2
Para que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) se sinta mais confortável durante a utilização do Discord, as transmissões tanto de status quanto notas de atualização são feitas de forma informal, deixando tudo de forma mais fácil e engraçada.

#### Requisito de Usabilidade 3
Na versão web, o sistema deve permitir que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) use parcialmente as funcionalidades, sem a necessidade um [cadastro](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#cadastrar) prévio.

#### Requisito de Usabilidade 4
O sistema deve ser intuitivo, isto é, deve apresentar informações ou símbolos evidentes para que assim o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) tenha facilidade e simplicidade ao utilizar as funcionalidades do sistema.

### Confiabilidade
O sistema deve deixar o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) mais confortável ao utilizá-lo, evitando preocupações com segurança de suas informações. Para isso, as informações pessoais adicionadas pelos [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não devem ser utilizadas sem autorização desse mesmo [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário). 

#### Requisito de Confiabilidade 1
O sistema deve proporcionar maior segurança nas conexões protegendo de ataques DDOS e o endereço IP.

#### Requisito de Confiabilidade 2
O sistema pode ter acesso às informações de uso que o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) escolher disponibilizar (fora informações essenciais, como participação em [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor).

#### Requisito de Confiabilidade 3
Com a permissão do [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário), o sistema pode ter acesso às informações de estatísticas de uso.

#### Requisito de Confiabilidade 4
As informações utilizadas para se adquirir o pacote Nitro, referentes à compra, devem ser protegidas e não divulgadas de nenhuma forma.

#### Requisito de Confiabilidade 5
O sistema deve apresentar a menor quantidade possível de bugs ou falhas, minimizando possíveis erros, falhas ou interrupções.

### Desempenho
O sistema deve ser o mais otimizado possível para rodar de forma mais veloz em qualquer dispositivo.

#### Requisito de Desempenho 1
O sistema deve proporcionar qualidade de vídeo (ao menos 480p) no compartilhamento de telas e uma quantidade mínima de taxa de bits(ao menos 64 kbps) nas conversas para que os [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) tenham uma boa experiência.

#### Requisito de Desempenho 2
O sistema deve proporcionar baixa latência(no máximo 250 ms de tempo de resposta com o [servidor](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#servidor)) nas conversas de voz e vídeo para o [usuário](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) não experienciar problemas com atraso na comunicação.

### Suportabilidade
O sistema deve ter suporte nas plataformas de maior utilidade, tendo em vista o escopo. Sendo assim, os sistemas suportados são Android, iOS, Windows, macOS e Linux. Tendo também compatibilidade para navegadores Web.

#### Requisito de Suportabilidade 1
O método de desenvolvimento do software deve ser planejado de forma que o mesmo possa ser construído para todas plataformas desejadas.

#### Requisito de Suportabilidade 2
A equipe do Discord deve oferecer suporte técnico para os [usuários](https://github.com/Discord-Requisitos-2018-2/Discord/wiki/Léxico#usuário) que utilizem o software nas plataformas suportadas.

## 5.Resultados
Ao final, foram definidos 4 módulos principais sobre o Discord e cada um gerou seus próprios requisitos específicos. 
Foram elas:
|--|
|Usabilidade|
|Confiabilidade|
|Desempenho|
|Suportabilidade|
## 6.Conclusão
Pudemos perceber que os requisitos não funcionais, apesar de muitas vezes não serem citados, são muito importantes. Contemplam contextos específicos e na verdade possuem grande impacto no sucesso e funcionamento de uma aplicação. Aqui, com a especificação suplementar, pudemos ver como o Discord é impactado por eles e sua relevância dentro do domínio. Especificação se mostra um documento de fato necessário.