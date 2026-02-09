# Milestones EOG Analyzer

**Integrated Method Diagnostic Tool**

A web-based tool that analyzes Georgia Milestones practice assessment data and generates AI-powered diagnostic reports using the Integrated Method framework.

## Deployment on Vercel

### 1. Create a GitHub repo

Push this folder to a new GitHub repository (e.g., `milestones-analyzer`).

### 2. Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New Project"**
3. Select your `milestones-analyzer` repo
4. Before deploying, click **"Environment Variables"** and add:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your Anthropic API key
5. Click **Deploy**

Vercel gives you a URL like `https://milestones-analyzer.vercel.app`. Share that URL with colleagues.

### 3. Share with colleagues

Send them the Vercel URL. No API key needed on their end — the server handles authentication.

## How It Works

```
Browser (teacher) → Vercel proxy (/api/generate) → Anthropic API
                  ← diagnostic report              ←
```

The proxy function holds your API key securely as an environment variable. The browser never sees the key.

## Files

```
├── api/
│   └── generate.js       # Serverless proxy function
├── public/
│   └── index.html        # The full analyzer (single HTML file)
├── vercel.json           # Vercel routing configuration
├── package.json
└── README.md
```

## Cost

Each diagnostic report costs ~$0.01-0.02 in API usage (Claude Sonnet). A full class run of 30 students costs roughly $0.30-0.60.

## Security

- API key stored as encrypted Vercel environment variable
- Proxy restricts to approved Claude models
- Max tokens capped at 4,000 per request

## Privacy

- Student data is sent to Anthropic's API for processing
- Anthropic does not train on API inputs
- No student data is stored on the server

---

*The Integrated Method: Building Writers, Not Better Drafts*
Fannin County Middle School
