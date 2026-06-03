# LLM Learning: Extended Troubleshooting & FAQ Guide

## Troubleshooting Index

- [Setup Issues](#setup-issues)
- [API & Integration Issues](#api--integration-issues)
- [Performance Issues](#performance-issues)
- [Quality Issues](#quality-issues)
- [Cost Issues](#cost-issues)
- [Deployment Issues](#deployment-issues)

---

## SETUP ISSUES

### Problem: Node.js won't install

**Symptoms:**

```
Error: npm: command not found
or
Error: node is not recognized
```

**Solutions:**

1. **Check if actually installed:**

   ```bash
   node --version
   npm --version
   ```

   If these fail:

2. **Download from nodejs.org**
   - Windows: Download .msi installer
   - Mac: Download .pkg or use Homebrew
   - Linux: Use package manager

3. **Add to PATH (if needed)**

   ```bash
   # Windows - restart terminal after installing
   # Mac/Linux - usually automatic
   ```

4. **Verify installation:**
   ```bash
   node --version  # Should print v18.x.x or higher
   npm --version   # Should print 9.x.x or higher
   ```

---

### Problem: `.env` file not loading

**Symptoms:**

```
Error: Cannot read property 'apiKey' of undefined
or
error_code: 'invalid_api_key'
```

**Solutions:**

1. **Check .env file exists:**

   ```bash
   # Should be in your project root directory
   ls -la | grep .env  # Mac/Linux
   dir | find .env     # Windows
   ```

2. **Check file content:**

   ```
   # Correct:
   OPENAI_API_KEY=sk-proj-abc123xyz...

   # Wrong (has spaces):
   OPENAI_API_KEY = sk-proj-abc123xyz...

   # Wrong (quotes):
   OPENAI_API_KEY = "sk-proj-abc123xyz..."
   ```

3. **Add require at TOP of file:**

   ```javascript
   // Must be FIRST line of code
   require('dotenv').config()

   // Then use
   const apiKey = process.env.OPENAI_API_KEY
   ```

4. **Install dotenv if missing:**
   ```bash
   npm install dotenv
   ```

---

### Problem: Can't connect to local Ollama

**Symptoms:**

```
Error: connect ECONNREFUSED 127.0.0.1:11434
or
Error: Cannot reach http://localhost:11434
```

**Solutions:**

1. **Is Ollama running?**

   ```bash
   # Mac/Linux - check if service running
   ps aux | grep ollama

   # If not, start it:
   ollama serve
   ```

2. **Test connection:**

   ```bash
   curl http://localhost:11434/api/tags
   # Should return list of models
   ```

3. **Check port:**

   ```bash
   # If port 11434 in use, Ollama uses different port
   # Check Ollama settings
   ```

4. **Windows specific:**
   - Ollama Desktop must be running
   - Check system tray for Ollama icon
   - Click to start if not running

---

## API & INTEGRATION ISSUES

### Problem: Invalid API Key

**Symptoms:**

```
Error: Invalid API key provided
or
error_code: 'invalid_api_key'
```

**Solutions:**

1. **Get correct key:**
   - OpenAI: platform.openai.com/account/api-keys
   - Anthropic: console.anthropic.com/account/keys
   - Copy ENTIRE key

2. **Check format:**

   ```
   ✓ Correct: sk-proj-abc123xyz...123
   ✗ Wrong: sk-proj-abc123xyz...123  (extra space at end)
   ✗ Wrong: sk-proj-***...***  (obscured)
   ```

3. **Verify in code:**

   ```javascript
   console.log(process.env.OPENAI_API_KEY)
   // Should print full key, not undefined
   ```

4. **Key expired?**
   - Log in to service
   - Check API keys page
   - Generate new key if needed
   - Update .env file

5. **Using free trial?**
   - Trial keys sometimes have limits
   - May have expired
   - Upgrade to paid if needed

---

### Problem: Rate Limit Exceeded

**Symptoms:**

```
Error 429: Rate limit exceeded
or
Too many requests
```

**Solutions:**

1. **Understand limits:**
   - Free tier: Very limited
   - Paid tier: 3-60 requests/minute depending on model
   - Check your tier: account.openai.com/account/billing/limits

2. **Add delay between requests:**

   ```javascript
   // Simple delay
   async function delay(ms) {
     return new Promise((r) => setTimeout(r, ms))
   }

   // Use it
   await api.call()
   await delay(1000) // Wait 1 second
   await api.call()
   ```

3. **Batch requests:**

   ```javascript
   // Instead of individual requests:
   for (let query of queries) {
     await api.call(query) // ❌ Too fast
   }

   // Do this:
   for (let query of queries) {
     await api.call(query)
     await delay(500) // ✓ Delay between
   }
   ```

4. **Upgrade your plan:**
   - More requests allowed with paid account
   - May be easiest solution

---

### Problem: Token Limit Exceeded

**Symptoms:**

```
Error: This model's maximum context length is 4096 tokens, but you requested ...
or
Error: Model max tokens exceeded
```

**Solutions:**

1. **Understand your limit:**

   ```
   GPT-3.5: 4,096 tokens
   GPT-4: 8,192 tokens
   GPT-4-32k: 32,768 tokens
   Claude: 100,000 tokens
   ```

2. **Calculate your usage:**

   ```javascript
   // After API call, check:
   console.log(response.usage)
   // Shows: prompt_tokens, completion_tokens, total_tokens
   ```

3. **Reduce max_tokens:**

   ```javascript
   // Instead of:
   max_tokens: 2000

   // Use:
   max_tokens: 500
   ```

4. **Trim your history:**

   ```javascript
   // Don't send all messages:
   const allMessages = [...];  // 100 messages

   // Send only recent:
   const messages = allMessages.slice(-10);  // Last 10
   ```

5. **Compress input:**

   ```javascript
   // Instead of full text:
   const fullText = /* 10-page document */;

   // Summarize first:
   const summary = await summarize(fullText);
   // Then use summary
   ```

6. **Use larger model:**
   ```javascript
   // Use a model with larger context:
   model: 'gpt-4-turbo' // 128K tokens
   // (But more expensive)
   ```

---

### Problem: Response is Empty or Null

**Symptoms:**

```
response is null
or
Cannot read property 'choices' of null
or
Empty response received
```

**Solutions:**

1. **Check response structure:**

   ```javascript
   console.log(JSON.stringify(response, null, 2))
   // See actual structure
   ```

2. **Verify API call succeeded:**

   ```javascript
   const response = await openai.chat.completions.create({...});

   if (!response) {
     console.log('No response');
     return;
   }

   if (!response.choices || response.choices.length === 0) {
     console.log('No choices in response');
     return;
   }

   const message = response.choices[0].message.content;
   console.log(message);
   ```

3. **Check for errors:**
   ```javascript
   try {
     const response = await openai.chat.completions.create({...});

     if (response.error) {
       console.log('Error from API:', response.error);
       return;
     }

     // Continue...
   } catch (error) {
     console.log('Exception:', error);
   }
   ```

---

## PERFORMANCE ISSUES

### Problem: API Calls Are Very Slow

**Symptoms:**

```
Takes 10+ seconds to get response
or
Timeout errors
```

**Solutions:**

1. **Check network:**

   ```bash
   # Test internet speed
   ping google.com
   # Should be <100ms
   ```

2. **It's normal sometimes:**
   - OpenAI API can be slow
   - Models take time to generate
   - 2-5 seconds is typical
   - 10+ seconds is slow

3. **Use streaming (faster perceived):**

   ```javascript
   // Standard - wait for full response
   const response = await client.chat.completions.create({...});

   // Streaming - get response piece by piece
   const stream = await client.chat.completions.create({
     stream: true,
     ...
   });

   for await (const event of stream) {
     process.stdout.write(
       event.choices[0].delta.content || ''
     );
   }
   ```

4. **Reduce model complexity:**

   ```javascript
   // Slower:
   model: 'gpt-4'

   // Faster:
   model: 'gpt-3.5-turbo'
   ```

5. **Set timeout:**

   ```javascript
   // Fail after 30 seconds instead of hanging forever
   const controller = new AbortController();
   const timeoutId = setTimeout(
     () => controller.abort(),
     30000  // 30 seconds
   );

   try {
     const response = await openai.chat.completions.create(
       {...},
       { signal: controller.signal }
     );
   } catch (error) {
     if (error.name === 'AbortError') {
       console.log('Request timed out');
     }
   } finally {
     clearTimeout(timeoutId);
   }
   ```

---

### Problem: Server Crashes or Hangs

**Symptoms:**

```
Process exits unexpectedly
or
Server stops responding
or
CPU usage goes to 100%
```

**Solutions:**

1. **Add logging:**

   ```javascript
   console.log('[START] Processing request')

   const response = await api.call()
   console.log('[MIDDLE] Got response')

   return response
   console.log('[END] Sending response') // Might not reach
   ```

2. **Check for infinite loops:**

   ```javascript
   // BAD - infinite loop:
   while (true) {
     const response = await api.call()
     // Never breaks!
   }

   // GOOD - with exit condition:
   let retries = 0
   while (retries < 3) {
     const response = await api.call()
     if (response) break
     retries++
   }
   ```

3. **Check memory usage:**

   ```bash
   # On Mac/Linux:
   top  # Press 'q' to quit
   # Look for memory usage

   # On Windows:
   # Task Manager > Performance > Memory
   ```

4. **Memory leak check:**

   ```javascript
   // Don't accumulate data:
   let data = []

   app.post('/api/call', async (req, res) => {
     data.push(req.body) // ❌ Grows forever
   })

   // Instead:
   app.post('/api/call', async (req, res) => {
     const result = processData(req.body)
     // Don't store
     res.json(result)
   })
   ```

5. **Add error handling:**

   ```javascript
   process.on('uncaughtException', (error) => {
     console.error('Uncaught Exception:', error)
     process.exit(1) // Exit gracefully
   })

   process.on('unhandledRejection', (reason) => {
     console.error('Unhandled Rejection:', reason)
     process.exit(1)
   })
   ```

---

## QUALITY ISSUES

### Problem: LLM Gives Wrong Answers

**Symptoms:**

```
Confident but incorrect responses
or
Made-up information (hallucination)
or
Irrelevant answers
```

**Solutions:**

1. **Improve prompt:**

   ```javascript
   // Before:
   "Answer the question"

   // After:
   "Answer this question accurately. If you don't know,
    say 'I don't know'. Do not make up information."
   ```

2. **Add constraints:**

   ```javascript
   system: `You are a helpful assistant.
           - Only use information from the provided context
           - Do not make up facts
           - Cite your sources
           - Say if you're uncertain`
   ```

3. **Use temperature control:**

   ```javascript
   // More focused (better for accuracy):
   temperature: 0.1 // More deterministic

   // More creative (worse for accuracy):
   temperature: 0.9 // More random

   // Recommended for accuracy:
   temperature: 0.3 - 0.5
   ```

4. **Fact-check results:**

   ```javascript
   // For important information:
   const response = await ai.generateAnswer()

   // Verify key claims
   const verified = await verifyFacts(response)

   if (!verified) {
     // Use fallback or ask user
   }
   ```

5. **Add examples:**
   ```javascript
   // Few-shot learning - show examples:
   messages: [
     { role: 'user', content: 'Example Q' },
     { role: 'assistant', content: 'Example A' },
     { role: 'user', content: 'Another Q' },
     { role: 'assistant', content: 'Another A' },
     { role: 'user', content: 'Real question' },
   ]
   ```

---

### Problem: Responses Are Too Long or Too Short

**Symptoms:**

```
One-word answers when expecting paragraph
or
10-page essay when wanting summary
```

**Solutions:**

1. **Control with max_tokens:**

   ```javascript
   // Short response:
   max_tokens: 100

   // Medium response:
   max_tokens: 500

   // Long response:
   max_tokens: 2000
   ```

2. **Specify in prompt:**

   ```javascript
   // In message content:
   'Answer in exactly 3 sentences'
   or
   ;('Provide a one-paragraph summary')
   or
   ;('Use bullet points with max 5 points')
   ```

3. **Post-processing:**

   ```javascript
   const response = await api.call()

   if (response.length > maxLength) {
     return response.substring(0, maxLength) + '...'
   }

   if (response.length < minLength) {
     // Re-ask with instructions to expand
   }
   ```

---

### Problem: LLM Uses Wrong Tone

**Symptoms:**

```
Too formal for casual conversation
or
Too casual for business email
or
Not matching user personality
```

**Solutions:**

1. **System prompt control:**

   ```javascript
   system: 'You are a friendly, casual assistant'
   // vs
   system: 'You are a professional business advisor'
   ```

2. **Examples in prompt:**

   ```javascript
   messages: [
     {
       role: 'user',
       content: 'Casual example',
     },
     {
       role: 'assistant',
       content: 'Response with casual tone',
     },
     {
       role: 'user',
       content: 'Real user message',
     },
   ]
   ```

3. **Explicit instructions:**
   ```javascript
   'Respond in a [humorous/serious/helpful] tone'
   or
   ;("Write like you're explaining to a 10-year-old")
   or
   ;('Use professional business language')
   ```

---

## COST ISSUES

### Problem: API Costs Are Exploding

**Symptoms:**

```
Bill is hundreds of dollars
or
Much higher than expected
or
Unexpected charges
```

**Solutions:**

1. **Monitor usage:**

   ```javascript
   const response = await api.call()

   const cost =
     (response.usage.prompt_tokens * 0.0005 +
       response.usage.completion_tokens * 0.0015) /
     1000

   console.log(`This call cost: $${cost.toFixed(4)}`)
   totalCost += cost
   ```

2. **Set spending limits:**
   - OpenAI: dashboard.openai.com/account/billing/limits
   - Set "Hard limit" to max monthly spend
   - Set "Soft limit" to get alerts

3. **Use cheaper model:**

   ```javascript
   // GPT-4 ($60 per 1M tokens):
   model: 'gpt-4'

   // GPT-3.5 ($0.50 per 1M tokens):
   model: 'gpt-3.5-turbo'

   // 120x cheaper!
   ```

4. **Cache responses:**

   ```javascript
   const cache = new Map()

   async function cachedCall(input) {
     if (cache.has(input)) {
       return cache.get(input) // Free!
     }

     const result = await api.call(input)
     cache.set(input, result)
     return result
   }
   ```

5. **Use local models:**

   ```javascript
   // Ollama - completely free
   // No API costs
   // Runs on your computer

   // But: less smart, slower
   ```

6. **Batch similar requests:**
   ```javascript
   // Process multiple at once
   // Often cheaper than individual API calls
   ```

---

## DEPLOYMENT ISSUES

### Problem: Can't Deploy to Vercel

**Symptoms:**

```
Build fails
or
Deployment rejected
or
Can't find environment variables
```

**Solutions:**

1. **Check Vercel requirements:**
   - Node.js project with package.json
   - Code on GitHub
   - `.gitignore` includes `.env`

2. **Set environment variables:**

   ```
   Vercel Dashboard:
   1. Select project
   2. Settings → Environment Variables
   3. Add OPENAI_API_KEY
   4. Redeploy
   ```

3. **Check build settings:**

   ```
   Framework: Node.js
   Build command: (leave default)
   Output directory: (leave default)
   Install command: npm install
   ```

4. **Common issues:**

   ```
   ❌ .env file committed to git
     → Remove from git, add to .gitignore

   ❌ API key in source code
     → Move to environment variables

   ❌ Large files not added
     → Check package.json dependencies
   ```

---

### Problem: Deployed App Not Working

**Symptoms:**

```
500 error in production
or
Works locally but not deployed
or
Environment variables not loading
```

**Solutions:**

1. **Check logs:**
   - Vercel: Deployments → Select → Logs
   - Heroku: heroku logs --tail
   - Check for error messages

2. **Verify environment variables:**

   ```javascript
   app.get('/api/debug', (req, res) => {
     res.json({
       hasApiKey: !!process.env.OPENAI_API_KEY,
       // Don't return actual key!
     })
   })

   // Visit: yourapp.com/api/debug
   // Should show: { hasApiKey: true }
   ```

3. **Test API call:**

   ```javascript
   app.get('/api/test', async (req, res) => {
     try {
       const response = await openai.chat.completions.create({
         model: 'gpt-3.5-turbo',
         messages: [{ role: 'user', content: 'hi' }],
       })

       res.json({ success: true, response })
     } catch (error) {
       res.json({ success: false, error: error.message })
     }
   })
   ```

4. **Common deployment issues:**

   ```
   ❌ Timeout (API too slow)
     → Increase timeout: 30 seconds

   ❌ Memory limit exceeded
     → Use cheaper model, smaller responses

   ❌ Cold start time
     → Normal for serverless, can take 5-10 seconds first request
   ```

---

## STILL STUCK?

### Debug Checklist:

```
□ Read error message carefully
□ Google the error message
□ Check Stack Overflow
□ Look at GitHub issues
□ Read official documentation
□ Try a minimal example
□ Check forum communities:
  - Reddit r/learnprogramming
  - Discord servers
  - AI community channels
□ Ask for help with clear details:
  - What you tried
  - Exact error message
  - Your code
  - What platform/OS
```

### Where to Ask for Help:

```
Reddit:
- r/MachineLearning
- r/learnprogramming
- r/OpenAI

Discord:
- OpenAI Discord
- LLM communities

GitHub Issues:
- Look for similar issues
- Create new one with details

Stack Overflow:
- Search existing answers
- Ask with clear example
```

---

## Quick Reference: Error Codes

| Error                     | Cause                   | Fix                            |
| ------------------------- | ----------------------- | ------------------------------ |
| 401 Unauthorized          | Invalid/missing API key | Check .env file                |
| 429 Too Many Requests     | Rate limited            | Add delay, upgrade plan        |
| 500 Internal Server Error | API down or error       | Retry, check API status        |
| 4096 token exceeded       | Input too long          | Reduce input, use larger model |
| Invalid model name        | Wrong model specified   | Check model name spelling      |
| Connection refused        | Ollama not running      | Start ollama serve             |
| Module not found          | Package not installed   | npm install package            |
| EADDRINUSE                | Port in use             | Change port or kill process    |
| ENOENT                    | File not found          | Check file path                |
| Cannot find module        | Node module missing     | npm install                    |

---

## Prevention Tips

```
✅ Always add error handling (try-catch)
✅ Validate all user input
✅ Log important operations
✅ Test with different inputs
✅ Monitor costs regularly
✅ Use environment variables
✅ Keep secrets out of git
✅ Use .gitignore properly
✅ Test before deploying
✅ Have fallback responses
```

Good luck! 🚀
