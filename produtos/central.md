# Central Avant

## Propósito

Coordenação de pessoas, empresas, demandas, acompanhamento e acesso aos sistemas do grupo.

## Escopo

Pessoas e papéis por empresa; quadros, demandas e calendário; Judite; acesso aos demais produtos; resumos de gestão.

## Limites

Permissões e dados respeitam a empresa e a pessoa. A Central coordena o acesso; cada produto continua responsável pelas suas regras e cálculos.

## Estado resumido em 2026-11-05

Produto publicado, com evolução documentada até 2026-11-05. A adoção pelas equipes e os testes de novos fluxos são acompanhados separadamente.

Em 2026-11-08, a Judite passou a consultar, somente para leitura, rastreamento e funil da Operação X1, métricas do BI GomaPet e dados de anúncios, para responder dúvidas de diagnóstico da gestão. O acesso é restrito a quem conduz essas operações.

## Código e projetos

[Repositório do produto](https://github.com/avant-grupo/central).

- [automacoes empresa](../projetos/automacoes-empresa.md)
- [judite entre produtos](../projetos/judite-entre-produtos.md)
- [dashboard modular](../projetos/dashboard-modular.md)

## Atualização de 09/11/2026

Os perfis do Dashboard BI e os perfis de acesso ganharam a ação "Configurar os blocos do Retorno por campanha", válida junto com a tela Tráfego. Na janela do BI, a Judite lê e altera esses blocos com o acesso de quem conversa, mostrando o que cada mudança move e permitindo desfazer. [PR e código publicado](https://github.com/avant-grupo/central/pull/14).

## Faturamento da Judite pelo BI, publicado em 10/11/2026

A Judite passou a responder faturamento, pedidos e ticket médio pela consulta de métricas do BI, que traz o mesmo número da tela, e a usar o total de todas as lojas quando recorre ao resumo comercial. A conferência da resposta dela ficou pendente: no mesmo dia, as chamadas ao modelo da Judite falhavam por limite de crédito no provedor de IA. [PR e código publicado](https://github.com/avant-grupo/central/pull/17).


## Resumos por operação publicados em 11/11/2026

Gestão > Resumos passou a atender GomaPet, X1 e X1 Yuri, com configuração independente de métricas, recorte, agenda e destinatários. Novos resumos começam pausados, e cada pessoa recebe conforme seu acesso. O resumo diário existente foi preservado; a ativação do piloto permanece separada da publicação. [Central #20](https://github.com/avant-grupo/central/pull/20).


## Resumos em grupo e individuais, 11/11/2026

A Central passou a enviar resumos a grupos registrados por operação. Os resumos da X1 Yuri foram ativados no grupo próprio; os da X1 normal seguem diretamente para Igor, a cada três horas, com gasto em anúncios, faturamento e ROAS. Os primeiros envios foram aceitos pelo provedor. A composição do grupo e o acesso de todos os participantes são conferidos antes de enviar. A criação do grupo foi uma ação operacional, sem ferramenta de criação na Judite. [Central #21](https://github.com/avant-grupo/central/pull/21).

Em 18/11/2026, os resumos das duas operações X1 passaram de a cada três horas para três envios por dia, às 9h, 15h e 21h, cada um cobrindo o período desde o anterior. Avisos e resumos que passam de duas horas na fila, como depois de uma queda do WhatsApp, deixam de ser enviados, e a Central espaça os envios para não mandar mensagens em sequência. [Central #30](https://github.com/avant-grupo/central/pull/30).

## Entrada única publicada, 14/11/2026

Os dashboards e o Creator Studio passaram a usar a entrada comum pela Central também na abertura direta. A publicação dos quatro produtos foi concluída e verificada online. [Estado da frente](../projetos/automacoes-empresa.md).

## Resumos periódicos voltaram a ser enviados, 16/11/2026

Os resumos programados de uma operação e um resumo diário individual tinham parado de sair sem registrar erro. A causa era a comparação de horário usada para reservar cada envio, que falhava em resumos gravados com precisão maior que a lida pela Central. A comparação foi corrigida e publicada, e o envio pulado na reserva agora fica registrado. O resumo diário saiu logo após a publicação e o resumo programado seguinte da operação saiu no ciclo normal. [Central #24](https://github.com/avant-grupo/central/pull/24).

## Contratos publicados, 16/11/2026

Gestão > Contratos guarda, por empresa, os dados de quem trabalha com o grupo e o contrato assinado, com busca e filtros por vigência. Só administradores da empresa ou do grupo veem a aba. Publicado e conferido online com cadastro, envio do arquivo e remoção de um registro de teste. [Central #25](https://github.com/avant-grupo/central/pull/25).

## Perfil que abre direto no Dashboard BI, publicado em 30/11/2026

Um perfil de acesso com a tela do dashboard pode levar quem o tem direto para o Dashboard BI, ao criar a senha pelo convite e a cada login, sem passar pela Central. A opção foi ligada para as criadoras de conteúdo da GomaPet. Administradores e demandantes continuam entrando pela Gestão.

## Judite nos grupos de trabalho, publicada em 10/12/2026

Quando uma pessoa ativa e confirmada da Central adiciona a Judite a um grupo de WhatsApp, ela passa a ler o grupo e cria, atualiza, comenta ou conclui demandas sozinha. Cada ação gera uma linha no grupo, que pode ser desfeita por uma hora. O prazo é dado em horas e define a urgência. Cada pessoa escolhe em Minha conta quais avisos recebe, e os grupos são administrados em Gestão › Secretária › Grupos. O primeiro uso real em grupo ainda não foi observado. [Central #45](https://github.com/avant-grupo/central/pull/45).

## Permissões por ação no tráfego, publicadas em 17/12/2026

Em Gestão › Permissões por ação, o proprietário escolhe quem recebe cada perfil de tráfego: Administrador, Gestor, Operador ou Analista. Ser proprietário não dá acesso ao tráfego: só opera quem tem um perfil, e os pedidos de acesso sem gestor delegado vão ao Administrador da empresa. Cada mudança pede nova confirmação de identidade e fica no histórico. O primeiro uso é a operação 9367, por enquanto só com a consulta de campanhas ligada nos serviços. [Central #61](https://github.com/avant-grupo/central/pull/61).
