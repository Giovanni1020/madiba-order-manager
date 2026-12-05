# ADR-0009 — Autorização em ponto único; matriz de permissões deferida

- **Status:** Aceito — 2026-11-22
- **Contexto do projeto:** poucas pessoas da empresa, contas **criadas manualmente**, sem
  opção de autocadastro. Provedor de autenticação **pendente** (vai com o ADR de stack).
- **Revisões:** 2026-12-05: **D2** ganha a nota de que `pode()` **não recebe tempo**; **D5** passa a
  nomear o predicado único `podeAlterar(pedido)` e a travar `cancelado` junto com `entregue` e
  `retirado`; **D3** registra que os papéis foram nomeados, sem deixar de deferir a tabela (itens
  18, 38 e 2-4 de [`decisoes-pendentes.md`](../decisoes-pendentes.md), PR #9).

## Contexto

O requisito é: login para poucas pessoas, adicionadas à mão, sem criar conta; papéis com
permissões diferentes (admin define limite de capacidade; funcionário cadastra e altera
pedidos).

Há uma restrição honesta de equipe: **não há ninguém de segurança por profissão**. Quem
implementar isso é quem está escrevendo o app, e segurança é o ponto declarado de menor
conhecimento. Isso **aumenta**, não diminui, o peso de não escrever primitivos próprios.

## Decisão

**D1 — Autenticação não é escrita à mão.** Nenhuma implementação própria de hash de senha,
sessão, token ou reset. Provedor/biblioteca estabelecida, com **autocadastro desabilitado** e
usuários criados por admin. "Poucas pessoas, adicionadas manualmente, sem criar conta" é
**configuração**, não feature.

**D2 — Ponto único de autorização: `pode(usuario, acao, recurso)`, no servidor.** Toda
verificação passa por aí. Esconder o botão **não é controle de acesso**: sem a checagem na
rota ou na mutation, qualquer pessoa autenticada com o devtools aberto é admin.

> **Nota (2026-12-05, item 38).** `pode()` recebe **usuário, ação e recurso** — **não recebe
> tempo**. A janela de rollback ([ADR-0003](0003-estados-do-pedido-em-eixos.md) D7) **não** entra
> aqui: se entrasse, autorização passaria a depender de relógio, e a matriz, que é **dado** (D3),
> viraria regra com estado. A divisão limpa: `pode()` responde *"este papel pode voltar estado?"* e
> o domínio responde `podeVoltar(pedido, agora, janela)`
> ([ADR-0007](0007-dominio-puro-e-porta-de-ingestao.md) D1/D2). Consequência: a matriz ganha **uma
> linha**, não um sistema de permissão com relógio.

**D3 — O conteúdo da matriz é deliberadamente deferido.** Quais papéis existem e o que cada um
pode é informação que muda em um dia depois do primeiro feedback de uso, e é **barata de
mudar**. O que **não** é deferido é o mecanismo de D2: com ele, mudar permissão é mudar dado;
sem ele, são dez `if (role === ...)` em dez arquivos e um deles vai ser esquecido. O que custa
caro não é escrever o `if` — é descobrir onde todos eles estão.

> **Nota (2026-12-05).** Os **papéis foram nomeados** na conversa de 20/11 — **Administrador**,
> **Produtor** e **Visualizador** — e isso está no
> [`escopo-v1.md`](../escopo-v1.md#dentro-do-v1). Isso **não contraria** este D3: o que ele defere é
> o **conteúdo da tabela** ação × papel, e o v1 embarca algum conteúdo de qualquer jeito, porque
> `pode()` precisa de dado. A tabela segue em aberto no item 14 de
> [`decisoes-pendentes.md`](../decisoes-pendentes.md), com duas linhas novas: **buscar pedido por
> nome e por final de telefone** (item 36) e **voltar estado dentro da janela** (item 38).

**D4 — Papel vive no banco**, não apenas no token. Token pode estar velho; a fonte de verdade
é consultada no servidor.

**D5 — Duas regras já valem, porque não são condicional de tela:**

- **capacidade da hora é entidade auditada com dono** — quem alterou, quando, de quanto
  ([ADR-0001](0001-peso-como-unidade-de-capacidade.md) D5,
  [ADR-0004](0004-registro-e-auditoria.md) D5);
- **imutabilidade após estado terminal** — regra de domínio, não permissão de tela. **Revisão de
  2026-12-05 (item 18):** é **um predicado só**, `podeAlterar(pedido)`, usado **tanto** pela
  transição (`proximoEstado`, [ADR-0003](0003-estados-do-pedido-em-eixos.md) D6) **quanto** pela
  edição de campos — dois predicados separados divergiriam, e a edição é justamente o caminho que
  esqueceriam. Os estados que travam são **`entregue`, `retirado` e `cancelado`**: `cancelado`
  trava junto, porque editar pedido cancelado não tem sentido operacional. O pedido **pode** ser
  editado antes disso (cartão, bombons pedidos depois), e item acrescentado congela ao entrar
  ([ADR-0006](0006-congelamento-de-preco-e-peso.md) D1). *Quais campos* travam em cada caso segue
  em aberto. Isso é independente da **janela de rollback** de estado
  ([ADR-0003](0003-estados-do-pedido-em-eixos.md) D7), que é sobre voltar estado, não sobre editar
  campo e passa por `podeVoltar`, não por este predicado.

**D6 — Toda escrita carrega ator identificado**, requisito da auditoria
([ADR-0004](0004-registro-e-auditoria.md)).

## Consequências

- O v1 precisa de pelo menos dois papéis para que `pode()` seja exercitado de verdade — um
  papel só esconde o erro de desenho até a hora errada. **São três** (D3, nota de 2026-12-05).
- Visibilidade de dados de cliente é decisão de permissão, não de tela: funcionário vendo
  endereço de toda cliente do histórico é escolha a ser feita de propósito
  ([`escopo-v1.md`](../escopo-v1.md#nota-sobre-lgpd), item jurídico em aberto). E ela está
  **amarrada à busca**: se a loja acha um pedido pelo final do telefone (item 36), quem procura
  precisa de pelo menos esse final.
- A escolha do provedor de autenticação entra no ADR de stack e **não** altera D2–D6.
