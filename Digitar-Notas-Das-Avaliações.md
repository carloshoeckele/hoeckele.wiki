### DESCRIÇÃO

Digitar notas das avaliações

### ATORES

1. Secretaria
1. Coordenador

### PRÉ-CONDIÇÕES

1. Ter realizado o CDU Cadastro de aluno coloca link
1. Ter realizado o CDU Cadastro de turma
1. Ter realizado o CDU Enturmar aluno

### FLUXO PRINCIPAL

1. Usuário acessa a tela de notas de avaliações
1. Sistema exibe a listagem de turmas do ano letivo atual
1. Usuário seleciona turma
1. Sistema exibe listagem de alunos
1. Usuário seleciona o aluno desejado
1. Usuário seleciona o bimestre desejado
1. Usuário clica em "inserir nota"
1. Usuário digita as notas
1. Sistema valida regra RN1 - Nota não pode ser menor que 1,00
1. Sistema valida regra RN2 - Nota não pode ser maior que 10,00
1. Usuário seleciona opção "Finalizar"
1. Sistema atualiza notas do aluno

### FLUXOS ALTERNATIVOS

# Alternativa ao passo 9

1. Usuário digita nota inferior a 1,00
1. Sistema exibe mensagem "Nota inválida"
1. Sistema não grava a nota

# Alternativa ao passo 10

1. Usuário digita nota superior a 10,00
1. Sistema exibe mensagem "Nota inválida"
1. Sistema não grava a nota

### ESTRUTURA DE DADOS

# NOTAS

1. Aluno link
1. Turma
1. Bimestre

### REGRAS DE NEGÓCIO

1. RN1 - Nota não pode ser menor que 1,00
1. RN2 - Nota não pode ser maior que 10,00