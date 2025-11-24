# 4. Implementation
## Quick Start Guide

### Prerequisites
Before running the game, ensure you have:
- **Java 11 or higher** installed ([Download Java](https://www.oracle.com/java/technologies/javase-downloads.html))
- **Maven 3.6 or higher** installed ([Download Maven](https://maven.apache.org/download.cgi))
- **Git** (to clone the repository)

### Verify Installation
```bash
# Check Java version
java -version
# Should show: java version "11.x.x" or higher

# Check Maven version
mvn -version
# Should show: Apache Maven 3.6.x or higher
```

## Setup Instructions

### Step 1: Clone the Repository
```bash
git clone https://github.com/KaveeshRamsarran/COMP3607-Group-12.git
cd COMP3607-Group-12/jeopardyproject
```

### Step 2: Build the Project
```bash
# Clean any previous builds and compile
mvn clean compile

# Run all tests to verify setup
mvn test

# Package the application
mvn package
```

Expected output:
```
[INFO] BUILD SUCCESS
[INFO] Tests run: 22, Failures: 0, Errors: 0, Skipped: 0
```

### Step 3: Run the Application

**Option 1: Using Maven (Recommended)**
```bash
# Windows PowerShell
mvn exec:java '-Dexec.mainClass=com.comp3607.JeopardyApp'
mvn javafx:run

# Linux/Mac/Git Bash
mvn exec:java -Dexec.mainClass="com.comp3607.JeopardyApp"
```

**Option 2: Using IDE**
- Open the project in IntelliJ IDEA, Eclipse, or VS Code
- Navigate to `src/main/java/com/comp3607/JeopardyApp.java`
- Right-click and select "Run JeopardyApp.main()"

## Game File Formats

### CSV Format
```csv
Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer
Variables,100,What is an int?,A type,A variable,A function,A class,A
```

### JSON Format
```json
{
  "questions": [
    {
      "category": "Variables",
      "value": 100,
      "question": "What is an int?",
      "options": {
        "A": "A type",
        "B": "A variable",
        "C": "A function",
        "D": "A class"
      },
      "correctAnswer": "A"
    }
  ]
}
```

### XML Format
```xml
<?xml version="1.0" encoding="UTF-8"?>
<questions>
    <question>
        <category>Variables</category>
        <value>100</value>
        <questionText>What is an int?</questionText>
        <options>
            <A>A type</A>
            <B>A variable</B>
            <C>A function</C>
            <D>A class</D>
        </options>
        <correctAnswer>A</correctAnswer>
    </question>
</questions>
```

## Process Mining Log Format

The application generates a CSV log file with the following columns:
- **Case_ID**: Unique game session identifier
- **Player_ID**: Player identifier
- **Activity**: Action performed (e.g., "Start Game", "Select Category", "Answer Question")
- **Timestamp**: ISO timestamp of the event
- **Category**: Question category (if applicable)
- **Question_Value**: Point value of question (if applicable)
- **Answer_Given**: Player's answer (if applicable)
- **Result**: "Correct" or "Incorrect" (if applicable)
- **Score_After_Play**: Player's score after the action

## Generated Reports

### Summary Report Contents
1. **Final Scores**: Ranked list of players with scores
2. **Turn-by-Turn Breakdown**: For each player:
   - Turn number
   - Category selected
   - Question value
   - Question text
   - Given answer
   - Result (Correct/Incorrect)
   - Points earned
   - Running total

Reports are generated in the `src/main/resources/reports/` directory.

## Complete Game Walkthrough

### Starting the Game

When you run the application, you'll see:
```
=======================================
  WELCOME TO JEOPARDY GAME!
=======================================

Enter the path to the questions file:
```

### Step-by-Step Gameplay

#### 1️⃣ Load Game Data

**Sample Files Provided:**
- **CSV**: `src/main/resources/data/sample_game_CSV.csv`
- **JSON**: `src/main/resources/data/sample_game_JSON.json`
- **XML**: `src/main/resources/data/sample_game_XML.xml`

**Input:**
```
src/main/resources/data/sample_game_JSON.json
```

**Output:**
```
Questions loaded successfully!
Available categories: [Variables, Control Structures]
```

#### 2️⃣ Select Number of Players

**Prompt:**
```
Enter the number of players (1-4):
```

**Input:** Enter a number between 1 and 4
```
2
```

#### 3️⃣ Enter Player Names

**Prompt:**
```
Enter name for Player 1:
```

**Example:**
```
Enter name for Player 1: Alice
Player Alice added successfully!

Enter name for Player 2: Bob
Player Bob added successfully!
```

#### 4️⃣ Playing Turns

**Turn Display:**
```
========================================
Turn 1 - Player: Alice (Score: 0)
========================================

Available categories:
1. Variables
2. Control Structures

Enter category:
```

**Select Category:**
```
Variables
```

**Select Question Value:**
```
Available values for Variables: [100, 200, 300]
Enter question value:
200
```

**Question Display:**
```
Question (200 points):
What is a variable in programming?

A. A type of loop
B. A storage location with a name
C. A function
D. A class

Enter your answer (A, B, C, or D):
```

**Answer:**
```
B
```

**Result:**
```
✅ Correct! You earned 200 points.
Current score: 200
```

**Or if incorrect:**
```
❌ Incorrect! You lost 200 points.
The correct answer was: B
Current score: -200
```

#### 5️⃣ Continue Playing

The game continues with each player taking turns until all questions are answered or players choose to exit.

#### 6️⃣ Generate Reports

**After gameplay:**
```
Would you like to generate a summary report? (yes/no):
yes

Select report format (txt/pdf/docx):
pdf

Report generated: src/main/resources/reports/game_report.pdf
```

#### 7️⃣ Generate Process Mining Log

```
Would you like to generate the process mining log? (yes/no):
yes

Process mining log generated: src/main/resources/reports/game_event_log.csv
```

#### 8️⃣ Exit Game

```
Would you like to play another round? (yes/no):
no

Thank you for playing! Final Scores:
1. Alice - 600 points
2. Bob - 400 points
```

## Sample Gameplay Session

```
=======================================
  WELCOME TO JEOPARDY GAME!
=======================================

Enter the path to the questions file:
> src/main/resources/data/sample_game_JSON.json
✓ Questions loaded successfully!
✓ Available categories: [Variables, Control Structures]

Enter the number of players (1-4):
> 2

Enter name for Player 1: Alice
✓ Player Alice added successfully!

Enter name for Player 2: Bob
✓ Player Bob added successfully!

========================================
Turn 1 - Player: Alice (Score: 0)
========================================

Available categories:
1. Variables
2. Control Structures

Enter category: Variables

Available values for Variables: [100, 200, 300]
Enter question value: 200

Question (200 points):
What is a variable in programming?

A. A type of loop
B. A storage location with a name
C. A function
D. A class

Enter your answer (A, B, C, or D): B
✅ Correct! You earned 200 points.
Current score: 200

========================================
Turn 2 - Player: Bob (Score: 0)
========================================
[Game continues...]
```

## Technologies Used
- **Java 11**
- **Maven** (build automation)
- **JUnit 5** (testing)
- **OpenCSV** (CSV parsing)
- **Jackson** (JSON parsing)
- **JAXB** (XML parsing)
- **Apache PDFBox** (PDF report generation)
- **Apache POI** (DOCX report generation)

## Understanding the Output

### Generated Files

After playing a game, you'll find these files:

**1. Summary Report** (`src/main/resources/reports/`)
- `game_report.txt` - Plain text format
- `game_report.pdf` - PDF format
- `game_report.docx` - Microsoft Word format

**Report Contents:**
```
=== JEOPARDY GAME SUMMARY REPORT ===
Generated: 2025-11-20 15:30:45

FINAL SCORES (Ranked):
1. Alice - 600 points
2. Bob - 400 points

PLAYER DETAILS:

Player: Alice (Final Score: 600)
--------------------------------------------------
Turn 1: Variables - 200 points
  Q: What is a variable in programming?
  A: B (Correct)
  Points: +200 | Total: 200

Turn 2: Control Structures - 300 points
  Q: What is a for loop?
  A: C (Correct)
  Points: +300 | Total: 500
[... more turns ...]
```

**2. Process Mining Event Log** (`src/main/resources/reports/game_event_log.csv`)

CSV format with columns:
```csv
Case_ID,Player_ID,Activity,Timestamp,Category,Question_Value,Answer_Given,Result,Score_After_Play
GAME_001,PLAYER_001,Start Game,2025-11-20T15:30:00,,,,,0
GAME_001,PLAYER_001,Load File,2025-11-20T15:30:05,,,,,0
GAME_001,PLAYER_001,Select Player Count,2025-11-20T15:30:10,,,,,0
GAME_001,PLAYER_001,Enter Player Name,2025-11-20T15:30:15,,,,,0
GAME_001,PLAYER_001,Select Category,2025-11-20T15:30:20,Variables,,,0
GAME_001,PLAYER_001,Select Question,2025-11-20T15:30:25,Variables,200,,0
GAME_001,PLAYER_001,Answer Question,2025-11-20T15:30:30,Variables,200,B,Correct,200
```

## 🔧 Troubleshooting

### Common Issues

**Issue 1: "java: error: release version 11 not supported"**
```bash
# Solution: Install Java 11 or higher
# Check your Java version
java -version
```

**Issue 2: "mvn: command not found"**
```bash
# Solution: Install Maven or add to PATH
# Windows: Add Maven bin folder to PATH environment variable
# Linux/Mac: export PATH=$PATH:/path/to/maven/bin
```

**Issue 3: "BUILD FAILURE" during mvn test**
```bash
# Solution: Clean and rebuild
mvn clean install -U
```

**Issue 4: File not found when loading questions**
```bash
# Solution: Use absolute or relative path
# Absolute: C:/Users/YourName/COMP3607-Group-12/jeopardyproject/src/main/resources/data/sample_game_JSON.json
# Relative: src/main/resources/data/sample_game_JSON.json
```

**Issue 5: "NoClassDefFoundError" when running**
```bash
# Solution: Use Maven to run (includes all dependencies)
mvn exec:java '-Dexec.mainClass=com.comp3607.JeopardyApp'
```