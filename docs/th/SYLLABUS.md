# Course Syllabus

[Home](../../README.md) · [English](../en/SYLLABUS.md)

## Course Description

หลักการและกระบวนการทางวิศวกรรมในการออกแบบ พัฒนา ทดสอบ และประยุกต์ใช้ AI Agent และ Edge AI ครอบคลุม LLMs, Tool Calling, Agent Architecture, Planning, Memory, MCP, Skills, RAG, Agent Harness, Multi-Agent Systems, Machine Learning, Signal Processing, Model Optimization และ TinyML รวมถึงการบูรณาการกับ Embedded Systems, AIoT, Digital Twin และ Robotics โดยเน้นการปฏิบัติและการแก้ปัญหาทางวิศวกรรมอย่างรับผิดชอบ

## Course Learning Outcomes

| CLO | Learning outcome |
|---|---|
| CLO1 | อธิบายหลักการและออกแบบ พัฒนา และทดสอบ AI Agent ที่ใช้ LLM, Tools, Memory และ MCP ได้ |
| CLO2 | พัฒนา ประเมิน ปรับแต่ง และ Deploy ML Model บนอุปกรณ์ Edge โดยพิจารณาข้อจำกัดด้านทรัพยากรและ Latency ได้ |
| CLO3 | บูรณาการ AI Agent และ Edge AI กับระบบ IoT, Embedded Systems หรือ Robotics พร้อมทดสอบและนำเสนอผลได้ |

## Weekly Schedule

| Week | Topic | Theory | Hands-on Activity / Deliverable |
|---|---|---|---|
| 1 | AI & LLM Fundamentals | AI, ML, Deep Learning, LLM, Token, Context, API | ตั้งค่า Python; เรียก LLM API; ทดลอง Prompt และ Structured Output; Simple AI Assistant |
| 2 | Tool Calling | Function Calling, JSON Schema, Validation, External API | สร้าง Calculator, File Reader และ Sensor Data Tools; ทดสอบ Tool Selection |
| 3 | Agent Architecture | Agent Loop, Planning, Action, Observation, State, Memory, Human-in-the-loop | สร้าง Agent Loop โดยไม่พึ่ง Framework; จำกัดจำนวนขั้นตอนและทดสอบเงื่อนไขหยุด; **Quiz 1 (Onsite)** |
| 4 | MCP, Knowledge & Skills | MCP Client/Server, Tools, Resources, Prompts, Skills, RAG | สร้าง MCP Server อย่างง่าย; เชื่อม Agent กับเอกสารและ Tools |
| 5 | Agent Harness & Multi-Agent | Runtime, Instructions, Orchestration, Delegation, Permissions, Logging | สร้าง Minimal Harness และ Planner/Worker/Reviewer Workflow |
| 6 | Agent Application Engineering | Evaluation, Reliability, Latency, Cost, Prompt Injection | ทดสอบ Agent Application ด้วย Test Cases; **Mini-project 1; Quiz 2 (Onsite)** |
| 7 | Edge AI & Sensor Data | Edge Computing, Sampling, ADC, DSP, FFT, Feature Extraction | อ่าน IMU/Audio Dataset; สร้าง Feature Pipeline และ Dataset |
| 8 | Machine Learning for Edge Devices | Classification, Regression, Training/Validation/Test, Confusion Matrix, F1, Quantization | Train และ Evaluate Model; เปรียบเทียบขนาดและความแม่นยำ |
| 9 | Embedded AI & TinyML | Model Conversion, MCU Inference, RAM/Flash, Latency | Deploy โมเดลบน ESP32 หรือใช้ทางเลือกที่ผู้สอนกำหนด; วัดประสิทธิภาพ; **Mini-project 2; Quiz 3 (Onsite)** |
| 10 | AIoT & Digital Twin | Serial, MQTT, WebSocket, REST, Streaming, Event-driven Systems | ส่งข้อมูล Inference ไปยัง Dashboard และสร้าง Digital Twin อย่างง่าย |
| 11 | Robotics & Physical AI | Perception, Reasoning, Action, Real-time Control, Safety | สร้าง Agent Tools อ่านสถานะและสั่งงานจำลองผ่านคำสั่งภาษาธรรมชาติ โดยมีขอบเขตคำสั่งและ Safety Interlock |
| 12 | Intelligent Systems Integration | Architecture, Testing, Trade-offs, Responsible AI | สาธิต Integrated Project, ส่ง Code, Diagram และผลทดสอบทาง Online; **Quiz 4 (Onsite)** |

ทุกสัปดาห์สอน Online; เข้า Campus เฉพาะ Quiz 4 ครั้ง สัปดาห์ที่ระบุเป็นแผนเบื้องต้น

## Weekly Learning Structure

ตัวอย่างสำหรับเวลาเรียน Online 3 ชั่วโมง (รอยืนยัน): Theory 45 นาที, Interactive Demonstration 30 นาที, Guided Lab 75 นาที และ Challenge/Discussion 30 นาที โดยแยกเวลา Quiz ตามตารางจริง

## Teaching Platforms

- **TERNION Forge:** Markdown Lessons, Executable Code, Labs และ Interactive Learning ตามความพร้อม
- **TERNION Platform:** SDK และ Interactive Components ตามความพร้อม
- **TERNION Universe:** Visualization, Simulation และ Digital Twin ตามความพร้อม
- **Robot OS:** Sensor Streaming, Hardware Integration และ Robotics ตามความพร้อม
- **Python / ESP32:** Agent Development, Machine Learning และ Embedded AI; มี Python-based Labs สำรอง

## Project Examples

| Project | Example |
|---|---|
| Machine Monitoring Agent | Edge AI ตรวจจับความผิดปกติ และ Agent สรุปผล |
| Smart Audio / IMU Classifier | TinyML จำแนกเสียงหรือกิจกรรม พร้อมส่ง Event ให้ Agent |
| AI-controlled Robot | Agent วางแผนและสั่งงาน Robot ผ่าน Tools ที่มี Safety Constraints |
| Intelligent Digital Twin | วิเคราะห์ข้อมูลและสถานะจาก Simulation หรืออุปกรณ์จริง |

เริ่มเลือกหัวข้อประมาณ Week 6; ส่ง Proposal, Architecture, Source Code, Test Results และ Online Demo ตามรายละเอียดที่จะประกาศ เน้นการบูรณาการ Agent, Edge AI และ Communication Interface ไม่ให้ LLM ควบคุม actuator แบบ real-time โดยตรงโดยไม่มี deterministic controller และ safeguards

[Assessment](ASSESSMENT.md) · [Getting Started](GETTING_STARTED.md)
