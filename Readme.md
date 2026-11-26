# Trabalho Truco Choma

## Descrição do projeto

Jogo de truco paulista adaptado para o navegador. Quatro participantes entram em uma sala por código, formam duas duplas e jogam até uma delas atingir 12 pontos. Cada jogador acompanha a mesa e consulta suas próprias cartas.

## Objetivo principal

Entregar uma partida completa entre quatro pessoas, da abertura da sala ao resultado, com regras validadas pelo servidor e uma mesa utilizável em computador e celular.

## Escopo da primeira versão

- Apelido e código de sala para reunir os quatro participantes.
- Três cartas por jogador, vira, manilhas, turnos e placar por dupla.
- Um pedido de truco por mão. Aceitar eleva o valor para 3 pontos. Correr concede 1 ponto à dupla que pediu.
- Estado em memória no servidor para a demonstração. A sessão da aba é mantida ao recarregar a página.

A primeira versão deixa pedidos de 6, 9 e 12, mão de onze, mão de ferro, bots e ranking fora do escopo.

## Documentação

- [Usuários e objetivos](docs/mapas/usuarios-e-objetivos.md)
- [Fluxos](docs/mapas/fluxos.md)
- [Dados](docs/mapas/dados.md)
- [Requisitos funcionais](docs/requisitos-funcionais.md)
- [Requisitos não funcionais](docs/requisitos-nao-funcionais.md)
- [Regras de negócio](docs/regras-de-negocio.md)
- [Casos de uso](docs/casos-de-uso.md)
- [Diagramas](docs/diagramas) e [documentação PDF](docs/docs-pdf)
- [Capturas do Jira](docs/imgs-jira)

## TTC Sprint 1

| Tarefa | Responsável | Entrega |
| --- | --- | --- |
| [TTC-1 · Front Web](https://fealgo.atlassian.net/browse/TTC-1) | Felipe Almeida Gomes | Lobby, mesa, ações e integração web. |
| [TTC-2 · Back](https://fealgo.atlassian.net/browse/TTC-2) | Diego Suárez | API, sessões, motor da partida e testes. |

A implementação fica no [repositório da aplicação](https://github.com/feagomes/Trabalho-Truco-Choma-App). O contrato HTTP no repositório da aplicação permite que as duas tarefas avancem em paralelo.
