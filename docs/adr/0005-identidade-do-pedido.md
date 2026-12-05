# ADR-0005 — Identidade do pedido: UUID interno + código curto com data

- **Status:** Aceito — 2026-11-22
- **Contexto do projeto:** o modelo herdado do catálogo **não tem identificador de pedido**
  ([`modelo-de-pedido.md`](../modelo-de-pedido.md)). Independente de stack.
- **Revisões:** 2026-12-05: **D2** fixa que `DDMM` é a data do **cadastro** e que `NN` cresce para
  três dígitos acima de 99; o exemplo de ordenação nas Consequências passa a mostrar o caso real
  (itens 7 e 19 de [`decisoes-pendentes.md`](../decisoes-pendentes.md), PR #9).

## Contexto

A equipe fala de pedido **em voz alta e no WhatsApp**. Um identificador técnico resolve o
banco e não resolve a conversa: UUID é impronunciável.

Duas tentativas óbvias falham por motivos opostos:

- **Sequencial global** (`1`, `2`, … `1378`) — em três meses chega a quatro dígitos e fica
  difícil de falar.
- **Reinício diário sem data** (`1`..`N`, zerando todo dia) — mantém o número curto, mas
  *"pedido 3"* lido no dia seguinte aponta para outro pedido.

## Decisão

**D1 — UUID interno como chave primária.** É o que as relações e a auditoria usam. Nunca é
mostrado nem falado.

**D2 — Código humano `DDMM-NN`**, com o contador **reiniciando a cada dia**: `2211-03` é o
terceiro pedido de 22 de novembro. O reinício diário é o que mantém `NN` em um ou dois
dígitos; o prefixo de data é o que remove a ambiguidade entre dias. Os dois juntos resolvem os
dois problemas do Contexto.

Duas precisões da revisão de 2026-12-05:

- **`DDMM` é a data do cadastro**, não a da entrega (item 19). É a data em que o pedido nasce que
  a loja usa ao falar dele. E o código **não é o jeito normal de falar de um pedido**: na conversa
  é *"o pedido da Bárbara"*, *"o do final 5544"* — o código serve para o caso extremo (*"houve
  problema no pedido XXXX-XX"*). É dessa constatação que sai o requisito de **busca por nome e por
  final de telefone** (item 36 de [`decisoes-pendentes.md`](../decisoes-pendentes.md)).
- **`NN` cresce para três dígitos acima de 99** (item 7). Dizer "um ou dois dígitos" era falso para
  um pico como o Dia dos Namorados, em que a loja relata ~400 pedidos: o formato **não é de
  largura fixa**, é o contador em decimal, e `1206-137` é código válido. O reinício diário
  continua sendo o que mantém o número curto **no dia normal**, que é o caso comum.

**D3 — `unique (data, numero)` no banco, e o número vem de sequência por dia.** Nunca de
`count(*) + 1`: duas inserções simultâneas leriam a mesma contagem. A restrição de unicidade
é a rede de segurança — em dia de pico ela é o que impede dois pedidos com o mesmo código.

**D4 — O código é para falar, não para ordenar nem para identificar.** Nenhuma lógica de
domínio resolve pedido por ele.

## Consequências

- `DDMM-NN` **não ordena cronologicamente** como texto, e o problema é maior que a virada do ano:
  **`0212` (2 de dezembro) ordena antes de `1501` (15 de janeiro)**, porque o dia vem antes do mês
  na string — duas datas do mesmo período, invertidas. Aceito: ordenação usa a **data real** do
  pedido, e o código existe para a conversa. Inverter para `MMDD` resolveria a ordenação e
  estragaria a leitura em voz alta, que é o propósito do código.
- O código **não é único no histórico de vários anos** — `2211-03` repete em 2027. Para a
  conversa do dia a dia isso não atrapalha; para busca no histórico, a chave é data + código.
- A sequência por dia é estado do lado do servidor. Precisa existir antes do primeiro
  cadastro, junto com a tabela de pedidos.
