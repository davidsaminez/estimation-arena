# Estimation Arena

Jogo para a disciplina Engenharia de Software.

Jogo de tabuleiro em 3D, no estilo Ludo, para treinar estimativas ágeis com Story Points. Até 4 equipes jogam no mesmo aparelho: cada uma tem 4 pinos, lança o dado, estima histórias de usuário, enfrenta imprevistos e disputa o ranking.

![Guia de pontuação e avanço de casas](regras-pontuacao.png)

## Como jogar

1. Abra o `index.html` no navegador (ou publique com GitHub Pages). O jogo começa com uma introdução de 8 telas que explica as regras, a pontuação e as vantagens dos personagens. Ela pode ser pulada e reaberta a qualquer momento pelo botão **Como jogar**, que pausa a partida em andamento.
2. Escolha a dificuldade, o modo do timer e o número de rodadas.
3. Ative de 1 a 4 equipes e personalize cada uma: nome, integrantes, foto, cor e personagem. Cor e personagem não se repetem entre equipes.
4. Na sua vez, a equipe:
   - lança o dado e escolhe qual pino anda (tirou 6, lança de novo);
   - puxa uma carta de história e faz a estimativa inicial;
   - lê o imprevisto revelado e revisa a estimativa;
   - recebe os pontos e, se estimou bem, avança casas extras com um pino à escolha.
5. A partida termina quando o tempo acaba, quando todas as rodadas forem jogadas ou quando os jogadores encerram. O ranking final mostra o pódio e as estatísticas.

## Pinos e tabuleiro

O tabuleiro é 3D, com luz, sombras e peças em relevo. Dá para girar arrastando com o mouse ou o dedo, e a câmera vira para a equipe da vez.

- Cada equipe tem **4 pinos**, que são miniaturas 3D do personagem com acessórios na cor da equipe.
- **Primeiro pino:** se a equipe não tem nenhum pino no percurso, qualquer número tira um pino da base.
- **Demais pinos:** com um pino já no percurso, outro só sai da base tirando 6, como no Ludo original.
- **Tirou 6:** a equipe lança de novo, até 3 lançamentos na mesma vez.
- **Escolha do pino:** clique no pino que brilha no tabuleiro ou na opção do painel.
- **Casas ★:** são seguras, ninguém é capturado nelas.
- **Centro:** cada pino que chega vale +10 pontos. Não é preciso tirar o número exato.

## Dado e resumo da rodada

- O dado é tradicional, branco com pontos pretos. O número que vale é o da face de cima, e um selo **Resultado** mostra o valor em tamanho grande.
- Depois de cada carta, o painel compara a estimativa da equipe (inicial → revisada) com a estimativa correta (antes → depois do imprevisto).
- Quando todas as equipes jogam uma rodada, abre o **resumo da rodada**: para cada equipe, os números tirados no dado, a história recebida, a estimativa da equipe, a estimativa correta e os pontos. Verde é acerto, laranja é erro de 1 posição e vermelho é erro de 2 ou mais.
- As rodadas anteriores ficam disponíveis ao lado do tabuleiro, e a tela final mostra o histórico completo.

## Dificuldades

| Nível   | Histórias                     | Ajuda na carta                 | Pontuação               | Captura       |
|---------|-------------------------------|--------------------------------|-------------------------|---------------|
| Fácil   | baixa e média complexidade    | mostra a faixa de SP esperada  | tolerante               | volta 3 casas |
| Médio   | todas                         | mostra a complexidade          | padrão                  | volta 4 casas |
| Difícil | todas                         | complexidade oculta            | só o acerto exato rende | volta 6 casas |

## Personagens

| Personagem | Papel          | Vantagem                                   |
|------------|----------------|--------------------------------------------|
| 🦉 Coruja   | Scrum Master   | +1 ponto sempre que ganha o bônus de revisão |
| 🦊 Raposa   | Desenvolvedora | +1 casa em todo movimento com o dado       |
| 🐢 Tartaruga | Testadora     | os pinos não podem ser capturados          |
| 🐝 Abelha   | Product Owner  | +3 pontos no Desafio da Sprint             |

Cada personagem só pode ser usado por uma equipe por partida.

## Pontuação

- **Precisão:** distância em posições da escala (1, 2, 3, 5, 8, 13, 21) entre a estimativa revisada e a referência.
- **Leitura inicial:** bônus quando a estimativa inicial bate com a referência antes do imprevisto.
- **Revisão:** +3 quando a equipe muda na direção certa ou mantém uma estimativa que já estava certa.
- **Movimento extra:** acerto exato dá +3 casas; uma posição de distância dá +1 casa. As casas extras vão para um pino à escolha da equipe.
- **Captura:** parar na casa de um pino de outra equipe (fora das casas ★) faz esse pino voltar e dá +2 pontos.
- **Centro do tabuleiro:** +10 pontos por pino. O primeiro pino a chegar libera o Desafio da Sprint (montar uma Sprint de até 30 SP, vale até 15 pontos).
- **Desempate:** pinos mais avançados e, depois, mais acertos exatos.

## Tema diurno e noturno

O botão no topo da página alterna entre o modo diurno e o noturno. A escolha fica salva no navegador; sem escolha salva, o jogo segue o tema do sistema.

## Timer

O timer é de 5 minutos e pode valer para a partida inteira ou para cada jogada. Há botão de pausa.

## Ranking

- **Ao vivo:** placar ordenado durante a partida.
- **Final:** pódio e tabela com acertos exatos e distância média.
- **Geral:** as melhores equipes de todas as partidas, salvas no navegador do aparelho (`localStorage`).

## Tecnologia

Um único arquivo HTML com CSS e JavaScript, sem etapa de build. O tabuleiro e os personagens 3D usam a biblioteca [three.js](https://threejs.org/) (r128), carregada pelo cdnjs. As fontes vêm do Google Fonts. Se o navegador não tiver WebGL, o jogo usa um tabuleiro 2D no lugar.

## Documentação acadêmica

O artigo que documenta o jogo, no modelo de conferências da SBC em LaTeX, está em [`docs/artigo-sbc`](docs/artigo-sbc). A pasta tem o texto (`main.tex`), as referências (`referencias.bib`), o estilo da SBC, as figuras e o PDF compilado. Para editar no Overleaf, veja o `LEIA-ME.md` da pasta.
