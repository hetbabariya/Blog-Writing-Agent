# BlogAgent (LangGraph Blog Writing Agent)

BlogAgent is a **Streamlit app** backed by a **LangGraph** pipeline that plans, (optionally) researches, writes, and finally compiles a technical blog post in Markdown.

It supports:

- **Routing**: decides whether the topic needs web research (closed-book vs hybrid vs open-book).
- **Optional web research** via Tavily (if a `TAVILY_API_KEY` is provided).
- **Outline / plan generation** (tasks with goals, bullets, word targets).
- **Parallel section writing** (one worker per planned task/section).
- **Reduction**: merges sections into a single blog post.
- **Optional diagram/image planning + generation** using Google Gemini image generation (if `GOOGLE_API_KEY` is provided), and inserts images into the final Markdown.

The generated blog is written to a local `*.md` file in the project directory. If images are generated, they are saved under `images/` and referenced from the Markdown.

---

## Project structure

```text
BlogAgent/
  blog_writing_agent_backend.py      # LangGraph pipeline (router -> research -> orchestrator -> workers -> reducer)
  blog_writing_agent_fronted.py      # Streamlit UI (runs the graph and renders the result)
  requirements.txt                   # Python dependencies
  images/
    Screenshot_1.png                 # Reducer subgraph diagram (reference)
    Screenshot_2.png                 # Main graph diagram (reference)
    Screenshot_3.png                 # Frontend UI screenshot (reference)
  *.md                               # Generated blogs (saved in the project root)
```

---

## Architecture (high-level)

### Core data models

The backend uses Pydantic models to keep outputs structured:

- **`Task`**: one section in the blog (title, goal, bullets, target words, flags like `requires_citations`).
- **`Plan`**: blog metadata + list of tasks.
- **`RouterDecision`**: whether research is needed, which mode to use, and suggested search queries.
- **`EvidenceItem` / `EvidencePack`**: structured representation of web evidence.
- **`ImageSpec` / `GlobalImagePlan`**: placeholder-based image plan for inserting up to 3 images.

### LangGraph pipeline

There are two graphs:

- **Main graph**: routes and produces sections, then reduces them.
- **Reducer subgraph**: merges content, decides images, optionally generates and places images.

#### Project workflow diagrams

**Main graph** (router → optional research → orchestrator → worker → reducer):

![Main LangGraph workflow](images/Screenshot_2.png)

**Reducer subgraph** (merge → decide images → generate/place images):

![Reducer subgraph workflow](images/Screenshot_1.png)

#### Frontend UI screenshot

![Streamlit frontend UI](images/Screenshot_3.png)

---

## Research modes

The router chooses a mode based on your topic and the *as-of date*:

- **`closed_book`**
  - No web research.
  - Best for evergreen topics.
- **`hybrid`**
  - Research enabled.
  - Good for topics that need current examples/tools/models.
- **`open_book`**
  - Research enabled with stricter recency (defaults to ~7 days).
  - Intended for news/weekly roundups.

---

## Requirements

- Python 3.10+ recommended
- Keys for any optional integrations you want to enable:
  - Groq (LLM): `GROQ_API_KEY` (required for the current backend configuration)
  - Tavily (research): `TAVILY_API_KEY` (optional)
  - Google (Gemini image generation): `GOOGLE_API_KEY` (optional, only needed if images are enabled and generated)

---

## Installation

### 1) Create and activate a virtual environment

Windows (PowerShell):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 2) Install dependencies

```powershell
pip install -r requirements.txt
```

---

## Environment variables

The backend loads environment variables via `python-dotenv` (it calls `load_dotenv()`), so you can put keys in a local `.env` file.

**Important:** do not commit real API keys into git. If you share this project, create a sanitized `.env` locally.

Minimum recommended variables:

```bash
GROQ_API_KEY="<your_groq_key>"
```

Optional variables:

```bash
# Enables web research
TAVILY_API_KEY="<your_tavily_key>"

# Enables image generation
GOOGLE_API_KEY="<your_google_api_key>"

# Optional: Hugging Face (present in requirements; backend currently uses Groq)
HUGGINGFACEHUB_ACCESS_TOKEN="<your_hf_token>"

# Optional: LangSmith tracing/telemetry
LANGSMITH_TRACING="true"
LANGSMITH_ENDPOINT="https://api.smith.langchain.com"
LANGSMITH_API_KEY="<your_langsmith_key>"
LANGSMITH_PROJECT="BlogAgent-Project"
```

---

## Running the app

This project is primarily run via Streamlit.

From the project directory:

```powershell
streamlit run blog_writing_agent_fronted.py
```

Then:

- Enter a **Topic** in the sidebar.
- Choose an **As-of date**.
- Click **Generate Blog**.

The UI provides tabs:

- **Plan**: the generated outline (tasks/sections).
- **Evidence**: extracted evidence items (if research ran).
- **Markdown Preview**: rendered blog (including local images if present).
- **Images**: image plan + generated image files.
- **Logs**: streamed graph updates.

---

## What gets generated (outputs)

### Markdown blog file

The reducer writes a Markdown file to the current working directory:

- Filename is derived from the blog title via slugging: `"<blog_title>.md"` (underscored lowercase).

### Images folder

If image generation is enabled and succeeds:

- Images are saved under `images/`.
- The Markdown contains local references like:
  - `![alt](images/<filename>)`

If image generation fails:

- The placeholder is replaced by a readable block showing:
  - caption
  - alt
  - prompt
  - error details

This keeps the blog usable even when the image model is unavailable.

---

## How the backend works (step-by-step)

### 1) Router (`router_node`)

- Uses the Groq LLM with `RouterDecision` structured output.
- Decides:
  - `needs_research`
  - `mode` (`closed_book`, `hybrid`, `open_book`)
  - queries (if needed)
  - `recency_days` (7 / 45 / 365 depending on mode)

### 2) Research (`research_node`) [optional]

- Runs Tavily searches for up to 10 queries.
- If `TAVILY_API_KEY` is missing, it safely returns no evidence.
- Extracts a deduplicated `EvidencePack` via structured output.
- In `open_book`, it filters evidence to recent sources only.

### 3) Orchestrator (`orchestrator_node`)

- Produces a `Plan` with 5–9 tasks.
- In `open_book` mode it forces `blog_kind="news_roundup"`.

### 4) Fanout + Worker (`fanout`, `worker_node`)

- Creates one worker call per task.
- Each worker writes **one Markdown section** starting with `## <Section Title>`.
- When citations are required, workers are instructed to cite only provided evidence URLs.

### 5) Reducer subgraph

- `merge_content`: orders sections by task id and produces a single Markdown document.
- `decide_images`: optionally inserts placeholders `[[IMAGE_1]]..[[IMAGE_3]]` and returns image specs.
- `generate_and_place_images`:
  - saves images to disk (if enabled)
  - replaces placeholders with Markdown image tags
  - writes the final Markdown file to disk

---

## Notes / limitations

- The backend currently instantiates:
  - `ChatGroq(model="llama-3.3-70b-versatile")`
- Research depends on Tavily availability and your key.
- Image generation depends on Google GenAI API key and SDK compatibility.

---

## License

Add a license if you plan to publish this project.
