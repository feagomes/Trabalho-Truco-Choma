# Mapa de dados

## Sala

- Código público para convite, identificador do anfitrião, versão do estado e status.
- Estados: aguardando jogadores, em jogo e encerrada.
- Reúne até quatro jogadores e possui uma partida depois que o anfitrião inicia.

## Jogador e dupla

- Jogador: identificador público, apelido e vaga de 0 a 3 na ordem de chegada.
- Dupla A: vagas 0 e 2. Dupla B: vagas 1 e 3.
- A sessão usa um token aleatório separado do identificador público. O servidor associa o token à vaga correspondente.

## Partida, mão e rodada

- Partida: placar de cada dupla, mão atual e dupla vencedora após encerramento.
- Mão: índice, jogador que abre, cartas distribuídas, vira, jogador do turno, valor em pontos e eventual pedido de truco.
- Rodada: cartas jogadas em ordem e resultado, que pode ser vitória de uma dupla ou empate.
- Carta: identificador estável no baralho, valor e naipe. A mesma carta só aparece uma vez na distribuição.

## Visão do cliente

A visão de um participante contém sua mão, a contagem de cartas dos demais, a sequência da mesa, os resultados das rodadas, o placar e as ações permitidas. O código da sala serve para convite. A leitura da mesa e a execução de ações exigem uma sessão válida.
