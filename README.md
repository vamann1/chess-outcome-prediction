# chess-outcome-prediction

**How early in a chess game can the outcome be predicted, and which factors matter most?**

Using online games from [lichess.org](https://lichess.org), I describe each game at moves 5, 10, 15, 20 and 25, using only what is known at that moment in the game: the moves played so far, the clocks and the ratings. A model trained on these features predicts the winner. I also check how this changes between game modes (bullet, blitz, rapid, classical) and rating levels. Stockfish's evaluation is used as a benchmark. 

## Data
- [Lichess database](https://database.lichess.org), standard rated games from June 2018.
- The first 1,000,000 games of the file are parsed. Only games with an engine evaluation are kept (75,099 games, 7.5%), because the evaluations are needed for the benchmark.
- After cleaning (the four main game modes, decisive games only, the 20 most common openings), 41,163 games are left at move 5 and 27,216 at move 25.

## Approach
1. **Features**, built with `python-chess` from the moves and clock times:
    - material advantage, mobility, center control, development pins, threatened pieces, checks
    - early queen moves, pieces moved twice in the opening
    - clock difference and time used
    - rating difference, game mode, opening
2. **Models:** gradient boosted trees and random forest, compared with two baselines: ratings only, and Stockfish's evaluation.
3. **Evaluation:** 5-fold cross-validation with ROC AUC.
4. **Subsets:** all games, bullet, bullet beginners, beginner/intermediate, advanced/master.

## How to run 
1. Run  ```pip install -r requirements.txt``` in your project folder.
2. Run ```python data_downloader.py``` in your project folder.
**Warning:** the download is about 6 GB and decompresses to about 43 GB. 
3. Run ```python data_parser.py``` in your project folder. (~40 minutes)
5. Open and run `chess-outcome-predictor.ipynb`. The model evaluations can take some time. 

**_NOTE:_** I created the data_downloader.py and data_parser.py scripts to future proof the project, because reading directly from a .pgn file takes a lot of time, and I don't want to do that every time I run the notebook.
