---
name: explain-for-audio
description: Guide manual transformation of source content into an audio-friendly transcript for listening-first delivery. Use when you need to rewrite content into a line-delimited transcript by hand, translate code paths commands syntax and URLs into conversational meaning, preserve important concrete values, and improve listener retention with clear paraphrasing and repetition.
---

Use this skill to produce a line-delimited transcript file that is authored manually for audio-only listening.

Each non-empty transcript line should be one spoken chunk if the transcript is later used with TTS. Keep transcript lines short and listenable.

This skill is for transcript transformation only. Do not auto-generate the transcript with a script in this skill. The transcript should be manually written and reviewed so pronunciation and listening flow are intentional.
Do not read code, commands, URLs, flags, file paths, or punctuation-heavy strings verbatim unless the exact text is the topic.

## Workflow

### Draft the Transcript Manually

Write the transcript by hand from the source content. Treat this as editorial work for listening quality, not literal conversion.

Use these rules while drafting:

- Keep one spoken idea per line.
- Keep lines short enough to sound natural when read alone.
- Do not narrate document syntax such as headings, bullets, or list numbers.
- Convert document structure into natural transitions (for example, `first`, `next`, `here is the main point`, `if you want more detail`).
- Rewrite file paths as meaning, not punctuation (for example, `src/app.ts` -> `the app file under the source directory`).
- Rewrite commands as intent plus tool name (for example, `uvx --from edge-tts edge-tts` -> `run the edge tts tool with uvx`).
- Rewrite URLs as page descriptions (for example, `https://docs.astral.sh/uv/guides/tools/` -> `the tool guide page on uv's official documentation`).
- For code explanations, keep the concept-carrying meaning, but convert raw code identifiers into plain spoken words (for example, `ThreadPoolExecutor` -> `thread pool executor`, `subprocess.run` -> `the subprocess run function`). Do not read camel case, snake case, or dotted identifiers verbatim.
- For function definitions and function calls, speak the parameter structure in plain language (for example, `the function takes 2 arguments`, `the first argument is the command`, `it also passes a timeout named argument`).
- Preserve concrete values such as numbers, counts, percentages, durations, file names, and status codes whenever they carry meaning.
- When the source gives an exact number, say the exact number (for example, `10 percent`, `30 seconds`, `4 workers`) instead of replacing it with vague words like `slightly` or `a few`.
- For `KEY=VALUE` patterns, describe both the key and the value explicitly, then explain the effect if it is obvious (for example, `set node underscore env to production for this command`, and note that `node underscore env` is a common environment key).
- Simplify long strings, IDs, hashes, and flags to the core meaning unless the exact text is required.
- For errors, keep the important meaning and any useful codes, but avoid reading class names verbatim unless truly necessary.
- Prefer extra explanation over losing information. If a simplification drops a meaningful detail, add a follow-up line that restores it.
- Add short clarifying phrases when needed (for example, `in other words`, `that is the setup step`, `this is the main app entry file`).
- For complex ideas, repeat the meaning in a second line using simpler wording or a different angle.
- Summarize dense code blocks instead of reading raw code unless the exact code text matters.

Manual transcript writing is the main quality control step for this skill.

### Transcript Checklist

- Read the transcript aloud once before synthesis.
- Split long lines that sound like run-on sentences.
- Replace ambiguous punctuation-heavy text with explicit spoken words.
- If a line sounds like you are dictating symbols, rewrite it as a conversational explanation.
- If a line starts with `heading`, `bullet`, or `item`, rewrite it into natural spoken phrasing.
- If a line is dense or easy to miss, add a follow-up line that repeats the same takeaway more simply.
- Check that important numbers and exact values are still present after paraphrasing.
- Keep acronyms or names in the form you want the voice to pronounce.

### Transcript Example (manual)

```text
Here is a quick release notes summary.

First, open the app file in the source directory.
Next, run the edge text to speech tool with uvx.
In other words, use uvx to launch the text to speech tool without a separate global install step.
If you need the setup details, check the tool guide page on uv's official documentation.
```

### Translation Examples (Meaning-First)

Use these examples as style references. The goal is not to pronounce symbols correctly. The goal is to communicate meaning clearly to a listener.

### Audio Retention Pattern (Repeat for Takeaway)

Audio is linear and easy to miss. For complex content, one pass is often not enough.

Use a layered pattern:

1. Say what it is doing.
2. Say why it matters or what changes.
3. Restate the takeaway in simpler words.

Do not repeat the same sentence word-for-word. Repeat the meaning with different wording.

```text
Run the transcript-to-audio step with eight parallel workers, and resume any chunks that are already done.
That makes the job faster and avoids redoing finished work.
So the main idea is: continue where you left off, but process multiple chunks at the same time.
```

```text
This function runs a command, captures the output, and waits up to the configured timeout.
It also avoids auto-raising on errors so the script can decide what to do next.
In plain English, it runs the command safely and gives the script full control over error handling.
```

```text
Open the tool guide page on uv's official documentation.
That is the page you want if you need the command format for uvx tools.
So if you get stuck on tool invocation, that is the reference to check.
```

### Repetition Heuristics (When to Repeat)

Repeat the meaning when the line includes:

- Many options or flags.
- Nested function arguments or JSON.
- New concepts or unfamiliar tools.
- A critical warning, caveat, or irreversible action.
- A key takeaway the listener must remember later.
- Any exact number, limit, timeout, count, or percentage that the listener may need later.

Do not over-repeat simple facts. Use repetition strategically for retention.

### File Paths

```text
src/app.ts
-> the app TypeScript file under the source directory

src/components/PlayerCard.tsx
-> the player card component file in the components folder, in tsx format

config/.env.example
-> the example environment configuration file in the config folder

/Users/username/repositories/github/farm-boss
-> the local Farm Boss project folder on this machine, under the users username repositories github path
```

### Document Structure (Headings, Bullets, Numbered Lists)

```text
# Release Notes
-> here is a quick release notes summary

- Update the app config
-> update the app configuration first

1. Install dependencies
2. Run the build
-> first install the dependencies, then run the build
```

### Commands

```text
uvx --from edge-tts edge-tts
-> run the edge tts tool with uvx

npm run build
-> run the project's build step

pytest tests/test_audio.py -k chunk
-> run the audio test file and filter to tests related to chunk behavior

git checkout -b codex/audio-skill
-> create and switch to a new branch named codex slash audio dash skill for this work
```

### Flags and Options

```text
--workers 4
-> use 4 parallel workers

--resume
-> resume the job and skip chunks that are already done

--voice en-US-AriaNeural
-> use the Aria English voice

--no-ffmpeg
-> skip ffmpeg and use the fallback audio merge method
```

### Complex Commands (Many Flags, Mixed Formats)

Use a compression strategy for long commands:

- Start with the action and tool.
- Keep the tool or command name when it is the core mechanism (for example, `uvx`, `ffmpeg`, `curl`, `docker`).
- Name the target or input/output.
- Mention only the flags that change behavior in a meaningful way.
- Mention important defaults when the command explicitly sets some values and leaves others unchanged.
- Explain the command as behavior, not as a list of flags.
- Preserve important concrete values in the explanation (for example, `8` workers, `180` seconds, `+10%` rate, and output file names).
- Skip mechanical syntax details unless they are the point.
- For complex commands, consider a second line that restates the command as an outcome or takeaway.

```text
python3 scripts/generate_edge_tts_audio.py transcript.txt output.mp3 --workers 8 --resume --voice en-US-AriaNeural --timeout-seconds 180
-> run the transcript-to-audio step with Python, using the Aria voice, 8 parallel workers, and resume mode so it can continue from existing chunk files
-> it reads transcript dot txt, generates any missing chunks, and writes the final audio file output dot mp3
-> the timeout is 180 seconds per chunk, so a slow chunk can fail instead of hanging forever
-> in simpler terms, continue where you left off and finish the audio faster with parallel chunk processing
```

```text
uvx --from edge-tts edge-tts --voice en-US-AriaNeural --rate=+10% --pitch +0Hz --volume +0% --text "Hello" --write-media out.mp3
-> run the edge tts tool with uvx and use the Aria voice for the spoken output
-> it will speak the text "Hello" and write an mp3 file named out dot mp3
-> the speaking rate is increased by 10 percent, while pitch stays at plus 0 hertz and volume stays at plus 0 percent, which means those two are effectively left at their default values
-> in other words, this is a voice test command with a 10 percent speed increase and a saved audio file
```

```text
curl -X POST https://api.example.com/v1/jobs -H "Authorization: Bearer ..." -H "Content-Type: application/json" --data '{"task":"transcribe","priority":"high"}'
-> send an authenticated API request to create a high-priority transcription job
-> it sends a POST request to the version 1 jobs endpoint, and the request body asks for a transcription task with high priority
-> the headers handle authentication and tell the server the payload is JSON
-> in plain terms, this command submits a transcription job to a remote service
```

```text
docker run --rm -it -v "$PWD:/work" -e NODE_ENV=production --name audio-worker my-image:latest python app.py --mode batch
-> start a temporary Docker container for the audio worker and mount the current project folder into it
-> it names the container audio worker, uses the image my image latest, sets the environment to production, and runs the app in batch mode
-> the container is temporary because remove on exit is enabled, so it is cleaned up after the run finishes
```

```text
ffmpeg -y -f concat -safe 0 -i concat-list.txt -c copy final.mp3
-> use ffmpeg to merge the chunk audio files listed in the concat manifest into one final mp3
-> it reads the concat list file named concat list dot txt and writes the output file final dot mp3
-> it copies the audio streams without re-encoding, which keeps the merge fast and avoids extra processing
```

### Complex Flag Formats (How to Translate)

Preserve exact values for flags when they matter. Say the number or value directly instead of approximating it.
For `KEY=value` forms, always say both the key and the value. If the purpose is clear, add what that setting changes.

```text
--rate=+10%
-> increase the speaking speed by 10 percent

-k chunk
-> only run tests related to chunk behavior

-it
-> run interactively in a terminal

KEY=value command ...
-> run the command with a temporary environment setting where the key is set to the value shown before the command starts
-> for example, if it says NODE_ENV=production, say it sets node underscore env to production for that command, and note that node underscore env is a commonly used environment key for selecting environment-specific behavior

--include=docs,api,examples
-> include the docs, api, and examples groups

-H "Authorization: Bearer ..."
-> send an authorization header with the request
```

### URLs

```text
https://docs.astral.sh/uv/guides/tools/
-> the tool guide page on uv's official documentation

https://github.com/rany2/edge-tts
-> the edge tts project repository on GitHub

https://github.com/org/repo/pull/123
-> the pull request page for pull request 123 in that repository

https://example.com/docs?id=123&tab=api
-> the documentation page, with query parameters for id 123 and the api tab
```

### Code Snippets

When explaining code, preserve the key technical idea from the original code.

- Keep the mechanism or concept, but convert raw code identifiers into plain spoken names (for example, `ThreadPoolExecutor` -> `thread pool executor`, `SystemExit` -> `system exit exception`, `subprocess.run` -> `subprocess run function`).
- Keep external tool or protocol names when they are the real-world product name (for example, `ffmpeg`, `curl`, `HTTP`), but still say them naturally in spoken language.
- Skip local variable names unless they change the meaning for the listener.
- Preserve concrete values and outcomes when the code encodes them.
- Explain what the code is doing, then optionally add what library/module it comes from.
- Add a short second line for the practical takeaway when the concept is important.

```text
ThreadPoolExecutor(max_workers=args.workers)
-> this uses a thread pool executor to run work in parallel
-> the thread pool executor helper is Python's standard thread-pool utility from the concurrent futures module
-> the worker count comes from configuration, so the code can tune how much parallel work it runs

if not transcript_chunks: raise SystemExit(...)
-> stop early with a clear error if the transcript has no usable lines
-> it raises a system exit exception, which means the script exits immediately instead of continuing with invalid input

output_audio.with_name(f"{output_audio.stem}.chunks")
-> create a sibling path based on the output audio name, using the same base name plus a dot chunks suffix
```

### Complex Function Calls and Arguments

Use a compression strategy for function calls:

- Say what the function is doing.
- Keep the concept-carrying mechanism, but translate function and class identifiers into plain spoken wording instead of reading raw code names.
- Mention the important arguments by meaning.
- Say the argument layout out loud when it helps comprehension (for example, how many arguments there are, what the first argument is, and which named arguments change behavior).
- Avoid reading local variable names verbatim unless the listener needs the exact identifier.
- Preserve concrete values like counts, durations, limits, booleans, and selected model names.
- Skip punctuation, commas, and parentheses.
- Summarize nested objects unless their exact structure matters.
- For dense calls, add a second line with the practical takeaway for the listener.
- Optionally mention where the function comes from if that helps explain the tool or library being used.

```text
subprocess.run(cmd, capture_output=True, text=True, timeout=timeout_seconds, check=False)
-> call Python's subprocess run function. this call takes 5 arguments: the first argument is the command to run, and the rest are named options that control subprocess behavior
-> it captures standard output and error, decodes the output as text, waits up to the configured timeout, and sets check to false so the script can inspect failures instead of auto-raising an exception
-> the important part is that the script stays in control if the command fails
```

```text
ThreadPoolExecutor(max_workers=min(4, os.cpu_count() or 4))
-> create a thread pool executor, which is Python's thread-based worker-pool utility
-> it passes one important named argument, max workers, and sets it to the smaller of 4 and the machine cpu count, with a fallback of 4 if cpu count is unavailable
-> the main idea is controlled concurrency using a standard Python thread pool
```

```text
requests.post(url, headers={"Authorization": f"Bearer {token}"}, json={"task": "transcribe", "options": {"language": "en"}}, timeout=30)
-> use the requests library post function to send an authenticated API request that starts a transcription task
-> the first argument is the target url, and the named arguments provide headers, the JSON body, and a timeout of 30 seconds
-> the request includes a bearer authorization header and a JSON body with language set to English
-> in plain terms, this sends a transcription job request and fails fast if the server does not respond in time
```

```text
Path(args.output_audio).expanduser().resolve()
-> turn the output path into an absolute path on this machine
-> the path helper call takes the output path as its input argument, then the chained calls expand a home-directory shortcut like tilde before resolving the final path
```

```text
client.chat.completions.create(model="gpt-4.1", messages=[...], temperature=0.2, max_tokens=800)
-> call the client chat completions create method using the gpt 4 point 1 model
-> this call is driven by named arguments: model, messages, temperature, and max tokens
-> it sets temperature to 0 point 2 for lower randomness and caps the response at 800 tokens
```

### Complex Objects and Configuration Blocks

Do not narrate JSON as a field inventory unless the schema itself is the topic.

Use a story pattern for objects:

- Start with what this object is for.
- Explain the behavior it enables.
- Mention the specific fields that change the outcome.
- Preserve concrete values such as counts, booleans, durations, and selected modes.
- Add a short analogy when it helps the listener remember.
- For complex objects, restate the main takeaway in simpler words.

```text
{"voice":"en-US-AriaNeural","workers":4,"resume":true,"timeout_seconds":180}
-> this is the job setup for generating audio. it chooses the Aria voice, runs up to 4 chunks at once, resumes previous progress, and sets a timeout of 180 seconds.
-> you can think of it like a batch-processing checklist with four main decisions here: voice choice, parallel worker count, resume behavior, and timeout limit.
```

```text
{"headers":{"Authorization":"Bearer ...","Content-Type":"application/json"}}
-> this is the request envelope for talking to an API. it proves who you are and tells the server to expect JSON data.
-> in practice, this is the part that gets the request accepted before the actual task payload is even processed.
```

```text
{"retries":{"max_attempts":5,"backoff":"exponential"}}
-> this is a failure-recovery policy. the system will retry up to 5 times, and it waits longer between attempts each time because the backoff is exponential.
-> think of it like knocking on a busy door: try again, but give it a little more time after each failed attempt.
```

```text
{"task":"transcribe","priority":"high","options":{"language":"en","timestamps":true}}
-> this is a transcription job request. it tells the system what to do, marks it as urgent, and asks for English output with timestamps included.
-> the main story here is: start a time-aligned transcript job and treat it as high priority.
```

```text
{"input":{"path":"..."},"output":{"format":"mp3","dir":"..."},"processing":{"normalize":true,"split_on_newlines":true}}
-> this object describes a full audio pipeline: where the source comes from, what output should be written, and how the processing step should behave.
-> the processing settings explicitly enable normalization and splitting on new lines, so the pipeline cleans the audio input and chunks it by line boundaries.
-> another way to say it is: source, destination, and the rules in the middle.
```

```text
{"feature_flags":{"parallel_tts":true,"dry_run":false,"use_ffmpeg_concat":true}}
-> this is a behavior toggle panel for the pipeline. it turns on parallel generation, runs the real job instead of a dry run, and uses ffmpeg for the merge.
-> think of feature flags like switches on a control board that change how the same workflow runs.
```

### JSON Object Narration Heuristics

- Prefer telling the object's role in the workflow over naming every key.
- Group related keys into a single idea (for example, "retry policy" or "output settings").
- Preserve concrete values that affect behavior, such as `4` workers, `180` seconds, `true` or `false`, and specific modes like `high` priority.
- Infer likely logic when it is obvious and helpful (for example, "resume mode avoids redoing finished chunks").
- Mark uncertainty when needed (for example, "this looks like", "probably controls", "likely used for").
- Use analogies sparingly, only when they reduce cognitive load.
- Prefer verbosity over losing information. If a short summary drops an important value, add another line and put the value back.

### "Bad" vs "Better" JSON Narration

```text
Bad: voice equals Aria, workers equals four, resume equals true, timeout seconds equals one eighty.
Better: This is the audio job configuration. It uses the Aria voice, runs up to 4 chunks in parallel, resumes previous progress instead of starting over, and uses a timeout of 180 seconds.
```

```text
Bad: retries max attempts five, backoff exponential.
Better: This is the retry policy. It will retry up to 5 times, and the wait between attempts grows after each failure because the backoff is exponential.
```

```text
Bad: headers authorization bearer, content type application json.
Better: These headers handle authentication and tell the server the request body is JSON, so the API can accept and parse the request correctly.
```

### Multi-Step Shell Snippets (Pipes, &&, Line Continuations)

Prefer narrating the workflow, not the punctuation.

```text
cat transcript.txt | rg -n "TODO" | head
-> scan transcript dot txt for lines containing TODO and include line numbers in the matches
-> then show the first 10 matches, which is the usual default behavior of head
```

```text
python3 script.py --dry-run && python3 script.py --resume
-> first run a dry check
-> only if that succeeds, run the real job in resume mode
```

```text
command_one \\
  --long-flag value \\
  --another-flag
-> run the command with the long flag and its value, plus another flag
-> the line breaks are only formatting for readability and do not change the command behavior
```

### Function Arguments: What to Keep vs Skip

- Keep the mechanism, but convert function and class identifiers into plain spoken words instead of raw code names.
- Keep arguments that affect behavior, output, safety, performance, or scope.
- When a call is dense, describe the argument shape explicitly (for example, `the first argument is the command`, then `named arguments set timeout and error handling`).
- Keep names or values the listener will need to choose between.
- Keep concrete values that affect behavior, including numbers, durations, percentages, booleans, and output names.
- Skip local variable names and placeholders unless they matter to debugging or explanation.
- Skip punctuation and formatting syntax.
- Skip obvious defaults unless they explain the result.
- Collapse nested structures to their purpose, then mention one or two key fields.
- Prefer verbosity over losing information when choosing between brevity and accuracy.

### Errors and Logs

For errors and status codes, use a hybrid style:

- Keep useful numeric/status codes (for example, `HTTP 429`).
- Keep the important meaning from the error text (for example, `module not found`).
- Do not read symbolic class names verbatim (for example, avoid saying `ModuleNotFoundError` out loud) unless the exact identifier is the topic.
- Immediately explain what it means in plain language.
- Add likely cause or next-step context if it is obvious and helpful.

```text
ModuleNotFoundError: No module named 'yaml'
-> there is an error saying the module was not found, and Python could not find the yaml module
-> in plain terms, the YAML dependency is missing in the current environment

ffmpeg concat failed: ...
-> the audio merge step failed in ffmpeg, so the script may need the fallback method

HTTP 429 Too Many Requests
-> the server returned code 429, which usually means too many requests in a short time
-> in other words, the service is rate limiting requests right now
```

### Long IDs, Hashes, and Strings

```text
550e8400-e29b-41d4-a716-446655440000
-> a generated identifier, likely a UUID-style value

9f2c4a7b1d...
-> a commit hash prefix or another long identifier prefix

eyJhbGciOi...
-> a token string (do not read it aloud)
```

### "Bad" vs "Better" Transcript Lines

```text
Bad: Open src slash app dot ts and run uvx dash dash from edge dash tts edge dash tts.
Better: Open the app file in the source directory, then run the edge tts tool with uvx.
```

```text
Bad: Heading level 1. Release notes. Bullet. Update config. Item 1. Run build.
Better: Here is a quick release notes summary. First, update the configuration. Then run the build.
```

```text
Bad: Go to https docs dot astral dot sh slash uv slash guides slash tools.
Better: Open the tool guide page on uv's official documentation.
```

```text
Bad: The error says ModuleNotFoundError colon no module named yaml.
Better: There is an error saying the module was not found, and the yaml module is missing. In plain terms, the YAML dependency is missing.
```

```text
Bad: HTTP four two nine too many requests.
Better: The server returned code 429, which means it is rate limiting requests right now.
```

### "Better" vs "More Helpful" (Add Clarifying Back-and-Forth)

```text
Better: Run the edge tts tool with uvx.
More helpful: Run the edge tts tool with uvx. In other words, use uvx to launch the tool without installing it globally first.
```

```text
Better: Open the app file in the source directory.
More helpful: Open the app file in the source directory. That is likely the main file you want to edit first.
```

### "Helpful" vs "Sticky" (Repeat the Meaning for Audio)

```text
Helpful: Run the edge tts tool with uvx.
Sticky: Run the edge tts tool with uvx. In other words, use uvx as the launcher so you do not need a separate global install first.
```

```text
Helpful: Merge the chunk audio files into the final mp3 without re-encoding.
Sticky: Merge the chunk audio files into the final mp3 without re-encoding. That keeps the merge fast and avoids extra audio processing.
```

```text
Helpful: The script failed because the YAML dependency is missing.
Sticky: There is an error saying the module was not found, and the yaml module is missing. So this is a setup problem, not a logic bug in the script itself.
```

### When to Keep Exact Text (Rare)

Keep exact text only when the exact token is the topic, such as:

- Explaining a precise bug caused by one character or one flag.
- Teaching syntax where the listener truly needs the literal command.
- Comparing two nearly identical strings where the difference matters.

Even then, prefer a hybrid style:

- Start with the meaning.
- State that exact text matters here.
- Read only the minimum exact fragment needed.
- Split exact text across short lines so the audio remains understandable.
