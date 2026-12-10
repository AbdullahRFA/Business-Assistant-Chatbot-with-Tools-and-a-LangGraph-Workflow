# Business Assistant Chatbot with Tools and LangGraph Workflow

An AI-powered Business Assistant built with **LangChain, Google Gemini, and LangGraph**. The application uses custom Python tools to perform mathematical calculations, currency conversions, delivery charge lookups, and real-time weather retrieval through a free API. It also implements a conditional payment approval workflow using LangGraph.

## Project Overview

The Business Assistant Chatbot is designed to help users with common business-related tasks by combining the reasoning capabilities of a Large Language Model (LLM) with deterministic Python tools and external API integrations.

Instead of relying entirely on the LLM's pretrained knowledge, the application delegates specific tasks to dedicated tools to improve accuracy and reliability.

The project also demonstrates how to build a stateful workflow using LangGraph, where payment requests are automatically checked against a predefined approval threshold.

## Key Features

- **AI-Powered Business Assistant:** Uses Google Gemini to understand user requests and generate natural-language responses.
- **Safe Calculator:** Performs mathematical calculations using a restricted AST-based evaluator without relying on unrestricted Python `eval()`.
- **Currency Converter:** Converts currencies using predefined exchange rates.
- **Delivery Charge Lookup:** Retrieves delivery charges based on the destination.
- **Real-Time Weather Information:** Fetches current weather information using the free Open-Meteo API.
- **Tool Calling with LangChain:** Automatically routes supported requests to the appropriate tools.
- **LangGraph Workflow:** Implements a stateful, multi-node payment processing workflow.
- **Conditional Approval:** Routes payments exceeding BDT 100,000 to a human approval node.
- **Error Handling:** Handles invalid inputs, unsupported currencies, API errors, and other exceptions gracefully.

## System Architecture

The project consists of two major components:

### 1. LangChain Agent Architecture

The LangChain agent receives user requests, determines whether a tool is required, executes the appropriate tool, and generates a final response.

**Available tools:**

| Tool | Purpose | Example |
|---|---|---|
| `calculator` | Performs safe mathematical calculations | `48 * 275 + 1200` |
| `currency_converter` | Converts between supported currencies | `350 EUR to BDT` |
| `delivery_charge_lookup` | Retrieves destination-based delivery charges | `Delivery charge to Dhaka` |
| `get_weather` | Retrieves current weather information | `Current weather in Tokyo` |

**Agent execution flow:**

1. User submits a request.
2. Google Gemini interprets the request.
3. The agent determines whether a tool is needed.
4. The appropriate tool is executed when required.
5. The tool result is returned to the agent.
6. The agent generates the final response.

### 2. LangGraph Payment Workflow

The payment processing component is implemented using LangGraph and a shared state structure.

It contains four nodes:

| Node | Responsibility |
|---|---|
| `process_request` | Extracts and validates the payment amount from the user request. |
| `check_amount` | Checks whether the payment requires additional approval. |
| `approval_node` | Requests human confirmation for payments above the threshold. |
| `final_reply` | Generates the final payment status message. |

**Workflow diagram:**

```mermaid
flowchart TD
    A([START]) --> B[process_request]
    B --> C[check_amount]

    C -->|Amount <= 100,000 BDT| E[final_reply]
    C -->|Amount > 100,000 BDT| D[approval_node]

    D --> E
    E --> F([END])
```

**Payment approval rules:**

| Payment amount | Workflow behavior |
|---|---|
| BDT 100,000 or less | Proceeds without additional approval. |
| Above BDT 100,000 | Requires manager approval. |
| Invalid or missing amount | Returns a validation message. |

The approval node uses a simple interactive input prompt to simulate human confirmation. It does not perform actual financial transactions.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | Agent and tool integration |
| Google Gemini | Large Language Model |
| LangGraph | Stateful workflow orchestration |
| Open-Meteo API | Real-time weather data |
| Requests | HTTP API communication |
| Regular Expressions (`re`) | Input validation and amount extraction |
| Python AST | Safe mathematical expression evaluation |
| Google Colab | Development and execution environment |

## Project Structure

The primary deliverable is an executed Google Colab notebook.

```text
Business-Assistant-Chatbot/
│
├── Module_22_Set_A_YourName.ipynb
│
└── README.md
```

The notebook contains the complete implementation, tool definitions, agent integration, API integration, LangGraph workflow, test cases, debugging solutions, and best-practice checklist.

## Getting Started

### Prerequisites

- Python 3.10 or later.
- A Google account.
- A Google Gemini API key.
- Google Colab or a compatible Python environment.
- Internet connectivity for Gemini and weather API requests.

### 1. Clone the Repository

```bash
git clone https://github.com/AbdullahRFA/Business-Assistant-Chatbot-with-Tools-and-a-LangGraph-Workflow.git
cd Business-Assistant-Chatbot
```

### 2. Install Dependencies

Run the following command in Google Colab or a compatible Python environment:

```python
%pip install -q -U langchain langchain-google-genai langgraph requests
```

### 3. Configure the Gemini API Key

Create a Gemini API key through Google AI Studio.

In Google Colab:

1. Open the Secrets panel.
2. Add a secret named `GOOGLE_API_KEY`.
3. Set its value to your Gemini API key.
4. Enable notebook access to the secret.

Never hardcode or publicly share your API key.

### 4. Initialize the Gemini Model

```python
from langchain.chat_models import init_chat_model

llm = init_chat_model(
    "google_genai:gemini-3.5-flash-lite",
    temperature=0
)
```

### 5. Run the Notebook

Open `Module_22_Set_A_YourName.ipynb` in Google Colab and execute the cells sequentially.

The notebook contains all required implementations and demonstrations.

## Tool Implementation Details

### 1. Safe Calculator

The calculator evaluates mathematical expressions using Python's Abstract Syntax Tree (AST).

Supported operations include:

- Addition (`+`)
- Subtraction (`-`)
- Multiplication (`*`)
- Division (`/`)
- Floor division (`//`)
- Modulo (`%`)
- Exponentiation (`**`)

Security and validation features:

- Rejects alphabetic characters.
- Uses an operator whitelist.
- Prevents unrestricted code execution.
- Handles division by zero.
- Applies limits to large calculations and invalid numeric results.

**Example:**

```text
Input: 48 * 275 + 1200
Output: 14400
```

### 2. Currency Converter

The currency converter uses predefined exchange rates to convert between supported currencies.

Supported currencies:

- BDT — Bangladeshi Taka
- USD — United States Dollar
- EUR — Euro
- GBP — British Pound
- JPY — Japanese Yen
- INR — Indian Rupee

It validates currency codes and monetary amounts and uses Python's `Decimal` for accurate monetary arithmetic.

**Example:**

```text
Input: Convert 350 EUR to BDT

Output: 45500.00 BDT
```

*Note: The exchange rates are fixed illustrative values for this assignment, not live market rates. They should be replaced with the exact rates supplied in the assignment resource box.*

### 3. Delivery Charge Lookup

This custom business tool retrieves delivery charges based on the destination.

Example destinations include:

- Dhaka
- Gazipur
- Savar
- Chittagong
- Rajshahi
- Khulna
- Sylhet

It normalizes destination names and handles unsupported locations with a friendly response.

*Note: Delivery charges are sample business data used for demonstration, not verified courier prices.*

### 4. Weather API Integration

The weather tool uses the free Open-Meteo API without requiring an API key for the selected use case.

**APIs used:**

- Geocoding API: `https://geocoding-api.open-meteo.com/v1/search`
- Forecast API: `https://api.open-meteo.com/v1/forecast`

The tool:

1. Accepts a city name.
2. Retrieves the city's geographical coordinates.
3. Requests current weather information.
4. Extracts temperature, humidity, feels-like temperature, wind speed, and weather condition.
5. Returns a formatted weather report.

It also handles invalid city names, connection errors, request timeouts, and unexpected API responses.

## Testing and Demonstrations

The project includes demonstrations for the following scenarios.

### Part A: Basic Tool Integration

| Test | User request | Expected tool |
|---|---|---|
| 1 | What is 48 × 275 + 1200? | `calculator` |
| 2 | Convert 350 EUR to BDT. | `currency_converter` |
| 3 | What is the delivery charge to Dhaka? | `delivery_charge_lookup` |
| 4 | What is the delivery charge to Savar? | `delivery_charge_lookup` |
| 5 | Draft a polite email to our supplier. | No tool required |

### Part B: External API Integration

| Test | Input | Expected behavior |
|---|---|---|
| 1 | Dhaka | Returns current weather information. |
| 2 | Tokyo | Returns current weather information. |
| 3 | NoSuchCityXYZ12345 | Returns a friendly city-not-found message. |

### Part C: LangGraph Workflow

| Test | Payment amount | Expected workflow |
|---|---:|---|
| 1 | BDT 50,000 | Direct final response |
| 2 | BDT 150,000 | Manager approval followed by final response |

Both approval and rejection paths are demonstrated through the interactive approval node.

### Part D: Debugging

The following issues were investigated and addressed:

1. **Currency Converter Uses LLM Memory:** Strengthened tool instructions and implemented direct tool invocation for deterministic currency conversion.
2. **Calculator Crashes on Invalid Input:** Added input validation and safe AST-based evaluation.
3. **Approval Node Infinite Loop:** Removed the self-referencing edge and connected the approval node to the final response node, followed by `END`.

## Best Practices Applied

- Clear and specific tool descriptions.
- Input validation before executing operations.
- Exception handling for unexpected failures.
- Execution limits for calculations and API requests.
- Testing with valid inputs, invalid inputs, and edge cases.

## Limitations and Future Improvements

The project demonstrates the fundamentals of AI agents, tool calling, API integration, and workflow orchestration. Several improvements could make it more suitable for production use:

- Integrate a live currency exchange-rate API.
- Connect delivery charges to a real courier service.
- Implement persistent storage for payment requests.
- Replace the simulated approval prompt with a proper human-in-the-loop workflow using LangGraph interrupts and resumable execution.
- Add user authentication and role-based authorization.
- Implement transaction logging and audit trails.
- Add automated unit and integration tests.
- Deploy the assistant through a web interface or REST API.

## Learning Outcomes

Through this project, I explored and practiced:

- Building AI agents using LangChain.
- Creating custom Python tools.
- Integrating Google Gemini with LangChain.
- Connecting external REST APIs.
- Validating inputs and handling exceptions.
- Understanding tool calling and agent execution.
- Designing stateful workflows using LangGraph.
- Implementing conditional edges and human approval steps.
- Debugging common problems in AI-powered applications.

## Assignment Information

**Module:** 22  
**Assignment:** Set A  
**Project:** Business Assistant Chatbot with Tools and a LangGraph Workflow  
**Total Marks:** 100

| Part | Topic | Marks |
|---|---|---:|
| A | Custom Tools and LangChain Agent | 25 |
| B | Real API Integration | 25 |
| C | LangGraph Workflow | 30 |
| D | Debugging and Best Practices | 20 |
| **Total** | | **100** |

## Author

**Abdullah Nazmus-Sakib**

B.Sc. in Computer Science and Engineering  
Jahangirnagar University

- GitHub: [AbdullahRFA](https://github.com/AbdullahRFA)
- LinkedIn: [Abdullah Nazmus-Sakib]([https://www.linkedin.com/](https://www.linkedin.com/in/abdullahrfa/))

---

*This project was developed as part of an educational assignment to explore practical applications of LangChain, LangGraph, LLM-powered agents, custom tools, and external API integration.*
