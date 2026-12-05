# ADR-0001 — Peso como unidade de capacidade de produção

- **Status:** Aceito — 2026-11-22
- **Contexto do projeto:** app interno de acompanhamento de pedidos de buquê, **sem código
  ainda**. Stack e persistência pendentes — **nada neste ADR depende delas.**
- **Revisões:** 2026-12-05: **D5** ganha a forma concreta da capacidade da hora — preset de um
  número por hora, ajuste nos dois sentidos e horas de produção configuráveis por dia (itens 5 e 11
  de [`decisoes-pendentes.md`](../decisoes-pendentes.md), PR #9). **D1 não muda:** a unidade
  continua sendo a que a loja pratica (item 1).

## Contexto

A loja **já mede** o "peso" de um buquê: uma grandeza que representa **tempo e esforço de
montagem**. Um solitário de rosa é uma pessoa por ~2 minutos; um buquê de 10 rosas precisa de
mais de uma pessoa e leva bem mais tempo. A medida existe para a maioria dos buquês e é usada
hoje no **cálculo de preço**, como componente de mão de obra — um buquê vendido só com lucro
sobre a flor dá prejuízo quando se contam armazenagem e funcionários.

Duas necessidades operacionais dependem dessa grandeza:

- o **atendente** precisa saber se ainda dá para encaixar mais um pedido;
- **quem produz** precisa saber o que fazer e em que ordem.

O risco a evitar é pegar pedido demais.

## Decisão

**D1 — Peso mede exclusivamente tempo e esforço de produção.** Ele **não define preço**: é
*insumo* do preço, representando mão de obra, ao lado dos outros componentes. A unidade é a
que a loja já pratica — o app **não a redefine** — e é armazenada como **inteiro** (nunca
ponto flutuante, pela mesma razão que dinheiro vive em centavos).

**D2 — Peso nunca é alavanca comercial.** Desconto é **campo próprio no preço final**.
Abaixar peso para fechar venda é proibido por construção: se peso pudesse ser negociado, o
planejamento de produção passaria a mentir — o sistema acharia que o buquê leva menos tempo
porque alguém quis cobrar menos.

**D3 — Peso é atributo da montagem, não do produto nem da variante.** Produtos diferentes
podem levar a mesma montagem: no catálogo, "Buquê 5 Rosas Importadas" e "Buquê 5 Rosas
Nacionais" são **produtos separados**, e quando o trabalho de montar é o mesmo eles
**compartilham o mesmo peso**. A tabela de pesos é indexada pela **forma da montagem**, não pelo
produto. Indexar por produto (ou por variante) duplicaria o mesmo peso em N cadastros, e eles
divergiriam sozinhos na primeira revisão.

**D4 — Exceções entram por override manual no pedido.** Casos atípicos que a tabela não
cobre são ajustados no pedido, não na tabela. O override é auditado
([ADR-0004](0004-registro-e-auditoria.md)).

**D5 — O que a gestão ajusta é a capacidade da hora, não o peso.** São coisas de naturezas
diferentes: **peso é medida da realidade** (quanto custa montar aquilo) e **capacidade é
decisão de gestão** (quanto a equipe se compromete a produzir naquela hora). Quando a equipe
adianta o serviço e sobra tempo, o gerente **expande a capacidade** daquela hora para caber
mais alguns buquês. A tabela de pesos não é tocada nessa operação.

A forma concreta dessa capacidade (revisão de 2026-12-05):

- **É um preset: um número por hora, decidido pela gestão.** Nunca derivado de folha de ponto nem
  de produtividade por pessoa. O **nome** do preset pode citar gente ("Bruna + Edson", "só a
  Bruna", "pico"); o app grava **só o número**, e diferença de experiência entra **no número**.
  Derivar capacidade de pessoas transformaria uma decisão de gestão em cálculo sobre gente, que é
  exatamente o que este D5 separa.
- **É uma operação só, "ajustar a capacidade da hora", e vale nos dois sentidos.** Reduzir não é
  operação diferente de expandir. Quando o novo valor fica **abaixo do que já está comprometido**,
  a tela mostra **quais pedidos deixaram de caber** e **o admin move** — o app não move sozinho
  (mover muda o prazo, e isso conversa com o [ADR-0002](0002-fila-por-prazo-e-orcamento.md) D1).
- **Aplicar um preset no meio do dia só altera horas que ainda não passaram.** Hora vencida não se
  reescreve, pelo mesmo motivo do [ADR-0002](0002-fila-por-prazo-e-orcamento.md) D3.
- **As horas de produção são configuráveis por dia** e podem começar **antes** da abertura da loja
  (8h em alguns dias). Isso é o mesmo preset, não uma exceção.

**D6 — O limite é "soft": avisa, nunca bloqueia.** Aproximando do limite, aviso; passando do
limite, **aviso forte** — e o pedido entra. Razão: a loja legitimamente aceita pedido acima do
limite quando decide aceitar. Ferramenta que bloqueia é ferramenta que as pessoas contornam
por fora, e aí o sistema perde justamente o dado que existia para capturar.

## Consequências

- A **capacidade da hora é entidade de primeira classe**, com histórico: quem expandiu,
  quando, de quanto e para qual hora ([ADR-0004](0004-registro-e-auditoria.md),
  [ADR-0009](0009-autorizacao-em-ponto-unico.md)).
- O peso praticado é **congelado no pedido** ([ADR-0006](0006-congelamento-de-preco-e-peso.md)):
  revisar a tabela de pesos não pode reescrever o histórico de produção.
- A aritmética de fila e orçamento sai daqui para o
  [ADR-0002](0002-fila-por-prazo-e-orcamento.md).
- **Capacidade de entrega não usa peso.** Peso mede montagem, não rota: dois buquês de peso
  igual podem ser uma entrega de 10 e outra de 50 minutos, porque o que limita entrega é
  distância, trânsito e número de paradas. Medir isso exige dados que a loja não tem hoje —
  nem com entrada manual, já que duas entregas próximas custam menos que duas em sentidos
  opostos. Fica como **objetivo futuro**, com unidade própria, fora do v1 e da v1.1.
- Buquês sem peso medido precisam de um caminho: por ora, override manual (D4). Se virarem
  rotina, revisar.
