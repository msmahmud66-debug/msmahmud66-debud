# MSM Tech Ltd — AI Chatbot (Plan + Ready-to-use Code)

> Built for: MSM Tech Ltd  
> Contact: Sultan Mahmud (Software Developer)

---

## 1) What You’ll Get
- **Website chat widget** (Bangla + English) for lead capture & support
- **FAQ brain** powered by your content (About, Services, Pricing, Policies)
- **Live handoff** to human agent (email/Telegram/WhatsApp — pluggable)
- **CRM pipe** (Google Sheets / HubSpot optional)
- **Analytics**: conversations, leads, common questions
- **Scalable backend** you can host on Vercel/Render

---

## 2) Tech Stack (Simple & Cheap to Run)
- **Frontend widget**: React + Tailwind + Framer Motion (drop-in component)
- **Backend API**: Node.js (Express) or Python (FastAPI) — below uses Node.js
- **LLM provider**: OpenAI-compatible API (swap keys)
- **Knowledge base**: Markdown/JSON files → (optional) upgrade to **Supabase pgvector** later
- **Storage**: JSON files (MVP), S3/Supabase storage later

---

## 3) Knowledge Setup (MVP)
Create a folder `knowledge/` with markdown files:
```
knowledge/
  about-msm.md
  services.md
  pricing.md
  policies.md
  contact.md
```
Keep each answer concise (2–6 lines). The backend will load and use this content as **context**. Later you can switch to embeddings.

> Tip: Write in both **Bangla** and **English** in the same file so the bot can answer bilingually.

---

## 4) Conversation Design (Bangla + English)
**Core intents**
- Greeting / Small talk  
- About MSM Tech Ltd  
- Services (web dev, AI/ML, chatbot, mobile, SEO, cloud)  
- Pricing / Quote request  
- Portfolio / Case studies  
- Contact & working hours  
- Meeting booking  
- Human handoff  

**Sample utterances (Bangla)**
- “হাই, তোমরা কী সার্ভিস দাও?”  
- “চ্যাটবট বানাতে কত খরচ?”  
- “পোর্টফোলিও/কাজ দেখাও।”  
- “মানুষের সাথে কথা বলতে চাই।”  

**Sample utterances (English)**
- “Do you build AI chatbots?”  
- “What’s your price range?”  
- “Show recent projects.”  
- “Connect me to a human.”

**Handoff rules**
- If user says **agent/human/phone/WhatsApp** → collect name, email/phone, topic → **send to Telegram/Email** and show: “We’ll contact you shortly.”

---

## 5) System Prompt (LLM Guardrails)
```
You are MSM Assistant, a helpful bilingual (Bangla + English) support agent for MSM Tech Ltd.
- Be concise, friendly, and practical.
- If a question is about MSM Tech Ltd, answer using the provided context.
- If missing info, say you’re unsure and offer to connect with a human.
- Always try to capture leads when user asks about pricing or projects.
- Switch language to match the user.
- Never invent prices or promises not in context.
```

---

## 6) Backend API (Node.js + Express)
**File: `server/index.js`**
```js
import express from 'express';
import cors from 'cors';
import fs from 'fs/promises';
import path from 'path';
import fetch from 'node-fetch';
import dotenv from 'dotenv';
dotenv.config();

const app = express();
app.use(cors());
app.use(express.json());

const SYSTEM_PROMPT = `You are MSM Assistant, a bilingual (Bangla + English) support agent for MSM Tech Ltd. Be concise and friendly. Use the provided context to answer. If unsure, ask to connect the user with a human. Capture leads when pricing or projects are mentioned.`;

async function loadContext() {
  const dir = path.resolve('knowledge');
  const files = await fs.readdir(dir);
  const texts = await Promise.all(files.map(async f => {
    const p = path.join(dir, f);
    const t = await fs.readFile(p, 'utf8');
    return `# ${f}\n${t}`;
  }));
  return texts.join('\n\n');
}

async function callLLM(messages) {
  const url = process.env.OPENAI_BASE_URL || 'https://api.openai.com/v1/chat/completions';
  const model = process.env.OPENAI_MODEL || 'gpt-4o-mini';
  const body = {
    model,
    messages,
    temperature: 0.3,
  };
  const headers = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`
  };
  const res = await fetch(url, { method: 'POST', headers, body: JSON.stringify(body) });
  if (!res.ok) {
    const errText = await res.text();
    throw new Error(`LLM error: ${res.status} ${errText}`);
  }
  const json = await res.json();
  return json.choices?.[0]?.message?.content || '';
}

app.post('/chat', async (req, res) => {
  try {
    const { history = [], input, meta = {} } = req.body;
    const context = await loadContext();

    const messages = [
      { role: 'system', content: SYSTEM_PROMPT },
      { role: 'user', content: `Context about MSM Tech Ltd:\n\n${context}` },
      ...history,
      { role: 'user', content: input }
    ];

    const answer = await callLLM(messages);

    // naive lead detection
    const leadLike = /price|pricing|quote|proposal|budget|project|meeting|call|phone|Whatsapp|WhatsApp|number|ইস্টিমেট|দাম|খরচ/i.test(input);
    const capture = leadLike ? {
      ask: 'If interested, please share your name, email/phone, and project details to connect with a human agent.'
    } : null;

    res.json({ ok: true, answer, capture });
  } catch (e) {
    console.error(e);
    res.status(500).json({ ok: false, error: e.message });
  }
});

app.get('/', (req, res) => res.send('MSM Assistant API running'));

const PORT = process.env.PORT || 8787;
app.listen(PORT, () => console.log(`API on :${PORT}`));
```

**.env**
```
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
# Optional: override base URL if using a compatible provider
# OPENAI_BASE_URL=https://api.groq.com/openai/v1/chat/completions
```

> **Why this is MVP-friendly**: No DB required initially; reads your Markdown. You can add a simple email/Telegram webhook later.

---

## 7) React Chat Widget (Drop-in)
**File: `src/components/MSMChatbotWidget.tsx`**
```tsx
import React, { useState, useRef, useEffect } from 'react';
import { motion, AnimatePresence } from 'framer-motion';

interface Message { role: 'user'|'assistant'; content: string }

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:8787/chat';

export default function MSMChatbotWidget() {
  const [open, setOpen] = useState(false);
  const [loading, setLoading] = useState(false);
  const [history, setHistory] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const bottomRef = useRef<HTMLDivElement>(null);

  useEffect(() => { bottomRef.current?.scrollIntoView({ behavior: 'smooth' }); }, [history, open]);

  async function send() {
    if (!input.trim()) return;
    const newHistory = [...history, { role: 'user', content: input }];
    setHistory(newHistory);
    setInput('');
    setLoading(true);

    const res = await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ history: newHistory, input })
    });
    const data = await res.json();
    setLoading(false);

    if (data.ok) {
      const msg = data.answer || '…';
      const capture = data.capture ? `\n\n${data.capture.ask}` : '';
      setHistory(h => [...h, { role: 'assistant', content: msg + capture }]);
    } else {
      setHistory(h => [...h, { role: 'assistant', content: 'Sorry, something went wrong.' }]);
    }
  }

  return (
    <div className="fixed bottom-6 right-6 z-50">
      <button onClick={() => setOpen(v => !v)} className="rounded-full shadow-xl p-4 bg-black text-white text-sm">
        {open ? 'Close' : 'Chat'}
      </button>

      <AnimatePresence>
        {open && (
          <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0, y: 10 }}
            className="mt-3 w-96 h-[520px] bg-white rounded-2xl shadow-2xl border flex flex-col overflow-hidden">
            <div className="p-4 border-b bg-gradient-to-r from-gray-50 to-white">
              <div className="font-semibold">MSM Assistant</div>
              <div className="text-xs text-gray-500">Bangla & English • AI Chatbot</div>
            </div>

            <div className="flex-1 p-3 space-y-3 overflow-y-auto">
              {history.length === 0 && (
                <div className="text-xs text-gray-500">
                  Ask about services, pricing, timelines, or request a proposal. বাংলা/English.
                </div>
              )}

              {history.map((m, i) => (
                <div key={i} className={`max-w-[85%] whitespace-pre-wrap text-sm leading-relaxed ${m.role==='user' ? 'ml-auto bg-black text-white' : 'bg-gray-100'} rounded-2xl px-3 py-2`}>{m.content}</div>
              ))}
              {loading && <div className="text-xs text-gray-400">Typing…</div>}
              <div ref={bottomRef} />
            </div>

            <div className="p-3 border-t flex gap-2">
              <input value={input} onChange={e=>setInput(e.target.value)} placeholder="Write a message…"
                     onKeyDown={e=>{ if (e.key==='Enter') send(); }}
                     className="flex-1 text-sm border rounded-xl px-3 py-2 focus:outline-none" />
              <button onClick={send} disabled={loading} className="px-3 py-2 text-sm rounded-xl bg-black text-white">Send</button>
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  );
}
```

**Usage (Vite/React)**
```tsx
// src/App.tsx
import MSMChatbotWidget from './components/MSMChatbotWidget';

export default function App(){
  return (
    <div className="min-h-screen">
      {/* your site */}
      <MSMChatbotWidget />
    </div>
  );
}
```

**env**
```
VITE_API_URL=https://your-api.example.com/chat
```

---

## 8) Optional: Email/Telegram Handoff
Add a route `/handoff` that accepts `{ name, emailOrPhone, topic, transcript }` and:
- sends **email** via Resend/SMTP (Nodemailer)
- or posts to **Telegram** via Bot API

You can trigger it after the bot asks for contact details.

---

## 9) Deployment
- **Backend**: Render/Fly.io/railway.app → set env vars → add `knowledge/`
- **Frontend**: Vercel/Netlify → set `VITE_API_URL`
- **Domain**: add CORS for your domain in the API

---

## 10) Roadmap (Upgrades)
- Replace context loader with **embeddings + vector search** (Supabase pgvector)
- Add **multi-channel**: WhatsApp (Twilio), FB Messenger, Telegram
- Add **file upload** (PDF, DOCX) → auto-ingest to KB
- **Guardrails** (regex moderation, sensitive topics, fallback)
- **Admin panel** for analytics & FAQ editing

---

## 11) Pricing Template (You can offer clients)
- **Starter**: $149 setup + $19/mo (widget + 1 knowledge base + email handoff)
- **Pro**: $399 setup + $59/mo (embeddings, analytics, CRM integration)
- **Business**: $999 setup + $149/mo (multi-channel, SLA, custom workflows)

---

## 12) Quick Test Scripts
**Local dev**
```
# backend
npm i express cors node-fetch dotenv
node server/index.js

# frontend (vite)
npm create vite@latest msm-widget -- --template react-ts
cd msm-widget
npm i framer-motion
# Tailwind setup as per docs
npm run dev
```

**Ping API**
```
curl -X POST http://localhost:8787/chat \
  -H 'Content-Type: application/json' \
  -d '{"history":[],"input":"Hi, what services do you provide?"}'
```

---

## 13) Content Starter (Paste into `knowledge/services.md`)
```
English:
MSM Tech Ltd provides: Web Development (React/Next.js), AI/ML solutions (chatbots, RAG, automation), Mobile Apps (Flutter), Cloud & DevOps, UI/UX, SEO & Growth.
Typical delivery: 2–6 weeks for MVPs. We work in agile sprints with weekly demos.

Bangla:
MSM Tech Ltd সার্ভিসসমূহ: ওয়েব ডেভেলপমেন্ট (React/Next.js), AI/ML সল্যুশন (চ্যাটবট, RAG, অটোমেশন), মোবাইল অ্যাপ (Flutter), ক্লাউড ও ডেভঅপস, UI/UX, SEO ও গ্রোথ।
সাধারণত MVP ডেলিভারি ২–৬ সপ্তাহে। আমরা সাপ্তাহিক ডেমোসহ অ্যাজাইল স্প্রিন্টে কাজ করি।
```

**`knowledge/pricing.md`**
```
English:
Pricing depends on scope. Starter chatbots from $299; advanced RAG/WhatsApp from $999+. Get a quote.

Bangla:
প্রজেক্টের স্কোপ অনুযায়ী দাম নির্ধারিত হয়। স্টার্টার চ্যাটবট $299 থেকে; অ্যাডভান্সড RAG/WhatsApp $999+। কোট চাইলে জানান।
```

---

## 14) Security & Privacy
- Don’t log secrets or full transcripts with PII
- Add **rate limiting** & **origin checks**
- Provide a **Privacy Policy** link in widget footer

---

## 15) Next Steps
1. Fill `knowledge/*.md` with MSM content (Bangla + English)
2. Drop the widget into your site and set `VITE_API_URL`
3. Deploy backend and test handoff
4. We can then upgrade to embeddings + CRM

— End —

