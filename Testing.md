## Testing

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