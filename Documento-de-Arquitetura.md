# Documento de arquitetura

## Histórico de Revisão

| Data       | Responsável          |Versão   | Mudança realizada                                  |  
|------------|----------------------|---|--------------------------------------------------- |
|**16/04/18**|  Bruno Matias Casas, Carlos Aragon     | 0.1  |  primeira versão                     |  
-----

[1. Introdução](#1-introdução)<br>
[2. Representação da Arquitetura](#2-representação-da-arquitetura)<br>
[3. Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)<br>
[4. Visão de Casos de Uso](#4-visão-de-casos-de-uso)<br>
[5. Visão Lógica](#5-visão-lógica)<br>
[6. Visão de Implementação](#6-visão-de-implementação)
[7. Tamanho e Desempenho](#7-tamanho-e-desempenho)
[8. Qualidade](#8-qualidade)

-----
## 1. Introdução

## 1.1   Finalidade

Este documento utiliza uma série de percepções arquiteturais diferentes para ilustrar aspectos do sistema e com isso apresentar uma visão geral da arquitetura. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

## 1.2   Escopo

### 2. Representação da Arquitetura

O presente documento limita-se a fornecer uma visão estrutural segundo a arquitetura que será utilizada pelo sistema. Nele, poderão ser visualizados os seguintes tipos de visões estruturais: A visão de caso de Uso, de Lógica, de Processo, de Implantação e, finalmente, de Implementação.  Além disso, buscará descrever as camadas segundo sua contextualização dentro da estrutura arquitetural.

<p align="justify">A  arquitetura utilizada será o MTV, própria do Django e aderente ao MVC. De acordo com o Django Book, o Django segue o padrão MVC suficientemente para ser considerado um framework MVC. Além disso, utilizaremos o React.js, uma biblioteca JavaScript para construir interfaces, o que irá colaborar com a construção de componentes testáveis e conexos.
	Funcionamento do MTV:
O MTV separa o projeto estruturalmente em três partes:

- Model
- Template
- View  

![Arquitetura MVT](x)
<center> <strong>Imagem 1 - </strong> Diagrama do funcionamento do MTV </center>
<center> Fonte: Fundamentos de Django: Mini curso gratuito </center>

#### 2.1 Model

<p align="justify">As models do MVC e do MTV possuem responsabilidades equivalentes. Cada classe da Model se compara a uma tabela do banco de dados, enquanto as instâncias dessas classes, representam os registros dessas tabelas. Para adicionar valores ao banco, é necessário apenas defini-los nas variáveis correspondentes. Nesta camada se encontram especificações a respeito dos dados (como validar, acessar, comportamentos e as relações entre os dados).

#### 2.2 View

<p align="justify">Tendo como base a documentação do Django, a view descreve os dados que serão apresentados ao usuário. Não necessariamente a aparência dos dados, mas quais dados serão apresentados. A view descreve os dados que você (usuário) vê, não como você vê.
Dessa forma, no Django, uma "view" é a  função de callback do Python (retorno de chamada para uma URL em particular), que descreve quais dados serão apresentados (despache/renderização dos displays). Além de ser a camada que aplica as regras de negócios. Enfim, toda parte de controle.

#### 2.3 Template

<p align="justify">O template é um arquivo HTML mesclado com Django Template Language (Linguagem de Template do Django -  DTL). Essa camada tem como função retornar para o usuário a interface visual do programa, que poderá conter também linguagens focadas na apresentação do site para o usuário (javascript, css e afins).

### 3. Metas e Restrições de Arquitetura

### Suportabilidade

* O software será suportado pelos principais navegadores web, tais como Mozilla Firefox, Google Chrome,Opera e Microsoft Edge, nas suas versões devidamente atualizadas. 

### Usabilidade

* A usabilidade simples e intuitiva do software será garantida por meio de testes feitos utilizando  protótipos de alta e baixa fidelidade.

### Ferramentas de Desenvolvimento

* A linguagem utilizada na aplicação é o Python (versão 3) com a utilização do framework Django (versão  2.0.4).
* É utilizado para o front-end da aplicação a biblioteca React.js, de java script.
* Para configuração do ambiente de desenvolvimento é utilizado a ferramenta Docker.

### Confiabilidade

* A confiabilidade é assegurada pela cobertura de teste, mínima, de 90%.

## 4. Visão de Casos de Uso

### 4.1 Atores

### 4.1.1 Usuário

O usuário se caracteriza por uma individuo que possui um cadastro e está logado no sistema, alem de ter acesso a várias outras micro funcionalidades ele pode principalmente publicar projetos de sua própria autoria.

### 4.1.2 Administrador

O administrador possui acesso as funcionalidades inerentes do usuário, porem foca em gerenciar outros usuários 
e moderar comentários e publicações de projetos.

### 4.1.3 Visitante

O visitante se caracteriza pelo individuo que não possui cadastro e somente tem permissão para acessar a funcionalidades básicas do sistema como visualizar um projeto publicado.


### 4.2   Diagrama de caso de uso

<img src="https://github.com/CodeCollegeGroup/CodeCollege/wiki/images/UseCase_Diagram2.png" width=800></img>

| Caso de Uso | Descrição |
|:----:|---------|
| UC01:  |   |

### 5. Visão Lógica

<p align="justify">O sistema utiliza a base da arquitetura MTV e design responsivo, em que o site se adapta ao browser do usuário, ou seja, todos os tipos de usuários podem acessar os dados a partir do navegador. Os três  tipos de usuários, quando realizarem acesso ao site, terão contato com a view, que realizará uma requisição, executando as ações lógicas.

#### 5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

![Diagrama de Pacotes](x)
<center><strong>Imagem 4 - </strong> Diagrama de pacotes </center>

### 6. Visão de Implementação

### 7. Tamanho e Desempenho

<p align="justify">Por se tratar de uma plataforma web em que os objetivos principais são servir para a divulgação de projetos produzidos em universidades e que inicialmente não está prevista uma grande quantidade de acessos e nem processamento de um grande volume de dados, não será necessário ser muito exigente com relação ao hardware para a hospedagem da plataforma.
Com relação ao acesso, a arquitetura foi escolhida de forma que o sistema tenha mecanismos de armazenamento, navegação, busca e modificação de publicações de projetos eficientes.

### 8. Qualidade

<p align="justify">O uso da arquitetura MTV, que é necessária devido à utilização do framework Django, propõe uma maneira de organização das camadas da aplicação que as tornam mais independentes e torna o código mais compreensível e manutenível. Além de que é uma arquitetura com uma grande comunidade por trás dela tornando fácil a manutenção da aplicação, por ser algo bastante difundida e utilizada.




