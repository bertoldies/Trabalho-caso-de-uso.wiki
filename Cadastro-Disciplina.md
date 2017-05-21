# **CADASTRO DE PROFESSOR**

## DESCRIÇÃO
Criar um cadastro do professor com seus dados de identificação
## ATORES
1. Secretaria

## PRÉ-CONDIÇÕES
1. Necessário ter formação acadêmica

## FLUXO PRINCIPAL
1. O usuário efetua seu login de acesso
2. Acessar o modulo de cadastros >> cadastro de professor
3. Clicar no botão incluir
4. Será apresentado ao usuário um tela onde será necessário preencher os seguintes dados: NOME, CPF, ENDEREÇO, DATA DE NASCIMENTO,TELEFONE, FORMAÇÃO, DEPARTAMENTO}
5. O usuário deve clicar em SALVAR, após preencher todos os campos
6. O sistema irá validar as informações de acordo com as regras: RN1, RN2 e RN3
7. Sistema exibe uma mensagem " Cadastro efetuado com sucesso"
8. Com o cadastro efetuado o sistema gera um CÓDIGO automático para o professor

## FLUXO ALTERNATIVOS
1.**CPF em duplicidade**
    1.1 Sistema valida a regra de negócio RN1
    1.2 Sistema mostra uma mensagem informando a duplicidade e encaminha o usuário para o cadastro já existente
2.**Campos Obrigatórios**
    3.1 Sistema valida a regra de negócio RN3
    3.2 Sistema valida se os campos obrigatórios estão preenchidos e não efetua o cadastro até serem validados

## ESTRUTURA DE DADOS
**PROFESSOR**
1. NOME
2. CPF
3. ENDEREÇO
4. FORMAÇÃO
5. DEPARTAMENTO
6. TELEFONE

## REGRAS DE NEGÓCIO
(RN1) Validar CPF do professor
1. O sistema não permitirá cadastro de CPF em duplicidade

(RN2) Validar campos Obrigatórios
1. O sistema só permitirá o cadastro com os campos obrigatórios preenchidos: NOME, CPF, DEPARTAMENTO.

