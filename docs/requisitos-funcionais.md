# Requisitos funcionais

- **RF-01 · Criar sala.** Receber o apelido do anfitrião, criar uma sala com código de convite e devolver uma sessão de jogador.
- **RF-02 · Entrar na sala.** Aceitar um código válido e um apelido de 2 a 20 caracteres após remover espaços nas pontas. Atribuir a primeira vaga livre.
- **RF-03 · Iniciar partida.** Permitir que o anfitrião inicie quando houver quatro participantes. Formar as duplas e distribuir a primeira mão.
- **RF-04 · Consultar a mesa.** Mostrar participantes, placar, cartas jogadas, vira e turno, exibindo ao solicitante apenas as suas cartas na mão.
- **RF-05 · Jogar carta.** Validar sessão, turno, versão e carta disponível. Aplicar o resultado da rodada e da mão conforme as regras.
- **RF-06 · Pedir e responder ao truco.** Permitir o pedido e as respostas aceitar ou correr às pessoas habilitadas.
- **RF-07 · Encerrar partida.** Atualizar o placar após cada mão e apresentar a dupla vencedora quando alcançar pelo menos 12 pontos.
- **RF-08 · Recuperar a mesa.** Reutilizar a sessão ao recarregar a mesma aba e orientar o retorno à entrada caso a sala deixe de existir.
