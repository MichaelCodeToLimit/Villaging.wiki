# Getting Started

## What you need

- Minecraft **26.2** and **Java 25**
- **Fabric Loader 0.20.1** or newer
- **Fabric API**
- An AI to think for your helpers: **Claude**, **Google Gemini** or **Ollama** (free, runs on your own computer)

## Install

1. Put the Villaging jar and Fabric API in your `mods` folder.
2. Start the game and open a world.
3. A box asks for your AI key. It shows dots, not the key. Pick Claude, Gemini or Ollama, paste the key and press Enter.

Reopen the box any time with `/villaging key`.

On a multiplayer server, install the mod on **both the client and the server**. Only the owner or an admin can set the key, and it is stored on the server.

## Which AI should I use?

| AI | Cost | Notes |
|---|---|---|
| Claude | Paid key | The best at long jobs and building designs. |
| Gemini | Free key available | Free keys have low limits, so a busy helper may say "I can't think right now" until the limit resets. |
| Ollama | Free | Runs on your computer. Nothing is sent online. Pull a model that supports tools (for example `ollama pull llama3.1:8b`). Small models design worse buildings. |

Tip: set a **backup AI** so helpers keep working when your main one runs out. See [[Configuration]].

## Your key is private

Your key is saved in `config/villaging.json` on the computer or server running the world. **Never share that file.** Your messages, and what a helper can see, are sent to the AI service you choose (except Ollama, which stays on your machine).

## First steps

The first time you join a world, a built-in guide explains everything. Reopen it with `/villaging guide`. Then read [[Talking to Helpers]].
