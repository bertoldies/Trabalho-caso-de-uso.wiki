

## DESCRIÇÃO
Imprimir boleto de mensalidade do aluno

## ATORES
1. Secretaria
2. Financeiro

## PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Alunos)
2. [Enturmação](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Enturmar-Aluno).

## FLUXO PRINCIPAL

1. Usuário acessa a tela de cadastro do aluno
2. Usuário seleciona a aba financeiro
3. Usuário seleciona o mês desejado
4. Sistema exibe a opção de "visualizar" ou "imprimir"
5. Usuário seleciona imprimir
6. Sistema envia a impressão para impressora configurada

## FLUXO ALTERNATIVOS
1. Se o boleto selecionado estiver em atraso, o sistema calcula automaticamente o juros


## ESTRUTURA DE DADOS
**IMPRIMI BOLETO**
1. [ENTURMAÇÃO](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Enturmar-Aluno)
2. [ALUNO](Cadastro-Alunos)
3. DATA
4. FUNCIONÁRIO

