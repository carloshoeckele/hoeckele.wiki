### DESCRIÇÃO

Realizar a consulta de avaliações

### ATORES

1. Aluno
1. Professor

### FLUXO PRINCIPAL

1. Usuário acessa o "Consultar agenda de avaliação";
1. Sistema mostra as matérias;
1. Usuário pesquisa nome da matéria;
1. Usuário seleciona a matéria que deseja consultar;
1. Sistema mostra as matérias disponível;
1. Sistema valida regra RN1 - Verificar os dados do aluno;
1. Sistema valida regra RN2 - Não permitir a consulta do aluno com problema de autenticação;
1. Sistema mostra as avaliações dos alunos;
1. Usuário seleciona opção "Finalizar consulta";

### FLUXO ALTERNATIVOS

## Alternativa ao passo 6

1. Usuário digitou algum dado errado do aluno;
1. Sistema mostra a mensagem "Dados errados";
1. Sistema não efetua a consulta das notas".

### ESTRUTURA DE DADOS

# CONSULTA

1. NOME DO ALUNO;
1. TURMA;
1. ANO LETIVO;

### REGRAS DE NEGÓCIO

1. RN1 - Verificar os dados do aluno;
1. RN2 - Não permitir a consulta do aluno com problema de autenticação;