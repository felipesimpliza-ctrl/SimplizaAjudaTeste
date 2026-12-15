# Como configurar o Mercado Pago

Conecte sua conta do Mercado Pago ao cardápio digital para o cliente pagar online, por crédito ou PIX, na hora de pedir. Você gera as credenciais no Mercado Pago e cola no Simpliza, sem precisar do suporte para ativar.

> **Exemplo usado neste guia:** você quer que o cliente pague pelo site antes da entrega. Você gera a **Public Key** e o **Access Token** no Mercado Pago, informa os dois no Simpliza, liga as formas de pagamento online e salva.

## Antes de começar

* Você precisa de uma conta do **Mercado Pago** da sua loja e de acesso ao Simpliza com o **usuário administrador**.
* O cardápio digital já precisa estar configurado: [Como configurar o cardápio digital](../cardapio-digital/como-configurar-o-cardapio-digital.md).
* A criação, a gestão e a configuração da conta do Mercado Pago são responsabilidade sua, incluindo taxas, dados bancários, validações e regras de recebimento. O Simpliza dá suporte à própria plataforma e à integração.

{% hint style="warning" %}
Trate o **Access Token** como senha: nunca envie a Public Key, o Access Token ou a senha da sua conta pelo WhatsApp, e-mail ou grupo, nem para o suporte. Cole as credenciais só no campo próprio do Simpliza.
{% endhint %}

## Passo a passo

### 1. Gere as credenciais de produção no Mercado Pago

1. Acesse sua conta do Mercado Pago.
2. Siga o fluxo de credenciamento para integração.
3. Selecione **Checkout Transparente**.
4. Escolha a **API de Orders**, quando solicitado.
5. Confirme os dados e as autorizações solicitadas pelo Mercado Pago.
6. Ative as credenciais de produção.
7. Copie a **Public Key** e o **Access Token** para usar no próximo passo.

{% hint style="info" %}
Ao selecionar o Mercado Pago no Simpliza, abre uma janela chamada **Tutorial**, com orientações para gerar as credenciais. Consulte e feche pelo botão **X** para voltar aos campos.
{% endhint %}

### 2. Informe as credenciais no Simpliza

1. Acesse o administrativo do Simpliza com o usuário administrador.
2. Vá em **Configurações** e depois em **Cardápio Digital**.
3. Localize a seção **Formas de recebimento**.
4. Em **Integração de pagamento online**, selecione **Mercado Pago**.
5. Informe a **Public Key** e o **Access Token** nos respectivos campos. O campo do Access Token pode aparecer como **Token**.

### 3. Ligue as formas de pagamento online e salve

1. Abaixo dos campos das credenciais, selecione as formas de pagamento online que você quer disponibilizar no site.
2. Para oferecer as duas formas, mantenha ambas ativadas. A cor azul indica que a opção está ativada.
3. Para ocultar uma forma, desmarque a opção correspondente.
4. Role até o final da página e clique em **Salvar todas as alterações**.
5. Aguarde a confirmação de sucesso.

Você pode desativar e ativar o pagamento online do Mercado Pago quando quiser, sem interferir nos pedidos já feitos.

## Como saber que deu certo

1. A configuração salva sem erro, com a confirmação de sucesso.
2. Abra o site como cliente e monte um pedido: as formas de pagamento online que você ligou aparecem na finalização.
3. Faça um pedido de teste pago online: ele só aparece no PDV depois que o pagamento é confirmado. Antes da confirmação, não estranhe a ausência do pedido.

{% hint style="info" %}
Pedido pago manualmente, como PIX manual, não tem controle de pagamento realizado: ele pode ser recebido mesmo sem ter sido pago. Não confunda com o pagamento online, que só libera o pedido após a confirmação. Se um pedido pago online for cancelado, o estorno pode levar até 24 horas para o cliente ver no banco.
{% endhint %}

## Se não funcionar

Confira, nesta ordem:

* **Credenciais de produção ativadas?** Volte ao Mercado Pago e confirme que você ativou as credenciais de produção e copiou a Public Key e o Access Token dessa conta.
* **Colou nos campos certos?** Public Key no campo dela e Access Token no campo **Token**, sem trocar os dois.
* **Formas de pagamento ligadas e salvas?** Confira se as opções estão ativadas (azul) e se você clicou em **Salvar todas as alterações**.
* **O pedido não apareceu no PDV?** Pedido pago online só aparece depois da confirmação do pagamento. Se o pagamento foi confirmado e o pedido não chegou, chame o suporte.
* **Problema na conta do Mercado Pago?** Bloqueio, taxa, dado bancário, validação ou regra de recebimento é direto com o suporte oficial do Mercado Pago.

Se o pagamento online falhar, fale com o suporte do Simpliza já dizendo em qual etapa travou: o cliente não consegue pagar, o pedido não aparece no PDV ou o pagamento confirmou e o pedido não chegou. Envie um print da tela, sem mostrar as credenciais. Nunca envie Public Key, Access Token ou senha.

## Próximos passos

* [Como configurar pagamento e entrega no site](../cardapio-digital/como-configurar-pagamento-e-entrega-no-site.md)
* [Como configurar o cardápio digital](../cardapio-digital/como-configurar-o-cardapio-digital.md)
* [Como falar com o suporte](../comece-aqui/como-falar-com-o-suporte.md)

***

_Última atualização: dezembro de 2026._
