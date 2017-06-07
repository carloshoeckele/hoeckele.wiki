### DESCRIÇÃO

Realizar o agendamento da prova.

### ATORES

1. Professor

### FLUXO PRINCIPAL

1. Usuário acessa o "Agendamento de avaliação";
1. Sistema mostra as turmas disponíveis;
1. Usuário pesquisa nome da turma;
1. Usuário seleciona a turma que desejar;
1. Sistema valida regra RN1 - Verificar os dados do professor;
1. Sistema valida regra RN2 - Não permitir agendar avaliação professores com problema de autenticação;
1. Sistema mostra as avaliações da turma;
1. Usuário seleciona opção "Finalizar agendamento".

### FLUXO ALTERNATIVOS

# Alternativa ao passo 5

1. Usuário digitou algum dado errado;
1. Sistema mostra a mensagem "Dados errados";
1. Sistema não efetua o agendamento".

### ESTRUTURA DE DADOS

# AGENDAMENTO

1. NOME DA MATÉRIA;
1. TURMA;
1. ANO LETIVO;

### REGRAS DE NEGÓCIO

1. RN1 - Verificar os dados do professor;
1. RN2 - Não permitir agendar avaliação professores com problema de autenticação.