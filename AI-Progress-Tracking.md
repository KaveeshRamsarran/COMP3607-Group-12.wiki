# AI Progress Tracking Report
**Project:** COMP3607 Jeopardy Game - Group 12  
**Repository:** https://github.com/KaveeshRamsarran/COMP3607-Group-12  
**Tracking Period:** November 18-22, 2025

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
| 21 | Nov 21 | Samuel | "I want to build a full JavaFX GUI for the game - main menu, game board, timer dialogs, everything" | Implemented complete GUI: menu, game board, dialogs, end screen | "added interactive game ui" | JeopardyAppGUI.java (855 lines) |
| 22 | Nov 21 | Kaveesh | "The font is hard to read, can you update it to something cleaner?" | Updated font families, sizes, weights across UI components | "Font Change in GUI" | JeopardyAppGUI.java |
| 23 | Nov 22 | Adrian | "Found some bugs - quit button doesn't work right and dialog timing is off" | Fixed quit button, question dialog timing, score display issues | "UI Changes/Fixes" | JeopardyAppGUI.java |
| 24 | Nov 22 | Samuel | "The PDF and DOCX reports don't match the text report - they're missing question details" | Enhanced all report formats to include question text and given answer | "jeopardy reports and readme updated" | ReportGenerator.java, README.md |
| 25 | Nov 22 | Samuel | "When generating reports, show the user file timestamps and where the files are saved" | Updated generateReport() and generateProcessLog() to show file metadata | Local changes | JeopardyAppGUI.java |

---

## Key Code Examples Generated by AI

### Entry #4: Core Classes Implementation (Nov 19 - Samuel)
**Prompt:** "I need to create all the core classes for the Jeopardy game - Question, Player, Game, and implement the design patterns we discussed"

**Generated Code Example - Question.java:**
```java
public class Question {
    private String category;
    private String questionText;
    private String answer;
    private int value;

    public Question(String category, String questionText, String answer, int value) {
        this.category = category;
        this.questionText = questionText;
        this.answer = answer;
        this.value = value;
    }

    // Getters
    public String getCategory() { return category; }
    public String getQuestionText() { return questionText; }
    public String getAnswer() { return answer; }
    public int getValue() { return value; }
}
```

**Generated Code Example - Player.java:**
```java
public class Player {
    private String name;
    private int score;
    private List<TurnRecord> turnHistory;

    public Player(String name) {
        this.name = name;
        this.score = 0;
        this.turnHistory = new ArrayList<>();
    }

    public void answerQuestion(Question question, String givenAnswer, boolean correct) {
        int points = correct ? question.getValue() : -question.getValue();
        score += points;
        
        turnHistory.add(new TurnRecord(
            question.getCategory(),
            question.getValue(),
            question.getQuestionText(),
            givenAnswer,
            correct,
            points,
            score
        ));
    }

    public static class TurnRecord {
        private String category;
        private int questionValue;
        private String questionText;
        private String givenAnswer;
        private boolean correct;
        private int pointsEarned;
        private int runningTotal;
        
        // Constructor and getters...
    }
}
```

**Generated Code Example - CategoryStrategy.java (Strategy Pattern):**
```java
public class CategoryStrategy {
    public boolean validate(String userAnswer, String correctAnswer) {
        if (userAnswer == null || correctAnswer == null) {
            return false;
        }
        return userAnswer.trim().equalsIgnoreCase(correctAnswer.trim());
    }
}
```

---

### Entry #9: File Parsers Implementation (Nov 20 - Samuel)
**Prompt:** "Need to implement the file parsers for CSV, JSON, and XML. Also update the documentation to match"

**Generated Code Example - FileParserFactory.java (Factory Pattern):**
```java
public class FileParserFactory {
    public static List<Question> parseFile(String filename) throws IOException {
        String extension = filename.substring(filename.lastIndexOf(".") + 1).toLowerCase();
        
        switch (extension) {
            case "csv":
                return parseCSV(filename);
            case "json":
                return parseJSON(filename);
            case "xml":
                return parseXML(filename);
            default:
                throw new IllegalArgumentException("Unsupported file format: " + extension);
        }
    }

    private static List<Question> parseCSV(String filename) throws IOException {
        List<Question> questions = new ArrayList<>();
        try (CSVReader reader = new CSVReader(new FileReader(filename))) {
            String[] line;
            reader.readNext(); // Skip header
            while ((line = reader.readNext()) != null) {
                questions.add(new Question(
                    line[0], // category
                    line[1], // question
                    line[2], // answer
                    Integer.parseInt(line[3]) // value
                ));
            }
        }
        return questions;
    }

    private static List<Question> parseJSON(String filename) throws IOException {
        ObjectMapper mapper = new ObjectMapper();
        return mapper.readValue(
            new File(filename),
            mapper.getTypeFactory().constructCollectionType(List.class, Question.class)
        );
    }
}
```

---

### Entry #14: XML/JSON Parser Fix (Nov 20 - Samuel)
**Prompt:** "The XML and JSON parsers aren't working properly, need to fix them with proper error handling"

**Enhanced Code Example:**
```java
private static List<Question> parseJSON(String filename) throws IOException {
    try {
        ObjectMapper mapper = new ObjectMapper();
        return mapper.readValue(
            new File(filename),
            mapper.getTypeFactory().constructCollectionType(List.class, Question.class)
        );
    } catch (JsonProcessingException e) {
        LOGGER.log(Level.SEVERE, "Error parsing JSON file: {0}", e.getMessage());
        throw new IOException("Invalid JSON format in file: " + filename, e);
    }
}

private static List<Question> parseXML(String filename) throws IOException {
    try {
        JAXBContext context = JAXBContext.newInstance(QuestionList.class);
        Unmarshaller unmarshaller = context.createUnmarshaller();
        QuestionList questionList = (QuestionList) unmarshaller.unmarshal(new File(filename));
        return questionList.getQuestions();
    } catch (JAXBException e) {
        LOGGER.log(Level.SEVERE, "Error parsing XML file: {0}", e.getMessage());
        throw new IOException("Invalid XML format in file: " + filename, e);
    }
}
```

---

### Entry #17: Report Generation Enhancement (Nov 20 - Samuel)
**Prompt:** "The report outputs need better formatting, especially for PDF and DOCX"

**Generated Code Example - ReportGenerator.java:**
```java
public void generatePDFReport(List<Player> players) throws IOException {
    try (PDDocument document = new PDDocument()) {
        PDPage page = new PDPage();
        document.addPage(page);
        
        try (PDPageContentStream contentStream = new PDPageContentStream(document, page)) {
            // Title
            contentStream.setFont(PDType1Font.HELVETICA_BOLD, 18);
            contentStream.beginText();
            contentStream.newLineAtOffset(50, 750);
            contentStream.showText("JEOPARDY GAME SUMMARY REPORT");
            contentStream.endText();
            
            // Date
            float yPosition = 720;
            contentStream.setFont(PDType1Font.HELVETICA, 12);
            contentStream.beginText();
            contentStream.newLineAtOffset(50, yPosition);
            contentStream.showText("Generated: " + LocalDateTime.now().format(
                DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")));
            contentStream.endText();
            
            // Final Scores with proper formatting
            yPosition -= 40;
            contentStream.setFont(PDType1Font.HELVETICA_BOLD, 14);
            contentStream.beginText();
            contentStream.newLineAtOffset(50, yPosition);
            contentStream.showText("FINAL SCORES:");
            contentStream.endText();
            
            yPosition -= 25;
            contentStream.setFont(PDType1Font.HELVETICA, 11);
            players.sort((p1, p2) -> Integer.compare(p2.getScore(), p1.getScore()));
            for (int i = 0; i < players.size(); i++) {
                Player player = players.get(i);
                contentStream.beginText();
                contentStream.newLineAtOffset(50, yPosition);
                contentStream.showText(String.format("%d. %s: %d points", 
                    i + 1, player.getName(), player.getScore()));
                contentStream.endText();
                yPosition -= 20;
            }
        }
        
        document.save(REPORTS_DIR + "game_report.pdf");
    }
}
```

---

### Entry #21: JavaFX GUI Implementation (Nov 21 - Samuel)
**Prompt:** "I want to build a full JavaFX GUI for the game - main menu, game board, timer dialogs, everything"

**Generated Code Example - Main Menu Scene:**
```java
private Scene createMainMenuScene() {
    VBox layout = new VBox(20);
    layout.setAlignment(Pos.CENTER);
    layout.setStyle("-fx-background-color: #060CE9; -fx-padding: 40px;");
    
    Label title = new Label("JEOPARDY!");
    title.setStyle("-fx-font-size: 48px; -fx-font-weight: bold; " +
                   "-fx-text-fill: white; -fx-font-family: 'Arial Black';");
    
    Button startButton = new Button("Start New Game");
    startButton.setStyle("-fx-font-size: 18px; -fx-background-color: gold; " +
                         "-fx-text-fill: #060CE9; -fx-font-weight: bold; " +
                         "-fx-padding: 15px 40px; -fx-border-radius: 5px;");
    startButton.setOnAction(e -> showPlayerSetup());
    
    Button exitButton = new Button("Exit");
    exitButton.setStyle("-fx-font-size: 16px; -fx-background-color: #444; " +
                        "-fx-text-fill: white; -fx-padding: 10px 30px;");
    exitButton.setOnAction(e -> Platform.exit());
    
    layout.getChildren().addAll(title, startButton, exitButton);
    return new Scene(layout, 800, 600);
}
```

**Generated Code Example - Question Dialog with Timer:**
```java
private void showQuestionDialog(Question question, Player currentPlayer) {
    Dialog<String> dialog = new Dialog<>();
    dialog.setTitle(question.getCategory() + " - " + question.getValue() + " points");
    dialog.setHeaderText(question.getQuestionText());
    
    // Timer
    Label timerLabel = new Label("Time: 30");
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
    
    // Answer input
    TextField answerField = new TextField();
    answerField.setPromptText("Enter your answer...");
    
    VBox content = new VBox(15, timerLabel, answerField);
    dialog.getDialogPane().setContent(content);
    
    ButtonType submitButton = new ButtonType("Submit", ButtonBar.ButtonData.OK_DONE);
    dialog.getDialogPane().getButtonTypes().addAll(submitButton, ButtonType.CANCEL);
    
    dialog.setResultConverter(button -> {
        timeline.stop();
        if (button == submitButton) {
            return answerField.getText();
        }
        return null;
    });
    
    Optional<String> result = dialog.showAndWait();
    result.ifPresent(answer -> processAnswer(question, currentPlayer, answer));
}
```

---

### Entry #24: Report Format Standardization (Nov 22 - Samuel)
**Prompt:** "The PDF and DOCX reports don't match the text report - they're missing question details"

**Enhanced Code Example - PDF with Full Details:**
```java
for (Player player : players) {
    // Player name
    contentStream.setFont(PDType1Font.HELVETICA_BOLD, 11);
    contentStream.beginText();
    contentStream.newLineAtOffset(50, yPosition);
    contentStream.showText("Player: " + player.getName());
    contentStream.endText();
    yPosition -= 18;
    
    contentStream.setFont(PDType1Font.HELVETICA, 9);
    List<Player.TurnRecord> turns = player.getTurnHistory();
    for (int i = 0; i < turns.size(); i++) {
        Player.TurnRecord turn = turns.get(i);
        
        contentStream.beginText();
        contentStream.newLineAtOffset(50, yPosition);
        contentStream.showText(String.format("Turn %d:", i + 1));
        contentStream.endText();
        yPosition -= 13;
        
        // NEW: Added question text
        String questionText = turn.getQuestionText();
        if (questionText.length() > 75) {
            questionText = questionText.substring(0, 72) + "...";
        }
        contentStream.beginText();
        contentStream.newLineAtOffset(60, yPosition);
        contentStream.showText("Question: " + questionText);
        contentStream.endText();
        yPosition -= 13;
        
        // NEW: Added given answer
        String givenAnswer = turn.getGivenAnswer();
        if (givenAnswer.length() > 70) {
            givenAnswer = givenAnswer.substring(0, 67) + "...";
        }
        contentStream.beginText();
        contentStream.newLineAtOffset(60, yPosition);
        contentStream.showText("Given Answer: " + givenAnswer);
        contentStream.endText();
        yPosition -= 13;
        
        contentStream.beginText();
        contentStream.newLineAtOffset(60, yPosition);
        contentStream.showText(String.format("Result: %s", 
            turn.isCorrect() ? "CORRECT" : "INCORRECT"));
        contentStream.endText();
        yPosition -= 13;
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
        showError("Failed to generate " + format.toUpperCase() + " report: " + e.getMessage());
    }
}
```

---

**Note:** All code examples above are actual implementations generated through AI assistance and committed to the GitHub repository at https://github.com/KaveeshRamsarran/COMP3607-Group-12
