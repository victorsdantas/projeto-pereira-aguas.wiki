## Modelo Relacional e Dicionario de Dados

### Diagrama Entidade Relacionamento
![](https://github.com/victorsdantas/projeto-pereira-aguas/blob/master/imagens/PereraAguas.jpg)

### Modelo Relacional

Gerente (**RG**, nome, telefone);

Produto (**cod_prod**,nome,preco,qunatidade,_cod_estoque,RG_gerente_);

Estoque(**cod**,quantidadeProd);

Fornecedor(**cod_fornecedor**, nome, telefone);

Endereco (_**cod_cliente**_, numero, rua ,bairro, cidade);

Cliente (**codigo**, cpf, rg, apelido, nome, email, telefone);

Pagamento (**cod_Paga**, valor ,tipo);

Pedido (**IDpedido**, quantidade, _cod_cliente, cod_Paga, RG_gerente_);

ProdutoPedido(_**cod_prod**_, _**IDpedido**_);

FornecedorProd (_**cod_fornecedor**_, _**cod_prod**_);

### Obs: os atributos em italico são chaves estrangeiras.

### Dicionario de Dados

## Gerente
|Campo Logico|Campo Fisico|Tipo|PK|FK|Restrições|Observações|
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |