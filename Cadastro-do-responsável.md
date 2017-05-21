# **CADASTRO DO RESPONSÁVEL**

## DESCRIÇÃO
Criar um cadastro do responsável pelo aluno com suas identificações 
## ATORES
1. Secretaria

## PRÉ-CONDIÇÕES
1. Ser legalmente responsável pelo Aluno menor de idade

## FLUXO PRINCIPAL
1. O usuário efetua seu login de acesso
2. Acessar o modulo de cadastros >> cadastro do responsável
3. Clicar no botão incluir
4. Será apresentado ao usuário um tela onde será necessário preencher os seguintes dados: NOME, CPF, ALUNO, ENDEREÇO, TELEFONE.
5. O usuário deve clicar em SALVAR, após preencher todos os campos
6. O sistema irá validar as informações de acordo com as regras: RN1 e RN2.
7. Sistema exibe uma mensagem " Cadastro efetuado com sucesso"
8. Com o cadastro efetuado o sistema vincula o número de matricula do aluno no cadastro e gera um CÓDIGO automático ao cadastro.

## FLUXO ALTERNATIVOS
1.**CPF em duplicidade para o mesmo aluno**
    1.1 Sistema valida a regra de negócio RN1
    1.2 Sistema mostra uma mensagem informando a duplicidade e verifica se o cadastro é responsável pelo mesmo aluno, caso seja um aluno diferente, o usuário precisará atribuidor somente o código cadastro ao novo aluno.

2.**Campos Obrigatórios**
    3.1 Sistema valida a regra de negócio RN2
    3.2 Sistema valida se os campos obrigatórios estão preenchidos e não efetua o cadastro até serem validados

## ESTRUTURA DE DADOS
**RESPONSÁVEL**
1. NOME
2. CPF
3. ENDEREÇO
4. TELEFONE
5. ALUNO

## REGRAS DE NEGÓCIO
(RN1) Validar CPF e ALUNO, verificar duplicidade
1. O sistema não permitirá cadastro de um responsável para o mesmo aluno em duplicidade

(RN2) Validar campos Obrigatórios
1. O sistema só permitirá o cadastro com os campos obrigatórios preenchidos: NOME, CPF, ALUNO.

