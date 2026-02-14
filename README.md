<<<<<<< HEAD
<p align="center">
  <img src="./img.png" alt="Project Banner" width="100%">
</p>

AI Companion – Smart Learning Hub

AI Companion is a web-based smart learning platform where students can chat with an AI for study help, sign up and log in securely, upload notes or files, and browse shared materials. It combines interactive AI chat with collaborative resource sharing, making learning more engaging, accessible, and community-driven. Features include personalized dashboards, file uploads/downloads, and a simple, user-friendly interface designed to foster collaboration and knowledge exchange among students.
### Team Name: [vision vault]

### Team Members
- Member 1: [Farsana ck] - [Noble womens college]
- Member 2: [Ayisha shahwas oc] - [Noble womens college]

### Hosted Project Link
[mention your project hosted link here]

### Project Description
AI Smart Learning App is a web-based platform that allows students to upload study materials and interact with an AI-powered tutor. The system provides instant answers, explanations, and study support through an integrated AI chat feature.

### The Problem statement
Many students struggle to get immediate academic help outside classroom hours. Access to personalized tutoring can be expensive or unavailable, and searching for accurate study resources online can be time-consuming and confusing.
### The Solution
This project provides an AI-powered study assistant that delivers instant, personalized academic support. By integrating OpenAI’s language model into a user-friendly web platform, students can upload notes, ask questions, and receive clear explanations anytime, improving learning efficiency and accessibility.
---

## Technical Details

Technologies/Components Used
For Software:

Languages Used:

JavaScript (Frontend & Backend)

HTML

CSS

Frameworks Used:

Node.js

Express.js

Libraries Used:

OpenAI SDK (for AI integration)

dotenv (for environment variable management)

cors (for cross-origin requests)

Tools Used:

VS Code

Git & GitHub

Node Package Manager (npm)

Postman (for API testing)

List of key features of the AI Smart Learning App:

Feature 1: AI Study Chat Assistant
Students can ask academic questions and receive instant, AI-powered explanations and answers.

Feature 2: User Authentication (Login & Signup)
Secure login and signup system to manage student accounts and personalize the experience.

Feature 3: Upload Study Materials
Students can upload their notes and study resources for organized access.

Feature 4: Browse & Manage Materials
Users can browse available learning materials and view their own uploaded files.

#Installation

First, make sure Node.js is installed on your system.

# Create project folder
mkdir ai-smart-learning
cd ai-smart-learning

# Initialize Node.js project
npm init -y

# Install required dependencies
npm install express cors dotenv openai

Run
# Start the backend server
node server.js






## Project Documentation

### For Software:

#### Screenshots (Add at least 3)
   added in the screenshort folder


#### Diagrams

*added in screenshort



#### Build Photos

![Team](Add photo of your team here)

![Components](Add photo of your components here)
*List out all components shown*

![Build](Add photos of build process here)
*Explain the build steps*

![Final](Add photo of final product here)
*Explain the final build*

---

For Web Projects with Backend
API Documentation
Base URL:
http://localhost:5000


(For development — change when deploying online)

Endpoints
POST /ask

Description:
Sends a student's question to the AI system and returns an AI-generated response.

Request Body (JSON):

{
  "question": "What is Newton's First Law?"
}


Parameters:

question (string): The academic question submitted by the student.

Response:

{
  "answer": "Newton's First Law states that an object will remain at rest or in uniform motion unless acted upon by an external force."
}


Error Response:

{
  "answer": "No question provided"
}

*POST /ask

Description:
Sends a student's question to the AI backend and returns an AI-generated answer.

Request Body:

{
  "question": "Explain photosynthesis in simple terms"
}


Fields:

question (string): The academic question entered by the student.

Response:

{
  "status": "success",
  "message": "Operation completed",
  "answer": "Photosynthesis is the process by which plants use sunlight, water, and carbon dioxide to make food and produce oxygen."
}


Error Response Example:

{
  "status": "error",
  "message": "No question provided"
}

Additional Example Endpoints (Optional – if you expand your project)
POST /signup

Description: Registers a new user.

Request:
{
  "username": "student1",
  "password": "123456"
}

Response:
{
  "status": "success",
  "message": "User registered successfully"
}

POST /login

Description: Authenticates an existing user.

Request:
{
  "username": "student1",
  "password": "123456"
}

Response:
{
  "status": "success",
  "message": "Login successful"
}


### For Scripts/CLI Tools:

#### Command Reference

**Basic Usage:**
```bash
python script.py [options] [arguments]
```

**Available Commands:**
- `command1 [args]` - Description of what command1 does
- `command2 [args]` - Description of what command2 does
- `command3 [args]` - Description of what command3 does

**Options:**
- `-h, --help` - Show help message and exit
- `-v, --verbose` - Enable verbose output
- `-o, --output FILE` - Specify output file path
- `-c, --config FILE` - Specify configuration file
- `--version` - Show version information

**Examples:**

```bash
# Example 1: Basic usage
python script.py input.txt

# Example 2: With verbose output
python script.py -v input.txt

# Example 3: Specify output file
python script.py -o output.txt input.txt

# Example 4: Using configuration
python script.py -c config.json --verbose input.txt
```

#### Demo Output

added in screenshort


---

## Project Demo

### Video
[Add your demo video link here - YouTube, Google Drive, etc.]

*Explain what the video demonstrates - key features, user flow, technical highlights*


---


ChatGPT (for backend setup, API integration, and documentation support)
**Purpose:** 
Generated backend boilerplate code using Node.js and Express.

Assisted with OpenAI API integration and configuration.

Provided debugging support for async/await and API request handling.

Helped design frontend–backend communication using Fetch API.

Assisted in writing project documentation and workflow explanations.

**Key Prompts Used:**
"Create a Node.js backend to connect my HTML page to the OpenAI API"

"How do I securely store and use an OpenAI API key in a project?"

"Fix the error when setting environment variables in PowerShell"

"Connect my frontend fetch request to the backend Express server"

"Generate API documentation for my AI Study Chat project"

"Explain system architecture and workflow for my web application"

"Create a workflow diagram for my AI Smart Learning App"



*Designed the overall system architecture (frontend–backend–AI integration).

Planned project structure and feature implementation (AI chat, uploads, authentication).

Implemented custom business logic for handling user input and API communication.

Integrated frontend with backend and tested API responses.
team contribution
## [Name 1]:
Frontend development (HTML, CSS, JavaScript), UI layout design, and integration of AI Chat interface with backend APIs.

[Name 2]:
Backend development using Node.js and Express.js, OpenAI API integration, environment configuration, and server setup.

[Name 3]:
UI/UX design improvements, testing and debugging, documentation preparation, and workflow/architecture diagram creation.

#his project is licensed under the MIT License – see the LICENSE file for details.

Made with ❤️ at TinkerHub
=======
# AI-Companion-Smart-Learning-Hub
AI Companion is a web-based learning platform where students can chat with an AI for study help, sign up/login, upload notes, and browse shared materials. It offers a simple, user-friendly interface, personal dashboards, and file sharing to make learning easy, interactive, and collaborative.
>>>>>>> 116ad890e12dbc9f0668c3497f94c538cbc0b0bb
