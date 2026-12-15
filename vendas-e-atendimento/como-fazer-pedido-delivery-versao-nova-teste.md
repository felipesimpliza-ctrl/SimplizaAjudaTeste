# Como fazer pedido delivery — versão nova (teste)

O pedido delivery é lançado no módulo Delivery: você identifica o cliente pelo telefone, lança os itens, envia para a produção e despacha com o entregador. Neste passo a passo, você acompanha o pedido da abertura até o pagamento.

> **Exemplo usado neste guia:** receber um pedido por telefone, lançar os itens, enviar para a produção e despachar para entrega. Troque cliente e itens pelos do seu estabelecimento.

## Antes de começar

* O caixa precisa estar aberto e os produtos cadastrados: [Como cadastrar produtos e categorias](/broken/pages/9e047a8d01d13c8907d7207e4b0f9dd0cbc4289f).
* Tenha o **telefone** do cliente e o endereço de entrega completo: logradouro, número e bairro são obrigatórios no cadastro, junto com a taxa de entrega.

## Passo a passo

### 1. Abra o módulo Delivery

No menu lateral do PDV, clique em **Delivery**. A tela **Clientes Delivery** mostra os pedidos, a busca **Procurar pedido**, os filtros **Todos**, **Abertos**, **Em produção** e **Em trânsito** e o botão **Novo Delivery**. Se não houver pedido, aparece **Nenhum Delivery Aberto**.

<figure><img src="../.gitbook/assets/pdv-delivery-lista.png" alt=""><figcaption></figcaption></figure>

### 2. Crie o pedido

Clique em **Novo Delivery**. O pedido abre na tela de lançamento, com **Categorias** e **Itens**, e o painel com **Cliente**, **Total a pagar** e os botões **Despachar**, **Histórico**, **Imprimir** e **PAGAR**.

### 3. Identifique o cliente pelo telefone

Clique em **Cliente** no painel do pedido:

* **Criar novo cliente:** informe **DDD** e telefone, aperte Enter e clique em **Ok**. Abre o cadastro do cliente, com os campos: **Telefone**, **Nome**, **CPF/CNPJ**, **Email**, a escolha **Retirar no balcão** ou **Entregar no endereço**, **CEP**, **Logradouro** (obrigatório), **Número** (obrigatório), **Complemento**, **Bairro** (obrigatório), **Cidade**, **Estado**, **Ponto de referência** e **Taxa de entrega (R$)** (obrigatória). Preencha e clique em **Salvar** — não aparece mensagem de confirmação.
* **Busque um cliente já cadastrado:** pesquise o cliente existente por nome, CPF ou telefone e aperte Enter.
* **Observações do pedido:** abre o campo para anotar observações da entrega.

{% hint style="info" %}
No delivery não há o botão **Identificar venda** do balcão: o cliente é sempre identificado pelo cadastro, com telefone e endereço. É isso que permite calcular a taxa e entregar no lugar certo.
{% endhint %}

<figure><img src="../.gitbook/assets/pdv-cliente-delivery.png" alt=""><figcaption></figcaption></figure>

### 4. Lance os itens

Lance como no balcão: clique na categoria e no produto; se o produto tiver etapa, responda a pergunta e clique em **Finalizar**: [Como fazer uma venda no balcão](/broken/pages/4707bedf9b773c40925072fa743c118847cbeec1). Confira a **Taxa de entrega** do cadastro do cliente: é ela que entra no **Total a pagar** junto com os itens — taxa zerada não soma nada.

### 5. Envie para a produção

Clique no botão da impressora para enviar o pedido para a produção. O pedido passa para o filtro **Em produção**.

{% hint style="warning" %}
Item lançado depois do envio aparece com as letras em preto: ele ainda não foi enviado para a produção. Clique no botão da impressora de novo para enviar o item novo.
{% endhint %}

### 6. Despache com o entregador

Quando o pedido estiver pronto, clique em **Despachar**. Abre a janela **Adicionar entregador**: escolha o entregador e clique em **Apenas despachar** ou **Despachar e imprimir**. O pedido passa para o filtro **Em trânsito**.

{% hint style="warning" %}
Sem entregador cadastrado, a janela **Adicionar entregador** abre sem nenhuma opção para escolher e o despacho não anda. Cadastre os entregadores antes de precisar despachar.
{% endhint %}

<figure><img src="../.gitbook/assets/pdv-despacho-sem-entregador.png" alt=""><figcaption></figcaption></figure>

### 7. Receba o pagamento

Clique em **PAGAR** e receba como em [Como receber o pagamento](/broken/pages/ec7b2597a4207a1f30f881ee118e6e0b57e96e94). Pedido pago é encerrado e sai da lista. Para acompanhar os pedidos abertos, use os filtros **Abertos**, **Em produção** e **Em trânsito**, a busca **Procurar pedido** e o botão **Histórico** do pedido.

## Como saber que deu certo

1. O pedido aparece na lista do Delivery e muda de filtro conforme anda: **Abertos**, **Em produção** e **Em trânsito**.
2. O **Total a pagar** mostra os itens junto com a taxa de entrega.
3. Depois do despacho, o pedido fica em **Em trânsito** até o pagamento.
4. Depois de pago, o pedido sai da lista do Delivery.

## Se algo não sair como esperado

Confira, nesta ordem:

* **A taxa de entrega não entrou no total?** Confira o campo **Taxa de entrega (R$)** no cadastro do cliente: taxa zerada não soma no **Total a pagar**.
* **Não aparece entregador para despachar?** A janela **Adicionar entregador** só lista entregadores cadastrados. Cadastre o entregador antes de despachar.
* **O item novo não chegou na produção?** Item com letras em preto ainda não foi enviado. Clique no botão da impressora de novo.
* **Não acha o pedido?** Confira o filtro selecionado — **Todos**, **Abertos**, **Em produção** ou **Em trânsito** — e use a busca **Procurar pedido**.
* **O cliente não aparece na busca?** Confira nome, CPF ou telefone digitados e aperte Enter. Se ele ainda não tiver cadastro, use **Criar novo cliente**.

Se mesmo assim não resolver, fale com o suporte e já envie um print da tela do Delivery com o pedido aberto. Isso agiliza muito a análise. Não envie sua senha nem dados pessoais do cliente além do necessário.

## Próximos passos

* [Como receber o pagamento](/broken/pages/ec7b2597a4207a1f30f881ee118e6e0b57e96e94)
* [Como fazer uma venda no balcão](/broken/pages/4707bedf9b773c40925072fa743c118847cbeec1)
* [Como usar comanda](/broken/pages/18db51766ba1e74801720066c482b042d707265f)
* [Como usar mesa](/broken/pages/934bd2d4cd475998f5b1b96d7afbc8ba0e9db1c8)

***

_Última atualização: dezembro de 2026._
