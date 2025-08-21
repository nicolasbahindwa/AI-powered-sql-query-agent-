# 🤖 SQL Analysis Agent (Prototype)

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-Latest-green.svg)](https://langchain.com)
[![SQLite](https://img.shields.io/badge/SQLite-3.x-lightblue.svg)](https://sqlite.org)
[![LangSmith](https://img.shields.io/badge/LangSmith-Tracing-orange.svg)](https://smith.langchain.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-Workflows-purple.svg)](https://langchain.com/langgraph)

A **prototype** intelligent SQL analysis agent that demonstrates how to transform natural language questions into comprehensive data insights through automated SQL generation, execution, and analysis.

> **Note**: This is a prototype example showcasing how to build an agent that can query databases using natural language. Use this as a starting point for your own data analysis projects.

## 🎯 What This Prototype Demonstrates

This prototype shows how to build an intelligent data analysis agent that:

### 🔍 **Intelligent Question Processing**
- **Question Clarity Assessment**: Evaluates if your question is specific enough for accurate analysis
- **Smart Clarification**: Asks targeted follow-up questions when needed
- **Context Understanding**: Interprets business intent behind technical requests

### 🛠 **Automated SQL Generation**  
- **Natural Language to SQL**: Converts plain English questions into optimized SQL queries
- **Schema-Aware**: Understands database structure and relationships (Products, Sales, Inventory, Prices)
- **Best Practices**: Generates efficient, well-structured SQL with proper JOINs and filtering

### 📊 **Comprehensive Analysis**
- **Data Quality Assessment**: Evaluates the completeness and relevance of retrieved data
- **Statistical Insights**: Provides key metrics, averages, and trends
- **Business Intelligence**: Delivers actionable recommendations based on findings

### 🔄 **Human-in-the-Loop Feedback**
- **Interactive Clarification**: Requests feedback when data is insufficient
- **Iterative Improvement**: Refines analysis based on your input  
- **Quality Assurance**: Ensures meaningful results before final delivery

### 📋 **Rich Reporting**
- **Executive Summaries**: High-level overviews of key findings
- **Detailed Analysis**: In-depth breakdowns with specific numbers and trends
- **Markdown Tables**: Clean, formatted data presentations
- **Actionable Insights**: Business recommendations with data support

> **Perfect Starting Point**: This prototype provides a solid foundation for building more complex database querying agents for your specific domain and requirements.

---

## 🚀 Quick Start

### 1. Fork the Repository
```bash
# Fork this repository to your GitHub account, then clone it
git clone https://github.com/YOUR_USERNAME/sql-analysis-agent.git
cd sql-analysis-agent
```

### 2. Set Up Environment
```bash
# Create and activate a virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### 3. Install Dependencies
```bash
# Install all required packages
pip install -r requirements.txt
```

### 4. Configure Environment
```bash
# Copy the example environment file
cp .env.example .env

# Edit the .env file with your configuration
# At minimum, you need to set:
```

**Required API Keys:**
```bash
# OpenAI API Key (for GPT models)
OPENAI_API_KEY=sk-your-openai-api-key-here

# Anthropic API Key (for Claude models)  
ANTHROPIC_API_KEY=sk-ant-your-anthropic-api-key-here
```

**Optional but Recommended:**
```bash
# LangSmith for tracing and debugging
LANGSMITH_API_KEY=your-langsmith-api-key-here
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=sql-analysis-agent
```

### 5. Run the Agent
```bash
# Start the LangGraph development server
langgraph dev
```

The agent will be available at `http://localhost:3000` with an interactive interface for testing and visualization.

---

## 🔧 Configuration

### Environment Variables

The agent uses a comprehensive configuration system. Key settings include:

#### **API Configuration**
```bash
OPENAI_API_KEY=your-key-here          # Required for GPT models
ANTHROPIC_API_KEY=your-key-here       # Required for Claude models
LANGSMITH_API_KEY=your-key-here       # Optional: for tracing
```

#### **Database Settings**
```bash
# This prototype uses SQLite with products.db
# The database contains sample tables for demonstration:
# - Products (product_id, name, category)
# - Prices (price_id, product_id, price, start_date, end_date)  
# - Sales (sale_id, product_id, quantity, sale_date)
# - Inventory (inventory_id, product_id, quantity, last_updated)
```

#### **Agent Behavior**
```bash
MAX_FEEDBACK_CYCLES=3                 # Maximum clarification rounds
CLARITY_THRESHOLD=0.6                 # Question clarity threshold (0-1)
```

---

## 💡 Usage Examples

### Basic Data Analysis
```
User: "What are our top selling products this year?"

Agent: 
→ Assesses question clarity ✓
→ Generates SQL query ✓
→ Executes against database ✓
→ Provides comprehensive analysis with:
  - Executive summary
  - Top products table
  - Revenue insights
  - Recommendations
```

### Interactive Clarification
```
User: "Show me sales data"

Agent: "I need more details to analyze your sales data effectively.

Could you please specify:
- What time period you're interested in
- Which specific metrics (revenue, quantity, growth)  
- Any particular products or categories to focus on
- What type of analysis you need (trends, comparisons, summaries)

Example: 'Show me monthly revenue trends for Q4 2024' or 'Compare product category sales for this year vs last year'"
```

### Complex Analysis
```
User: "Analyze inventory levels and identify products that might need restocking"

Agent:
→ Generates multi-table JOIN query ✓
→ Analyzes current stock vs sales velocity ✓  
→ Identifies low-stock items ✓
→ Provides restocking recommendations ✓
```

---

## 🏗 Architecture

### Workflow Components

```mermaid
graph TD
    A[User Question] --> B[Process Input]
    B --> C[Assess Question Clarity]
    C --> D{Clear Enough?}
    D -->|No| E[Request Clarification]
    E --> F[Process Feedback]
    F --> C
    D -->|Yes| G[Rewrite Task]
    G --> H[Generate SQL]
    H --> I[Execute SQL]
    I --> J[Assess Data Quality]
    J --> K{Quality OK?}
    K -->|No| E
    K -->|Yes| L[Generate Analysis]
    L --> M[Return Results]
```

### Key Features

- **State Management**: Maintains conversation context and processing state
- **Error Handling**: Robust error recovery and user feedback
- **Quality Assurance**: Multiple validation checkpoints
- **Extensible Design**: Easy to add new data sources and analysis types

---

## 🛠 Development

### Project Structure
```
sql-analysis-agent/
├── core/
│   ├── llm_manager.py          # LLM provider management
│   └── config.py               # Configuration management
├── utils/
│   └── logger.py               # Enhanced logging utilities
├── logs/                       # Application logs
├── products.db                 # SQLite database (sample data)
├── langgraph.json             # LangGraph configuration
├── analyst.py                 # Main agent workflow
├── requirements.txt           # Python dependencies
└── .env                       # Environment variables
```

### Adding New Features

1. **New Analysis Types**: Extend the `answer_node` function in `analyst.py`
2. **Different Databases**: Modify database connection settings in `core/config.py`
3. **Custom Prompts**: Update prompt templates in respective nodes in `analyst.py`
4. **Enhanced Validation**: Add new validation rules in assessment nodes

### Extending the Prototype

This prototype can be extended to work with:
- **Different databases**: PostgreSQL, MySQL, etc.
- **Multiple data sources**: APIs, file uploads, real-time streams
- **Custom business logic**: Domain-specific analysis rules
- **Advanced visualizations**: Charts, graphs, dashboards
- **Production features**: Authentication, caching, monitoring

---

## 📋 Requirements

### System Requirements
- **Python**: 3.8 or higher
- **Memory**: 2GB RAM minimum (4GB recommended)
- **Storage**: 1GB free space for dependencies and logs

### API Requirements
- **OpenAI API Key**: For GPT model access
- **Anthropic API Key**: For Claude model access  
- **LangSmith Account**: Optional, for tracing and debugging

---

## 🤝 Contributing

We welcome contributions! Here's how to get started:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes** and add tests
4. **Commit your changes**: `git commit -m 'Add amazing feature'`
5. **Push to the branch**: `git push origin feature/amazing-feature`
6. **Open a Pull Request**

### Development Guidelines
- Follow PEP 8 style guidelines
- Add docstrings to all functions
- Include tests for new features
- Update documentation as needed

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🆘 Support

### Getting Help
- **Documentation**: Check this README and inline code comments
- **Issues**: Open a GitHub issue for bugs or feature requests
- **Discussions**: Use GitHub Discussions for questions and ideas

### Common Issues

**"No API key found"**
- Ensure your `.env` file has the correct API keys
- Check that the environment variables are properly loaded

**"Database connection failed"**
- Verify `products.db` exists in the root directory
- The prototype includes sample data - check if database file is present
- Ensure database file has proper read/write permissions

**"Module not found"**
- Run `pip install -r requirements.txt` to install dependencies
- Ensure virtual environment is activated

---

## 🙏 Acknowledgments

- **LangChain Team**: For the excellent framework and tools
- **Anthropic & OpenAI**: For powerful language models
- **Contributors**: Thanks to all who help improve this project

---

*This prototype demonstrates modern AI-powered database querying using LangGraph, LangChain, and state-of-the-art language models. Use it as a foundation to build production-ready data analysis solutions.*