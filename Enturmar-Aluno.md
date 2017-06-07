

## DESCRIÇÃO
Efetuar a inclusão de um aluno em uma turma

## ATORES
1. Secretaria

## PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Alunos)
2. [Cadastrar Turma](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Turma).

## FLUXO PRINCIPAL

1. Usuário acessa a tela de enturmação
2. Sistema a seleção de turmas ( apenas do ano letivo atual)
3. Usuário seleciona turma desejada
4. Exibir alunos já enturmados se houver
5. Usuário seleciona consulta de alunos
6. Sistema exibe tela de consulta de alunos naquele curso
7. Usuário seleciona aluno(s) a serem enturmados e clica no botão enturmar
8. Validar (RN1)
9. Validar (RN2)
10. Validar (RN3)
11. Sistema fecha tela de consulta
12. Sistema vai atualizar tela de enturmação
13. Sistema atualiza total de alunos matriculados

## FLUXO ALTERNATIVOS
1.**Fluxo alternativo - passo 8**
    1.1 Usuário seleciona mais aluno que é permitido no cadastro de turma
    1.2 Sistema exibe mensagem " Limite Ultrapassado"
    1.3 Sistema NÃO efetua a enturmação

2.**Fluxo alternativo - passo 9**
    2.1 Mostrará uma mensagem " Aluno com débito na Biblioteca"
    2.2 Usuário deverá cancelar a ação
    
3.**Fluxo alternativo - passo 9**
    3.1 Mostrará uma mensagem " Aluno com débito financeiro"
    3.2 Usuário deverá cancelar a ação

## ESTRUTURA DE DADOS
**ENTURMAÇÃO**
1. [TURMA](Cadastro-Turma)
2. [ALUNO](Cadastro-Alunos)
3. DATA
4. FUNCIONÁRIO


## REGRAS DE NEGÓCIO
(RN1) Validar limite de alunos por turma,
1. Sistema deve consultar o limite de alunos por turma
2. Se o limite for ultrapassado , não permitir enturmação

(RN2) Validar dependências da biblioteca
1. Sistema não deve permitir enturmação de alunos que possuam debito na biblioteca

(RN3) Validar dependências financeiras
1. Sistema não deve permitir enturmação de alunos que possuam debito financeiro
