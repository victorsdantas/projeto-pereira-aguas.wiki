## Descrição do Projeto

O projeto Pereira Águas é um sistema voltado para o ramo de vendas de galões de água mineral de um mercado e tem como finalidade facilitar o processo de pedidos aos clientes, automatizando todo processo das vendas do produto, desde a parte do estoque até o pagamento.
O sistema contará com um controle do estoque para evitar transtornos com pedidos futuros e também mostrar estatísticas do número de vendas seja diário, mensal ou por período. Clientes do estabelecimento poderão se cadastrar junto ao sistema para ter salvo sua localização e acelerar o processo do pedido. O pagamento do produto poderá ser feito de várias formas a definir pelo gerente, que vai depender também da permissão dada ao usuário. 
O gerente do estabelecimento poderá cadastrar seus fornecedores e comparar preços, controlar seu estoque. O sistema mostra como está sendo a efetividade das vendas em um determinado tempo estabelecido pelo administrador além de indicar quando precisar de reposição de estoque.


## Requisitos Funcionais

| Código | Requisito | Descrição |
| --- | --- | --- |
| RF1 | Cadastrar Clientes | No cadastro de clientes deve ser informado nome, CPF, RG, endereço (rua, bairro e número da casa ), e telefone. Os clientes podem colocar seus nomes conhecidos pelos funcionários do mercado |
| RF2 | Alterar Clientes | Em caso de alguma mudança nos dados cadastrais dos clientes, tem a opção de alterar |
| RF3 | Excluir Clientes | O administrador poderá excluir clientes caso necessário |
| RF4 | Cadastrar Fornecedor | No cadastro de fornecedores deve ser informado nome e telefone |
| RF5 | Cadastro de Produtos | No cadastro do produto deve ser informado o nome e o preço do mesmo |
| RF6 | Alterar Produtos | Em caso de alguma mudança nos dados cadastrais das águas o administrador poderá alterar ou deletar |
| RF7 | Listagem de Produtos | Uma tabela com os tipos de águas à venda será exibido para o cliente |
| RF8 | Relatório de Vendas | O sistema deve mostrar um relátorio com o número de vendas seja diário, mensal ou por período |
| RF9 | Fazer Pedido | Qualquer cliente cadastrado poderá efetuar pedidos, desde que informe todos os dados corretos para evitar erro de entrega (Talvez o mercado trabalhe só em determinada parte da cidade). Os funcionários podem cadastrar pedidos quando não forem efetuados por meio da WEB. |
| RF10 | Listar Pedidos | Uma lista de pedidos ordenadas por horário de pedido será exibida também. |
| RF11 | Baixa no Estoque | Depois de efetuada a entrega dos pedidos e confirmado no sistema pelo administrador, o próprio sistema automaticamente já deve mostrar a quantidade atual. |
| RF12 | Efetuar Pagamento | O pagamento deverá ser a vista para os clientes normais. Os clientes “especiais” do estabelecimento tem a opção de pagamento especial. Também tem a opção de pagamento via cartão, porém só presencial no mercado |
| RF13 | Controle de Acesso | Usuários cadastrados no sistema terão um login e senha |

## Requisitos Não-Funcionais

| Código | Requisito | Descrição |
| --- | --- | --- |
| RNF1 | Compatibilidade | O sistema deve ser compatível com os sistemas operacionais Windows e Linux |
| RNF2 | Plataforma | O sistema será WEB e deve ser acessível via navegador |
| RNF3 | Segurança | Manter os dados dos clientes seguros |
| RNF4 | Usabilidade | O sistema deve ter uma inteface simples e fácil de usar |
