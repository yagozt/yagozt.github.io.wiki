### Identificação dos Subsistemas
![Subsistemas](https://raw.githubusercontent.com/yagozt/yagozt.github.io/master/SubSistemasxml.png)

|Subsistemas|Descrição|
|---|---|
|Gestão||
|Consultoria||

### Modelo de Casos de Uso

|Ator|Descrição|
|---|---|
|Funcionário|Representa funcionário do cursinho em que trabalham para tratar todas as informações da instituição.|
|Professor|Representa os professores da instituição.|
|Diretor|Representa o  responsável pela instituição com acesso a todos os dados e relatórios.|

### Subsistema Gestão
![](https://raw.githubusercontent.com/yagozt/yagozt.github.io/master/DCasosdeUso.png)


|Caso de Uso|Ações possíveis|Observações|Requisitos|Classes|
|---|---|---|---|---|
|Cadastrar Professor|I,A,C,E|[I]Informar: Nome, CPF, Data de Nascimento, Formação.<br>[E]Não excluir professor se tiver turma e disciplina relacionada.||Professor, Turma|
|Cadastrar Alunos|I,A,C,E|[I]Informar: Nome, CPF, Data de Nascimento, Escolaridade.<br>[E]Excluir aluno da turma que estiver relacionada.||Aluno, Turma|
|Cadastrar Sala|I,A,C,E|[I]Informar: Número, Quantidade. <br>[E]Não excluir sala se tiver turma relacionada.||Sala, Turma|
|Cadastrar Disciplina|I,A,C,E|[I]Informar: Nome, Carga horaria.||Disciplina|
|Cadastrar Curso|I,A,C,E|[I]Informar: Nome, Duração, Quantidade suportada.<br>[E]Não excluir Curso se tiver turma relacionada.||Curso, Turma|
|Cadastrar Patrimônio|I,A,C,E|[I]Informar: Nome, Quantidade, Data de aquisição, valor unitário.||Patrimônio|

**Subsistema: Gestão**
**Caso de uso Efetuar Matrícula**

**Descrição sucinta:** Este caso de uso é responsável pela realização da matrícula do aluno nas turmas.

### Fluxos de Eventos Normais
|Nome do Fluxo de Eventos Normal|Precondição|Descrição|
|---|---|---|
|**Efetuar nova matrícula**||1. Funcionário Seleciona o aluno.<br>2. Funcionário seleciona o curso.<br>3. O Sistema verifica disponibilidade de turma.<br>4. O Sistema calcula valor de matrícula.<br>5. O Sistema associa o aluno a turma.<br>6. O Sistema gera número de matrícula para o aluno.<br>7. O Cliente realiza o caso de uso “Efetuar Pagamento”.<br>8. O Sistema informa que a matrícula foi realizada com sucesso.|
|**Consultar dados matrícula**||1. O Funcionário seleciona a matrícula que deseja consultar.<br>2. Os dados da matrícula são apresentados.|
|**Cancelar matrícula**||1. O Funcionário seleciona a matrícula que deseja cancelar.<br>2. O Sistema apresenta os dados da matrícula que será cancelada e pede confirmação.<br>3. A matrícula selecionada é excluída.<br>4. Se o cliente já tiver pago, o dinheiro é devolvido.|

Casos de Uso:
https://github.com/yagozt/yagozt.github.io/blob/master/casos_de_uso
