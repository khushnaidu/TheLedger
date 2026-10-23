# The Ledger

The Ledger is a personal workspace that combines task tracking with a set of AI-assisted tools. It includes a PDF research library, notebooks, a resume editor, a finance ledger, and Python practice drills. The interface is styled as a broadsheet newspaper, and each tool lives in a section of the paper.

**Live app:** [my-ledger.xyz](https://my-ledger.xyz)

![The Ledger command center](https://www.khushnaidu.xyz/art/ledger-02-command-center.jpg)

## Features

| Section | Tool | What it does |
| --- | --- | --- |
| The Desk | Board | Kanban board with drag and drop, priorities, and labels. Completed tickets award experience points, calculated on the server. An assistant drafts tickets from a short description. |
| The Desk | Wall calendar | Imports calendar feeds, such as Canvas LMS, from ICS files. |
| The Study | Notebooks | Pages that hold typed text, freehand ink, photos, and stickers. Each page saves as one JSON document. |
| The Study | Reading Room | Upload PDFs and ask questions about one paper or your whole library. Answers cite page numbers. |
| The Classifieds | Rewrite Desk | Tailors a .docx resume to a job posting without changing its formatting. |
| The Classifieds | Application Log | Paste a job posting, and the app extracts the company, role, location, and salary into a log you can track. |
| The Accounts | Ledger | Track income and expenses by manual entry or CSV import. Two assistant personas with opposing economic views comment on your spending. |
| The Parlor | Face-Off and Sparring Ring | Link accounts with a partner to compare progress and log coding practice problems with proof. |
| The Gymnasium | Python drills | Write and run Python in the browser. A tutor gives hints and explains concepts but doesn't write the solution. |

## Screenshots

| | |
| --- | --- |
| ![The board](https://www.khushnaidu.xyz/art/ledger-03-the-board.jpg)<br>The board | ![A notebook page](https://www.khushnaidu.xyz/art/ledger-07-notebook-open.jpg)<br>A notebook page |
| ![The Reading Room](https://www.khushnaidu.xyz/art/ledger-08-reading-room.jpg)<br>The Reading Room | ![A Python drill with the tutor](https://www.khushnaidu.xyz/art/ledger-11-drill-room-with-ada.jpg)<br>A Python drill with the tutor |
| ![The Rewrite Desk](https://www.khushnaidu.xyz/art/ledger-13-rewrite-desk.jpg)<br>The Rewrite Desk | ![The Accounts ledger](https://www.khushnaidu.xyz/art/ledger-17-the-book.jpg)<br>The Accounts ledger |
| ![The wall](https://www.khushnaidu.xyz/art/ledger-05-my-wall.jpg)<br>The wall | ![Ledgervision](https://www.khushnaidu.xyz/art/ledger-19-ledgervision-big-screen.jpg)<br>Ledgervision |

## Architecture

- **Client.** React 19 and Vite, with Tailwind CSS and React Router. A single tool registry (`client/src/tools/registry.jsx`) defines every section, route, and navigation entry. Each tool loads on demand through route-level code splitting.
- **Server.** Express with JSON Web Token authentication. One route manifest (`server/src/app.js`) serves both local development and the Vercel serverless function in `api/index.js`.
- **Data.** Prisma with PostgreSQL on Neon. Images, PDFs, and resumes are stored in Vercel Blob.
- **Retrieval.** The browser extracts PDF text with pdf.js. The server answers questions with PostgreSQL full-text search over a GIN index, with no separate vector database.
- **Code execution.** Python runs in the browser through Pyodide in a Web Worker. The server never runs user code. A watchdog restarts the worker if a run exceeds 15 seconds.
- **AI.** The Anthropic API powers each assistant. Structured tasks, such as parsing a job posting, use forced tool calls so the output always matches a schema.
- **Observability.** Every assistant run is traced in Mimir. `server/src/lib/mimir.js` is a Node.js port of Mimir's wire protocol, so each assistant appears as its own named agent.

## Design decisions

Each significant decision is recorded as an architecture decision record (ADR) in [`docs/adr`](docs/adr/README.md). Some examples:

- [ADR 0002](docs/adr/0002-single-server-route-manifest.md): One route manifest for local and serverless entry points.
- [ADR 0005](docs/adr/0005-reading-room-pdf-text-and-retrieval.md): Client-side PDF extraction and full-text retrieval.
- [ADR 0009](docs/adr/0009-rewrite-desk-ephemeral-resume-editor.md): Editing only text nodes in a .docx file to preserve formatting.
- [ADR 0015](docs/adr/0015-gymnasium-python-drills.md): Running Python in the browser with Pyodide.
- [ADR 0016](docs/adr/0016-mimir-observability.md): Tracing every assistant in Mimir.

## Run it locally

### Prerequisites

- Node.js 20.12 or later
- A PostgreSQL database
- An Anthropic API key, if you want the assistants to respond

### Steps

1. Clone the repository and install dependencies. The install script also installs the server and client packages.

   ```bash
   git clone https://github.com/khushnaidu/TheLedger.git
   cd TheLedger
   npm install
   ```

1. Create `server/.env` and add the following variables.

   ```bash
   DATABASE_URL=postgresql://user:password@host:5432/ledger
   JWT_SECRET=any-long-random-string
   ANTHROPIC_API_KEY=your-key
   ```

   The following variables are optional:

   | Variable | Purpose |
   | --- | --- |
   | `BLOB_READ_WRITE_TOKEN` | Enables image, PDF, and resume uploads. |
   | `GMAIL_USER`, `GMAIL_APP_PASSWORD`, `APP_URL` | Enables password reset emails. |
   | `MIMIR_API_KEY`, `MIMIR_API_URL` | Sends assistant traces to Mimir. |
   | `GIPHY_API_KEY` | Enables GIF search. |

1. Apply the database migrations.

   ```bash
   npm run prisma:migrate
   ```

1. Start the server and client.

   ```bash
   npm run dev
   ```

## Deployment

The app deploys to Vercel. `vercel.json` builds the client and routes `/api` requests to the serverless function in `api/index.js`. Set the same environment variables in your Vercel project settings.
