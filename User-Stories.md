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


### User Story 05 - Fazer Pedido
| US05 | Como cliente cadastrado no sistema, quero realizar um pedido para que seja entregue. O funcionário também poderá cadastrar um pedido que não tenha sido realizado via web. |
| --- | --- |
| Requisitos Envolvidos | RF9 |
| Testes de Aceitação | Descrição do Teste |
| TA5.1 | Cliente informa todos os dados corretamente, pede um produto disponível e que seja entregue em endereço possível. (Pedido realizado, seu produto será entregue o mais rápido possível).|
| TA5.2 | Cliente informa todos os dados corretamente, pede um produto disponível, mas seu endereço de entrega não está na rota da empresa. (Se endereço não é disponível para entrega, procure nossa empresa).|
| TA5.3 | Cliente informa todos os dados corretamente, porém o produto desejado está em falta. (O produto desejado não está disponível, se desejar, pode escolher outro).|
| TA5.4 | Cliente não informa seus dados corretamente. (Dados não informados corretamente, confirme seu cadastro para poder realizar o pedido).|
| TA5.5 | Funcionário confirma cadastro corretamente e cadastra um pedido. (Pedido cadastrado com sucesso).|
| TA5.6 | Funcionário não confirma cadastro corretamente. (Problemas na confirmação de cadastro, pedido não cadastrado).|

