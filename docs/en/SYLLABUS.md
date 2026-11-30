# Course Syllabus

[Home](../../README.en.md) · [ภาษาไทย](../th/SYLLABUS.md)

## Course Description

Engineering principles and practices for designing, developing, testing and applying AI agents and Edge AI. Topics include LLMs, Tool Calling, Agent Architecture, Planning, Memory, MCP, Skills, RAG, Agent Harness, Multi-Agent Systems, Machine Learning, Signal Processing, Model Optimization and TinyML, with integration into Embedded Systems, AIoT, Digital Twin and Robotics. Emphasis is placed on practical and responsible engineering problem-solving.

## Course Learning Outcomes

| CLO | Learning outcome |
|---|---|
| CLO1 | Explain, design, implement and test AI agents using LLMs, tools, memory and MCP. |
| CLO2 | Develop, evaluate, optimize and deploy ML models on edge devices while considering resource and latency constraints. |
| CLO3 | Integrate AI agents and Edge AI with IoT, embedded or robotic systems, test them and present the results. |

## Weekly Schedule

| Week | Topic | Theory | Hands-on Activity / Deliverable |
|---|---|---|---|
| 1 | AI & LLM Fundamentals | AI, ML, Deep Learning, LLM, Token, Context, API | Configure Python; call an LLM API; explore prompts and structured outputs; Simple AI Assistant |
| 2 | Tool Calling | Function Calling, JSON Schema, Validation, External API | Build Calculator, File Reader and Sensor Data Tools; test tool selection |
| 3 | Agent Architecture | Agent Loop, Planning, Action, Observation, State, Memory, Human-in-the-loop | Build a framework-free Agent Loop; bound iterations and test termination; **Quiz 1 (Onsite)** |
| 4 | MCP, Knowledge & Skills | MCP Client/Server, Tools, Resources, Prompts, Skills, RAG | Build a simple MCP Server; connect an agent to documents and tools |
| 5 | Agent Harness & Multi-Agent | Runtime, Instructions, Orchestration, Delegation, Permissions, Logging | Build a minimal harness and Planner/Worker/Reviewer workflow |
| 6 | Agent Application Engineering | Evaluation, Reliability, Latency, Cost, Prompt Injection | Evaluate an Agent Application using test cases; **Mini-project 1; Quiz 2 (Onsite)** |
| 7 | Edge AI & Sensor Data | Edge Computing, Sampling, ADC, DSP, FFT, Feature Extraction | Read IMU/audio data; build a feature pipeline and dataset |
| 8 | Machine Learning for Edge Devices | Classification, Regression, Training/Validation/Test, Confusion Matrix, F1, Quantization | Train and evaluate a model; compare size and accuracy |
| 9 | Embedded AI & TinyML | Model Conversion, MCU Inference, RAM/Flash, Latency | Deploy a model on ESP32 or an instructor-approved alternative; measure performance; **Mini-project 2; Quiz 3 (Onsite)** |
| 10 | AIoT & Digital Twin | Serial, MQTT, WebSocket, REST, Streaming, Event-driven Systems | Stream inference data to a dashboard and build a simple digital twin |
| 11 | Robotics & Physical AI | Perception, Reasoning, Action, Real-time Control, Safety | Create agent tools for status monitoring and simulated natural-language control with bounded commands and safety interlocks |
| 12 | Intelligent Systems Integration | Architecture, Testing, Trade-offs, Responsible AI | Demonstrate an integrated project and submit code, diagrams and test results online; **Quiz 4 (Onsite)** |

Instruction is online every week. Campus attendance is required only for the four quizzes. Quiz weeks are provisional.

## Weekly Learning Structure

Illustrative three-hour online session (subject to confirmation): 45 minutes theory, 30 minutes interactive demonstration, 75 minutes guided lab and 30 minutes challenge/discussion. Quizzes are scheduled separately.

## Teaching Platforms

- **TERNION Forge:** Markdown lessons, executable code, labs and interactive learning, subject to readiness.
- **TERNION Platform:** Shared SDK and interactive components, subject to readiness.
- **TERNION Universe:** Visualization, simulation and digital twins, subject to readiness.
- **Robot OS:** Sensor streaming, hardware integration and robotics, subject to readiness.
- **Python / ESP32:** Agent development, ML and Embedded AI; Python-based labs are the fallback.

## Project Examples

| Project | Example |
|---|---|
| Machine Monitoring Agent | Edge AI detects anomalies and an agent summarizes events. |
| Smart Audio / IMU Classifier | TinyML classifies sound or activities and sends events to an agent. |
| AI-controlled Robot | An agent plans and issues bounded commands through safe robot tools. |
| Intelligent Digital Twin | Analyze data and system state from simulations or physical devices. |

Select a topic around Week 6. Submit a proposal, architecture, source code, test results and an online demo as announced. Integrate an agent, Edge AI and a communication interface. Do not use an LLM for direct real-time actuator control without a deterministic controller and safeguards.

[Assessment](ASSESSMENT.md) · [Getting Started](GETTING_STARTED.md)
