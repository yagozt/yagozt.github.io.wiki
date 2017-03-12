## Documento de Requisitos

**Projeto**: Sistema Acadêmico

### 1. Introdução
Este documento apresenta os requisitos de usuário do sistema Meta Soluções em Educação e está organizado da seguinte forma: a seção 2 contém uma descrição do propósito do sistema; a seção 3 apresenta uma descrição do mini mundo apresentando o problema; e a seção 4 apresenta a lista de requisitos de usuário levantados junto ao cliente.

### 2. Descrição do Propósito do Sistema
A empresa de cursos Meta precisa de um sistema para controlar suas atividades diárias. Ou seja, o sistema seria um apoio aos administradores da instituição. Para que esse apoio se concretize, o sistema precisa controlar o cadastramento de alunos, professores e turmas, bem como ajudar no controle das finanças da empresa. Além disso o sistema ajudará no processo de marcação de aulas (tanto em turmas, quanto particulares), ajudando assim a organizar os horários dos professores e administradores.

### 3. Descrição do Mini mundo
O meta requer um sistema que controle o sistema acadêmico deles. A função da empresa é dar cursos preparatórios para provas de vestibulares/ENEM e dar apoio escolar geral. A empresa disponibiliza aulas preparatórias e os clientes escolhem de acordo com seu curso desejado, e atendem o desejo particular, como aulas de reforço. Possuem projetos como o Meta Total, que consiste em dar aulas gerais para o ENEM, quase como uma rotina normal de escola.

Os valores variam de aula para aula e de escolha pra escolha, cada projeto possui seu preço, ou seja o Meta total possui um preço fixo, pois são aulas fixas, bem como as aulas preparatórias para provas de vestibulares, pois também possui um planejamento fixo, pois vai de acordo com a data e o cronograma da prova. Já as aulas particulares, o preço vai depender de quantas aulas o cliente vai querer, e de que matéria ele irá escolher.

Para o cliente se iterar totalmente sobre o curso, ele precisa de tais informações: Horários diários de aulas, professor que irá coordenar e dar as aulas do curso, material que irá receber para as aulas, duração das aulas e do curso, matéria que será abordada nas aulas.
Sobre o cliente, é necessário saber: Nome, idade, período em que está cursando na escola (se está), CPF (seu ou do responsável), comprovante de residencia, interesse nos cursos (em qual quer cursar), caso haja um responsável pela pessoa é necessário adquirir os dados dele para o pagamento (Nome, CPF, RG).

No site será possível ter acesso aos cursos oferecidos pelo Meta, bem como apresentação dos professores e administradores, e também poderão ter acesso detalhado dos cursos que estão ativos, ou seja, horário de aulas e cronograma dos cursos.


### 4. Requisitos de Usuário
Tomando por base o contexto do sistema, foram identificados os seguintes requisitos de usuário:

**Requisitos Funcionais**

|Identificador |Descrição |Prioridade |Depende de
|---|---|---|---|
|RF01|O Sistema deve realizar o cadastro dos alunos e professores de acordo com todos os dados necessários afim de guardar esses dados para consulta e manipulação dos dados e aulas.|Alta|RN01|
|---|---|---|---|
|RF02|O Sistema deve disponibilizar os cursos disponíveis, os professores e suas respectivas matérias.|Alta|RF01,RF06|
|---|---|---|---|
|RF03|O Sistema deve associar os alunos aos seus professores e matérias no qual estão matriculados.|Médio|RF01,R10|
|---|---|---|---|
|RF04|O Sistema deve realizar o controle das finanças na medida em que os alunos são matriculados demonstrando o quanto a organização está rendendo e deve controlar os gastos com professores e materiais.|Alta|RN05,RN01|
|---|---|---|---|
|RF05|O Sistema deve demonstrar os professores, matérias e horários disponíveis de acordo com os professores registrados e os planos ofertados.|Médio|RF03,RF02|
|---|---|---|---|
|RF06|O Sistema deve controlar se as turmas estão lotadas e informar para o aluno no momento em que for realizar o cadastro.|Alto|RF05|
|---|---|---|---|
|RF07|O Sistema deve informar aos alunos e também aos professores qualquer aviso que a instituição desejar realizar, tanto como avisos particulares ou avisos para o geral (alunos e/ou professores), como datas que não haverão aulas, pagamentos atrasados , novos matérias disponibilizados, etc..|Médio|RN09|

**Regras de negócio**

|Identificador |Descrição |Prioridade |Depende de
|---|---|---|---|
|RN01|Para realizar o cadastros dos alunos e professores, todos os dados obrigatórios devem ser informados para finalizar o cadastro. Para os alunos: Nome, RG, CPF, Comprovante de residencia, Forma de pagamento. Para os professores: Nome, RG, CPF, Comprovante de residencia, certificados, horários e matérias ofertadas.|Alta||
|---|---|---|---|
|RN02|O Sistema deve somente cadastrar alunos em matérias que tem professores e horários disponíveis|Alta||
|---|---|---|---|
|RN03|O Sistema deve gerar uma matrícula diferente para cada aluno e para cada professor, o formato da matrícula de aluno e professor devem ser diferentes.|Alta||
|---|---|---|---|
|RN04|O aluno deve ter no mínimo uma matéria para estar no curso.|Alta||
|---|---|---|---|
|RN5|As formas de pagamento dos alunos poderá ser via boletos, cheques e debitado em conta.|Alta||
|---|---|---|---|
|RN05|O pagamento para os professores poderá ser via cheque, em dinheiro e deposito em conta.|Alta||
|---|---|---|---|
|RN06|Poderá haver o cadastro de alunos via internet ou eles poderão vir até a instituição e realizar o cadastro com um dos atendentes.|Alto||
|---|---|---|---|
|RN07|Os alunos deverão ter no mínimo o primeiro ano do ensino médio para se inscreverem nos cursos.|Alto||
|---|---|---|---|
|RN08|O Sistema deverá manter o histórico dos alunos que já fizeram o curso para verificar se há repetentes e verificar como está sendo o progresso do curso e aprovações.|Média||
|---|---|---|---|
|RN09|O Sistema deve informar alunos que estão com pagamentos atrasados através de alertas e e-mails.|Alto||
|---|---|---|---|
|RN10|O Sistema deve associar os alunos a seus respectivos professores e vice versa.|Alta|RF01|

**Requisitos Não Funcionais**

|Identificador |Descrição |Categoria |Escopo |Prioridade |Depende de
|---|---|---|---|---|---|
|RNF01|O acesso as finanças devem ser liberadas somente para o administrador do curso, e os professores só poderão ter acesso somente aos seus rendimentos.|Segurança de acesso|Sistema|Alto||
|---|---|---|---|---|---|
|RNF02|A consulta das matérias, horários, cursos e planos poderão estar disponíveis na internet. |Portabilidade|Funcionalidade|Médio||
|---|---|---|---|---|---|
|RNF03|O Sistema de cadastro dos alunos e dos professores deve estar integrado com o sistema de disponibilização de horários e matérias, junto com a informação se as turmas já estão cheias|Interoperabilidade|Funcionalidade|Alto||
|---|---|---|---|---|---|
|RNF04|O Sistema deve está sempre atualizado com o data atual afim de verificar se haverá algum evento no dia ou nos dias próximos e para verificar se os pagamentos dos alunos e dos professores estão em dia.|Eficiência de tempo|Funcionalidade|Alto||
|---|---|---|---|---|---|
|RNF05|O Sistema haverá três tipos de acessos diferentes: administrador, professores e alunos.|tolerância a falhas|Confiabilidade|Alta||