## Documento de Requisitos

**Projeto**: Sistema Acadêmico
 
**Registro de Alterações**

Versão |Responsável |Data |Alterações|
|---|---|---|---|
|1.0|Gabriel Viggiano|17/05|Adição e edição Protótipos e Entrevista|
|2.0|Gabriel Viggiano|08/06|Requisitos funcionais (adição e complementação), Requisitos de Negócio (adição e complementação, Requisitos não Funcionais (adição e complementação)|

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
|RF01|Eu, como administrador, devo realizar o cadastro dos professores de acordo com todos os dados necessários afim de guardar esses dados para consulta, manipulação de dados, aulas e pagamentos.|Alta|RN01|
|RF02|Eu, como funcionário, devo realizar o cadastro dos alunos de acordo com todos os dados necessários afim de guardar esses dados para consulta e manipulação dos dados e aulas.|Alta|RN01|
|RF03|Eu, como funcionário, devo disponibilizar os cursos disponíveis, os professores cadastrados e suas respectivas matérias.|Alta|RF01,RF06|
|RF04|Eu, como funcionário, devo associar o aluno aos seus professores e matérias no qual estão matriculados.|Médio|RF01,R10|
|RF05|Eu, como administrador, devo realizar o controle das finanças na medida em que os alunos são matriculados demonstrando o quanto a organização está rendendo e deve controlar os gastos com professores e materiais.|Alta|RN05,RN01|
|RF06|Eu, como funcionário, devo demonstrar os professores, matérias e horários disponíveis de acordo com os professores registrados e os planos ofertados.|Médio|RF03,RF02|
|RF07|Eu, como funcionário, devo controlar se as turmas estão lotadas e o sistema informar para o aluno no momento em que for realizar o cadastro.|Alto|RF05|
|RF08|Eu, como administrador, devo informar aos alunos e também aos professores qualquer aviso que a instituição desejar realizar, tanto como avisos particulares ou avisos para o geral (alunos e/ou professores), como datas que não haverão aulas, pagamentos atrasados , novos matérias disponibilizadas, etc..|Médio|RN09|
|RF09|Eu, como administrador, poderei realizar consultas e manipulação dos dados dos alunos,professores e aulas.|Alta|RF01,RN01|
|RF10|Eu, como administrador, devo realizar o cadastro das turmas informando a data de inicio, a data de termino e os professores responsáveis.|Alto|RF05,RN02|
|RF11|Eu, como administrador, devo o professor a determinada turma para um determinado curso|Alto|RF01,RNF03|
|RF12|Eu, como administrador, devo gerar relatórios de como está o progresso das turmas, para análise futura do curso.|Baixo||

**Regras de negócio**

|Identificador |Descrição |Prioridade |Depende de|
|---|---|---|---|
|RN01|Para realizar o cadastros dos alunos e professores, todos os dados obrigatórios devem ser informados para finalizar o cadastro. Para os alunos: Nome, RG, CPF, Comprovante de residência, Forma de pagamento. Para os professores: Nome, RG, CPF, Comprovante de residência, certificados, horários e matérias ofertadas.|Alta||
|RN02|O Sistema deve somente cadastrar alunos em turmas que há professores e horários disponíveis|Alta||
|RN03|O Sistema deve gerar uma matrícula diferente para cada aluno e para cada professor, o formato da matrícula de aluno e professor devem ser diferentes.|Alta||
|RN04|O aluno deve ter no mínimo uma matéria para estar no curso.|Alta||
|RN05|O pagamento para os professores será através de transferência bancária, apenas.|Alta||
|RN06|Poderá haver o cadastro de alunos via internet caso sejam maiores de 18 anos, o cadastro não implica em matrícula no curso, apenas interesse.|Alto||
|RN07|Os alunos deverão ter no mínimo o primeiro ano do ensino médio para se inscreverem nos cursos preparatórios.Aula particular não há restrição de idade .|Alto||
|RN08|Caso o aluno matriculado desejar cancelar sua matrícula, o valor devolvido será apenas 60% do valor pago caso as aulas já tenham começado, caso contrário e dentro de um tempo estipulado o dinheiro poderá ser devolvido integralmente.|Alta||

**Requisitos Não Funcionais**

|Identificador |Descrição |Categoria |Escopo |Prioridade |Depende de
|---|---|---|---|---|---|
|RNF01|Apenas o administrador terá acesso a contabilidade do curso. Os professores terão acesso a contabilidade pessoal.|Segurança de acesso|Sistema|Alto||
|RNF02|A consulta das matérias, horários, cursos e planos estarão disponíveis na internet. |Portabilidade|Funcionalidade|Médio||
|RNF03|O Sistema deverá ter uma integração com a disponibilidade de horários e matérias, junto com a informação se as turmas já estão cheias|Interoperabilidade|Funcionalidade|Alto||
|RNF04|O Sistema deve estar sempre atualizado com o data atual, afim de verificar se haverá algum evento no dia ou nos dias próximos e para verificar se os pagamentos dos alunos e dos professores estão em dia.|Eficiência de tempo|Funcionalidade|Alto||
|RNF05|No Sistema haverá três tipos de acessos diferentes: administrador, professores e alunos.|tolerância a falhas|Confiabilidade|Alta||
|RNF06|O sistema atualizará e arquivará os dados de 1 em 1 mês, gerando relatório de uso e de contabilidade.|Segurança|Alta||
|RNF07|O sistema aplicará uma varredura junto ao administrador a cada semana para deletar arquivos e dados desnecessários|Manutenção|Média||
|RNFO8|O sistema aplicará uma varredura nos logins que não são acessados a mais de 3 meses|Manutenção|Média||