# Canvas ChatGPT Plugin

Ask ChatGPT about your own Canvas courses: what's due, what your grades are, what a professor announced, what a lecture PDF says. It can only read, so it can't submit work, send messages or change anything.

It also works with Claude Code, Cursor and other apps that support MCP, the standard way for AI apps to use outside tools.

It runs on your own computer, and it needs a Canvas access token from your school. It's a developer preview.

## What you can ask

- What's due this week, and what haven't I handed in?
- What have my professors announced since Monday?
- What feedback did I get on the last problem set?
- Summarize the readings in this week's module.
- Which of my courses have a midterm in the next two weeks?

Assignments, announcements and most other things come with their Canvas link, so you can check the answer.

## Install

You need Python 3.12 or newer and [uv](https://docs.astral.sh/uv/).

```sh
git clone https://github.com/mahimn01/canvas-chatgpt-plugin
cd canvas-chatgpt-plugin
uv sync --locked
```

Next, make a token in Canvas (Account > Settings > New access token) and save it in a file that only you can read. Run this, paste the token, press Return, then press Control-D:

```sh
mkdir -m 700 ~/.canvas
(umask 077 && cat > ~/.canvas/token)
```

Some schools turn off access tokens for students. If yours does, this won't work for you.

## Use it with Claude Code, Cursor and others

For Claude Code, run this in the same folder, with your school's Canvas address in the first line:

```sh
claude mcp add canvas -e CANVAS_BASE_URL=https://your-school.instructure.com \
  -e CANVAS_TOKEN_FILE="$HOME/.canvas/token" \
  -- uv --directory "$PWD" run python -m canvas_companion.personal
```

Other apps take the same thing as JSON, with full paths:

```json
{
  "mcpServers": {
    "canvas": {
      "command": "uv",
      "args": ["--directory", "/full/path/to/canvas-chatgpt-plugin", "run", "python", "-m", "canvas_companion.personal"],
      "env": {
        "CANVAS_BASE_URL": "https://your-school.instructure.com",
        "CANVAS_TOKEN_FILE": "/full/path/to/.canvas/token"
      }
    }
  }
}
```

## Use it with ChatGPT

ChatGPT runs on OpenAI's servers, so it needs a way to reach your computer. OpenAI has [a small program](https://github.com/openai/tunnel-client) for that, which opens a private connection between your computer and your own ChatGPT workspace. [The guide](docs/guide.md) goes through it step by step. Your computer has to be awake and online while you use it.

## What it can read

| | |
|---|---|
| Courses | your courses, their syllabus, modules, pages and discussions |
| Work | assignments, due dates, your submissions, comments, rubrics and grades |
| Dates and news | announcements, calendar, planner, to-do list, and your inbox (without marking anything as read) |
| Files | the text of PDF, Word, PowerPoint, Excel, HTML and text files up to 10 MB |

That is 23 tools. [The full list](src/canvas_companion/catalog.json) says what each one does.

## Good to know

- An empty list of assignments doesn't mean nothing is due. Some professors only write deadlines in a PDF or a module page.
- It can't read scanned PDFs, because it has no text recognition.
- If reading a file fails with "outside the configured host allowlist", your school keeps its files at a separate address. [This page](docs/private-setup.md) says how to allow it.
- Your token stays on your computer and is only sent to your school's Canvas. The course material it reads goes to the AI app you connected, so that app's privacy settings apply, and your course's rules about AI do too.

## Try it without a Canvas account

This starts a demo with one made-up course. Connect your app to `http://127.0.0.1:8000/mcp`.

```sh
uv run uvicorn canvas_companion.web:create_app --factory --host 127.0.0.1 --port 8000 --no-access-log
```

## More

- [Guide](docs/guide.md), with the ChatGPT setup and the limits
- [Fixing problems](docs/private-setup.md)
- [Security](SECURITY.md)
- [Hosting it for other people](docs/deployment.md), which is experimental and needs your school's approval
- [uni-cli](https://github.com/mahimn01/uni-cli), the same courses, due dates and grades in a terminal

`uv run pytest -q` runs the tests. They use made-up data, so they need no Canvas account.

This project has nothing to do with OpenAI, Instructure or any university. MIT license, by Mahimn Patel.
