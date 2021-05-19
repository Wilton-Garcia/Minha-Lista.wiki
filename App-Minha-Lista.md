## Resumo de idéia.

	É necessário a criação de um aplicativo de gerencia de listas para a plataforma nativa iOS. Nesse aplicativo deve ser possível
 adicionar múltiplas listas e em cada lista deve ser possível criar adicionar múltiplos itens. Deve ser possível marcar/desmarcar um item 
como concluído. Deve ser possível visualizar a quantidade total de itens de uma lista, assim como os itens concluídos dessa lista.

## Requisitos Funcionais
	
	**RF-01 – CRUD de Lista**
Deve ser possível criar, atualizar ou deletar uma lista de itens, toda lista tem a propriedade obrigatória [nome  da lista].
	Uma lista quando é criada não tem nenhum item por definição.

	**RF-02 – CRUD de Itens**
Deve ser possível adicionar, atualizar ou deletar um item de uma lista, todo item tem duas propriedades [nome do item, concluído] sendo que quando estamos criando um item para adicionar em uma lista a única propriedade obrigatória é [nome do item]
	Um item só pode ser criado dentro de uma lista;
	Um item quando criado, é criado com a propriedade [concluído] marcado como falsa;
	
