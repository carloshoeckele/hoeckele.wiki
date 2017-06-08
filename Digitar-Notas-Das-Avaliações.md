### DESCRIÇÃO

Digitar notas das avaliações

### ATORES

1. Secretaria
1. Coordenador

### PRÉ-CONDIÇÕES

1. Ter realizado o CDU [Cadastro de aluno ](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Aluno)
1. Ter realizado o CDU [Cadastro de turma](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de-Turma)
1. Ter realizado o CDU [Enturmar aluno](https://github.com/carloshoeckele/hoeckele/wiki/Enturmar-Aluno)

### FLUXO PRINCIPAL

1. Usuário acessa a tela de notas de avaliações
1. Sistema exibe a listagem de turmas do ano letivo atual
1. Usuário seleciona turma
1. Sistema exibe listagem de alunos
1. Usuário seleciona o aluno desejado
1. Usuário clica em "inserir nota"
1. Usuário digita as notas
1. Sistema valida regra RN1 - Nota tem que ser ente 1,00 a 10,00
1. Usuário seleciona opção "Finalizar"
1. Sistema atualiza notas do aluno

### FLUXOS ALTERNATIVOS

# Alternativa ao passo 8

1. Usuário digita nota entre 1,00 a 10,00


### ESTRUTURA DE DADOS

# NOTAS

1. [Aluno](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Aluno) 
1. [Turma](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de-Turma)


### REGRAS DE NEGÓCIO

1. RN1 - Nota tem que ser 1.00 a 10.00
