# Chess Tracker for Android

Configured for Chess.com username **caesar_0202**. The widget tracks all standard Chess.com time classes (Bullet, Blitz, Rapid and Daily) and analyses the account holder's moves only.

## What is implemented

- Android launcher app and resizable home-screen widget.
- Automatic Chess.com public archive sync every six hours, plus a manual sync button.
- Seven-day rolling game list and daily / seven-day W-L-D totals.
- PGN replay with chesslib; the player's colour is determined from the PGN headers.
- Per-move lookups against the official Lichess Cloud Evaluation API. The API returns cached position evaluations only; it is not a live engine service and some positions will have no result.
- A local material-based fallback that can flag obvious material losses on the opponent's immediate reply. These are estimates, not engine judgements.
- Move labels: brilliant / great / mistake / blunder. Brilliant requires a top-PV move, a very small evaluation loss and a material sacrifice detected on the reply. Great uses low evaluation loss or a match with the top cloud PV. Mistake and blunder use 1.00 and 3.00 pawn evaluation-loss thresholds respectively.
- Accuracy is calculated from the cloud-evaluated moves using an approximate centipawn-loss conversion. If no cloud-evaluated moves are available, the widget falls back to Chess.com's published per-game accuracy when the archive provides it.
- GitHub Actions workflow to build a debug APK after the project is pushed to a GitHub repository.

## Important limitations

Lichess Cloud Eval is a cache of previously analysed positions, not an engine that analyses arbitrary positions on demand. Its official API documentation says it is intended for occasional position lookups and returns 404 when a position is not in its database. The fallback only detects clear material changes; it cannot reliably identify positional mistakes, tactics, brilliant moves or full engine accuracy. Therefore the app distinguishes engine-evaluated moves from fallback estimates, and its accuracy is an estimate rather than Chess.com's official game-analysis score.

Only standard chess games with readable PGN headers are analysed. Chess960 and other variants are skipped. The game summary still includes the game result and time class.

## Build the APK

Open this folder in Android Studio with JDK 17 and Android SDK 35, sync Gradle, then choose **Build > Build APK(s)**. Or push the project to GitHub and run the included **Build Android APK** workflow; download the `chess-tracker-debug-apk` artifact.

The current execution environment does not include the Android SDK or Gradle, so an APK has not been built or device-tested here.

## Data sources and libraries

- Chess.com Public API: https://support.chess.com/en/articles/9650547-what-is-the-pubapi-and-how-do-i-use-it
- Lichess Cloud Evaluation API: https://lichess.org/api#tag/analysis/GET/api/cloud-eval
- chesslib (Apache-2.0): https://github.com/bhlangonijr/chesslib

This is an independent personal project and is not affiliated with Chess.com or Lichess.
