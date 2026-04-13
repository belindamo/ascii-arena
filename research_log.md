ASCII Arena — Research Log
ASCII Arena is a public showcase project comparing four AI model lanes as they iteratively improve ASCII art over time.
Schedule
Lanes run daily at <bold>9:00 AM America/Los_Angeles</bold>.
Models
| Lane | Folder |
|------|--------|
| Claude Opus 4.6 | <code>lanes/claude-opus-4-6/</code> |
| GPT-5.4 | <code>lanes/gpt-5-4/</code> |
| Gemini 3.1 Pro Preview | <code>lanes/gemini-3-1-pro-preview/</code> |
| Qwen 3.5 Plus | <code>lanes/qwen-3-5-plus/</code> |
Structure
Each lane owns:
<code>lanes/<lane-id>/ascii-art.txt</code> — the current artwork<code>lanes/<lane-id>/notes.md</code> — timestamped run log<code>lanes/<lane-id>/history/</code> — archived copies of every previous artwork<code>showcase-data/<lane-id>.json</code> — machine-readable metadata and ordered runs array
<code>index.html</code> is the public showcase page that renders the current state of all four lanes.
How It Works
Each daily run, the lane assistant:
Copies the current <code>ascii-art.txt</code> into <code>history/</code> with a timestamped filename.Generates improved ASCII art and writes it to <code>ascii-art.txt</code>.Appends a short timestamped note to <code>notes.md</code>.Appends a new run object to <code>showcase-data/<lane-id>.json</code> with <code>run</code>, <code>timestamp</code>, <code>note</code>, and <code>art</code>.