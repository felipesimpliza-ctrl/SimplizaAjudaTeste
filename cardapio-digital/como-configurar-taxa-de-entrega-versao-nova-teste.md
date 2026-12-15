# Como configurar a taxa de entrega — versão nova (teste)

A taxa de entrega é o valor cobrado para entregar o pedido no endereço do cliente. Você escolhe um jeito de calcular: por bairro, por distância em quilômetros, por área desenhada no mapa ou por rota.

> **Exemplo usado neste guia:** cobrar **R$ 5,00** para entregar no bairro fictício **Centro**. Troque bairro e valor pelos da sua região.

## Antes de começar

* Defina quais regiões você atende e quanto cobra em cada uma.
* O cardápio digital configurado, se a taxa for para o site de pedidos: [Como configurar o cardápio digital](como-configurar-o-cardapio-digital-versao-nova-teste.md).

{% hint style="warning" %}
Os modelos de taxação são **exclusivos**: vale um de cada vez. Ao trocar de modelo, o sistema avisa que os dados do modelo anterior são mantidos, mas **não serão utilizados**. Escolha o modelo antes de cadastrar tudo.
{% endhint %}

## Passo a passo

### 1. Abra a configuração

No menu, clique em **Configurações** e depois em **taxas de entrega**. As abas são **BAIRRO**, **KM/POLIGONO** e **ROTA**.

### 2. Por bairro

É o modelo mais simples e não depende de mapa:

1. Na aba **BAIRRO**, informe **estado** e **cidade**.
2. Cadastre cada bairro atendido com o seu valor: no exemplo, **Centro** com **R$ 5,00**.
3. Confira a tabela de bairro e valor e clique em **salvar**.
4. Repita para todos os bairros que você atende, um a um.

Bairro não cadastrado é bairro não atendido: o cliente de lá não consegue fechar pedido para entrega.

### 3. Por distância ou área no mapa

Na aba **KM/POLIGONO** existem dois jeitos:

* **Raio KM:** você cadastra faixas de distância com nome, valor e quilômetros. O sistema calcula a distância até o cliente e aplica a faixa correspondente.
* **Polígono:** você desenha no mapa a área atendida, com nome e valor para aquela área. Dá para ter áreas diferentes com valores diferentes.

Esses modelos usam o mapa e podem pedir uma chave de API do Google Maps na configuração. Se a tela pedir a chave e você não tiver, fale com o suporte antes de continuar.

### 4. Por rota

Na aba **ROTA**, a taxa é calculada pelo trajeto até o cliente:

* Escolha o critério de rota, mais rápida ou mais curta.
* Defina a cobrança por quilômetro ou por faixas de distância, por exemplo um valor fixo até certa distância e outro valor depois.

### 5. Troque de modelo só com certeza

Ao clicar em outra aba, o sistema pergunta se você tem certeza de alterar o modelo de taxação e avisa que os dados anteriores ficam guardados, mas param de ser usados. Confirme só se for trocar de verdade; senão, cancele.

## Como saber que deu certo

1. Abra o site como cliente, monte um pedido para entrega em um bairro ou região cadastrada e confira a **Taxa de entrega** no resumo.
2. Teste um endereço fora da área atendida: o pedido para entrega não deve fechar.
3. No PDV, ao cadastrar o cliente do delivery, o campo **Taxa de entrega** acompanha o valor configurado.

## Se a taxa sair errada ou zerada

Confira, nesta ordem:

* **Modelo certo ativo?** Só um modelo vale por vez; os dados dos outros ficam guardados sem uso.
* **Bairro cadastrado igual?** Confira estado, cidade e o nome do bairro na tabela.
* **Salvou depois de cadastrar?** Clique em **salvar** na tela de taxas.
* **Entrega grátis ligada?** Se o bloco de entrega grátis estiver ativo acima de um valor mínimo, a taxa some nesses pedidos. Veja [Como criar cupom e banner](como-criar-cupom-e-banner-versao-nova-teste.md).

Se mesmo assim não resolver, fale com o suporte e já envie um print da tela de taxas com o modelo e os valores. Não envie sua senha.

## Próximos passos

* [Como configurar pagamento e entrega no site](como-configurar-pagamento-e-entrega-no-site-versao-nova-teste.md)
* [Como fazer um pedido delivery](../vendas-e-atendimento/como-fazer-pedido-delivery-versao-nova-teste.md)
* [Como configurar o cardápio digital](como-configurar-o-cardapio-digital-versao-nova-teste.md)

***

_Última atualização: dezembro de 2026._
