# **CADASTRO DE TURMA**

## DESCRIÇÃO
Criar um cadastro das turmas com suas identificações 

## ATORES
1. Secretaria

## PRÉ-CONDIÇÕES
1. Ter alunos matriculados no curso

## FLUXO PRINCIPAL
1. O usuário efetua seu login de acesso
2. Acessar o modulo de cadastros >> cadastro de turmas
3. Clicar no botão incluir
4. Será apresentado ao usuário um tela onde será necessário preencher os seguintes dados: CÓDIGO DA TURMA, CURSO, PROFESSORES, DEPARTAMENTO, DESCRIÇÃO, ANO, LETIVO DISCIPLINAS E ALUNOS.
5. O usuário deve clicar em SALVAR, após preencher todos os campos
6. O sistema irá validar as informações de acordo com as regras: RN1 e RN2.
7. Sistema exibe uma mensagem " Cadastro efetuado com sucesso"
8. Com o cadastro efetuado o sistema gera uma lista de chamada para cada professor.

## FLUXO ALTERNATIVOS
1.**Código da turma em duplicidade**
    1.1 Sistema valida a regra de negócio RN1
    1.2 Sistema mostra uma mensagem informando a duplicidade e é necessário inserir um novo código

2.**Campos Obrigatórios**
    3.1 Sistema valida a regra de negócio RN2
    3.2 Sistema valida se os campos obrigatórios estão preenchidos e não efetua o cadastro até serem validados

## ESTRUTURA DE DADOS
**TURMA**
1. CÓDIGO DA TURMA
2. CURSO
3. PROFESSORES
4. DEPARTAMENTO
5. DESCRIÇÃO
6. DISCIPLINAS
7. ALUNOS
8. ANO LETIVO

## REGRAS DE NEGÓCIO
(RN1) Validar código da turma, verificar duplicidade
1. O sistema não permitirá cadastro do código da turma em duplicidade

(RN2) Validar campos Obrigatórios
1. O sistema só permitirá o cadastro com os campos obrigatórios preenchidos: CÓDIGO DA TURMA, CURSO, PELO MENOS UM ALUNO.

