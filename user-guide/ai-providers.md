# AI Providers

Harper supports multiple AI providers, each with its own strengths and capabilities. This guide helps you choose and configure the right provider for your needs.

## Supported Providers

| Provider | Best For | Free Tier | Rate Limits |
|----------|----------|-----------|-------------|
| OpenAI | General purpose, code generation | ❌ No | [OpenAI Limits](https://platform.openai.com/docs/guides/rate-limits) |
| SambaNova | Open-source models, privacy | ✅ Yes | [SambaNova Docs](https://docs.sambanova.ai) |
| Google Gemini | Multimodal, long context | ✅ Limited | [Gemini Quotas](https://ai.google.dev/pricing) |

## Provider Comparison

### OpenAI
**Models:**
- `gpt-4-turbo` (recommended)
- `gpt-4`
- `gpt-3.5-turbo`

**Features:**
- Strong code generation
- Good reasoning capabilities
- Fast response times

**Configuration:**
```toml
[provider]
openai_api_key = "your_api_key"

[model]
name = "gpt-4-turbo"
temperature = 0.7
```

### SambaNova
**Models:**
- `Meta-Llama-3.2-1B-Instruct`
- `Llama-2-70b-chat`
- `CodeLlama-34b-instruct`

**Features:**
- Open-weight models
- Self-hosted options
- Good for privacy-sensitive applications

**Configuration:**
```toml
[provider]
sambastudio_api_key = "your_api_key"
sambastudio_base_url = "https://api.sambanova.ai"

[model]
name = "Meta-Llama-3.2-1B-Instruct"
```

### Google Gemini
**Models:**
- `gemini-1.5-pro` (recommended)
- `gemini-1.5-flash`
- `gemini-1.0-pro`

**Features:**
- Multimodal capabilities
- Long context (up to 1M tokens)
- Strong reasoning

**Configuration:**
```toml
[provider]
gemini_api_key = "your_api_key"

[model]
name = "gemini-1.5-pro"
temperature = 0.7
```

## Switching Providers

### Using Environment Variables
```bash
# Switch to OpenAI
export OPENAI_API_KEY=your_key
unset SAMBASTUDIO_API_KEY GEMINI_API_KEY

# Or switch to SambaNova
export SAMBASTUDIO_API_KEY=your_key
unset OPENAI_API_KEY GEMINI_API_KEY
```

### Using Config File
Edit `~/.config/harper/config.toml` and comment/uncomment the desired provider.

## Advanced Configuration

### Custom Endpoints
For self-hosted models or custom deployments:

```toml
[provider]
openai_api_key = "your_key"
openai_base_url = "https://your-custom-endpoint.com/v1"
```

### Fallback Providers
Configure fallback providers in `config.toml`:

```toml
[provider]
primary = "openai"
fallback = "gemini"

[provider.openai]
api_key = "your_openai_key"

[provider.gemini]
api_key = "your_gemini_key"
```

## Troubleshooting

### Common Issues
1. **API Key Not Working**
   - Verify the key is correct
   - Check for extra spaces or special characters
   - Ensure your account has sufficient credits

2. **Rate Limits**
   - Reduce request frequency
   - Upgrade your API plan if needed
   - Implement retry logic in your application

3. **Model Not Available**
   - Check the model name spelling
   - Verify the model is available in your region
   - Update to the latest version of Harper

For additional help, check the [Troubleshooting Guide](troubleshooting.md).
