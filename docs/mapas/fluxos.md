# Mapa de fluxos

## Entrada na sala

1. O anfitrião informa o apelido, cria a sala e compartilha o código.
2. Três convidados informam o código e seus apelidos. O servidor atribui as vagas em ordem de chegada.
3. O lobby é atualizado em cada tela. Com quatro vagas ocupadas, o anfitrião inicia a partida.

**Exceções.** Código inexistente, apelido inválido, sala cheia ou partida já iniciada.

## Jogo de cartas

1. O servidor distribui as cartas e exibe a vira. Cada participante recebe a sua visão da sala.
2. O primeiro jogador indicado joga uma carta. Os demais jogam na ordem da mesa.
3. Depois de quatro cartas, o servidor registra o resultado da rodada e avança ou fecha a mão.
4. Ao fechar a mão, o servidor atualiza o placar e abre outra mão ou encerra a partida.

**Exceções.** Ação fora de turno, carta indisponível, estado desatualizado ou pedido de truco pendente.

## Pedido de truco

1. No próprio turno, o jogador pede truco. A partida aguarda a resposta do próximo adversário.
2. Ao aceitar, o valor sobe para 3 e o turno é devolvido a quem pediu.
3. Ao correr, a dupla desafiante recebe 1 ponto e o servidor encerra a mão.

## Recuperação da tela

1. Ao recarregar a aba, o navegador reutiliza o código e a sessão local.
2. O cliente busca a visão atual. Se a sessão ou a sala estiver indisponível, orienta o jogador a voltar à entrada.
