# Como integrar com o Omie — versão nova (teste)

A integração com o Omie troca dados entre os dois sistemas: os produtos cadastrados no Omie aparecem no cardápio do Simpliza e as vendas feitas no PDV são enviadas para o Omie. Para funcionar, produtos, adicionais e as duas taxas precisam estar cadastrados do jeito certo no Omie antes de sincronizar.

> **Exemplo usado neste guia:** você cadastra o produto e o adicional de bacon no Omie, cadastra as taxas de entrega e de serviço, sincroniza no Simpliza e libera o adicional nas categorias do caixa.

## Antes de começar

* Você precisa ter acesso ao **Omie** e entrar no Simpliza com o **usuário administrador**.
* A integração precisa já estar configurada com as chaves do Omie informadas no Simpliza. Se você não sabe se isso já foi feito, [fale com o suporte](../comece-aqui/como-falar-com-o-suporte-versao-nova-teste.md) antes de continuar.
* Os dados fiscais de cada NCM devem ser confirmados com a sua **contabilidade**. Não invente NCM nem tributação.
* Nunca envie chave de integração, senha ou certificado pelo chat.

{% hint style="warning" %}
A sincronização não é automática: depois de cadastrar ou alterar no Omie, é preciso clicar em **Sincronizar Omie** no Simpliza. E se aparecer qualquer erro na integração, não tente corrigir sozinho: chame o suporte com um print da mensagem.
{% endhint %}

## Passo a passo

### 1. Cadastre o produto no Omie

1. No Omie, clique em **Compras, Estoque e Produção**.
2. Clique em **Cadastrar Produtos** e depois em **Incluir**.
3. Preencha uma **família** e a **descrição** do produto.
4. Na aba **Informações adicionais**, marque **"Este produto é vendido através de Cupom Fiscal ECF, SAT ou NFC-e (no PDV)"**. Sem marcar isso, o produto não sincroniza.
5. Preencha o **Código NCM** e garanta que ele está configurado, como no passo 4.

### 2. Cadastre o adicional no Omie

O adicional é cadastrado como produto, com um detalhe a mais:

1. Repita os passos do produto: família, descrição e a marcação de cupom fiscal na aba **Informações adicionais**.
2. Na aba **Características**, inclua uma característica com nome **Tipo** e conteúdo **Adicional**, exatamente assim, com a primeira letra maiúscula nos dois.
3. Preencha o **Código NCM** configurado e clique em **Salvar**.

### 3. Cadastre as taxas de entrega e de serviço no Omie

Sem esses dois produtos, as vendas do PDV não sincronizam com o Omie.

1. No Omie, clique em **Compras, Estoque e Produção**, depois em **Cadastrar Produtos** e em **Incluir**.
2. Cadastre a taxa de entrega com estes dados exatos:
   * **Descrição:** exatamente **Taxa de Entrega**. É assim que o Simpliza identifica o produto.
   * **Unidade:** **Unidade (UN)**.
   * **Código NCM:** **2106.90.90** ou **0000.00.00**, configurado com os dados fiscais.
   * **Família:** uma já existente ou uma nova chamada **Taxas**.
3. Na aba **Informações Adicionais**, marque a opção de cupom fiscal e clique em **Salvar**.
4. Para a taxa de serviço, selecione o item **Taxa de Entrega** e clique em **Duplicar**.
5. Confirme em **Sim**, clique em **Visualizar**, altere a descrição para exatamente **Taxa de Serviço** e clique em **Salvar**.

### 4. Confira se os NCM estão configurados

1. Todos os NCM usados nos produtos, adicionais e taxas precisam estar com status **configurado** no Omie. NCM não configurado não sincroniza.
2. A configuração fica em **Vendas e NF-e > Configurar os impostos > CF-e SAT e NFC-e**.
3. Os dados fiscais de cada NCM devem ser preenchidos com a orientação da sua contabilidade.

### 5. Sincronize no Simpliza

1. Entre no administrativo do Simpliza.
2. Clique em **Cardápio** e depois em **Produtos**.
3. Clique no botão **Sincronizar Omie** e aguarde terminar. Ao finalizar, o sistema volta para a tela inicial.
4. Se a mensagem de alerta sobre as taxas continuar aparecendo, revise os cadastros dos passos anteriores e sincronize de novo.

### 6. Libere os adicionais no caixa

Adicional sincronizado não aparece no caixa sozinho:

1. No administrativo, clique em **Cardápio** e depois em **Adicionais**.
2. Edite cada adicional e marque as categorias de produtos em que ele deve ficar disponível.
3. Salve. Por exemplo, marcando a categoria Lanches, todos os lanches passam a ter aquele adicional para lançar. Veja também [Como cadastrar adicionais](../cardapioeprodutos/como-cadastrar-adicionais-versao-nova-teste.md).

## Como saber que deu certo

1. Os produtos cadastrados no Omie aparecem em **Cardápio > Produtos** no Simpliza, prontos para vender.
2. Os adicionais aparecem no caixa ao lançar um produto das categorias marcadas.
3. As vendas do PDV passam a chegar no Omie, sem alerta de taxas na sincronização.

## Se não sincronizar

Confira, nesta ordem:

* **Marcou o cupom fiscal?** Produto, adicional e taxas precisam da opção "Este produto é vendido através de Cupom Fiscal ECF, SAT ou NFC-e (no PDV)" marcada no Omie.
* **O NCM está configurado?** NCM com status não configurado bloqueia a sincronização daquele item.
* **Adicional tem Tipo = Adicional?** Sem a característica exata, ele não é reconhecido como adicional.
* **As taxas estão com a descrição exata?** Tem que ser **Taxa de Entrega** e **Taxa de Serviço**, sem variação.
* **Você clicou em Sincronizar Omie depois de cadastrar?** A sincronização não acontece sozinha.

Se mesmo assim não sincronizar, ou se aparecer qualquer mensagem de erro, fale com o suporte já enviando um print do erro e dizendo o que não apareceu: produto, adicional, taxa ou venda. Nunca envie as chaves da integração pelo chat.

## Próximos passos

* [Como cadastrar produtos e categorias](../cardapioeprodutos/como-cadastrar-produtos-e-categorias-versao-nova-teste.md)
* [Como controlar o estoque](como-controlar-o-estoque-versao-nova-teste.md)
* [Como falar com o suporte](../comece-aqui/como-falar-com-o-suporte-versao-nova-teste.md)

***

_Última atualização: dezembro de 2026._
