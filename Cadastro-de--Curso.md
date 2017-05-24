### Descrição
Efetuar Cadastro Curso

### Atores 
1. Secretária 

### Pré-Condições
1. Ter executado CDU [Cadastro de Turma](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de-Turma)
2. ter executado CDU [Cadastro de Aluno](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Aluno)

### Fluxos Principais 
1. Usuário acessa o link "Cadastro de Curso" 
2. Sistema mostra consulta de Curso já cadastradas (Nome, Turmo,Ano,Disciplina)
3. Usuário clica no botão "Cadastrar"
4. Sistema abre a atela de cadastro (conforme protótipo anexo)
5. Usuário preenche as informações 
6. Usuário clica no botão "Salvar"
7. Sistema validar as regras de negócios (RN1,RN2)

### Fluxos Alternativos
# Alternativa ao passo 7
1. Usuário não preenche nome da turma 
2. Sistema válida RN1
3. Sistema exibe mensagem "Nome do Curso deve ter 5 caracteres"

### ESTRUTURA DE DADOS
# Curso
1. Nome
2. Turma
3. Sala
4. Disciplina
5. Professor
### REGRAS DE NEGÓCIO
1. RN1 - Validar nome do Curso (tamanho minimo não permitir duplicado)

