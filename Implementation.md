# 4. Implementation
## Instructions:

### Clone the repository:

**git clone https://github.com/your-username/jeopardy-game.git**

### Navigate to the project directory: 

**cd jeopardy-game**

### Build the project using Maven:

**mvn clean install**


### Run the game:

**mvn exec:java**

## File Format Details:

CSV: Questions are stored in CSV format with columns for Category, Value, Question, Option A, Option B, Option C, Option D, and CorrectAnswer.

JSON: Data is structured as an array of objects, each containing Category, Value, Question, Options, and CorrectAnswer properties.

XML: Each question is stored as an XML <QuestionItem> element, with child elements for Category, Value, QuestionText, Options, and CorrectAnswer.