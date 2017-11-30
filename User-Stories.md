## User Stories com Testes de Aceitação
### User Story 01 - Manter cliente
| US01 | O administrador da empresa fará o cadastro de cliente com os atributos. Será possivel incluir, alterar, excluir e pesquisar um cliente por todos os atributos |
| --- | --- |
| Requisitos Envolvidos | RF1, RF2, RF3 |
| Testes de Aceitação | Descrição do Teste |
| TA1.1 | Inserir um cliente com todos os dados informado corretamente (Cliente cadastrado com sucesso!) |
| TA1.2 | Inserir um cliente com algum dado informado incorretamente (Dado informado incorreto!) |
| TA1.3 | Alterar um cliente informando os dados corretamente (Cliente alterado com sucesso!) |
| TA1.4 | Alterar um cliente informando os dados incorretamente (Informe os dados corretamente para alterar!!) |
| TA1.5 | Excluir um cliente existente (Cliente excluído com sucesso!) |
| TA1.6 | Excluir um cliente inexistente (Cliente não existe!) |
| TA1.7 | Excluir um cliente com pedidos (Cliente não pode ser excluído, pois tem pedido(s)!) |
| TA1.8 | Pesquisar o cliente informando os dados corretamente (Cliente encontrado!) |
| TA1.9 | Pesquisar o cliente informando os dados incorretamente (Cliente não encontrado!) |

### User Story 02 - Manter Fornecedor
| US02 | 
Como administrador da empresa, quero cadastrar um fornecedor no sistema, informando seu nome e telefone de contato. Será possível incluir, alterar, excluir e pesquisar um fornecedor por todos os atributos |
| --- | --- |
| Requisitos Envolvidos | RF4 |
| Testes de Aceitação | Descrição do Teste |
| TA2.1 | Todos os dados dos fornecedores são informados corretamente e seu cadastro é feito. (Fornecedor cadastrado com sucesso!)| 
| TA2.2 | Algum(ns) dado(s) do formulário de cadastro não é/são informado(s). (Cadastro não realizado, preencha todos os campos corretamente).| 
| TA2.3 | Alterar um fornecedor informando os dados corretamente (Fornecedor alterado com sucesso!)| 
| TA2.4 | Alterar um fornecedor informando os dados incorretamente (Informe os dados corretamente para alterar!!)| 
| TA2.5 | Excluir um fornecedor existente (Fornecedor excluído com sucesso!)| 
| TA2.6 | Excluir um fornecedor inexistente (Fornecedor não existe!)| 
| TA2.7 | Pesquisar o fornecedor informando os dados corretamente (Fornecedor encontrado!)| 
| TA2.8 | Pesquisar o fornecedor informando os dados incorretamente (Fornecedor não encontrado!) | 


### User Story 03 - Manter Produtos
| US03 | O administrador da empresa fará o cadastro de produtos no sistema. Será possível incluir, alterar, excluir e pesquisar um cliente por todos os atributos |
| --- | --- |
| Requisitos Envolvidos | RF5, RF6, RF7 |
| Testes de Aceitação | Descrição do Teste |
|TA3.1 | Cadastrar um produto com todos os seus campos preenchidos e dados corretos. (Cadastro realizado com sucesso)|
|TA3.2 | Cadastrar um produto sem algum dos seus campos preenchidos e dados corretos. (Cadastro não pode ser efetuado, preencha os campos obrigatórios)|
|TA3.3 | Cadastrar um produto com todos os seus campos preenchidos e dados incorretos. (Cadastro não pode ser efetuado, preencha corretamente os campos obrigatórios)|
|TA3.4 | Alterar um produto com todos os seus campos preenchidos e dados corretos. (Alteração realizado com sucesso)|
|TA3.5 | Alterar um produto com todos os seus campos preenchidos e dados incorretos. (Alteração não pode ser efetuado, preencha corretamente os campos obrigatórios)|
|TA3.6 | Excluir um cliente existente (Cliente excluído com sucesso!)|
|TA3.7 | Excluir um cliente inexistente (Cliente não existe!)|
|TA3.8 | Excluir um cliente com pedidos (Cliente não pode ser excluído, pois tem pedido(s)!)|
|TA3.9 | Exibir tipos de água. (Exibe uma tabela com os tipos de água disponíveis) |

### User Story 04 - Relatório de Vendas
| US04 | Como cliente cadastrado no sistema, quero realizar um pedido para que seja entregue. O funcionário também poderá cadastrar um pedido que não tenha sido realizado via web |
| --- | --- |
| Requisitos Envolvidos | RF8 |
| Testes de Aceitação | Descrição do Teste |
|TA4.1 | Gerar relatório de vendas do dia selecionado. (É gerado um relatório de vendas do dia selecionado)|
|TA4.2 | Gerar relatório de vendas do mês selecionado. (É gerado um relatório de vendas do mês selecionado)|
|TA4.3 | Gerar relatório de vendas do período selecionado. (É gerado um relatório de vendas do período selecionado)|

### User Story 05 - Fazer Pedido
| US05 | Como cliente cadastrado no sistema, quero realizar um pedido para que seja entregue. O funcionário também poderá cadastrar um pedido que não tenha sido realizado. Terá a opção de listar pedidos e excluir pedidos |
| --- | --- |
| Requisitos Envolvidos | RF9, RF10 |
| Testes de Aceitação | Descrição do Teste |
| TA5.1 | Cliente informa todos os dados corretamente, pede um produto disponível e que seja entregue em endereço possível. (Pedido realizado, seu produto será entregue o mais rápido possível)|
| TA5.2 | Cliente informa todos os dados corretamente, pede um produto disponível, mas seu endereço de entrega não está na rota da empresa. (Se endereço não é disponível para entrega, procure nossa empresa)|
| TA5.3 | Cliente informa todos os dados corretamente, porém o produto desejado está em falta. (O produto desejado não está disponível, se desejar, pode escolher outro)|
| TA5.4 | Cliente não informa seus dados corretamente. (Dados não informados corretamente, confirme seu cadastro para poder realizar o pedido)|
| TA5.5 | Funcionário confirma cadastro corretamente e cadastra um pedido. (Pedido cadastrado com sucesso)|
| TA5.6 | Funcionário não confirma cadastro corretamente. (Problemas na confirmação de cadastro, pedido não cadastrado)|
|TA5.7 | Funcionário deseja listar pedidos cadastrados em determinado dia. (Mostra pedidos cadastrados no dia desejado)|
|TA5.8 | Funcionário deseja listar pedidos cadastrados em um determinado período. (Mostra pedidos cadastrados no período desejado)|
|TA5.9 | Funcionário deseja listar todos os pedidos já cadastrados. (Mostra todos os pedidos já cadastrados no sistema)|

### User Story 06 - Atualizar Estoque
| US06 | Como administrador, quero sempre manter meu estoque atualizado para obter informações da quantidade dos produtos, evitando reabastecimento desnecessário e, consequentemente, custos adicionais |
| --- | --- |
| Requisitos Envolvidos | RF11 |
| Testes de Aceitação | Descrição do Teste |
|TA7.1 | Funcionário deseja que o estoque atualize a cada compra realizada (Mostra estoque atualizada a cada transação)|
|TA7.2 | Funcionário deseja um relatório das últimas transações realizadas (Mostra histórico das transações recentes)|
|TA7.3 | Funcionário deseja saber quando o estoque estiver baixo (Emitir um alerta quando o estoque estiver em baixa)|


### User Story 07 - Efetuar Pagamento
| US07 | Como cliente quero efetuar pagamento para que seja liberado o meu pedido e que possa ser entregue |
| --- | --- |
| Requisitos Envolvidos | RF12 |
| Testes de Aceitação | Descrição do Teste |
|TA8.1 | Cliente deseja pagar pelo pedido feito (Mostra os modos de pagamento disponível para que seja realizado)|
|TA8.2 | Cliente deseja acompanhar o status do pagamento  (Mostra o status atual do pagamento feito) |

### User Story 08 - Controle de Acesso
| US08 | Como cliente quero ter acesso ao sistema através de um cadastro realizado |
| --- | --- |
| Requisitos Envolvidos | RF13 |
| Testes de Aceitação | Descrição do Teste |
|TA9.1 | Cliente deseja recuperação de login ou/e senha caso necessário (Envia por e-mail) |
|TA9.2 | Cliente deseja alterar seus dados, login ou/e senha (Altera dados do usuário) |

