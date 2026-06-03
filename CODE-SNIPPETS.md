# LLM Learning: Code Snippets & Ready-to-Use Templates

## Quick Copy-Paste Code for Common Tasks

---

## 1. Initialize OpenAI Client

### Simple Setup

```javascript
const OpenAI = require('openai')
require('dotenv').config()

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
})

// Ready to use!
console.log('OpenAI client initialized')
```

### With Error Handling

```javascript
const OpenAI = require('openai')
require('dotenv').config()

// Verify API key exists
if (!process.env.OPENAI_API_KEY) {
  console.error('ERROR: OPENAI_API_KEY not set in .env')
  process.exit(1)
}

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
})

console.log('✓ OpenAI client ready')
```

---

## 2. Simple Chat Request

### Basic Chat

```javascript
async function chat(userMessage) {
  const response = await openai.chat.completions.create({
    model: 'gpt-3.5-turbo',
    messages: [
      {
        role: 'user',
        content: userMessage,
      },
    ],
  })

  return response.choices[0].message.content
}

// Usage
const answer = await chat('What is an LLM?')
console.log(answer)
```

### With System Prompt

```javascript
async function chat(userMessage, systemPrompt) {
  const response = await openai.chat.completions.create({
    model: 'gpt-3.5-turbo',
    messages: [
      {
        role: 'system',
        content: systemPrompt || 'You are a helpful assistant.',
      },
      {
        role: 'user',
        content: userMessage,
      },
    ],
    temperature: 0.7,
    max_tokens: 500,
  })

  return response.choices[0].message.content
}

// Usage
const answer = await chat(
  'Explain quantum computing',
  'Explain everything in simple terms for a beginner',
)
console.log(answer)
```

---

## 3. Multi-turn Conversation

```javascript
class Conversation {
  constructor(systemPrompt = 'You are a helpful assistant.') {
    this.messages = [{ role: 'system', content: systemPrompt }]
  }

  async sendMessage(userMessage) {
    // Add user message
    this.messages.push({
      role: 'user',
      content: userMessage,
    })

    // Get response
    const response = await openai.chat.completions.create({
      model: 'gpt-3.5-turbo',
      messages: this.messages,
    })

    const assistantMessage = response.choices[0].message.content

    // Store response
    this.messages.push({
      role: 'assistant',
      content: assistantMessage,
    })

    return assistantMessage
  }

  getHistory() {
    return this.messages.filter((m) => m.role !== 'system')
  }
}

// Usage
const conv = new Conversation('You are a Python tutor')
console.log(await conv.sendMessage('What is a list?'))
console.log(await conv.sendMessage('How do I add items to it?'))
console.log(await conv.sendMessage('Show me an example'))
```

---

## 4. Streaming Response

```javascript
async function chatStreaming(userMessage) {
  const stream = await openai.chat.completions.create({
    model: 'gpt-3.5-turbo',
    messages: [
      {
        role: 'user',
        content: userMessage,
      },
    ],
    stream: true, // Enable streaming
  })

  let fullResponse = ''

  // Iterate through stream
  for await (const event of stream) {
    const chunk = event.choices[0].delta.content || ''
    process.stdout.write(chunk) // Print as it arrives
    fullResponse += chunk
  }

  console.log('\n')
  return fullResponse
}

// Usage
await chatStreaming('Write a short story about AI')
```

---

## 5. Express Server with Chat Endpoint

### Basic Server

```javascript
const express = require('express')
const OpenAI = require('openai')
require('dotenv').config()

const app = express()
const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
})

// Middleware
app.use(express.static('public'))
app.use(express.json())

// Chat endpoint
app.post('/api/chat', async (req, res) => {
  try {
    const { message } = req.body

    // Validate
    if (!message || message.trim() === '') {
      return res.status(400).json({ error: 'Message required' })
    }

    // Call OpenAI
    const response = await openai.chat.completions.create({
      model: 'gpt-3.5-turbo',
      messages: [
        { role: 'system', content: 'You are helpful' },
        { role: 'user', content: message },
      ],
    })

    // Return response
    res.json({
      response: response.choices[0].message.content,
    })
  } catch (error) {
    console.error('Error:', error)
    res.status(500).json({ error: 'Failed to process' })
  }
})

// Health check
app.get('/api/health', (req, res) => {
  res.json({ status: 'ok' })
})

// Start server
const PORT = process.env.PORT || 3000
app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`)
})
```

### With Database Storage

```javascript
const express = require('express')
const sqlite3 = require('sqlite3').verbose()
const OpenAI = require('openai')
require('dotenv').config()

const app = express()
const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
})

// Setup database
const db = new sqlite3.Database('chat.db')
db.run(`
  CREATE TABLE IF NOT EXISTS messages (
    id INTEGER PRIMARY KEY,
    user_id TEXT,
    role TEXT,
    content TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
  )
`)

// Middleware
app.use(express.json())

// Chat with memory
app.post('/api/chat', async (req, res) => {
  try {
    const { userId, message } = req.body

    if (!message) {
      return res.status(400).json({ error: 'Message required' })
    }

    // Get history
    const history = await new Promise((resolve, reject) => {
      db.all(
        'SELECT role, content FROM messages WHERE user_id = ? ORDER BY created_at DESC LIMIT 10',
        [userId],
        (err, rows) => {
          if (err) reject(err)
          else resolve(rows ? rows.reverse() : [])
        },
      )
    })

    // Build messages
    const messages = [
      { role: 'system', content: 'You are helpful' },
      ...history.map((r) => ({ role: r.role, content: r.content })),
      { role: 'user', content: message },
    ]

    // Get response
    const response = await openai.chat.completions.create({
      model: 'gpt-3.5-turbo',
      messages: messages,
    })

    const aiResponse = response.choices[0].message.content

    // Store in database
    db.run('INSERT INTO messages (user_id, role, content) VALUES (?, ?, ?)', [
      userId,
      'user',
      message,
    ])
    db.run('INSERT INTO messages (user_id, role, content) VALUES (?, ?, ?)', [
      userId,
      'assistant',
      aiResponse,
    ])

    res.json({ response: aiResponse })
  } catch (error) {
    console.error('Error:', error)
    res.status(500).json({ error: 'Failed to process' })
  }
})

const PORT = process.env.PORT || 3000
app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`)
})
```

---

## 6. HTML/CSS/JavaScript Frontend

### Basic Chat UI

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>AI Chat</title>
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
      }

      .container {
        width: 100%;
        max-width: 600px;
        height: 90vh;
        padding: 20px;
      }

      .chat-box {
        display: flex;
        flex-direction: column;
        height: 100%;
        background: white;
        border-radius: 15px;
        box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
        overflow: hidden;
      }

      .header {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        padding: 20px;
        text-align: center;
      }

      .messages {
        flex: 1;
        overflow-y: auto;
        padding: 20px;
        display: flex;
        flex-direction: column;
        gap: 15px;
      }

      .message {
        display: flex;
        margin-bottom: 10px;
      }

      .message p {
        padding: 12px 16px;
        border-radius: 10px;
        max-width: 80%;
        word-wrap: break-word;
        line-height: 1.5;
      }

      .message.user p {
        background: #667eea;
        color: white;
        margin-left: auto;
        border-bottom-right-radius: 0;
      }

      .message.ai p {
        background: #f0f0f0;
        color: #333;
        border-bottom-left-radius: 0;
      }

      .input-area {
        display: flex;
        padding: 15px;
        gap: 10px;
        border-top: 1px solid #eee;
      }

      #userInput {
        flex: 1;
        border: 2px solid #ddd;
        border-radius: 25px;
        padding: 10px 16px;
        font-size: 14px;
        outline: none;
      }

      #userInput:focus {
        border-color: #667eea;
      }

      #sendBtn {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        border: none;
        border-radius: 25px;
        padding: 10px 24px;
        cursor: pointer;
        font-weight: bold;
      }

      #sendBtn:hover {
        transform: scale(1.05);
      }
    </style>
  </head>
  <body>
    <div class="container">
      <div class="chat-box">
        <div class="header">
          <h1>🤖 AI Chat</h1>
        </div>

        <div class="messages" id="messages">
          <div class="message ai">
            <p>Hello! How can I help you?</p>
          </div>
        </div>

        <div class="input-area">
          <input
            type="text"
            id="userInput"
            placeholder="Type your message..."
            autocomplete="off"
          />
          <button id="sendBtn" onclick="sendMessage()">Send</button>
        </div>
      </div>
    </div>

    <script>
      async function sendMessage() {
        const input = document.getElementById('userInput')
        const message = input.value.trim()

        if (!message) return

        // Add to chat
        addMessage(message, 'user')
        input.value = ''

        try {
          // Send to server
          const response = await fetch('/api/chat', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ message }),
          })

          const data = await response.json()
          addMessage(data.response, 'ai')
        } catch (error) {
          addMessage('Error: ' + error.message, 'ai')
        }
      }

      function addMessage(text, sender) {
        const messagesDiv = document.getElementById('messages')
        const messageEl = document.createElement('div')
        messageEl.className = `message ${sender}`
        messageEl.innerHTML = `<p>${text}</p>`
        messagesDiv.appendChild(messageEl)
        messagesDiv.scrollTop = messagesDiv.scrollHeight
      }

      // Send on Enter key
      document.getElementById('userInput').addEventListener('keypress', (e) => {
        if (e.key === 'Enter') sendMessage()
      })

      // Focus on load
      window.addEventListener('load', () => {
        document.getElementById('userInput').focus()
      })
    </script>
  </body>
</html>
```

---

## 7. Error Handling Wrapper

```javascript
async function safeApiCall(fn, fallback = 'Sorry, something went wrong') {
  try {
    return await fn();
  } catch (error) {
    console.error('API Error:', error.message);

    // Handle specific errors
    if (error.status === 429) {
      return 'Rate limited. Please wait a moment and try again.';
    }

    if (error.status === 401) {
      return 'API key invalid. Please check configuration.';
    }

    if (error.message.includes('token')) {
      return 'Message too long. Please shorten your input.';
    }

    return fallback;
  }
}

// Usage
const result = await safeApiCall(
  () => openai.chat.completions.create({...})
);
```

---

## 8. Cost Tracking

```javascript
let totalCost = 0

async function trackedCall(messages) {
  const response = await openai.chat.completions.create({
    model: 'gpt-3.5-turbo',
    messages: messages,
  })

  // Calculate cost (GPT-3.5 pricing)
  const inputTokens = response.usage.prompt_tokens
  const outputTokens = response.usage.completion_tokens

  const inputCost = (inputTokens / 1000000) * 0.5
  const outputCost = (outputTokens / 1000000) * 1.5
  const callCost = inputCost + outputCost

  totalCost += callCost

  console.log(`This call: $${callCost.toFixed(4)}`)
  console.log(`Total used: $${totalCost.toFixed(4)}`)

  return response
}
```

---

## 9. Prompt Templates

### Email Writer

```javascript
async function generateEmail(topic, tone) {
  const prompt = `
Write a professional email about: ${topic}
Tone: ${tone}

Requirements:
- Start with appropriate greeting
- Clear subject line
- 3-4 main points
- Professional but friendly
- End with appropriate closing`

  return await chat(prompt)
}

// Usage
const email = await generateEmail(
  'Project deadline extension',
  'formal but understanding',
)
```

### Code Explainer

```javascript
async function explainCode(code) {
  const prompt = `
Explain this code line-by-line in simple terms:

\`\`\`
${code}
\`\`\`

- Explain what it does
- Identify the key concepts
- Suggest improvements if any`

  return await chat(prompt)
}
```

### Quiz Generator

```javascript
async function generateQuiz(topic, numQuestions = 3) {
  const prompt = `
Generate a ${numQuestions}-question quiz about ${topic}

Format:
Q1: [question]
A) [option A]
B) [option B]
C) [option C]
D) [option D]
Answer: [correct letter]

[Repeat for each question]`

  return await chat(prompt)
}
```

---

## 10. Data Processing

### Summarize Text

```javascript
async function summarize(text, length = 'short') {
  const lengthMap = {
    short: '1 paragraph (3-5 sentences)',
    medium: '3-4 paragraphs',
    long: 'detailed summary',
  }

  const prompt = `
Summarize this text in ${lengthMap[length]}:

${text}`

  return await chat(prompt)
}
```

### Extract Information

```javascript
async function extractInfo(text, fields) {
  const prompt = `
Extract the following information from the text below:
${fields.join(', ')}

Format as JSON.

Text:
${text}`

  const response = await chat(prompt)
  return JSON.parse(response)
}

// Usage
const info = await extractInfo('John Smith, age 30, works at Acme Corp', [
  'name',
  'age',
  'company',
])
// Returns: { name: 'John Smith', age: 30, company: 'Acme Corp' }
```

---

## 11. Validation & Input Checking

```javascript
function validateInput(input) {
  // Check not empty
  if (!input || input.trim() === '') {
    throw new Error('Input cannot be empty')
  }

  // Check reasonable length
  if (input.length > 10000) {
    throw new Error('Input too long (max 10000 chars)')
  }

  // Check no suspicious content
  if (input.includes('<?') || input.includes('%>')) {
    throw new Error('Suspicious content detected')
  }

  return input.trim()
}

// Usage
try {
  const clean = validateInput(userInput)
  const response = await chat(clean)
} catch (error) {
  console.error('Invalid input:', error.message)
}
```

---

## 12. Rate Limiting

```javascript
class RateLimiter {
  constructor(maxRequests, windowMs) {
    this.maxRequests = maxRequests;
    this.windowMs = windowMs;
    this.requests = [];
  }

  isAllowed() {
    const now = Date.now();
    // Remove old requests
    this.requests = this.requests.filter(
      time => now - time < this.windowMs
    );

    if (this.requests.length >= this.maxRequests) {
      return false;
    }

    this.requests.push(now);
    return true;
  }

  wait() {
    if (!this.isAllowed()) {
      const oldestRequest = this.requests[0];
      const waitTime = this.windowMs - (Date.now() - oldestRequest);
      return new Promise(r => setTimeout(r, waitTime));
    }
  }
}

// Usage
const limiter = new RateLimiter(10, 60000); // 10 requests per 60 seconds

async function callAPI() {
  await limiter.wait();
  return await openai.chat.completions.create({...});
}
```

---

## 13. Caching Responses

```javascript
class ResponseCache {
  constructor(ttl = 3600000) { // 1 hour default
    this.cache = new Map();
    this.ttl = ttl;
  }

  get(key) {
    const item = this.cache.get(key);
    if (!item) return null;

    if (Date.now() - item.time > this.ttl) {
      this.cache.delete(key);
      return null;
    }

    return item.value;
  }

  set(key, value) {
    this.cache.set(key, {
      value,
      time: Date.now(),
    });
  }

  clear() {
    this.cache.clear();
  }
}

// Usage
const cache = new ResponseCache();

async function cachedChat(message) {
  // Check cache
  const cached = cache.get(message);
  if (cached) {
    console.log('Cache hit!');
    return cached;
  }

  // Not in cache, call API
  const response = await openai.chat.completions.create({...});

  // Store in cache
  cache.set(message, response);

  return response;
}
```

---

## 14. Batch Processing

```javascript
async function batchProcess(items, processor, batchSize = 5) {
  const results = []

  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize)

    // Process batch in parallel
    const batchResults = await Promise.all(batch.map((item) => processor(item)))

    results.push(...batchResults)

    // Add delay between batches
    if (i + batchSize < items.length) {
      await new Promise((r) => setTimeout(r, 1000))
    }
  }

  return results
}

// Usage
const emails = ['topic1', 'topic2', 'topic3', 'topic4', 'topic5']
const results = await batchProcess(
  emails,
  async (topic) => await generateEmail(topic),
  2, // Process 2 at a time
)
```

---

## 15. Environment Setup (.env template)

```
# OpenAI Configuration
OPENAI_API_KEY=sk-proj-your-key-here
OPENAI_MODEL=gpt-3.5-turbo

# Anthropic Configuration (Optional)
ANTHROPIC_API_KEY=sk-ant-your-key-here

# Server Configuration
PORT=3000
NODE_ENV=development

# Database Configuration
DATABASE_URL=sqlite:///chat.db

# Optional Settings
DEBUG=false
MAX_TOKENS=500
TEMPERATURE=0.7
```

---

**Copy any of these snippets and modify for your needs!**

💡 **Tip:** Keep these templates in a separate file for quick reference while coding.
