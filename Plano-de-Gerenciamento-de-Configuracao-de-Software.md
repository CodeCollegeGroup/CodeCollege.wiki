 
## Histórico de Revisão

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 15/04/2018 | 1.0 | Criação do documento Plano de Gerenciamento de Configuração de Software | Daniel Marques, Francisco Wallacy |
| 18/04/2018 | 1.1 | Adicionado a ferramenta Telegram | Daniel Marques, Francisco Wallacy |

## 1. Introdução
O Plano de Gerenciamento de Configuração de Software do projeto Code College descreve a padronização de configuração e mudança que serão utilizados em todo o ciclo de vida do software. Na atividade, conterão a identificação da configuração, verificação da sua totalidade durante o projeto e controle das devidas mudanças.

### 1.1 Objetivo
O objetivo deste documento é criar um padrão a ser seguido por todos os membros da equipe com o intuito de garantir o maior controle do produto no decorrer do projeto. Para que assim, diminua problemas com configuração de ambientes usados no projeto.

## 2. Gerência de Configuração de Software

### 2.1 Responsabilidade

| Papel | Responsabilidade |
|:------:| ---------------- |
| Scrum Master | Responsável por assegurar que a equipe siga os valores e práticas de cada metodologia utilizada no ciclo do projeto, certificar que cada integrante está realizando suas devidas responsabilidade, validar mudanças no repositório, guiar a equipe nas reuniões, assegurar que a equipe não se comprometa excessivamente em cada Sprint, apoiar a equipe em usar plano de gerência de configuração. |
| Product Owner | Responsável por definir, priorizar e atualizar o backlog do produto, controlar as mudanças de requisitos do projeto e atualizar a equipe sobre as devidas mudanças.  |
| Tracker | Responsável por assegurar que a equipe de desenvolvimento está seguindo as medidas de qualidade de código e de teste, verificar e aceitar pull requests submetido pelos desenvolvedores. |
| Scrum Team | Responsável por desenvolver o projeto seguindo o backlog de cada sprint baseado no backlog do produto, comunicar o Scrum Master sobre o andamento e dificuldades encontradas de cada sprint.  |

* obs: Baseado na metodologia utilizada, a cada sprint, cuja duração é de uma semana, os papéis serão redistribuídos entre a equipe de desenvolvimento.

### 2.2 Ferramentas

| Ferramenta | Versão | Descrição |
| ---------- |:------:| --------- |
| Drive | -- | Serviço de armazenamento e sincronização de arquivos que foi apresentado pela Google.  
| Django | 1.11.11-1 | Framework web python moderno cujas filosofias de design destacam-se o “DRY(Don’t repeat yourself)” e “Explícito é melhor que implícito”.  |
| Docker | 1:18.03.0-1 | Plataforma de criação e administração de ambientes isolados que utiliza bibliotecas do kernel. |
| Git | 2.17.0 | Sistema de controle de versão e gerenciamento de código. |
| GitHub | -- | Plataforma de hospedagem de código-fonte com versionamento usando o Git. |
| Hangout | -- | Plataforma de mensagens instantâneas e chat de vídeo desenvolvido pelo Google. |
| Heroku | -- | Plataforma de implantação de aplicativos Web, suportando várias linguagens como Ruby, Java, PHP, Python e entre outras |
| React | -- | Biblioteca JavaScript para a criação de interfaces de usuário. |
| Slack | -- | É uma ferramenta de colaboração de equipes que fornece soluções de comunicação. |
| Python | 3.6.4-2 | Linguagem de programação multiparadigma. É a linguagem que estrutura o framework django. |
| Telegram | 4.8.6 | serviço de mensagens instantâneas baseado na nuvem.  
| TravisCl | -- | Plataforma serviço de integração contínua que verifica cada entrega com testes para detectar erros. |
| ZenHub | 2.37.27 | O Zenhub é uma extensão para navegadores que adiciona robustas ferramentas de gerenciamento diretamente na interface do GitHub. |

| Ferramenta | Utilização |
| ---------- | ---------- |
| Drive | Compartilhamento e desenvolvimento de artefatos do projeto. |
| Django | Framework que dará suporte ao backend do projeto. |
| Docker | Promover o uso de um ambiente comum para todos, com as mesmas versões. |
| Git | Versionamento de código. |
| GitHub | Plataforma que será disposto o código-fonte do projeto. |
| Hangout | Comunicação entre os integrantes, tanto para reuniões,  |
| Heroku | O deploy do projeto será feito por meio dessa ferramenta. |
| React | O desenvolvimento do front-end do projeto será feito por meio dessa tecnologia. |
| Slack | Será a principal ferramenta utilizada pela equipe com o propósito de notificar a equipe sobre a build do projeto. |
| Python | Linguagem que servirá como base para o framework Django no backend do projeto. |
| Telegram | Serviço de comunicação que será utilizada para conversas rápidas entre os integrantes. |
| TravisCl | Verificar cada entrega na branch _development_ e na _master_. |
| ZenHub | O ZenHub será usado para organizar o kanban do projeto no GitHub. |

### 3. Políticas

#### 3.1 Identificação dos documentos
Cada artefato deverá possuir nome completo sem abreviações. Exceto os artefatos de Casos de Uso, que deverão ser escritos da seguinte forma: `UC<número do caso de uso> - <nome do caso de uso>`.

#### 3.2 Localização dos Artefatos
Todos os artefatos do projeto CodeCollege serão dispostos nesta [wiki](https://github.com/CodeCollegeGroup/CodeCollege/wiki). Inclusive o repositório de frontend do software terá sua documentação localizada na [wiki](https://github.com/CodeCollegeGroup/CodeCollege/wiki) deste repositório. O desenvolvimento dos artefatos poderá ser feita no Google Drive do projeto.

#### 3.3 Versão dos Artefatos
O versionamento dos artefatos será feito por tabela de Histórico de Versão no próprio documento. Os artefatos podem ser desenvolvidos na ferramenta Google Drive, ou diretamente na wiki deste GitHub.

#### 3.4 Repositórios do projeto
O projeto possuirá dois repositórios. Os repositórios **CodeCollege** e **CodeCollegeJS**. 
*  CodeCollege: Este repositório fará o papel de hospedar a parte do projeto relativa ao desenvolvimento back-end. Além disso será por meio desse repositório que o acesso à [wiki](https://github.com/CodeCollegeGroup/CodeCollege/wiki) será feito.
* CodeCollegeJS: Este repositório fará o papel de hospedar a parte do projeto relativa ao desenvolvimento front-end.

##### 3.4.1 Branches
Tanto o repositório **CodeCollege** e **CodeCollegeJS** terá a mesma política para branches. Sendo elas:
*  Haverá sempre duas branches principais: a _master_ e a _development_.
* A branch _master_ será a versão entregável do projeto.
* A branch _development_ será criada a partir da _master_.
* Para incrementar a _master_ deverá ser dado o pull request da _development_.
* Para cada história a ser implementada será criada uma nova branch a partir da _development_.
* O nome das branches que serão implementadas através da _development_ deverá ter esse formato: `uc<número do caso de uso>-<nome do caso de uso>`. Sendo que o nome deve ser todo em minúsculo.
* O incremento das branches de desenvolvimento para _development_ será feita por meio do pull request.

##### 3.5 Política de Commits

Os commits devem representar uma alteração significativa dentro do projeto. Na mensagem deverá estar contido o que foi feito de forma resumida, no infinitivo e em inglês. Além disso, em cada commit deverá estar contido também a identificação da issue que o commit que representa. Segue o modelo:

#<sigla-do-tipo-da-issue><número-da-issue> - <descrição-do-commit.>.

Exemplo: “#US14 - Add Comment Model.”

Para os casos onde a alteração for resultado da prática de *pair programming*, o segundo autor deverá ser adicionado ao corpo do commit por meio da funcionalidade [*Co-authoured-by*](https://help.github.com/articles/creating-a-commit-with-multiple-authors/).

#### 3.6 Política de aprovação de mudanças

#### 3.7 Política de uso de Issues

As issues serão utilizadas para realizar o mapeamento das _user stories_. Como foi definido que cada commit deverá possuir o número da issue relacionada, será possível então rastrear cada commit até a sua respectiva _user story_.

## 4. Deploy

O deploy será feito por meio da integração do travis CI ao heroku. Assim que uma nova build for gerada junta a branch _Master_ o travis irá assegurar que essa nova versão siga para a produção junto ao heroku.



