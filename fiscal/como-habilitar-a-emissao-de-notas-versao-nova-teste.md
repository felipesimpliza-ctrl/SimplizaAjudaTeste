# Como habilitar a emissão de notas — versão nova (teste)

Habilitar a emissão é deixar a empresa pronta para emitir nota fiscal eletrônica no Simpliza: a **NFC-e**, que é a nota da venda no balcão, e a **NF-e**, que é outro documento. Não é um botão único: são algumas conferências que precisam estar certas antes da primeira nota.

> **Exemplo usado neste guia:** você abriu a loja, já vende no PDV e agora quer que cada venda no balcão gere a NFC-e. Antes de tentar emitir, confira o checklist abaixo na ordem.

## Antes de começar

Você vai precisar de:

* **Inscrição Estadual ativa** da empresa.
* **Certificado digital** da empresa, com o arquivo e a senha dele em mãos.
* Saber o **regime tributário** da empresa. Se não souber, pergunte à sua contabilidade.
* A empresa **credenciada na Sefaz** do seu estado para o tipo de documento que você quer emitir.

{% hint style="danger" %}
Nunca envie a senha do certificado, o arquivo do certificado (.pfx), senha do sistema ou qualquer chave pelo chat ou WhatsApp. A senha do certificado é digitada só na tela do sistema, por você.
{% endhint %}

## Checklist para deixar a empresa pronta

### 1. Confira a Inscrição Estadual

A empresa precisa ter Inscrição Estadual ativa. Sem ela, a emissão não é habilitada. Se você não sabe a situação da sua inscrição, confirme com a contabilidade antes de continuar.

### 2. Deixe o certificado digital válido e atualizado

Certificado vencido ou desatualizado impede a emissão. Se o seu venceu ou vai vencer, atualize antes de tentar emitir. Veja [Como atualizar o certificado digital](como-atualizar-o-certificado-digital-versao-nova-teste.md).

### 3. Valide o regime tributário e a tributação dos produtos

O regime tributário da empresa precisa estar correto, e a tributação de cada produto (como NCM e classe fiscal) é definida com a sua contabilidade. No sistema, as classes fiscais ficam em **Fiscal > Classe fiscal**, onde dá para editar ou criar; depois do ajuste, confira o vínculo nos produtos em **Cardápio > Produtos**. Se você usa a integração com o Omie, o produto também precisa estar com o NCM configurado por lá. Veja [Como integrar com o Omie](../integracoes-e-estoque/como-integrar-com-o-omie-versao-nova-teste.md).

### 4. Confirme o credenciamento na Sefaz

A empresa precisa estar credenciada na Sefaz do estado para o tipo de documento. Se a sua empresa é de Santa Catarina, o passo a passo está em [Credenciamento em Santa Catarina](credenciamento-em-santa-catarina-versao-nova-teste.md). Para outros estados, fale com a contabilidade ou com o suporte, porque o caminho muda por estado.

### 5. Confira a opção de validar CPF/CNPJ na nota

Em **Empresa > Configurações do sistema** existe a opção **Validar CPF/CNPJ para emissão de nota**. Decida com a contabilidade se ela deve ficar ligada na sua operação e salve. Veja [Como configurar a empresa](../comece-aqui/como-configurar-a-empresa-versao-nova-teste.md). No fechamento da venda no PDV, o cliente pode ser identificado com nome e CPF/CNPJ.

## E se não aparece nenhum menu fiscal?

Se você entrou como administrador e não encontra menu ou tela fiscal no sistema, pode ser que o módulo fiscal ainda não esteja liberado para a sua conta. Nesse caso, não adianta procurar botão escondido: [fale com o suporte](../comece-aqui/como-falar-com-o-suporte-versao-nova-teste.md) dizendo que quer habilitar a emissão de notas e já informe se você já tem Inscrição Estadual ativa, certificado digital válido e qual é o regime tributário da empresa. Nunca envie a senha nem o arquivo do certificado.

O mesmo vale se a empresa trocou de CPF/CNPJ: a troca com emissão de nota exige o certificado do novo documento e é feita com a equipe. Fale com o suporte antes de tentar emitir pelo documento novo.

## Como saber que deu certo

A empresa está pronta quando: a Inscrição Estadual está ativa, o certificado está válido e atualizado no sistema, o regime e a tributação foram validados com a contabilidade e o credenciamento na Sefaz está feito. A partir daí, a nota acompanha a venda; se aparecer qualquer mensagem de erro na emissão, não tente várias vezes seguidas: siga [Erros ao emitir nota](erros-ao-emitir-nota-versao-nova-teste.md).

## Se a nota não emitir

Confira, nesta ordem: certificado válido, credenciamento feito para o documento certo e cadastro/tributação dos produtos. Se estiver tudo conferido e mesmo assim der erro, fale com o suporte enviando um print da mensagem de erro exatamente como aparece na tela. Nunca envie sua senha nem o arquivo do certificado.

## Próximos passos

* [Como atualizar o certificado digital](como-atualizar-o-certificado-digital-versao-nova-teste.md)
* [Como exportar os XMLs para a contabilidade](como-exportar-os-xmls-para-a-contabilidade-versao-nova-teste.md)
* [Erros ao emitir nota](erros-ao-emitir-nota-versao-nova-teste.md)
* [Como falar com o suporte](../comece-aqui/como-falar-com-o-suporte-versao-nova-teste.md)

***

_Última atualização: dezembro de 2026._
