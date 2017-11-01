##Modelo Relacional e Dicionario de Dados

Modelo Relacional
	Gerente (RG, nome, telefone);
	Produto (cod_prod,nome,preco,cod_estoque,RG_gerente);
	Estoque(cod,quantidadeProd);	
	Fornecedor(cod_fornecedor, nome, telefone);
Endereco (numero, rua ,bairro, cidade)
Cliente (codigo, cpf, rg, apelido, nome, email, telefone, num_endereco);
Pagamento (cod_Paga, valor ,tipo);
	Pedido (IDpedido, quantidade, cod_cliente, cod_Paga, RG_gerente);
	ProdutoPedido(cod_prod, IDpedido);
	FornecedorProd (cod_fornecedor, cod_prod);

#Obs: os atributos em vermelho são chaves estrangeiras.
