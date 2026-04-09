# setup-self-LanguageModel
using opencode + llama3 supporting offline
OpenCode + Local LLM (Ollama) Setup — CMD Copy-Paste

Step 0 — Check Node.js and npm
1) ***node -v***
2) ***npm -v***

(Make sure Node.js LTS and npm are installed)

Step 1 — Install OpenCode
3) ***npm install -g opencode-ai@latest***
4) ***opencode --version***
Step 2 — Install Ollama
Download installer: https://ollama.com
Install normally (Next → Next → Finish)

No CMD commands needed here.

Step 3 — Run a Local Model

(This window must stay open while using OpenCode )
(run this command)

5) ***ollama run llama3***

Optional smaller models for faster setup:

6) ***ollama run mistral***
7) ***ollama run phi3***
Step 4 — Connect OpenCode to Local Model

Open new CMD window:

8) ***setx OPENAI_BASE_URL http://localhost:11434/v1***
9) ***setx OPENAI_API_KEY ollama***

Close CMD and reopen to apply changes.

Step 5 — Create OpenCode Config

Go to your project folder:

10) ***cd C:\Users\YourName\Desktop\MyProject***
11) ***notepad opencode.json***

Paste this into the file:

{
  "model": "llama3",
  "provider": "openai"
}

Change "model" to "mistral" or "phi3" if you used a smaller model.

Save and close Notepad.

Step 6 — Test OpenCode
12) ***opencode generate "write a python hello world"***

You should see output from your local AI model.

Step 7 — Daily Workflow

Each time you restart your PC:

Start Ollama:
13) ***ollama run llama3***
Open a new CMD for OpenCode:
14) ***opencode generate "your prompt here"***

Ollama must run each session; environment variables and config are permanent.

Step 8 — Optional Performance Tips
Use smaller models for faster response:
15)***ollama run mistral***
16) ***ollama run phi3***
Use quantized models for large models (less RAM usage):
17) ***ollama run llama3:8b-instruct-q4_0***
Make sure your internet is stable for the first model download (~4–8GB).
