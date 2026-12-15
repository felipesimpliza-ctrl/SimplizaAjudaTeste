# Como conferir o caixa — versão nova (teste)

A conferência é a revisão do caixa já fechado, feita pelo administrativo: você compara o valor que o sistema calculou com o valor que o operador informou no fechamento e registra o valor conferido. É esse valor conferido que alimenta o financeiro.

> **Exemplo usado neste guia:** conferir o caixa de ontem, comparando dinheiro, cartão e PIX antes de liberar o financeiro. Troque o período pelo que você precisa revisar.

## Antes de começar

* Você precisa entrar no **administrativo** com o usuário **adm**.
* O caixa do turno já precisa ter sido fechado no PDV: [Como abrir e fechar o caixa](como-abrir-e-fechar-o-caixa-versao-nova-teste.md). Caixa ainda aberto não aparece para conferência.

## Passo a passo

### 1. Abra a conferência de caixa

No administrativo, clique em **Financeiro** e depois em **Conferência de caixa**. A tela lista os caixas abertos e fechados, com as colunas **Data**, **Operador**, **Abertura**, **Reforço**, **Venda Dinheiro**, **Retirada**, **Total Dinheiro**, **Débito**, **Crédito**, **PIX**, **Taxa Serviço**, **Total Vendido**, **Conferido** e **Status**.

Use o filtro de período para encontrar o caixa do dia que você quer conferir — no exemplo, o de ontem. A tela também tem **Buscar** e **Exportar Excel**.

### 2. Veja o histórico do caixa

Clique no ícone de relógio do caixa para ver todo o histórico dele em uma linha do tempo: abertura, movimentações e fechamento. É o lugar para entender de onde veio cada valor antes de conferir.

### 3. Confira os valores

Clique no ícone de conferência do caixa. O sistema apresenta, para cada forma de recebimento:

* **Valor automático:** o valor que o sistema calculou a partir das vendas recebidas no período.
* **Valor informado:** o valor que o operador de caixa informou na hora de fechar.
* **Valor conferido:** o valor que você, no administrativo, revisa e informa nesta conferência.
* **Diferença:** quando os valores não batem, o sistema mostra a diferença nesta coluna.

Preencha o **Valor conferido** de cada forma de recebimento com o valor que você validou — dinheiro contado, cartão e PIX comparados com os comprovantes.

{% hint style="warning" %}
Confira com calma antes de finalizar: depois de conferido, não dá para alterar as informações da conferência. E é o valor conferido que define o lançamento no financeiro.
{% endhint %}

### 4. Entenda o que entra no financeiro

Ao conferir, o sistema gera os lançamentos a partir do valor conferido:

* Para o **dinheiro**, gera um **conta a receber quitado** com o valor conferido.
* Para **cartões e demais formas**, gera um **conta a receber em aberto**, para você quitar quando o valor entrar na sua conta.

Você acompanha esses lançamentos em [Como cadastrar contas a receber](como-cadastrar-contas-a-receber-versao-nova-teste.md).

## Consultar o histórico de vendas e movimentações

Para investigar um valor específico, use **Operações de caixa** no PDV: é o histórico completo daquele caixa, aberto em uma nova aba. Dá para filtrar por tipo de documento, tipo de venda (balcão, comanda, delivery, mesa, site de pedidos, totem e integrações), forma de pagamento, status da venda (finalizadas, não concluídas, canceladas, abertura, sangria, reforço, fechamento), operador e período, além de buscar e exportar para Excel. A tabela mostra ações, data, operador, tipo e status da venda, tipo de documento, consumidor, senha e valor; nas ações você vê os detalhes de cada venda.

<figure><img src="../.gitbook/assets/pdv-operacoes-caixa.png" alt=""><figcaption></figcaption></figure>

## Como saber que deu certo

1. O caixa aparece na lista de **Conferência de caixa** com os valores de abertura, vendas, formas de pagamento e total vendido.
2. Na conferência, **Valor automático**, **Valor informado** e **Valor conferido** estão preenchidos, e a coluna **Diferença** mostra zero — ou a diferença que você identificou e sabe explicar.
3. Os lançamentos gerados aparecem em contas a receber: dinheiro quitado e demais formas em aberto.

## Se os valores não baterem

Confira, nesta ordem:

* **O caixa não aparece na lista?** Confira o filtro de período e se o caixa já foi fechado no PDV. Caixa aberto ainda não entra para conferência.
* **Deu diferença no dinheiro?** Compare abertura + reforço + vendas em dinheiro − retirada com o valor informado, e veja no histórico (ícone de relógio) se toda sangria e todo reforço foram registrados com motivo.
* **Deu diferença em cartão ou PIX?** Compare venda a venda em **Operações de caixa**, filtrando pela forma de pagamento e pelo período do turno.
* **O operador fechou com valor errado?** O fechamento não pode ser corrigido, mas você pode reinformar o valor correto no **Valor conferido** desta conferência.
* **Errou na conferência já finalizada?** Não há como alterar a conferência. A correção é feita pelo financeiro, excluindo e refazendo os documentos a receber manualmente — se não tiver certeza de como fazer, fale com o suporte antes.

Se mesmo assim não identificar a diferença, fale com o suporte e envie um print da tela de conferência com os valores visíveis. Não envie sua senha.

## Próximos passos

* [Como abrir e fechar o caixa](como-abrir-e-fechar-o-caixa-versao-nova-teste.md)
* [Como fazer reforço e retirada do caixa](como-fazer-reforco-e-retirada-do-caixa-versao-nova-teste.md)
* [Como cadastrar contas a receber](como-cadastrar-contas-a-receber-versao-nova-teste.md)
* [Como ver o extrato e o DRE](como-ver-extrato-e-dre-versao-nova-teste.md)

***

_Última atualização: dezembro de 2026._
