# Como instalar a impressora — versão nova (teste)

Para o Simpliza imprimir pedidos e comprovantes, são três partes: a impressora ligada e reconhecida pelo computador, o cadastro dela no sistema e o programa Simprinter aberto no computador do caixa ou da produção. Neste passo a passo, você faz a ligação, cadastra a impressora e vincula os produtos.

> **Exemplo usado neste guia:** uma impressora de produção chamada **PRODUCAO**, com papel de **80mm**, imprimindo os itens da cozinha. Troque nome e tamanho pelos do seu estabelecimento.

## Antes de começar

* Entre com o **usuário administrador** do Simpliza.
* Tenha a impressora, o cabo de energia, a bobina de papel e o cabo USB em mãos. Modelos atendidos são os ligados por **USB ou rede**; impressora só **Bluetooth não é atendida**.
* Saiba o tamanho do papel: **80mm** (padrão) ou **58mm** (reduzido).

{% hint style="info" %}
Cadastrar a impressora no sistema não liga ela ao computador. A ligação física é feita pelo cabo e pelo driver, e a impressão automática depende do Simprinter: [Como instalar o Simprinter](como-instalar-o-simprinter-versao-nova-teste.md).
{% endhint %}

## Passo a passo

### 1. Ligue a impressora ao computador

1. Coloque a bobina de papel e feche a tampa.
2. Ligue o cabo de energia na tomada e o cabo USB na parte de trás da impressora e em uma porta USB traseira do computador.
3. Ligue a impressora pelo botão frontal e confira a luz de energia acesa.

### 2. Confira se o computador reconheceu

1. No Windows, aperte **Win + R**, digite `control printers` e clique em **OK**.
2. Procure o modelo da sua impressora na lista, por exemplo **MP-4200 TH** ou **TM-T20**.
3. Se ela não aparecer, confira o cabo USB nas duas pontas, tente outra porta USB traseira e, se tiver, outro cabo.

### 3. Instale o driver do modelo, se precisar

Se a impressora não foi reconhecida, instale o driver do fabricante para o seu modelo — por exemplo Bematech MP-4200TH, Epson TM-T20 ou Taicon/POS — escolhendo a interface **USB** e a porta local quando o instalador pedir. Ao final, aceite imprimir a **página de teste** se o instalador oferecer: se ela sair, a ligação com o computador está funcionando.

{% hint style="warning" %}
Baixe o driver só do fabricante ou do link que o suporte indicar para o seu modelo. Não instale driver de modelo diferente achando que serve: ele pode fazer a impressão sair cortada ou nem sair.
{% endhint %}

### 4. Cadastre a impressora no Simpliza

1. No menu, clique em **Configurações** e depois em **impressoras**.
2. Clique em **+ nova impressora**.
3. Preencha o **Nome**, por exemplo `PRODUCAO`, e o **Tamanho**: **Padrão 80mm** ou **Reduzido 58mm**.
4. Clique em **cadastrar**.

<figure><img src="../.gitbook/assets/editar-impressora.png" alt=""><figcaption></figcaption></figure>

Na lista, cada impressora mostra nome, itens vinculados, tamanho do layout e ações. Repare que podem existir impressoras com papéis diferentes: uma **CAIXA**, para comprovantes, e uma **PRODUCAO**, para os pedidos da cozinha.

### 5. Vincule os produtos

1. Na lista de impressoras, clique em **vincular produtos** na impressora desejada.
2. Marque os produtos que devem sair nela e salve.
3. Confira também no cadastro de cada produto: o campo **selecione a impressora onde o produto será impresso** precisa estar preenchido — ele é obrigatório. Escolha a impressora de produção ou **Não imprimir** para item que não vai para a cozinha.

## Como saber que deu certo

1. A página de teste do driver saiu na impressora certa.
2. A impressora aparece em **Configurações > impressoras** com nome e tamanho certos.
3. Faça uma venda de teste com um produto vinculado e confira a impressão automática com o Simprinter aberto.

## Se não imprimir

* **Computador não reconhece:** volte ao cabo USB, à porta traseira e ao driver do modelo.
* **Página de teste sai, mas o pedido não:** o problema tende a estar no Simprinter ou no vínculo do produto. Veja [A impressora não imprime](impressora-nao-imprime-versao-nova-teste.md).
* **Sai na impressora errada:** confira o vínculo de produtos e se outro computador está usando o mesmo usuário de caixa — cada computador deve ter o seu próprio usuário.

Se mesmo assim não resolver, fale com o suporte e já envie o modelo da impressora, um print da tela de impressoras e diga se a página de teste saiu. Não envie sua senha.

## Próximos passos

* [Como instalar o Simprinter](como-instalar-o-simprinter-versao-nova-teste.md)
* [A impressora não imprime](impressora-nao-imprime-versao-nova-teste.md)
* [Como cadastrar produtos e categorias](../cardapioeprodutos/como-cadastrar-produtos-e-categorias-versao-nova-teste.md)

***

_Última atualização: dezembro de 2026._
