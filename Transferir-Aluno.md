### DESCRIÇÃO

Realizar a transferência do aluno

### ATORES

1. Secretária

### FLUXO PRINCIPAL

1. Usuário acessa [Transferir Aluno](https://github.com/carloshoeckele/hoeckele/wiki/Transferir-Aluno).
1. Sistema mostra os alunos.
1. Usuário pesquisa nome dos alunos.
1. Usuário seleciona o aluno que deseja transferir.
1. Sistema mostra as turmas disponível.
1. Sistema mostra as turmas que ele esta apto a entrar.
1. Usuário clica em Transferir aluno.
1. Sistema valida regra RN1 - Validar número máximo de alunos por turma.
1. Sistema valida regra RN2 - Não permitir a transferência do aluno com pendência na biblioteca.
1. Sistema valida regra RN3 - Não permitir a transferência do aluno com pendência financeira.
1. Sistema atualiza listagem de alunos.
1. Usuário seleciona opção "Finalizar".

### FLUXO ALTERNATIVOS

# Alternativa ao passo 8

1. Usuário seleciona alunos demais.
1. Sistema mostra a mensagem Turma cheia.
1. Sistema não efetua a enturmação.

### ESTRUTURA DE DADOS

# TRANSFERÊNCIA

1. NOME DO ALUNO.
1. TURMA.
1. DATA/HORA.
1. USUÁRIO.

### REGRAS DE NEGÓCIO

1. RN1 - Validar quantidade de alunos na turma;
1. RN2 - Não enturmar alunos com pendência biblioteca;
1. RN3 - Não enturmar alunos com pendência financeira.