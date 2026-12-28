# Solvix Studios

One-page website for Solvix Studios, which sells AI phone receptionists, automations and websites to small businesses.

## What's on it

Services, how it works, an animated automation demo, example work, pricing, testimonials and a lead form.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 and Framer Motion.

## Run it

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
npm run lint
```

## Lead form

Set these in `.env.local`:

| Variable | What it is |
|---|---|
| `NEXT_PUBLIC_EMAILJS_PUBLIC_KEY` | EmailJS public key |
| `NEXT_PUBLIC_EMAILJS_SERVICE_ID` | EmailJS service |
| `NEXT_PUBLIC_EMAILJS_TEMPLATE_ID` | EmailJS template |
| `NEXT_PUBLIC_N8N_WEBHOOK_URL` | n8n webhook that receives the lead |

Each section is one file in `components/sections`.
