# References

This folder contains reference implementations and test pages for different summarization APIs.

## Files

### chrome-built-in-ai.html
Test page for Chrome's built-in Summarizer API. This demonstrates the usage of Chrome's experimental AI features for text summarization.

**Features:**
- Uses Chrome's native Summarizer API
- Availability checking
- Model download functionality
- Summary types: Key Points, TL;DR, Teaser, Headline
- Output formats: Markdown, Plain Text
- Summary lengths: Short, Medium, Long
- Both standard and streaming summarization

**Requirements:**
- Chrome browser with AI features enabled
- No API key required

### claude-api.html
Test page for Claude API text summarization. This provides a simple interface to test Claude's summarization capabilities via the Anthropic API.

**Features:**
- API key configuration
- Model selection (Claude 3.5 Sonnet, Haiku, Opus)
- Summary types: Key Points, TL;DR, Teaser, Headline
- Configurable max tokens
- Both standard and streaming responses
- Real-time status updates

**Requirements:**
- Valid Claude API key (get one at https://console.anthropic.com/)
- Modern browser with fetch API support

**Usage:**
1. Open `claude-api.html` in a web browser
2. Enter your Claude API key (starts with `sk-ant-...`)
3. Enter or modify the text to summarize
4. Select model and summary type
5. Click "Summarize" for complete response or "Summarize (Streaming)" for real-time streaming

**API Reference:**
- Endpoint: `https://api.anthropic.com/v1/messages`
- Documentation: https://docs.anthropic.com/
