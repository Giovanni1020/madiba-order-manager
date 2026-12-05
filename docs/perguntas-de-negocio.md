# Perguntas de negócio — Bruna e Edson

> **Doc vivo.** Perguntas para quem toca a loja, cuja resposta muda o app. Só perguntas de
> **negócio**: nenhuma pede opinião técnica. Cada resposta entra aqui com a data, e o status muda
> de ⏳ para ✅. Quando uma resposta mudar um ADR ou o escopo, o PR que aplica a mudança cita o
> número da pergunta.
>
> Status: ⏳ aguardando resposta · ✅ respondida · ⭐ das que mais travam o desenho
>
> **Marca de prioridade**, ao fim de cada pergunta: diz **qual fase ela trava**, para a loja poder
> responder aos poucos sem travar nada. Nenhuma trava a **Fase 2 (acesso)**, a próxima — essa
> depende só da stack e da matriz de permissões, que não são perguntas de negócio.

## Tempo de preparo (Bruna)

A tabela recebida em 25/11 está em
[`discussoes/2026-11-20-conversa-sobre-o-app.md`](discussoes/2026-11-20-conversa-sobre-o-app.md#insumo-recebido-tempo-de-preparo-2511).
Ela cobre parte dos produtos do site.

**1. ⏳ Buquê de exatamente 6 rosas: 25 ou 35 minutos?** · `Fase 4 (capacidade) · completa a tabela`

A tabela tem "até 5" e "acima de 6".

_Resposta:_

**2. ⏳ Quanto tempo leva cada um destes?** · `Fase 4 (capacidade) · trava os números`

Girassol (com 1, 2, 3 e 4 girassóis), alstroeméria, flores do campo, Van Gogh, Medelin, Amor
Eterno, Angel, Stitch, Cartão Buquê, buquê de rosa de cetim com chocolate, os temáticos (princesas,
letras, debutante) e os combos de pelúcia com buquê. E os que não têm montagem (pelúcia sozinha,
Ferrero em caixa, Caixa Coração MDF): contam zero?

_Resposta:_

**3. ⏳ Existe um "buquê grande" que leva perto de 1 hora? A partir de quantas flores?** · `Fase 4 (capacidade) · completa a tabela`

A tabela termina em 35 minutos.

_Resposta:_

**4. ⏳ O buquê de 1 rosa (que não é o solitário) leva quanto tempo?** · `Fase 4 (capacidade) · completa a tabela`

_Resposta:_

**5. ⏳ Quanto tempo a mais leva cada adicional?** · `Fase 4 (capacidade) · trava os números`

Balão, plaquinha, cartão, chocolates e polaroides. Pode ser zero.

_Resposta:_

**6. ⏳ Quais boxes e cestas levam flor?** · `Fase 4 (capacidade) · completa a tabela`

A tabela separa "box com flor" (20 min) e "sem flor" (15 min).

_Resposta:_

**7. ⭐ ⏳ Os tempos são de uma pessoa sozinha montando?** · `Fase 4 (capacidade) · trava os números`

Ou seja: o buquê de lírios leva 35 min para **uma** pessoa, e duas pessoas fariam em uns 18?

> **A mais importante das perguntas de tempo.** Ela decide o que a tabela inteira significa: se os
> tempos são de **uma pessoa**, o peso é minuto de pessoa e a capacidade da hora depende de quantas
> estão montando; se são da **loja montando como monta**, o peso é minuto de parede e o número da
> hora já vem pronto. Toda a tabela de pesos (etapa 7) se lê de um jeito ou de outro conforme esta
> resposta.

_Resposta:_

**8. ⏳ Quando vocês falam da capacidade de um dia em "100", o que é esse 100?** · `Fase 4 (capacidade) · completa a tabela`

Apareceu na conversa de 20/11 que "a capacidade cai de 100 para 80" quando falta alguém. São
minutos, pontos, número de buquês, porcentagem? E o solitário: leva 5 minutos mesmo, ou uns 2?

> Reescrita em 2026-11-30. A pergunta original — *em que unidade o tempo de montagem é medido* —
> **já foi respondida** pelo Giovanni: a unidade é o **peso**, a contagem de trabalho que a loja já
> pratica, e o app se adapta a ela ([ADR-0001](adr/0001-peso-como-unidade-de-capacidade.md) D1).
> O que sobra em aberto é só a **escala**: a que esse "100" corresponde.

_Resposta:_

## Demanda e horário (Edson)

**9. ⭐ ⏳ Quantos buquês a loja faz, em média, em cada dia da semana?** · `Fase 4 (capacidade) · trava os números`

Por exemplo, a média dos sábados dos últimos 6 meses. É o ponto de partida da capacidade do app.

_Resposta:_

**10. ⏳ Num dia de pico, quantos pedidos chegam no máximo? E quem anota os pedidos nesse dia?** · `Fase 4 (capacidade) · completa a tabela`

_Resposta:_

**11. ⏳ Em que dias a produção começa antes das 9h, e a que hora?** · `Fase 4 (capacidade) · completa a tabela`

O atendimento é seg. a sex. das 9h às 12h e das 13h30 às 18h, e sábado das 9h às 17h30.

> Reescrita em 2026-11-30. A pergunta original — *a produção trabalha no mesmo horário do
> atendimento?* — **já foi respondida**: sim, começa junto, e em alguns dias às 8h. O que sobra é
> **quais dias e a que hora**, porque as horas de produção são configuráveis por dia e podem
> começar antes da abertura.

_Resposta:_

**12. ⭐ ⏳ Quantas pessoas montam buquê ao mesmo tempo, num dia normal e num dia de pico?** · `Fase 4 (capacidade) · trava os números`

_Resposta:_

## Comanda e papel (Bruna e Edson)

**13. ⏳ Enquanto a comanda atual não muda, dá para combinar um lugar fixo para escrever o que
não tem campo?** · `Fase 3 (pedido) · trava campos e regras`

Entrega ou retirada, dia da entrega, horário, pagamento e taxa. Por exemplo, sempre na primeira
linha abaixo dos itens: `Entrega · 27/11 · 10-11h · Pago · Tele 15,00`.

_Resposta:_

**14. ⭐ ⏳ "Pg." na comanda quer dizer pago tudo ou só o sinal? Como vocês marcam o sinal hoje?** · `Fase 3 (pedido) · trava campos e regras`

_Resposta:_

**15. ⭐ ⏳ Enquanto papel e app andarem juntos, quando os dois disserem coisas diferentes, qual
vale?** · `Fase 5 (uso na loja)`

_Resposta:_

## Como a loja trabalha (Bruna e Edson)

**16. ⏳ Quando uma entrega dá errado (ninguém recebe, endereço errado), o que vocês fazem?** · `Fase 3 (pedido) · trava campos e regras`

Tentam de novo no mesmo dia, reagendam ou cancelam?

_Resposta:_

**17. ⏳ Quando a loja dá desconto, como é?** · `Fase 3 (pedido) · trava campos e regras`

Valor tirado do total, desconto em um item, ou brinde?

_Resposta:_

**18. ⏳ Se o cliente fechou na promoção e o pedido só é anotado no dia seguinte, vale o preço
combinado com o cliente?** · `Fase 3 (pedido) · trava campos e regras`

_Resposta:_

**19. ✅ Quando vocês falam de um pedido em voz alta, se guiam pelo dia em que ele foi feito ou
pelo dia da entrega?**

_Resposta (Giovanni, 2026-11-30):_ pelo dia em que o pedido **foi feito** — o `DDMM` do código é a
data do **cadastro** ([ADR-0005](adr/0005-identidade-do-pedido.md) D2). Mas o código **não é o jeito
normal de falar de um pedido**: na conversa a loja usa o **nome da cliente** e o **final do
telefone** ("o pedido do final 5544"). O código serve para o caso extremo ("houve problema no pedido
XXXX-XX"). Consequência que esta resposta abriu: **busca por nome e por final de telefone** é
requisito do v1 e não está em nenhum ADR nem no escopo.

**20. ⏳ A taxa de entrega é um valor fixo ou muda por bairro ou distância?** · `Fase 3 (pedido) · trava campos e regras`

_Resposta:_

**21. ⏳ Acontece de o cliente fechar o pedido sem saber ainda o horário? Com que frequência?** · `pode esperar`

> Reduzida em 2026-11-30. A segunda metade — *onde esse pedido fica hoje até ter horário* — **não
> é mais pergunta**: a Fase 1 fechou que ele vai numa bandeja fixa no topo da tela do dia, com o
> peso somado à parte e fora da conta de viabilidade
> ([feedback-mockup-fase1.md](feedback-mockup-fase1.md)).

_Resposta:_
