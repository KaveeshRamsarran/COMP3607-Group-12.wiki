# 4. Implementation
## Instructions:

### Clone the repository:

_**git clone https://github.com/your-username/jeopardy-game.git**_

### Navigate to the project directory: 

_**cd jeopardy-game**_

### Build the project using Maven:

_**mvn clean install**_


### Run the game:

_**mvn exec:java**_

## File Format Details:

CSV: Questions are stored in CSV format with columns for Category, Value, Question, Option A, Option B, Option C, Option D, and CorrectAnswer.

JSON: Data is structured as an array of objects, each containing Category, Value, Question, Options, and CorrectAnswer properties.

XML: Each question is stored as an XML <QuestionItem> element, with child elements for Category, Value, QuestionText, Options, and CorrectAnswer.