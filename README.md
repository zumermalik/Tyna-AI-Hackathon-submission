# Tryna AI: The Stoic Butler 🏛️

[![Built with Serverpod](https://img.shields.io/badge/Built_with-Serverpod_3-blue?style=flat-square&logo=dart)](https://serverpod.dev)
[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=flat-square&logo=flutter)](https://flutter.dev)
[![AI](https://img.shields.io/badge/AI-Gemini_Pro-orange?style=flat-square&logo=google)](https://deepmind.google/technologies/gemini/)

> *"It is not events that disturb people, it is their judgements concerning them."* — Epictetus

**Tryna AI** is not just a chatbot; it is a **Stoic Butler** designed to be your "Inner Citadel." It proactively filters your tasks, audits your daily intentions, and uses Logic Diffusion to ensure you focus only on what is within your control.

---

## 📸 Screenshots

| Morning Prep (Glassmorphism) | The Stoic Dashboard | Evening Audit |
|:---:|:---:|:---:|
| *(Place screenshot here)* | *(Place screenshot here)* | *(Place screenshot here)* |

---

## 🚀 Key Features

### 1. Premeditatio Malorum (Morning Prep)
A guided morning session where the Butler asks you to visualize potential challenges. It uses RAG (Retrieval Augmented Generation) to provide specific quotes from Marcus Aurelius relevant to your fears.

### 2. The Control Filter (Logic Diffusion)
When you add a task, Tryna AI analyzes it:
- **Is it within your control?** → Add to Action Plan.
- **Is it outside your control?** → Move to "Acceptance" list.

### 3. Future Calls (Proactive Auditing)
Utilizing **Serverpod's Future Calls**, the system schedules check-ins based on your stress levels, ensuring you perform an "Evening Audit" of your actions, not your results.

---

## 🛠️ Architecture

**Tryna AI** leverages the full power of the Dart ecosystem:

* **Backend:** Serverpod 3 (Dart)
    * Uses `Future Calls` for scheduling.
    * Uses `PostgreSQL` for persistent memory of user reflections.
    * Custom RAG pipeline connecting to Google Gemini.
* **Frontend:** Flutter
    * Glassmorphic Design System.
    * Real-time data streaming via Serverpod WebSockets.
* **AI:** Google Gemini Pro via the Vertex AI SDK.

---

## 🏁 Getting Started

### Prerequisites
* [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Running)
* [Flutter SDK](https://docs.flutter.dev/get-started/install)
* [Serverpod CLI](https://docs.serverpod.dev/) (`dart pub global activate serverpod_cli`)

### 1. Clone the Repository
```bash
git clone
