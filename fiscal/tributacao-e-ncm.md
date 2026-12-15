# Tributação e NCM

A tributação e o NCM dizem como cada produto é tratado na nota fiscal. No Simpliza, isso fica na classe fiscal dos produtos; na integração com a Omie, cada NCM precisa estar configurado antes de sincronizar, senão o produto não sincroniza e pode travar a emissão da nota.

> **Exemplo usado neste guia:** um produto novo entrou no cardápio, a contabilidade passou o NCM e a tributação dele, e você precisa deixar isso configurado no Simpliza e, se usa Omie, também na Omie, antes de vender e emitir nota.

## Antes de começar

* Peça o NCM e os dados de tributação de cada produto para a sua **contabilidade**. É ela quem define o código e as regras fiscais do seu estabelecimento, conforme o seu regime e o seu estado.
* Tenha em mãos a lista de produtos que vão mudar e os dados que a contabilidade passou para cada um.
* Se você usa a integração com a Omie, tenha acesso à sua conta da Omie para conferir os NCM por lá também.

{% hint style="warning" %}
Não copie NCM, alíquota ou tributação de outro estabelecimento, de exemplo da internet ou de produto parecido. Código ou regra errada pode fazer a nota ser rejeitada ou sair com imposto errado. Na dúvida, confirme com a contabilidade antes de salvar.
{% endhint %}

{% hint style="info" %}
Se o menu fiscal não aparecer no seu Simpliza, o módulo pode não estar liberado na sua conta. Nesse caso, não tente configurar por outro caminho: fale com o suporte. Veja [Como habilitar a emissão de notas](como-habilitar-a-emissao-de-notas.md).
{% endhint %}

## Passo a passo

### 1. Configure a classe fiscal no Simpliza

1. Entre no Simpliza com o usuário administrador, o **adm**.
2. Acesse **Fiscal** e depois **Classe fiscal**. É lá que ficam os meios de tributação configurados.
3. Edite a classe fiscal existente ou crie uma nova, preenchendo os dados exatamente como a contabilidade passou.
4. Salve a classe fiscal.
5. Depois do ajuste, acesse **Cardápio > Produtos** e refaça o vínculo da classe fiscal nos produtos, ou atualize os produtos, se necessário.
6. Confira um produto de cada vez: produto sem tributação vinculada ou com vínculo antigo continua emitindo com a regra anterior.

### 2. Configure o NCM na Omie, se você usa a integração

Faça esta parte antes de sincronizar os produtos com o Simpliza.

1. No cadastro do produto na Omie, preencha o campo **Codigo NCM** com o código que a contabilidade passou e salve.
2. Na aba **Informações adicionais** do produto, marque a opção **Este produto é vendido através de Cupom Fiscal ECF, SAT ou NFC-e (no PDV)**. Sem essa opção marcada, o produto não sincroniza.
3. Para o adicional, cadastre ele como produto na Omie, preencha o **Codigo NCM**, marque a mesma opção de cupom fiscal e salve.
4. Confira se todos os NCM usados nos produtos estão com status **configurado** dentro da Omie. NCM não configurado não sincroniza.
5. Para configurar um NCM, clique em **Configurar os impostos** no menu **Vendas e NF-e**.
6. Clique em **CF-e SAT e NFC-e**.
7. Dê dois cliques no NCM que estiver como não configurado e preencha as informações solicitadas com os dados fiscais confirmados pela sua contabilidade.
8. Volte à lista e confira se o NCM ficou com status **configurado** antes de sincronizar.

{% hint style="info" %}
Para a Taxa de Entrega e a Taxa de Serviço na Omie, o cadastro usa o Código NCM **2106.90.90** ou **0000.00.00**, e mesmo assim é preciso confirmar com a contabilidade e deixar esse NCM configurado com os dados fiscais, como nos passos acima. O passo a passo completo das taxas está em [Como integrar com o Omie](../integracoes-e-estoque/como-integrar-com-o-omie.md).
{% endhint %}

## Como saber que deu certo

1. A classe fiscal está salva em **Fiscal > Classe fiscal** e vinculada aos produtos em **Cardápio > Produtos**.
2. Na Omie, os produtos têm **Codigo NCM** preenchido, a opção de cupom fiscal marcada e todos os NCM com status **configurado**.
3. Depois de sincronizar, o produto aparece no Simpliza e a nota emite sem erro de cadastro ou de NCM. Se a nota der erro, veja [Erros ao emitir nota](erros-ao-emitir-nota.md).

## Se não funcionar

* **O menu Fiscal não aparece:** o módulo fiscal pode não estar liberado na sua conta. Fale com o suporte antes de tentar outro caminho e veja [Como habilitar a emissão de notas](como-habilitar-a-emissao-de-notas.md).
* **Produto da Omie não sincroniza:** confira o **Codigo NCM** preenchido, o NCM com status **configurado** e a opção **Este produto é vendido através de Cupom Fiscal ECF, SAT ou NFC-e (no PDV)** marcada. Produto com NCM não configurado não sincroniza.
* **A nota continua saindo com a tributação antiga:** confira se, depois de editar a classe fiscal, você refez o vínculo ou atualizou os produtos em **Cardápio > Produtos**.
* **Você não sabe qual NCM ou qual tributação usar:** não chute nem copie de outro produto. Pergunte para a sua contabilidade e só depois preencha.
* **A nota deu erro mesmo com tudo configurado:** anote a mensagem de erro exata, tire um print e fale com o suporte. Veja [Erros ao emitir nota](erros-ao-emitir-nota.md).

## Quando chamar o suporte

Fale com o suporte pelo WhatsApp **(44) 99134-3810** ou pelo e-mail **contato@simpliza.com.br** se o menu fiscal não aparecer, se o produto não sincronizar mesmo com o NCM configurado ou se a nota der erro depois da configuração. Já envie o CNPJ ou CPF do cadastro, o nome do produto, o NCM usado e um print da tela ou do erro. Não envie senha, certificado digital nem chaves da integração. Veja também [Como falar com o suporte](../comece-aqui/como-falar-com-o-suporte.md).

## Próximos passos

* [Como habilitar a emissão de notas](como-habilitar-a-emissao-de-notas.md)
* [Erros ao emitir nota](erros-ao-emitir-nota.md)
* [Como integrar com o Omie](../integracoes-e-estoque/como-integrar-com-o-omie.md)
* [Reforma tributária](reforma-tributaria.md)

***

_Última atualização: dezembro de 2026._
