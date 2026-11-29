# Casos de uso

## UC-001 · Criar sala

**Ator principal.** Anfitrião

**Pré-condições.** O jogador está na tela de entrada.

**Pós-condições.** Sala aguardando jogadores e sessão do anfitrião criada.

**Gatilho.** O jogador escolhe Criar sala.

**Fluxo principal**

1. O anfitrião informa o apelido.
2. O servidor valida o apelido, reserva um código e ocupa a vaga 0.
3. O navegador guarda a sessão da aba e mostra o código no lobby.

**Fluxos de exceção.** Se o apelido for inválido, o jogador pode corrigi-lo e reenviar.

## UC-002 · Entrar em sala

**Ator principal.** Convidado

**Pré-condições.** O convidado recebeu o código.

**Pós-condições.** O jogador ocupa uma vaga e vê o lobby.

**Gatilho.** O jogador escolhe Entrar em sala.

**Fluxo principal**

1. O convidado informa código e apelido.
2. O servidor verifica o código, o estado e a disponibilidade de vaga.
3. O servidor reserva a vaga e emite uma sessão. O navegador mostra as duplas.

**Fluxos de exceção.** Código inexistente, apelido inválido, sala cheia ou partida iniciada geram uma mensagem específica.

## UC-003 · Iniciar partida

**Ator principal.** Anfitrião

**Pré-condições.** O anfitrião tem sessão válida e a sala possui quatro pessoas.

**Pós-condições.** A primeira mão foi criada e as quatro sessões podem consultar suas visões.

**Gatilho.** O anfitrião aciona Iniciar partida.

**Fluxo principal**

1. O servidor valida a sessão, a versão, as vagas e o papel de anfitrião.
2. O servidor confirma as duplas, embaralha, distribui as cartas e define a vira e o turno inicial.
3. O lobby dá lugar à mesa conforme a visão de cada sessão.

**Fluxos de exceção.** Se uma condição falhar, a sala continua no estado anterior.

## UC-004 · Jogar carta

**Ator principal.** Jogador do turno

**Pré-condições.** A partida está em jogo, há carta na mão e nenhum pedido pendente.

**Pós-condições.** A carta está na mesa ou a rodada, a mão ou a partida foi atualizada.

**Gatilho.** O jogador seleciona uma carta disponível.

**Fluxo principal**

1. O navegador envia a carta e a versão exibida.
2. O servidor valida sessão, fase, turno, versão e posse da carta.
3. O servidor registra a jogada, calcula resultados quando necessário e devolve a visão atual.

**Fluxos de exceção.** Ação fora de turno, carta indisponível ou versão antiga são recusadas sem alterar a partida.

## UC-005 · Pedir e responder ao truco

**Ator principal.** Jogador do turno e adversário designado

**Pré-condições.** A mão vale 1 ponto e está no turno de quem faz o pedido.

**Pós-condições.** A mão vale 3 pontos ou foi encerrada com 1 ponto para quem pediu.

**Gatilho.** O jogador aciona Pedir truco.

**Fluxo principal**

1. O servidor registra o pedido e identifica o próximo adversário.
2. O responsável pela resposta visualiza as opções Aceitar e Correr.
3. Ao aceitar, o servidor eleva o valor para 3 e devolve o turno. Ao correr, aplica 1 ponto à dupla desafiante e fecha a mão.

**Fluxos de exceção.** Resposta de outra sessão ou com versão antiga é recusada. Durante o pedido pendente, o servidor recusa novas cartas.

## UC-006 · Consultar mesa e resultado

**Ator principal.** Participante da sala

**Pré-condições.** O participante possui sessão válida.

**Pós-condições.** A aba apresenta o estado atual, incluindo placar final quando encerrada.

**Gatilho.** O navegador atualiza a mesa ou o usuário recarrega a aba.

**Fluxo principal**

1. O navegador consulta a sala com o token da sessão.
2. O servidor devolve a visão pública e as cartas privadas daquele jogador.
3. A tela mostra lobby, mesa ou resultado de acordo com o status.

**Fluxos de exceção.** Sala indisponível ou sessão inválida leva à tela de entrada com uma mensagem explicativa.

## UC-007 · Treinar sozinho

**Ator principal.** Jogador.

**Pré-condições.** O jogador está na tela de entrada.

**Pós-condições.** O treino está concluído e o jogador pode voltar à tela de entrada.

**Gatilho.** O jogador seleciona Treinar sozinho.

**Fluxo principal**

1. O servidor cria uma sessão de treino com um jogador, distribui três cartas e revela a vira.
2. O navegador guarda a sessão da aba e abre a mesa de treino.
3. O jogador seleciona uma carta por vez. O servidor coloca cada carta na mesa e mantém o turno com o jogador enquanto houver cartas na mão.
4. Após a terceira carta, o sistema exibe Treino concluído e a opção Voltar à entrada. A mão termina sem pontuação.

**Fluxos de exceção.** Se a versão da mesa estiver desatualizada, a interface atualiza o estado e libera a escolha após receber a versão atual. Se a sessão estiver inválida ou a sala de treino deixar de existir, o jogador volta à entrada com uma mensagem explicativa.
