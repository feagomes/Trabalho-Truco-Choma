# Requisitos não funcionais

- **RNF-01 · Privacidade.** A API vincula a sessão a um jogador e devolve apenas as cartas privadas dele. Tokens ficam fora da visão pública e dos logs. A resposta da sala usa Cache-Control: no-store.
- **RNF-02 · Consistência.** O servidor valida a versão e aplica cada ação de forma atômica por sala. Duas ações para a mesma versão podem produzir no máximo uma transição.
- **RNF-03 · Usabilidade.** Criar sala, entrar e jogar devem funcionar em uma tela de 360 px sem rolagem horizontal. Controles têm foco visível e identificam seu estado por texto ou ícone, além da cor.
- **RNF-04 · Atualização.** A interface consulta a sala a cada segundo durante o lobby e a partida, sem sobrepor consultas. Após uma ação, aplica a resposta atual. Em caso de versão antiga, atualiza a tela e pede nova decisão.
- **RNF-05 · Ambiente de demonstração.** Frontend e API executam localmente. O servidor mantém as salas em memória e reiniciá-lo encerra as salas existentes.
- **RNF-06 · Verificação.** O roteiro de aceite usa quatro abas independentes. Os testes do servidor cobrem manilhas, empates, truco aceito e recusado, privacidade e ações inválidas ou repetidas.
