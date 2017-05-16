#CADASTRO DE ALUNO

### DESCRIÇÃO
{Criar um cadastro do aluno com seus dados de identificação}
### ATORES
1. {Secretaria}

### PRÉ-CONDIÇÕES
1. {Cadastrar o aluno}

### FLUXO PRINCIPAL
1. {O usuário efetua seu login de acesso}
2. {Acessar o modulo de cadastros >> cadastro de aluno}
3. {Clicar no botão incluir}
4. {Será apresentado ao usuário um tela onde será necessário preencher os seguintes dados: NOME, CPF, ENDEREÇO, DATA DE NASCIMENTO,RESPONSÁVEL, TELEFONE}
5. {O usuário deve clicar em SALVAR, após preencher todos os campos}
6. {O sistema irá validar as informações de acordo com as regras: RN1, RN2 e RN3}
7. {Sistema exibe uma mensagem " Cadastro efetuado com sucesso"
8. {Com o cadastro efetuado o sistema gera um numero de matricula automático para o aluno}

### FLUXO ALTERNATIVOS
1.**{CPF em duplicidade}**
    1.1 {Sistema valida a regra de negócio RN1}
    1.2 {Sistema mostra uma mensagem informando a duplicidade e encaminha o usuário para o cadastro já existente}
2.**{Aluno menor de idade}**
    2.1 {Sistema valida a regra de negócio RN2}
    2.2 {Sistema valida a idade do aluno e transforma o campo RESPONSÁVEL em obrigatório}
3.**{Campos Obrigatórios}**
    3.1 {Sistema valida a regra de negócio RN3}
    3.2 {Sistema valida se os campos obrigatórios estão preenchidos e não efetua o cadastro até serem validados}

### ESTRUTURA DE DADOS
**{ALUNOS}**
1. {NOME}
2. {CPF}
3. {ENDEREÇO}
4. {DATA DE NASCIMENTO}
5. {RESPONSÁVEL}
6. {TELEFONE

### REGRAS DE NEGÓCIO
(RN1) {Validar CPF do aluno}
1. {O sistema não permitirá cadastro de CPF em duplicidade}

(RN2) {Validar idade do aluno}
1. {O sistema não permitirá o cadastro de alunos menores de idade sem um responsável legal}

(RN3) {Validar campos Obrigatórios}
1. {O sistema só permitirá o cadastro com os campos obrigatórios preenchidos: NOME, CPF, DATA DE NASCIMENTO( caso o aluno seja menor de idade o campo RESPONSÁVEL)}

