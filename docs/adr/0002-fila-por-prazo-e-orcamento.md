# ADR-0002 — Fila por prazo e orçamento de produção ao longo do dia

- **Status:** Aceito — 2026-11-22
- **Contexto do projeto:** depende de [ADR-0001](0001-peso-como-unidade-de-capacidade.md)
  (peso). Independente de stack.
- **Revisões:** 2026-12-05: **D1** ganha a nota de que o EDF é a prática da loja e de que "mover
  pedido de horário" é a válvula; **D2/D3** fixam que o prazo é o **fim** da janela e que a
  capacidade disponível começa **agora**; **D4** passa a ser o eixo Tempo com 4 valores e dois
  sinais de disparo; a consequência do pedido sem janela deixa de estar em aberto (itens 2, 3, 4,
  12 e 30 de [`decisoes-pendentes.md`](../decisoes-pendentes.md), PR #9).
  2026-12-05: **D3** fixa que pedido em `cadastrado` entra na conta de viabilidade, e que a
  exclusão é por estado terminal ou já produzido, nunca por falta de conferência (item 34,
  PR #10).

## Contexto

O pedido já nasce com **data** (ISO `yyyy-mm-dd`) e **janela de horário** — o catálogo
trabalha com **períodos de 1 hora**, e o app adota o mesmo agrupamento. Duas perguntas
diferentes precisam ser respondidas pela mesma estrutura:

- *"ainda dá para encaixar?"* (atendente, no momento de aceitar)
- *"o que eu faço agora?"* (produção, durante o dia)

A palavra "fila" sugere ordem de chegada, mas buquê é **perecível com prazo marcado**: um
pedido registrado hoje para o dia 30 não vem antes de um registrado amanhã para o dia 24.

## Decisão

**D1 — Ordenação por prazo mais próximo primeiro (EDF).** O prazo é a janela de 1 hora da
entrega ou retirada. *Earliest Deadline First* tem a propriedade de que **se existe alguma
ordem capaz de cumprir todos os prazos, EDF cumpre**. Consequência prática: **não existe
prioridade manual** na fila, e não precisa existir.

> **Nota (2026-12-05, item 30).** O EDF não é importão teórica: é **como a loja já trabalha** — *"o
> que está mais perto do horário é prioridade"*. E a válvula de escape que a loja usa é **mover o
> pedido de horário**, que muda o **prazo** e portanto a posição pelo próprio EDF. Não é
> prioridade manual reintroduzida pela porta de trás: é a loja mudando o compromisso com a
> cliente, que é um fato novo, não uma preferência de ordem.

**D2 — Capacidade é fluxo acumulado, não cota isolada por janela.** O trabalho de um buquê
para as 14h acontece **antes** das 14h, então orçamento preso dentro da janela de entrega não
modela a realidade. A capacidade disponível até um instante `T` é a soma dos limites das horas
até `T`:

```
capacidade(até T) = Σ limite(h), para toda hora h ≤ T, com h ≥ agora
```

Duas precisões da revisão de 2026-12-05:

- **`T` é o fim da janela, não o começo** (item 3). Um pedido "das 14h às 15h" tem prazo **15h**.
  A janela de 1 hora existe justamente para ser **margem** — movimento, imprevisto, entrega — e
  para **nunca haver horário exato**: a cliente que marca 9h–10h aceita receber no último minuto,
  e a loja avisa quando fica pronto antes.
- **A soma começa em `agora`, não no começo do dia** (item 4). Hora que já passou não entrega mais
  capacidade, e a hora corrente entrega **só o que resta dela**. O tempo não volta: o que atrasou,
  atrasou, e não há como usá-lo retroativamente.

**D3 — Teste de viabilidade do dia.** Para **cada** janela `T`:

```
Σ peso dos pedidos com prazo ≤ T   ≤   capacidade(até T)
```

Válido para todas as janelas ⇒ dia viável. Se quebra, a conta diz **em qual janela** e **de
quanto**. É uma passada única sobre a lista já ordenada por D1. O resultado é **aviso**, nunca
bloqueio ([ADR-0001](0001-peso-como-unidade-de-capacidade.md) D6).

> **Nota (2026-12-05, item 4).** Pela segunda precisão de D2, **viabilidade é propriedade do
> instante, não do dia**: a mesma lista de pedidos é viável às 8h e inviável às 11h sem ninguém
> ter cadastrado nada. **Pedido já pronto também sai da conta** — o peso dele não falta mais ser
> produzido. Isso muda a assinatura do domínio, que passa a receber `agora`
> ([ADR-0007](0007-dominio-puro-e-porta-de-ingestao.md) D2).

> **Nota (2026-12-05, item 34).** **Pedido em `cadastrado` entra na conta**, mesmo sem ninguém ter
> conferido. Capacidade mede **trabalho comprometido**, e o compromisso com a cliente nasce no
> cadastro: conferir é ato interno da loja e não desfaz promessa nenhuma. Deixar o primeiro
> estado fora da conta faria a viabilidade mentir — com 23 pedidos não conferidos para as 16h, o
> teste acima acusaria a folga de um dia vazio. A conta exclui pedido por **estado terminal ou
> já produzido** (`pronto`, `em rota`, `entregue`, `retirado`, `cancelado`), nunca por falta de
> conferência. O estado e o nome são do
> [ADR-0003](0003-estados-do-pedido-em-eixos.md) D8.

**D4 — O eixo Tempo é derivado e nunca é armazenado.** São **quatro valores** — `adiantado`,
`no tempo`, `atrasando`, `atrasado` ([ADR-0003](0003-estados-do-pedido-em-eixos.md) D1).

```
folga = capacidade restante até o prazo − peso que falta produzir
```

Guardar essa classificação num campo garante que ela estará errada na próxima vez que a tela abrir,
porque **ela muda com o relógio sem ninguém tocar em nada**.

**`atrasando` dispara pelo pior de dois sinais** (revisão de 2026-12-05, item 2):

1. **folga baixa da janela** — a conta acima perto de zero;
2. **tempo absoluto restante menor que o que falta montar do próprio pedido** — um buquê que não
   entrou em produção e tem 15 minutos até o prazo está atrasando **mesmo com folga enorme no
   dia**.

O sinal 2 é o que faz `atrasando` aparecer em **dia calmo**, e sem ele o eixo só acende quando o
dia inteiro aperta. A **faixa numérica** de cada corte segue em aberto (item 35 de
[`decisoes-pendentes.md`](../decisoes-pendentes.md)).

**D5 — A fila não é entidade.** É uma *view* ordenada sobre `pedidos`. Não existe tabela
`fila`, nem posição persistida. Posição persistida criaria dois lugares discordando sobre o
que vem primeiro, e o resto do projeto seria gasto sincronizando os dois.

**D6 — A tela do dia é segmentada hora a hora.** Cada hora exibe: os pedidos daquela janela,
o peso somado da hora, o limite da hora e a folga acumulada. Razão: um número agregado do dia
**não significa nada para uma pessoa** sem a fórmula na cabeça, enquanto a lista hora a hora é
legível direto — dá para ver o que sai às 10h e o que sai às 15h. A conta de D3 existe para
alimentar o aviso; a leitura do dia é a lista.

**D7 — O relógio e o fuso entram por parâmetro.** Fuso da loja: **`America/Sao_Paulo`**
(Alvorada/RS). "Hoje", "agora" e o recorte das horas são resolvidos na **borda** do sistema e
passados ao domínio ([ADR-0007](0007-dominio-puro-e-porta-de-ingestao.md)). O núcleo nunca
adivinha que horas são.

## Consequências

- Expandir o limite de uma hora **re-avalia o dia a partir dela**: a folga de todas as
  janelas seguintes muda, porque capacidade é acumulada (D2).
- A viabilidade é a única lógica do app em que um erro custa dinheiro físico (aceitar pedido
  que a loja não consegue montar). Por isso ela é **função pura e testada**
  ([ADR-0007](0007-dominio-puro-e-porta-de-ingestao.md)).
- Um pedido **sem janela definida** (cliente ainda não decidiu o horário) não tem prazo e
  portanto não entra na conta de D3. **Fechado pela Fase 1** (item 12): ele aparece numa
  **bandeja fixa no topo** da tela do dia, com o peso somado **à parte** e declarado fora da conta
  de viabilidade — e **sem** flag de atenção, porque pedido sem horário não é pedido com problema
  ([ADR-0003](0003-estados-do-pedido-em-eixos.md) D4).
- Pedidos de dias futuros consomem capacidade dos **seus** dias, não do dia corrente. A tela
  do dia é por data.
