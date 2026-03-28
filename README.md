🌌 Nova Agent
The Elite Multi-Agent Intelligence Workspace
Nova is not just a chatbot; it is a Task-Oriented Multi-Agent Platform designed for high-performance individuals. Built with a stunning, high-contrast Light Mode aesthetic, Nova deploys specialized AI personas to manage your global travel, academic research, software engineering, and workspace administration—all connected to your live database.
✨ Features
🤖 Multi-Agent Orchestration
Toggle between 7 elite specialized agents, each with dedicated system prompts and toolsets:
 * NOVA GLOBE: Your luxury travel concierge. Fetches real-world flight and hotel data and builds itineraries directly in your calendar.
 * NOVA SCHOLAR: Academic researcher. Deep-scrapes the web and synthesizes exhaustive, cited reports.
 * NOVA DEV: Senior Software Architect. Generates clean code, debugs, and manages engineering tickets.
 * NOVA CORE: The generalist admin. Manages your Docs, Tasks, and Calendar.
 * NOVA SCRIBE: Creative director. Drafts magnetic copy, emails, and blog posts.
🛠️ Integrated Workspace Tools
Every agent is "Workspace Aware," meaning they can interact with your persistent data:
 * Full CRUD Calendar: Schedule, update, and manage events.
 * Multi-Page Document Editor: AI-powered writing directly into a rich-text (Quill) environment.
 * Nested Task Management: Breakdown massive goals into subtasks.
 * Real-World Search: Live internet access via Serper API for weather, news, and facts.
🎨 Exuberant Design
 * Monochromatic Light Theme: A pristine, high-end "Zinc" aesthetic optimized for focus.
 * Dynamic UI Forms: The input interface transforms based on the selected agent (e.g., origin/destination fields for Globe).
 * Source Citations: Every search result is cited with high-resolution favicons and glassmorphic cards.
🚀 Tech Stack
 * Framework: Next.js 15 (App Router)
 * AI Engine: Groq Cloud (Llama 3.3-70B & 3.1-8B)
 * Orchestration: LangChain.js
 * Database & Auth: Supabase
 * Real-world Search: Serper.dev
 * Editor: React Quill New
 * Styling: Tailwind CSS + Framer Motion
🛠️ Setup Instructions
1. Clone the repository
git clone https://github.com/ujwal209/nova.git
cd nova

2. Install dependencies
npm install

3. Environment Variables
Create a .env.local file and add the following:
# AI
GROQ_API_KEY=your_groq_key

# Database
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Search
SERPER_API_KEY=your_serper_key

4. Database Schema
Run the provided SQL scripts in your Supabase SQL Editor to initialize the following tables:
 * profiles (user settings, agent_mode, has_onboarded)
 * documents (title, content, user_id)
 * todos (title, isCompleted, parentId)
 * events (title, start_date, end_date)
 * chat_sessions & chat_messages
5. Run the project
npm run dev

📸 UI Preview
 * Agent Deployment: Dynamic forms that adapt to your workflow.
 * Intelligence Node: Fast, streamed AI responses with natural date formatting.
 * Edit & Regenerate: Professional-grade history truncation for refining AI outputs.
📜 License
This project is licensed under the MIT License.
Developed with precision by Ujwal
Would you like me to add anything else to the feature list, like the Edit & Regenerate logic details?
