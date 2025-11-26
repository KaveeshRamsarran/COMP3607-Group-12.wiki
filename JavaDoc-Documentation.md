# API Documentation

## 📚 Complete JavaDoc API Documentation

The complete JavaDoc API documentation for the Jeopardy Game project is hosted on GitHub Pages:

**[🔗 View Live API Documentation](https://KaveeshRamsarran.github.io/COMP3607-Group-12/)**

---

## 📦 Package Overview

### Core Package: `com.comp3607`
Main game logic and application components.

**Key Classes:**
- **[Game](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/Game.html)** - Central game controller managing gameplay flow
- **[Player](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/Player.html)** - Player entity with scoring and turn history
- **[Question](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/Question.html)** - Question entity with validation logic
- **[JeopardyApp](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/JeopardyApp.html)** - Console-based application entry point
- **[JeopardyAppGUI](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/JeopardyAppGUI.html)** - JavaFX GUI application
- **[ProcessLog](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/ProcessLog.html)** - Singleton pattern for event logging
- **[ReportGenerator](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/ReportGenerator.html)** - Multi-format report generation (TXT/PDF/DOCX)
- **[QuestionFactory](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/QuestionFactory.html)** - Factory pattern for creating questions

---

### Package: `com.comp3607.parsers`
File parsing implementations using Strategy and Factory patterns.

**Key Classes:**
- **[FileParser](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/parsers/FileParser.html)** - Parser interface (Strategy pattern)
- **[FileParserFactory](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/parsers/FileParserFactory.html)** - Factory for creating parsers
- **[CSVParser](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/parsers/CSVParser.html)** - CSV file parsing implementation
- **[JSONParser](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/parsers/JSONParser.html)** - JSON file parsing implementation
- **[XMLParser](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/parsers/XMLParser.html)** - XML file parsing implementation

---

### Package: `com.comp3607.strategies`
Category-specific answer validation strategies.

**Key Classes:**
- **[CategoryStrategy](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/strategies/CategoryStrategy.html)** - Strategy interface for validation
- **[VariableStrategy](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/strategies/VariableStrategy.html)** - Variable category validation
- **[ControlStructureStrategy](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/strategies/ControlStructureStrategy.html)** - Control structure validation

---

### Package: `com.comp3607.patterns`
Design pattern examples and implementations.

**Key Classes:**
- **[Singleton](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/patterns/Singleton.html)** - Example Singleton pattern implementation

---

## 🎯 Quick Links

### By Feature
- [Game Management](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/Game.html) - Turn-based gameplay logic
- [File Parsing](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/parsers/package-summary.html) - Load data from CSV/JSON/XML
- [Validation Strategies](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/strategies/package-summary.html) - Answer validation
- [Report Generation](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/ReportGenerator.html) - TXT/PDF/DOCX reports
- [Event Logging](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/ProcessLog.html) - Process mining logs

### Design Patterns
- **Factory Pattern:** [FileParserFactory](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/parsers/FileParserFactory.html), [QuestionFactory](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/QuestionFactory.html)
- **Singleton Pattern:** [ProcessLog](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/ProcessLog.html), [Singleton](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/patterns/Singleton.html)
- **Strategy Pattern:** [CategoryStrategy](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/strategies/CategoryStrategy.html) interface with implementations
- **Template Method:** [FileParser](https://KaveeshRamsarran.github.io/COMP3607-Group-12/com/comp3607/parsers/FileParser.html) interface

---

## 🔍 Browse Documentation

- **[All Packages](https://KaveeshRamsarran.github.io/COMP3607-Group-12/allpackages-index.html)** - Complete package listing
- **[All Classes](https://KaveeshRamsarran.github.io/COMP3607-Group-12/allclasses-index.html)** - Alphabetical class index
- **[Class Hierarchy](https://KaveeshRamsarran.github.io/COMP3607-Group-12/overview-tree.html)** - Inheritance tree view
- **[Index](https://KaveeshRamsarran.github.io/COMP3607-Group-12/index-all.html)** - Complete alphabetical index

---

## 📖 Additional Documentation

For more details about the project architecture:
- **[README](../README.md)** - Project overview and quick start guide
- **[DESIGN_PATTERNS.md](../jeopardyproject/Documentation/DESIGN_PATTERNS.md)** - Detailed design pattern explanations
- **[SOLID_PRINCIPLES.md](../jeopardyproject/Documentation/SOLID_PRINCIPLES.md)** - SOLID principles implementation guide
- **[TESTING_GUIDE.md](../jeopardyproject/Documentation/TESTING_GUIDE.md)** - Testing strategy and coverage

---

## 💻 Generate Documentation Locally

To generate and view the JavaDoc documentation on your local machine:

```bash
# Generate JavaDoc
mvn javadoc:javadoc

# View in browser (Windows)
start docs\index.html

# Or use PowerShell script
.\generate-javadoc.ps1
```

---

## 📝 Copyright

Copyright © 2025 COMP3607 Group 12. All Rights Reserved.

*Last Updated: November 26, 2025*# JAVADOC API Documentation
Located in docs\indexhtml

To view: start docs\index.html
