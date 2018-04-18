## Histórico de Revisão

| Data | Responsável | Versão | Mudança realizada |
|:----:| ----------- |:------:| ----------------- |
| **17/04/18** | João Robson e Vinicius Ferreira | 0  | Versão inicial do documento |

# Folha de estilo

## Backend

Para realizar a análise estática do códgio e de folha de estilo, estão sendo utilizadas as ferramentas Flake8 e Pylint. As configurações do Flake8 no projeto estão default e apenas as configurações de análise do pylint foram alteradas. Essas alterações são mostradas a seguir.

## Configurações Pylint

As configurações do pylint usado no projeto se encontram no arquivo .pylintrc e são as seguintes:

* Erros desabilitados: missing-docstring, bad-continuation, indent-after-paren, indent-string, max-line-lengh, max-module-lines, too-few-public-methods, too-many-ancestors, no-member;
* Número máximo de retornos em um método: 2

## Frontend

Como o Frontend da aplicação está sendo feito utilizando a biblioteca ReactJS do JavaScript, o eslint foi configurado para realizar a análise de folha de estilo do código. As seguintes configurações de análise foram realizadas no arquivo .eslintrc.json:

* A indentação do código deve ser de 2 espaços;
* As string devem possuir aspas simples;
* Toda linha de código deve ser finalizada com o caractere ";".

## Referências Bibliográficas

[Documentação do Pylint](https://pylint.readthedocs.io/en/latest/)<br/>
[Documentação do Flake8](http://flake8.pycqa.org/en/latest/)<br/>
[Documentação do Eslint](https://eslint.org/)
