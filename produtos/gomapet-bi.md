# BI GomaPet

## Propósito

Gestão de vendas, mídia, financeiro e desempenho da GomaPet.

## Escopo

Vendas e pedidos; atribuição de origem; tráfego e criativos; financeiro e viabilidade; painéis e métricas.

## Limites

Os números devem usar os contratos e o motor de cálculo do próprio BI. O painel da X1 é outro produto. Integrações dependem de dados e acessos adequados.

## Estado resumido em 2026-11-05

Produto publicado. O contexto de 2026-11-05 registra uma nova bancada de criativos publicada; aceite e conciliação externa continuam etapas próprias.

## Código e projetos

[Repositório do produto](https://github.com/avant-grupo/avant-bi), em `apps/gomapet`. Até 11/11/2026 o repositório se chamava `gomapet-frontend`; os links antigos redirecionam.

- [dashboard bi](../projetos/dashboard-bi.md)
- [dashboard modular](../projetos/dashboard-modular.md)
- [checkout proprio](../projetos/checkout-proprio.md)

## Atualização de 06/11/2026

Publicada a correção de atribuição dos links por kit com nome do atendente em campo separado. Lojas Yampi, Minhas Vendas e comissões preservam a prioridade dos vínculos existentes; os pedidos anteriores passam a ser reconhecidos sem reescrita dos valores. [PR e código publicado](https://github.com/avant-grupo/gomapet-frontend/pull/7).


## Conversão monetária, implementação local em 08/11/2026

Tráfego, campanhas e criativos passaram a usar as cotações históricas de cada dia, seguindo o critério do financeiro. Receitas de pedidos em reais permanecem sem reconversão; falta de histórico deixa a conversão indisponível. Testes automatizados, build e fluxo local no navegador foram conferidos, incluindo comparação com dados reais em somente leitura. A alteração ainda não foi publicada no produto; próxima etapa é autorizar a publicação e conferir a versão online.


## Extrato diário de anúncios, implementação local em 08/11/2026

Preparado o extrato por conta, acessível na Tráfego e na Viabilidade, com gasto diário, cotação aplicada, origem, encargos e histórico. Dias encerrados preservam a cotação; fechamento e reabertura da conferência são restritos a administradores e exigem motivo. Revisões recebidas após fechamento ficam pendentes e preservam o custo aprovado. Testes automatizados, build e fluxo no navegador com banco descartável foram verificados. A alteração permanece local e ainda depende de publicação e conferência online. A conciliação de faturas não faz parte desta entrega.

## Cotação e extrato diário publicados em 08/11/2026

A conversão diária e o extrato por conta foram publicados na GomaPet, com origem da cotação, encargos, histórico e conferência mensal. Tráfego/Criativos, Vendas, DRE, Viabilidade e o painel do extrato foram conferidos online, incluindo uso no celular e comparação dos valores no mesmo período. Dias anteriores preservam a cotação aplicada; correções e fechamento exigem perfil administrativo e motivo. Histórico antigo recuperado agora fica identificado. A conciliação de faturas permanece como etapa separada. [Publicação no produto](https://github.com/avant-grupo/gomapet-frontend/pull/13).

Conferência complementar concluída na mesma data: ajuste de arredondamento decimal publicado e validado na API, no banco e na tela, com trilha de revisão preservada. [Complemento publicado](https://github.com/avant-grupo/gomapet-frontend/pull/14). O aceite operacional do Igor ainda não foi registrado.

## Atualização de 09/11/2026

Publicada a ação de perfil "Configurar os blocos do Retorno por campanha", que permite à gestão de tráfego criar e mudar os blocos da tela Tráfego sem ser administradora. O bloco novo passa a entrar no topo da lista, e a Judite pode explicar o que cada bloco soma (gasto por campanha e vendas por campanha e UTM) e alterar os blocos com a permissão da própria pessoa. Liberação para o perfil e aceite ainda pendentes. [PR e código publicado](https://github.com/avant-grupo/gomapet-frontend/pull/15).

## Resumo comercial com todas as lojas, publicado em 10/11/2026

O resumo comercial que a Judite consulta somava só Yampi e Payt, enquanto a tela Vendas soma também Mercado Livre, Shopee, Pagah e Vendas Extras. Por isso a resposta dela ficava abaixo do total da tela. O resumo passou a ler os mesmos pedidos da tela, com a divisão por loja, e o total foi conferido online contra a DRE e o banco no mesmo dia. A API externa do resumo também passou ao total de todas as lojas. [PR e código publicado](https://github.com/avant-grupo/gomapet-frontend/pull/20).

## Venda influenciada pelo disparo, publicado em 10/11/2026

A tela WhatsApp, na seção Disparos, passou a mostrar a venda de quem recebeu um disparo de WhatsApp e comprou por outro link, separada da venda pela UTM do disparo. O administrador cadastra a etiqueta que o disparo aplicou e o dia do envio; o BI conta os pedidos pagos do mesmo telefone até 7 dias depois e mostra por onde cada pedido entrou. Cadastro, tabela e painel foram conferidos online, inclusive no celular, contra uma conferência independente no banco. O número indica influência, não causa: o pedido continua contando no canal de origem. [PR e código publicado](https://github.com/avant-grupo/gomapet-frontend/pull/22).

## Tráfego: totais por campanha e troca de período, publicado em 10/11/2026

A tabela de criativos passou a trazer todos os anúncios e campanhas com entrega, e o gasto de cada campanha agora bate com o Gerenciador da Meta (antes ela somava só os 60 anúncios que mais venderam por conta). Ao trocar o período, a tela mantém os números anteriores esmaecidos até os novos chegarem, sem voltar ao topo. Em "Dados dos pedidos", a venda pela UTM passou a casar com campanhas que ganharam emoji no nome. Publicado em três PRs do [repositório do produto](https://github.com/avant-grupo/gomapet-frontend) e conferido em produção.

## Atualização de 11/11/2026

O BI e o painel da X1 passaram a viver no mesmo repositório, o [avant-bi](https://github.com/avant-grupo/avant-bi), cada um com o próprio servidor, regras e publicação. A base visual do BI virou um pacote compartilhado, para que os próximos painéis já nasçam com a mesma interface. A tela do BI não mudou.


## Formulário de dados de entrega Pix, publicado em 11/11/2026

Publicado pelo [PR #31](https://github.com/avant-grupo/avant-bi/pull/31), commit 6918425. O cliente preenche nome e dados de entrega por um link individual no celular. Em Vendas Extras, a operação acompanha o recebimento, renova um link ainda não usado e recupera o aviso ao atendimento sem duplicar a venda. O aviso tem tentativas automáticas, e a regra do atendimento reconhece dados já recebidos. Testes, banco descartável e navegador conferidos; deploy saudável e painel verificado online. Preenchimento não substitui conferência de pagamento. Próximo: acompanhar os primeiros usos com a operação; aceite ainda não registrado.


## Resumos por operação publicados em 11/11/2026

O BI passou a fornecer os dados dos resumos parametrizáveis da Central. O consolidado diário conserva seu cálculo; Yampi e Payt oferecem faturamento, pedidos e ticket médio pela hora real do pagamento. Custos, anúncios e lucro continuam no consolidado diário. O resumo anterior foi preservado, e nenhum novo envio foi ativado nesta publicação. [Dashboards #33](https://github.com/avant-grupo/avant-bi/pull/33).


## Gasto do Google Ads no Retorno por campanha, publicado em 11/11/2026

Publicado pelo [PR #32](https://github.com/avant-grupo/avant-bi/pull/32). Um script rodando na conta do Google Ads envia todo dia o gasto por campanha, que entra no bloco Google Ads com ROAS e CPA, como já acontece com a Meta. A tela avisa quando ainda não houve envio ou quando a última leitura tem mais de 36 horas, e recusa conta em moeda diferente de real. Ainda inativo: falta configurar o envio no servidor, trocar a fonte do gasto do bloco em "Configurar blocos" e o gestor de tráfego instalar o script na conta.

## Entrada única publicada, 14/11/2026

Entrada direta e renovação de sessão passam automaticamente pela Central, com perfis preservados. Publicado e verificado online pelo [PR #44](https://github.com/avant-grupo/avant-bi/pull/44). [Estado da frente](../projetos/automacoes-empresa.md).

## Aba WhatsApp na Tráfego, publicada em 17/11/2026

A Tráfego ganhou a aba WhatsApp. Ela mostra, por anúncio, campanha ou conta, o gasto na Meta, os leads do ROI Chat, as vendas pagas da Yampi e do checkout novo e a receita, com ROAS e custos. A receita aparece separada em vendas do período e remarketing, como no painel da X1. Publicada pelo [PR #48](https://github.com/avant-grupo/avant-bi/pull/48) depois da comparação com o painel da X1 no mesmo período.

No mesmo dia, o [PR #52](https://github.com/avant-grupo/avant-bi/pull/52) passou a contar o resultado de cada campanha pela compra que o conjunto otimiza, no site ou na conversa, como a coluna Resultados do Gerenciador. A aba também passou a ler o gasto de contas de anúncio fora das vagas de Configurações quando a integração já tem acesso a elas. O código publicado foi conferido em produção, em leitura. A tela logada e o aceite ainda não foram conferidos.

## Tela dedicada Criativos e validação do Google Ads, 23/11/2026

Publicada pelo [PR #70](https://github.com/avant-grupo/avant-bi/pull/70) (commit `0f345c36`) a tela dedicada **Criativos** (`/criativos`, `id: "criativos"`), disponível na seleção de telas por perfil da Central. Perfis liberados apenas para essa tela acessam o Gerenciador de criativos (com alternância entre atribuição da Meta e dados dos pedidos e filtro por conta), sem abrir o dashboard geral, Retorno por campanha, Resumo da conta/MER, Conferência, custos ou demais abas. Catálogo em `/api/auth/central/telas`, deploy saudável e tela autenticada conferidos em produção.

Na mesma data, a leitura diária do Google Ads no bloco Google do Retorno por campanha foi conferida ativa em produção (gasto diário por campanha carregado até 22/11/2026), superando o estado "Ainda inativo" registrado em 11/11/2026.

## Telas do criador de conteúdo, publicadas em 26/11/2026

Publicadas pelo [PR #74](https://github.com/avant-grupo/avant-bi/pull/74) (commit `b2ff2d2`) duas telas para criadores de conteúdo, no grupo **Criador** da seleção de telas: **Vendas do criador** (pedidos pagos e aguardando pagamento que vieram do link do criador, com a comissão sobre o que foi pago) e **Carrinhos do criador** (carrinhos abandonados do link, sem contato do cliente). O criador é cadastrado em Atendentes com o tipo Criador e reconhecido pelo cupom, pelas ofertas do checkout próprio ou pela UTM da página dele; fica fora da comissão por faixa dos vendedores.

## Taxa do checkout próprio, publicada em 30/11/2026

Publicado pelo [PR #76](https://github.com/avant-grupo/avant-bi/pull/76) (commit `fcd87b6`): os pedidos do checkout próprio da X1, que entram na dash junto dos da Yampi, passam a ter a taxa de plataforma informada pelo financeiro, no lugar da taxa da Yampi. As taxas de parcela, pix e boleto continuam as mesmas. Viabilidade e DRE usam a regra nova desde o primeiro pedido desse checkout.

## Tela Criadores para administradores, publicada em 01/12/2026

Publicada pelo [PR #89](https://github.com/avant-grupo/avant-bi/pull/89) (commit `9b79526`) a tela **Criadores** (`/criadores`), para administradores. Ela lista cada criador de conteúdo com cupom, faturamento pago, base e comissão, pedidos pagos e aguardando pagamento, com total do período e os pedidos de cada um. Usa a mesma regra da tela do próprio criador.

A comissão de criador passou a entrar como custo ("Comissão de Criadores") na DRE, na Viabilidade e no lucro da Página Principal, contando pedidos a partir de 26/11/2026. Publicado no mesmo dia pelo [PR #91](https://github.com/avant-grupo/avant-bi/pull/91).

## Todas as contas de anúncio no Investimento, 01/12/2026

Investimento, DRE e Viabilidade passaram a somar todas as contas de anúncio da GomaPet que a integração lê, não só uma conta por vaga. Conta nova que o gestor de tráfego liberar para a integração na BM entra sozinha. O imposto segue a moeda da conta (real ou dólar), e cada conta tem extrato próprio na Viabilidade. Antes de publicar, as campanhas de todas as contas foram conferidas como sendo da GomaPet. Publicado pelo [PR #92](https://github.com/avant-grupo/avant-bi/pull/92) e conferido em produção.

## Estoque próprio comparado com a logística, 02/12/2026

Publicado: a tela Estoque mantém a conta própria dos potes (saldo de partida, entradas lançadas por quem audita a nota e saídas pelos pedidos pagos) e mostra ao lado o saldo lido da logística terceirizada. A aba Alertas avisa quando os dois não batem, quando um produto vai acabar antes do prazo de reposição e quando a logística baixou um produto diferente do vendido.

## CRM: bloqueio de oferta e peso do pet, 03/12/2026

Em 03/12 chegou o documento "CRM GomaPET · ficha única", da M&T, com quatro etapas. A primeira foi publicada e conferida em produção no mesmo dia: de hora em hora, o BI lê as etiquetas de bloqueio dos dois números da GomaPet na HumaniAI e tira esses clientes da lista de recontato dos vendedores. A ficha do cliente mostra se ele pode receber oferta e, quando não pode, o motivo. É só leitura: a pedido da M&T, nada é gravado na HumaniAI enquanto a leitura está em teste. PRs [#114](https://github.com/avant-grupo/avant-bi/pull/114) a [#117](https://github.com/avant-grupo/avant-bi/pull/117).

Também em 03/12, o robô de oferta da HumaniAI passou a guardar o peso do pet num campo do contato (`peso_pet`), sem mudar nada do que o cliente vê. O BI usa esse peso para calcular quanto dura cada pote de 30 gominhas: 30 dias para pet de até 15 kg ou sem peso, 15 dias acima de 15 kg. O peso digitado na ficha vale mais que o do robô. Publicado pelo [PR #118](https://github.com/avant-grupo/avant-bi/pull/118) (merge `9979901`).

A oferta disparada em 02/12 foi cruzada com as etiquetas de bloqueio. O público do disparo não excluía algumas delas (caso sensível, sintoma e reembolso). Como a HumaniAI guarda um contato por telefone, a etiqueta vale para os dois números. Recomendação: todo lote de disparo deve excluir todas as etiquetas de bloqueio.

As outras etapas do documento (funil e disparos, satisfação e acompanhamento do D1 ao D90) ainda não começaram.

## Isolamento de criadores e canal Criadores, 04/12/2026

Publicado pelo [PR #125](https://github.com/avant-grupo/avant-bi/pull/125) (merge `8ad734d`) e conferido em produção:

- **Separação operacional entre atendentes e criadores:** a tela Atendentes passou a dividir vendedores e criadores de conteúdo em abas próprias; criadores deixaram de aparecer no CRM Recontatar e nos lançamentos manuais de vendedor (Venda Extra, Payt manual e link de dados do cliente), tanto na interface quanto nas rotas do servidor.
- **Proteção contra dupla comissão e múltiplos códigos:** pedidos com link de vendedor e cupom de criador ficam exclusivamente com o vendedor; cupom e UTM de criador passaram a aceitar múltiplos valores separados por vírgula, preservando o histórico quando um criador troca de código e bloqueando códigos repetidos entre criadores.
- **Canal Criadores na Composição da receita:** pedidos vindos de links de criadores (`utm_source=creator`) e pedidos sem canal identificado que usam cupom ou oferta de criador passaram a aparecer no canal próprio **Criadores** em Vendas e no filtro de canal, sem retirar pedidos atribuídos a Meta Ads, Google, WhatsApp ou Orgânico.

## Competência mensal no painel das criadoras, 06/12/2026

Minhas vendas abre no mês atual e mostra os pedidos e a comissão de uma competência por vez. Os seletores de mês e ano dão acesso ao histórico e o card de comissão indica o prazo de pagamento. Publicado e conferido no desktop e no celular. [PR #127](https://github.com/avant-grupo/avant-bi/pull/127).

## Comissão de criadores pela campanha do anúncio, 16/12/2026

Desde 16/12/2026, para todos os criadores e sem mudar os dias anteriores, a venda sem cupom de criador também é do criador quando a campanha do anúncio traz o nome dele cadastrado no novo campo **Campanhas de anúncio** em Atendentes. O cupom de outro criador vence, campanha genérica ou que cita mais de um criador não dá a venda a ninguém e cada pedido gera no máximo uma comissão, igual na tela Criadores, no painel do criador, na DRE e na Viabilidade. A Aquisição continua só por cupom e oferta. Publicado e conferido em produção.

## CRM de recontato: pote de 30 gomas e Bafisco pausado, 16/12/2026

O CRM passou a calcular o fim do pote GomaPet Pelo & Derme com 30 gomas, mantendo a adaptação na primeira compra e a dose pelo peso do pet; o Bafisco segue com a duração anterior. Também passou a contar os kits da Yampi gravados sem código de produto. Enquanto o Bafisco está sem estoque, quem comprou só Bafisco sai das filas de recontato e continua na base, no histórico e no suporte; compras com GomaPet seguem na fila. A pausa é uma opção nas Regras do CRM, a desmarcar quando o estoque voltar. A carteira de um vendedor foi redistribuída por sorteio equilibrado entre os demais, com registro de auditoria e sem mexer em vendas passadas ou comissões.

## Loja › Olist e painel mais leve, 19/12/2026

Publicado pelos PRs [#295](https://github.com/avant-grupo/avant-bi/pull/295) e [#289](https://github.com/avant-grupo/avant-bi/pull/289) e conferido em produção:

- **Loja › Olist:** quando uma atualização do sistema corta um envio ou um cancelamento, o admin confere o pedido na Olist e resolve pela tela. "Já está na Olist" vincula o número do pedido de lá, e só aceita o pedido com o mesmo número do e-commerce. "Já cancelado na Olist" limpa a marca quando a Olist mostra o pedido cancelado. Um pedido estornado continua na lista enquanto tiver uma dessas marcas.
- **Painel:** os números são refeitos quando chega dado novo (pedido, sincronização, gasto de anúncio ou câmbio), não mais a cada minuto. Um bloco montado com uma leitura que falhou é refeito em 30 s. O aviso "Aguardando atualização." aparece depois de 10 min sem atualizar (eram 5).
- **Atualizações:** a troca da versão no ar leva cerca de 30 s.
