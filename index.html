"use client";
import React, { useEffect, useMemo, useState } from "react";
import { motion } from "framer-motion";
import {
  Card,
  CardContent,
  CardHeader,
  CardTitle,
} from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Badge } from "@/components/ui/badge";
import {
  Accordion,
  AccordionContent,
  AccordionItem,
  AccordionTrigger,
} from "@/components/ui/accordion";
import {
  Bot,
  BrainCircuit,
  Cpu,
  Rocket,
  Sparkles,
  Wrench,
  GraduationCap,
  Shield,
  LineChart,
  Check,
  Mail,
  Phone,
  Menu,
  X,
  Sun,
  Moon,
} from "lucide-react";

// ---------- Configuration ----------
const COMPANY_NAME = "NovaForge AI"; // <--- change to your real brand
const PRIMARY_EMAIL = "hello@novaforge.ai"; // used by the mailto fallback

export default function Website() {
  const [open, setOpen] = useState(false);
  const [dark, setDark] = useState<boolean | null>(null);

  useEffect(() => {
    const prefer = window.localStorage.getItem("theme");
    const initial = prefer ? prefer === "dark" : window.matchMedia("(prefers-color-scheme: dark)").matches;
    setDark(initial);
  }, []);

  useEffect(() => {
    if (dark === null) return;
    document.documentElement.classList.toggle("dark", dark);
    window.localStorage.setItem("theme", dark ? "dark" : "light");
  }, [dark]);

  const navItems = useMemo(
    () => [
      { href: "#services", label: "Services" },
      { href: "#process", label: "Process" },
      { href: "#work", label: "Case Studies" },
      { href: "#pricing", label: "Pricing" },
      { href: "#faq", label: "FAQ" },
      { href: "#contact", label: "Contact" },
    ],
    []
  );

  const scrollTo = (id: string) => {
    const el = document.querySelector(id);
    if (el) el.scrollIntoView({ behavior: "smooth", block: "start" });
    setOpen(false);
  };

  return (
    <div className="min-h-screen bg-white text-slate-900 dark:bg-slate-950 dark:text-slate-100">
      {/* Header */}
      <header className="sticky top-0 z-50 backdrop-blur supports-[backdrop-filter]:bg-white/70 dark:supports-[backdrop-filter]:bg-slate-950/70 border-b border-slate-200/60 dark:border-slate-800">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="h-9 w-9 rounded-xl bg-gradient-to-tr from-indigo-500 via-fuchsia-500 to-amber-400" />
            <a href="#home" className="font-semibold tracking-tight text-lg" onClick={(e)=>{e.preventDefault(); scrollTo('#home');}}>
              {COMPANY_NAME}
            </a>
            <Badge variant="secondary" className="ml-2 hidden sm:inline-flex">Gen‑AI Product Studio</Badge>
          </div>
          <nav className="hidden md:flex items-center gap-6">
            {navItems.map((n) => (
              <a key={n.href} href={n.href} onClick={(e)=>{e.preventDefault(); scrollTo(n.href);}} className="text-sm hover:text-indigo-600 dark:hover:text-indigo-400">
                {n.label}
              </a>
            ))}
            <Button size="sm" className="rounded-xl" onClick={() => scrollTo('#contact')}>Book a consult</Button>
            <Button size="icon" variant="ghost" className="ml-2" aria-label="Toggle theme" onClick={() => setDark((d)=>!d)}>
              {dark ? <Sun className="h-5 w-5"/> : <Moon className="h-5 w-5"/>}
            </Button>
          </nav>
          <div className="md:hidden flex items-center gap-2">
            <Button size="icon" variant="ghost" aria-label="Toggle theme" onClick={() => setDark((d)=>!d)}>
              {dark ? <Sun className="h-5 w-5"/> : <Moon className="h-5 w-5"/>}
            </Button>
            <Button size="icon" variant="outline" className="rounded-xl" onClick={()=>setOpen(true)} aria-label="Open menu">
              <Menu className="h-5 w-5"/>
            </Button>
          </div>
        </div>
        {/* Mobile menu */}
        {open && (
          <div className="md:hidden border-t border-slate-200 dark:border-slate-800">
            <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-3 flex flex-col gap-3">
              {navItems.map((n) => (
                <a key={n.href} href={n.href} onClick={(e)=>{e.preventDefault(); scrollTo(n.href);}} className="py-2">
                  {n.label}
                </a>
              ))}
              <div className="flex gap-3">
                <Button className="rounded-xl w-full" onClick={() => scrollTo('#contact')}>Book a consult</Button>
                <Button variant="outline" className="rounded-xl" onClick={()=>setOpen(false)}>
                  <X className="h-4 w-4 mr-2"/> Close
                </Button>
              </div>
            </div>
          </div>
        )}
      </header>

      {/* Hero */}
      <section id="home" className="relative overflow-hidden">
        <div className="absolute inset-0 -z-10 opacity-30 dark:opacity-40" aria-hidden>
          <div className="absolute -top-24 -right-36 h-72 w-72 rounded-full bg-indigo-400/30 blur-3xl"/>
          <div className="absolute -bottom-24 -left-36 h-72 w-72 rounded-full bg-fuchsia-400/30 blur-3xl"/>
        </div>
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-20">
          <div className="grid lg:grid-cols-2 gap-10 items-center">
            <motion.div initial={{opacity:0, y:20}} animate={{opacity:1, y:0}} transition={{duration:0.6}}>
              <h1 className="text-4xl sm:text-5xl font-extrabold tracking-tight leading-tight">
                Build & ship AI‑powered products <span className="text-transparent bg-clip-text bg-gradient-to-r from-indigo-600 via-fuchsia-600 to-amber-500">fast</span>
              </h1>
              <p className="mt-5 text-slate-600 dark:text-slate-300 text-lg max-w-xl">
                We design, build, and maintain Generative‑AI solutions for your business—custom apps, assistants, automations, training, and on‑call support.
              </p>
              <div className="mt-6 flex flex-wrap gap-3">
                <Button className="rounded-xl" size="lg" onClick={() => scrollTo('#contact')}>
                  <Rocket className="h-4 w-4 mr-2"/> Start a project
                </Button>
                <Button variant="outline" className="rounded-xl" size="lg" onClick={() => scrollTo('#services')}>
                  <Sparkles className="h-4 w-4 mr-2"/> What we do
                </Button>
              </div>
              <div className="mt-6 flex items-center gap-4 text-sm text-slate-500 dark:text-slate-400">
                <div className="flex items-center gap-2"><Shield className="h-4 w-4"/> IP stays yours</div>
                <div className="flex items-center gap-2"><LineChart className="h-4 w-4"/> ROI in weeks</div>
                <div className="flex items-center gap-2"><Wrench className="h-4 w-4"/> 24/7 support plans</div>
              </div>
            </motion.div>
            <motion.div initial={{opacity:0, y:20}} animate={{opacity:1, y:0}} transition={{duration:0.6, delay:0.1}}>
              <Card className="rounded-2xl shadow-lg">
                <CardHeader>
                  <CardTitle className="flex items-center gap-2"><Bot className="h-5 w-5"/> Example Solutions</CardTitle>
                </CardHeader>
                <CardContent className="grid sm:grid-cols-2 gap-4">
                  {[
                    { icon: <Cpu className="h-4 w-4"/>, title: "Custom AI Assistants", desc: "Domain‑tuned chat/voice agents that actually get work done." },
                    { icon: <BrainCircuit className="h-4 w-4"/>, title: "RAG over your data", desc: "Secure retrieval with Postgres/pgvector or Pinecone." },
                    { icon: <Wrench className="h-4 w-4"/>, title: "Automations", desc: "Email/Ticket triage, CRM updates, lead scoring, summaries." },
                    { icon: <GraduationCap className="h-4 w-4"/>, title: "Team Training", desc: "Workshops + SOPs so your team uses AI safely & well." },
                  ].map((s, i) => (
                    <div key={i} className="p-4 rounded-xl border border-slate-200 dark:border-slate-800">
                      <div className="flex items-center gap-2 font-medium">{s.icon} {s.title}</div>
                      <p className="text-sm text-slate-600 dark:text-slate-400 mt-2">{s.desc}</p>
                    </div>
                  ))}
                </CardContent>
              </Card>
            </motion.div>
          </div>
        </div>
      </section>

      {/* Services */}
      <section id="services" className="py-20 bg-slate-50 dark:bg-slate-900/30">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="max-w-2xl mb-10">
            <h2 className="text-3xl font-bold tracking-tight">Services</h2>
            <p className="text-slate-600 dark:text-slate-300 mt-2">End‑to‑end, from idea to production. Pick a lane or combine.</p>
          </div>
          <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            {[
              {
                title: "Product Sprint (2–4 weeks)",
                points: [
                  "Design workshop & success metrics",
                  "Clickable prototype + tech plan",
                  "Pilot build with hosted model",
                ],
              },
              {
                title: "AI Assistant & Automation",
                points: [
                  "Chat/voice agent tied to your tools",
                  "Email/Ticket triage & summarization",
                  "CRM + Calendar + Docs integration",
                ],
              },
              {
                title: "Data & RAG Stack",
                points: [
                  "Ingest PDFs, docs, tickets, db",
                  "Chunking/embeddings + eval set",
                  "Latency, guardrails, observability",
                ],
              },
              {
                title: "Training & Change Mgmt",
                points: [
                  "Role‑based playbooks & SOPs",
                  "Workshops (EN/ES) + office hours",
                  "Usage dashboards & policy",
                ],
              },
              {
                title: "Support & Reliability",
                points: [
                  "SLOs, monitoring, fallback flows",
                  "Prompt/version control",
                  "Security reviews & red‑team",
                ],
              },
              {
                title: "MLOps & Fine‑tuning",
                points: [
                  "Small task‑specific models",
                  "Eval harness & regression tests",
                  "Cost + latency optimization",
                ],
              },
            ].map((svc, i) => (
              <Card key={i} className="rounded-2xl">
                <CardHeader>
                  <CardTitle className="text-lg">{svc.title}</CardTitle>
                </CardHeader>
                <CardContent>
                  <ul className="space-y-2 text-sm text-slate-600 dark:text-slate-300">
                    {svc.points.map((p, j) => (
                      <li key={j} className="flex items-start gap-2">
                        <Check className="h-4 w-4 mt-0.5 text-emerald-500"/>
                        <span>{p}</span>
                      </li>
                    ))}
                  </ul>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* Process */}
      <section id="process" className="py-20">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="max-w-2xl mb-10">
            <h2 className="text-3xl font-bold tracking-tight">Process</h2>
            <p className="text-slate-600 dark:text-slate-300 mt-2">Simple, fast, measurable.</p>
          </div>
          <div className="grid md:grid-cols-4 gap-6">
            {[
              { step: "1", title: "Discover", desc: "90‑min workshop → scope, risks, ROI." },
              { step: "2", title: "Design", desc: "Prototype, data plan, guardrails, KPIs." },
              { step: "3", title: "Deliver", desc: "Pilot build + user test + iterate." },
              { step: "4", title: "Scale", desc: "Hardening, monitoring, training." },
            ].map((p, i) => (
              <div key={i} className="p-6 rounded-2xl border border-slate-200 dark:border-slate-800">
                <div className="text-sm text-slate-500">Step {p.step}</div>
                <div className="font-semibold mt-1">{p.title}</div>
                <p className="text-sm text-slate-600 dark:text-slate-400 mt-2">{p.desc}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Case Studies (placeholders you can replace later) */}
      <section id="work" className="py-20 bg-slate-50 dark:bg-slate-900/30">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="max-w-2xl mb-10">
            <h2 className="text-3xl font-bold tracking-tight">Results</h2>
            <p className="text-slate-600 dark:text-slate-300 mt-2">Recent wins from pilots and production systems.</p>
          </div>
          <div className="grid md:grid-cols-3 gap-6">
            {[
              { title: "Support Triage Copilot", metric: "−54% first‑response time", desc: "Auto‑categorization + summaries into Zendesk." },
              { title: "Sales Inbox Autopilot", metric: "+18% MQL→SQL", desc: "Email intent detection + next‑step drafting." },
              { title: "Docs Q&A RAG", metric: "95% factual score", desc: "Hybrid search + eval harness over 8k articles." },
            ].map((c, i) => (
              <Card key={i} className="rounded-2xl">
                <CardHeader>
                  <CardTitle className="text-lg">{c.title}</CardTitle>
                </CardHeader>
                <CardContent>
                  <Badge className="mb-2">{c.metric}</Badge>
                  <p className="text-sm text-slate-600 dark:text-slate-300">{c.desc}</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* Pricing */}
      <section id="pricing" className="py-20">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="max-w-2xl mb-10">
            <h2 className="text-3xl font-bold tracking-tight">Pricing</h2>
            <p className="text-slate-600 dark:text-slate-300 mt-2">Transparent, predictable. Custom quotes available.</p>
          </div>
          <div className="grid md:grid-cols-3 gap-6">
            {[
              {
                name: "Starter",
                price: "$2k",
                period: "per sprint",
                features: ["2‑week product sprint", "Prototype + plan", "Up to 2 integrations"],
                cta: "Start sprint",
              },
              {
                name: "Growth",
                price: "$4k",
                period: "/mo",
                features: ["Build + operate", "RAG stack included", "SLA support"],
                cta: "Book onboarding",
                highlight: true,
              },
              {
                name: "Enterprise",
                price: "Custom",
                period: "",
                features: ["SAML/SSO, VPC, SOC2", "Fine‑tuning & evals", "Dedicated TAM"],
                cta: "Talk to sales",
              },
            ].map((p, i) => (
              <Card key={i} className={`rounded-2xl ${p.highlight ? "ring-2 ring-indigo-500" : ""}`}>
                <CardHeader>
                  <CardTitle className="flex items-center justify-between">
                    <span>{p.name}</span>
                    {p.highlight && <Badge>Popular</Badge>}
                  </CardTitle>
                </CardHeader>
                <CardContent>
                  <div className="text-3xl font-extrabold">{p.price} <span className="text-base font-normal text-slate-500">{p.period}</span></div>
                  <ul className="mt-4 space-y-2 text-sm text-slate-600 dark:text-slate-300">
                    {p.features.map((f, j) => (
                      <li key={j} className="flex items-start gap-2"><Check className="h-4 w-4 mt-0.5 text-emerald-500"/> {f}</li>
                    ))}
                  </ul>
                  <Button className="mt-5 w-full rounded-xl" onClick={() => scrollTo('#contact')}>{p.cta}</Button>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* FAQ */}
      <section id="faq" className="py-20 bg-slate-50 dark:bg-slate-900/30">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="max-w-2xl mb-10">
            <h2 className="text-3xl font-bold tracking-tight">FAQ</h2>
            <p className="text-slate-600 dark:text-slate-300 mt-2">Short answers to common questions.</p>
          </div>
          <Accordion type="single" collapsible className="max-w-3xl">
            <AccordionItem value="q1">
              <AccordionTrigger>What models/stack do you use?</AccordionTrigger>
              <AccordionContent>
                We pick the right tool per job: OpenAI/Anthropic/Meta, LangChain/LlamaIndex, Postgres + pgvector/Pinecone, Vercel/AWS/GCP. We add evals, guardrails, and observability from day one.
              </AccordionContent>
            </AccordionItem>
            <AccordionItem value="q2">
              <AccordionTrigger>How do you handle data security & IP?</AccordionTrigger>
              <AccordionContent>
                Your IP and data remain yours. We support SSO, encrypted storage, per‑environment keys, and can deploy into your cloud. We never train shared models on your data.
              </AccordionContent>
            </AccordionItem>
            <AccordionItem value="q3">
              <AccordionTrigger>Do you provide training?</AccordionTrigger>
              <AccordionContent>
                Yes—role‑based workshops, SOPs, office hours, and follow‑up refreshers. We also tailor prompt libraries for each team.
              </AccordionContent>
            </AccordionItem>
          </Accordion>
        </div>
      </section>

      {/* Contact */}
      <section id="contact" className="py-20">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="max-w-2xl mb-10">
            <h2 className="text-3xl font-bold tracking-tight">Let’s build</h2>
            <p className="text-slate-600 dark:text-slate-300 mt-2">Tell us a bit about your product or workflow. We’ll reply within one business day.</p>
          </div>
          <div className="grid lg:grid-cols-3 gap-8">
            <Card className="lg:col-span-2 rounded-2xl">
              <CardContent className="pt-6">
                <form
                  className="grid sm:grid-cols-2 gap-4"
                  onSubmit={(e) => {
                    e.preventDefault();
                    const fd = new FormData(e.currentTarget as HTMLFormElement);
                    const subject = encodeURIComponent(`[${COMPANY_NAME}] New inquiry: ${fd.get("company") || fd.get("name")}`);
                    const body = encodeURIComponent(
                      `Name: ${fd.get("name")}\nEmail: ${fd.get("email")}\nCompany: ${fd.get("company")}\nBudget: ${fd.get("budget")}\nTimeline: ${fd.get("timeline")}\n\nProject:\n${fd.get("project")}`
                    );
                    window.location.href = `mailto:${PRIMARY_EMAIL}?subject=${subject}&body=${body}`;
                  }}
                >
                  <div>
                    <label className="text-sm">Name</label>
                    <Input name="name" required placeholder="Your name" className="mt-1" />
                  </div>
                  <div>
                    <label className="text-sm">Email</label>
                    <Input type="email" name="email" required placeholder="you@company.com" className="mt-1" />
                  </div>
                  <div>
                    <label className="text-sm">Company</label>
                    <Input name="company" placeholder="(optional)" className="mt-1" />
                  </div>
                  <div>
                    <label className="text-sm">Budget</label>
                    <Input name="budget" placeholder="$2k–$20k" className="mt-1" />
                  </div>
                  <div className="sm:col-span-2">
                    <label className="text-sm">Timeline</label>
                    <Input name="timeline" placeholder="e.g., 4–6 weeks" className="mt-1" />
                  </div>
                  <div className="sm:col-span-2">
                    <label className="text-sm">Project brief</label>
                    <Textarea name="project" required placeholder="What should the AI do? Who uses it? Success metric?" className="mt-1" rows={6} />
                  </div>
                  <div className="sm:col-span-2 flex justify-between items-center">
                    <div className="text-sm text-slate-500 flex items-center gap-3">
                      <span className="flex items-center gap-1"><Mail className="h-4 w-4"/> {PRIMARY_EMAIL}</span>
                      <span className="hidden sm:inline-flex items-center gap-1"><Phone className="h-4 w-4"/> +1 (555) 000‑0000</span>
                    </div>
                    <Button type="submit" className="rounded-xl">Send</Button>
                  </div>
                </form>
              </CardContent>
            </Card>
            <div className="space-y-4">
              <div className="p-6 rounded-2xl border border-slate-200 dark:border-slate-800">
                <div className="font-semibold">Stack we love</div>
                <p className="text-sm text-slate-600 dark:text-slate-400 mt-2">OpenAI, Anthropic, Meta, LangChain/LlamaIndex, Postgres + pgvector, Pinecone, Redis, Supabase, Vercel, AWS, Azure.</p>
              </div>
              <div className="p-6 rounded-2xl border border-slate-200 dark:border-slate-800">
                <div className="font-semibold">Engagement model</div>
                <p className="text-sm text-slate-600 dark:text-slate-400 mt-2">Fixed‑scope sprints or monthly retainers. Clear milestones. Your IP, your data.</p>
              </div>
              <div className="p-6 rounded-2xl border border-slate-200 dark:border-slate-800">
                <div className="font-semibold">Location</div>
                <p className="text-sm text-slate-600 dark:text-slate-400 mt-2">Remote‑first, U.S. based. Available worldwide.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="border-t border-slate-200 dark:border-slate-800 py-10">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
          <div className="flex items-center gap-3">
            <div className="h-8 w-8 rounded-lg bg-gradient-to-tr from-indigo-500 via-fuchsia-500 to-amber-400" />
            <div className="text-sm">© {new Date().getFullYear()} {COMPANY_NAME}. All rights reserved.</div>
          </div>
          <div className="text-sm text-slate-500 flex gap-4">
            <a href="#" className="hover:text-indigo-600 dark:hover:text-indigo-400">Privacy</a>
            <a href="#" className="hover:text-indigo-600 dark:hover:text-indigo-400">Terms</a>
            <a href="#home" onClick={(e)=>{e.preventDefault(); scrollTo('#home')}} className="hover:text-indigo-600 dark:hover:text-indigo-400">Back to top</a>
          </div>
        </div>
      </footer>
    </div>
  );
}
