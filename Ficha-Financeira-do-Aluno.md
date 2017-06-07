

## DESCRIÇÃO
Visualizar histórico financeiro do aluno

## ATORES
1. Secretaria
2. Financeiro
3. Aluno

## PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Alunos)
2. [Enturmação](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Enturmar-Aluno).

## FLUXO PRINCIPAL

1. Usuário acessa a tela de cadastro do aluno
1.1. Aluno faz login no portal da faculdade
2. Usuário seleciona a aba financeiro
3. Usuário seleciona a data de inicio e a data final da consulta
4. Sistema exibe o botão visualizar 
5. Validar (RN1)
6. Clicando no botão o sistema apresenta todo o histórico do aluno no período selecionado


## FLUXO ALTERNATIVOS
1. **Fluxo alternativo - passo 6**

1.1 Se a data selecionado não for valida com a data de enturmação, o sistema apresentará uma mensagem de erro e retornará para tela de seleção de datas.


## ESTRUTURA DE DADOS
**FICHA FINANCEIRA DO ALUNO**
1. [ENTURMAÇÃO](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Enturmar-Aluno)
2. [ALUNO](Cadastro-Alunos)
3. DATA
4. FUNCIONÁRIO

## REGRAS DE NEGÓCIO
(RN1) Validar data selecionada com data de enturmação
1. Sistema apresentará erro se a data de pesquisa não validar com data de enturmação

