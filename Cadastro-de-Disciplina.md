### Atores 
1. Secretária 

### Pré-Condições
1. Ter executado CDU [Cadastro de Curso](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Curso)
2. ter executado CDU [Cadastro de Professor](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Professor)

### Fluxos Principais 
1. Usuário acessa o link "Cadastro de Disciplina" 
2. Sistema mostra consulta de turmas já cadastradas (Nome, Curso,Ano,Disciplina)
3. Usuário clica no botão "Cadastrar"
4. Sistema abre a atela de cadastro (conforme protótipo anexo)
5. Usuário preenche as informações 
6. Usuário clica no botão "Salvar"
7. Sistema validar as regras de negócios (RN1,RN2)
8. Sistema exibe mensagem "Informação salva com sucesso"

### Fluxos Alternativos
# Alternativa ao passo 7
1. Usuário não preenche nome da Disciplina 
2. Sistema válida RN1
3. Sistema exibe mensagem "Nome da turma deve ter 5 caracteres"

# Alternativas ao passo 3-(Passo 3)
1. (Passo 1)
2. (Passo 2)
3. (Passo 3)

### ESTRUTURA DE DADOS
# Disciplina
1. Nome
2. Ano
3. Sala
4. Professor
5. [Curso](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Curso)

### REGRAS DE NEGÓCIO
1. RN1 - Validar nome da Disciplina (tamanho minimo não permitir duplicado)
2. RN2

