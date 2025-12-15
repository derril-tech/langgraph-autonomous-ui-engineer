# 🎨 Autonomous UI Engineer
**Powered by LangGraph + OpenAI**

🌐 **[View Live Application](https://langgraph-autonomous-ui-engineer-we.vercel.app)**

> **Describe a UI component in plain English. Watch it build itself—complete with validation, versioning, and instant preview.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![LangGraph](https://img.shields.io/badge/LangGraph-AI_Agents-purple.svg)](https://langchain-ai.github.io/langgraph/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue.svg)](https://www.typescriptlang.org/)

---

## ✨ What It Does

Autonomous UI Engineer transforms natural language descriptions into production-ready React components through an intelligent, multi-stage workflow:

1. **Parse Intent** — Extracts component specifications, constraints, and requirements using GPT-4.1-mini
2. **Generate Code** — Creates TypeScript/TSX components following React 19.2 best practices
3. **Validate & Repair** — Runs safety checks, type validation, and automatic error correction
4. **Write Safely** — Persists code to a sandboxed directory with AST-level change tracking
5. **Hot Reload** — Instantly previews components with zero-config dynamic imports

All powered by a LangGraph orchestration engine that ensures code quality, safety, and maintainability.

---

## 🎯 Core Features

### 🤖 **Autonomous Code Generation**
- **Natural Language Input** — Describe components in plain English
- **Intelligent Parsing** — Extracts component name, tags, constraints, and requirements
- **Production-Ready Output** — Generates TypeScript components with proper types, accessibility, and responsive design
- **Self-Healing** — Automatically repairs validation errors through iterative refinement

### 🔧 **AST Manipulation & Safety**
- **Safe Code Changes** — AST-level transformations ensure structural integrity
- **Sandboxed Writes** — Enforced write boundaries (only `web/generated/components/**`)
- **Import Validation** — Blocks unsafe imports (fs, child_process, net, etc.)
- **Size Limits** — Prevents oversized files with configurable byte limits
- **Change Tracking** — Detailed diff summaries for every modification

### ⚡ **Component-Level Hot Reload**
- **Zero-Config Preview** — Dynamic imports with instant component rendering
- **Real-Time Updates** — See changes immediately without full page reloads
- **Error Boundaries** — Graceful error handling with clear feedback
- **Live Collaboration** — Multiple users can view and interact with components simultaneously

### 📊 **Advanced Component Management**
- **Version History** — Track every iteration with visual diff comparison
- **Component Analytics** — Monitor render performance, usage patterns, and error rates
- **Interactive Playground** — Live prop editing with instant preview updates
- **Export & Sharing** — Export as code, npm packages, or shareable links
- **AI Suggestions** — Get intelligent recommendations for component improvements

### 🎨 **Modern Development Experience**
- **Beautiful UI** — Clean, responsive interface with dark/light mode
- **Component Registry** — Browse and manage all generated components
- **Testing Playground** — Visual test runner with snapshot comparisons
- **Template Library** — Pre-built component templates for common patterns

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router |
| **TypeScript** | Type-safe component generation |
| **Tailwind CSS** | Utility-first styling with semantic tokens |
| **shadcn/ui** | Beautiful, accessible component library |
| **React 19.2** | Latest React features and optimizations |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **LangGraph** | Multi-agent AI orchestration |
| **OpenAI GPT-4.1-mini** | Intelligent code generation |
| **Pydantic v2** | Data validation and schemas |

### **Code Analysis** 🔍
| Technology | Purpose |
|------------|---------|
| **AST Parsing** | Safe code transformations |
| **TypeScript Compiler** | Type checking and validation |
| **Dynamic Imports** | Zero-config component loading |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence (components, versions, analytics) |
| **Upstash Redis** | Job queue, caching, real-time collaboration |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API |

---

## 🎨 Key Capabilities

### **Deep React Internals Understanding**
The system demonstrates comprehensive knowledge of React's architecture:
- **Component Lifecycle** — Proper use of hooks, effects, and state management
- **TypeScript Integration** — Full type safety with proper prop interfaces
- **Server/Client Boundaries** — Correct `'use client'` directives and server component awareness
- **Performance Optimization** — Efficient re-renders, memoization patterns, and code splitting
- **Accessibility** — ARIA labels, semantic HTML, keyboard navigation

### **Advanced Code Generation**
- **Context-Aware Prompts** — Rich specifications with constraints, tags, and requirements
- **Best Practices** — Follows React 19.2 patterns, Tailwind conventions, and TypeScript standards
- **Error Recovery** — Iterative refinement when validation fails
- **Code Quality** — Meaningful names, proper structure, and maintainable patterns

### **Real-Time Collaboration**
- **Live Component Sync** — Multiple users can view and interact with components simultaneously
- **Stage Tracking** — See what stage the generation process is at
- **Viewer Count** — Know how many people are viewing a component
- **Server-Sent Events** — Efficient real-time updates without polling

---

## 📖 User Guide

### Getting Started

1. **Enter a Component Description** — Describe what you want to build in plain English
   - Example: "Build a responsive stats card with title, value, delta chip, and sparkline placeholder"
2. **Set Constraints (Optional)** — Add requirements like "Responsive", "Accessible", "Dark-mode"
3. **Generate** — Watch the agent parse, generate, validate, and write your component
4. **Preview** — See your component render instantly with hot-reload
5. **Iterate** — Refine your component with additional prompts

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Preview** | Live-rendered component with instant updates |
| **Code** | Generated TypeScript/TSX source code |
| **Validation** | Safety checks, type validation, and policy compliance |
| **Diff** | Summary of changes (created/updated) |
| **Versions** | Complete history with visual diff comparison |
| **Analytics** | Render performance, usage patterns, error rates |
| **Export** | Download as code, npm package, or shareable link |

### Pro Tips

- **Be specific** — Detailed descriptions yield better results
- **Use constraints** — Add "Responsive", "Accessible", or "Dark-mode" for better output
- **Iterate** — Refine components with follow-up prompts
- **Explore versions** — Compare different iterations to see improvements
- **Test components** — Use the testing playground to verify different props and states

---


## 🎨 Component Features

### **Real-Time Collaboration**
- Live component preview with state synchronization
- Multiple viewers can see the same component
- Stage tracking shows generation progress

### **Version History & Diff**
- Track every component iteration
- Visual diff comparison between versions
- Rollback to previous versions

### **Component Analytics**
- Render performance tracking
- Usage pattern analysis
- Error rate monitoring

### **Interactive Playground**
- Live prop editing
- Instant preview updates
- State manipulation

### **AI Suggestions**
- Intelligent improvement recommendations
- Performance optimizations
- Accessibility enhancements
- Code quality suggestions

### **Export & Sharing**
- Export as TypeScript code
- Generate npm package structure
- Create shareable links

### **Component Templates**
- Pre-built templates for common patterns
- Customizable props and styling
- Category-based organization

### **Testing Playground**
- Visual test runner
- Multiple test cases with different props
- Snapshot comparisons

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Component Generation | ~10-15 seconds |
| Hot Reload Time | < 100ms |
| Frontend Bundle | Optimized with code splitting |
| Mobile Ready | ✅ Yes (44px+ touch targets) |
| Accessibility | WCAG 2.1 AA compliant |

---

## 🛡️ Safety & Security

- ✅ **Sandboxed Writes** — Only writes to `web/generated/components/**`
- ✅ **Import Validation** — Blocks unsafe imports (fs, child_process, etc.)
- ✅ **Size Limits** — Prevents oversized files
- ✅ **AST Validation** — Ensures structural integrity
- ✅ **Type Checking** — TypeScript validation before write
- ✅ **Rate Limiting** — API rate limits to prevent abuse
- ✅ **CORS Protection** — Secure API endpoints
- ✅ **Environment Variables** — All secrets in env vars

---

## 👨‍💻 Creator

**Derril Filemon**

This project demonstrates advanced proficiency in:

- 🤖 **AI/ML Integration** — LangGraph multi-agent workflows, OpenAI GPT-4.1-mini, intelligent prompt engineering
- ⚛️ **React Mastery** — React 19.2 internals, component lifecycle, hooks, performance optimization
- 🔧 **AST Manipulation** — Safe code transformations, structural analysis, change tracking
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic validation, LangGraph orchestration
- 🎨 **Modern Frontend** — Next.js 16, TypeScript, Tailwind CSS, shadcn/ui, responsive design
- ⚡ **Real-Time Systems** — Server-Sent Events, Redis pub/sub, live collaboration
- ☁️ **Cloud Architecture** — Supabase, Upstash Redis, Vercel, Railway
- 🔒 **Security & Safety** — Sandboxed execution, validation layers, AST-level safety checks
- 📊 **Analytics & Monitoring** — Component performance tracking, usage analytics, error monitoring

---

## 🙏 Acknowledgments

- **[LangGraph](https://langchain-ai.github.io/langgraph/)** — Multi-agent orchestration framework
- **[OpenAI](https://openai.com/)** — GPT-4.1-mini API for intelligent code generation
- **[Supabase](https://supabase.com/)** — PostgreSQL database and real-time features
- **[Upstash](https://upstash.com/)** — Redis caching and job queues
- **[Railway](https://railway.app/)** — Backend deployment platform
- **[Vercel](https://vercel.com/)** — Frontend hosting and edge functions
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful, accessible component library
- **[React](https://react.dev/)** — The foundation for modern UI development

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

[Live Demo](https://langgraph-autonomous-ui-engineer-we.vercel.app) 
Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
