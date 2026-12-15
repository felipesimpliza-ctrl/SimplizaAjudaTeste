# Como controlar o estoque — versão nova (teste)

O controle de estoque baixa automaticamente os insumos quando você vende no PDV: vendeu 1 hambúrguer, baixa o pão, a carne e o queijo que compõem o lanche. Para isso, cada produto precisa estar ligado aos insumos que consome.

> **Exemplo usado neste guia:** o **X-Burger** é um produto composto que consome 1 pão, 0,180 kg de carne e 1 fatia de queijo. Ao vender 1 X-Burger, o sistema baixa exatamente essas quantidades.

### Antes de começar

* Você precisa entrar com o **usuário administrador** do Simpliza.
* Os produtos já devem estar cadastrados. Se ainda não estão, comece por [Como cadastrar produtos e categorias](../cardapioeprodutos/como-cadastrar-produtos-e-categorias-versao-nova-teste.md).
* Entenda os dois tipos de produto para estoque:
  * **Produto simples:** item de revenda, que você compra pronto e vende como está, como uma lata de refrigerante. Ao cadastrar como simples, um insumo com o mesmo nome é criado e vinculado automaticamente.
  * **Produto composto:** item produzido por você, com ficha técnica, como um lanche. É nele que você vincula cada ingrediente e quanto ele consome.

### Passo a passo

O menu **Estoque** tem três itens: **cadastro de insumos**, **movimentação** e **ficha técnica**. É nos dois primeiros que você cadastra o que controla e lança as entradas e saídas.

#### 1. Cadastre os insumos

Cadastre primeiro as matérias-primas e itens de revenda que você quer controlar, com a unidade certa. O passo detalhado está em [Como cadastrar insumos e composição](como-cadastrar-insumos-e-composicao-versao-nova-teste.md).

#### 2. Vincule os insumos ao produto

1. Clique em **Cardápio** e depois em **Produtos**.
2. Abra a categoria e clique em **editar** no produto.
3. Marque **Produto composto** para item produzido por você.
4. Na composição do produto, selecione cada insumo e informe a **quantidade que deve baixar** a cada venda. Por exemplo: pão **1**, carne **0,180** e queijo **1**.
5. Salve o insumo e depois salve o produto.

Na composição você confere, por insumo: quantidade de consumo, quantidade em estoque, preço de custo e estoque mínimo. Adicional também pode consumir insumo: edite o adicional e selecione os insumos dele da mesma forma. [Veja Como cadastrar adicionais](../cardapioeprodutos/como-cadastrar-adicionais-versao-nova-teste.md).

#### 3. Alimente o estoque com movimentações

O saldo não nasce sozinho: entrada de mercadoria, perda e ajuste são lançados como movimentação.

1. Clique em **Estoque** e depois em **movimentação**.
2. Clique em **+ nova movimentação**.
3. No campo **tipo**, escolha o que aconteceu:
   * **Entrada:** soma a quantidade que chegou ao saldo atual, como a compra de mercadoria.
   * **Saída:** subtrai a quantidade informada do saldo.
   * **Perda:** subtrai indicando que aquela quantidade foi perdida.
   * **Ajuste:** substitui o saldo atual pela quantidade informada. Use para corrigir divergência de contagem.
   * **Consumo:** subtrai o que foi consumido pelo próprio estabelecimento sem gerar venda, como produto de limpeza.
   * **Transferência** e **Produção** também estão disponíveis na lista de tipos. Se não tiver certeza de quando usar cada um na sua operação, confirme com o suporte antes de lançar.
4. Informe a **data**, o **insumo**, a **quantidade** e, se quiser registrar o porquê, o **motivo** e as **observações**. O **valor unitário** também pode ser informado.
5. Clique em **adicionar** e depois em **salvar movimentação**.

{% hint style="warning" %}
Confira insumo e quantidade antes de salvar a movimentação, principalmente no **Ajuste**, que troca o saldo inteiro pelo valor informado.
{% endhint %}

#### 4. Acompanhe o saldo e as movimentações

1. Para ver quanto tem de cada insumo agora, abra **Estoque > cadastro de insumos**: a lista mostra a quantidade em estoque, a unidade, o custo unitário, o preço de venda e o estoque mínimo de cada insumo. O relatório de estoque também mostra a posição atua[l. Veja Como ver os relatórios.](../comece-aqui/como-ver-os-relatorios-versao-nova-teste.md)
2. Se o saldo do sistema não bater com a prateleira, abra **Estoque > movimentação** e use os filtros de **busca**, **tipo** e **período** para conferir o que entrou e saiu daquele insumo. A tela mostra data, insumo, tipo, quantidade, unidade, motivo e usuário de cada lançamento, com os totais de entradas, saídas e saldo, e tem a opção **exportar excel**.
3. Se não encontrar a divergência, faça uma movimentação de **Ajuste** com a contagem real e acompanhe nos dias seguintes.

#### 5. Decida o que acontece quando o estoque zera

Em **Empresa > Configurações do sistema** existe a opção **Bloqueio por estoque zerado**. Com ela ligada, o sistema bloqueia a venda de item sem estoque; desligada, a venda acontece e o saldo pode ficar negativo. Escolha conforme a sua operação e salve[. Veja Como configurar a empresa.](../comece-aqui/como-configurar-a-empresa-versao-nova-teste.md)

### Como saber que deu certo

1. Faça uma venda de teste do produto composto no PDV. Veja C[omo fazer venda no balcão.](../vendas-e-atendimento/como-fazer-venda-no-balcao-versao-nova-teste.md)
2. Volte à posição de estoque e confira se cada insumo baixou exatamente a quantidade vinculada. No exemplo: pão menos 1, carne menos 0,180 kg e queijo menos 1.

### Se o estoque não baixar ou baixar errado

Confira, nesta ordem:

* **O insumo está vinculado ao produto?** Sem vínculo, não há baixa automática.
* **A quantidade de consumo está certa e na unidade certa?** Ingrediente em quilo se informa em quilos: 180 g é **0,180**, não 180.
* **Você salvou duas vezes?** Salve o insumo na composição e depois salve o produto. Sem o segundo salvar, o vínculo se perde.
* **O produto vendido é o composto?** Se a venda saiu por outro cadastro do mesmo item, a baixa segue o vínculo daquele cadastro.
* **O saldo já estava errado antes?** Confira as movimentações do insumo no período e corrija com movimentação de ajuste, se for o caso.

Se a baixa continuar errada mesmo com vínculo e quantidades certos, fale com o suporte já dizendo qual produto vendeu, qual insumo deveria baixar, quanto deveria baixar e quanto baixou, com print da composição do produto. Nunca envie sua senha.

### Próximos passos

* [Como cadastrar insumos e composição](como-cadastrar-insumos-e-composicao-versao-nova-teste.md)
* [Como ver os relatórios](../comece-aqui/como-ver-os-relatorios-versao-nova-teste.md)
* [Como falar com o suporte](../comece-aqui/como-falar-com-o-suporte-versao-nova-teste.md)

***

_Última atualização: dezembro de 2026._
