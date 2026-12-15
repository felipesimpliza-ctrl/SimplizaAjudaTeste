# Como configurar impressoras Elgin, Taicon, Bematech e Epson

Cada modelo tem o seu driver: Elgin i7/i9, Taicon e impressora POS, Bematech MP-4200 TH e Epson TM-T20. Nesta página você instala o driver do seu modelo, confere se o Windows reconheceu a impressora e cadastra a impressora de produção, bar ou cozinha no Simpliza.

> **Exemplo usado neste guia:** uma Elgin i9 ligada por USB no computador da cozinha, cadastrada no Simpliza como **PRODUCAO**, com papel de **80mm**. Troque modelo, nome e tamanho pelos do seu estabelecimento.

## Antes de começar

* Confira o modelo exato na etiqueta da impressora. Driver de outro modelo pode fazer a impressão sair cortada ou nem sair.
* Tenha em mãos a impressora, o cabo de energia, a bobina de papel e o cabo USB. Os modelos atendidos são os ligados por **USB ou rede**; impressora só **Bluetooth não é atendida**.
* Use um computador Windows e tenha permissão de administrador nele para instalar o driver.
* Saiba o tamanho do papel: **80mm** (padrão) ou **58mm** (reduzido).

{% hint style="info" %}
Instalar o driver liga a impressora ao computador, mas não faz o Simpliza imprimir sozinho. Depois do driver, cadastre a impressora no sistema (passo final desta página) e vincule no Simprinter: [Como instalar o Simprinter](como-instalar-o-simprinter.md). O caminho geral, sem separar por modelo, está em [Como instalar a impressora](como-instalar-a-impressora.md).
{% endhint %}

## Passo a passo

### 1. Ligue a impressora e confira o reconhecimento

1. Coloque a bobina de papel e feche a tampa.
2. Conecte o cabo USB na porta traseira da impressora e a outra ponta em uma porta USB traseira do computador.
3. Conecte o cabo de energia na impressora e na tomada e ligue a impressora pelo botão frontal. Confira a luz de energia acesa na parte de cima.
4. No Windows, aperte **Win + R**, digite `control printers` e clique em **OK**.
5. Procure o modelo da sua impressora na lista. Se ela não aparecer, confira o cabo USB nas duas pontas, tente outra porta USB traseira e, se tiver, outro cabo. Só depois instale o driver do seu modelo, nos passos abaixo.

### 2. Elgin i7 ou i9

1. Execute o arquivo de driver da Elgin i7/i9. Baixe o driver só do fabricante ou do link que o suporte indicar para o seu modelo.
2. Na tela de instalação do driver, selecione a opção de instalar o driver da impressora e pressione o botão **seguinte**.
3. Selecione o modelo da sua impressora, **i7** ou **i9**, e pressione **seguinte**.
4. Aguarde o processo de instalação e clique no botão **concluir** para finalizar.
5. Volte à lista de impressoras do Windows (`control printers`) e confira se a Elgin aparece instalada.

### 3. Taicon e impressora POS

1. Execute o instalador do driver da Taicon/POS. Baixe o instalador só do fabricante ou do link que o suporte indicar para o seu modelo.
2. Quando a tela aparecer, clique em **OK**.
3. Na próxima tela, clique em **Next >** para continuar.
4. Marque a opção **i accept the agreement** e clique no botão **Next**.
5. Escolha onde serão instalados os drivers e pressione o botão **Next**.
6. Clique em **Install** e aguarde a instalação do driver.
7. Na tela de configuração que abre depois da instalação, selecione o sistema operacional do seu computador, escolha o driver da sua impressora e selecione a porta onde a impressora está conectada.
8. Use o botão **USB Port Check** para verificar se a porta está correta. Se receber uma mensagem negativa, repita com outra porta.
9. Depois de encontrar a porta correta, clique em **Begin Setup** para finalizar a configuração.

{% hint style="warning" %}
Na Taicon/POS, não clique em **Begin Setup** antes de confirmar a porta com o **USB Port Check**. Porta errada é o erro mais comum nesse modelo.
{% endhint %}

### 4. Bematech MP-4200 TH

1. Abra o instalador do driver da Bematech MP-4200 TH, baixado do fabricante ou do link que o suporte indicar para o seu modelo.
2. Clique em **OK** na janela que abrir e depois clique no botão **Instalar**.
3. Espere os arquivos serem carregados.
4. Selecione o modelo **MP-4200 TH** e clique no botão **Continuar**.
5. Selecione a interface **USB** e clique no botão **Instalar impressora**.
6. Aguarde a instalação terminar. Este passo pode levar alguns minutos.
7. Ao finalizar, clique no botão **Sim** para imprimir uma página de teste.

### 5. Epson TM-T20

1. No navegador, busque o driver pelo modelo da impressora, por exemplo "driver TM-T20", e baixe o instalador do fabricante. Se o arquivo vier compactado, extraia o conteúdo antes de instalar.
2. Execute o instalador do driver.
3. Marque o modelo da impressora e a porta local onde ela está conectada.
4. Conclua a instalação.
5. Volte à lista de impressoras do Windows (`control printers`) e confira se a Epson aparece instalada.

### 6. Cadastre a impressora de produção, bar ou cozinha no Simpliza

1. Entre no Simpliza com o **usuário administrador**.
2. No menu, clique em **Configurações** e depois em **impressoras**.
3. Clique em **+ nova impressora**.
4. Preencha o **Nome** pelo local onde ela fica, por exemplo `PRODUCAO`, `BAR` ou `COZINHA`, e o **Tamanho**: **Padrão 80mm** ou **Reduzido 58mm**.
5. Clique em **cadastrar**.
6. Na lista de impressoras, clique em **vincular produtos** na impressora criada, marque os produtos que devem sair nela e salve.
7. Confira também no cadastro de cada produto: o campo **selecione a impressora onde o produto será impresso** precisa estar preenchido. Escolha a impressora de produção ou **Não imprimir** para item que não vai para a cozinha.

## Como saber que deu certo

1. A impressora aparece na lista do Windows (`control printers`) com o modelo certo.
2. Na Bematech, a página de teste saiu na impressora certa ao clicar em **Sim**.
3. A impressora aparece em **Configurações > impressoras** com nome e tamanho certos, e os produtos estão vinculados a ela.
4. Com o Simprinter aberto e vinculado, faça uma venda de teste com um produto vinculado e confira a impressão automática no local certo: produção, bar ou cozinha.

## Se não funcionar

* **O Windows não reconhece:** volte ao cabo USB nas duas pontas, à porta USB traseira e ao driver do modelo exato da etiqueta. Não instale driver de modelo diferente achando que serve.
* **Taicon/POS instalada, mas não imprime:** confira se a porta foi confirmada com o **USB Port Check** antes do **Begin Setup**. Se a porta estava errada, refaça a configuração escolhendo outra porta.
* **Página de teste sai, mas o pedido não:** o problema tende a estar no Simprinter ou no vínculo do produto. Veja [A impressora não imprime](impressora-nao-imprime.md).
* **Sai no local errado, por exemplo produção no caixa:** confira o vínculo de produtos da impressora e se outro computador está usando o mesmo usuário de caixa. Cada computador deve ter o seu próprio usuário.
* **O instalador dá erro ou você não encontra o driver do modelo:** não baixe driver de site desconhecido. Fale com o suporte e peça o link certo para o seu modelo.

## Quando chamar o suporte

Se mesmo assim não resolver, fale com o suporte pelo WhatsApp **(44) 99134-3810** ou pelo e-mail **contato@simpliza.com.br** e já envie o modelo exato da impressora, um print da lista de impressoras do Windows e da tela **Configurações > impressoras**, e diga se a página de teste saiu. Não envie sua senha. Veja também [Como falar com o suporte](../comece-aqui/como-falar-com-o-suporte.md).

## Próximos passos

* [Como instalar a impressora](como-instalar-a-impressora.md)
* [Como instalar o Simprinter](como-instalar-o-simprinter.md)
* [A impressora não imprime](impressora-nao-imprime.md)
* [Como cadastrar produtos e categorias](../cardapioeprodutos/como-cadastrar-produtos-e-categorias.md)

***

_Última atualização: dezembro de 2026._
