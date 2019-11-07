Por convenção e para facilitar a identificação dos casos de uso junto aos atores e contextos, a referência é feita de acordo com o esquema abaixo:

[sigla de subseção | identificação do ator | numeração]

Os atores são identificados pelas primeiras três letras do seu nome.

RF USU01 | Descrição
---------|---------------
Nome	|Login de pessoa
Ator	|Aluno, Professor, Administrativo
Pré-condições	|Nenhuma
Fluxo Normal	| 1. Na tela inicial, a pessoa informa seu login e senha. 2. O login e senha são aceitos e o programa irá para a tela principal.
Fluxos alternativos	| 1. O usuário entra com login ou senha incorretos. 2. O sistema alerta ao usuário que o login ou a senha estão incorretos 3. A pessoa deve inserir seu login e senha novamente
	
RF ADM01 | Descrição
---------|---------------
Nome	|Cadastro de aluno
Ator	|Administrativo
Pré-condições	|1. O funcionário com as devidas permissões deve estar logado.
Fluxo Normal	|1. Na tela inicial, o funcionário escolhe a opção de cadastro de aluno 2. Entra com todos o dados cadastrais: CPF, RG, nome, curso. 3. O aluno é cadastrado no sistema com sucesso.
Fluxos alternativos|	1. Os dados cadastrais fornecidos são inválidos ou incompletos. 2. O sistema alerta quais dados são inválidos ou estão faltando. 3. O funcionário deverá entrar com novos dados
	
RF ADM02 | Descrição
---------|---------------
Nome|	Cadastro de professor
Ator|	Administrativo
Pré-condições|	1. O funcionário com as devidas permissões deve estar logado.
Fluxo Normal|	1. Na tela inicial, o funcionário escolhe a opção de cadastro de professor 2. Entra com todos o dados cadastrais: CPF, RG, nome. 3. O professor é cadastrado no sistema com sucesso.
Fluxos alternativos|	1. Os dados cadastrais fornecidos são inválidos ou incompletos 2. O sistema alerta quais dados são inválidos ou estão faltando 3. O funcionário deverá entrar com novos dados
	
RF ADM03 | Descrição
---------|---------------
Nome|	Cadastro de sala
Ator|	Administrativo
Pré-condições|	1. O funcionário com as devidas permissões deve estar logado.
Fluxo Normal|	1. Na tela inicial, o funcionário escolhe a opção de cadastro de sala. 2. Entra com todos o dados cadastrais: código da sala, campus e instituto. 3. A sala é cadastrado no sistema com sucesso.
Fluxos alternativos|	1. Os dados cadastrais fornecidos são inválidos ou incompletos 2. O sistema alerta quais dados são inválidos ou estão faltando 3. O funcionário deverá entrar com novos dados
	
RF ADM04 | Descrição
---------|---------------
Nome|	Cadastro de turma
Ator|	Administrativo
Pré-condições|	1. O funcionário com as devidas permissões deve estar logado.
Fluxo Normal|	1. Na tela inicial, o funcionário escolhe a opção de cadastro de turma. 2. Entra a disciplina da turma e os horários desejados. 3. O sistema mostra uma relação de salas no campus do curso do qual a disciplina faz parte. Amostra as salas disponíveis em cada horário fornecido. 4. O usuário seleciona salas dessa lista, confirma a escolha e confirma o cadastro. 5. A turma é cadastrada no sistema com sucesso.
Fluxos alternativos|	1. Os dados cadastrais fornecidos são inválidos ou incompletos. 2. O sistema alerta quais dados são inválidos ou estão faltando. 3. O funcionário deverá entrar com novos dados. 4. Não há salas disponíveis para todos os horários escolhidos. 5. O sistema abre caixa de diálogo informando que não há horários para esses horários, listando-os. 6. O usuário escolhe horários novos ou encerra a operação.

RF ADM05 | Descrição
---------|---------------
Nome|	Cadastro de Pauta de Aula
Ator|	Administrativo
Pré-condições|	1. O funcionário com as devidas permissões deve estar logado.
Fluxo Normal|	1. Na tela inicial, o funcionário escolhe a opção de cadastro de pauta de aula. 2. É exibida a lista de disciplinas que estão presentes no sistema. 3. O funcionário seleciona a disciplina desejada. 4. O sistema mostra a pauta atual prevista para esta disciplina como bloco de texto editável. 5. O usuário insere ou modifica a pauta atual. 6. O usuário clica em 'Confirmar Atualização' para efetuar sua edição no banco de dados. 7. O sistema retorna o usuário para a tela que lista as disciplinas presentes no sistema.
Fluxos alternativos|	6. O usuário clica em 'Cancelar Atualização' e o sistema o retorna para a tela que lista as disciplinas presentes no sistema.
	
RF ALU01 | Descrição
---------|---------------
Nome|	Realização de pedido de inscrição em disciplinas
Ator|	Aluno
Pré-condições|	1. O aluno deve estar logado. 2. O período de inscrição em disciplinas deve estar em andamento.
Fluxo Normal|	1. Na tela principal do sistema, o usuário escolhe a opção de inscrição em disciplinas. 2. Uma relação de disciplinas escolhidas, inicialmente com aquelas nas quais o aluno já está inscrito, é exibida 3. Opções para busca de disciplinas por código, nome, curso, período e horário são fornecidas. 4. Ao ordenar a busca, a relação de disciplinas é alterada para condizer com os critérios da busca. 5. O usuário clica no botão ‘Inscrever-se’ ao lado da disciplina desejada na lista, o que acrescenta a disciplina à lista de disciplinas escolhidas. 6. O usuário clica em ‘confirmar’ 7. O usuário é notificado de que os pedidos foram feitos com sucesso. 8. A interface pára de exibir a relação de disciplinas disponíveis.
Fluxos alternativos|	Nenhum

RF ALU02 | Descrição
---------|---------------
Nome|	Realização de pedido de trancamento de disciplinas
Ator|	Aluno
Pré-condições|	1. O aluno deve estar logado. 2. O período de trancamento de disciplinas deve estar em andamento.
Fluxo Normal|	1. Na tela principal do sistema, o usuário escolhe a opção de trancamento de disciplinas. 2. Uma relação de disciplinas em que o aluno está inscrito é exibida 3. O aluno clica a disciplina que deseja realizar o pedido de trancamento. 4. O aluno é apresentado com uma janela de confirmação 5. O aluno clica em 'Confirmar Pedido' 6. O aluno é notificado se o pedido foi realizado com sucesso. 7. O aluno é retornado para a tela com a relação de disciplinas que o aluno está inscrito para poder realizar outro pedido de trancamento caso deseje.
Fluxos alternativos| 5. O aluno clica em 'Cancelar Pedido' 6. O aluno é retornado para a tela com a relação de disciplinas que o aluno está inscrito para poder realizar um pedido de trancamento em outra disciplina caso deseje.


RF PRO01 | Descrição
---------|---------------
Nome|	Lançamento de Notas
Ator|	Professor
Pré-condições|	1. O professor deve estar logado. 2. O professor deve estar lecionando alguma turma.
Fluxo Normal|	1. Na tela principal do sistema, o professor escolhe a opção de gerenciar turma. 2. Uma lista de turmas que o professor está lecionando no período atual é exibida 3. O professor seleciona a turma que deseja lançar notas. 4. Uma relação com os alunos matriculados na turma é exibida, com opções para lançamento de nota e frequência para cada um. 5. O professor seleciona a opção de lançamento de nota de um aluno específico e insere um valor. 6. O professor clica em 'Confirmar Alterações' para atualizar a relação dos alunos de sua turma com os novos dados inseridos.
Fluxos alternativos|	Nenhum

RF PRO02 | Descrição
---------|---------------
Nome|	Lançamento de Frequência
Ator|	Professor
Pré-condições|	1. O professor deve estar logado. 2. O professor deve estar lecionando alguma turma.
Fluxo Normal|	1. Na tela principal do sistema, o professor escolhe a opção de gerenciar turma. 2. Uma lista de turmas que o professor está lecionando no período atual é exibida 3. O professor seleciona a turma que deseja lançar frequência. 4. Uma relação com os alunos matriculados na turma é exibida, com opções para lançamento de nota e frequência para cada um. 5. O professor seleciona a opção de lançamento de frequência de um aluno específico e insere um valor. 6. O professor clica em 'Confirmar Alterações' para atualizar a relação dos alunos de sua turma com os novos dados inseridos.
Fluxos alternativos|	Nenhum