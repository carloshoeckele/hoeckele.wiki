### Descrição
Efetuar Cadastro de Aluno

### Atores 
1. Secretária 
### Pré-Condições
1. Ter executado CDU [Cadastro de Disciplina](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de-Disciplina)
2. ter executado CDU [Cadastro de Turma](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de-Turma)

### Fluxos Principais 
1. Usuário acessa o link "Cadastro de Aluno" 
2. Sistema mostra consulta de turmas já cadastradas (Nome, Curso,Ano,Disciplina)
3. Usuário clica no botão "Cadastrar"
4. Sistema abre a atela de cadastro (conforme protótipo anexo)
5. Usuário preenche as informações 
6. Usuário clica no botão "Salvar"
7. Sistema validar as regras de negócios (RN1,RN2)
8. Sistema exibe mensagem "Informação salva com sucesso"

### Fluxos Alternativos
# Alternativa ao passo 7
1. Usuário não preenche nome 
2. Sistema válida RN1
3. Sistema exibe mensagem "Nome do aluno deve ter  caracteres"
4. Sistema não válida RN2

### ESTRUTURA DE DADOS
# Aluno
1. Nome
2. Ano
3. Sala
4. Disciplina
5. [Curso](https://github.com/carloshoeckele/hoeckele/wiki/Cadastro-de--Curso)
6. CPF
### REGRAS DE NEGÓCIO
1. RN1 - Validar nome do aluno (tamanho minimo não permitir duplicado)
2. RN2 - Não aceitar carácter especial 

