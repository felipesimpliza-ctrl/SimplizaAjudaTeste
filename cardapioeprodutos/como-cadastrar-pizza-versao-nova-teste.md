# Como cadastrar pizza — versão nova (teste)

Pizza no Simpliza não é um produto comum: ela tem **tamanhos**, cada tamanho tem uma **quantidade de sabores** e o preço fica **em cada sabor, por tamanho**. Por isso o cadastro tem três partes, nesta ordem: categoria de pizza, tamanhos e sabores.

> **Exemplo usado neste guia:** criar a categoria **Pizzas**, cadastrar o tamanho **Grande** com quantidade de sabores **2** e cadastrar o sabor **Calabresa** por **R$ 50,00** nesse tamanho. Troque categoria, tamanho, quantidade e sabor pelos dados do seu estabelecimento.

## Antes de começar

* Você precisa entrar com o **usuário administrador** do Simpliza.
* Defina antes: os **tamanhos** que você vende, a **quantidade de sabores** de cada tamanho, os **sabores** e o **preço de cada sabor em cada tamanho**.
* Bordas e massas vêm depois dos tamanhos, porque são vinculadas a eles e têm preço por tamanho: [Como cadastrar bordas e massas](/broken/pages/04cdae6a1848fde4793243f9830d6b0946723681).

{% hint style="info" %}
**A ordem importa: categoria de pizza, tamanhos, sabores.** Sem uma categoria marcada como **item pizza**, o cadastro de tamanho não abre. E o tamanho precisa existir antes do sabor, porque o preço do sabor é preenchido por tamanho.
{% endhint %}

## Passo a passo

### 1. Entre no Simpliza

Acesse [pdvsimpliza.com.br](https://pdvsimpliza.com.br/) e entre com os dados de administrador do seu estabelecimento.

### 2. Cadastre a categoria de pizza

No menu, clique em **Cardápio** e depois em **Categorias**. Clique em **+ cadastrar categoria**.

No formulário **Cadastrar categoria**, preencha:

* **Nome:** como a categoria vai aparecer. Exemplo: `Pizzas`. Esse campo é obrigatório.
* **Item pizza:** marque essa caixinha. É essa marcação que libera o cadastro de tamanhos e sabores nessa categoria.
* **Site | cardápio digital**, **Qrcode mesa**, **Tablet** e **Garçom:** quatro seleções separadas. Em cada uma, não deixe em "selecionar": escolha **Disponível** ou **Indisponível** para aquele meio.

Ao marcar **item pizza**, os campos de cor da categoria somem do formulário: categoria de pizza não tem cor configurável nessa tela.

Confira o nome, a marcação **item pizza** e as quatro seleções e clique em **cadastrar**. Quando aparecer **"Categoria cadastrada com sucesso!"**, a categoria foi criada.

### 3. Cadastre os tamanhos

<figure><img src="../.gitbook/assets/categoria-pizza-teste-preenchida.png" alt=""><figcaption></figcaption></figure>

No menu, clique em **Cardápio** e depois em **Tamanhos**. Clique em **+ cadastrar tamanho**.

{% hint style="warning" %}
**Se aparecer o aviso "Atenção, não foi cadastrada nenhuma categoria de pizza!!", volte ao passo 2.** Sem categoria com **item pizza** marcado, clicar em **+ cadastrar tamanho** não abre formulário nenhum. Cadastre a categoria de pizza primeiro.
{% endhint %}

No formulário **Cadastrar tamanho pizza**, preencha:

* **Nome do tamanho:** como o tamanho vai aparecer. Exemplo: `Grande`. Campo obrigatório.
* **Qtd sabor:** quantidade de sabores desse tamanho. Exemplo: `2`. Campo obrigatório.
* **Selecione as categorias que este sabor será adicionado:** marque a categoria de pizza em que esse tamanho será usado. Exemplo: **Pizzas**. Apesar do texto falar "sabor", é aqui que o tamanho é vinculado à categoria.

Não há campo de preço no tamanho: o preço fica no sabor, por tamanho. Clique em **cadastrar**. Quando aparecer **"Tamanho cadastrado com sucesso!"**, o tamanho foi criado. Repita para cada tamanho que você vende.

{% hint style="warning" %}
A tela de tamanhos avisa: **"Ao excluir um tamanho que já possui sabores cadastrados, você precisará atualizar manualmente o preço desse novo tamanho em cada sabor."** Antes de excluir um tamanho em uso, confira o preço dele em todos os sabores.
{% endhint %}

<figure><img src="../.gitbook/assets/tamanho-teste-preenchido.png" alt=""><figcaption></figcaption></figure>

### 4. Cadastre os sabores

No menu, clique em **Cardápio** e depois em **Produtos**. Clique na categoria de pizza e depois em **+ novo item**.

O formulário do sabor é diferente do produto comum. Preencha:

* **Selecione a categoria que o produto pertence:** escolha a categoria de pizza, mesmo que você já esteja dentro dela. Exemplo: **Pizzas**.
* **Nome do item:** nome do sabor. Exemplo: `Calabresa`.
* **Site | cardápio digital/QRCode:** seleção única de disponibilidade. Não deixe em "selecionar": escolha **Disponível** ou **Indisponível**.
* **Preço por tamanho:** aparece um campo para cada tamanho vinculado, com o nome do tamanho. Exemplo: no campo **Grande**, preencha `50,00`. Confira o preço de cada tamanho, porque é esse valor que entra no pedido.
* **Selecione a impressora onde o produto será impresso:** selecione a impressora do sabor ou **Não imprimir**.
* **Descrição do produto que vai aparecer no site:** descrição breve do sabor. Exemplo: `Calabresa, cebola e mussarela`.
* **Imagem:** clique em **"clique aqui para selecionar uma imagem"** para adicionar a foto. A imagem ideal indicada na tela é de **300px por 300px**.

Clique em **Criar novo produto**. Repita para cada sabor, sempre dentro da categoria de pizza.

{% hint style="info" %}
**Salvar sabor não mostra mensagem de sucesso.** O formulário limpa os campos e o sabor aparece na lista da categoria, atrás do formulário. Confira o sabor na lista antes de cadastrar de novo, para não duplicar. Na lista da categoria de pizza, cada sabor tem **editar**, **duplicar**, **desativar** e **excluir**.
{% endhint %}

<figure><img src="../.gitbook/assets/sabor-teste-preenchido.png" alt=""><figcaption></figcaption></figure>

## Como saber que deu certo

Confira as três partes e depois teste no PDV:

1. Em **Cardápio > Categorias**, confira a categoria de pizza criada com **item pizza** marcado.
2. Em **Cardápio > Tamanhos**, confira cada tamanho, a quantidade de sabores e a categoria vinculada.
3. Em **Cardápio > Produtos**, clique na categoria de pizza e confira os sabores na lista.
4. No PDV, abra o caixa e, no **Balcão**, clique na categoria **Pizza**. O montador pede nesta ordem: **Tamanho e quantidade**, **Categoria da Pizza**, **Sabores da pizza**, observações da pizza e o botão **Bordas & Massas**. A categoria só aparece para escolher depois que você escolhe o tamanho. Ao escolher o sabor, o botão **Monte sua pizza** vira o botão de lançar com o valor, por exemplo **Lançar R$50.00**.

Depois, cadastre bordas e massas vinculadas aos tamanhos em [Como cadastrar bordas e massas](/broken/pages/04cdae6a1848fde4793243f9830d6b0946723681).

<figure><img src="../.gitbook/assets/pdv-montador-pizza.png" alt=""><figcaption></figcaption></figure>

## Se a pizza não ficar como você vende

Confira, nesta ordem:

* **Apareceu o aviso de que não há categoria de pizza?** Nenhuma categoria está com **item pizza** marcado, e sem isso o tamanho não cadastra. Volte ao passo 2.
* **O tamanho está vinculado à categoria de pizza?** Confira em **Cardápio > Tamanhos**, na edição do tamanho.
* **O preço de cada tamanho está certo no sabor?** O preço fica por tamanho dentro de cada sabor. Confira em **Cardápio > Produtos**, editando o sabor.
* **Você cadastrou o sabor duas vezes?** Como salvar sabor não mostra mensagem de sucesso, confira a lista da categoria antes de repetir o cadastro.
* **No PDV, a categoria da pizza não aparece?** No montador, escolha primeiro o tamanho: a **Categoria da Pizza** aparece depois dessa escolha.

Se mesmo assim a pizza não ficar como você vende, fale com o suporte e já envie prints da categoria, do tamanho e do sabor cadastrados. Isso agiliza muito a análise. Não envie sua senha.

## Próximos passos

* [Como cadastrar bordas e massas](/broken/pages/04cdae6a1848fde4793243f9830d6b0946723681)
* [Como cadastrar adicionais](/broken/pages/ac7e9bc990c54ab009f482852f90a079f3174d9b)
* [Como ordenar categorias, itens e adicionais](/broken/pages/81a75fe5efaabffef4b8f88a91347e2f7345b2e1)

***

_Última atualização: dezembro de 2026._
