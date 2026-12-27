# Schoolio 📚✨

An AI-powered syllabus-to-calendar assistant originally built at HopHacks 2025 and independently extended afterward.

Schoolio takes the stress out of keeping up with deadlines by automatically extracting assignments, exams, due dates, and priorities from course syllabi. No more manually typing due dates at 1am. No more missing assignments because the syllabus was written like a secret code.

## 🚀 Features

- **AI-Powered Syllabus Parsing:** Upload a PDF syllabus and automatically extract assignments, exams, quizzes, and other actionable academic tasks.
- **Course Section Detection:** Identify different course sections and meeting times within a syllabus to improve deadline extraction.
- **Task Prioritization:** Assign priority levels to extracted tasks to help students identify what needs attention.
- **Structured Task Extraction:** Convert syllabus information into structured JSON for further processing and frontend integration.

## 🛠️ Tech Stack

- **Backend:** Java, Spring Boot
- **AI Integration:** Spring AI, Groq API (`openai/gpt-oss-20b`)
- **PDF Processing:** Apache PDFBox
- **Frontend:** HTML, CSS, JavaScript
- **Build Tool:** Gradle

## ⚙️ Configuration

Schoolio uses the Groq API through Spring AI for AI-powered syllabus parsing and task extraction.

### 1. Configure application.properties

Create `src/main/resources/application.properties` using the following configuration:

```properties
spring.ai.openai.api-key=${GROQ_API_KEY}
spring.ai.openai.base-url=https://api.groq.com/openai
spring.ai.openai.chat.options.model=openai/gpt-oss-20b
spring.ai.openai.chat.options.max-tokens=2500

management.endpoints.web.exposure.include=mappings
```

Alternatively, copy `application.properties.example` and rename it to `application.properties`.

### 2. Set your Groq API key

Get an API key from [Groq Console](https://console.groq.com/).

Set the `GROQ_API_KEY` environment variable before running the application.

**Git Bash:**
```bash
export GROQ_API_KEY="your-api-key-here"
```

**Windows PowerShell:**
```powershell
$env:GROQ_API_KEY="your-api-key-here"
```

Keep your API key private. Never commit it to the repository.

### 3. Run the application

```bash
./gradlew bootRun
```

The application should start at `http://localhost:8080`.
