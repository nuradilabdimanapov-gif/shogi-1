# Shogi Web (将棋)

## Game concept

**Shogi Web (将棋)** is a browser-based **Japanese Chess (Shogi) strategy board game**. On a 9×9 board, the player moves and promotes traditional pieces, captures opponent pieces onto a Komadai stand, and drops them back onto the board as allies to trap the opponent's King in checkmate against an AI engine or a local human opponent (or while solving Tsumeshogi mating puzzles).

## Current progress

- [x] **9×9 Shogi rules engine (`js/engine/shogi.js`, `js/engine/constants.js`)**: Complete starting setup, legal move generation for all 14 piece types (including promoted Dragon, Horse, and Tokin), captures, Komadai drops, optional and mandatory promotion rules, Nifu (two-pawn rule), Uchifuzume (pawn-drop checkmate prohibition), check/checkmate/stalemate/fourfold-repetition (`Sennichite`) detection, move undo, Japanese/Western notation, and SFEN export (`toSFEN`).
- [x] **AI opponent (`js/engine/ai.js`)**: Four selectable difficulty levels (`novice`, `apprentice`, `tactician`, and `master`) using Alpha-Beta search (`depth 2` and `depth 3`), move ordering, material/positional evaluation, hand-piece values, and King-safety heuristics, with Sente, Gote, or random side selection.
- [x] **Board UI, themes, and localization (`js/ui.js`, `js/i18n.js`, `css/`)**: Interactive 9×9 board with legal move, capture, check, and last-move highlights, board flip toggle, 3 themes (Traditional Kaya Wood, Zen Slate Dark, Cherry Blossom Sakura), 4 piece inscription styles (2-Kanji, 1-Kanji, Beginner Guide dots, Western), and 3 interface languages (English, Japanese, Russian).
- [x] **Move history & live replay (`js/app.js`, `js/ui.js`)**: Displays recorded moves in Japanese and Western notation and lets players inspect any past board state via `⏮`, `◀`, `▶`, `⏭ Latest`, or by clicking moves in the log.
- [x] **Tsumeshogi mating puzzles (`js/engine/puzzles.js`, `js/app.js`)**: Five tactical puzzles (three Mate-in-1 and two Mate-in-3) with hints, validation feedback, and automated defense replies.
- [x] **Procedural Japanese audio (`js/audio.js`)**: Web Audio API synthesis for wooden piece clack, capture, drop, promotion, check, and victory SFX plus 4 selectable traditional background music tracks with volume and mute controls.
- [x] **Standalone single-file and server launch (`build_bundle.py`, `build_single_file.py`, `run.sh`)**: Bundled `index.html` and single-file `shogi.html` run directly in the browser or via `server.py`, with engine and puzzle test suites (`tests/test_engine.js`, `tests/test_puzzles.js`) passing under `jsc`.
- [ ] **Interactive Academy tutorial (`js/tutorialAnimator.js`, `js/engine/tutorial.js`)**: *Working part:* the 8 trilingual lessons and the 5×5 animated theater (`Watch Animation` tab with Play/Pause/Step/Replay) work as intended. *Remaining:* the `Practice 9×9 Board` tab in lessons 2–8 sets `owner` instead of `player` in `setupBoard()`, and `startRobotMatch()`/`startFriendMatch()` in `js/app.js` do not restore board visibility after visiting Tutorial unless the `Play vs AI` or `Pass & Play` header tab is clicked.
- [ ] **Player accounts & sign-in (`js/accounts.js`, `server.py`)**: *Working part:* local account registration/login in `localStorage` (with optional sync to `/api/accounts` when running `server.py`), K=32 ELO rating updates after AI games, and Dan/Kyu rank titles. *Remaining:* replacing the simulated `loginWithGoogle` profile form with real Google OAuth 2.0 authentication.
- [ ] **Multiplayer & matchmaking (`js/app.js`, `server.py`)**: *Working part:* local two-player Pass & Play on one device (`mode = 'pvp'`) and generating/copying a `?room=` link that opens directly into PvP mode. *Remaining:* real networked room synchronization (WebSockets/backend state) and real online matchmaking (`startRandomMatchmaking` currently shows a radar animation, selects a preset opponent name, and starts an AI match).
- [ ] **Post-game move analyzer & game archive (`js/engine/analyzer.js`, `js/app.js`)**: *Working part:* finished AI and Pass & Play matches are saved to `localStorage` and listed in the `Past Games` modal. *Remaining:* fixing runtime bugs in `GameAnalyzer.analyzeGame()` (which calls non-existent `sim.formatNotation(...)` instead of `formatJapaneseMove`/`formatWesternMove` and passes arguments in reversed order to `this.ai.orderMoves()`).
- [ ] **Player clocks & timer (`js/app.js`)**: *Working part:* the `10:00` clock UI badges and `startTimer()` / `updateClockDisplays()` logic are implemented. *Remaining:* adding a UI setting to toggle `this.timerEnabled` (currently fixed to `false`) so clocks count down during matches.
- [ ] **Advanced Shogi rules & backend endpoints (`js/engine/shogi.js`, `server.py`)**: *Working part:* fourfold repetition (`Sennichite`) draw detection in `ShogiGame` and static/`/api/accounts` endpoints in `server.py`. *Remaining:* distinguishing Perpetual Check Foul (`foul_loss`) and 24-point Impasse rules in `ShogiGame`, and wiring `/api/openings` and replacing the stub `/api/analyze` endpoint in `server.py`.

## Prototype screenshots

![Shogi Web Landing Page](screenshots/landing-view.png)

*Main landing view (`#landing-view`) displaying the signed-in player profile badge, Japanese calligraphy hero card, "Start Game" CTA, and quick-launch buttons for puzzles, tutorial academy, past games, and settings.*

![Shogi Web Active Match vs AI](screenshots/gameplay-view.png)

*Active Play vs AI match (`#game-view`) against the Tactician (1500) engine on the 9×9 Kaya Wood board, showing the selected Rook at 2h with highlighted legal destination squares, Komadai piece stands, and recorded Japanese/Western moves in the Move History panel.*

## How one feature works

**Legal Move Generation & Drop Rule Validation** (`js/engine/shogi.js` — class `ShogiGame`, methods `getLegalMoves`, `isMoveSafe`, `hasPawnInFile`, and `isUchifuzume`; connected to `js/ui.js` — class `ShogiUI`, methods `selectBoardSquare`, `handleHandPieceClick`, and `renderBoard`).

- **What triggers it:** When a player clicks a friendly piece on the 9×9 board (`handleCellClick` → `selectBoardSquare(x, y)`) or clicks a captured piece on their Komadai stand (`handleHandPieceClick(pieceType, player)`).
- **How it works:** `ShogiUI` calls `this.game.getLegalMoves(this.game.turn)` and filters the returned move list into `this.legalMovesCache` for the clicked origin square or hand piece type. Inside `ShogiGame.getLegalMoves()`, board moves are generated via `getPseudoMoves()`, checked for optional or mandatory promotion (`canPromote` and `mustPromote`), and filtered by `isMoveSafe()` on a cloned board so the player cannot leave their own King in check. Captured pieces in `this.hands[player]` pass through `getPseudoDrops()`, which enforces rank drop limits (no Pawn/Lance on the farthest rank, no Knight on the last two ranks) and Nifu (`hasPawnInFile`), and `getLegalMoves()` then runs `isUchifuzume()` to reject any Pawn drop that delivers immediate checkmate.
- **What the player sees:** `ShogiUI.renderBoard()` applies CSS highlight classes across the 9×9 grid: `.selected` on the active piece, `.legal-move` (green dots) on valid empty destination or drop squares, `.legal-capture` on squares holding capturable enemy pieces, and `.in-check` on a King currently under attack.
- **Predicted effect of one specific change:** If the `this.isUchifuzume(pd.to, player)` check inside `ShogiGame.getLegalMoves()` (`js/engine/shogi.js`, lines 392–396) were removed, dropping a Pawn directly in front of a cornered enemy King for an immediate checkmate would no longer be filtered out. As a result, `ShogiUI` would display a green `.legal-move` dot on that illegal square, both human and AI players would be able to win by Pawn-drop mate (violating official Shogi rules), and the Uchifuzume verification check in `tests/test_puzzles.js` (`pawnDropAt1b === undefined`) would fail.

## Semester 2 roadmap

| Feature | Description | Priority |
| --- | --- | --- |
| Networked PvP & Matchmaking | Replace the simulated radar matchmaking (`startRandomMatchmaking`) and local-only `?room=` link with WebSocket room state synchronization in `server.py` (or a dedicated server) for live remote matches and real rating-based queues. | High |
| Post-Game Move Analyzer Fixes | Fix `GameAnalyzer.analyzeGame()` in `js/engine/analyzer.js` to call `sim.formatJapaneseMove()` instead of non-existent `sim.formatNotation()`, fix the reversed argument order passed to `this.ai.orderMoves()`, and connect `/api/analyze` for deeper evaluation. | High |
| Academy Practice Board & Mode Switch Fixes | Update `setupBoard()` in lessons 2–8 of `js/engine/tutorial.js` to use `player` instead of `owner`, and ensure `startRobotMatch()` and `startFriendMatch()` in `js/app.js` restore board visibility via `switchMode()` after Tutorial mode. | High |
| Configurable Match Clocks & Byoyomi | Add time-control options in Match Settings to enable `this.timerEnabled` and configure starting minutes and byoyomi so the `#sente-clock` and `#gote-clock` timers count down during matches. | Medium |
| Real Google OAuth & Full Pro Rules | Replace the local Google sign-in modal (`loginWithGoogle` in `js/accounts.js`) with real Google OAuth 2.0 login, and implement Perpetual Check Foul (`foul_loss`) and 24-point Impasse detection in `js/engine/shogi.js`. | Low |
