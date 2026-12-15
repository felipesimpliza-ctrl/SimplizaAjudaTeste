# Cadastros no Omie em detalhe

Esta página detalha cada cadastro que sustenta a integração Omie + Simpliza: produtos, adicionais, taxas de entrega e serviço, conta corrente, contas bancárias vinculadas às formas de recebimento, taxa do cartão e a remoção de produto. O passo a passo principal da sincronização está em [Como integrar com o Omie](como-integrar-com-o-omie.md); aqui você confere cadastro por cadastro.

> **Exemplo usado neste guia:** você já sincroniza produtos do Omie para o Simpliza e agora quer deixar a integração completa: adicional de bacon aparecendo no caixa, taxas cadastradas para a venda sincronizar e cada forma de recebimento caindo na conta certa do Omie.

## Antes de começar

* Você precisa ter acesso ao **Omie** e entrar no Simpliza com o **usuário administrador**.
* A integração precisa já estar configurada, com a **APP\_KEY** e a **APP\_SECRET** do Omie informadas no Simpliza.
* Os dados fiscais de cada NCM devem ser confirmados com a sua **contabilidade**. Não invente NCM nem tributação.

{% hint style="warning" %}
APP\_KEY e APP\_SECRET são credenciais da sua integração, como senha. Nunca envie os valores pelo WhatsApp, e-mail ou grupo, nem para o suporte, e não cole em print. Se precisar informar ou trocar essas chaves, combine com o suporte um canal seguro antes de compartilhar qualquer valor.
{% endhint %}

## Passo a passo

### 1. Produtos: o cadastro que aparece no cardápio

É o produto cadastrado no Omie que aparece no cardápio do Simpliza depois da sincronização.

1. No Omie, clique em **Compras, Estoque e Produção**, depois em **Cadastrar Produtos** e em **Incluir**.
2. Preencha uma **família** e a **descrição** do produto.
3. Na aba **Informações adicionais**, marque **"Este produto é vendido através de Cupom Fiscal ECF, SAT ou NFC-e (no PDV)"**. Sem marcar isso, o produto não sincroniza.
4. Preencha o **Código NCM** e garanta que ele está configurado (passo 4).
5. No Simpliza, sincronize em **Cardápio > Produtos**, no botão **Sincronizar Omie**. A sincronização não é automática.

### 2. Adicionais: produto com a característica Tipo

O adicional é cadastrado como produto, com um detalhe que o identifica:

1. Repita o cadastro do produto: família, descrição, marcação de cupom fiscal e NCM configurado.
2. Na aba **Características**, inclua uma característica com nome **Tipo** e conteúdo **Adicional**, exatamente assim, com a primeira letra maiúscula nos dois.
3. Clique em **Salvar** e sincronize no Simpliza.
4. Depois de sincronizar, libere o adicional no caixa: em **Cardápio > Adicionais**, edite cada adicional e marque as categorias em que ele fica disponível. Sem isso, ele não aparece ao lançar. Veja [Como cadastrar adicionais](../cardapioeprodutos/como-cadastrar-adicionais-1.md).

### 3. Taxas de entrega e de serviço: obrigatórias para a venda sincronizar

Sem esses dois produtos no Omie, as vendas do PDV não sincronizam.

1. No Omie, em **Compras, Estoque e Produção > Cadastrar Produtos > Incluir**, cadastre a taxa de entrega com descrição exatamente **Taxa de Entrega**, **Unidade (UN)**, Código NCM **2106.90.90** ou **0000.00.00** configurado e família existente ou uma nova chamada **Taxas**.
2. Na aba **Informações Adicionais**, marque a opção de cupom fiscal e clique em **Salvar**.
3. Selecione o item **Taxa de Entrega**, clique em **Duplicar**, confirme em **Sim** e clique em **Visualizar**.
4. Altere a descrição para exatamente **Taxa de Serviço** e clique em **Salvar**.
5. Sincronize no Simpliza. Se o alerta sobre as taxas continuar aparecendo, revise os cadastros e sincronize de novo.

### 4. NCM configurado: confira antes de culpar a sincronização

1. Todos os NCM usados em produtos, adicionais e taxas precisam estar com status **configurado** no Omie. NCM não configurado não sincroniza.
2. A configuração fica em **Vendas e NF-e > Configurar os impostos > CF-e SAT e NFC-e**: dê dois cliques no NCM não configurado e preencha as informações solicitadas.
3. Os dados fiscais de cada NCM devem ser preenchidos com a orientação da sua contabilidade.

### 5. Conta corrente e contas bancárias: para onde cai cada recebimento

Além do cardápio, a integração associa as formas de recebimento do Simpliza às contas do Omie:

1. Cadastre a **conta corrente** no Omie, para associá-la às formas de recebimento usadas pela integração.
2. Depois de cadastrar as contas correntes, vincule cada conta bancária à respectiva forma de recebimento no Simpliza. Assim, o que entra em cada forma cai na conta correspondente do Omie.
3. Configure também a **taxa do cartão** usada pela integração, para o valor do cartão ser considerado do jeito certo nesse fluxo.

{% hint style="info" %}
O caminho exato dessas telas no Omie e no Simpliza pode variar conforme a configuração da sua conta. Faça esse cadastro e esse vínculo com o suporte acompanhando, para não associar uma forma de recebimento à conta errada. Nunca envie dados bancários completos nem credenciais pelo chat.
{% endhint %}

### 6. APP\_KEY e APP\_SECRET: onde entram

A **APP\_KEY** e a **APP\_SECRET** são as credenciais que ligam o Omie ao Simpliza e precisam já estar informadas para a sincronização funcionar, inclusive a das taxas. Se você não sabe se já foram informadas, se trocou de conta no Omie ou se precisa copiar os valores de novo, fale com o suporte e combine um canal seguro. Não copie os valores para o chat, para um print ou para um documento compartilhado.

### 7. Remover um produto pela integração

Quando um produto sai do cardápio, a remoção também passa pela integração com o Omie, para os dois sistemas continuarem batendo.

{% hint style="warning" %}
Antes de remover, confirme com o suporte qual é o caminho certo para o seu caso e confira se é o produto certo. Remover o cadastro errado tira o item de venda e pode afetar relatórios e estoque. Não apague por conta própria tentando corrigir uma sincronização que falhou.
{% endhint %}

## Como saber que deu certo

1. Produtos do Omie aparecem em **Cardápio > Produtos** no Simpliza após clicar em **Sincronizar Omie**.
2. Adicionais aparecem no caixa ao lançar um produto das categorias marcadas.
3. As vendas do PDV chegam no Omie, sem alerta de taxas na sincronização.
4. Cada forma de recebimento está associada à conta corrente correspondente no Omie.

## Se algo não sincronizar

Confira, nesta ordem:

* **Marcou o cupom fiscal?** Produto, adicional e taxas precisam da opção "Este produto é vendido através de Cupom Fiscal ECF, SAT ou NFC-e (no PDV)" marcada no Omie.
* **O NCM está configurado?** NCM com status não configurado bloqueia a sincronização daquele item.
* **Adicional tem Tipo = Adicional?** Sem a característica exata, ele não é reconhecido como adicional. E ele só aparece no caixa depois de vincular as categorias em **Cardápio > Adicionais**.
* **As taxas estão com a descrição exata?** Tem que ser **Taxa de Entrega** e **Taxa de Serviço**, sem variação.
* **Você sincronizou depois de cadastrar?** A sincronização não acontece sozinha: clique em **Sincronizar Omie** em **Cardápio > Produtos**.
* **Conta ou taxa do cartão errada?** Se o recebimento cai na conta errada ou o cartão entra com valor estranho, não tente corrigir sozinho: chame o suporte.

Se mesmo assim não sincronizar, ou se aparecer qualquer mensagem de erro, fale com o suporte já enviando um print do erro e dizendo o que não apareceu ou caiu errado: produto, adicional, taxa, venda ou conta. Nunca envie APP\_KEY, APP\_SECRET ou senha.

## Próximos passos

* [Como integrar com o Omie](como-integrar-com-o-omie.md)
* [Como cadastrar produtos e categorias](../cardapioeprodutos/como-cadastrar-produtos-e-categorias.md)
* [Como falar com o suporte](../comece-aqui/como-falar-com-o-suporte.md)

***

_Última atualização: dezembro de 2026._
