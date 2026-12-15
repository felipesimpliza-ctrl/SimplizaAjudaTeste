# Erros ao emitir nota — versão nova (teste)

A nota não emitiu e apareceu uma mensagem de erro? Antes de tentar de novo várias vezes, confira os três pontos que mais travam a emissão. Se estiver tudo certo e o erro continuar, o suporte resolve com o print da mensagem.

> **Exemplo usado neste guia:** você fechou a venda no balcão, a NFC-e não saiu e a tela mostrou uma mensagem de erro. Anote a mensagem exatamente como aparece: ela é a pista principal.

## Confira antes de tentar de novo

1. **Certificado digital válido e atualizado.** Certificado vencido impede a emissão. Se venceu ou está prestes a vencer, atualize primeiro. Veja [Como atualizar o certificado digital](como-atualizar-o-certificado-digital-versao-nova-teste.md).
2. **Credenciamento na Sefaz.** A empresa precisa estar credenciada para o tipo de documento que você quer emitir. Em Santa Catarina, veja [Credenciamento em Santa Catarina](credenciamento-em-santa-catarina-versao-nova-teste.md) e lembre que a liberação leva até 2 dias úteis. Em outros estados, confirme com a contabilidade.
3. **Cadastro e tributação dos produtos.** A tributação (como NCM e classe fiscal) é definida com a contabilidade. Se você usa o Omie, o produto precisa estar com o NCM configurado e com a opção de venda por cupom fiscal/NFC-e marcada, senão pode travar a emissão. Veja [Como integrar com o Omie](../integracoes-e-estoque/como-integrar-com-o-omie-versao-nova-teste.md).

Só depois dessas três conferências tente emitir novamente, uma vez.

{% hint style="warning" %}
Não fique tentando emitir várias vezes seguidas sem conferir certificado e credenciamento, e não apague nem altere cadastro fiscal por conta própria para "ver se vai". Tributação errada gera nota errada: ajuste com a contabilidade.
{% endhint %}

## Quando chamar o suporte

Chame o suporte, já enviando um **print da mensagem de erro exatamente como aparece na tela**, quando:

* O erro continua mesmo com certificado, credenciamento e cadastro conferidos.
* Deu erro ao salvar o certificado digital.
* Já passaram os 2 dias úteis do credenciamento e a emissão não liberou.
* Apareceu mensagem de **notas gerenciais** no fechamento de caixa, indicando vendas sem nota fiscal.
* Você não encontra menu ou tela fiscal no sistema, o que pode indicar que o módulo não está liberado na conta.
* A Sefaz parece fora do ar ou a emissão parou de repente para todas as vendas.

Para agilizar, diga também: se você já emitia normalmente e parou, ou se nunca conseguiu emitir; se é NFC-e (balcão) ou NF-e; e em qual estado fica a empresa. Veja [Como falar com o suporte](../comece-aqui/como-falar-com-o-suporte-versao-nova-teste.md).

{% hint style="danger" %}
Nunca envie a senha do certificado, o arquivo .pfx, sua senha do sistema ou qualquer chave pelo chat ou WhatsApp, mesmo que pareça necessário para resolver o erro. O suporte não precisa disso para analisar a mensagem.
{% endhint %}

## Como saber que deu certo

Deu certo quando a nota emite sem mensagem de erro e o XML dela entra no arquivo do período para a contabilidade. Veja [Como exportar os XMLs para a contabilidade](como-exportar-os-xmls-para-a-contabilidade-versao-nova-teste.md).

## Próximos passos

* [Como habilitar a emissão de notas](como-habilitar-a-emissao-de-notas-versao-nova-teste.md)
* [Como atualizar o certificado digital](como-atualizar-o-certificado-digital-versao-nova-teste.md)
* [Como falar com o suporte](../comece-aqui/como-falar-com-o-suporte-versao-nova-teste.md)

***

_Última atualização: dezembro de 2026._
