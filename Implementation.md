# 4. Implementation
## Building the Project

### Prerequisites
- Java 11 or higher
- Maven 3.6 or higher

### Build Commands
```bash
# Clean and compile
mvn clean compile

# Run tests
mvn test

# Package application
mvn package

# Run the application
mvn exec:java -Dexec.mainClass="com.comp3607.JeopardyApp"
```

## Running the Game

### Option 1: Using Maven
```bash
mvn exec:java -Dexec.mainClass="com.comp3607.JeopardyApp"
```

### Option 2: Using Java directly
```bash
# From project root
java -cp target/classes com.comp3607.JeopardyApp
```

### Option 3: From IDE
Run the `JeopardyApp.java` main method

## Installation & Setup

Clone the repository:

git clone https://github.com/your-username/jeopardy-game.git


Navigate to the project directory:

cd jeopardy-game


Build the project using Maven:

mvn clean install


Run the game:

mvn exec:java

## Usage

Follow the on-screen prompts to select the number of players, load the game data, and begin playing.

Players take turns selecting categories and answering questions.

At the end of the game, a summary report is generated, and a process mining log is saved.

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