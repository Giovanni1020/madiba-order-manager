# ADR-0003 — Estados do pedido em eixos ortogonais

- **Status:** Aceito — 2026-11-22
- **Contexto do projeto:** o modelo de pedido herdado
  ([`modelo-de-pedido.md`](../modelo-de-pedido.md)) tem `Entrega` como **união discriminada**
  em `tipo` (`retirada` | `entrega`). Independente de stack.
- **Revisões:** 2026-12-05: **D1** passa a chamar o valor do eixo Atenção de `precisa de atenção`,
  um nome só (item 23), e fixa que o eixo Tempo tem 4 valores, sem o quinto balde do mockup
  (item 2); **D7 é novo** — a janela de rollback, o `estadoDesde` e o carve-out de `cancelado`
  (itens 18 e 38), que sai de dentro do D2; **D4** fecha o motivo da flag em lista curta + "outro"
  (item 23), registra que pedido sem horário **não** recebe a flag (item 12) e que a atenção
  automática está em decisão (item 39); **D5** alinha com o
  [ADR-0002](0002-fila-por-prazo-e-orcamento.md) D4 (item 2); as Consequências registram o evento
  de reabertura nos dois pedidos (item 21), o predicado único (item 18) e a tela do item 40.
  O `estadoDesde` grava na mesma transação do evento (item 24). Itens em
  [`decisoes-pendentes.md`](../decisoes-pendentes.md), PR #9.

## Contexto

A lista levantada na primeira passagem tinha oito valores num enum só: *pedido feito (sinal)*,
*pedido feito (pago)*, *em produção*, *pronto para entrega/retirada*, *em entrega*,
*entregue/retirado*, *cancelado*, *erro com o pedido*.

Três problemas aparecem quando isso é um enum único:

- **Pagamento não é fase do pedido.** Estar *em produção com apenas o sinal* é caso normal da
  loja. Com um enum só, esse pedido não é representável: ou se perde a informação de
  pagamento, ou a de produção.
- **Erro não é fase.** Um pedido com problema de comunicação **continua** em produção ou
  pronto. Se "erro" ocupa o estado, perde-se onde o pedido estava — e quando o problema se
  resolve, ninguém sabe para onde voltar.
- **O fluxo bifurca.** Retirada nunca passa por "em rota de entrega".

## Decisão

**D1 — Quatro eixos independentes**, não um enum:

| Eixo | Natureza | Valores |
|---|---|---|
| **Estado** | um por vez, transições controladas | ver D2 |
| **Pagamento** | ortogonal, manual | `sem sinal` · `sinal` · `pago` |
| **Atenção** | ortogonal, flag + motivo | `ok` · `precisa de atenção` |
| **Tempo** | **derivado**, nunca gravado | `adiantado` · `no tempo` · `atrasando` · `atrasado` |

> **Nota sobre o eixo Tempo (2026-12-05, item 2).** São **quatro** valores, e só esses quatro. O
> mockup da Fase 1 mostra um quinto balde ("não produz mais") no agrupamento da tela: ele é
> **recorte de tela**, **não** valor do eixo. Confundir os dois faria o domínio ganhar um estado
> que a tela inventou.

**D2 — A máquina de estados bifurca depois de "pronto"**, conforme `entrega.tipo`:

```
recebido ──▶ em produção ──▶ pronto ──┬─[retirada]─▶ retirado
                                      └─[entrega]──▶ em rota ──▶ entregue

cancelado: alcançável de qualquer estado anterior a entregue/retirado
```

"Em rota" significa **em rota de entrega** — o pedido saiu da loja.

**A janela de rollback é o D7**, abaixo: voltar estado é transição nova, não desfazer, e por
isso a máquina acima não ganha setas de volta.

**D3 — Pagamento é manual e arbitrário.** Não há integração com provedor nem recebimento
automático de dados de pagamento. É um campo de três valores que alguém marca. Barato de
implementar, por isso entra no v1. **É exibido na lista**: quem abre o app para ver a situação
do pedido precisa saber se está só com sinal.

**D4 — Atenção é flag com motivo, e é visualmente distinta na lista.** Preserva o estado real
por baixo, e a marcação precisa **destacar o pedido** entre os outros — é o que faz o caso de
intervenção humana ser notado (erro de comunicação com cliente, pedido duplicado). Resolver o
problema limpa a flag; o estado nunca foi perdido.

> **Nota (2026-12-05).** Esta flag é **manual**: alguém marca. Duas coisas que a rodada de
> 2026-11-30 encostou nela, e que **não** estão decididas aqui:
>
> - **atenção automática por regra**, para pedido parado em `recebido` ao fim do dia — muda a
>   natureza deste D4, e está **em decisão** no item 39 de
>   [`decisoes-pendentes.md`](../decisoes-pendentes.md);
> - o motivo vem de **lista curta fechada + "outro"**, e o conceito tem **um nome só**,
>   "precisa de atenção" (item 23, decidido por aceite).
>
> E **pedido sem horário não recebe esta flag** (item 12): ele vai para a bandeja do topo
> ([ADR-0002](0002-fila-por-prazo-e-orcamento.md), Consequências). Falta de horário não é
> problema no pedido.

**D5 — Tempo é derivado, e não é coluna.** A regra completa — os quatro valores e o disparo de
`atrasando` pelo **pior de dois sinais** (folga da janela, e tempo absoluto restante contra o que
falta montar) — mora no [ADR-0002](0002-fila-por-prazo-e-orcamento.md) D4, para não haver duas
definições do mesmo eixo em dois ADRs.

**D6 — Transição é função pura.** `proximoEstado(pedido, evento)` devolve o pedido novo ou um
erro de domínio. Transição inválida falha **no domínio**, não por botão escondido na tela.

**D7 — Voltar estado dentro de uma janela de tempo (rollback).** Misclick ao avançar estado é
fácil com qualquer UI — no botão, ou clicando no pedido errado e dando "próximo" sem conferir. Sem
rollback, todo erro desses chama um admin.

1. **Voltar estado é transição nova, não desfazer.** O log mostra os dois eventos — "avançou para
   pronto" e "voltou de pronto para em produção" — porque o
   [ADR-0004](0004-registro-e-auditoria.md) D1 é append-only e corrigir é **gravar evento novo**. O
   misclick não é apagado, e isso é correto.
2. **A janela conta do instante da última transição**, o que exige **`estadoDesde` no pedido**,
   gravado **na mesma transação** do evento (item 24). O log continua sendo a fonte de verdade; o
   campo é denormalização de leitura, porque a tela do dia precisa disso **por cartão** e derivar do
   log custaria uma consulta por linha.
3. **A janela é por transição, não por pedido.** Cada rollback consome a janela da transição que ele
   desfaz; cascata de misclick acontece em segundos, então voltar dois passos funciona
   naturalmente, e transição antiga não volta. Nenhum estado extra para controlar isso.
4. **A janela é de 15 minutos, em configuração**, não constante. O que ancora o número não é o
   relógio e sim "quanto tempo até outra pessoa poder ter agido sobre o estado errado": numa loja de
   três pessoas, minutos.
5. **Vale saindo de estado terminal** — `entregue`, `retirado` e `cancelado` — com a tela de
   confirmação do [ADR-0008](0008-pwa-online-only.md) (item 40). É o caso **mais** importante, não o
   menos: marcar `entregue` no pedido errado é o misclick mais caro.
6. **Para qual estado o pedido volta.** Nas transições lineares, para o anterior. Saindo de
   `cancelado` **não há anterior único**, porque `cancelado` é alcançável de qualquer estado antes
   de `entregue`/`retirado` (D2). Então: **o evento de cancelamento grava o estado de origem**, e ao
   voltar um cancelamento a tela **pede a confirmação do estado de destino**, já **pré-selecionado
   com a origem gravada** (Giovanni, 2026-12-05). As duas metades existem por razões diferentes e
   nenhuma substitui a outra: a origem gravada evita reconstruir estado lendo o log — a consulta
   por linha que o ponto 2 existe para não pagar — e a seleção manual existe porque quem cancelou
   por engano pode querer o pedido de volta em **outro** ponto do fluxo, e porque o rollback de um
   terminal já passa por uma tela de confirmação de todo jeito (ponto 5). A seleção obedece D2 e D6:
   só estados válidos são escolhíveis, e transição inválida falha no domínio.
7. **A porta do rollback é `podeVoltar`, não `podeAlterar`.** O
   [ADR-0009](0009-autorizacao-em-ponto-unico.md) D5 trava `entregue`, `retirado` e `cancelado` com
   `podeAlterar(pedido)`, e isso vale para **editar campo** e para **avançar** estado. **Voltar**
   estado não passa por `podeAlterar`: passa por `podeVoltar(pedido, agora, janela)`
   ([ADR-0007](0007-dominio-puro-e-porta-de-ingestao.md) D2). São predicados com perguntas
   diferentes — *"este pedido ainda aceita mudança?"* e *"esta transição ainda pode ser desfeita?"*
   — e o item 18 ("um predicado só") vale dentro da primeira pergunta, não entre as duas. Sem esta
   linha, o ponto 5 e o D5 do ADR-0009 pareceriam se contradizer.
8. **A autorização não ganha relógio.** `pode()` responde apenas *"este papel pode voltar
   estado?"*; a janela de tempo vive no domínio, em `podeVoltar`
   ([ADR-0009](0009-autorizacao-em-ponto-unico.md) D2).
9. **A frase "cancelado não volta", nas Consequências, é contradita por este D7** e ganha lá o
   carve-out correspondente. Isto não é regra nova sobre `cancelado` — o ponto 5 já o cobre, porque
   `cancelado` é terminal — é o reparo da contradição que o ponto 5 criou com texto antigo.

## Consequências

- `em produção` + `sinal` + `precisa de atenção` é um estado representável. Na lista original
  de oito valores, era impossível — e é caso real.
- Consultas de operação passam a cruzar eixos ("pronto e não pago", "atrasando e com
  atenção"). Isso é recurso, não custo.
- **`em rota` existe e é operado no v1**, marcado manualmente por quem atende. O que fica
  para a v1.1 é a **tela do entregador** (role própria, atualização pelo celular dele). O
  modelo de capacidade de entrega é **objetivo distante**, fora do v1 e da v1.1
  ([ADR-0001](0001-peso-como-unidade-de-capacidade.md), Consequências;
  [`escopo-v1.md`](../escopo-v1.md), Fora de escopo).
- Cancelado é terminal e não volta. Reabrir é pedido novo — e o log liga os dois, com evento
  gravado **nos dois pedidos** ([ADR-0004](0004-registro-e-auditoria.md); item 21).
  **Carve-out de 2026-12-05 (item 38):** *dentro da janela de rollback* de **D7**, `cancelado`
  **volta** — para o estado gravado como origem do cancelamento, confirmado na tela (D7,
  ponto 6). Sem o carve-out, um cancelamento por engano viraria pedido novo, com `DDMM-NN` novo
  quando o antigo já circulou no WhatsApp e na comanda — pior que uma janela de minutos. Passada a
  janela, a regra acima vale como escrita.
- **Alterar e avançar estado usam o mesmo predicado**, `podeAlterar(pedido)`, e os estados que
  travam são `entregue`, `retirado` e `cancelado`
  ([ADR-0009](0009-autorizacao-em-ponto-unico.md) D5; item 18). **Voltar** estado é outra
  pergunta e outro predicado, `podeVoltar` — ver **D7**, ponto 7.
- Toda transição gera evento de auditoria ([ADR-0004](0004-registro-e-auditoria.md)).
