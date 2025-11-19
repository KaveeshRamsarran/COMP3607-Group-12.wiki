# 2. Design
## Design Patterns:

We have used three key design patterns in the development of this project:

### Factory Pattern:

Used for creating different types of questions (e.g., multiple-choice, true/false) based on the data loaded from various file formats (CSV, JSON, XML).

Justification: It helps in abstracting the logic of question creation, making the system extensible to support additional question types in the future without altering existing code.

### Observer Pattern:

Applied for dynamically updating player scores based on game actions. The ScoreManager class observes changes in the game's state and updates the score accordingly.

Justification: This pattern ensures that multiple parts of the application are notified and updated when scores change, promoting loose coupling between the gameplay and score management.

### Strategy Pattern:

Used for different question evaluation strategies. Depending on the type of question, the evaluation strategy is dynamically selected.

Justification: The Strategy pattern makes the game flexible to accommodate changes in the way questions are evaluated without modifying the core game logic.

## SOLID Principles:

### Single Responsibility Principle (SRP):

Classes are responsible for only one functionality. For example, the GameController handles the game flow, while FileLoader is only responsible for loading game data from the file.

### Open/Closed Principle (OCP):

The system is open for extension but closed for modification. New features like additional question types or new file formats can be added without altering existing code.

### Liskov Substitution Principle (LSP):

Derived classes (e.g., specific types of questions) can be substituted for their base class (Question) without affecting the functionality.

### Interface Segregation Principle (ISP):

The system defines small, specific interfaces. For instance, the Scorable interface is implemented by all classes that need to manage scores, ensuring only relevant methods are exposed to each class.

### Dependency Inversion Principle (DIP):

High-level modules (like GameController) depend on abstractions (interfaces) like QuestionLoader rather than concrete implementations (CSVLoader, JSONLoader), making it easier to switch between different data formats without affecting the main logic.