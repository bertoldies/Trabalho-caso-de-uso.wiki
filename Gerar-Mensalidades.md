

## DESCRIÇÃO
Gerar mensalidades do ano letivo do aluno

## ATORES
1. Secretaria

## PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Alunos)
2. [Cadastrar Turma](https://github.com/bertoldies/Trabalho-caso-de-uso/wiki/Cadastro-Turma).
3. [Enturmação](Enturmar-Aluno)

## FLUXO PRINCIPAL

1. Usuário acessa a tela de de cadastro do aluno
2. Usuário busca o aluno desejada
4. Sistema exibir cadastro do aluno
5. Usuário clica na aba financeiro
6. Na aba financeiro exite a opção mensalidades, usuário clica nessa opção
7. Validar (RN1)
8. O sistema irá gerar a todos os boletos do ano letivo do aluno
9. Sistema irá abrir um janela com as opções " enviar por e-mail" e " imprimir"
10. Usuário escolhe a opção desejado e executa


## FLUXO ALTERNATIVOS
1.**Fluxo alternativo - passo 7**

    1.1 Se o aluno tiver débito financeiros será necessário permissão da gerencia para emitir boletos atrasados atualizados

## ESTRUTURA DE DADOS
**GERAR MENSALIDADES**
1. [ENTURMAÇÃO](Enturmar-Aluno)
2. [ALUNO](Cadastro-Alunos)
3. DATA
4. FUNCIONÁRIO


## REGRAS DE NEGÓCIO
(RN1) Validar dependências financeiras
1. Sistema não irá gerar as mensalidades dos alunos que possuam debito financeiro
