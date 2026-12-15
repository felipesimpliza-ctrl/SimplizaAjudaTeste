# Como abrir e fechar o caixa — versão nova (teste)

O caixa controla o dinheiro do turno: você abre informando o valor inicial da gaveta, vende durante o dia e, no fim, conta o dinheiro e fecha informando os valores de cada forma de pagamento. Sem abrir o caixa, o PDV não libera as telas de venda.

> **Exemplo usado neste guia:** abrir o caixa com **R$ 100,00** de troco inicial e fechar no fim do dia conferindo dinheiro, cartão e PIX. Troque pelos valores do seu estabelecimento.

## Antes de começar

* Você precisa entrar no **PDV** com o usuário de caixa.
* Conte o dinheiro que já está na gaveta antes de abrir: esse é o **valor de abertura**.
* Para fechar, finalize antes todas as vendas do dia. Não feche o caixa com pedido ainda em aberto.

## Passo a passo — abrir o caixa

### 1. Entre no PDV

Ao acessar o PDV, se o caixa estiver fechado, aparece o cartão **Abrir o caixa**, com o campo de valor e o botão **Abrir o caixa**. Não dá para lançar pedido antes de abrir.

<figure><img src="../.gitbook/assets/pdv-abrir-caixa.png" alt=""><figcaption></figcaption></figure>

### 2. Informe o valor inicial e abra

Digite o valor que está na gaveta — no exemplo, **100,00** — e clique em **Abrir o caixa**. Aguarde a mensagem **"Aguarde, gerando dados de caixa..."**: em seguida o PDV libera os módulos de venda, como **Balcão**, **Comanda**, **Mesa** e **Delivery**.

{% hint style="info" %}
O valor de abertura entra na conta do fechamento: o total em dinheiro da gaveta é **abertura + reforço + vendas em dinheiro − retirada**. Se abrir com valor errado, o fechamento não vai bater.
{% endhint %}

## Passo a passo — acompanhar e fechar o caixa

### 3. Abra a tela do caixa

No menu lateral do PDV, clique em **Caixa**. A tela **Movimentação do caixa** mostra:

* **Reforço de caixa** e **Retirada do caixa**, para registrar dinheiro que entra ou sai da gaveta: [Como fazer reforço e retirada do caixa](como-fazer-reforco-e-retirada-do-caixa-versao-nova-teste.md).
* **Detalhamento do caixa**, com **Abertura**, **Reforço**, **Venda em dinheiro** e **Retirada**.
* **Valor total em dinheiro**, com a opção **considerar abertura?** — é o valor que deve estar na gaveta.
* **Formas de pagamento**, como **Débito**, **Crédito** e **PIX**, com o valor recebido em cada uma.
* **Informações adicionais**, incluindo o **Total Vendido** do turno.

<figure><img src="../.gitbook/assets/pdv-caixa-apos-vendas.png" alt=""><figcaption></figcaption></figure>

### 4. Conte o dinheiro e confira os valores

Conte o dinheiro da gaveta e compare com o **Valor total em dinheiro**. Confira também os valores de cartão e PIX com os comprovantes do turno.

O fechamento pode funcionar de dois jeitos, conforme a configuração da sua loja:

* **Fechamento no claro:** o sistema mostra o valor calculado para cada forma de pagamento. Mesmo assim, você pode editar e informar o valor que contou fisicamente.
* **Fechamento no escuro:** o sistema não mostra os valores calculados. Você informa quanto tem fisicamente, incluindo o valor de abertura, e a comparação é feita depois, na conferência.

{% hint style="info" %}
Por padrão, o fechamento vem no claro. Para mudar para o escuro, fale com o suporte do Simpliza — essa configuração não é alterada nesta tela.
{% endhint %}

### 5. Feche o caixa

Com os valores conferidos e informados, clique em **Fechar o caixa**. É feita uma impressão com os valores informados no fechamento.

{% hint style="warning" %}
Depois de fechado, o fechamento não pode ser alterado nem corrigido. Se perceber um erro depois, ele só pode ser reinformado na conferência de caixa, pelo administrativo. Confira os valores antes de clicar.
{% endhint %}

## Como saber que deu certo

1. Ao abrir, depois de **"Aguarde, gerando dados de caixa..."**, os módulos de venda do PDV ficam liberados.
2. Durante o turno, a tela **Caixa** mostra as vendas em dinheiro, as formas de pagamento e o **Total Vendido** atualizados a cada venda.
3. Depois de fechar, o caixa consta para conferência no administrativo, em **Financeiro > Conferência de caixa**: [Como conferir o caixa](como-conferir-o-caixa-versao-nova-teste.md).

## Se o caixa não abrir ou não fechar

Confira, nesta ordem:

* **O PDV parou no cartão "Abrir o caixa"?** Informe o valor inicial da gaveta e clique em **Abrir o caixa**. Sem isso, as telas de venda não liberam.
* **Clicou em "Fechar o caixa" e nada aconteceu?** Confira se todos os campos de valor estão preenchidos — valor total em dinheiro e cada forma de pagamento, mesmo as que ficaram zeradas — e tente de novo. Se continuar sem responder, não force: fale com o suporte e envie um print da tela do caixa com os valores visíveis.
* **O valor em dinheiro não bate com a gaveta?** Refaça a conta: abertura + reforço + vendas em dinheiro − retirada. Confira se toda retirada e todo reforço foram registrados com motivo, e se alguma venda foi cancelada — venda cancelada sai do caixa.
* **Faltou ou sobrou em cartão ou PIX?** Compare com os comprovantes e com o histórico em **Operações de caixa**, filtrando pela forma de pagamento.
* **Fechou com valor errado?** O fechamento não pode ser corrigido. Avise o responsável pelo administrativo para reinformar o valor na conferência.

Se mesmo assim não resolver, fale com o suporte e já envie um print da tela do caixa. Não envie sua senha.

## Próximos passos

* [Como fazer reforço e retirada do caixa](como-fazer-reforco-e-retirada-do-caixa-versao-nova-teste.md)
* [Como conferir o caixa](como-conferir-o-caixa-versao-nova-teste.md)
* [Como fazer uma venda no balcão](../vendas-e-atendimento/como-fazer-venda-no-balcao-versao-nova-teste.md)
* [Como receber o pagamento](../vendas-e-atendimento/como-receber-o-pagamento-versao-nova-teste.md)

***

_Última atualização: dezembro de 2026._
