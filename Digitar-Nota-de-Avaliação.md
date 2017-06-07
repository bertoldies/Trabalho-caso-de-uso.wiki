

## DESCRIÇÃO
Digitar nota de avaliações no diário

## ATORES
1. Professores

## PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Alunos)
2. [Cadastrar Turma](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Turma).
3. [Cadastrar Professores](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Professores)
4. [Enturmação](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Enturmar-Aluno)

## FLUXO PRINCIPAL

1. Usuário acessa a a pagina web da faculdade
2. Usuário faz o login
3. Usuário seleciona turma desejada
4. Sistema irá exibir alunos enturmados 
5. Usuário seleciona o aluno
6. Sistema exibe tela de perfil do aluno
7. Usuário clica no botão inserir notas
8. Usuário adiciona as notas do aluno
9. Validar (RN1)
10. Usuário clica no botão salvar
11. Sistema mostra uma mensagem " alteração efetuada com sucesso"

## FLUXO ALTERNATIVOS
1.**Fluxo alternativo - passo 9**
    1.1 Se a nota for diferente da regra de negócio, o sistema não deixará proceguir
    
## ESTRUTURA DE DADOS
**DIGITAR NOTA DE AVALIAÇÃO**
1. [TURMA](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Turma)
2. [ALUNO](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Alunos)
3. [ENTURMAÇÃO](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Enturmar-Aluno)
4. [PROFESSOR](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Professores)

## REGRAS DE NEGÓCIO
(RN1) Validar nota do aluno
1. A nota dos alunos devem ser 0 >= nota <= 10.
