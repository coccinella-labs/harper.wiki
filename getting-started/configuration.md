# Configuration Guide

Harper can be configured using environment variables or a configuration file. This guide covers all available configuration options.

## Configuration Methods

### 1. Environment Variables
Set these in your shell or `.env` file:

```bash
# Required: Choose one provider
OPENAI_API_KEY=your_openai_key
# OR
SAMBASTUDIO_API_KEY=your_sambanova_key
# OR
GEMINI_API_KEY=your_gemini_key

# Optional settings
HARPER_LOG_LEVEL=info  # debug, info, warn, error
HARPER_MODEL=gpt-4     # Model to use (provider-specific)
HARPER_TEMPERATURE=0.7 # 0.0 to 1.0
HARPER_MAX_TOKENS=2048 # Maximum tokens to generate
```

### 2. Configuration File
Create `~/.config/harper/config.toml`:

```toml
[provider]
# Choose one provider
openai_api_key = "your_openai_key"
# OR
sambastudio_api_key = "your_sambanova_key"
# OR
gemini_api_key = "your_gemini_key"

[model]
name = "gpt-4"  # Model name
max_tokens = 2048
temperature = 0.7

[ui]
theme = "dark"  # or "light"
show_timestamps = true

[storage]
database_path = "~/.local/share/harper/harper.db"
conversation_history = 30  # days to keep history
```

## Provider-Specific Configuration

### OpenAI
```toml
[provider]
openai_api_key = "sk-..."

[model]
name = "gpt-4-turbo"
```

### SambaNova
```toml
[provider]
sambastudio_api_key = "your_api_key"
sambastudio_base_url = "https://api.sambanova.ai"

[model]
name = "Meta-Llama-3.2-1B-Instruct"
```

### Google Gemini
```toml
[provider]
gemini_api_key = "your_api_key"

[model]
name = "gemini-1.5-pro"
temperature = 0.9
```

## Environment Variables Reference

### Core Settings
- `HARPER_LOG_LEVEL`: Logging level (default: info)
- `HARPER_CONFIG_PATH`: Path to config file (default: ~/.config/harper/config.toml)
- `HARPER_DATA_DIR`: Directory for data storage (default: ~/.local/share/harper)

### Provider Settings
- `OPENAI_API_KEY`: OpenAI API key
- `SAMBASTUDIO_API_KEY`: SambaNova API key
- `GEMINI_API_KEY`: Google Gemini API key

### Model Settings
- `HARPER_MODEL`: Model name (default varies by provider)
- `HARPER_TEMPERATURE`: 0.0 to 1.0 (default: 0.7)
- `HARPER_MAX_TOKENS`: Maximum tokens to generate (default: 2048)

## Verifying Configuration

Check your current configuration:
```bash
harper config show
```

Test your configuration:
```bash
harper config test
```

## Security Considerations

- Never commit your API keys to version control
- Use environment variables in production
- Restrict file permissions for config files:
  ```bash
  chmod 600 ~/.config/harper/config.toml
  ```
