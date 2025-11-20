## 🧪 Testing

### Run All Tests
```bash
mvn test
```

### Test Coverage Includes:
- ✅ Game logic (starting, loading, playing)
- ✅ File parsing (CSV, JSON, XML formats)
- ✅ Player management (adding, scoring)
- ✅ Question management (selection, validation)
- ✅ Report generation (TXT, PDF, DOCX)
- ✅ Process logging (event tracking)
- ✅ Strategy pattern (category-specific validation)

### Sample Test Output
```
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.comp3607.GameTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
[INFO] Running com.comp3607.CategoryStrategyTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] Running com.comp3607.ProcessLogTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] Running com.comp3607.QuestionTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
[INFO] Running com.comp3607.ReportGeneratorTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] Results:
[INFO] Tests run: 22, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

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

## Testing

### Run All Tests
```bash
mvn test
```

### Test Coverage
- Game logic testing
- File parsing (CSV, JSON, XML)
- Player scoring
- Report generation
- Process logging
- Strategy pattern implementation

## 📝 Creating Custom Question Files

### CSV Format Example
Create a file `my_questions.csv`:
```csv
Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer
Variables,100,What is an int?,A type,A variable,A function,A class,A
Variables,200,What is a String?,Text data,Number data,Boolean data,Array data,A
Control Structures,100,What is a loop?,Iteration,Variable,Function,Class,A
Control Structures,200,What is if-else?,Conditional,Loop,Function,Variable,A
```

### JSON Format Example
Create a file `my_questions.json`:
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
    },
    {
      "category": "Control Structures",
      "value": 200,
      "question": "What is a loop?",
      "options": {
        "A": "Iteration",
        "B": "Variable",
        "C": "Function",
        "D": "Class"
      },
      "correctAnswer": "A"
    }
  ]
}
```

### XML Format Example
Create a file `my_questions.xml`:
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
    <question>
        <category>Control Structures</category>
        <value>200</value>
        <questionText>What is a loop?</questionText>
        <options>
            <A>Iteration</A>
            <B>Variable</B>
            <C>Function</C>
            <D>Class</D>
        </options>
        <correctAnswer>A</correctAnswer>
    </question>
</questions>
```

**Then load it in the game:**
```
Enter the path to the questions file:
src/main/resources/data/my_questions.json
```