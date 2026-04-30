studynote-ai/
├── app/
│   ├── api/
│   │   ├── transcribe/route.ts
│   │   ├── generate-notes/route.ts
│   │   └── magic-highlight/route.ts
│   │
│   ├── layout.tsx
│   ├── page.tsx
│   ├── globals.css
│   └── manifest.ts
│
├── components/
│   ├── AudioRecorder.tsx
│   ├── MicrophoneTester.tsx
│   ├── SubjectSelector.tsx
│   └── CourseTabs.tsx
│
├── lib/
│   └── prompts.ts
│
├── public/
│   ├── icon-192.png
│   └── icon-512.png
│
├── package.json
├── next.config.js
└── .gitignore

{
  "name": "studynote-ai",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "14.2.3",
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "openai": "^4.0.0"
  }
}

node_modules
.env.local
.next

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="fr">
      <body>{children}</body>
    </html>
  );
}

body {
  margin: 0;
  font-family: Arial;
  background: #f7f4ee;
}

export default function manifest() {
  return {
    name: "StudyNote AI",
    short_name: "StudyNote",
    start_url: "/",
    display: "standalone",
    background_color: "#f7f4ee",
    theme_color: "#000000",
  };
}

export function revisionPrompt(subject: string, text: string) {
  return `
Matière : ${subject}

Crée une fiche de révision claire avec :
- résumé
- définitions
- notions clés
- exemples
- formules si besoin
- résumé final

Texte :
${text}
`;
}

export function highlightPrompt(subject: string, text: string) {
  return `
Explique simplement ce texte :

${text}

Ajoute :
- explication simple
- reformulation
- analogie
`;

}

import OpenAI from "openai";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

export async function POST(req: Request) {
  const formData = await req.formData();
  const audio = formData.get("audio");

  const result = await openai.audio.transcriptions.create({
    file: audio as File,
    model: "gpt-4o-mini-transcribe",
  });

  return Response.json({ text: result.text });
}

import OpenAI from "openai";
import { revisionPrompt } from "@/lib/prompts";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

export async function POST(req: Request) {
  const { subject, text } = await req.json();

  const res = await openai.responses.create({
    model: "gpt-4.1-mini",
    input: revisionPrompt(subject, text),
  });

  return Response.json({ notes: res.output_text });
}

import OpenAI from "openai";
import { highlightPrompt } from "@/lib/prompts";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

export async function POST(req: Request) {
  const { subject, text } = await req.json();

  const res = await openai.responses.create({
    model: "gpt-4.1-mini",
    input: highlightPrompt(subject, text),
  });

  return Response.json({ result: res.output_text });
}

"use client";
import { useState, useRef } from "react";

export default function AudioRecorder({ onText }: any) {
  const [recording, setRecording] = useState(false);
  const chunks = useRef<Blob[]>([]);
  const recorder = useRef<any>(null);

  async function start() {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    recorder.current = new MediaRecorder(stream);

  
  recorder.current.ondataavailable = (e: any) => {
      chunks.current.push(e.data);
    };

   recorder.current.onstop = async () => {
      const blob = new Blob(chunks.current);
      const form = new FormData();
      form.append("audio", blob);

   const res = await fetch("/api/transcribe", {
        method: "POST",
        body: form,
      });

  const data = await res.json();
      onText(data.text);
    };

   recorder.current.start();
    setRecording(true);
  }

  function stop() {
    recorder.current.stop();
    setRecording(false);
  }

  return (
    <div>
      {!recording ? (
        <button onClick={start}>🎧 Démarrer</button>
      ) : (
        <button onClick={stop}>Arrêter</button>
      )}
    </div>
  );
}


