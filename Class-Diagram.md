# 3. Class Diagram
## Description:
The class diagram illustrates the structure of the application, showing how classes like GameController, Player, Question, ScoreManager, and FileLoader interact. Key relationships such as inheritance, associations, and dependencies are depicted, highlighting the design patterns implemented in the system.
<img width="4778" height="650" alt="Untitled diagram-2025-11-19-210427" src="https://github.com/user-attachments/assets/f821aeec-d6bd-4190-850d-28dd9e64fe6e" />
## Explanation of the Diagram:

GameController: The central class that handles the game flow, controls turns, updates scores, and generates reports/logs.

Player: Represents each player with attributes like playerID, playerName, and score, and methods for selecting categories and answering questions.

Question: Contains attributes like category, value, questionText, and methods to evaluate answers and check correctness.

FileLoader: Responsible for loading game data from CSV, JSON, or XML files.

ScoreManager: Manages the score updates for players during the game.

ReportGenerator: Generates a game summary report at the end of the session.

ProcessMiningLogger: Logs every event during gameplay for process mining analysis.

## Key Relationships:

GameController controls the flow and interaction between Player, Question, ScoreManager, ReportGenerator, and ProcessMiningLogger.

Player interacts with Question to select and answer them, and ScoreManager to update and retrieve scores.

FileLoader loads question data into the game from different file formats.

ProcessMiningLogger logs every event and interaction in the game.