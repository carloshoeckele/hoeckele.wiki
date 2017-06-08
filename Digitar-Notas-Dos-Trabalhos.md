### Descrição

Digitação de Notas dos Trabalhos

### Atores

1. Professor

### Pré-Condições

1. Ter executado CDU [Cadastrar Aluno](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Aluno)
1. Ter executado CDU [Cadastro de Turmas](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de-Turma) 
1. Ter executado CDU [Cadastrar Professor](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Professor)

### Fluxo Principal

1. Professor acessa a tela de digitação de notas
1. Sistema exibe a listagem de turmas do ano letivo atual na qual o professor da aula
1. Professor seleciona turma
1. Sistema exibe alunos da turma selecionada
1. Professor seleciona aluno para adicionar a nota
1. Professor digita nota para o aluno
1. Professor clica em salvar
1. Sistema pergunta se quer adicionar mais notas
1. Caso sim sistema repete o processo
1. Se não professor clica em finalizar
1. Sistema valida RN1
1. Sistema exibe a mensagem "Notas salvas com sucesso"
1. Sistema lança notas para os alunos
1. Sistema valida RN2

### Fluxos Alternativos

# Alternativa ao passo 11 - {Validação da RN1}

1. Professor seleciona mais de um aluno para inserir nota
1. Sistema exibe mensagem "Somente á permitido um aluno por vez"


### Estrutura de Dados

# Digitação de Notas

1. NomeAluno
1. CursoAluno
1. NotaAluno
1. SerieAluno

### Regras de Negócio

1. RN1 - Permitir somente um aluno por vez
1. RN2 - Não permitir finalizar a digitação sem adicionar nenhuma nota