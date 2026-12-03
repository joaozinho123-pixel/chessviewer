# Lance — Revisão de Partidas de Xadrez

Aplicação web completa, **100% client-side**, para analisar partidas de xadrez no estilo *Game Review* do Chess.com.

Ela aceita **PGN**, **FEN** ou arquivo `.pgn`; roda o motor **Stockfish 19 (WASM)** dentro do próprio navegador; classifica cada meio-lance (brilhante, ótimo, melhor, excelente, bom, livro, imprecisão, erro e capivarada); calcula precisão, elo estimado, curva de avaliação e explicações em português com setas táticas no tabuleiro.

## Como rodar

```bash
npm install
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
npm run preview
```

Checagem de tipos e lint:

```bash
npm run build
npm run lint
```

## Como analisar uma partida

- Clique em **Importar partida** e cole um PGN completo, um FEN ou arraste um arquivo `.pgn`.
- Você também pode **colar um PGN/FEN em qualquer lugar da página**: a análise começa automaticamente.
- O app já abre com uma partida de exemplo para demonstração.
- Erros de PGN apontam o lance exato, por exemplo:  
  `Não foi possível interpretar "Qh6" no lance 2 das brancas: Invalid move: Qh6`.

## Navegação e controles

- `|<<`, `<`, `Reproduzir/Pausar`, `>`, `>>`
- `Espaço` para play/pause
- `←` e `→` para lance anterior/próximo
- `Home` e `End` para início/fim
- `F` para inverter o tabuleiro
- Clique no gráfico de avaliação para navegar instantaneamente
- Botão **Momentos-chave** para pular para o próximo lance brilhante, erro ou virada

## O que a análise mostra

- Barra de avaliação animada com `+2.4`, `M3`, `-M4`, etc.
- Badge de classificação na casa de destino do último lance
- Setas SVG para o melhor lance e para a linha principal da engine
- Gráfico interativo com marcadores de brilhantes e capivaradas
- Lista de lances em duas colunas, com rolagem automática
- Cartão de comentário inteligente, perda de chance de vitória e linha principal (PV)
- Resumo por jogador: precisão, elo real x elo de performance estimado e contagem por classificação

## Metodologia

Para cada posição, o Stockfish é executado com `MultiPV = 2`, permitindo comparar o lance jogado com o melhor lance e com a segunda melhor continuação.

A classificação usa principalmente a **perda de probabilidade de vitória (Win%)** calculada logisticamente:

```text
Win% = 100 / (1 + exp(-0.00368208 * centipawns))
```

A precisão por lance segue a fórmula:

```text
Accuracy = 103.1668 * exp(-0.04354 * winLoss) - 3.1669
```

A precisão final é uma média ponderada pela volatilidade da posição. A estimativa de elo é uma heurística local baseada em precisão, número de lances, volatilidade e quantidade de erros graves — ela é uma estimativa de performance, não um rating oficial.

## Stack

- React 19 + TypeScript
- Vite 6
- Tailwind CSS 4
- chess.js para regras, PGN, FEN, xeque, mate, roque, en passant e histórico FEN
- Stockfish 19 Lite single-threaded em Web Worker/WASM, servido localmente em `public/engine/`
- Tabuleiro SVG/HTML customizado com peças locais e overlay vetorial

## Estrutura

```text
src/
  components/    BoardView, EvalChart, MoveList, CoachPanel, GameSummary, PgnModal, TopBar, Controls
  lib/           análise, classificação, parsing PGN/FEN, aberturas, hook do Stockfish
  engine.ts      camada UCI serial sobre o worker do Stockfish
public/
  engine/        Stockfish 19 Lite single-threaded (JS + WASM)
  pieces/        imagens das peças usadas pelo tabuleiro
```

## Nota sobre o motor

O motor Stockfish é distribuído sob **GPL-3.0**. Ele é carregado localmente a partir de `public/engine/`, sem requisições externas durante a análise.