Carrinho de Compras em React
Aplicação interativa feita com React, Vite e Tailwind CSS para praticar estado, eventos e imutabilidade.

Funcionalidades
Contador comuseState
Adicionar e remover produtos do carrinho
Cálculo do valor total
Feedback visual no botão ao adicionar um item
Checkout com validação do nome (borda vermelha e mensagem de erro)
Como executar
npm install
npm run dev
Reflexão
Por que não devemos mudar o estado diretamente (ex: carrinho.push(item)) e qual a importância do operador spread ( [...carrinho, item]) no React?
O React decide se precisa renderizar novamente comparando o valor novo do estado com o anterior pela referência. Altere carrinho.push(item)o mesmo array, então a referência não muda. Mesmo que a função atualizada seja chamada com esse array, o React entende que nada mudou e não pode atualizar a tela.

// Errado: altera o array que já está no estado
carrinho.push(item)
setCarrinho(carrinho)

// Certo: cria um novo array
setCarrinho([...carrinho, item])
O operador spread copia os itens para um novo array, com uma nova referência, e o React percebe a mudança. Manter o estado imutável também evita efeitos inesperados em outras partes do código que utilizam o valor anterior, e facilita encontrar erros.

O spread faz uma cópia rasa. Para alterar um objeto dentro do array, como a quantidade de um produto, também é preciso copiar o objeto: { ...item, quantidade: item.quantidade + 1 }.

Quando o novo estado depende do anterior, o ide
