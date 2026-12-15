# Como cadastrar produtos e categorias — versão nova (teste)

Categoria é o grupo que organiza o seu cardápio, como Lanches, Pizzas ou Bebidas. Produto é o item vendido dentro de uma categoria, como um X-Burger dentro de Lanches. Neste passo a passo, você cadastra primeiro a categoria e depois o produto.

> **Exemplo usado neste guia:** criar a categoria **Lanches** e cadastrar o produto **X-Burger**, por **R$ 25,00**. O preço é só um exemplo: troque nome, categoria e valor pelos dados do seu estabelecimento.

## Antes de começar

* Você precisa entrar com o **usuário administrador** do Simpliza.
* Defina as **categorias** antes dos produtos: o produto é cadastrado dentro de uma categoria.
* Separe a **descrição**, o **preço de venda** e uma **foto do seu próprio produto**.
* Para a foto, a imagem ideal indicada na tela é de **300px por 300px**.
* Saiba qual **impressora** deve imprimir o produto. Esse campo é obrigatório no cadastro; se o produto não deve imprimir, a opção é **Não imprimir**.

{% hint style="info" %}
**A ordem de cadastro importa.** Cadastre as categorias, depois os produtos e só então os [adicionais](/broken/pages/12240f9578d774ac5099090cb2c4530074b2200a), as [observações](/broken/pages/d200f2a6d4ce98d216255dc670fde8948f8b4513) e as [etapas](/broken/pages/757b0fe16a369111de77434d779e937d69151e4b). Assim, quando você montar as escolhas do cliente, tudo o que elas usam já existe.
{% endhint %}

## Passo a passo

### 1. Entre no Simpliza

Acesse [pdvsimpliza.com.br](https://pdvsimpliza.com.br/) e entre com os dados de administrador do seu estabelecimento.

### 2. Cadastre a categoria

No menu, clique em **Cardápio** e depois em **Categorias**. Clique em **+ cadastrar categoria**.

### 3. Preencha os dados da categoria

No formulário **Cadastrar categoria**, preencha cada campo:

* **Nome:** como a categoria vai aparecer no seu cardápio. Exemplo: `Lanches`. Esse campo é obrigatório.
* **Item pizza:** deixe desmarcado para uma categoria comum. Marque somente na categoria de pizza: veja [Como cadastrar pizza](/broken/pages/54361fe73f2fadede7380652f64bb3b60987cd22).
* **Site | cardápio digital**, **Qrcode mesa**, **Tablet** e **Garçom:** são quatro seleções separadas. Em cada uma, não deixe em "selecionar": escolha **Disponível** ou **Indisponível** para aquele meio.
* **Escolha a cor da fonte** e **Escolha a cor de fundo:** cores da categoria. Os padrões são fonte `#000000` e fundo `#e6f5ff`. Para voltar aos padrões, clique em **Resetar padrão**.

Confira o nome e as quatro seleções e clique em **cadastrar**. Quando aparecer **"Categoria cadastrada com sucesso!"**, a categoria foi criada. O formulário continua aberto atrás da mensagem, com o nome limpo, pronto para cadastrar outra categoria se você quiser.

### 4. Abra a tela de produtos e escolha a categoria

<figure><img src="../.gitbook/assets/categoria-teste-preenchida.png" alt=""><figcaption></figcaption></figure>

No menu, clique em **Cardápio** e depois em **Produtos**. As categorias aparecem à esquerda: clique na categoria onde o produto vai ficar. Exemplo: **Lanches**.

### 5. Comece o cadastro do produto

Clique em **+ novo item**. No formulário **Cadastrar novo produto**, preencha:

* **Nome do item:** o nome do produto. Exemplo: `X-Burger`. Esse campo é obrigatório.
* **Valor do item:** o preço do produto. Exemplo: `25,00`.
* **Tipo de venda:** **quilo**, para venda por peso, ou **unidade**, para venda por unidade. O formulário já vem com **unidade**.
* **Código de barras:** preencha se o produto usa código de barras.
* **Garçom**, **site de pedidos**, **qrcode na mesa** e **tablet:** quatro seleções separadas, todas já vêm em **Disponível**. Mude para **Indisponível** nos meios em que o produto não deve ficar disponível.
* **Selecione a impressora onde o produto será impresso:** campo obrigatório. Selecione a impressora de produção do produto ou **Não imprimir**, se ele não deve imprimir. Se esse campo ficar vazio, o sistema destaca o campo e mostra **"Selecione um item da lista."**
* **Descrição do produto que vai aparecer no site:** descrição breve do que compõe o produto. Exemplo: `Hambúrguer, queijo, alface, tomate e molho da casa`.
* **Produto simples ou produto composto:** **Produto simples** já vem selecionado e, como explica a própria tela, um insumo com o mesmo nome é criado e vinculado automaticamente. **Produto composto** é para produto montado a partir de insumos vinculados, mostrados em **Composição do produto / Insumos vinculados** com nome, quantidade de consumo, quantidade em estoque, preço de custo e estoque mínimo.

### 6. Adicione a foto do produto

<figure><img src="../.gitbook/assets/produto-teste-preenchido.png" alt=""><figcaption></figcaption></figure>

Clique em **"clique aqui para selecionar uma imagem"** e escolha a foto, de preferência com **300px por 300px**, tamanho ideal indicado na tela.

{% hint style="warning" %}
Use sempre **foto do seu próprio produto**. Imagem retirada da internet pode ter direitos autorais de outra pessoa.
{% endhint %}

### 7. Conclua o cadastro do produto

Confira nome, valor, tipo de venda, disponibilidade, impressora, descrição e foto e clique em **Criar novo produto**.

Quando aparecer **"Produto cadastrado com sucesso!"**, o produto foi criado. Na lista da categoria, confira nome, preço, unidade e estoque.

## Como saber que deu certo

<figure><img src="../.gitbook/assets/produto-teste-sucesso.png" alt=""><figcaption></figcaption></figure>

1. Em **Cardápio > Produtos**, clique na categoria e confira o produto na lista, com nome e preço certos.
2. Para testar no PDV, primeiro abra o caixa: sem abrir o caixa, o PDV não mostra a tela de produtos. Depois, no **Balcão**, confira se a categoria e o produto aparecem para lançar no pedido.

## Para editar, duplicar, desativar ou excluir um produto

Na lista em **Cardápio > Produtos**, cada item tem **editar**, **duplicar**, **desativar** e **excluir**. Como explica a ajuda da própria tela, ao **desativar**, o item deixa de aparecer no PDV e no site de pedidos, mas continua cadastrado no sistema.

É também na **edição** do produto comum que fica o botão para criar etapa de escolha: veja [Como cadastrar etapas](/broken/pages/757b0fe16a369111de77434d779e937d69151e4b).

## Se o produto não aparecer ou não salvar

Confira, nesta ordem:

* **A impressora foi selecionada?** Se aparecer **"Selecione um item da lista."**, selecione a impressora de produção ou **Não imprimir** e tente de novo.
* **Você cadastrou na categoria certa?** Em **Cardápio > Produtos**, clique na categoria à esquerda e veja se o produto está lá.
* **As seleções de disponibilidade estão como você queria?** Confira **garçom**, **site de pedidos**, **qrcode na mesa** e **tablet** no produto, e as quatro seleções da categoria.
* **Você clicou em Criar novo produto e viu a mensagem de sucesso?** O cadastro termina com **"Produto cadastrado com sucesso!"**.
* **A foto não subiu?** Tente uma imagem de **300px por 300px**, tamanho ideal indicado na tela.

Se mesmo assim o produto não aparecer, fale com o suporte e já envie um print da tela de cadastro do produto e um print do lugar onde ele deveria aparecer. Isso agiliza muito a análise. Não envie sua senha.

## Próximos passos

* [Como cadastrar adicionais](/broken/pages/12240f9578d774ac5099090cb2c4530074b2200a)
* [Como cadastrar observações](/broken/pages/d200f2a6d4ce98d216255dc670fde8948f8b4513)
* [Como cadastrar etapas](/broken/pages/757b0fe16a369111de77434d779e937d69151e4b)
* [Como ordenar categorias, itens e adicionais](/broken/pages/dde62c8f4ce5ef41c43415b4d0065b8829f82122)

***

_Última atualização: dezembro de 2026._
