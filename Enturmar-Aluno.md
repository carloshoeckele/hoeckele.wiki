### Descrição 

Enturmar Aluno
Efetua enturmação de alunos em turmas disponíveis

### Atores

1. Funcionário da secretaria
1. Coordenador

### Pré-Condições

1. Ter executado CDU [Cadastro de Aluno](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Aluno)
1. Ter executado CDU [Cadastro de Turma](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de-Turma)

### Fluxo Principal

1. Usuário acessa a tela de enturmação
1. Sistema exibe a listagem de turmas do ano letivo atual (consulta protótipo anexo 1)
1. Usuário seleciona turma
1. Sistema exibe alunos já enturmados na turma selecionada
1. Usuário seleciona pesquisa de alunos
1. Sistema mostra os alunos aptos a fazer parte da turma
1. Usuário seleciona aluno(s) a serem enturmados
1. Usuário clica em "Enturmar"
1. Sistema valida regra RN1 - Validar número máximo de alunos por turma
1. Sistema valida regra RN2 - Não permitir enturmação de aluno com pendência na biblioteca
1. Sistema valida regra RN3 - Não permitir enturmação de aluno com pendência financeira
1. Sistema atualiza listagem de alunos na turma
1. Usuário seleciona opção "Finalizar"
1. Sistema atualiza listagem de turmas com contadores

### Fluxos Alternativos

# Alternativa ao passo 9 - {Validação da RN1}

1. Usuário seleciona mais alunos do que permitido no cadastro da turma
1. Sistema exibe mensagem "Turma no limite da capacidade"
1. Sistema não efetua enturmação

### Estrutura de Dados

# Enturmação

1. [Aluno](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Aluno)
1. [Turma](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de-Turma)
1. Data Hora
1. Usuário

### Regras de Negócio

1. RN1 - Validar número máximo de alunos por turma
1. RN2 - Não permitir enturmação de aluno com pendência na biblioteca
1. RN3 - Não permitir enturmação de aluno com pendência financeira