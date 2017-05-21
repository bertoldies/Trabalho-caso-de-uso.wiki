# **CADASTRO DE DISCIPLINA**

## DESCRIÇÃO
Criar um cadastro das disciplinas com as suas características 
## ATORES
1. Secretaria

## PRÉ-CONDIÇÕES
1. Estar na grade curricular de algum curso

## FLUXO PRINCIPAL
1. O usuário efetua seu login de acesso
2. Acessar o modulo de cadastros >> cadastro de disciplinas
3. Clicar no botão incluir
4. Será apresentado ao usuário um tela onde será necessário preencher os seguintes dados: NOME, CURSOS, PROFESSORES, DEPARTAMENTO, DESCRIÇÃO.
5. O usuário deve clicar em SALVAR, após preencher todos os campos
6. O sistema irá validar as informações de acordo com as regras: RN1 e RN2.
7. Sistema exibe uma mensagem " Cadastro efetuado com sucesso"
8. Com o cadastro efetuado o sistema gera um CÓDIGO automático para a disciplina.

## FLUXO ALTERNATIVOS
1.**Nome em duplicidade**
    1.1 Sistema valida a regra de negócio RN1
    1.2 Sistema mostra uma mensagem informando a duplicidade e encaminha o usuário para o cadastro já existente

2.**Campos Obrigatórios**
    3.1 Sistema valida a regra de negócio RN2
    3.2 Sistema valida se os campos obrigatórios estão preenchidos e não efetua o cadastro até serem validados

## ESTRUTURA DE DADOS
**DISCIPLINA**
1. NOME
2. CURSOS
3. PROFESSORES
4. DEPARTAMENTO
5. DESCRIÇÃO

## REGRAS DE NEGÓCIO
(RN1) Validar nome da disciplina, verificar duplicidade
1. O sistema não permitirá cadastro a disciplina em duplicidade

(RN2) Validar campos Obrigatórios
1. O sistema só permitirá o cadastro com os campos obrigatórios preenchidos: NOME, DEPARTAMENTO.

