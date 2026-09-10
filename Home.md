# Wiki do FinTrack

Esta página organiza a documentação do projeto. A fonte oficial continua sendo a pasta `docs/` versionada junto com o código.

## Comece por aqui

- [Visão geral do MVP](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/00-etapa-visao-geral.md)
- [Status do projeto](https://github.com/BernTomaz/FinTrack/blob/main/docs/status-projeto.md)
- [Roadmap](https://github.com/BernTomaz/FinTrack/blob/main/docs/roadmap.md)
- [Configuração local](https://github.com/BernTomaz/FinTrack/blob/main/docs/configuracao.md)

## Produto

- [Fluxo geral](https://github.com/BernTomaz/FinTrack/blob/main/docs/fluxos/00-fluxo-geral.md)
- [Fluxo de autenticação](https://github.com/BernTomaz/FinTrack/blob/main/docs/fluxos/01-fluxo-autenticacao.md)
- [Fluxo financeiro](https://github.com/BernTomaz/FinTrack/blob/main/docs/fluxos/02-fluxo-financeiro.md)
- [Fluxo de dashboard e exportação](https://github.com/BernTomaz/FinTrack/blob/main/docs/fluxos/03-fluxo-dashboard-exportacao.md)

## Técnico

- [Arquitetura](https://github.com/BernTomaz/FinTrack/blob/main/docs/arquitetura.md)
- [Endpoints](https://github.com/BernTomaz/FinTrack/blob/main/docs/endpoints.md)
- [Testes](https://github.com/BernTomaz/FinTrack/blob/main/docs/testes.md)
- [Migrations](https://github.com/BernTomaz/FinTrack/blob/main/docs/operacao/migrations.md)
- [Checklist de entrega](https://github.com/BernTomaz/FinTrack/blob/main/docs/operacao/deploy-checklist.md)

## Etapas de implementação

- [00 - Visão geral](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/00-etapa-visao-geral.md)
- [01 - Estrutura do projeto](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/01-etapa-estrutura-projeto.md)
- [02 - Domínio](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/02-etapa-dominio.md)
- [03 - Banco e EF Core](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/03-etapa-banco-efcore.md)
- [04 - Autenticação](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/04-etapa-auth.md)
- [05 - Contas e categorias](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/05-etapa-contas-categorias.md)
- [06 - Lançamentos](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/06-etapa-lancamentos.md)
- [07 - Dashboard e exportação](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/07-etapa-dashboard-exportacao.md)
- [08 - Frontend Angular](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/08-etapa-frontend-angular.md)
- [09 - Testes e finalização](https://github.com/BernTomaz/FinTrack/blob/main/docs/etapas/09-etapa-testes-finalizacao.md)

## Regras importantes

- O saldo atual considera os saldos iniciais das contas que já começaram até o fim do mês selecionado, mais receitas, menos despesas.
- Uma conta iniciada em agosto não entra no saldo de julho.
- Um lançamento não pode ter data anterior à data de início da conta.
- Contas e categorias com lançamentos vinculados não podem ser excluídas diretamente.
- O gráfico de fluxo de caixa usa apenas lançamentos reais, sem meses ou valores demonstrativos.

## Manutenção

Esta Wiki aponta para a documentação versionada no repositório principal. Ao alterar regras, fluxos ou operação, atualize primeiro a pasta `docs/` no código e depois sincronize esta página.

