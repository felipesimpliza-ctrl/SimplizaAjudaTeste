# Como cadastrar taxa de entrega por polígono e raio

Por polígono, você desenha no mapa a área de entrega e define o valor daquela área. Por raio, você define a taxa pela distância em quilômetros a partir do restaurante. Os dois jeitos ficam na mesma aba da configuração de taxas.

> **Exemplo usado neste guia:** por raio, cobrar **R$ 5,00** para entregar em até **3 km**; por polígono, desenhar a área do bairro vizinho e cobrar **R$ 7,00** nela. Troque distâncias, áreas e valores pelos da sua região.

## Antes de começar

* Defina quais regiões você atende e quanto cobra em cada uma, antes de abrir o mapa.
* Os modelos de taxação são exclusivos: vale um de cada vez — bairro, KM/polígono ou rota. Veja a visão geral em [Como configurar a taxa de entrega](como-configurar-taxa-de-entrega.md).
* Para raio e polígono, é necessário ter a **chave de API do Google Maps** cadastrada, porque os dois usam o mapa. A taxa por bairro não precisa dessa chave.

{% hint style="warning" %}
Ao trocar de modelo de taxação, o sistema avisa que os dados do modelo anterior são mantidos, mas **não serão utilizados**. Ou seja: se você já cobra por bairro e ativar KM/polígono, a tabela de bairros para de valer na hora. Só troque quando o novo modelo estiver pronto para cadastrar.
{% endhint %}

## Passo a passo

### 1. Abra a configuração de taxas

No menu, clique em **Configurações** e depois em **taxas de entrega**. Clique na aba **KM/POLIGONO**.

Se a tela pedir a chave de API do Google Maps e você não tiver a chave cadastrada, pare aqui e fale com o suporte antes de continuar — sem a chave, o mapa não funciona para raio nem polígono. Nunca envie a chave para ninguém no chat, nem para o suporte.

### 2. Por raio em quilômetros

Use o raio quando a cobrança é pela distância em linha reta a partir do restaurante:

1. Em **KM/POLIGONO**, clique em **Raio KM** e depois em **Adicionar**.
2. Preencha o **nome** da faixa, por extenso — por exemplo, `Até 3 km`.
3. Preencha o **valor** da taxa — no exemplo, `5,00`.
4. Preencha o **KM** da faixa — no exemplo, `3`.
5. Clique em **cadastrar**.
6. Quando aparecer **"Taxa adicionada com sucesso!"**, clique em **OK**.

Os raios cadastrados aparecem na tela, cada um com a sua cor. Para cobrar valores diferentes por distância, cadastre uma faixa para cada distância, repetindo os passos.

### 3. Por polígono desenhado no mapa

Use o polígono quando a área atendida não é um círculo — por exemplo, quando você atende um bairro inteiro, mas não o bairro ao lado, na mesma distância:

1. Em **KM/POLIGONO**, clique em **POLIGONO** e depois em **Adicionar**.
2. Preencha o **nome** da área — por exemplo, o nome do bairro ou da região.
3. Preencha o **valor** da taxa daquela área — no exemplo, `7,00`.
4. **Desenhe o polígono** da área no mapa, fechando o contorno da região atendida.
5. Clique em **cadastrar**.
6. Quando aparecer **"Taxa adicionada com sucesso!"**, clique em **OK**.

Os polígonos cadastrados aparecem no mapa, cada um com a sua cor. Dá para ter áreas diferentes com valores diferentes: cadastre um polígono para cada área.

{% hint style="info" %}
Raio ou polígono? Raio é mais rápido de cadastrar e serve quando a distância manda no preço. Polígono dá controle fino da área: serve quando uma avenida, um rio ou o limite do bairro decide onde você entrega, mesmo com distâncias parecidas.
{% endhint %}

## Como saber que deu certo

1. Na tela de taxas, os raios ou polígonos cadastrados aparecem no mapa, cada um com a sua cor, nome e valor.
2. Abra o site como cliente, monte um pedido para entrega em um endereço dentro da área ou da distância cadastrada e confira a **Taxa de entrega** no resumo do pedido.
3. Teste um endereço fora da área desenhada ou além do raio cadastrado: esse endereço não deve fechar pedido para entrega com a taxa das áreas cadastradas.

## Se a taxa sair errada ou não aparecer

Confira, nesta ordem:

* **Modelo certo ativo?** Só um modelo vale por vez. Se a aba ativa for **BAIRRO** ou **ROTA**, os raios e polígonos cadastrados ficam guardados, mas não são usados.
* **Clicou em cadastrar e em OK?** Sem concluir o cadastro e confirmar a mensagem **"Taxa adicionada com sucesso!"**, a taxa não é registrada.
* **O endereço está dentro da área?** Confira no mapa se o endereço do cliente cai dentro do polígono desenhado ou dentro da distância do raio cadastrado. Endereço fora da área não recebe a taxa dela.
* **Nome, valor e KM conferem?** Abra a faixa ou a área cadastrada e confira os três dados: um KM digitado errado muda a distância atendida.
* **O mapa não carrega ou pede a chave?** Raio e polígono precisam da chave de API do Google Maps cadastrada. Se a tela pedir a chave e você não souber como cadastrar, fale com o suporte — e não envie a chave no chat.
* **Entrega grátis ligada?** Se o bloco de entrega grátis estiver ativo acima de um valor mínimo, a taxa some nesses pedidos. Veja [Como criar cupom e banner](como-criar-cupom-e-banner.md).

## Próximos passos

* [Como configurar a taxa de entrega](como-configurar-taxa-de-entrega.md) — os outros modelos: bairro e rota.
* [Como configurar pagamento e entrega no site](como-configurar-pagamento-e-entrega-no-site.md)
* [Como fazer um pedido delivery](../vendas-e-atendimento/como-fazer-pedido-delivery.md)
* [Como fazer retirada no balcão](../vendas-e-atendimento/como-fazer-retirada-no-balcao.md)

## Quando chamar o suporte

Chame o suporte se o mapa não carregar, se a tela pedir a chave de API do Google Maps e você não tiver como cadastrar, se não conseguir desenhar o polígono ou se a taxa continuar errada com a área e os valores conferidos. Envie um print da tela de taxas com o mapa e os valores visíveis. Não envie sua senha nem a chave de API.

***

_Última atualização: dezembro de 2026._
