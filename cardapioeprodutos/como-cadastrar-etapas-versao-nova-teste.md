# Como cadastrar etapas — versão nova (teste)

Etapa é a pergunta de escolha que aparece ao montar o pedido, como "Quer algum adicional?" ou "Escolha o tipo de hambúrguer". As opções de resposta são os adicionais e as observações já cadastrados. Neste passo a passo, você cria a etapa dentro de um produto já cadastrado e define quantas opções podem ser escolhidas.

> **Exemplo usado neste guia:** no produto **X-Burger**, criar a etapa **"Quer algum adicional?"**, com as opções **Bacon extra** e **Sem cebola**, quantidade mínima **0** e máxima **2**. Assim, dá para seguir sem escolher ou escolher até duas opções. Troque produto, pergunta e opções pelos dados do seu estabelecimento.

## Antes de começar

* Você precisa entrar com o **usuário administrador** do Simpliza.
* A **categoria** e o **produto** já precisam estar cadastrados: [Como cadastrar produtos e categorias](/broken/pages/3829a46fbb62224fd182ae929616d343d4d584c4).
* Os **adicionais** e as **observações** que serão opções já precisam estar cadastrados e vinculados à categoria do produto: [Como cadastrar adicionais](/broken/pages/ac7e9bc990c54ab009f482852f90a079f3174d9b) e [Como cadastrar observações](/broken/pages/2f92b76635bf6a12bb5a26c1b334490b5c347bc3). Na etapa, as opções mostradas são as vinculadas à categoria do produto.
* Defina a **pergunta** da etapa e as quantidades mínima e máxima de escolha.

{% hint style="info" %}
**A etapa é criada na edição do produto, não na criação.** Ao cadastrar um produto novo, o botão de etapa ainda não aparece. Primeiro crie o produto, depois abra a edição dele para montar a etapa. Em sabor de pizza, a edição não tem botão de etapa.
{% endhint %}

## Passo a passo

### 1. Entre no Simpliza

Acesse [pdvsimpliza.com.br](https://pdvsimpliza.com.br/) e entre com os dados de administrador do seu estabelecimento.

### 2. Abra a edição do produto

No menu, clique em **Cardápio** e depois em **Produtos**. Clique na categoria do produto, localize o produto e clique em **editar**. Exemplo: categoria **Lanches**, produto **X-Burger**.

### 3. Abra a criação da etapa

Na tela **Editar produto**, abaixo das opções de produto simples/composto, clique em **criar etapa**. Abre a janela **Criar etapas**.

### 4. Configure a etapa

Preencha cada campo:

* **Nome da Etapa:** a pergunta que vai aparecer. Exemplo: `Quer algum adicional?`. O nome aparece como título do bloco enquanto você digita.
* **Qtd. Mínima:** quantidade mínima de opções da etapa. Use **0** para a escolha ser opcional, como no exemplo.
* **Qtd. Máxima:** quantidade máxima de opções. Exemplo: `2`.
* **Qtd. Máxima por Item:** campo de limite por opção. No cadastro de exemplo ele ficou vazio e, ao reabrir a etapa, apareceu como **0**.
* **Descrição da etapa:** texto opcional para explicar a etapa. Pode ficar em branco.
* **Selecione adicional e/ou observação:** escolha a primeira opção. Exemplo: **Bacon extra**. Ao lado fica o campo **Valor**: no exemplo, o adicional entrou com o valor do cadastro dele e a observação entrou com valor **0**.
* Para incluir outra opção, clique em **+ adicionar item** e selecione a próxima. Exemplo: **Sem cebola**. Cada opção tem um botão **excluir** para tirar aquela linha.

Confira pergunta, quantidades, opções e valores.

{% hint style="warning" %}
Confira a **Qtd. Mínima** antes de salvar. No PDV, a etapa mostra "Quantidade mínima" e "Quantidade máxima" para quem está montando o pedido. Para etapa opcional, deixe a mínima em **0**.
{% endhint %}

<figure><img src="../.gitbook/assets/etapa-teste-preenchida.png" alt=""><figcaption></figcaption></figure>

### 5. Adicione outra etapa, se precisar

Para criar outra pergunta no mesmo produto, clique em **adicionar uma nova etapa** e configure a nova etapa do mesmo jeito.

### 6. Salve a etapa e depois o produto

Clique em **salvar** na janela da etapa. Depois, na tela de edição do produto, clique em **salvar** de novo.

{% hint style="info" %}
**Salvar a etapa não mostra mensagem de sucesso.** A janela simplesmente fecha, e o salvar do produto também. Para confirmar, reabra a edição do produto: o botão passa a se chamar **editar etapa**. Abrindo ele, você confere pergunta, quantidades, opções e valores. Nessa tela também aparece o botão **excluir etapa**.
{% endhint %}

## Como saber que deu certo

<figure><img src="../.gitbook/assets/etapa-teste-conferencia.png" alt=""><figcaption></figcaption></figure>

Faça o teste no PDV:

1. Abra o caixa. Sem abrir o caixa, o PDV não mostra a tela de produtos.
2. No **Balcão**, selecione o produto. Exemplo: **X-Burger**.
3. Confira se a etapa abre com a pergunta, a quantidade mínima e a máxima, e as opções certas.
4. Selecione as opções e confira o total do item: no exemplo, X-Burger de R$ 25,00 + Bacon extra de R$ 6,00 + Sem cebola sem valor = **R$ 31,00**, com o adicional e a observação como linhas do pedido.
5. Na etapa do PDV, **Limpar Etapa** limpa a escolha e **Finalizar** confirma só aquele item no pedido.

## Se a etapa não aparecer ou a opção faltar

<figure><img src="../.gitbook/assets/pdv-etapa-selecionada.png" alt=""><figcaption></figcaption></figure>

Confira, nesta ordem:

* **Você está editando um produto comum já cadastrado?** O botão **criar etapa** fica na edição do produto, não na criação. Em sabor de pizza, a edição não tem esse botão.
* **A opção está vinculada à categoria do produto?** A lista da etapa mostra adicionais e observações vinculados à categoria daquele produto. Se a opção não aparece para selecionar, confira a categoria marcada no cadastro dela.
* **Você salvou a etapa e o produto?** Faça os dois salvamentos, nessa ordem. Como não aparece mensagem de sucesso, reabra a edição e procure o botão **editar etapa** para confirmar.
* **Você criou a etapa no produto certo?** A etapa fica dentro do produto editado.
* **As quantidades estão como você queria?** Confira **Qtd. Mínima** e **Qtd. Máxima** em **editar etapa**. Para etapa opcional, a mínima é **0**.

Se mesmo assim a etapa não aparecer, fale com o suporte e já envie um print da configuração da etapa e um print do produto no PDV. Isso agiliza muito a análise. Não envie sua senha.

## Próximos passos

* [Como cadastrar adicionais](/broken/pages/ac7e9bc990c54ab009f482852f90a079f3174d9b)
* [Como cadastrar observações](/broken/pages/2f92b76635bf6a12bb5a26c1b334490b5c347bc3)
* [Como cadastrar produtos e categorias](/broken/pages/3829a46fbb62224fd182ae929616d343d4d584c4)
* [Como ordenar categorias, itens e adicionais](/broken/pages/81a75fe5efaabffef4b8f88a91347e2f7345b2e1)

***

_Última atualização: dezembro de 2026._
