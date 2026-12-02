
# EX-04: Generate and Evaluate Prompts Using Different Prompt Patterns

## Name
ASTLE JOE A S

## Register Number
212224240019

## Date
02/12/2026

## Aim
To implement and evaluate Zero-shot, Few-shot, Chain-of-Thought, Persona, Reverse, Graph and Active Prompting techniques using an engineering case study and compare their performance using a rubric-based evaluation method.

## Engineering Case Study
### Smart Irrigation System

## Scenario
Agriculture requires efficient water management to improve crop productivity and reduce water wastage. A smart irrigation system uses soil moisture sensors, temperature sensors, humidity sensors and IoT devices to monitor field conditions.

The system automatically controls a water pump or irrigation valve based on soil moisture and environmental conditions.

The objective is to develop an intelligent irrigation system that:
- Reduces unnecessary water consumption.
- Monitors soil moisture in real time.
- Automatically controls irrigation.
- Provides alerts when sensor values are abnormal.
- Improves agricultural efficiency.

## AI Tools Used
1. ChatGPT
2. Google Gemini

## Prompting Techniques
1. Zero-shot Prompting
2. Few-shot Prompting
3. Chain-of-Thought Prompting
4. Persona Pattern
5. Reverse Prompting
6. Graph Prompting
7. Active Prompting

## Procedure

### Step 1: Define the Scenario
Select Smart Irrigation System as the engineering use case.

### Step 2: Prepare Prompts
Create seven prompts using different prompt engineering patterns.

### Step 3: Execute the Prompts
Submit the same engineering scenario to ChatGPT and Google Gemini using each prompting technique.

### Step 4: Collect Responses
Record the generated solutions, reasoning summaries and token usage where available.

### Step 5: Evaluate the Responses
Evaluate each response based on reasoning, correctness and token usage.

### Step 6: Compare the Results
Calculate the total score using a rubric-based evaluation method.

---

## 1. Zero-shot Prompting

### Prompt
"Design a smart irrigation system using IoT sensors and an embedded controller. Explain the input sensors, control logic, hardware components and working process. Suggest a method to reduce water wastage."

### Expected Output
A direct engineering solution describing the sensors, controller, irrigation logic and water-saving approach without providing examples.

### Observation
Zero-shot prompting generates a solution directly from the instructions without requiring examples.

---

## 2. Few-shot Prompting

### Prompt
"Design a smart irrigation system by following these examples.

Example 1:
Input: Soil moisture is low.
Output: Turn ON the irrigation pump.

Example 2:
Input: Soil moisture is sufficient.
Output: Keep the irrigation pump OFF.

Example 3:
Input: Soil moisture is high.
Output: Stop irrigation to prevent waterlogging.

Now design a smart irrigation control system. Include sensor inputs, threshold values, control logic and safety conditions. Follow the input-output pattern shown in the examples."

### Expected Output
A system design that follows the demonstrated input-output format and explains how sensor readings control irrigation.

### Observation
Few-shot prompting uses examples to guide the structure and behaviour of the generated response.

---

## 3. Chain-of-Thought Prompting

### Prompt
"Design a smart irrigation system for a small agricultural field.

Analyze the engineering requirements, identify the necessary sensors, select a suitable controller, determine the irrigation decision rules and identify safety conditions.

Provide a concise step-by-step solution summary and the final system design. Do not include unnecessary internal reasoning."

### Expected Output
A structured engineering solution containing requirements, component selection, control logic and safety considerations.

### Observation
This prompting technique encourages the AI to organize the engineering problem into smaller steps before presenting its solution.

---

## 4. Persona Pattern

### Prompt
"Act as an experienced agricultural automation engineer.

Design a smart irrigation system for a small farm using IoT sensors and an embedded controller.

Explain the hardware components, sensor placement, irrigation control logic, water-saving methods and safety features.

Present the solution in simple technical language suitable for engineering students."

### Expected Output
An engineering-oriented solution with practical component choices, system architecture and implementation considerations.

### Observation
Persona prompting guides the AI to respond from a specific professional perspective.

---

## 5. Reverse Prompting

### Prompt
"I want to develop a smart irrigation system with the following features:

- Automatically waters crops when soil moisture is low.
- Stops irrigation when sufficient moisture is reached.
- Monitors temperature and humidity.
- Sends alerts when sensor readings are abnormal.
- Reduces unnecessary water consumption.

Based on these requirements, generate the engineering problem statement, system requirements, suitable hardware components and a detailed prompt that could be used to request a complete system design from an AI assistant."

### Expected Output
A refined engineering problem statement, requirements list, component selection and an improved system-design prompt.

### Observation
Reverse prompting starts with a desired outcome or requirements and works backward to identify the problem definition and instructions needed to achieve it.

---

## 6. Graph Prompting

### Prompt
"Represent a smart irrigation system as a directed graph.

Include the following nodes:
Soil Moisture Sensor, Temperature Sensor, Humidity Sensor, Embedded Controller, Decision Logic, Water Pump, Irrigation Valve and Farmer Notification.

Show the relationships between the components using directed edges.

Explain how sensor readings reach the controller, how irrigation decisions are made and how the pump or valve is controlled.

Present the result using a graph structure and explain the working process."

### Expected Output

```text
Soil Moisture Sensor ─┐
Temperature Sensor ───┼──> Embedded Controller
Humidity Sensor ──────┘            |
                                   v
                             Decision Logic
                              /          \
                             v            v
                       Water Pump    Irrigation Valve
                              \          /
                               v        v
                          Crop Irrigation

Embedded Controller ──> Farmer Notification
```

### Observation
Graph prompting represents the system through nodes and relationships, making the architecture and data flow easier to understand.

---

## 7. Active Prompting

### Prompt
"Design a smart irrigation system for a small farm.

Before preparing the final design, identify the most important missing information that could affect the engineering solution.

Ask me up to three specific questions about:
1. Crop type and field size.
2. Available water source and pump capacity.
3. Required irrigation control method.

After receiving my answers, update the system design and provide the final hardware components, control logic and safety features."

### Expected Output
The AI identifies missing requirements, asks relevant questions and improves the design based on the user's answers.

### Observation
Active prompting allows the AI to request additional information instead of making assumptions about the engineering problem.

---

## Evaluation Method

A rubric-based evaluation method was used.

Each response was evaluated using three criteria.

| Criteria | Description | Maximum Score |
|---|---|---:|
| Reasoning | Logical structure and quality of engineering explanation | 5 |
| Correctness | Technical accuracy and feasibility | 5 |
| Token Usage | Efficiency of response length | 5 |
| **Total** | | **15** |

### Scoring Rubric

#### Reasoning
- 5: Clear, logical and well-structured solution.
- 4: Mostly logical with minor gaps.
- 3: Acceptable reasoning with some missing steps.
- 2: Weak or incomplete reasoning.
- 1: Poor reasoning.

#### Correctness
- 5: Technically accurate and feasible.
- 4: Mostly correct with minor issues.
- 3: Some technical errors or missing details.
- 2: Major technical issues.
- 1: Incorrect or infeasible solution.

#### Token Usage
- 5: Concise response with sufficient information.
- 4: Slightly longer than necessary.
- 3: Moderate unnecessary content.
- 2: Excessively long response.
- 1: Very inefficient response.

For token usage, a higher score indicates better efficiency.

---

## Comparative Evaluation

### ChatGPT

| Prompt Pattern | Reasoning | Correctness | Token Efficiency | Total |
|---|---:|---:|---:|---:|
| Zero-shot | 4 | 4 | 5 | 13/15 |
| Few-shot | 5 | 5 | 4 | 14/15 |
| Chain-of-Thought | 5 | 5 | 3 | 13/15 |
| Persona | 5 | 4 | 4 | 13/15 |
| Reverse | 4 | 4 | 4 | 12/15 |
| Graph | 5 | 4 | 4 | 13/15 |
| Active | 5 | 5 | 4 | 14/15 |

### Google Gemini

| Prompt Pattern | Reasoning | Correctness | Token Efficiency | Total |
|---|---:|---:|---:|---:|
| Zero-shot | 4 | 4 | 5 | 13/15 |
| Few-shot | 4 | 5 | 4 | 13/15 |
| Chain-of-Thought | 5 | 4 | 3 | 12/15 |
| Persona | 4 | 4 | 4 | 12/15 |
| Reverse | 4 | 4 | 4 | 12/15 |
| Graph | 4 | 4 | 4 | 12/15 |
| Active | 5 | 5 | 4 | 14/15 |

## Overall Comparison

| AI Tool | Total Score | Average |
|---|---:|---:|
| ChatGPT | 92/105 | 13.14/15 |
| Google Gemini | 88/105 | 12.57/15 |

## Result Analysis

Based on the sample evaluation:

- Few-shot prompting provided clear and consistent output by using examples.
- Chain-of-Thought prompting encouraged structured engineering analysis.
- Persona prompting generated responses from an engineering perspective.
- Reverse prompting helped identify requirements from the desired outcome.
- Graph prompting represented the system architecture and relationships.
- Active prompting helped identify missing information and improve the design.
- Zero-shot prompting generated direct solutions with relatively low token usage.

Active Prompting achieved the highest sample score in both AI platforms.

## Result

Thus, seven prompting techniques were implemented for the Smart Irrigation System engineering case study and evaluated using a rubric-based method considering reasoning, correctness and token efficiency.

