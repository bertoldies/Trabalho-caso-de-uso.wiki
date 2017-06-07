

## DESCRIÇÃO
Efetuar o cancelamento da enturmação do aluno

## ATORES
1. Secretaria

## PRÉ-CONDIÇÕES
1. [Enturmar Aluno](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Enturmar-Aluno)

## FLUXO PRINCIPAL

1. Usuário acessa a tela de enturmação
2. Sistema a seleção de turmas ( apenas do ano letivo atual)
3. Usuário seleciona turma desejada
4. Exibir alunos já enturmados 
5. Usuário seleciona consulta de alunos
6. Sistema exibe tela de consulta de alunos naquele curso
7. Usuário seleciona aluno(s) desejado e clica no botão cancelar
8. Validar (RN1)
9. Sistema mostra uma tela de confirmação
10. Confirmando o cancelamento sistema mostra um mensagem " Aluno cancelado"


## FLUXO ALTERNATIVOS
1.**Fluxo alternativo - passo 8**
    1.1 Se o aluno tiver pendencias financeiras o sistema mostrará uma mensagem " Aluno com pendencias financeiras"
    1.2 O usuário irá cancelar a ação.

## ESTRUTURA DE DADOS
**CANCELAR ENTURMAÇÃO**
1. [TURMA](Cadastro-Turma)
2. [ALUNO](Cadastro-Alunos)
3. FUNCIONÁRIO


## REGRAS DE NEGÓCIO
(RN1) Validar Pendências financeiras
1. Sistema não deve permitir Cancelamento de alunos que possuam debito financeiro
