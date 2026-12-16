# Text to SQL LLM Application

[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/ujjwalsingh03/end-to-end-text-to-sql-llm-application?utm_source=readme&utm_medium=badge)

## 1. Project Overview

The **Text to SQL LLM Application** converts natural language questions into SQL queries using Google's Gemini AI model. It executes the generated SQL queries on an SQLite database and displays the results through an interactive Streamlit web application.

## 2. Project Workflow

1. User enters a question in natural language.
2. The application sends the question and prompt instructions to the Gemini API.
3. Gemini generates the corresponding SQL query.
4. The SQL query is executed on the SQLite database.
5. The query results are displayed in the Streamlit application.

## 3. Project Architecture

The following architecture illustrates the interaction between the user, Streamlit application, Gemini API, SQL executor, and SQLite database.

```mermaid
flowchart TD

subgraph group_app["Question App"]
  node_ui["Streamlit UI<br/>[app.py]"]
  node_workflow["Query workflow<br/>[app.py]"]
end

subgraph group_data["Student Data"]
  node_executor["SQL executor<br/>[app.py]"]
  node_initializer["Database setup<br/>[Sql.py]"]
  node_studentdb[("Student database<br/>[student.db]")]
end

node_user(("User"))
node_gemini["Gemini API"]

node_user -->|"enters question"| node_ui
node_ui -->|"submits question"| node_workflow
node_workflow -->|"requests SQL"| node_gemini
node_workflow -->|"executes SQL"| node_executor
node_executor -->|"queries records"| node_studentdb
node_initializer -->|"creates and seeds"| node_studentdb
node_workflow -->|"displays rows"| node_ui
```

## 4. Technologies Used

- **Python** – Application development and database operations.
- **Google Gemini API** – Natural language to SQL generation.
- **SQLite** – Database storage and query execution.
- **Streamlit** – Interactive web application interface.
- **SQL** – Database queries and data retrieval.
- **Python-dotenv** – Environment variable management.

## 5. Project Structure

```text
End-To-End-Text-To-SQL-LLM-Application/
│
├── app.py              # Streamlit application and Gemini integration
├── Sql.py              # SQLite database creation and sample records
├── student.db          # SQLite database
├── requirements.txt    # Python dependencies
├── .env                # API key (not uploaded to GitHub)
├── .gitignore          # Files excluded from Git
└── README.md           # Project documentation
```

## 6. Setup and Installation

### Step 1: Clone the repository

```bash
git clone https://github.com/UjjwalSingh03/End-To-End-Text-To-SQL-LLM-Application.git
```

### Step 2: Navigate to the project directory

```bash
cd End-To-End-Text-To-SQL-LLM-Application
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure the Google API key

Create a `.env` file in the project directory:

```env
GOOGLE_API_KEY=your_google_api_key
```

Replace the placeholder with your own Google Gemini API key. Never upload this file to GitHub.

### Step 5: Create the SQLite database

```bash
python Sql.py
```

### Step 6: Run the Streamlit application

```bash
streamlit run app.py
```

## 7. Features

- Converts natural language questions into SQL queries.
- Integrates Google's Gemini AI model.
- Executes SQL queries on an SQLite database.
- Retrieves student records from the database.
- Displays query results through a Streamlit interface.
- Supports natural language-based database interaction.

## 8. Author

**Ujjwal Singh**

GitHub: [UjjwalSingh03](https://github.com/UjjwalSingh03)

Repository: [End-To-End-Text-To-SQL-LLM-Application](https://github.com/UjjwalSingh03/End-To-End-Text-To-SQL-LLM-Application)

---

If you find this project useful, consider giving the repository a ⭐ on GitHub!
