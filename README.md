# AI Knowledge-to-Executable System

### Transform Natural Language Requirements into Executable Code, Automated Tests, Workflows, and Structured Specifications Using Generative AI

<p align="center">

  **An AI-powered engineering platform that converts human-written requirements into structured, machine-readable, and executable development artifacts.**

</p>

---

## Project Overview

The **AI Knowledge-to-Executable System** is a Generative AI-powered application designed to transform natural language requirements into actionable software engineering artifacts.

In traditional software development, converting business requirements into implementation-ready code, test cases, workflows, and technical specifications requires significant manual effort, technical knowledge, and time.

This project simplifies that process using Google's Gemini API.

Users can describe their requirements in plain English, select the desired output format, and generate structured development artifacts automatically.

The platform supports four major generation capabilities:

1. **Executable Python Code:** Converts written requirements into Python functions and implementation logic.
2. **Automated Test Cases:** Generates pytest-compatible test cases to validate expected application behavior.
3. **Workflow Generation:** Converts business processes into structured JSON workflows.
4. **Structured Specifications:** Generates structured JSON specifications containing fields, rules, validations, and constraints.

The system also includes an interactive test execution feature that allows users to execute generated test cases and inspect their results.

The application combines a React-based frontend, FastAPI backend, Gemini AI integration, and SQLite database to provide a complete end-to-end experience.

---

## Key Features

### 1. Natural Language Requirement Processing

- Accepts requirements written in plain English.
- Converts unstructured descriptions into structured engineering instructions.
- Supports functional requirements and business rules.
- Handles validation conditions, workflows, and logical constraints.
- Uses specialized prompt templates for different generation modes.

### 2. AI-Powered Python Code Generation

Transforms natural language requirements into Python implementation logic.

**Example Input:**

```text
Create a user login system.
Validate the email address and password.
If the user enters an incorrect password three times,
lock the account.
```

**Expected Output:**

- Python functions.
- Input validation.
- Authentication logic.
- Failed login attempt tracking.
- Account lockout handling.

### 3. Automated Test Case Generation

Generates pytest-compatible test cases from written requirements.

Features:

- Positive test cases.
- Negative test cases.
- Boundary condition testing.
- Input validation testing.
- Expected output verification.
- Exception handling scenarios.

**Example Input:**

```text
Generate test cases for a login system
that locks an account after three failed attempts.
```

**Expected Output:**

```python
def test_successful_login():
    assert login("user@example.com", "correct_password") is True

def test_invalid_password():
    assert login("user@example.com", "wrong_password") is False

def test_account_lockout():
    assert login("user@example.com", "wrong_password") is False
    assert login("user@example.com", "wrong_password") is False
    assert login("user@example.com", "wrong_password") is False
    assert account_is_locked("user@example.com") is True
```

*Illustrative output; actual generated code depends on the requirement and implementation context.*

### 4. Workflow Generation

Converts business requirements into structured workflow definitions.

Supported capabilities:

- Sequential workflow generation.
- Conditional execution steps.
- Process definitions.
- Decision-based workflow logic.
- JSON-based workflow representation.

**Example Input:**

```text
Create an order processing workflow
with cart, payment, shipping, and delivery stages.
```

**Expected Output:**

```json
{
  "workflow_name": "Order Processing",
  "steps": [
    {
      "step": 1,
      "name": "Cart",
      "action": "Validate cart items"
    },
    {
      "step": 2,
      "name": "Payment",
      "action": "Process payment"
    },
    {
      "step": 3,
      "name": "Shipping",
      "action": "Prepare shipment"
    },
    {
      "step": 4,
      "name": "Delivery",
      "action": "Complete delivery"
    }
  ]
}
```

### 5. Structured Specification Generation

Generates machine-readable JSON specifications from natural language descriptions.

Includes:

- Specification name.
- Data fields.
- Field types.
- Validation rules.
- Business constraints.
- Required and optional attributes.
- Structured application requirements.

### 6. Executable Test Runner

One of the core features of this platform is the ability to execute generated tests.

Features:

- Runs generated pytest test cases.
- Executes tests through a backend API.
- Uses temporary execution directories.
- Captures standard output and error output.
- Returns execution status.
- Displays test results in the frontend.

**Important:** Generated code is untrusted input. Test execution should use an isolated, resource-limited sandbox with restricted filesystem and network access. A temporary directory alone is not a security sandbox.

### 7. Generation History

Maintains a record of previously generated artifacts.

Users can:

- View previous generations.
- Review original requirements.
- Identify the selected output type.
- Reopen generated results.
- Delete previous generation records.

### 8. Interactive User Interface

The React frontend provides:

- Modern dark-mode interface.
- Responsive dashboard.
- Requirement input editor.
- Output type selector.
- Code and JSON viewers.
- Copy-to-clipboard functionality.
- Download generated artifacts.
- Test execution controls.
- Loading indicators.
- Error notifications.
- Generation history.

---

## System Architecture

The application follows a modular full-stack architecture.

```text
                 USER
                   |
                   v
          REACT FRONTEND
                   |
                   v
          REQUIREMENT INPUT
                   |
                   v
            FASTAPI BACKEND
                   |
                   v
          REQUEST VALIDATION
                   |
                   v
           PROMPT BUILDER
                   |
                   v
            GEMINI AI API
                   |
                   v
            OUTPUT PARSER
                   |
          +--------+--------+
          |        |        |
          v        v        v
        CODE     TESTS   WORKFLOW
          |        |        |
          +--------+--------+
                   |
                   v
             SPECIFICATION
                   |
                   v
            SQLITE DATABASE
                   |
                   v
          GENERATED OUTPUT
                   |
                   v
          REACT OUTPUT VIEWER
                   |
             +-----+-----+
             |           |
             v           v
          DOWNLOAD    RUN TESTS
                         |
                         v
                   TEST EXECUTOR
                         |
                         v
                   EXECUTION RESULT
```

### Architecture Components

| Component | Responsibility |
|---|---|
| React | User interface and interaction |
| Vite | Frontend development and build |
| Tailwind CSS | Styling and responsive design |
| Framer Motion | UI animations |
| FastAPI | Backend REST API |
| Python | Application logic |
| Gemini API | AI-powered generation |
| SQLAlchemy | Database ORM |
| SQLite | Generation history storage |
| Pydantic | Request and response validation |
| Pytest | Automated test execution |
| Axios | Frontend-backend communication |

---

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Component-based UI |
| Vite | Frontend build tooling |
| JavaScript | Application logic |
| Tailwind CSS | UI styling |
| Framer Motion | Animations |
| Lucide React | Icons |
| Axios | API communication |
| React Syntax Highlighter | Code presentation |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| Pydantic | Data validation |
| SQLAlchemy | Database interaction |
| Google Gemini API | Generative AI |
| Pytest | Test execution |
| Python Subprocess | Test process management |

### Database

| Technology | Purpose |
|---|---|
| SQLite | Persistent storage |
| SQLAlchemy ORM | Database operations |

### Development Tools

- Visual Studio Code
- Git
- GitHub
- Postman
- Google AI Studio

---

## Project Structure

```text
ai-knowledge-to-executable/
│
├── README.md
├── .gitignore
├── .env.example
├── docker-compose.yml
│
├── backend/
│   ├── requirements.txt
│   ├── run.py
│   │
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   │
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── generation.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   ├── generation.py
│   │   │   └── common.py
│   │   │
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   ├── generate.py
│   │   │   ├── history.py
│   │   │   └── runner.py
│   │   │
│   │   ├── services/
│   │   │   ├── gemini_service.py
│   │   │   ├── prompt_builder.py
│   │   │   ├── output_parser.py
│   │   │   └── test_runner.py
│   │   │
│   │   ├── utils/
│   │   │   ├── logger.py
│   │   │   └── validators.py
│   │   │
│   │   └── prompts/
│   │       ├── code_prompt.txt
│   │       ├── test_prompt.txt
│   │       ├── workflow_prompt.txt
│   │       └── spec_prompt.txt
│   │
│   ├── data/
│   │   └── app.db
│   │
│   └── tests/
│       ├── test_generate.py
│       ├── test_history.py
│       └── test_runner.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   ├── axiosClient.js
│       │   ├── generateApi.js
│       │   ├── historyApi.js
│       │   └── runnerApi.js
│       │
│       ├── components/
│       │   ├── layout/
│       │   ├── ui/
│       │   ├── generator/
│       │   ├── output/
│       │   └── history/
│       │
│       ├── pages/
│       │   ├── HomePage.jsx
│       │   ├── GeneratorPage.jsx
│       │   ├── HistoryPage.jsx
│       │   └── NotFoundPage.jsx
│       │
│       ├── hooks/
│       ├── context/
│       ├── utils/
│       └── assets/
│
└── docs/
    ├── API.md
    ├── ARCHITECTURE.md
    ├── SAMPLE_OUTPUTS.md
    └── screenshots/
```

---

## Application Workflow

The application processes requirements through the following stages:

**Step 1: Requirement Submission**

The user enters a natural language requirement through the React interface.

**Step 2: Output Selection**

The user selects one of four generation modes:

- Code
- Tests
- Workflow
- Specification

**Step 3: Backend Validation**

FastAPI validates the incoming request using Pydantic schemas.

**Step 4: Prompt Construction**

The prompt builder selects the corresponding specialized prompt template.

**Step 5: AI Processing**

The backend sends the prompt to Google's Gemini API.

**Step 6: Output Processing**

The generated response is parsed, cleaned, and validated according to the requested output format.

**Step 7: Database Storage**

The requirement, output type, generated result, and timestamp are stored in SQLite.

**Step 8: Frontend Presentation**

The generated artifact is displayed using the appropriate viewer.

**Step 9: Execution and Validation**

When the user selects the Run Test option, generated tests are passed to the isolated test execution environment.

**Step 10: Result Display**

The frontend displays the execution status and captured test output.

---

## API Documentation

The backend exposes REST API endpoints for generation, history management, and test execution.

### Base URL

```text
http://localhost:8000
```

### 1. Generate Artifact

**Endpoint:**

```http
POST /api/generate
```

**Description:** Generates an artifact from a natural language requirement.

**Example Request:**

```json
{
  "requirement": "Create a Python function to validate email addresses",
  "output_type": "code"
}
```

**Supported Output Types:**

- `code`
- `tests`
- `workflow`
- `spec`

### 2. Retrieve Generation History

**Endpoint:**

```http
GET /api/history
```

**Description:** Retrieves previously generated artifacts.

### 3. Retrieve Individual Generation

**Endpoint:**

```http
GET /api/generation/{id}
```

**Description:** Retrieves a specific generation using its ID.

### 4. Delete Generation

**Endpoint:**

```http
DELETE /api/generation/{id}
```

**Description:** Deletes a previously stored generation.

### 5. Execute Generated Tests

**Endpoint:**

```http
POST /api/run-tests
```

**Description:** Executes generated pytest test cases and returns execution results.

*Note: These endpoints describe the planned API contract. Actual request and response fields should match the implemented backend.*

---

## Database Design

The application uses SQLite for persistent storage.

### Generations Table

| Column | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| requirement | Text | Original user requirement |
| output_type | String | Selected generation mode |
| output | Text | Generated artifact |
| created_at | DateTime | Generation timestamp |

### Optional Test Runs Table

| Column | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| generation_id | Integer | Associated generation |
| status | String | Execution status |
| stdout | Text | Standard output |
| stderr | Text | Error output |
| created_at | DateTime | Execution timestamp |

---

## Installation and Setup

Follow these instructions to run the project locally.

### Prerequisites

Install the following software:

- Python 3.10 or later
- Node.js 18 or later
- npm
- Git
- Visual Studio Code
- Google Gemini API Key

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/ai-knowledge-to-executable.git
```

Navigate into the project:

```bash
cd ai-knowledge-to-executable
```

### Step 2: Configure the Backend

Open a terminal:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Gemini API

Obtain an API key from:

https://aistudio.google.com/

Create a `.env` file inside the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key
```

Never commit your actual API key to GitHub.

### Step 4: Start the Backend

```bash
uvicorn app.main:app --reload
```

Backend URL:

```text
http://localhost:8000
```

FastAPI Swagger documentation:

```text
http://localhost:8000/docs
```

### Step 5: Configure the Frontend

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

### Step 6: Start the Frontend

```bash
npm run dev
```

Open the application:

```text
http://localhost:5173
```

The application should now be accessible locally.

---

## Environment Configuration

### Backend Environment Variables

```env
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=sqlite:///./data/app.db
```

### Frontend Environment Variables

```env
VITE_API_BASE_URL=http://localhost:8000
```

Create a `.env.example` file containing placeholder values only.

Do not upload real API keys, passwords, or private configuration files.

---

## Example Use Cases

### Use Case 1: User Authentication

**Requirement:**

Create a secure user authentication system with email validation, password verification, and account lockout after three failed login attempts.

**Possible Outputs:**

- Python authentication implementation.
- Login test cases.
- Authentication workflow.
- User authentication specification.

### Use Case 2: E-Commerce Order Processing

**Requirement:**

Create an order processing workflow with cart validation, payment processing, shipment creation, and delivery confirmation.

**Possible Outputs:**

- Python order processing logic.
- Order workflow JSON.
- Payment and delivery test cases.
- Order management specification.

### Use Case 3: REST API Specification

**Requirement:**

Create a REST API specification for a task management application with create, read, update, and delete operations.

**Possible Outputs:**

- API implementation logic.
- API validation tests.
- CRUD workflow.
- Structured JSON specification.

### Use Case 4: Banking Transaction Validation

**Requirement:**

Create a transaction validation system that checks account balance, transaction limits, and invalid transaction requests.

**Possible Outputs:**

- Transaction validation code.
- Boundary test cases.
- Transaction processing workflow.
- Banking transaction specification.

---

## Testing

The project supports testing at multiple levels.

### Backend Testing

Run backend tests:

```bash
pytest
```

Run with detailed output:

```bash
pytest -v
```

### Frontend Testing

Run the frontend build:

```bash
npm run build
```

### API Testing

Use FastAPI Swagger UI:

```text
http://localhost:8000/docs
```

Test the following:

- Requirement validation.
- Code generation.
- Test generation.
- Workflow generation.
- Specification generation.
- Generation history.
- Test execution.
- Error handling.

---

## Security Considerations

Since the application generates executable code using an AI model, security is an important design consideration.

The following practices should be followed:

1. Keep Gemini API keys in environment variables.
2. Never expose API credentials in frontend code.
3. Validate all user-submitted requirements.
4. Treat AI-generated code as untrusted input.
5. Never execute arbitrary generated code directly inside the main backend process.
6. Use isolated execution environments with CPU, memory, time, filesystem, and network restrictions.
7. Restrict subprocess permissions.
8. Apply request-size and execution-time limits.
9. Handle malformed AI responses safely.
10. Avoid logging API keys or sensitive user information.

---

## Design and User Experience

The application follows a modern developer-tool dashboard design.

### UI Design Principles

- Dark mode interface.
- Indigo-to-purple gradient theme.
- Glassmorphism-inspired cards.
- Responsive two-column layout.
- Clear output type selection.
- Syntax-highlighted code.
- Structured JSON visualization.
- Smooth animations.
- Reusable UI components.
- Accessible interface controls.

### Suggested Color Palette

| Element | Color |
|---|---|
| Primary | #6366F1 |
| Secondary | #A855F7 |
| Accent | #EC4899 |
| Background | #0B1020 |
| Card | #151B2E |
| Text | #F8FAFC |
| Muted | #94A3B8 |

---

## Key Technical Decisions

| Decision | Reason |
|---|---|
| FastAPI | High-performance Python API framework |
| React | Reusable frontend components |
| Vite | Fast development experience |
| Gemini API | Cloud-based AI generation without local GPU requirements |
| SQLite | Lightweight persistent storage |
| SQLAlchemy | Structured database operations |
| Pydantic | Reliable request validation |
| Pytest | Automated test execution |
| Prompt Templates | Separate instructions for different generation modes |
| Modular Architecture | Easier maintenance and extension |

---

## Future Enhancements

The system can be extended with additional engineering capabilities.

### 1. Multi-Model AI Support

Integrate additional AI providers and compare generated artifacts.

### 2. Human-in-the-Loop Review

Allow developers to review and approve generated code before execution.

### 3. Advanced Code Validation

Add static analysis, linting, syntax validation, and security scanning.

### 4. Workflow Visualization

Introduce interactive visual workflow diagrams.

### 5. Version Control

Track changes between multiple generations of the same requirement.

### 6. Export Integrations

Support exporting artifacts to:

- Python files.
- JSON files.
- YAML files.
- Markdown documentation.
- OpenAPI specifications.

### 7. Team Collaboration

Introduce user accounts, shared workspaces, and collaborative requirement management.

### 8. CI/CD Integration

Integrate generated test suites into automated software delivery pipelines.

### 9. Advanced Requirement Analysis

Identify ambiguous, incomplete, or conflicting requirements before generating artifacts.

### 10. Enterprise Deployment

Support containerized deployment, scalable execution workers, authentication, monitoring, and production-grade storage.

---

## Project Objectives

The main objectives of this project are:

- Reduce the manual effort involved in translating requirements into development artifacts.
- Demonstrate practical applications of Generative AI in software engineering.
- Convert natural language into structured and machine-readable outputs.
- Automate test case creation.
- Enable execution and validation of generated tests.
- Maintain a persistent history of generated artifacts.
- Build a complete AI-powered full-stack application.

---

## Learning Outcomes

Through this project, the following technical concepts are demonstrated:

- Generative AI application development.
- Large Language Model API integration.
- Prompt engineering.
- Natural language processing concepts.
- Python backend development.
- REST API architecture.
- React frontend development.
- Database design and ORM integration.
- Automated testing.
- Secure execution design.
- Full-stack application development.
- Git and GitHub project management.

---

## Project Screenshots

Add screenshots of your actual application to the repository.

Suggested structure:

```text
docs/
└── screenshots/
    ├── home.png
    ├── generator.png
    ├── code-output.png
    ├── workflow-output.png
    ├── specification-output.png
    └── history.png
```

Display them here after uploading:

### Application Dashboard

![Application Dashboard](docs/screenshots/home.png)

### Requirement Generator

![Requirement Generator](docs/screenshots/generator.png)

### Generated Output

![Generated Output](docs/screenshots/code-output.png)

*Replace these image paths with screenshots that exist in your repository.*

---

## Repository

**GitHub:**  
https://github.com/vishakha2121/ai-knowledge-to-executable

---

## License

This project is developed for educational, research, and software engineering demonstration purposes.

A formal open-source license can be added by including a `LICENSE` file in the repository.

---

## Author

**Vishakha Vinod Katmore**

Generative AI / Machine Learning Engineer

**Technical Interests:**

- Generative AI
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Agentic AI
- Python Backend Development
- Full-Stack Development
- AI Automation
- Machine Learning

**GitHub:**  
https://github.com/vishakha2121

---

## Final Note

The AI Knowledge-to-Executable System demonstrates how Generative AI can bridge the gap between human-readable requirements and machine-executable software engineering artifacts.

By combining natural language processing, prompt engineering, structured generation, automated testing, and full-stack development, the platform provides a practical approach to accelerating the software development lifecycle.

**From Requirements to Executable Intelligence.**