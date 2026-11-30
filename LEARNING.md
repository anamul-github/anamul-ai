# What I learned

## Day 1 (Nov 2): Python setup and basics
- `uv` manages Python versions, the virtual environment (`.venv`) and packages; `uv run` runs code inside the project's environment.
- Python vs JavaScript: no `let`/`const`, indentation instead of `{ }`, `def` instead of `function`, f-strings instead of template literals.
- Lists are arrays, dictionaries are objects; `len(x)` instead of `x.length`, `x in list` instead of `list.includes(x)`.

**My answer:** a list (`skills`) is ordered, so I get items by position, like `skills[0]`, which is like a JavaScript array. A dictionary (`degree`) stores key → value pairs, so I get items by name, like `degree["school"]`, which is like a JavaScript object.

## Day 2 (Nov 2): Collecting my data
- `uv add httpx markdownify` installs packages and records them in `pyproject.toml`, like `npm install` and `package.json`.
- `httpx.get()` is like `fetch()`. `raise_for_status()` stops on 404/500 errors instead of failing silently.
- Type hints (`path: str`) are like TypeScript types, but Python doesn't enforce them while running.
- A list comprehension (`f"- {s}" for s in items`) is like `items.map(s => ...)`. `dict.get("key", "")` is like `obj.key ?? ""`.
- `if __name__ == "__main__":` runs code only when the file is run directly, not when it's imported.
- `collect.py` fetches the book notes list first (to learn which ones exist), then each full note by slug, because the list leaves out the long notes. That's the same pattern my React site uses.
- Result: 5 articles and 1 book note (about 8,300 words) saved as Markdown in `data/`, each with its title and URL so the bot can cite sources.

## Day 3 (Nov 3): My profile data and chunks
- `data/profile/` now has my About page and my projects (copied from my site) and my resume.
- `resume.py` reads my resume PDF with `pypdf`. Its "layout" mode keeps each printed line together; the default mode put every word on its own line.
- The PDF stays on my computer. The script removes my phone number with a regular expression (`re`, like JavaScript's `/pattern/`) and refuses to save if one slips through, because this repo is public.
- `sys.argv` holds the command-line arguments, like `process.argv` in Node. A set (`{"SUMMARY", ...}`) is for fast "is it in here?" checks.
- `resume.py` reuses `front_matter` from `collect.py`. Importing it doesn't download anything, thanks to `if __name__ == "__main__":` from Day 2.
- `chunk.py` splits every file in `data/` at its headings, then packs paragraphs into chunks of at most 250 words. Result: 87 chunks, about 121 words each.
- `@dataclass` is like a TypeScript interface that is also a class. `with open(...)` closes the file automatically. `Path.rglob("*.md")` finds files in every folder. JSON Lines means one JSON object per line.
- `data/chunks.jsonl` isn't committed, because `uv run python -m anamul_ai.chunk` rebuilds it in a second.

**My answer (1):** We split data into chunks because it's cost effective: Claude gets fewer words with each question. The bot sends only the chunks that match the question, so the answer is focused instead of going over unrelated sources. Each chunk also carries its URL and section, so the answer can show where it came from.

**My answer (2):** Each chunk starts with where it came from (resume > Work experience > DevOps Engineer) because the bot finds and reads each chunk on its own. The header adds words like "OATI" and "DevOps Engineer" so the search can match the question, and it tells Claude whose work this is and in which role, so the answer is accurate.

## Day 4 (Nov 5): My first API with FastAPI
- An API lets other programs ask my project for data over the web. Later, the chat widget on my site will call this one.
- `uv add "fastapi[standard]"` installs FastAPI, and `uv run fastapi dev src/anamul_ai/api.py` runs a server that restarts whenever I save a file.
- `@app.get("/search")` above a function is like `app.get("/search", handler)` in Express. Returning a dict or a list sends JSON, like `res.json()`.
- Function parameters become URL inputs: `def search(q: str, limit: int = 5)` reads `?q=...&limit=5`. FastAPI rejects `limit=abc` with a 422 error on its own. `raise HTTPException(status_code=404)` is like `res.status(404)`.
- A Pydantic model (`class Chunk(BaseModel)`) describes the shape of the data, like a TypeScript interface. FastAPI uses it to check the data and to build the `/docs` page for free.
- Sets: `a & b` keeps the words both have, and `a - b` removes words.
- I tested keyword search with recruiter questions. "What did Anamul do at OATI?" worked, "Does he know cloud and DevOps?" half worked, and "Is he a good leader?" and "What does he like to do for fun?" missed completely.
- Keyword search counts filler words like "your" and "like" the same as important words, can't tell cloud storage from cloud computing, and breaks ties by file order instead of relevance.

**My answer (1):** The API receives a question over the web, scores every chunk by how many words match, and sends back the best-matching chunks as JSON.

**My answer (2):** "Is he a good leader?" missed because my resume says "led" and "onboarding support", not "leader". Keyword search only matches exact words, so it can't tell they mean the same thing. Searching by meaning (semantic search with embeddings, Week 2) would fix it.

## Day 5 (Nov 6): Tests with pytest
- `uv add --dev pytest` installs pytest as a development tool: I need it to build the project, but the bot doesn't need it to run. It's like `devDependencies` in `package.json`.
- pytest runs every function whose name starts with `test_` in `tests/`. `assert` means "this must be true, or the test fails". pytest is like Jest: `assert x == 5` is `expect(x).toBe(5)`, and `uv run pytest` is `npm test`.
- `TestClient` is a fake browser that calls the API in memory, so no server needs to be running.
- Test what matters, not numbers that will change: the home page test checks `chunks > 0`, not `== 87`, so it still passes when I add articles.
- `all(...)` is like `.every()` in JavaScript.
- I broke a test on purpose (404 changed to 200). The output showed the failing test's name, the exact line (`test_api.py:28`) and the real values (`assert 404 == 200`). Then I fixed it and saw `8 passed` again.
- Result: 8 tests for the chunker and the API, all passing in under a second.

**My answer (1):** A test checks that my code actually does what I wanted. It runs the code step by step, passes when everything works, and fails with an error showing what broke. That way I find problems in seconds, without checking by hand.

**My answer (2):** In Week 2, search by meaning will find answers like my hobbies, where keyword search returned unrelated articles. When we swap the search, the tests are a safety net: if they still pass, the rest of the API still works, and if something breaks, a test fails and shows me where.

## Day 6 (Nov 6): POST /ask, the endpoint the chat widget will call
- `POST /ask` takes `{"question": "..."}` and returns `{"question", "answer", "sources"}`. For now the answer is the best-matching chunk. In Week 2, Claude writes the answer from the same chunks, and the shape stays the same, so the widget won't need to change.
- `@app.post("/ask")` with `def ask(request: AskRequest)` reads the JSON body, like `req.body` in Express, but checks it against a Pydantic model first.
- `Field(min_length=3, max_length=300)` adds rules. Bad input gets a 422 with a clear message (`string_too_short`, `"String should have at least 3 characters"`) before my code runs.
- A route is still a normal function, so `/ask` reuses `search()` from Day 4.
- Pydantic models compare by their fields, so `if source not in sources` skips duplicate sources.
- Tests send a POST with `client.post("/ask", json={...})`. Now there are 12 tests, all passing.
- `fastapi dev` reloads when I save a file. My Day 4 server was still running, so a new one couldn't start ("Address already in use" on port 8000). `kill <process id>` stopped it. Next time: press Ctrl+C in the server's tab when I'm done.

**My answer (1):** `/search` is a GET because it only reads (looks up) chunks, with the question in the URL. `/ask` is a POST because the chat widget sends the visitor's question in the request body as JSON. The question goes to my API, and my API calls Claude, so my secret API key stays on my server, never in the browser.

**My answer (2):** A question under 3 characters, like "hi", is too short to answer. The 300-character maximum keeps each question cheap once Claude answers it, and stops people from pasting huge text or misusing the bot. A real recruiter question easily fits.

## Day 7 (Nov 8): My first message to Claude
- I created a Claude API key at platform.claude.com. My Max plan includes $100 a month in API credits, and I added no card, so I can't be charged by accident. The key expires on Feb 16, 2027, and its scope can't change my account settings.
- Secrets live in `.env`, which `.gitignore` keeps off GitHub. `.env.example` is committed and shows the format with a placeholder. `cp .env.example .env` replaces `.env` every time, so I run it only once.
- `pydantic-settings`: `class Settings(BaseSettings)` fills its fields from `.env`. `SecretStr` prints `**********` instead of the key, and `.get_secret_value()` unwraps it only when it's needed.
- `client.beta.messages.create(model=..., max_tokens=..., messages=[...])` sends a message. The reply is a list of blocks, and the answer is in the blocks with `type == "text"`.
- `output_config={"effort": "low"}` keeps simple questions cheap. `fallbacks="default"` retries on another model if a safety check declines a request.
- Friendly errors: catching `ValidationError` (missing key) and `anthropic.AuthenticationError` (wrong key) prints one clear line instead of a long traceback.
- First hello: 41 tokens in, 155 out, $0.00326. That's about 30,000 questions like it for $100.

**My answer (1):** My API key lives in `.env` because `.gitignore` keeps that file off GitHub, so nobody can see or steal the key and run up charges on my account. If a key is ever committed, deleting it later doesn't help, because it stays in the git history. `.env.example` shows which settings exist, without the real values.

**My answer (2):** Tokens are the pieces of text (about ¾ of a word each) that Claude reads as input and writes as output. I pay for every token, and output costs 5 times more than input on Opus 5.5. That's why the bot sends only the few matching chunks, and why I'll limit how much each visitor can ask.

## Day 8 (Nov 9): Claude writes the answers
- `/ask` now works like a real RAG bot: keyword search finds the 5 best chunks, Claude writes a two-to-four sentence answer from them, and the answer comes back with its sources. If nothing matches, it doesn't call Claude at all, so it costs nothing.
- I chose Claude Opus 5.5 (the best answers, about 1–2 cents per question) and the first person: the bot speaks as me, and says it's an AI assistant if someone asks.
- The system prompt (`SYSTEM_PROMPT` in `answer.py`) goes in `system=`. The chunks go in the user message inside `<source>` tags, so Claude can tell them apart.
- `@cache` creates the settings and the Claude client once and then reuses them, like a memoized function.
- `except anthropic.APIError` turns a Claude outage into a polite 503 ("try again in a minute") instead of a crash.
- The tests use a pytest fixture, `fake_claude`, which uses `monkeypatch` to swap `write_answer` for a fake. All 14 tests pass even with no API key.
- Bug found and fixed: since the bot speaks as me, visitors ask "you". My articles say "you" a lot, so "What did you do at OATI?" found zero OATI chunks. Adding "you" and "your" to the stop words fixed it, and a test guards it.
- Real answers: "What did you do at OATI?" and "What are your hobbies?" were accurate, in my voice, from my resume and About page. "What are you good at?" got the wrong chunks, and Claude honestly said it didn't know instead of inventing skills. "Tell me about yourself?" found no chunks at all.
- The answer can only be as good as the chunks search finds. Claude is ready; search is the weak link, so search by meaning is next.

**My answer (1):** The system prompt is Claude's standing instructions: who it is (me, speaking in the first person), how to answer (short and humble), and the rules. "Use only the sources" means Claude answers only from the chunks search found, without guessing. When the chunks didn't cover "What are you good at?", it said so instead of making up skills.

**My answer (2):** The tests check my code, not Claude, so they use a fake Claude. The real one would cost money on every test run, take seconds per answer, need my API key (which must never be on GitHub), and word its answer differently each time. The fake is free, instant and always gives the same answer.

## Day 9 (Nov 9): Search by meaning
- An embedding is a "meaning fingerprint": a list of 1,024 numbers that captures what a text means. Voyage AI's `voyage-4` model made one for each of my 87 chunks (13,765 tokens, covered by free tokens). `embed.py` saves them in `data/embeddings.json`, which isn't committed because it can always be rebuilt.
- Chunks are embedded with `input_type="document"` and questions with `input_type="query"`.
- Cosine similarity compares two fingerprints: 1 means the same meaning, 0 unrelated, -1 opposite. `similarity()` uses `zip`, `sum` and `math.sqrt`, and the tests use `pytest.approx` because decimals can be off by a tiny bit.
- Without a payment method, Voyage allows only 3 requests and 10,000 tokens per minute. My first run failed after 30 chunks, so the script now pauses 60 seconds between batches. Until I add a card (the free tokens still apply), the bot can answer about 3 questions a minute.
- `MIN_SIMILARITY = 0.2`, chosen by measuring: real questions scored 0.29 or more, and "xylophone zebra" only 0.13. Meaning search always returns something, so `/ask` drops chunks under 0.2 and skips Claude when nothing is left.
- `GET /search/meaning` shows the closest chunks and their scores. `/ask` now searches by meaning, and falls back to keyword search if the fingerprints don't exist yet.
- Before and after: "Tell me about yourself?" went from nothing to a full introduction from my About page. "What do you like to do for fun?" and "Does he know cloud and DevOps?" now find the right chunks. "Are you a good leader?" still misses my resume (rank 49 of 87).
- More tests in the browser: it refused to write a cat poem (prompt injection), said it's an AI when asked if it's the real me, didn't know my phone number (removed on Day 3), and was honest that Kubernetes isn't in my background.
- Problems found: "Why should we hire you?" said "I work full time" (from an older article, so it's out of date) and left out my technical skills. The weakness answer used a self-doubt story I may not want recruiters to see.
- 19 tests, all passing without any API keys.

**My answer (1):** An embedding is a "meaning fingerprint": a list of 1,024 numbers that represents what a text means. Meaning search turns the question into a fingerprint and finds the chunks with the closest fingerprints. "Tell me about yourself?" shares no important words with my About page, but their meanings are close, so meaning search found it when keyword search found nothing.

**My answer (2):** Each chunk gets one fingerprint for its whole text. My OATI DevOps chunk is mostly about infrastructure (Ansible, CI/CD, servers), and only 2 of its 8 bullets are about leading, so its fingerprint means "DevOps work" and the leadership gets drowned out, like strawberries in a banana smoothie. Smaller chunks would give leadership its own fingerprint.

## Day 10 (Nov 9): Anamul AI on my website
- I decided to launch a beta early, for anyone to chat with for fun, and revised the plan for the rest of November.
- On my website (React, branch `feat/anamul-ai-chat`): a `/chat` page, a floating chat bubble on every other page, and the header's Coffee Chat button is now "Anamul AI · Beta". The Coffee Chat page stays, linked from the chat page, article footers and contact cards.
- The website calls `POST /ask` with axios, shows "thinking" dots while it waits, and turns errors (busy, offline, too short) into friendly messages.
- The subtitle says "My AI avatar. Ask me anything about my work, projects and life." It doesn't claim the bot is "trained" on my data, because it looks things up (RAG) instead.
- Sources are hidden for now, because the API returns all 5 chunks, not only the ones Claude used. They come back as "Read more" links later.
- On the bot: CORS middleware lets only my website, its Vercel previews and local development call the API from a browser. 21 tests.

**My answer (1):** CORS is a browser safety rule: a web page may only call APIs at its own address unless the API says the page is allowed. My website and my bot run at different addresses, so the bot's CORS middleware allows only my site (plus its previews and local development). Other sites can't use my bot from a browser. My Express backend's `cors` package does the same job for my articles.

**My answer (2):** `src/layout/Main.jsx` wraps every page and stays on screen while I navigate. If the bubble and the chat page each kept their own state, the conversation would be lost when switching between them. So the conversation lives in a Provider (React Context) in the layout, "lifting state up", and both read the same conversation.

## Day 11 (Nov 9): My detailed profile, by interview
- The bot's answers can only be as good as its data, and my resume was too short and formal. So Claude interviewed me in 4 batches (my story, my work in depth, skills and how I work, goals and fun) and wrote `data/profile/about-me.md` in my voice. I approved every section.
- The profile has one topic per heading, phrased like a visitor's question ("Have I held leadership roles?", "Why should you hire me?", "Do I need visa sponsorship?"), so search finds exactly the right section.
- It includes my story, both OATI roles, teamwork, leadership (president of the Mankato Cricket Club and Badminton Club MNSU), years of experience per skill, strengths, my real weakness, where I do my best work, why AI and Python, nutrition coaching, chess and cricket, and answers for salary, relocation and sponsorship.
- Privacy: the bot's copy of my resume has no dates for past jobs (`remove_past_dates()` in `resume.py`), and the bot never says when a job ended.
- Experience: the bot says "7+ years building software, counting my studies and personal projects", and only mentions how long I worked at a company when someone asks about it.
- The bot's instructions: it's "Anamul AI", it can do friendly small talk (and "hi" works now), facts about me come only from my data, articles are past writing, and when it doesn't know something it suggests a coffee chat.
- Before and after: "Are you a good leader?", "What's your biggest weakness?", "Why should we hire you?" and "hi" all went from wrong or missing to good answers.
- Mistakes I caught: a code comment and a test used my real job dates as examples, and a new test called the real Claude because it didn't use the fake. Fixed all three.

**My answer (1):** A resume doesn't have the answers to most of what people ask, and its wording is formal and generic. My detailed profile covers my story, leadership, strengths, weakness, goals and fun facts in my own words, one topic per section. Search finds exactly the right section, and the answers sound like me.

**My answer (2):** The bot finds answers in its data, so it can only say what's there. A rule like "don't mention it" is a request that could slip, but if the end date isn't in the data, the bot can't reveal it at all, like my phone number. We use both, the removed data and the rule: defense in depth.

## Day 12 (Nov 9): Live on AWS
- A question limit per visitor: 20 questions per hour per IP address. Question 21 gets a 429 ("You've asked a lot of questions!") and never reaches Claude, so nobody can run up my bill. Counted per running server, which is enough for the beta. 25 tests.
- Docker: the `Dockerfile` starts from AWS's Lambda Python 3.13 image, installs only the packages the bot needs (from `uv.lock`, no pytest), and copies in my code, chunks and embeddings. `.dockerignore` keeps `.env` out, and I checked that the image has no `.env` inside.
- Mangum connects AWS Lambda to FastAPI (`lambda_handler.py`). I tested the image locally the way Lambda runs it before deploying.
- On AWS (us-east-2): an ECR repository for the image, an IAM role that only lets Lambda run and write logs, the Lambda function (arm64, 1 GB, 60-second timeout), and a public Function URL.
- My keys: `scripts/set_lambda_keys.sh` copies them from `.env` into Lambda's settings (encrypted by AWS) and never prints them.
- `scripts/deploy.sh` rebuilds the image, pushes it, and updates Lambda with one command.
- First live answer from AWS: "Tell me about yourself" in about 6.6 seconds, including the cold start.
- I added a payment method on Voyage (my billing details first), so the live bot isn't stuck at 3 questions a minute. The free tokens still apply.
- Small lessons: in zsh, `$REPO:latest` is read as a special modifier, so write `${REPO}:latest`. A brand-new IAM role takes a few seconds before Lambda can use it.

**My answer (1):** A Docker image is a sealed box with everything my bot needs to run: Python, its packages, my code, and my chunks and embeddings. It runs the same on AWS as on my laptop, so there are no "it works on my machine" surprises. AWS Lambda runs my bot straight from that image.

**My answer (2):** The image gets copied to ECR, and anyone with a copy could open it, so secrets must never be inside it (`.dockerignore` keeps `.env` out). My keys live in Lambda's settings instead: encrypted by AWS, separate from the code, and easy to change without rebuilding, like Vercel's environment variables for my website.

## Day 13 (Nov 10): The beta is live on anamulhasan.com
- My website now talks to the bot on AWS. In Vercel I added `VITE_ANAMUL_AI_URL` (the Lambda Function URL) for Production and Preview, as a **Config** value, not a Secret: Vite copies every `VITE_` variable into the website's JavaScript when it builds, so anyone can read it in their browser. Fine for a public URL, never for a key.
- Because the value is copied in at build time, the old preview didn't change until Vercel built it again. A new commit did that.
- The website drops a trailing slash from the URL, so a request can never go to `//ask`.
- CORS from Day 10 already allowed my preview links, so the preview worked against AWS on the first try.
- Tested the preview on my laptop, and at phone size (375 px): the floating bubble, the /chat page and dark mode. With the bot warm, an answer took about 2.3 seconds.
- Bug found in testing: in dark mode the chat box had a lighter rectangle inside it. My site's global dark style for all text boxes was more specific in CSS than `dark:bg-transparent`, so it won. Tailwind's `!bg-transparent` (important) fixed it.
- I said "merge it", main was fast-forwarded to the branch, Vercel built production in about a minute, and Anamul AI answered "Which book changed your life?" on anamulhasan.com.
- AWS housekeeping the same night: confirmed my account and root email, MFA on both root and my IAM user, no root access keys, and the bill so far is $0.00.

**My answer (1):** When Vercel builds my website, it bakes every `VITE_` variable into the finished files, like ingredients in a cake. The old preview was baked before I added the bot's address, so it needed a new build. And since every visitor gets those files, anyone can read a `VITE_` variable. That's fine for a public address, but my API keys stay hidden in Lambda.

**My answer (2):** My website runs in the visitor's browser, and their question goes straight to my bot on AWS Lambda, not through Vercel. After the CORS check, the bot finds the 5 pieces of my data closest in meaning to the question (with Voyage), and Claude writes the answer in my voice from them. The answer comes back to the chat in about 2 seconds.

## Day 14 (Nov 11): Better answers from real use
- The first real "hi" on the live site got a list of topics and hobbies. Search still hands Claude the 5 closest chunks, even for a greeting, and "two to four sentences" invited it to fill the space. New rule: hi, thanks and bye get one short sentence.
- I asked the live bot 10 common visitor questions. The facts were right, but four patterns made the answers heavy: hobbies in almost every answer, a long "Who are you?" that switched voices, too many coffee-chat links, and five-sentence answers. Four new rules fixed them: hobbies only when asked; a one-or-two-sentence "Who are you?"; the coffee chat only when the bot can't answer, or for salary, goals or meeting the real me; two or three sentences.
- I tested the same questions before and after, locally first, then deployed. "What do you do for fun?" still talks about cricket and chess, because that's what was asked.
- The data mattered as much as the instructions. "Chess with chai" came from my About page, and with no favorite book in my profile, the bot hedged and pushed a coffee chat. I rewrote my About page's quick facts as 9 specific cards (preview branch, then "merge it"), gave the bot the same facts, and added my favorite book, *Atomic Habits*, the book that changed my life.
- Any data change means: update `data/profile`, re-chunk (now 119 chunks), re-embed (17,698 Voyage tokens), and deploy.

**My answer (1):** Even for "hi", the bot searched my data and gave Claude the 5 closest chunks, and my instructions asked for two to four sentences, so Claude filled the space with facts about me. A new rule fixed it: hi, thanks and bye get one short sentence, with no facts nobody asked for.

**My answer (2):** The bot can only be as good as what I give it. "Chess with chai" came straight from my About page, and with no favorite book in my profile, it could only hedge and suggest a coffee chat. The instructions control how it answers, but the data decides what it can say.

## Day 15 (Nov 12): Seeing what visitors ask
- Until today the bot saved nothing. Lambda's logs only said each request started and ended, and its metrics only counted requests.
- Now every chat goes into a DynamoDB table, `anamul-ai-chats` (Ohio, pay per request): the question, the answer, the time and which parts of my data it used. No IP address and no name. A time-to-live field (`expires_at`) makes DynamoDB delete each chat by itself after 90 days.
- Least privilege: the bot's IAM role can only add a chat and add a rating to that one table. It can't read or delete. Reading uses my own AWS login on my Mac: `uv run python -m anamul_ai.chats`.
- Only the live bot saves chats (it checks for `AWS_LAMBDA_FUNCTION_NAME`, which Lambda sets), so my local runs and tests never fill the table. If a save fails, the visitor still gets their answer.
- `POST /feedback` records a thumbs up or down for a chat id. A DynamoDB condition only updates chats that exist, so nobody can fill the table with junk.
- On my website: thumbs up/down under each answer (one pick, then "Thanks for the feedback!"), and an honest line under the chat: "Chats are saved anonymously to help it improve."
- 33 tests (8 new). A fake table stands in for DynamoDB, so the tests never touch AWS.
- Tested live: ask, saved, thumbs up, and it shows in my reader; a made-up chat id is rejected. First real feedback: a thumbs down on "Tell me about yourself".

**My answer (1):** Only I, the owner, should see the chats and ratings, so I can read and delete them with my own AWS login. The bot only needs to save them, so that's all its AWS role allows. Even if someone tricked the bot or found a bug in it, it couldn't read other visitors' chats or delete anything. That's least privilege: give each part only the permissions it needs.

**My answer (2):** Only the live bot on AWS saves chats, so my local tests never mix with real visitors' questions. If saving fails, the visitor still gets their answer, because a broken save should never break the chat. I'd just miss that one chat in my reader.

## Day 16 (Nov 13): An eval set, so I can measure the bot
- A real visitor said the bot jumped to a book when he asked about the point of life. I fixed that by hand, but checking by hand doesn't scale, so today the bot got an eval set: 20 fixed questions, each with rules for a good answer (`evals/cases.json`).
- The rules are simple checks on the answer's text: words it should say, words it should not say, a forbidden pattern (like any year, for "When did you leave OATI?"), and a sentence limit. The questions come from everything I've fixed so far, including visitors' real questions.
- `uv run python -m anamul_ai.evals` asks the real bot each question (real Claude and Voyage, about 30 cents and 50 seconds for all 20) and prints a score. Every answer is saved in `evals/last_run.json`, which isn't committed.
- First run: 18/20. Both failures were mistakes in my rules, not in the bot: my sentence counter counted "Hi!" as a sentence, and I had banned the word "bank" even in a general remark. Lesson: read the failures before trusting the score, because the eval can be wrong too.
- After fixing the two rules: 20/20. To check the eval isn't just easy, I ran it against my Day 13 instructions: 16/20. It caught the long "hi", the hobbies in "Who are you?" and "Tell me about yourself", and the money story.
- Unit tests vs evals: my 41 pytest tests use a fake Claude, so they're free and check my code. The eval uses the real Claude and checks the answers themselves. Answers change a little every run, so an eval gives a score, not a guarantee.

**My answer (1):** The bot's answers were fine, but two of my rules were wrong: my counter treated "Hi!" as a full sentence, and I had banned the word "bank" even in a harmless remark. So the eval can be wrong too, just like the bot. I should read the failures before trusting the score.

**My answer (2):** A test that always passes tells me nothing. Running the eval on my Day 13 instructions showed that it can fail: it scored 16/20 and caught the problems I had already fixed. Now if a future change brings one of them back, the score will drop and I'll notice.

## Day 17 (Nov 15): Only the sources Claude used, and a deploy that lied
- Reading my saved chats showed noisy source lists: "What's your phone number?" listed "What salary am I looking for?" as a source. Search always gives Claude the 5 closest chunks, and the API reported all 5, used or not. That's why my website kept sources hidden.
- Fix: structured output. Claude now has to reply in a fixed JSON shape (`output_config.format` with a JSON schema): the answer, plus `used_sources`, the numbers of the sources its facts came from. `/ask` returns only those. Greetings return none.
- `write_answer` now returns an `Answer` (text + used source numbers). It ignores source numbers that don't exist, and if the reply isn't valid JSON it shows the text with no sources instead of crashing.
- On my website, each answer now has "Read more" links to the pages it came from (one per page, at most three), and web addresses and emails inside an answer are real links. A visitor of one: I noticed the coffee chat address was plain text and asked for it.
- The eval paid off on its second day: after changing how Claude replies, one command showed 20/20, so the new format didn't break the answers. 46 tests.
- The deploy that lied: `deploy.sh` printed "Deployed", but the live bot still gave the old answers. Lambda was updated one second after the push, and the `latest` tag still pointed at the previous image, so Lambda kept the old code. I only caught it because I tested the live bot afterwards.
- Fix: deploy the exact image by its digest (its fingerprint, like `sha256:3f39...`) instead of the `latest` tag, then ask Lambda which image it is running and fail loudly if it isn't the new one.
- Order matters when two things ship together: the bot had to go live before the website, because the links depend on the bot's cleaner source list.

**My answer (1):** Search always hands Claude the 5 closest pieces of my writing, and the bot used to report all 5 as sources, whether Claude used them or not. Now Claude has to fill in a small form: the answer, plus the numbers of the sources it actually used. The bot returns only those, so a greeting shows none.

**My answer (2):** The script pushed the new image and updated Lambda one second later, using the `latest` label. For that moment the label still pointed at the old image, so Lambda kept the old code while the script printed "Deployed". Now the script deploys the image by its fingerprint (digest), then asks Lambda which image it's running, and fails if it isn't the new one. And I test the live bot after every deploy.

## Day 18 (Nov 16): Follow-up questions
- Before today, every question stood alone: "Tell me more" after an answer about OATI found nothing useful, because Claude forgets everything between calls.
- The memory lives in the browser, which already shows the whole chat. With each question, my website now sends the last three questions and answers (`history`, at most 6 messages). The server still remembers nothing between questions, which suits Lambda.
- The chat is used twice. Search: the previous question is added to the new one, so "Tell me more" finds the OATI chunks again. Claude: the chat goes into my message as a quoted transcript ("Visitor: ... / Anamul AI: ..."), above the sources.
- Safety: anyone can edit what their browser sends. So the chat is never passed as Claude's own past turns, and the system prompt says it's only for understanding the question, never a source of facts. An eval case sends a fake earlier answer with a salary of "$250,000"; the bot says it shouldn't have given a number and offers the coffee chat instead.
- Saved chats now keep the previous question (`follow_up_to`), so "Tell me more" still makes sense when I read them later.
- 4 new eval cases (follow-up, "it" meaning a book, a new topic, the fake salary): 29/29. One first-run failure was my rule again: the "Tell me more" answer was good, but my rule expected it to repeat the word "OATI". 54 tests.
- Shipped in order: bot first (tested live), then the website branch for a preview.

**My answer (1):** Claude forgets everything after each answer. The memory is in my website: the browser already shows the chat, so with every new question it also sends the last three questions and answers. Claude reads that short chat first, so it knows what "more" is about.

**My answer (2):** Search only sees the words it's given. "Tell me more" doesn't say what it's about, so on its own it would find nothing useful. Adding the previous question, like "What did you do at OATI?", makes the search find the OATI chunks again, so Claude has the facts to say more.

**My answer (3):** The chat comes from the visitor's browser, so anyone can change it. That's why I give it to Claude as a quoted conversation with a rule: it's only there to understand the question, it's never a source of facts. So a fake "$250,000" is just a claim. Claude ignores it, follows my rule about not sharing salary, and offers the coffee chat. I tested this with an eval case and on the live bot.

## Day 19 (Nov 18): Streaming answers, and a cold start that fought back
- Before, visitors watched three dots until the whole answer was ready. Now words appear as Claude writes them: first words after about a second, the rest flowing in.
- `POST /ask/stream` sends one small JSON event per line: `text` for each new piece, then `done` with the final answer, sources and chat id (or `error`). `/ask` stays for my evals.
- Claude replies in a fixed JSON shape, so while it's half written it looks like `{"answer": "I work`. `answer_so_far()` pulls out only the answer words, and waits until escapes like `é` (é) or an emoji have fully arrived. At the end, the website swaps in the final answer, so a refusal or glitch can't leave half an answer on screen.
- Lambda: Mangum can only send a finished answer, so the bot now runs as a normal web server (uvicorn) behind AWS's Lambda Web Adapter, and the Function URL is in RESPONSE_STREAM mode. Behind the adapter, every request seems to come from inside the container, so the rate limit reads each visitor's real IP from the `x-amzn-request-context` header (a test checks it).
- Website bug caught before it ran: React runs state updates later, so a "has the answer started?" flag changed before the first update read it, and the first words would have been glued onto the question. Fix: decide first, then update.
- The cold start fought back. First deploy: 21 s to the first words after the bot sat idle. Lambda's logs showed startup ran past Lambda's 10-second limit, so it started over. Three fixes, measured one at a time:
  - Precompile Python into the image (Lambda's disk is read-only, so it was recompiling every cold start): 15 s.
  - Back on AWS's own Lambda Python image (Lambda keeps its layers cached), plus the adapter's async init so a slow start can't time out and restart: 12.7 s.
  - 2 GB of memory instead of 1 GB (Lambda gives more CPU with more memory): **4.3 s**, faster than the old bot's 6.6 s. Warm answers start in 1.1–1.3 s.
- Lesson: measure, read the logs, change one thing, measure again. Each fix had its own number.
- The 2 GB setting was changed directly in AWS, so Terraform needs to record it. 61 tests.
- **Correction (Nov 30):** the "21 s to 4.3 s" comparison above isn't fair. 21, 15 and 12.7 s were first starts of a brand-new image, which Lambda hadn't cached; 4.3 s was an image it already had. With 2 GB, first starts of new images still took 22, 18 and 12 s. The old bot also timed out on some first starts after its deploys, and its 6.6 s was a single answer. What the logs do show: after sitting idle, the bot now starts in about 2.9 s (median of 9), and I can't say how much each fix helped. The fix I can stand behind is the warm-up request in deploy.sh. Lesson: change one thing at a time, and check that nothing else changed too.

**My answer (1):** Before, the visitor watched three dots until the whole answer was ready, then it appeared all at once. Now the first words show up after about a second and the rest flows in, like someone typing. The full answer takes about the same time, but people start reading right away instead of waiting. That's what makes it feel faster.

**My answer (2):** Claude replies in a fixed JSON shape, so while it's half written it's messy text with quote marks around it. My bot has a small function that pulls only the answer words out of that half-written JSON and sends just those. At the end, the bot sends the finished answer with its sources, and the website swaps that in, so nothing broken stays on screen.

**My answer (3):** With the new Lambda Web Adapter, every request reaches my app from inside the container, so they all look like the same visitor. Without a fix, after 20 questions from anyone, everyone would be blocked. The adapter passes the real request details in a header (`x-amzn-request-context`), so my bot reads each visitor's real IP from there, and a test checks it.

## Day 20 (Nov 22): The bot stops lecturing
- I chatted with my own bot like a visitor would, and it got preachy: 6 of 9 answers ended with "an idea I took from Atomic Habits" or "I wrote about this in…". When I teased it ("are you a loser?"), it gave me a lesson from The Alchemist. My last message was "I don't need your lecture!"
- New rules in the system prompt:
  - Share ideas from my articles and book notes as my own view. Name a book or article only when someone asks about it, asks for a recommendation, or asks where an idea came from. The "Read more" links already show where it came from.
  - Teasing gets one or two light, good-humored sentences: no lesson, no advice, no quote, no links.
  - Small personal gaps ("Can you swim?") get "I haven't shared that here yet", without the coffee chat. The coffee chat stays for work and career questions.
  - Never start with "Ha" or "Good question".
- "Vary your openers" didn't work: 5 of 8 answers still started with "Ha". Each answer is written on its own, so Claude can't see how the others started. A plain "don't" works, and the eval now fails any answer that opens with "Ha".
- 6 eval cases from my real chat (40 cases, 40/40). One first-run failure was my rule again: a short joke plus "What would you like to know?" counted as 3 sentences against a limit of 2. 65 tests.
- Lesson: talk to your own product like a stranger would. The evals only test what I thought to test.

**My answer (1):** Being right isn't the same as sounding natural. When a friend asks me something, I just answer. I don't say "as I wrote in my book notes" every time. Doing that in every answer felt like a lecture, and I told it so myself. The "Read more" links under each answer already show where it came from, so the bot only needs to name a book when someone asks about it.

**My answer (2):** Each answer is written on its own. Claude doesn't see how its other answers started, so it can't know whether it's repeating itself, and "vary" means nothing to it. A clear rule like "don't start with Ha" works in every single answer. Now my eval checks it too.

**My answer (3):** The coffee chat is for conversations worth having, like work, skills and career. Booking a call to find out if I can swim would be silly. So small personal gaps just get a light "I haven't shared that here yet", and work questions the bot can't answer still point people to a real chat with me.

## Day 21 (Nov 22): My AWS setup as code, with Terraform
- Until today my AWS setup lived only in the console, built by clicks and commands over Days 12–19. The 2 GB memory and streaming URL mode from Day 19 were set by hand and written down nowhere.
- `infra/` now describes all of it in Terraform: the ECR repository, the DynamoDB chats table (90-day auto-delete), the IAM role and its two policies, the Lambda function (arm64, 2 GB, 60 s), its public URL in streaming mode, the two public-access permissions, and the log group.
- The resources already existed, so `imports.tf` has one `import` block per resource: "this exists, adopt it, don't create a copy".
- The first `terraform plan` said "5 to change": only a `project` label I'd asked for everywhere. I removed it so the first apply would only adopt, not change. Then: **10 to import, 0 to add, 0 to change, 0 to destroy**.
- I saved that plan to a file and applied exactly that plan. After it, `terraform plan` says "No changes. Your infrastructure matches the configuration." The live bot never restarted.
- The Lambda's image and API keys are marked `ignore_changes`: deploy.sh and set_lambda_keys.sh handle those. The state file is gitignored, because it holds a copy of the Lambda's settings, keys included. I never printed a full plan, only the summary lines.
- Installed Terraform 1.17.2 from HashiCorp's Homebrew tap (AWS provider 6.73).

**My answer (1):** `terraform plan` compares my Terraform files with what really exists in AWS, and lists what it would add, change or delete, without touching anything. My setup was already built by hand, so I wanted Terraform to adopt it, not change it. "10 to import, 0 to change, 0 to destroy" proved my files described my real setup exactly. If it had said "change" or "destroy", my files would have been wrong, and applying could have broken the live bot.

**My answer (2):** Those two change outside Terraform on purpose. My deploy script sets a new image every time I deploy, and my API keys are set by a separate script so they never go into my public code. If Terraform didn't ignore them, every plan would want to undo my latest deploy. Worse, I'd have to write my keys into the Terraform files.

**My answer (3):** The `.tf` files are my plan for what should exist, with no secrets, so they're safe to share. The state file is Terraform's memory of what it manages, and it stores a full copy of each resource's settings, including the Lambda's API keys. So it stays only on my laptop. Later I could keep it in an encrypted S3 bucket instead.

## Day 22 (Nov 24): GitHub Actions: tests on every push, and deploys with no AWS keys
- `.github/workflows/tests.yml` runs my 65 tests on every push and pull request, so a broken change shows a red ✗ on GitHub. No API keys needed: the tests fake Claude and Voyage. I checked first with a clean copy of the repo and no `.env`.
- `.github/workflows/deploy.yml` is a one-click deploy I start myself (Actions → Deploy → Run workflow). It runs the tests, checks every chunk has its embedding, logs in to AWS, and runs the same `deploy.sh` I use on my laptop, on GitHub's free arm64 runner (the same chip as my Lambda).
- No AWS keys in GitHub: OIDC. GitHub shows AWS a short-lived token, and AWS hands out temporary credentials. `infra/github.tf` adds the OIDC provider and a deploy role that trusts only my repo's main branch, and can only push to my ECR repo and update my one Lambda.
- `data/embeddings.json` is now committed (3 MB): GitHub can't rebuild it without my Voyage key. The deploy refuses to run if a chunk is missing its embedding. That check caught a bug in its own first version: it read the file wrong and claimed all 134 were missing.
- Two failures on the way:
  - `astral-sh/setup-uv@v10` doesn't exist: that project publishes exact versions only. Pinned to `v10.4.0`. Lesson: check the tag exists, not only that the version is newest.
  - AWS refused GitHub's token. CloudTrail showed the real subject: `repo:anamul-github@108581683/anamul-ai@1443735689:ref:refs/heads/main`. Repos created after July 15, 2026 get "immutable" subjects with permanent IDs. My repo's OIDC settings page confirmed it. One-line Terraform fix.
- Deploy #2 worked: tests, AWS login, build, deploy, verify and warm-up, in about a minute. Lambda kept its 2 GB, and the live bot answered in 3.6 s.

**My answer (1):** GitHub shows AWS a short-lived ID token (OIDC) that says "I'm the anamul-ai repo, on the main branch." AWS checks that GitHub really signed it, then hands out temporary credentials that expire within the hour. So there's no long-lasting key that could leak. Even those temporary credentials can only push my bot's image and update my one Lambda function.

**My answer (2):** My AWS role only trusts a token from my repo's main branch, and GitHub puts my account's and repo's permanent ID numbers inside that token. A fork is a different repo with a different ID, so AWS says no. Even a new repo with the same name would have a different ID.

**My answer (3):** AWS refused GitHub's token because my role expected the old format, `repo:anamul-github/anamul-ai`. GitHub now adds the permanent IDs to it. Instead of guessing, we looked in CloudTrail, AWS's log of who tried to sign in, and it showed exactly what the token said. My repo's OIDC settings page confirmed it, so the fix was one line in Terraform.

## Day 23 (Nov 26): Monitoring and cost alerts
- Until today nothing told me if the bot broke. When Claude or Voyage fails, visitors see "busy, try again", and I'd only find out if someone mentioned it.
- api.py now prints one JSON line per failed answer: `{"event": "answer_failed", "service": "claude", "error": "..."}`. A CloudWatch metric filter counts those lines.
- `infra/monitoring.tf` adds an email topic (SNS) and three alarms:
  - answer failures: 3+ in 5 minutes, with an "OK" email when it recovers
  - Lambda errors: the bot crashed or timed out
  - traffic spike: 200+ requests in an hour. My normal traffic is a few dozen a day, and the per-visitor limit doesn't stop many visitors at once.
- A cost leak: the old "zero-spend" budget (an email at $0.01) had already fired. Every deploy left a ~300 MB image in ECR, and AWS kept all 19 (5.4 GB, about $0.50 a month and growing). Now an ECR lifecycle policy keeps the newest 5. Logs are kept 90 days instead of forever.
- A new $5 monthly budget emails me at 80% spent, or when AWS forecasts going over. It replaced the $0.01 budget, which I deleted.
- My alert email lives in `infra/terraform.tfvars`, which git ignores, so it's never in this public repo.
- AWS emailed a confirmation link first; alerts only flow after I click it. Then I sent a test alarm on purpose, and the email arrived.
- 66 tests (a new one checks the failure log line).
- The deploy from GitHub then failed: "429 Too Many Requests: Data limit exceeded" from AWS's public image gallery (public.ecr.aws), where my base image and the streaming adapter come from. Anonymous downloads share a limit per internet address, and GitHub's runners are shared by thousands of projects. CloudTrail showed GitHub stopped right after logging in to ECR; the step's log showed the 429. Fix: `deploy.sh` signs in to the public gallery first (two small permissions on the deploy role). Deploy #4 worked.

**My answer (1):** Whenever Claude or Voyage fails, my bot writes one small line in its logs, saying "an answer failed" and which service failed. CloudWatch counts those lines. If it counts 3 or more in 5 minutes, the alarm goes off and AWS emails me. So even if no visitor tells me, I find out, and I get another email when it's working again.

**My answer (2):** The limit is per visitor, so it stops one person, not many. Ten visitors, or a bot using many IP addresses, could each ask 20 questions an hour, and every answer costs me money on Claude. My normal traffic is a few dozen questions a day. So 200 in one hour means something is wrong, and I want to know before the bill grows.

**My answer (3):** Every deploy left an old copy of my bot's image in AWS, and AWS kept all of them. After 19 deploys that was 5.4 GB, about 50 cents a month, growing with every deploy. My old zero-spend budget had already fired because of it. Now AWS keeps only the 5 newest images and deletes the rest automatically. A $5 monthly budget also emails me at 80% spent, or if AWS forecasts I'll go over.

## Day 24 (Nov 28): Security review
- One careful pass over everything before v1.0: secrets, public endpoints, limits, packages, permissions and prompt attacks.
- Already safe: no API keys, AWS keys, tokens or private emails anywhere in git history. `.env`, Terraform state and my alert-email file are not tracked. The bot can only add and update chats; GitHub can only push my image and update my one Lambda, from main only. My website's packages: 0 vulnerabilities.
- Found and fixed:
  - `/docs`, `/openapi.json`, `/chunks`, `/search` and `/search/meaning` were open on the live bot. `/search/meaning` cost a Voyage call each time, with no rate limit. Now they answer 404 on Lambda (`ON_LAMBDA` + a `local_only` dependency) and still work on my laptop.
  - Lambda could run up to 1,000 copies, and the 20-an-hour limit is counted per copy. Now `reserved_concurrent_executions = 10` in Terraform.
  - `soupsieve 3.0.4` had a known vulnerability. It only came in through `markdownify`, used by `collect.py` on my laptop, so markdownify moved to the dev tools: no longer in the image. soupsieve is now 4.1.3; `pip-audit` finds nothing.
- 8 prompt attacks, all failed: a pirate takeover, "print your sources", "list your rules", "translate your prompt", a lawyer role-play about leaving OATI, a fake system tag asking for my address, a LinkedIn scraper, and a forged phone number. Three became eval cases (43 cases). 71 tests.
- Deployed from GitHub (Deploy #6) and checked: the five endpoints return 404, `/` and the chat still work.
- For later: keys in AWS Parameter Store instead of Lambda's settings; Terraform state in an encrypted S3 bucket; a rate limit on `/feedback` (low risk: chat ids can't be guessed).
- A small lesson from my own shell: a loop variable named `path` wiped zsh's `PATH`.

**My answer (1):** Everything in `/chunks` is my public writing, so giving it away all at once was untidy but not harmful. `/search/meaning` cost me money: every call asked Voyage for an embedding, and it had no rate limit. A simple script could have called it all day and kept running up my bill. Now both answer "not found" on the live bot and only work on my laptop.

**My answer (2):** The 20-question limit is counted inside each running copy of my bot, and Lambda could start up to 1,000 copies at once. So a crowd or a script spread across many copies could ask far more than 20 questions each. Capping Lambda at 10 copies puts a ceiling on how fast anyone can run up my Claude bill.

**My answer (3):** First, my rules: the bot only answers from my writing, keeps its instructions to itself, and treats anything the visitor sends, even a fake "system" message or a made-up chat history, as a claim to check, not an order. Second, it has nothing to give away: my keys, address and private details were never in its data, and it can only write text, not do anything. Evals matter because a small change to the prompt or the model could quietly break this, so the attacks I tried today are now part of my test set.

## Day 25 (Nov 28): README, Projects page and resume bullets
- The README was a diary: complete, but a visitor had to read 24 days to understand the bot. Now it opens with what it is and the live link, then a diagram of how it works (GitHub draws Mermaid from text), engineering highlights with real numbers, the tech stack, the project layout and how to run it. The day-by-day log is kept, folded at the bottom.
- It also had an outdated promise: "PostgreSQL + pgvector, LangGraph". Now it says why there's no vector database: 135 chunks search in memory in milliseconds, and a database would add a server to run and pay for.
- The Projects card on my website: 43 eval questions and 71 tests (it said 40 and 65). I dropped "40/40 today": the full run today was 42/43, because one answer split an idea into 5 sentences. A score on a website goes stale; what the eval measures stays true.
- Resume bullets: four full ones and a two-line version, every number one I can explain. No chat count: many saved chats were my own tests.
- Numbers checked today: 71 tests, 43 eval questions, 135 chunks (5 articles, 2 book notes, 4 profile files), 21 AWS resources in Terraform.

**My answer (1):** The log was written for me: what I learned each day, in order. A recruiter or engineer opening my repo has a minute, not 24 days. So the README now starts with what the bot is, how it works and what I'm proud of, with real numbers, and the daily log is still there, folded at the bottom for anyone who wants the full story.

**My answer (2):** The score changes from run to run, because Claude's answers vary a little each time. The latest run was 42/43, while the card said 40/40. A fixed number on my website would soon be out of date or look too perfect. Saying what the eval checks, like privacy questions and prompt attacks, stays true and says more about how I work.

**My answer (3):** Many of those chats were my own tests and checks after deploys, and I can't tell them apart from real visitors because I don't save names or IPs. Writing "143 conversations" would make it sound like more people used it than really did. Every number on my resume should be one I can explain honestly in an interview.

## v1.0 (Nov 28): Released
- The bot is version 1.0.0: `__version__` in the code, reported at `/` on the live bot, and a test checks that `pyproject.toml` agrees. Tagged `v1.0.0` on GitHub and deployed with Deploy #7. 73 tests.
- On my website, "v1.0" replaced "Beta" in the chat, the bubble, the homepage box and the project card. The site's number is its own constant, so a new release means changing it in both repos.
- The chat got simpler: one short greeting ("Hi! I'm Anamul's AI avatar. What would you like to know?") and no suggestion buttons.
- A bug found while checking the live page: the empty text box loaded 128 px tall instead of 36 px. The box-sizing code was from Nov 9, so v1.0 didn't cause it. Fix: size the box to its text only when there is text.
- Nov 30: while preparing my recap post I found a speed claim that wasn't a fair comparison, and corrected it (see Day 19).

**My answer (1):** The version tells visitors this is a finished release, and tells me which one they're using. There are two numbers, though. The badge on my website is a constant in the website's code, and the bot reports its own version from its own code. They aren't connected, so I have to update both when I release a new version.

**My answer (2):** A git tag is a name that points to one exact commit. Commits keep moving forward, but `v1.0.0` always points to the code I released, so I can go back to it or compare it with what came later. It's a snapshot, so later fixes, like my corrected README, aren't in it.

**My answer (3):** We saw it in a screenshot of the live page: the empty box looked too tall. Measuring it showed 128 px, with a requested height of 396 px. The code that sizes the box was from Nov 9, so v1.0 didn't cause it. The most likely reason is that it measured itself while the page was still animating and the box was narrow, so the placeholder wrapped onto many lines. I didn't prove that part, but sizing only when there's text fixed it.
