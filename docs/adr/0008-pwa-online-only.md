# ADR-0008 — PWA mobile-first, online-only

- **Status:** Aceito — 2026-11-22
- **Contexto do projeto:** app interno, menos de 10 pessoas, uso praticamente só em celular.
- **Revisões:** 2026-12-05: as Consequências ganham o **layout de computador** para cadastro,
  edição e tela do dia, e a **forma concreta** da "confirmação em ação destrutiva" de D5 (itens 8
  e 40 de [`decisoes-pendentes.md`](../decisoes-pendentes.md), PR #9).

## Contexto

O foco é mobile (declarado como "99.9%"), e app nativo foi descartado desde o início como
complicação sem retorno. A pergunta real era outra: **o app precisa funcionar sem rede?**

## Decisão

**D1 — PWA instalável na tela inicial.** Sem loja de aplicativos. Reaproveita integralmente o
conhecimento de web do catálogo.

**D2 — Online-only.** Offline-first foi **rejeitado** com argumento operacional: nem pagamento
nem comunicação com a cliente funcionam sem conexão. Um app de fila que insiste em funcionar
offline, quando a parte essencial da venda não funciona, é trabalho jogado fora — e custa de 3
a 5 vezes mais (fila local, sincronização, resolução de conflito).

**D3 — O que fica, e não é offline-first: não perder o que já foi digitado.** Formulário que
sobrevive a alguns segundos de queda, com retry. Isso é não maltratar quem usa, não
sincronização.

**D4 — WebView wrapper (Capacitor e similares) rejeitado por ora.** Só se passar a ser
necessária presença em loja de apps ou API nativa que o PWA não alcance. Para app interno de
menos de 10 pessoas, não se paga.

**D5 — Mobile de verdade.** Usado de pé, uma mão, segurando flores: alvos de toque grandes,
zero dependência de `hover`, confirmação em ação destrutiva. A lista de viewports é a do
catálogo — `docs/aparelhos-suportados.md` lá — reaproveitada, não reescrita.

## Consequências

- Sem rede o app não serve. **Aceito**, por D2.
- Instalação é por navegador, e cada pessoa precisa fazer uma vez. Vira item de implantação,
  não de código.
- Desktop não é proibido, e deixou de ser só "não prioridade". **Revisão de 2026-12-05 (item 8 e
  conversa de 20/11):** **cadastro, edição e tela do dia têm de funcionar no computador da loja**,
  com layout próprio — é nele que o pedido é digitado. Mobile-first continua valendo para quem
  **produz e consulta**; o que mudou é que o cadastro não é um caso mobile. A tela do dia
  ([ADR-0002](0002-fila-por-prazo-e-orcamento.md) D6) ganha as duas versões.
- A **"confirmação em ação destrutiva" de D5 ganhou forma concreta** (revisão de 2026-12-05,
  item 40): antes de `entregue`, `retirado` ou `cancelado`, uma tela no formato do fecho de compra
  do iFood — **detalhes do pedido** e, abaixo, **confirmar / cancelar**, num layout em que é
  **preciso rolar** para alcançar o botão. **Não é política nova**, é a forma do D5, e por isso
  entra como **spec de tela**, não como ADR. Cinco coisas que o desenho respeita:
    1. **Só nas transições caras.** As baratas (`cadastrado → em fila → em produção → pronto`)
       continuam com **um toque**, porque a janela de rollback
       ([ADR-0003](0003-estados-do-pedido-em-eixos.md) D7) já as cobre. Gate em toda transição
       deixaria o app mais lento que a parede de papel que ele substitui — e D5 descreve o uso
       real: de pé, uma mão, segurando flores. **Gate e janela são o mesmo mecanismo por dois
       lados.**
    2. **O botão fica abaixo da dobra por construção**, com espaçamento mínimo fixo — não "a
       altura que o conteúdo tiver". Num pedido curto não haveria o que rolar, e o gate degradaria
       para um botão comum exatamente onde o dedo já está.
    3. **O que está na tela importa mais que o rolar.** O misclick é *pedido errado*, então a tela
       abre pelo que identifica o pedido **para uma pessoa**: nome da cliente, final do telefone,
       janela e itens — não o UUID, e não o `DDMM-NN` em primeiro lugar
       ([ADR-0005](0005-identidade-do-pedido.md) D2).
    4. **O gate não substitui o rollback.** Em uma semana vira memória muscular. São três camadas
       somadas: gate, janela e evento no log.
    5. **Nota de LGPD:** um painel em tela cheia põe nome, telefone e endereço na tela a cada
       confirmação de entrega. Não bloqueia; entra na mesma conversa jurídica
       ([ADR-0004](0004-registro-e-auditoria.md) D6).
