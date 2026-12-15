# Como receber o pagamento — versão nova (teste)

A tela de pagamento é onde você recebe o valor do pedido: escolhe a forma de pagamento, aplica desconto se houver, informa o valor recebido e confirma. Ela é a mesma no balcão, na comanda, na mesa e no delivery, sempre pelo botão **PAGAR**.

> **Exemplo usado neste guia:** receber **R$ 31,00** de um pedido no balcão, em dinheiro, com uma nota de **R$ 50,00**. Troque os valores pelos do seu pedido.

## Antes de começar

* O pedido já precisa estar lançado, com os itens e o total conferidos: [Como fazer uma venda no balcão](/broken/pages/4707bedf9b773c40925072fa743c118847cbeec1).
* Saiba como o cliente vai pagar: dinheiro, cartão ou PIX. Dá para combinar formas de pagamento no mesmo pedido, como explicado abaixo.

## Passo a passo

### 1. Abra a tela de pagamento

No painel do pedido, clique em **PAGAR**. A tela mostra:

* **Valor total do pedido**, **Valor já recebido** e **Valor em aberto**.
* **Desconto**, **Taxa de serviço** e **Troco**.
* **Valores recebidos**, com a forma de pagamento e o valor de cada recebimento.
* **Pagamentos parciais**, com identificação, valor e hora de cada pagamento parcial.
*

    <figure><img src="../.gitbook/assets/pdv-tela-pagamento.png" alt=""><figcaption></figcaption></figure>

### 2. Confira o valor a receber

O campo **Insira o valor a receber** já vem preenchido com o total do pedido. Se o cliente for pagar só uma parte agora, altere esse valor para a parte que ele vai pagar.

{% hint style="info" %}
O campo funciona como máscara de centavos: digitar `5000` vira **50.00**. Ou seja, digite o valor em centavos, sem vírgula — para R$ 31,00, digite `3100`.
{% endhint %}

### 3. Aplique desconto, se houver

Na área **Aplicar desconto**, informe o desconto em **R$ Valor do desconto** ou em **Percentual de desconto %** e pressione **ENTER**. Confira o **Novo valor** antes de continuar.

{% hint style="warning" %}
O desconto só é aplicado depois de pressionar **ENTER**. Confira o **Novo valor** e o **Valor em aberto** antes de receber, para não cobrar o valor antigo.
{% endhint %}

### 4. Identifique o pagamento, se precisar

Em **Identificar pagamento**, você pode informar **Nome** e **CPF/CNPJ cliente**. Esse preenchimento é para identificar quem pagou.

### 5. Escolha a forma de pagamento

Clique na forma que o cliente vai usar:

* **Dinheiro**
* **Débito - Cartão de Débito**
* **Crédito - Cartão de Crédito**
* **PIX - PIX Crédito**

No dinheiro, a tela tem botões de cédulas de **2, 5, 10, 20, 50 e 100** e um teclado numérico para montar o valor recebido. No exemplo, o cliente entrega R$ 50,00 para um pedido de R$ 31,00: informe **50.00** no valor a receber, clique em **Dinheiro** e a tela calcula o **Troco** de **R$ 19,00**, com o **Valor em aberto** zerado.

<figure><img src="../.gitbook/assets/pdv-pagamento-troco.png" alt=""><figcaption></figcaption></figure>

### 6. Combine formas ou receba em partes, se precisar

* **Várias formas de uma vez:** receba uma parte em uma forma e o restante em outra, por exemplo parte em dinheiro e parte no PIX. A cada recebimento, o **Valor em aberto** diminui e o campo **Insira o valor a receber** já atualiza para o valor que falta — é só escolher a próxima forma até zerar.
* **Pagamentos parciais:** receba uma parte agora e o restante depois, do mesmo jeito: o que já entrou fica em **Valores recebidos** e o **Valor em aberto** mostra quanto ainda falta.
*

    <figure><img src="../.gitbook/assets/pdv-pagamento-parcial.png" alt=""><figcaption></figcaption></figure>

Confira sempre o **Valor em aberto**: é ele que mostra quanto ainda falta receber do pedido.

### 7. Confirme ou cancele

* **Pagar:** confirma o recebimento e finaliza a venda. Não aparece mensagem de confirmação: a tela simplesmente volta limpa para o próximo pedido.
* **Pagar e Imprimir:** confirma e imprime.
* **Cancelar:** volta sem confirmar o pagamento.

## Como saber que deu certo

1. Antes de confirmar, o **Valor em aberto** mostra exatamente quanto falta — zero quando o pedido está totalmente recebido.
2. Cada recebimento aparece em **Valores recebidos**, com forma de pagamento e valor.
3. Se houve desconto, o **Novo valor** e o **Desconto** conferem com o combinado com o cliente.
4. Depois de clicar em **Pagar**, a venda finaliza e a tela volta limpa — essa é a confirmação de que deu certo.
5. O valor recebido entra no caixa: confira em **Caixa**, no detalhamento e nas formas de pagamento.
6.

    <figure><img src="../.gitbook/assets/pdv-caixa-apos-vendas (1).png" alt=""><figcaption></figcaption></figure>

## Se o valor não bater

Confira, nesta ordem:

* **O desconto não entrou?** Pressione **ENTER** depois de digitar o valor ou o percentual e confira o **Novo valor**.
* **Ainda falta valor?** Confira o **Valor em aberto** e o **Valor já recebido**: pode faltar uma parte do pagamento ou uma forma de pagamento não ter sido lançada.
* **O valor a receber está menor que o total?** O campo **Insira o valor a receber** pode ter sido alterado para um pagamento parcial. Ajuste para o valor que o cliente vai pagar agora.
* **O valor digitado ficou cem vezes menor?** O campo é máscara de centavos: para R$ 50,00, digite `5000`.
* **O total apareceu estranho?** Confira **Valor total do pedido**, **Valor já recebido** e **Valor em aberto** nesta tela antes de confirmar.
* **Errou a forma de pagamento?** Antes de confirmar, use **Cancelar** e abra a tela de novo pelo **PAGAR**.

Se mesmo assim não resolver, fale com o suporte e já envie um print da tela de pagamento com os valores visíveis. Isso agiliza muito a análise. Não envie sua senha nem dados de cartão do cliente.

## Próximos passos

* [Como fazer uma venda no balcão](/broken/pages/4707bedf9b773c40925072fa743c118847cbeec1)
* [Como usar comanda](/broken/pages/18db51766ba1e74801720066c482b042d707265f)
* [Como usar mesa](/broken/pages/934bd2d4cd475998f5b1b96d7afbc8ba0e9db1c8)
* [Como fazer um pedido delivery](/broken/pages/1e57a5bb70221e812bd7c0fd2672a0aa4b85f345)
* [Como cancelar uma venda](/broken/pages/69a77b251a15214365d270e7a66121dd19813d9b)

***

_Última atualização: dezembro de 2026._
