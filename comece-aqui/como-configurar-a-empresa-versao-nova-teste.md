# Como configurar a empresa — versão nova (teste)

Na tela da empresa ficam os dados do seu estabelecimento e as regras gerais do sistema: como a pizza de dois sabores é cobrada, taxa de serviço, senhas de operação e outros comportamentos do PDV. Vale revisar uma vez na implantação e sempre que algo mudar.

## Onde fica

Entre como administrador e, no perfil, clique em **empresa**. A tela tem três blocos: **Dados**, **Endereço** e **Configurações sistema**. Ao terminar, clique em **salvar informações**.

## Dados da empresa

* **CNPJ/CPF:** o documento do cadastro; aparece bloqueado para edição.
* **Telefone** e **E-mail para recuperação de senha:** mantenha o e-mail sempre atualizado, é para ele que vai a recuperação de acesso. Veja [Como entrar e recuperar a senha](como-entrar-e-recuperar-a-senha-versao-nova-teste.md).
* **Razão social** e **Nome fantasia:** o nome fantasia é o que o cliente reconhece.

## Endereço

Preencha **Cep, Endereço, Número, Bairro, Estado** e **Cidade**, com complemento se houver. Os campos **Latitude** e **Longitude**, com o botão **Buscar** e a **Chave Google Maps**, servem para localizar o estabelecimento no mapa, o que ajuda em entregas e taxas por distância.

## Configurações do sistema que mais importam

* **Cobrança da pizza:** escolha **Cobrar por maior valor**, em que a pizza de dois sabores custa o preço do sabor mais caro, ou **Cobrar valor proporcional de cada sabor**, em que cada metade entra pelo seu preço. Isso muda o total da pizza meio a meio no PDV e no site.
* **Taxa de serviço (%):** o percentual sugerido para mesa e comanda. Se ficar em 0%, a taxa não vem preenchida e precisa ser informada na conta. Veja [Como cobrar taxa de serviço](../vendas-e-atendimento/como-cobrar-taxa-de-servico-versao-nova-teste.md).
* **Senha para operações de caixa** e **Senha de exclusão venda e itens:** protegem ações sensíveis, como mexer no caixa e excluir venda ou item. Combinam com **Pedir motivo?** e **Onde aplicar?**, para registrar por que a ação foi feita.
* **Aplicar senha de exclusão para desconto:** exige senha também para dar desconto, além do limite por usuário.
* **Bloquear fechamento de caixa:** com essa opção ligada, o fechamento do caixa fica bloqueado para o operador. Se o botão de fechar não responder, confira esta opção aqui antes de chamar o suporte. Veja [Como abrir e fechar o caixa](../caixa-e-financeiro/como-abrir-e-fechar-o-caixa-versao-nova-teste.md).
* **Bloqueio por estoque zerado:** impede vender item sem estoque.
* **Esconder adicionais valor zero na impressão:** não imprime adicional gratuito no comprovante.
* **Separar via do motoboy:** gera via separada para o entregador.
* **Desativa alteração de quantidade no PDV:** trava a quantidade do item lançado.
* **Habilitar pagamento de itens (Mesa e Comanda):** permite pagar itens separados da conta.
* **Validar CPF/CNPJ para emissão de nota:** confere o documento do cliente antes de emitir.

{% hint style="warning" %}
Mude uma opção de cada vez e teste em seguida, de preferência fora do horário de pico. Opções como cobrança da pizza e taxa de serviço mudam o valor que o cliente paga.
{% endhint %}

## Como saber que deu certo

Salve, saia da tela e volte: os dados e opções devem estar como você deixou. Depois faça uma venda de teste conferindo o comportamento que você alterou, por exemplo o total de uma pizza de dois sabores.

***

_Última atualização: dezembro de 2026._
