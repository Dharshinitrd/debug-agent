# 🤖 AI Debugging Agent

\<p align="center">   \<img src="images/ai-debugging-agent.png" alt="AI Debugging Agent" width="900"> \</p>

\<p align="center">   \<b>An AI-powered debugging assistant that helps developers identify errors, understand their causes, and generate corrected code.\</b> \</p>

\<p align="center">   \<a href="[https://debug-agent-6.onrender.com/](https://debug-agent-6.onrender.com/)">🚀 Live Demo\</a> |   \<a href="[https://github.com/Dharshinitrd/debug-agent](https://github.com/Dharshinitrd/debug-agent)">💻 GitHub Repository\</a> \</p>

---

## 📌 1. Project Overview

**AI Debugging Agent** is a full-stack AI-powered web application designed to simplify the software debugging process using Artificial Intelligence and Large Language Models (LLMs).

Debugging is an important part of software development. Developers often spend considerable time identifying programming errors, understanding error messages, and finding appropriate solutions.

This project provides an intelligent debugging assistant where users can enter their source code or error messages and receive AI-generated debugging suggestions.

The application uses **Python and FastAPI** for backend development and **Gemini 2.5 Flash** for AI-powered code analysis through the Gemini REST API.

The AI analyzes the submitted input, identifies possible errors, generates corrected code, explains the issues in simple language, and provides step-by-step suggestions to resolve them.

## 🚀 2. Live Demo

Try the deployed application:

[**https://debug-agent-6.onrender.com/**](https://debug-agent-6.onrender.com/)

## 🎯 3. Project Objectives

- Automate the initial code debugging process.
- Identify possible programming errors.
- Generate corrected code using AI.
- Explain programming errors in simple language.
- Provide step-by-step debugging suggestions.
- Help beginner developers understand coding mistakes.
- Reduce manual debugging effort.
- Improve programming knowledge and problem-solving skills.

## ✨ 4. Key Features

### 4.1 AI-Powered Error Analysis

Analyzes submitted source code or error messages using an AI language model to identify possible programming issues.

### 4.2 Automatic Code Correction

Generates a possible corrected version of the submitted code based on the detected errors.

### 4.3 Error Explanation

Provides simple explanations about what went wrong and why the error may have occurred.

### 4.4 Step-by-Step Fix Suggestions

Provides recommended steps to help developers resolve programming errors.

### 4.5 Code Improvement Suggestions

Offers recommendations to improve code quality and avoid similar mistakes in the future.

### 4.6 User-Friendly Interface

Provides a simple interface where users can submit their code and view AI-generated debugging results.

## 🛠️ 5. Technologies Used

| Technology       | Purpose                                 |
| ---------------- | --------------------------------------- |
| Python           | Backend programming                     |
| FastAPI          | Backend API development                 |
| Gemini 2.5 Flash | AI-powered code analysis and correction |
| Gemini REST API  | Communication with the AI model         |
| JSON             | Structured data exchange                |
| Render           | Application deployment                  |
| Git              | Version control                         |
| GitHub           | Source code management                  |

## 🏗️ 6. System Architecture

The application follows a full-stack architecture consisting of three main components:

**1. Frontend**

- Accepts source code or error messages from users.
- Sends the submitted information to the backend.
- Displays AI-generated debugging results.

**2. Backend**

- Developed using Python and FastAPI.
- Receives user requests.
- Processes the submitted input.
- Communicates with the AI model.
- Returns structured JSON responses.

**3. AI Model**

- Uses Gemini 2.5 Flash.
- Analyzes the submitted code or error message.
- Identifies possible programming issues.
- Generates corrected code and explanations.

## 🔄 7. Main Project Flowchart

The following flowchart explains the complete workflow of the AI Debugging Agent.

```mermaid
flowchart TD
    A([Start]) --> B[User Opens Application]
    B --> C[Enter Code or Error Message]
    C --> D[Submit Request]
    D --> E[Frontend Interface]
    E --> F[FastAPI Backend]
    F --> G[Analyzer Module]
    G --> H[Gemini REST API]
    H --> I[Gemini 2.5 Flash]
    I --> J[Analyze Programming Errors]
    J --> K[Generate Corrected Code]
    K --> L[Generate Explanation and Fix Steps]
    L --> M[JSON Response]
    M --> N[Display Results]
    N --> O([End])
```

## 🧠 8. AI Debugging Process Flowchart

This flowchart explains how the AI analyzes the submitted code and generates debugging suggestions.

```mermaid
flowchart TD
    A([User Input]) --> B{Input Available?}
    B -- No --> C[Request Code or Error Details]
    C --> A
    B -- Yes --> D[Send Input to Backend]
    D --> E[Prepare AI Request]
    E --> F[Send Request to Gemini]
    F --> G[Analyze Submitted Code]
    G --> H[Identify Possible Errors]
    H --> I[Generate Error Explanation]
    I --> J[Generate Fixed Code]
    J --> K[Suggest Fixing Steps]
    K --> L[Return AI Response]
    L --> M[Display Results to User]
    M --> N([End])
```

## 🔗 9. Backend and AI Communication Flowchart

This sequence diagram represents the communication between the user interface, backend, analyzer module, and Gemini AI.

```mermaid
sequenceDiagram
    actor User
    participant UI as Frontend
    participant API as FastAPI Backend
    participant Analyzer as Analyzer Module
    participant AI as Gemini 2.5 Flash

    User->>UI: Enter Code or Error
    UI->>API: Submit Request
    API->>Analyzer: Process Input
    Analyzer->>AI: Send Request Through REST API
    AI-->>Analyzer: Return AI Analysis
    Analyzer-->>API: Provide Debugging Results
    API-->>UI: Return JSON Response
    UI-->>User: Display Corrected Code and Explanation
```

## ⚙️ 10. How the Application Works

1. **User Input:** The user enters source code or an error message.
2. **Frontend Processing:** The frontend collects the submitted information.
3. **API Request:** The frontend sends the request to the FastAPI backend.
4. **Backend Processing:** FastAPI receives and processes the input.
5. **Analyzer Module:** The analyzer prepares the request for AI analysis.
6. **AI Communication:** The backend communicates with Gemini 2.5 Flash through the Gemini REST API.
7. **Error Detection:** The AI analyzes the submitted code and identifies possible errors.
8. **Code Correction:** The AI generates a suggested corrected version.
9. **Explanation:** The AI provides simple explanations and recommended fixing steps.
10. **JSON Response:** The backend prepares the generated results in JSON format.
11. **Result Display:** The frontend displays the debugging results to the user.

## 📊 11. Expected Output

The application provides debugging information in the following areas:

| Output          | Description                            |
| --------------- | -------------------------------------- |
| Error Analysis  | Identifies possible programming errors |
| Fixed Code      | Generates corrected code suggestions   |
| Explanation     | Explains the error in simple language  |
| Fix Steps       | Provides steps to resolve the issue    |
| Suggested Fixes | Recommends possible improvements       |

The generated output depends on the code and error details submitted by the user. AI-generated suggestions should always be reviewed and tested.

## 📂 12. Project Structure

```text
AI-Debugging-Agent/
│
├── backend/
│   └── app/
│       └── analyzer.py
│
├── frontend/
│   └── Frontend Application Files
│
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

### Important Files

- **analyzer.py:** Handles AI-based code analysis and debugging logic.
- **requirements.txt:** Contains the required Python dependencies.
- **.env:** Stores environment variables such as the Gemini API key.
- **.gitignore:** Prevents unnecessary and sensitive files from being uploaded.
- **Frontend files:** Handle user input and display debugging results.

*Note: The folder structure is a high-level representation. Update the filenames if your actual repository uses a different structure.*

## 💻 13. Installation and Setup

Follow these steps to run the project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Dharshinitrd/debug-agent.git
```

### Step 2: Navigate to the Project Directory

```bash
cd debug-agent
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure Gemini API Key

Create a `.env` file and configure your Gemini API key using the environment variable expected by your application.

```env
GEMINI_API_KEY=your_api_key_here
```

Keep your API key private. Never upload your `.env` file to GitHub.

### Step 7: Run the Application

Start the backend using the FastAPI application entry point configured in your repository.

For example, if the entry point is `main.py`:

```bash
uvicorn main:app --reload
```

## 🧪 14. Testing and Validation

The application can be tested using different types of programming inputs:

- Code containing syntax errors.
- Code containing incorrect variable names.
- Programming error messages.
- Code containing logical mistakes.
- Code requiring explanation or improvement.

The returned suggestions should be reviewed and tested before being used in an actual development project.

## 🌍 15. Applications

- Beginner programming education.
- Software debugging assistance.
- Understanding programming errors.
- Code correction suggestions.
- Improving code readability.
- Supporting developers during software development.
- Learning problem-solving techniques.

## ⚠️ 16. Limitations

- AI-generated code may not always be correct.
- Results depend on the quality of the submitted input.
- Complex programming errors may require additional context.
- Internet access is required for communication with the AI service.
- Generated code should be tested before implementation.

## 🔮 17. Future Enhancements

- Support for multiple programming languages.
- Real-time code debugging.
- Integration with popular code editors.
- Automated test-case generation.
- Secure code execution environment.
- Debugging history and user accounts.
- Advanced code optimization suggestions.
- Support for larger software projects.

## 👩‍💻 18. Developer

**Dharshini R**

- **GitHub:** [https://github.com/Dharshinitrd](https://github.com/Dharshinitrd)
- **Project Repository:** [https://github.com/Dharshinitrd/debug-agent](https://github.com/Dharshinitrd/debug-agent)
- **Live Application:** [https://debug-agent-6.onrender.com/](https://debug-agent-6.onrender.com/)

## 📝 19. Conclusion

The **AI Debugging Agent** demonstrates how Artificial Intelligence and Large Language Models can simplify software debugging.

By combining Python, FastAPI, and Gemini 2.5 Flash, this project provides an intelligent debugging assistant that helps developers identify possible errors, generate corrected code, understand programming issues, and receive useful debugging suggestions.

The application aims to reduce manual debugging effort and make programming easier, especially for beginner developers.

---

\<p align="center">
&#x20; \<b>AI Debugging Agent – Identify Errors | Understand Code | Generate Fixes\</b>
\</p>

\<p align="center">
&#x20; ⭐ If you find this project useful, consider giving the repository a star!
\</p>
