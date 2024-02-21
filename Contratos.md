Itens: César

Carrinho: Lucas

Pagamento: Fábio

***


Contrato do produto:

`id: String`

`nome: String`

`quantidadeEstoque: Long`

`valor: BigDecimal`

`descricao: String`

`imagens: List<String>`


***

Contrato do carrinho:

`id: String`

`usuarioId: String`

`produtos: List<String>`

`status: StatusCarrinho(ENUM)`

`valorTotal: BigDecimal`


Status do carrinho: EM_PROGRESSO, ITENS_CONFIRMADOS, PAGO


***

Contrato do pagamento:

`id: String`

`carrinhoId: String`

`statusPagamento: StatusPagamento(ENUM)`

`formaPagamento: FormaPagamento(ENUM)`


Status do pagamento: CONFIRMADO, RECUSADO
Forma de pagamento: PIX, BOLETO, CARTAO_CREDITO


