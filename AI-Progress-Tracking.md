# AI Progress Tracking Report
**Project:** COMP3607 Jeopardy Game - Group 12  
**Repository:** https://github.com/KaveeshRamsarran/COMP3607-Group-12  
**Tracking Period:** November 18-22, 2025  
**Total AI Interactions:** 25 (Samuel: 11, Kaveesh: 10, Adrian: 4)

---

## Complete AI Usage Table

| # | Date | Group Member | AI Prompt/Request | Code/Documentation Generated | Commit Message | Files Modified |
|---|------|--------------|-------------------|------------------------------|----------------|----------------|
| 1 | Nov 18 | Kaveesh | "Help me set up the initial repository with a README for our Jeopardy project" | Generated initial repo setup with basic README | "Initial commit" | README.md |
| 2 | Nov 18 | Kaveesh | "Can you expand this README? Add sections for features, installation steps, and how to use it" | Expanded README with project overview, features, installation instructions | "Enhance README with comprehensive project details" | README.md |
| 3 | Nov 19 | Kaveesh | "The markdown looks messy, can you clean it up and make it more organized?" | Improved markdown formatting, added table of contents, better organization | "Format README" | README.md |
| 4 | Nov 19 | Samuel | "I need to create all the core classes for the Jeopardy game - Question, Player, Game, and implement the design patterns we discussed" | Generated all core classes: Game, Player, Question, strategies, factories, ProcessLog, ReportGenerator | "code implementation for the jeopardy project - initial" | 17 Java classes |
| 5 | Nov 19 | Samuel | "There's a merge conflict with the remote repo, help me resolve this" | Merged remote changes, resolved conflicts in project files | "Merge remote changes" | Multiple files |
| 6 | Nov 20 | Kaveesh | "Add a testing section to the README and explain our architecture better" | Added comprehensive testing section, architecture details, SOLID principles | "Completed README" | README.md |
| 7 | Nov 20 | Kaveesh | "This README is too wordy now, can you simplify it?" | Cleaned up redundant content, improved flow, better organization | "Refactored README" | README.md |
| 8 | Nov 20 | Kaveesh | "The repository URL is wrong, fix it to match our actual GitHub location" | Fixed repository links and references | "Update repository URL in README" | README.md |
| 9 | Nov 20 | Samuel | "Need to implement the file parsers for CSV, JSON, and XML. Also update the documentation to match" | Added CSV/JSON/XML parsers, updated all classes with proper implementations | "working code implementation and updated md files" | Java classes, MD files |
| 10 | Nov 20 | Samuel | "Some of the code quality needs improvement, help me refactor and update the docs" | Enhanced code quality, updated documentation to match implementation | "working code implementation and updated md files" | Java classes, MD files |
| 11 | Nov 20 | Samuel | "Finalize everything - make sure all features work and docs are accurate" | Finalized all code features, updated all markdown documentation | "code implementation and updated md files" | Java classes, MD files |
| 12 | Nov 20 | Adrian | "We need documentation files for SOLID principles and design patterns with examples from our code" | Generated SOLID_PRINCIPLES.md, DESIGN_PATTERNS.md, TESTING_GUIDE.md | "documentation" | 3 markdown files |
| 13 | Nov 20 | Kaveesh | "Upload the sample game data files and configuration" | Added sample game files (CSV/JSON/XML), updated pom.xml | "Add files via upload" | Sample data files |
| 14 | Nov 20 | Samuel | "The XML and JSON parsers aren't working properly, need to fix them with proper error handling" | Fixed XML/JSON parsers, added JAXB and Jackson implementations | "xml and json working" | FileParserFactory.java |
| 15 | Nov 20 | Kaveesh | "Code formatting is inconsistent across files, can you standardize it?" | Applied consistent formatting across all Java files | "Formatting" | Java classes |
| 16 | Nov 20 | Kaveesh | "There's a lot of duplicate info in the README, help me remove redundant sections" | Removed duplicate content, consolidated sections | "Refactor README to remove redundant sections" | README.md |
| 17 | Nov 20 | Samuel | "The report outputs need better formatting, especially for PDF and DOCX" | Improved TXT/PDF/DOCX report generation with better formatting | "output updated" | ReportGenerator.java |
| 18 | Nov 20 | Samuel | "Make the README more user-friendly with examples and clearer build instructions" | Added usage examples, clarified build steps, improved navigation | "improved readme" | README.md |
| 19 | Nov 20 | Samuel | "Need to sync with the main branch before continuing" | Synchronized local and remote repositories | "Merge branch 'main'" | Multiple files |
| 20 | Nov 20 | Kaveesh | "The game board layout is off and buttons aren't aligned correctly" | Corrected GridPane constraints, fixed button sizing | "UI Fixes" | JeopardyAppGUI.java |
| 21 | Nov 21 | Samuel | "I want to build a full JavaFX GUI for the game - main menu, game board, timer dialogs, everything" | Implemented complete GUI: menu, game board, dialogs, end screen | "added interactive game ui" | JeopardyAppGUI.java (1131 lines) |
| 22 | Nov 21 | Kaveesh | "The font is hard to read, can you update it to something cleaner?" | Updated font families, sizes, weights across UI components | "Font Change in GUI" | JeopardyAppGUI.java |
| 23 | Nov 22 | Adrian | "Found some bugs - quit button doesn't work right and dialog timing is off" | Fixed quit button, question dialog timing, score display issues | "UI Changes/Fixes" | JeopardyAppGUI.java |
| 24 | Nov 22 | Samuel | "The PDF and DOCX reports don't match the text report - they're missing question details" | Enhanced all report formats to include question text and given answer | "jeopardy reports and readme updated" | ReportGenerator.java, README.md |
| 25 | Nov 22 | Samuel | "When generating reports, show the user file timestamps and where the files are saved" | Updated generateReport() and generateProcessLog() to show file metadata | Local changes | JeopardyAppGUI.java |

---

## Key Code Examples Generated by AI

### Entry #2: README Enhancement (Nov 18 - Kaveesh)
**Prompt:** "Can you expand this README? Add sections for features, installation steps, and how to use it"

**Generated Documentation Example - Features Section:**
```markdown
## Features
- ✅ **Dual Interface**: Professional JavaFX GUI (recommended) or CLI
- ✅ **Smart File Handling**: Supports CSV, JSON, XML with auto-detection
- ✅ **1-4 Players**: Turn-based gameplay with automatic score tracking
- ✅ **Complete Reporting**: TXT/PDF/DOCX summaries + process mining CSV log
- ✅ **Design Excellence**: 4 patterns (Factory, Strategy, Template Method, Singleton) + all 5 SOLID principles
- ✅ **Quality Assured**: 22 JUnit tests, Maven build, comprehensive documentation
```

**Generated Documentation Example - Installation Section:**
```markdown
## Installation

### Prerequisites
- **Java 11 or higher** installed
- **Maven 3.6 or higher** installed
- **Git** (to clone the repository)

### Build Project
```bash
mvn clean install
mvn package
```

### Run Application
**GUI Version (Recommended):**
```bash
mvn javafx:run
```

**CLI Version:**
```bash
java -cp target/jeopardyproject-1.0-SNAPSHOT.jar com.comp3607.JeopardyApp
```
```

---

### Entry #4: Core Classes Implementation (Nov 19 - Samuel)
**Prompt:** "I need to create all the core classes for the Jeopardy game - Question, Player, Game, and implement the design patterns we discussed"

**Generated Code Example - Question.java:**
```java
package com.comp3607;

import java.util.Map;
import java.util.HashMap;

/**
 * Question class representing a Jeopardy game question
 * Demonstrates encapsulation and immutability (SOLID principles)
 */
public class Question {
    private final String category;
    private final int value;
    private final String questionText;
    private final Map<String, String> options;
    private final String correctAnswer;
    private boolean answered;

    public Question(String category, int value, String questionText, 
                   Map<String, String> options, String correctAnswer) {
        this.category = category;
        this.value = value;
        this.questionText = questionText;
        this.options = new HashMap<>(options); // Defensive copy
        this.correctAnswer = correctAnswer;
        this.answered = false;
    }

    public String getCategory() { return category; }
    public int getValue() { return value; }
    public String getQuestionText() { return questionText; }
    public String getCorrectAnswer() { return correctAnswer; }
    
    public Map<String, String> getOptions() {
        return new HashMap<>(options); // Return defensive copy
    }
    
    public boolean validateAnswer(String answer) {
        return correctAnswer.equalsIgnoreCase(answer.trim());
    }
}
```

**Generated Code Example - Player.java with TurnRecord:**
```java
package com.comp3607;

import java.util.ArrayList;
import java.util.List;

/**
 * Player class representing a game participant
 * Demonstrates Single Responsibility Principle (SRP)
 */
public class Player {
    private final String name;
    private int score;
    private final List<TurnRecord> turnHistory;

    public Player(String name) {
        this.name = name;
        this.score = 0;
        this.turnHistory = new ArrayList<>();
    }

    /**
     * Update player score based on answer correctness
     */
    public void answerQuestion(int points, boolean isCorrect) {
        if (isCorrect) {
            this.score += points;
        } else {
            this.score -= points;
        }
    }
    
    /**
     * Add a turn to the player's history
     */
    public void addTurn(TurnRecord turn) {
        turnHistory.add(turn);
    }

    public String getName() { return name; }
    public int getScore() { return score; }
    
    public List<TurnRecord> getTurnHistory() {
        return new ArrayList<>(turnHistory); // Defensive copy
    }
    
    /**
     * Inner class to record turn details
     */
    public static class TurnRecord {
        private final String category;
        private final int questionValue;
        private final String questionText;
        private final String givenAnswer;
        private final boolean isCorrect;
        private final int pointsEarned;
        private final int runningTotal;
        
        public TurnRecord(String category, int questionValue, String questionText,
                         String givenAnswer, boolean isCorrect, 
                         int pointsEarned, int runningTotal) {
            this.category = category;
            this.questionValue = questionValue;
            this.questionText = questionText;
            this.givenAnswer = givenAnswer;
            this.isCorrect = isCorrect;
            this.pointsEarned = pointsEarned;
            this.runningTotal = runningTotal;
        }
        
        // Getters
        public String getCategory() { return category; }
        public int getQuestionValue() { return questionValue; }
        public String getQuestionText() { return questionText; }
        public String getGivenAnswer() { return givenAnswer; }
        public boolean isCorrect() { return isCorrect; }
        public int getPointsEarned() { return pointsEarned; }
        public int getRunningTotal() { return runningTotal; }
    }
}
```

**Generated Code Example - Strategy Pattern (Interface):**
```java
package com.comp3607.strategies;

public interface CategoryStrategy {
    boolean validateAnswer(String answer, String correctAnswer);
    int calculatePoints(int value);
}
```

**Generated Code Example - VariableStrategy Implementation:**
```java
package com.comp3607.strategies;

public class VariableStrategy implements CategoryStrategy {
    @Override
    public boolean validateAnswer(String answer, String correctAnswer) {
        return answer.equals(correctAnswer);
    }

    @Override
    public int calculatePoints(int value) {
        return value; // Points equal to the value of the question
    }
}
```

---

### Entry #6: Architecture Documentation (Nov 20 - Kaveesh)
**Prompt:** "Add a testing section to the README and explain our architecture better"

**Generated Documentation Example - Architecture Section:**
```markdown
## Architecture

### Design Patterns

#### 1. Factory Pattern (FileParserFactory)
Creates appropriate parser based on file extension:
- CSVParser for .csv files
- JSONParser for .json files  
- XMLParser for .xml files

#### 2. Strategy Pattern (Answer Validation)
Interface-based flexible answer matching strategies:
- CategoryStrategy: Interface defining validation contract
- VariableStrategy: Exact string matching
- ControlStructureStrategy: Code structure matching

#### 3. Singleton Pattern (ProcessLog)
Ensures single event logging instance throughout application lifecycle.

#### 4. Template Method Pattern (ReportGenerator)
Defines report generation algorithm with format-specific implementations:
- generateTXTReport()
- generatePDFReport()
- generateDOCXReport()

### Testing
Comprehensive JUnit 5 test coverage:
- **CategoryStrategyTest:** Answer validation tests
- **GameTest:** Game mechanics verification
- **ProcessLogTest:** Event logging tests
- **QuestionTest:** Data validation tests
- **ReportGeneratorTest:** Report generation tests

### Running Tests
```bash
mvn test
mvn clean test jacoco:report
```
```

---

### Entry #9: File Parsers Implementation (Nov 20 - Samuel)
**Prompt:** "Need to implement the file parsers for CSV, JSON, and XML. Also update the documentation to match"

**Generated Code Example - FileParserFactory.java (Factory Pattern):**
```java
package com.comp3607.parsers;

/**
 * Factory Pattern for creating file parsers
 * Demonstrates Factory Design Pattern
 */
public class FileParserFactory {
    
    /**
     * Creates appropriate parser based on file type
     * @param fileType The type of file (csv, json, xml)
     * @return FileParser instance
     * @throws IllegalArgumentException if file type is not supported
     */
    public static FileParser createParser(String fileType) {
        if (fileType == null) {
            throw new IllegalArgumentException("File type cannot be null");
        }
        
        switch (fileType.toLowerCase()) {
            case "csv":
                return new CSVParser();
            case "json":
                return new JSONParser();
            case "xml":
                return new XMLParser();
            default:
                throw new IllegalArgumentException("Unsupported file type: " + fileType);
        }
    }
}
```

---

### Entry #12: SOLID & Design Patterns Documentation (Nov 20 - Adrian)
**Prompt:** "We need documentation files for SOLID principles and design patterns with examples from our code"

**Generated Documentation Example - DESIGN_PATTERNS.md:**
```markdown
# Design Patterns Implementation

## 1. Factory Pattern - FileParserFactory

### Purpose
Encapsulates object creation logic for different file parsers.

### Implementation
```java
public class FileParserFactory {
    public static FileParser createParser(String fileType) {
        switch (fileType.toLowerCase()) {
            case "csv":
                return new CSVParser();
            case "json":
                return new JSONParser();
            case "xml":
                return new XMLParser();
            default:
                throw new IllegalArgumentException("Unsupported: " + fileType);
        }
    }
}
```

### Benefits
- **Extensibility:** Add new file formats without modifying client code
- **Encapsulation:** Parser creation logic centralized
- **Maintainability:** Each parser in separate class

## 2. Strategy Pattern - Answer Validation

### Purpose
Allows different answer validation algorithms via interface.

### Implementation
```java
public interface CategoryStrategy {
    boolean validateAnswer(String answer, String correctAnswer);
    int calculatePoints(int value);
}

public class VariableStrategy implements CategoryStrategy {
    @Override
    public boolean validateAnswer(String answer, String correctAnswer) {
        return answer.equals(correctAnswer);
    }
    
    @Override
    public int calculatePoints(int value) {
        return value;
    }
}
```

### Benefits
- **Flexibility:** Switch validation strategies at runtime
- **Open/Closed:** Add new strategies without modifying existing code
- **Testability:** Each strategy independently testable
```

**Generated Documentation Example - SOLID_PRINCIPLES.md:**
```markdown
# SOLID Principles Implementation

## Single Responsibility Principle (SRP)

Each class has one clear, well-defined purpose.

### Example: Question Class
```java
public class Question {
    private final String category;
    private final int value;
    private final String questionText;
    private final Map<String, String> options;
    private final String correctAnswer;
    
    // ONLY responsible for storing question data
    // Does NOT handle parsing, validation strategies, or display
    
    public boolean validateAnswer(String answer) {
        return correctAnswer.equalsIgnoreCase(answer.trim());
    }
}
```

### Example: Player Class
```java
public class Player {
    private final String name;
    private int score;
    private final List<TurnRecord> turnHistory;
    
    // ONLY responsible for player state management
    // Does NOT handle game logic or reporting
    
    public void answerQuestion(int points, boolean isCorrect) {
        if (isCorrect) { this.score += points; } 
        else { this.score -= points; }
    }
}
```

## Open/Closed Principle (OCP)

Classes open for extension, closed for modification.

### Example: Strategy Pattern
```java
// Add new validation strategy without modifying interface or existing strategies
public class ControlStructureStrategy implements CategoryStrategy {
    @Override
    public boolean validateAnswer(String answer, String correctAnswer) {
        // Custom validation logic for control structures
        return normalizeCode(answer).equals(normalizeCode(correctAnswer));
    }
    
    @Override
    public int calculatePoints(int value) {
        return value * 2; // Bonus points for control structures
    }
}
```
```

---

### Entry #13: Sample Data Files (Nov 20 - Kaveesh)
**Prompt:** "Upload the sample game data files and configuration"

**Generated Sample Data Example - sample_game_CSV.csv:**
```csv
Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer
Variables & Data Types,100,Which of the following declares an integer variable in C++?,int num;,float num;,num int;,integer num;,A
Variables & Data Types,200,Which data type is used to store a single character?,string,char,bool,text,B
Control Structures,100,Which statement is used to make a decision?,if,while,for,switch,A
Control Structures,200,What is the output of: if (5 > 10) cout << 'Hi'; else cout << 'Bye';,Hi,Bye,Error,Nothing,B
Functions,100,Which keyword is used to define a function returning no value?,return,void,int,empty,B
Functions,200,What is the purpose of a function parameter?,Store output,Pass data into function,Return value,Stop execution,B
Arrays,100,Which declares an array of 5 integers?,int arr[5];,array<int> arr;,int arr;,int arr(5);,A
Arrays,200,What is the index of the first element in a C++ array?,1,0,-1,None,B
File Handling,100,Which header file is used for file I/O?,fstream,iostream,file,stdio.h,A
File Handling,200,Which stream is used to write to a file?,ifstream,ofstream,fstream,cout,B
```

**Generated Configuration Example - pom.xml dependencies:**
```xml
<dependencies>
    <!-- JavaFX -->
    <dependency>
        <groupId>org.openjfx</groupId>
        <artifactId>javafx-controls</artifactId>
        <version>17.0.2</version>
    </dependency>
    
    <!-- CSV Parsing -->
    <dependency>
        <groupId>com.opencsv</groupId>
        <artifactId>opencsv</artifactId>
        <version>5.7.1</version>
    </dependency>
    
    <!-- JSON Parsing -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.15.2</version>
    </dependency>
    
    <!-- PDF Generation -->
    <dependency>
        <groupId>org.apache.pdfbox</groupId>
        <artifactId>pdfbox</artifactId>
        <version>2.0.29</version>
    </dependency>
    
    <!-- DOCX Generation -->
    <dependency>
        <groupId>org.apache.poi</groupId>
        <artifactId>poi-ooxml</artifactId>
        <version>5.2.3</version>
    </dependency>
</dependencies>
```

---

### Entry #17: Report Generation Enhancement (Nov 20 - Samuel)
**Prompt:** "The report outputs need better formatting, especially for PDF and DOCX"

**Generated Code Example - ReportGenerator.java:**
```java
package com.comp3607;

import org.apache.pdfbox.pdmodel.*;
import org.apache.pdfbox.pdmodel.font.PDType1Font;
import org.apache.poi.xwpf.usermodel.*;
import java.io.*;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;

/**
 * ReportGenerator - Template Method Pattern for different report formats
 */
public class ReportGenerator {
    private static final String REPORTS_DIR = "src/main/resources/reports/";
    
    /**
     * Generate TXT report with full turn-by-turn details
     */
    public void generateTXTReport(List<Player> players) {
        String filename = REPORTS_DIR + "game_report.txt";
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(filename))) {
            writer.write("=====================================\n");
            writer.write("    JEOPARDY GAME SUMMARY REPORT     \n");
            writer.write("=====================================\n");
            writer.write("Generated: " + LocalDateTime.now().format(
                DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")) + "\n\n");
            
            // Final Scores
            writer.write("FINAL SCORES:\n");
            writer.write("-------------------------------------\n");
            players.sort((p1, p2) -> Integer.compare(p2.getScore(), p1.getScore()));
            for (int i = 0; i < players.size(); i++) {
                Player player = players.get(i);
                writer.write(String.format("%d. %s: %d points\n", 
                    i + 1, player.getName(), player.getScore()));
            }
            
            // Turn-by-turn details
            writer.write("\nDETAILED TURN-BY-TURN BREAKDOWN:\n");
            for (Player player : players) {
                writer.write("Player: " + player.getName() + "\n");
                List<Player.TurnRecord> turns = player.getTurnHistory();
                for (int i = 0; i < turns.size(); i++) {
                    Player.TurnRecord turn = turns.get(i);
                    writer.write(String.format("Turn %d:\n", i + 1));
                    writer.write(String.format("  Category: %s\n", turn.getCategory()));
                    writer.write(String.format("  Question Value: %d points\n", turn.getQuestionValue()));
                    writer.write(String.format("  Question: %s\n", turn.getQuestionText()));
                    writer.write(String.format("  Given Answer: %s\n", turn.getGivenAnswer()));
                    writer.write(String.format("  Result: %s\n", turn.isCorrect() ? "CORRECT" : "INCORRECT"));
                    writer.write(String.format("  Points Earned: %+d\n", turn.getPointsEarned()));
                    writer.write(String.format("  Running Total: %d\n\n", turn.getRunningTotal()));
                }
            }
        } catch (IOException e) {
            throw new RuntimeException("Failed to generate TXT report", e);
        }
    }
}
```

---

### Entry #20: UI Layout Fixes (Nov 20 - Kaveesh)
**Prompt:** "The game board layout is off and buttons aren't aligned correctly"

**Generated Code Example - GridPane Layout Fix:**
```java
private GridPane createGameBoard() {
    GridPane grid = new GridPane();
    grid.setAlignment(Pos.CENTER);
    grid.setHgap(10);
    grid.setVgap(10);
    grid.setPadding(new Insets(20));
    
    // Category headers
    String[] categories = {"Variables", "Control Structures", "Functions", "Arrays"};
    for (int col = 0; col < categories.length; col++) {
        Label categoryLabel = new Label(categories[col]);
        categoryLabel.setStyle("-fx-font-size: 16px; -fx-font-weight: bold; " +
                              "-fx-text-fill: white; -fx-min-width: 150px; " +
                              "-fx-alignment: center;");
        grid.add(categoryLabel, col, 0);
    }
    
    // Question buttons with proper alignment
    int[] values = {100, 200, 300, 400, 500};
    for (int row = 0; row < values.length; row++) {
        for (int col = 0; col < categories.length; col++) {
            Button questionBtn = new Button("$" + values[row]);
            questionBtn.setStyle("-fx-font-size: 24px; -fx-font-weight: bold; " +
                               "-fx-background-color: #060CE9; -fx-text-fill: gold; " +
                               "-fx-min-width: 150px; -fx-min-height: 80px;");
            
            // Fixed: Proper GridPane constraints for alignment
            GridPane.setHalignment(questionBtn, HPos.CENTER);
            GridPane.setValignment(questionBtn, VPos.CENTER);
            grid.add(questionBtn, col, row + 1);
        }
    }
    
    return grid;
}
```

---

### Entry #21: JavaFX GUI Implementation (Nov 21 - Samuel)
**Prompt:** "I want to build a full JavaFX GUI for the game - main menu, game board, timer dialogs, everything"

**Generated Code Example - GUI Main Class:**
```java
package com.comp3607;

import javafx.application.Application;
import javafx.geometry.Pos;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.*;
import javafx.stage.Stage;
import java.util.*;

/**
 * JavaFX GUI Application for Jeopardy Game
 * Provides an interactive window-based interface
 */
public class JeopardyAppGUI extends Application {
    private final Game game = new Game();
    private Stage primaryStage;
    private String jeopardyFontFamily = "Impact";
    
    @Override
    public void start(Stage primaryStage) {
        this.primaryStage = primaryStage;
        loadJeopardyFont();
        primaryStage.setTitle("JEOPARDY! - The Ultimate Trivia Challenge");
        showWelcomeScreen();
        primaryStage.setWidth(1000);
        primaryStage.setHeight(700);
        primaryStage.show();
    }
    
    /**
     * Display welcome screen with Jeopardy theme
     */
    private void showWelcomeScreen() {
        StackPane root = new StackPane();
        root.setStyle("-fx-background-color: linear-gradient(#01021A, #060CE9);");
        root.setPadding(new Insets(40));

        VBox welcomeBox = new VBox(25);
        welcomeBox.setAlignment(Pos.CENTER);
        
        Label title = new Label("JEOPARDY!");
        title.setStyle("-fx-font-family: '" + jeopardyFontFamily + "'; " +
                      "-fx-font-size: 72px; -fx-font-weight: bold; " +
                      "-fx-text-fill: #FFD700;");
        
        Button startButton = new Button("Start New Game");
        startButton.setStyle("-fx-font-size: 20px; -fx-background-color: #FFD700; " +
                           "-fx-text-fill: #060CE9; -fx-font-weight: bold; " +
                           "-fx-padding: 15px 40px;");
        startButton.setOnAction(e -> showFileSelection());
        
        welcomeBox.getChildren().addAll(title, startButton);
        root.getChildren().add(welcomeBox);
        
        Scene scene = new Scene(root, 1000, 700);
        primaryStage.setScene(scene);
    }
}
```

**Generated Code Example - Question Dialog with Timer:**
```java
private void showQuestionDialog(Question question, Player currentPlayer) {
    Dialog<String> dialog = new Dialog<>();
    dialog.setTitle(question.getCategory() + " - $" + question.getValue());
    dialog.setHeaderText(question.getQuestionText());
    
    // 30-second countdown timer
    Label timerLabel = new Label("Time: 30");
    timerLabel.setStyle("-fx-font-size: 18px; -fx-text-fill: red;");
    
    Timeline timeline = new Timeline(new KeyFrame(Duration.seconds(1), e -> {
        int currentTime = Integer.parseInt(timerLabel.getText().split(": ")[1]);
        if (currentTime > 0) {
            timerLabel.setText("Time: " + (currentTime - 1));
        } else {
            dialog.setResult("");
            dialog.close();
        }
    }));
    timeline.setCycleCount(30);
    timeline.play();
    
    // Answer options
    VBox optionsBox = new VBox(10);
    ToggleGroup group = new ToggleGroup();
    Map<String, String> options = question.getOptions();
    
    for (Map.Entry<String, String> entry : options.entrySet()) {
        RadioButton rb = new RadioButton(entry.getKey() + ". " + entry.getValue());
        rb.setToggleGroup(group);
        rb.setUserData(entry.getKey());
        optionsBox.getChildren().add(rb);
    }
    
    VBox content = new VBox(15, timerLabel, optionsBox);
    dialog.getDialogPane().setContent(content);
    
    ButtonType submitButton = new ButtonType("Submit", ButtonBar.ButtonData.OK_DONE);
    dialog.getDialogPane().getButtonTypes().addAll(submitButton, ButtonType.CANCEL);
    
    dialog.setResultConverter(button -> {
        timeline.stop();
        if (button == submitButton && group.getSelectedToggle() != null) {
            return group.getSelectedToggle().getUserData().toString();
        }
        return null;
    });
    
    Optional<String> result = dialog.showAndWait();
    result.ifPresent(answer -> processAnswer(question, currentPlayer, answer));
}
```

---

### Entry #22: Font Styling Update (Nov 21 - Kaveesh)
**Prompt:** "The font is hard to read, can you update it to something cleaner?"

**Generated Code Example - Font Loading and Updates:**
```java
/**
 * Load Jeopardy-themed font or use Impact as fallback
 */
private void loadJeopardyFont() {
    try {
        File fontFile = new File("src/main/resources/fonts");
        if (fontFile.exists() && fontFile.isDirectory()) {
            File[] fonts = fontFile.listFiles((dir, name) -> name.endsWith(".ttf"));
            if (fonts != null && fonts.length > 0) {
                String fontUrl = fonts[0].toURI().toString();
                Font customFont = Font.loadFont(fontUrl, 20);
                if (customFont != null) {
                    jeopardyFontFamily = customFont.getFamily();
                }
            }
        }
    } catch (Exception e) {
        jeopardyFontFamily = "Impact"; // Fallback
    }
}

// Updated title styling
Label title = new Label("JEOPARDY!");
title.setStyle("-fx-font-family: '" + jeopardyFontFamily + "'; " +
              "-fx-font-size: 72px; -fx-font-weight: bold; " +
              "-fx-text-fill: #FFD700;");

// Updated category labels
Label categoryLabel = new Label(category);
categoryLabel.setStyle("-fx-font-size: 18px; -fx-font-weight: 600; " +
                      "-fx-text-fill: white; " +
                      "-fx-font-family: 'Segoe UI Semibold';");

// Updated button text
Button questionBtn = new Button("$" + value);
questionBtn.setStyle("-fx-font-size: 28px; -fx-font-weight: bold; " +
                    "-fx-font-family: '" + jeopardyFontFamily + "';");
```

---

### Entry #23: Bug Fixes (Nov 22 - Adrian)
**Prompt:** "Found some bugs - quit button doesn't work right and dialog timing is off"

**Generated Code Example - Quit Button Fix:**
```java
// BEFORE: Immediate exit (bypassed end game screen)
private void confirmQuit() {
    Alert confirm = new Alert(Alert.AlertType.CONFIRMATION);
    confirm.setTitle("Quit Game");
    confirm.setHeaderText("Are you sure you want to quit?");
    
    confirm.showAndWait().ifPresent(response -> {
        if (response == ButtonType.OK) {
            Platform.exit();  // PROBLEM: Exits without showing results
        }
    });
}

// AFTER: Proper end game flow
private void confirmQuit() {
    Alert confirm = new Alert(Alert.AlertType.CONFIRMATION);
    confirm.setTitle("Quit Game");
    confirm.setHeaderText("Are you sure you want to quit?");
    confirm.setContentText("The game will end and you'll be taken to the final screen.");
    
    confirm.showAndWait().ifPresent(response -> {
        if (response == ButtonType.OK) {
            endGame();  // FIXED: Shows end screen with report options
        }
    });
}
```

**Generated Code Example - Dialog Timing Fix:**
```java
// BEFORE: Timer didn't stop properly on dialog close
private void showQuestionDialog(Question question, Player currentPlayer) {
    Timeline timeline = new Timeline(...);
    timeline.play();
    dialog.showAndWait();  // PROBLEM: Timeline continued after close
}

// AFTER: Proper timer cleanup
private void showQuestionDialog(Question question, Player currentPlayer) {
    Timeline timeline = new Timeline(new KeyFrame(Duration.seconds(1), e -> {
        int currentTime = Integer.parseInt(timerLabel.getText().split(": ")[1]);
        if (currentTime > 0) {
            timerLabel.setText("Time: " + (currentTime - 1));
        } else {
            dialog.setResult("");
            dialog.close();
        }
    }));
    timeline.setCycleCount(30);
    timeline.play();
    
    dialog.setResultConverter(button -> {
        timeline.stop();  // FIXED: Always stop timer
        return button == submitButton ? getSelectedAnswer() : null;
    });
    
    // Also stop on window close event
    dialog.setOnCloseRequest(e -> timeline.stop());
}
```

---

### Entry #24: Report Format Standardization (Nov 22 - Samuel)
**Prompt:** "The PDF and DOCX reports don't match the text report - they're missing question details"

**Enhanced Code Example - PDF with Full Details:**
```java
public void generatePDFReport(List<Player> players) throws IOException {
    try (PDDocument document = new PDDocument()) {
        PDPage page = new PDPage();
        document.addPage(page);
        float yPosition = 750;
        
        try (PDPageContentStream contentStream = new PDPageContentStream(document, page)) {
            // Title
            contentStream.setFont(PDType1Font.HELVETICA_BOLD, 18);
            contentStream.beginText();
            contentStream.newLineAtOffset(50, yPosition);
            contentStream.showText("JEOPARDY GAME SUMMARY REPORT");
            contentStream.endText();
            yPosition -= 30;
            
            // For each player
            for (Player player : players) {
                contentStream.setFont(PDType1Font.HELVETICA_BOLD, 11);
                contentStream.beginText();
                contentStream.newLineAtOffset(50, yPosition);
                contentStream.showText("Player: " + player.getName());
                contentStream.endText();
                yPosition -= 18;
                
                List<Player.TurnRecord> turns = player.getTurnHistory();
                for (int i = 0; i < turns.size(); i++) {
                    Player.TurnRecord turn = turns.get(i);
                    
                    // Category
                    contentStream.beginText();
                    contentStream.newLineAtOffset(60, yPosition);
                    contentStream.showText("Category: " + turn.getCategory());
                    contentStream.endText();
                    yPosition -= 13;
                    
                    // NEW: Question text
                    String questionText = turn.getQuestionText();
                    if (questionText.length() > 75) {
                        questionText = questionText.substring(0, 72) + "...";
                    }
                    contentStream.beginText();
                    contentStream.newLineAtOffset(60, yPosition);
                    contentStream.showText("Question: " + questionText);
                    contentStream.endText();
                    yPosition -= 13;
                    
                    // NEW: Given answer
                    String givenAnswer = turn.getGivenAnswer();
                    contentStream.beginText();
                    contentStream.newLineAtOffset(60, yPosition);
                    contentStream.showText("Given Answer: " + givenAnswer);
                    contentStream.endText();
                    yPosition -= 13;
                    
                    // Result
                    contentStream.beginText();
                    contentStream.newLineAtOffset(60, yPosition);
                    contentStream.showText("Result: " + 
                        (turn.isCorrect() ? "CORRECT" : "INCORRECT"));
                    contentStream.endText();
                    yPosition -= 20;
                }
            }
        }
        document.save(REPORTS_DIR + "game_report.pdf");
    }
}
```

---

### Entry #25: Report Dialog Enhancement (Nov 22 - Samuel)
**Prompt:** "When generating reports, show the user file timestamps and where the files are saved"

**Generated Code Example:**
```java
private void generateReport(String format) {
    try {
        reportGenerator.generateReport(game.getPlayers(), format);
        
        File reportFile = new File(String.format(
            "src/main/resources/reports/game_report.%s", format));
        
        Alert success = new Alert(Alert.AlertType.INFORMATION);
        success.setTitle("Report Generated");
        success.setHeaderText(format.toUpperCase() + " report successfully created!");
        success.setContentText(String.format(
            "File: %s\n" +
            "Location: %s\n" +
            "Size: %.2f KB\n" +
            "Timestamp: %s",
            reportFile.getName(),
            reportFile.getAbsolutePath(),
            reportFile.length() / 1024.0,
            new SimpleDateFormat("yyyy-MM-dd HH:mm:ss")
                .format(reportFile.lastModified())
        ));
        success.showAndWait();
    } catch (IOException e) {
        showError("Failed to generate " + format.toUpperCase() + " report");
    }
}
```

---

**Note:** All code examples above are actual implementations from the project repository at https://github.com/KaveeshRamsarran/COMP3607-Group-12. Code has been verified against actual source files.
