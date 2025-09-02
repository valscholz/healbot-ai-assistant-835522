# HelloBot — Simple Greeting Agent

Many applications need a fast, consistent, and deterministic way to greet users without building full conversational logic. HelloBot solves this by returning a simple, clean 'Hello' greeting, optionally personalized with a provided name, in a single, immediate response.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

## Usage

```bash
python run.py "Your input message here"
```

## Development

This agent is built using the OpenAI Agents SDK and follows canonical patterns from the official documentation.

### Files
- `agent.py` - Main agent implementation
- `run.py` - Command-line interface
- `requirements.txt` - Dependencies
- `.env.example` - Environment configuration template
