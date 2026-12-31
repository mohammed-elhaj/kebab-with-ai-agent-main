# Kebab Palace: a voice ordering agent for restaurants

A restaurant website with a built-in **voice agent**: customers tap the chat button, talk to the agent in Arabic or English, ask about the menu and place a delivery order by voice.

The site is a **Next.js 15 + React 19** app; the conversation runs on **ElevenLabs Conversational AI** through its React SDK. The agent's persona, ordering rules and tool use are defined in [`elevenlabs_prompt.txt`](elevenlabs_prompt.txt).

## What the agent does

- Greets the customer as the restaurant's receptionist, using a name and business name passed in as dynamic variables (defaults: حكيم at قصر الكباب)
- Answers menu questions from the agent's knowledge base
- Collects the customer's name, phone number and delivery address, and checks that the phone number is valid
- Calls a `create_order` tool when the order is complete

## How it works

```mermaid
flowchart LR
    C[Customer on the website] --> W[Voice widget<br/>React component]
    W -->|microphone audio| E[ElevenLabs agent<br/>STT → LLM → TTS]
    E -->|spoken reply| W
    E --> K[(Knowledge base<br/>menu)]
    E --> T[create_order tool]
    P[elevenlabs_prompt.txt<br/>persona + rules] -.configures.-> E
```

The widget (`src/app/components/VoiceWidget.tsx`, `VoiceChat.tsx`) asks for microphone access, starts and ends the session with `useConversation`, shows whether the agent is speaking, and has a mute button.

## Run it locally

```bash
git clone https://github.com/mohammed-elhaj/kebab-with-ai-agent-main.git
cd kebab-with-ai-agent-main
cp .env.example .env.local      # add your ElevenLabs agent ID
npm install
npm run dev                     # http://localhost:3000
```

**Set up the agent in ElevenLabs:** create a Conversational AI agent, paste `elevenlabs_prompt.txt` as its system prompt, add your menu to its knowledge base, add a `create_order` tool that points at your order endpoint, and copy the agent ID into `.env.local`. The agent must allow public access for the browser SDK to connect with only an agent ID.

## Tech stack

Next.js 15 · React 19 · TypeScript · Tailwind CSS 4 · ElevenLabs Conversational AI (`@11labs/react`) · Lucide icons

## Project structure

```
├── elevenlabs_prompt.txt          # agent persona, ordering flow and tool rules
└── src/app/
    ├── page.tsx                   # restaurant landing page and menu
    └── components/
        ├── VoiceWidget.tsx        # floating chat button and panel
        └── VoiceChat.tsx          # ElevenLabs session, mic and mute controls
```
