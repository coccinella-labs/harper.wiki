# Quick Start Guide

Get up and running with Harper in minutes!

## First-Time Setup

1. **Install Harper** (if not already installed):
   ```bash
   cargo install harper-ai
   ```

2. **Configure your API key**:
   ```bash
   mkdir -p ~/.config/harper
   echo "OPENAI_API_KEY=your_api_key_here" > ~/.config/harper/config.toml
   ```
   
   Or use the interactive setup:
   ```bash
   harper setup
   ```

## Basic Usage

### Starting a New Session
```bash
harper
```

### Chat with the AI
Simply type your message and press Enter:
```
Hello! How can I help you today?
```

### Execute Shell Commands
Prefix commands with `!` to execute them:
```
!ls -la
```

### Web Search
Perform web searches with:
```
/search What's the weather like today?
```

### Save and Load Conversations
```
/save my_conversation
/load my_conversation
```

## Example Workflow

1. Start Harper:
   ```bash
   harper
   ```

2. Ask a question:
   ```
   How do I list all files in a directory sorted by size?
   ```

3. Execute the suggested command:
   ```
   !ls -laSh
   ```

4. Save your session:
   ```
   /save my_work
   ```

## Next Steps
- Learn about [AI Providers](user-guide/ai-providers.md)
- Explore [Advanced Features](user-guide/advanced-features.md)
- Check out the [Command Reference](user-guide/commands.md)
