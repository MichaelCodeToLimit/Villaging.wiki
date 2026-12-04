# Configuration

All settings live in `config/villaging.json`. The key box (`/villaging key`) writes the same file. **Never share this file**, because it holds your key.

If a setting is missing, the mod still loads and tells you what to fix when you give an order.

## Choosing the AI

**Claude:** `"provider": "cloud"` and your key in `"apiKey"`.

**Gemini:** `"provider": "gemini"` and your Google AI key in `"apiKey"`.

**Ollama:** install Ollama, pull a model that supports tools, then `"provider": "ollama"` and `"ollamaModel": "<name>"`. The model stays loaded for 30 minutes after a request, so follow-up orders answer quickly.

## Backup AI

Set `"fallbackProvider"` to use a second AI when the main one runs out of quota, is overloaded or can't be reached. It must be different from `provider`. Example: Gemini as the main AI with Ollama as the backup keeps helpers working when Gemini's free allowance runs out.

## All settings

| Setting | Default | Meaning |
|---|---|---|
| `provider` | `cloud` | `cloud`, `gemini` or `ollama` |
| `apiKey` | empty | Key for `cloud` or `gemini` |
| `model` | `claude-sonnet-5-5` | Claude model |
| `cloudUrl` | `https://api.anthropic.com` | Claude address |
| `geminiModel` | `gemini-3.5-flash` | Gemini model |
| `geminiUrl` | `https://generativelanguage.googleapis.com` | Gemini address |
| `ollamaUrl` | `http://localhost:11434` | Ollama address |
| `ollamaModel` | `llama3.1:8b` | Ollama model |
| `fallbackProvider` | empty (off) | Backup AI: `ollama`, `gemini` or `cloud` |
| `maxSteps` | 20 | Most AI calls for one order |
| `callsPerMinute` | 10 | AI calls per helper per minute (protects your bill) |
| `actionRange` | 64 | How far an order may send a helper |
| `respectProtection` | `true` | Obey spawn protection, the world border and protection mods |
| `allowBreakBedrock` | `false` | Let helpers break bedrock like a creative-mode player |
| `maxScriptSteps` | 500 | Most steps in one long-job plan |
| `maxScriptSeconds` | 300 | Longest one long-job plan may run |
| `maxScriptDepth` | 3 | Deepest nesting inside a plan |
| `teams.maxSize` | 5 | Most helpers in one team, leader included (2 to 20) |

### Building settings (under `"build"`)

| Setting | Default | Meaning |
|---|---|---|
| `buildTicksPerBlock` | 3 | Time between blocks. Higher is slower. |
| `buildAskThreshold` | 64 | Builds bigger than this ask you first |
| `maxActiveBuilds` | 3 | Builds running at once in the world |
| `maxBlueprintBlocks` | 20000 | Biggest design allowed |
| `maxSavedBlueprints` | 50 | Most saved designs per world |
