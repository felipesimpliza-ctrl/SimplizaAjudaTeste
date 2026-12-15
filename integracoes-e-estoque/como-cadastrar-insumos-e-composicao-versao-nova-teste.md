# Como cadastrar insumos e composição — versão nova (teste)

Insumo é tudo que o seu produto consome: ingrediente do lanche, a lata do refrigerante, a porção pronta. Cadastrando o insumo com a unidade certa e vinculando ao produto, cada venda baixa a quantidade exata do estoque.

> **Exemplo usado neste guia:** cadastrar a **carne bovina** em quilos e vincular **0,180** dela ao X-Burger, para cada lanche vendido baixar 180 g de carne.

### Antes de começar

* Você precisa entrar com o **usuário administrador** do Simpliza.
* Decida a unidade de cada insumo antes de cadastrar. Unidade errada é o erro que mais bagunça a baixa. As unidades disponíveis são **Kg**, **G**, **L**, **ML** e **UN**:
  * **UN:** item contado um a um, como bebida, doce e picolé.
  * **Kg:** ingrediente pesado, como carne, arroz e feijão. O cadastro e o consumo são sempre em quilos: comprou 500 g, informe **0,500**; o lanche usa 120 g, informe **0,120**.
  * **G, L e ML:** para controlar em gramas, litros ou mililitros, quando fizer mais sentido para a sua operação. Escolha uma unidade só por insumo e use a mesma no consumo do produto.

### Passo a passo

#### 1. Cadastre o insumo

1. Clique em **Estoque** e depois em **cadastro de insumos**.
2. Clique em **+ cadastrar insumo**.
3. Digite o **nome** do insumo já indicando a unidade, por exemplo **Carne bovina hambúrguer kg**.
4. Escolha a **unidade de medida**: Kg, G, L, ML ou UN.
5. Informe o **preço de custo**, a **quantidade em estoque** que você já tem e o **estoque mínimo** que quer manter.
6. Clique em **cadastrar**.
7. Repita para cada insumo: pão, queijo, molho, salada e o que mais o produto consumir.

Na lista de insumos você confere, por item: nome, quantidade em estoque, unidade, custo unitário, preço de venda e estoque mínimo.

#### 2. Vincule os insumos ao produto

1. Clique em **Cardápio** e depois em **Produtos**.
2. Abra a categoria do produto e clique em **editar**.
3. Na parte inferior, no campo **Selecione os insumos**, digite o nome do insumo e selecione.
4. Na janela que abre, digite a **quantidade que deve baixar** a cada venda:
   * Item unitário: **1**, como 1 pão ou 1 lata.
   * Ingrediente em quilo: a gramatura em quilos, como **0,180** para 180 g de carne.
   * Ingrediente em gramas, litros ou mililitros: a quantidade na mesma unidade do insumo, como **180** para 180 g de um insumo cadastrado em G.
5. Clique em **Salvar** logo abaixo para salvar o insumo no produto.
6. Para lançar mais insumos no mesmo produto, clique no campo ao lado do insumo já lançado e pesquise os demais. Um hambúrguer, por exemplo, leva carne, queijo e pão.
7. Com todos os insumos lançados, clique em **salvar** para salvar o produto.

{% hint style="warning" %}
São dois salvamentos: o do insumo na composição e o do produto. Se fechar sem salvar o produto, o vínculo se perde e a venda não baixa o estoque.
{% endhint %}

#### 3. Vincule insumo ao adicional, se ele consumir estoque

1. Clique em **Cardápio** e depois em **Adicionais**.
2. Identifique o adicional e clique em **editar**.
3. Em **Selecione os insumos**, escolha o insumo e informe quanto baixa quando o cliente pede aquele adicional.
4. Salve o adicional. Veja também [Como cadastrar adicionais](../cardapioeprodutos/como-cadastrar-adicionais-versao-nova-teste.md).

#### 4. Confira a composição

Na edição do produto, a composição mostra cada insumo vinculado com quantidade de consumo, quantidade em estoque, preço de custo e estoque mínimo. Confira se consumo e unidade batem com a sua receita antes de vender.

### Como saber que deu certo

1. Faça uma venda de teste do produto no PDV. Veja [Como fazer venda no balcão](../vendas-e-atendimento/como-fazer-venda-no-balcao-versao-nova-teste.md).
2. Confira a posição de estoque: cada insumo deve ter baixado exatamente a quantidade vinculada. No exemplo, a carne baixa **0,180 kg** por X-Burger vendido.
3. O controle completo, com movimentações e conferência, está em [Como controlar o estoque](como-controlar-o-estoque-versao-nova-teste.md).

### Se a baixa vier errada

Confira, nesta ordem:

* **Unidade do insumo:** ingrediente cadastrado em unidade, ou consumo digitado em gramas em vez de quilos, baixa 1000 vezes mais ou menos. Corrija para quilos com três casas: 180 g é **0,180**.
* **Quantidade de consumo:** confira na composição quanto cada venda está baixando de cada insumo.
* **Insumo faltando na composição:** ingrediente não vinculado não baixa. Vincule todos os itens da receita.
* **Produto simples x composto:** item produzido por você precisa estar como composto e com os ingredientes vinculados. Item de revenda fica como simples, com insumo de mesmo nome. Veja [Como cadastrar produtos e categorias](../cardapioeprodutos/como-cadastrar-produtos-e-categorias-versao-nova-teste.md).

Se continuar baixando errado, fale com o suporte já enviando print da composição do produto e dizendo quanto deveria baixar e quanto baixou. Nunca envie sua senha.

### Próximos passos

* [Como controlar o estoque](como-controlar-o-estoque-versao-nova-teste.md)
* [Como cadastrar produtos e categorias](../cardapioeprodutos/como-cadastrar-produtos-e-categorias-versao-nova-teste.md)
* [Como falar com o suporte](../comece-aqui/como-falar-com-o-suporte-versao-nova-teste.md)

***

_Última atualização: dezembro de 2026._
