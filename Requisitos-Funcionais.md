Módulo acadêmico - Requisitos Funcionais

Nome              | Necessidade atendida       | Entradas/pré-conds.  | Saídas/pós-conds.
------------------|----------------------------|----------------------|----------------------			
Cadastro de Aluno | O sistema deve ser capaz de cadastrar um aluno. | É necessário entrar com o nome, curso, CPF, RG e telefones do aluno. Não pode existir um aluno com mesmo CPF. | O aluno deverá estar cadastrado no sistema. Os dados fornecidos durante o cadastro devem ser atualizados para o aluno Matrícula do aluno deve ser gerada automaticamente e atualizada para o aluno.

Cadastro de Professor | O sistema deve ser capaz de cadastrar um professor | É necessário nome, CPF, RG, telefones do professor Não pode existir professor com mesmo CPF | O professor deverá estar cadastrado no sistema Os dados fornecidos durante o cadastro devem ser atualizados para o professor Matrícula do professor deve ser gerada automaticamente e atualizada para o aluno

Cadastro de Disciplina | O sistema deve ser capaz de cadastrar uma disciplina | Entrar com código, nome, descrição. pré-requisitos, co-requisitos e carga horária. Não pode existir disciplina com o mesmo código	| A disciplina deverá estar cadastrada no sistema
Os dados fornecidos durante o cadastro devem ser atualizados para a disciplina

Cadastro de Turma	O sistema deve ser capaz de cadastrar turmas para as quais são lecionadas disciplinas	"Entrar com código, disciplina, horários e número de vagas
Não poderá existir turma com mesmo código
Não é permitido cadastrar turma com um par sala-horário já reclamado por outra turma"	"A turma deverá estar cadastrada no sistema
Os dados fornecidos durante o cadastro devem ser atualizados para a turma
Lotação da turma deve ser 0
Deverá ser criada relação alunos-turma vazia para a turma
Deverá ser criada relação de salas e horários para a turma contendo os horários cadastrados e salas indefinidas"

Cadastro de Sala	O sistema deve cadastrar salas de aula	Entrar com o código da sala, campus e instituto	"A sala deve estar cadastrada no sistema
Os dados fornecidos durante o cadastro devem estar atualizados para a sala"

Realização de pedido de inscrição em turma	Um aluno deve poder se candidatar a inscrição em uma turma	"O pedido deve conter o código da turma desejada
A presente data deve estar compreendida no período de inscrição em disciplinas"	O aluno deve ser inserido na fila de espera para a turma

Alocação de alunos em turma	"Deve ser alocada na turma uma quantidade de alunos igual ao número de vagas, obedecendo os critérios de alocação
Caso existam outras turmas da mesma disciplina, o sistema poderá tentar alocar o aluno em uma delas, mas terá menor prioridade que os outros alunos"	"A presente data deve estar compreendida no período de inscrição em disciplinas
Deve não constar a disciplina com situação 'aprovado' no histórico de todos os alunos alocados"	"Os alunos selecionados devem estar inseridos na relação alunos-turma para a turma
Diário de classe em branco é criado para a turma"

Alocação de sala para turma	O sistema deve alocar automaticamente salas para cada horário de cada turma	"Um pedido deve ser feito ao sistema
Não poderá ser alocada sala em um horário que já tenha a sala em uso"	"A relação horários-sala da turma deve ser atualizada com as salas alocadas
É criado o diário de classe para a turma
O diário de classe tem lista de presença constando os alunos alocados"

Lançamento de notas	O professor deve poder lançar as notas dos alunos em sue histórico	Nenhum	"O histórico escolar dos alunos da turma devem ser atualizados com a disciplina da turma
Na nova entrada do histórico deve existir grau, frequência e situação"

Cadastro de avaliações	O professor deve poder cadastrar uma avaliação no diário de classe	"A turma do diário deve ser ministrada pelo professor que efetua o cadastro
Entrar com o título da avaliação"	"O diário de classe para a turma deve conter a avaliação cadastrada
Cada aluno deve ter nota indefinida na nova avaliação"

Lançamento de presença	"O professor deve poder registrar presença do aluno no diário de classe
"	A data da aula não é posterior à data na qual a presença é dada	Deve constar no diário de classe a presença do aluno

Lançamento de falta	"O professor deve poder registrar falta do aluno no diário de classe
"	A data da aula não é posterior à data na qual a falta é dada	Deve constar no diário de classe a falta do aluno

Cadastro de conteúdo programático	O professor deve poder cadastrar conteúdo programático no diário de classe	"A turma deve ser ministrada pelo professor a efetuar o cadastro
Deve entrar um número qualquer de duplas contendo descrição do conteúdo e data
Todas as datas são anteriores ao fim do semestre letivo
Todas as datas correspondem a horários de aula da turma
Não há datas repetidas"	O conteúdo programático do diário de classe deve ser atualizado com a lista cadastrada

Lançamento de avaliação	O professor deve ser capaz de lançar nota de uma avaliação para um aluno	Entrar com turma, disciplina e avaliação	A nota do aluno para a avaliação deve ser atualizada com a nota cadastrada

Acesso a horários de aula	O aluno deve poder consultar os horários de aula de suas turmas	Entrar como o código da turma	O sistema deve mostrar ao aluno os horários de aula para a turma

Acesso do aluno à frequência	O aluno deve poder consultar sua frequência nas turmas em que se inscreveu	Entrar com o código da turma	O sistema deve mostrar ao aluno sua frequência na turma desejada

Emissão de histórico escolar	O sistema deve ser capaz de emitir o histórico escolar do aluno quando este solicitar	Nenhum	Emitir o hstórico do aluno

Desistência de disciplina	O aluno deve poder se desinscrever de uma disciplina durante o prazo permitido	A presente data deve estar compreendida no período de alteração de inscrições	"Aluno removido  da relação alunos-turma para a turma
Primeiro aluno na fila de espera para a turma é alocado na turma"

Trancamento de disciplina	O aluno deve ser capaz de trancar disciplina	A presente data deve estar compreendida no período de trancamento	"Aluno removido  da relação alunos-turma para a turma
Trancamento da discplina registrado no histórico do aluno"

Trancamento especial de disciplina	Um coordenador deve ser capaz de trancar uma disciplina de um aluno fora do prazo. 	Nenhum	"Aluno removido da relação alunos-turma para a turma
Trancamento da discplina registrado no histórico do aluno"
