# AgentLightning Demo Repository

This repository contains hands-on demonstrations of **AgentLightning**, a powerful framework for building, training, and optimizing AI agents.

## Overview

AgentLightning is a three-component architecture consisting of:
- **Algorithm**: The learning engine that optimizes agent behavior
- **Agent**: The executable code that performs tasks
- **Reward**: The evaluation function that measures performance

## Contents

### 📓 AgentLightningDemo.ipynb
A comprehensive Jupyter notebook featuring:

#### Hands-on Demo 1: Manual Prompt Search with OpenAI
- Demonstrates prompt optimization using AgentLightning
- Shows how to evaluate different system prompts on QA tasks
- Includes reward calculation and performance tracking

#### Hands-on Demo 2: Building a Trainable LLM Agent
- Illustrates creating custom agents that use LLMs
- Shows the training workflow with reward-based optimization
- Includes step-by-step testing and full trainer integration

#### Architecture Explanation
- Detailed breakdown of AgentLightning's three-component system
- Code examples showing how components interact
- Best practices for agent development

### 📸 screenshots/
Contains output screenshots from running the notebook demonstrations, showing:
- Prompt search results
- Agent training outputs
- Performance metrics and visualizations

## Getting Started

### Prerequisites
- Python 3.8+
- Jupyter Notebook
- OpenAI API key (for LLM demos)

### Installation
```bash
pip install agentlightning
```

### Running the Demos
1. Clone this repository
2. Install dependencies: `pip install agentlightning`
3. Set your OpenAI API key as an environment variable
4. Open `AgentLightningDemo.ipynb` in Jupyter
5. Run the cells sequentially to see the demonstrations

## Key Features Demonstrated

- **Prompt Optimization**: Automatically find the best system prompts for your tasks
- **Agent Training**: Build trainable agents that improve through reinforcement
- **Reward Engineering**: Design effective evaluation functions
- **Tracing & Monitoring**: Track agent performance with OpenTelemetry
- **Resource Management**: Handle LLM endpoints, models, and parameters

## Architecture Components

### Algorithm
The optimization engine that learns from agent performance and adjusts behavior.

### Agent
The core logic that processes tasks and generates outputs using available resources.

### Reward
The scoring function that evaluates agent outputs against expected results.

## Contributing

This repository focuses on educational demonstrations. For contributions to AgentLightning itself, please visit the main project repository.

## License

See the main AgentLightning project for licensing information.