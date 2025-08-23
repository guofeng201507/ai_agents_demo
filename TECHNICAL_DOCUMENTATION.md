# AI Agents Demo - Technical Documentation

## Project Overview

This project is a comprehensive AI agents demonstration framework that showcases various implementations of intelligent agents using different AI models and techniques. The project includes examples of chain-of-thought reasoning, tool integration, web scraping, code interpretation, and multi-agent systems.

## Project Structure

```
ai_agents_demo/
├── agent_webpage_demo/         # Web interface for agents
├── free_agent/                 # Chain of thoughts and prompt management
├── prompts/                    # System prompts and templates
├── *.ipynb                     # Jupyter notebook demonstrations
└── *.py                        # Core agent implementations
```

## Python Files Documentation

### Core Agent Files

#### 1. `deep_thinking_agent.py`

**Purpose**: Implements a sophisticated deep thinking agent that can break down complex problems into steps and provide detailed reasoning.

**Key Methods**:

- `__init__(main_model, tool_model, flash_model)`: Initializes the agent with different models for different tasks
- `deep_think(question)`: Performs basic deep thinking with multiple iterations
- `deep_think_o1(question)`: Advanced deep thinking with OpenAI-style reasoning patterns
- `reflect_steps(question, deepthink_result)`: Reflects on and improves the thinking process
- `get_task_name(question)`: Generates appropriate task names for file saving
- `get_task_type(task)`: Determines if a task requires coding, text generation, or other outputs
- `elaborate_deep_think(question)`: Expands on deep thinking results with detailed explanations
- `elaborate_deep_think_coding(question)`: Special elaboration for coding tasks
- `work_flow(question)`: Main workflow that orchestrates the entire thinking process

**Usage**: This agent is designed for complex problem-solving that requires step-by-step reasoning and multiple iterations of thinking.

#### 2. `stock_ana_agent.py`

**Purpose**: Specialized agent for comprehensive stock analysis combining multiple data sources and analysis techniques.

**Key Methods**:

- `__init__(agent_name, model, temperature)`: Initializes the stock analysis agent
- `get_stock_index_by_stockname(stock_name)`: Converts stock names to market indices
- `get_stock_index(question)`: Extracts stock information from user questions
- `select_tools(question, tool_model)`: Intelligently selects appropriate analysis tools
- `comprehensive_analysis(question, model, test)`: Performs multi-module comprehensive stock analysis
- `work_flow(question, tool_model, ans_model)`: Main workflow for stock analysis tasks

**Usage**: This agent can analyze stocks from multiple angles including financial data, sentiment analysis, and market research.

#### 3. `free_agent/chain_of_thoughts.py`

**Purpose**: Implements chain-of-thought reasoning patterns for systematic problem-solving.

**Key Methods**:

- `__init__(agent_name, model, temperature, max_iter, custom_prompts, use_default)`: Initializes CoT agent with customizable parameters
- `generate_cot_prompt(question)`: Dynamically generates chain-of-thought prompts
- `get_prompt(question)`: Retrieves or generates appropriate prompts
- `get_answer_only(question)`: Gets simple answers without conversation context
- `chat(conversations)`: Manages conversational interactions
- `chat_yield(conversations)`: Provides streaming responses
- `get_cot_final_ans(final_iter_num)`: Generates final consolidated answers
- `get_cot_answer(question)`: Main method for chain-of-thought reasoning
- `optimize_result()`: Improves and refines results

**Usage**: This agent excels at breaking down complex problems into logical steps and reasoning through them systematically.

### Web Interface Files

#### 4. `agent_webpage_demo/app.py`

**Purpose**: Flask web application providing a real-time chat interface for AI agents.

**Key Methods**:

- `index()`: Serves the main web interface
- `handle_connect()`: Manages WebSocket connections
- `handle_question(data)`: Processes user questions and routes them to appropriate agents
- `get_ollama_ans(question, model)`: Interfaces with Ollama models for responses

**Usage**: Provides a user-friendly web interface for interacting with various AI agents in real-time.

#### 5. `agent_webpage_demo/ollama_agent.py`

**Purpose**: Specialized agent for stock sentiment analysis using web scraping and Ollama models.

**Key Methods**:

- `__init__(model)`: Initializes with Ollama model and web scraping capabilities
- `retry(retry_times, delay)`: Decorator for robust error handling
- `get_prompt(path)`: Loads prompt templates from files
- `get_driver()`: Sets up headless Chrome WebDriver for scraping
- `get_guba_comments(driver, stock, page)`: Scrapes stock discussion comments
- `get_comment_list(driver, stock, page)`: Extracts and processes comment lists
- `get_ollama_yield(messages, model)`: Streams responses from Ollama
- `get_stock_index_by_stockname(stock_name)`: Maps stock names to indices
- `get_stock_index(question)`: Extracts stock codes from questions
- `analyze_sentiment(question, page)`: Performs comprehensive sentiment analysis
- `analyze_sentiment_yield(question, page)`: Streams sentiment analysis results

**Usage**: This agent combines web scraping with AI analysis to provide real-time stock sentiment insights.

### Tool Files

#### 6. `agent_webpage_demo/tools/code_interpreter.py`

**Purpose**: Comprehensive code execution and debugging system with automatic error correction.

**Key Methods**:

- `get_coding_prompt(question)`: Generates prompts for code creation
- `get_coding_optimization_prompt(question)`: Creates prompts for code optimization
- `get_coding_correction_prompt(question, code, error)`: Generates error correction prompts
- `extract_python_code(text)`: Extracts Python code blocks from text
- `run_code(code, globals)`: Safely executes Python code with error handling
- `get_modified_code(question, pycode, result, model)`: Gets corrected code from AI
- `extract_python_code_with_delimiter(text)`: Extracts code with markdown delimiters
- `auto_code_running_modify(question, model, save_file_name)`: Complete automated coding workflow
- `test()`: Testing function with example usage

**Usage**: This tool enables AI agents to write, execute, debug, and optimize Python code automatically.

#### 7. `agent_webpage_demo/tools/json_tool.py`

**Purpose**: Robust JSON parsing utility for handling AI-generated JSON responses.

**Key Methods**:

- `get_json(text)`: Parses JSON from various text formats including markdown code blocks

**Usage**: Essential utility for extracting structured data from AI responses that may contain JSON in different formats.

### Prompt Management Files

#### 8. `prompts/deep_agent_prompts.py`

**Purpose**: Contains comprehensive prompt templates for deep thinking agents.

**Key Templates**:

- `DEEP_THINKING_AGENT_PROMPT_o1`: Advanced reasoning prompt template
- `EXAMPLE_CONTENT_WRITING`: Example of detailed content structure
- `TASK_DELEGATION_PROMPT`: Template for task classification
- `ELABORATE_DEEP_THINK_PROMPT`: Prompt for expanding on thoughts
- `ELABORATE_DEEP_THINK_PROMPT_CODING`: Specialized prompt for coding tasks
- `GET_TASK_NAME_PROMPT`: Template for generating task names
- `REFLECTION_PROMPT`: Template for self-reflection and improvement

**Usage**: These prompts guide AI agents through complex reasoning processes and ensure consistent high-quality outputs.

#### 9. `free_agent/prompts/chain_of_thoughts/cot_init_prompt.py`

**Purpose**: Initial prompt template for chain-of-thought reasoning.

**Key Features**:
- Establishes expert roles based on question domain
- Provides step-by-step workflow instructions
- Includes formatting requirements and constraints
- Emphasizes practical execution over theoretical discussion

#### 10. `free_agent/prompts/chain_of_thoughts/cot_final_prompt.py`

**Purpose**: Final consolidation prompt for chain-of-thought processes.

**Key Features**:
- Synthesizes all previous reasoning steps
- Requires complete, actionable outputs
- Supports both code and text generation tasks

#### 11. `free_agent/prompts/chain_of_thoughts/cot_optimize_prompt.py`

**Purpose**: Optimization prompt for improving existing solutions.

**Key Features**:
- Identifies areas for improvement
- Provides structured optimization suggestions
- Adapts to different types of content (code, text, etc.)

#### 12. `free_agent/prompts/chain_of_thoughts/cot_prompt_generate.py`

**Purpose**: Meta-prompt for generating custom chain-of-thought prompts.

**Key Features**:
- Analyzes question requirements
- Generates tailored prompt templates
- Includes domain-specific considerations

## Jupyter Notebook Documentation

### API Integration Notebooks

#### 1. `1.1 API-glm-4.ipynb`

**Purpose**: Demonstrates GLM-4 API integration with various capabilities.

**Key Cells**:
- **Text Generation**: Basic text generation with streaming output
- **Multi-turn Conversation**: Context-aware conversation management
- **Text to Vector**: Converting text to embeddings for similarity analysis
- **Image Recognition**: Using GLM-4V for image analysis
- **Function Calling**: Tool integration and function execution

**Learning Objectives**: Understanding how to integrate with GLM-4 API for various AI tasks.

#### 2. `1.2 API-NVIDIA.ipynb`

**Purpose**: Demonstrates NVIDIA API integration for AI model access.

**Key Features**:
- NVIDIA model configuration
- API authentication and usage
- Performance optimization techniques

### Tool Integration Notebooks

#### 3. `2.1 agent_tools_scrapy.ipynb`

**Purpose**: Demonstrates web scraping capabilities for AI agents.

**Key Cells**:
- **Market News Scraping**: Automated financial news collection
- **Sentiment Analysis**: AI-powered news sentiment classification
- **Data Processing**: Cleaning and structuring scraped data

**Learning Objectives**: Building AI agents that can gather and analyze real-time web data.

#### 4. `2.2 agent_tools-code-interpreter.ipynb`

**Purpose**: Showcases code interpretation and execution capabilities.

**Key Features**:
- Dynamic code generation
- Automatic error detection and correction
- Code optimization suggestions

### Advanced Agent Patterns

#### 5. `3.1 PE-chain_of_thought-Essay_Generate.ipynb`

**Purpose**: Demonstrates prompt engineering for essay generation using chain-of-thought.

**Key Features**:
- Structured writing prompts
- Step-by-step essay development
- Quality assessment and improvement

#### 6. `4.1 chain_of_thought_agent.ipynb`

**Purpose**: Complete implementation of chain-of-thought reasoning agent.

**Key Cells**:
- **CoT Agent Setup**: Initializing chain-of-thought agents
- **Problem Decomposition**: Breaking complex problems into steps
- **Iterative Reasoning**: Multi-step thinking processes
- **Result Synthesis**: Combining insights into final answers

**Learning Objectives**: Understanding how to implement systematic reasoning in AI agents.

#### 7. `4.2 CodingExpert.ipynb`

**Purpose**: Specialized agent for coding tasks with expertise-level capabilities.

**Key Features**:
- Advanced code generation
- Architecture design suggestions
- Code review and optimization

#### 8. `4.3 EssayAgent.ipynb`

**Purpose**: Dedicated agent for academic and professional writing.

**Key Features**:
- Research and citation management
- Structured argument development
- Style and tone adaptation

#### 9. `4.4 StockAgent-search+analysis.ipynb`

**Purpose**: Comprehensive stock analysis agent combining multiple data sources.

**Key Cells**:
- **Multi-source Data Collection**: Financial reports, sentiment analysis, market data
- **Integrated Analysis**: Combining quantitative and qualitative factors
- **Investment Recommendations**: Actionable insights and risk assessment

**Learning Objectives**: Building domain-specific agents that integrate multiple analytical approaches.

#### 10. `4.5 RAG_Basic.ipynb`

**Purpose**: Retrieval-Augmented Generation implementation for enhanced knowledge access.

**Key Features**:
- Document indexing and retrieval
- Context-aware response generation
- Knowledge base integration

#### 11. `4.6 DeepSearchAgent.ipynb`

**Purpose**: Advanced search agent with multi-source information gathering.

**Key Features**:
- Cross-platform search capabilities
- Information synthesis and ranking
- Automated research workflows

#### 12. `4.7 ollama-agent-analyze_essays.ipynb`

**Purpose**: Essay analysis agent using Ollama models for local processing.

**Key Features**:
- Local model deployment
- Academic writing analysis
- Feedback and improvement suggestions

### Multi-Tool Integration

#### 13. `AllTools多工具调用.ipynb`

**Purpose**: Demonstrates intelligent multi-tool selection and orchestration.

**Key Cells**:
- **Tool Selection Logic**: AI-driven tool choice based on task requirements
- **Workflow Orchestration**: Coordinating multiple tools for complex tasks
- **Information Synthesis**: Combining results from different sources
- **Dynamic Planning**: Adapting tool usage based on intermediate results

**Learning Objectives**: Creating agents that can autonomously select and combine tools to solve complex problems.

#### 14. `AllTools智能体.ipynb`

**Purpose**: Chinese language implementation of multi-tool intelligent agent.

**Key Features**:
- Chinese language processing
- Localized tool integration
- Cultural context awareness

## Usage Examples

### Basic Agent Interaction

```python
# Initialize a chain-of-thought agent
from free_agent.chain_of_thoughts import CoTAgent

agent = CoTAgent(model="glm-4", max_iter=10, temperature=0.7)
result = agent.get_cot_answer("How to build an LSTM model for stock prediction?")
```

### Stock Analysis

```python
# Use stock analysis agent
from stock_ana_agent import StockAgent

stock_agent = StockAgent("stock_analyzer")
analysis = stock_agent.work_flow("Analyze Apple stock performance")
```

### Deep Thinking

```python
# Use deep thinking agent for complex problems
from deep_thinking_agent import DeepThinkingAgent

deep_agent = DeepThinkingAgent("gpt-4", "gpt-3.5-turbo", "gpt-3.5-turbo")
result = deep_agent.work_flow("Design a comprehensive AI strategy for a startup")
```

### Web Interface

```python
# Run the web interface
from agent_webpage_demo.app import app

app.run(debug=True, port=3000)
```

## Key Features

1. **Multi-Model Support**: Integration with various AI models (GLM-4, GPT, Ollama, etc.)
2. **Tool Integration**: Comprehensive tool ecosystem for web scraping, code execution, and data analysis
3. **Chain-of-Thought Reasoning**: Systematic problem decomposition and reasoning
4. **Real-time Web Interface**: Interactive chat interface with streaming responses
5. **Domain Specialization**: Specialized agents for stocks, coding, writing, etc.
6. **Automated Error Correction**: Self-healing code execution with automatic debugging
7. **Multi-source Information Gathering**: Integration of web search, academic papers, and real-time data
8. **Flexible Prompt Engineering**: Customizable prompt templates for different tasks

## Best Practices

1. **Start Simple**: Begin with basic agent implementations before moving to complex multi-tool scenarios
2. **Use Appropriate Models**: Match model capabilities to task requirements (e.g., fast models for tool selection, powerful models for reasoning)
3. **Implement Error Handling**: Always include retry mechanisms and error recovery
4. **Test Iteratively**: Use the Jupyter notebooks to test individual components before integration
5. **Monitor Performance**: Track token usage and response times for optimization
6. **Customize Prompts**: Adapt prompt templates to your specific use cases and domains
7. **Leverage Streaming**: Use streaming responses for better user experience in interactive applications

## Troubleshooting

### Common Issues

1. **API Key Configuration**: Ensure all required API keys are properly set in environment variables
2. **Model Availability**: Verify that selected models are accessible and have sufficient quota
3. **Tool Dependencies**: Install all required packages for web scraping and data processing
4. **Memory Management**: Monitor memory usage for large document processing tasks
5. **Rate Limiting**: Implement appropriate delays and retry mechanisms for API calls

### Performance Optimization

1. **Model Selection**: Use lighter models for tool selection and heavier models for final analysis
2. **Caching**: Implement caching for frequently accessed data and responses
3. **Parallel Processing**: Utilize concurrent tool execution where appropriate
4. **Streaming**: Implement streaming for long-running tasks to improve user experience

This documentation provides a comprehensive overview of the AI Agents Demo project, detailing the functionality of each component and providing guidance for effective usage and customization.