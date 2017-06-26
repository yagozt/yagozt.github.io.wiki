**Registro de Alterações**

Versão |Responsável |Data |Alterações|
|---|---|---|---|
|1.0|Gabriel Viggiano e Yago|08/06|Reestruturamento da página|
|1.1|Gabriel Viggiano e Yago|08/06|Adição e conserto de conteúdo|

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
|Administrador|Representa o  responsável pela instituição com acesso a todos os dados e relatórios.|

### Subsistema Gestão
![](https://raw.githubusercontent.com/yagozt/yagozt.github.io/master/DCasosdeUso2.png)

## Casos de Uso Cadastrais
|Caso de Uso Ações Possíveis|Observações|Requisitos|Classes|
|---|---|---|---|
|**Cadastrar aluno**|I,A,C,E|[I] Informar: Nome, CPF, Data Nascimento,telefone,endereço, sexo.|Aluno|
|**Cadastrar Curso**|I,A,C,E|[I] Informar: Nome, Quantidade de aluno.[E]Não excluir curso com turma associada.|Curso|
|**Cadastrar Disciplina**|I,A,C,E|[I] Informar: Nome, Horas.[E]Não excluir disciplina com turma associada,Não excluir disciplina com curso associado.|Disciplina|

**Subsistema: Gestão**<br>
**Caso de uso Efetuar Matrícula**

**Descrição sucinta:** Este caso de uso é responsável pela realização da matrícula do aluno nas turmas.

### Fluxos de Eventos Normais
|Nome do Fluxo de Eventos Normal|Precondição|Descrição|
|---|---|---|
|**Efetuar nova matrícula**||1. Funcionário Seleciona o aluno.<br>2. Funcionário seleciona o curso.<br>3. O Sistema verifica disponibilidade de turma.<br>4. O Sistema calcula valor de matrícula.<br>5. O Sistema associa o aluno a turma.<br>6. O Sistema gera número de matrícula para o aluno.<br>7. O Cliente realiza o caso de uso “Efetuar Pagamento”.<br>8. O Sistema informa que a matrícula foi realizada com sucesso.|
|**Consultar dados matrícula**||1. O Funcionário seleciona a matrícula que deseja consultar.<br>2. Os dados da matrícula são apresentados.|
|**Cancelar matrícula**||1. O Funcionário seleciona a matrícula que deseja cancelar.<br>2. O Sistema apresenta os dados da matrícula que será cancelada e pede confirmação.<br>3. A matrícula selecionada é excluída.<br>4. Se o cliente já tiver pago, o dinheiro é devolvido.|

**Subsistema: Gestão**<br>
**Caso de uso Cadastrar Turma**

**Descrição sucinta:** Este caso de uso é responsável pela realização da matrícula do aluno nas turmas.
### Fluxos de Eventos Normais
|Nome do Fluxo de Eventos Normal|Precondição|Descrição|
|---|---|---|
|**Cadastrar nova turma**||1-Funcionário seleciona disciplina da nova turma.<br>2-Funcionário associa os professores responsáveis pela turma.<br>3-Funcionário informa os dados gerais da turma (código, qtd…)<br>4-Funcionário cria o horário semanal da turma<br>5-De acordo com o horário proposto, o sistema determina as salas que serão utilizadas, de acordo com a disponibilidade.<br>6-O sistema associa os alunos que requisitarem essa disciplina, a essa nova turma.<br>7-O sistema envia uma notificação de turma para os alunos cadastrados.<br>8-O sistema cria as devidas áreas de comunicação para a turma, seja para enviar e baixar arquivos, como contato direto com o professor|
|**Consultar turma**||1. O Funcionário seleciona a matrícula que deseja consultar.<br>2. Os dados da matrícula são apresentados.|
|**Excluir turma**||1-O funcionário seleciona a turma que deseja cancelar<br>2-	O sistema apresenta os dados da turma que será cancelada, e pede confirmação.<br>3-	O sistema desassocia a turma dos alunos e dos professores.<br>4- A turma é excluída.|

**Subsistema: Gestão**<br>
**Caso de uso Efetuar Pagamento**

**Descrição sucinta:** Este caso de uso é responsável pela realização de pagamento do aluno a instituição.
### Fluxos de Eventos Normais
|Nome do Fluxo de Eventos Normal|Precondição|Descrição|
|---|---|---|
|**Efetuar pagamento**||1.O Funcionário informa o valor a ser pago.<br>2.Caso deseje, o Funcionário pode aplicar um desconto ao valor dependendo da forma de pagamento.<br>3.Efetuar o pagamento na forma escolhida:<br>a.	Dinheiro.<br>b.	Cheque.<br>c.Cartão.|

### Fluxos de Eventos Variantes
|Nome do Fluxo de Evento Relacionado|Variante|Descrição|
|---|---|---|
|**Efetuar pagamento**|3a. Dinheiro|3a1. O Cliente informa quantia em dinheiro entregue pelo cliente.<br>3a2. O sistema informa o valor do troco a ser dado ao cliente.<br>3a3. O sistema registra o pagamento em dinheiro.|
|**Efetuar pagamento**|3b. Cheque|3b1. O atendente informa os dados do cheque, a saber: banco, agência, conta e valor.<br>3b2. O sistema registra o pagamento em cheque, armazenando os dados do cheque.|
|**Efetuar pagamento**|3c. Cartão|3c1. O atendente envia as informações do cartão, valor e identificação da loja para o serviço de autorização do Sistema de Operadoras de Cartão de Crédito.<br>3c2. O Sistema de Operadoras de Cartão de Crédito envia o número da autorização.<br>3c3. O sistema registra o pagamento em cartão, armazenando a operadora do cartão e o número da autorização.|

### Fluxos de Eventos Exceção
|Nome do Fluxo de Evento Relacionado|Condição da exceção|Descrição|
|---|---|---|
|**Efetuar pagamento**|3a1. O valor da quantia paga em dinheiro é inferior ao valor a ser pago.|1.Uma mensagem de erro é exibida informando que a turma está lotada.<br>2.Informa uma outra turma que esteja disponível para o cliente, caso ele aceite segue para o passo 4.|
|**Efetuar pagamento**|3b1. O valor do cheque é diferente do valor a ser pago|1.Uma mensagem de erro é exibida informando que a turma está lotada.<br>2.	Informa uma outra turma que esteja disponível para o cliente, caso ele aceite segue para o passo 4.|
|**Efetuar pagamento**|3b2. O Sistema de Operadoras de Cartão de Crédito não autoriza a transação|1.Uma mensagem de erro é exibida informando que a turma está lotada.<br>2.Informa uma outra turma que esteja disponível para o cliente, caso ele aceite segue para o passo 4.|


**Subsistema: Gestão**<br>
**Caso de uso Agendar Reunião**

**Descrição sucinta:** Este caso de uso é responsável pelo agendamento de reuniões entre administradores/funcionários,
bem como reuniões pedagógicas e administrativas.

### Fluxos de Eventos Normais
|Nome do Fluxo de Eventos Normal|Precondição|Descrição|
|---|---|---|
|**Agendar nova reunião:**||1 – Funcionário ou Administrador define o tema da reunião;<br>2 – Funcionário ou Administrador define o horário e o dia da reunião, de acordo com o cronograma do curso;<br>3 – Funcionário ou Administrador define os participantes da reunião;<br>4 – O sistema envia um aviso aos remetentes com as informações colocadas pelo Funcionário/Administrador.<br>5 – O sistema cobra do remetente uma confirmação de visualização da mensagem.|
|**Consultar reunião:**||1 – O remetente/funcionário/administrador seleciona a reunião que deseja consultar.<br>2 – O sistema abre as informações da reunião selecionada.|
|**Cancelar/Reagendar reunião:**||1 – Funcionário ou Administrador pode cancelar uma reunião.<br>2 – Funcionário ou Administrador define o motivo do cancelamento.<br>3 – O sistema envia um novo aviso aos remetentes com o cancelamento da reunião/Reagendamento.<br>4 – O sistema cobra do remetente uma confirmação de visualização da mensagem.|

### Fluxos de Eventos Exceção
|Nome do Fluxo de Evento Relacionado|Condição da exceção|Descrição|
|---|---|---|
|**Agendar nova reunião**|1 – Todas as salas ocupadas no horário escolhido.|a. Uma mensagem de erro é exibida informando que não há salas disponíveis para o horário escolhido.<br>b. Informa a disponibilidade das salas e um horário mais próximo do escolhido para realização da reunião.<br>c. O sistema envia um aviso para confirmação do desejo de troca de horário, de acordo com o que foi proposto.<br>d. Se sim, o sistema envia o e-mail de confirmação para os remetentes e cobra a confirmação de presença.<br>e. Se não, o sistema volta para o início do agendamento.|
|**Cancelar reunião**|2 – Participantes da reunião não confirmaram presença.|a. Caso o sistema não receba 80% das confirmações, a reunião é cancelada automaticamente.<br>b. Se cancelada, o sistema envia um aviso de agendar novamente a reunião.|

**Subsistema:** Gestão<br>
**Caso de uso:** Cadastrar sala

**Descrição sucinta:** Este caso de uso é responsável pela realização do cadastramento de uma nova sala.
# Fluxos de Eventos Normais

|Nome do fluxo|Precondição|Descrição|
|---|---|---|
|Cadastrar nova sala||1-Funcionário seleciona a opção de cadastramento de sala. 2-Funcionário preenche os dados da nova sala (Número, Quantidade de alunos que cabem, patrimônio) 3-O sistema verifica se os dados obrigatórios foram preenchidos. 4-O sistema valida a sala, e a coloca em disponibilidade.||
|Consultar dados da sala||1-O funcionário seleciona a sala que deseja consultar. 2-Os dados da sala são apresentados.||
|Excluir sala||1-O funcionário seleciona a sala que deseja excluir. 2-O sistema apresenta os dados da sala e pede confirmação de exclusão. 3-O sistema verifica se a sala está associada a algum curso/turma/disciplina. 4-Caso esteja associado, a sala não poderá ser excluída. 5-Caso não tenha nada associado, a sala é excluída.||

# Fluxos de Eventos de Exceção

|Nome do Fluxo|Condição de Exceção|Descrição|
|---|---|---|
|Cadastrar nova sala|1-Sala já existente.| a.Uma mensagem de erro é exibida. b. Uma mensagem aparece perguntando se o funcionário deseja excluir/substituir a sala já existente.||

Casos de Uso:
https://github.com/yagozt/yagozt.github.io/blob/master/casos_de_uso
