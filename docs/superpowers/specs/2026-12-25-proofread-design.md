# Proofread: design

Written 25 December 2026. The approach and the user-facing design were agreed in
conversation; the calls marked "builder's call" were made afterwards, from the
measurements in this document.

## What it is and why

Proofread is a writing app for KDE Plasma. It checks spelling, grammar,
punctuation and style while you type, uses a language model to find what the
rules miss, and rewrites selected text on request. It is an open-source
replacement for Grammarly that runs entirely on the user's computer.

The owner wants it for their own writing, such as coursework and email, so that
their text never leaves the computer and there is no subscription. (This reason
was offered as a reading of the request and was not corrected.)

Proofread follows the look and the build conventions of the linux-apps suite
(`~/Documents/Github Repositories/linux-apps`), but it lives in its own public
repository, `soheil-mp/proofread`, under the MIT licence.

## Goals

- Text written in, opened in or pasted into Proofread's own editor is checked
  continuously. Problems are underlined, and a side panel lists each one as a
  card that can be accepted or dismissed.
- A model downloaded from Hugging Face, run inside the app with llama.cpp and
  never through Ollama, checks paragraphs on request and rewrites a selection in
  six ways: Fix grammar, Clearer, Shorter, More formal, Friendlier and
  Paraphrase.
- After the first-run downloads, everything works offline.
- It looks, installs and is tested like the other apps in the suite.

## Non-goals for this version

- Checking text inside other apps (select text anywhere, press a shortcut, get a
  popup). This was discussed and deferred.
- Languages other than English. Both US and UK spelling are supported.
- Rich-text documents such as .docx or .odt. The editor is plain text that
  understands Markdown.
- Tone detection, plagiarism checks, "write it for me" generation and chat.
- A browser extension.

## Anti-goals

The app fails, even if every feature works, if any of these happen:

- User text is sent over the network. The only network traffic is downloading
  LanguageTool and the model files, and the setup screen says so.
- Text changes without the user accepting the change.
- The app costs anything while idle. There are no timers or repaints when
  nothing changes, the model is unloaded after a few idle minutes so the
  graphics card can sleep, and LanguageTool runs only while the app is open.
  The suite has removed idle wakeups from every app, and this one must match.
- CoEdIT's weights (licensed CC BY-NC 4.0) are committed to the repository.
- The app uses Grammarly's name, logo, colours or layout.

## Constraints and measured facts

The target machine runs Ubuntu 26.04 with KDE Plasma 6 on Wayland and Qt 6.10.2.
It has an i7-11800H with 16 threads, 30 GB of memory, an RTX 3060 Laptop GPU
with 6 GB and an Intel UHD integrated GPU. OpenJDK 25 and Rust 1.95 are
installed. The CUDA toolkit and the Vulkan shader compiler `glslc` are not, and
the build must not need root.

The user's session sets `VK_ICD_FILENAMES` to
`/usr/share/vulkan/icd.d/intel_icd.x86_64.json`, a file that does not exist, so
every Vulkan program on this machine finds no GPU at all. The NVIDIA driver
manifest is `/usr/share/vulkan/icd.d/nvidia_icd.json`.

All measurements below were taken on 25 December 2026 with a scratch build of
llama.cpp release b13710.

| Model | Runs on | Load | Writing speed |
|---|---|---|---|
| Qwen3.5 4B, Q4_K_M (3.03 GB) | processor | about 2 s | 3 to 4 tokens/s |
| Qwen3.5 4B | Intel GPU (Vulkan) | about 3 s | 2.1 tokens/s |
| Qwen3.5 4B | RTX 3060 (Vulkan), default settings | 80 s | 55 tokens/s |
| Qwen3.5 4B | RTX 3060 with `GGML_VK_DISABLE_HOST_VISIBLE_VIDMEM=1` | 5.8 s | 55 tokens/s |
| CoEdIT large, Q6_K (0.64 GB) | processor | under 1 s | 17 tokens/s, about 1.5 s a sentence |
| CoEdIT XL, Q6_K (2.34 GB) | processor | about 1 s | 6.5 tokens/s |

The integrated GPU is slower than the processor, so the app doesn't offer it.

On the same test sentences, Qwen3.5 4B fixed every error in three of the four
correction tests. It missed only "Me and him" as a subject, and its "more
formal" and "simpler" rewrites read well. CoEdIT large also missed "alot" and
left "Their going" in one run, and CoEdIT XL left "Their going to announce
there decision" unchanged.

The rule engines were compared on a five-sentence sample with 17 known
problems:

- LanguageTool 6.6 found 10. It missed their/there, they're/their and
  effect/affect, which it only catches with its 8 GB n-gram data. Its server
  started in 2.6 s, its first check took 5.6 s and later checks took 0.24 s
  each, and it used 640 MB of memory. While a large compile was running at the
  same time, the first check took 45 s. The download is 252 MB, the unpacked
  folder is 391 MB, and it needs Java 17 or newer.
- Harper (harper-core 3.2.0, Rust, Apache-2.0) found 10. It missed "Me" for
  "I", "three book" and "participants who exercises". Its command-line tool took
  about 1 s, including loading its dictionary.
- Together they found 13. Neither flagged the wordy "In order to", the passive
  "the decision was made by the committee" or the filler "It is important to
  note that".

## Approaches considered

### Rule engines

1. LanguageTool alone. It has the largest open rule set, but it needs Java, its
   first check is slow, and without the n-gram data it misses common
   confusions.
2. Harper alone. It is native and fast, and it catches the confusions, but it has
   fewer grammar rules.
3. LanguageTool and Harper together, plus a small set of style rules built into
   the app. This is the builder's call, made after the measurements above.
   Harper answers immediately and works without Java, LanguageTool adds its
   larger grammar set once its server is up, and the built-in rules cover the
   clarity problems that neither engine flags.

### Running the model

1. llama.cpp linked into the app, reading GGUF files downloaded from Hugging
   Face. This was agreed in conversation.
2. A Python helper process with transformers, reading the original safetensors
   files. It needs PyTorch (2 GB or more, not installed) and a second process to
   manage.
3. ONNX Runtime. Fewer models are published in that format, and running T5
   models like CoEdIT is less direct.

### Where it checks

1. Only text in Proofread's own window. This was agreed in conversation.
2. Text in other apps too, through a shortcut and a popup. Deferred.

### Which model is the default

Qwen3.5 4B (Apache-2.0) is the default because it did better in the tests.
CoEdIT large, Grammarly's own editing model, is offered as the small and fast
option and labelled non-commercial. This is the builder's call.

## The design

### The window

The window uses the suite's chrome: frameless, rounded corners, KWin shadow,
the Inter font, and Dark, Light and Match system themes, with Dark as the
default. From top to bottom and left to right:

- The title bar holds the document's name with a dot when it has unsaved
  changes, a menu (New, Open, Open Recent, Save, Save As, Settings, About,
  Quit), a "Check deeper" button and the window buttons. Empty space drags the
  window.
- The editor is a centred column of text, at most about 760 px wide, set in a
  comfortable reading size.
- The suggestion panel on the right is about 320 px wide and can be hidden. Its
  header counts the open suggestions in two groups, Correctness and Clarity.
- A status bar along the bottom shows the word count, the reading time and the
  state of each engine, for example "LanguageTool starting", "Model loading" or
  "Checking 3 of 12 paragraphs".

```
+----------------------------------------------------------------------+
| Essay.md *    [menu]                  [Check deeper]          - o x  |
+------------------------------------------------+---------------------+
|                                                | 4 Correctness       |
|   Their going to announce there decision       | 2 Clarity           |
|   ~~~~~                    ~~~~~               |---------------------|
|   tomorrow, which effect a lot of people.      | Spelling            |
|                   ~~~~~~                       | there  ->  their    |
|   In order to decide, the decision was made    | Possessive "their"  |
|   ............                                 | [Accept] [Dismiss]  |
|                                                |---------------------|
|                                                | Wordy phrase  ...   |
+------------------------------------------------+---------------------+
| 312 words  ·  2 min read        Rules ready  ·  Model idle (GPU)      |
+----------------------------------------------------------------------+
```

### Underlines and cards

Correctness problems (spelling, grammar and punctuation) are underlined in one
colour and clarity problems (wordiness, passive voice, filler, long sentences)
in another. Suggestions from the model use the colour of their group with a
dotted underline. The builder picks the exact colours inside the suite's gray
system, a muted red and a muted blue that are easy to see on both themes.

Each card shows a short title ("Spelling", "Agreement", "Wordy phrase"), the
change with the old words struck through next to the new ones, a one-line
explanation, and Accept and Dismiss buttons. A small menu on the card offers
"Add to dictionary" for spelling, "Turn off this rule", and shows which engine
made the suggestion (Harper, LanguageTool, Style or Model). Cards are in
document order. The card for the problem at the caret is expanded and its
underline is drawn stronger. Clicking an underline selects its card, and
clicking a card moves the caret to the problem. F8 and Shift+F8 move to the next
and previous problem.

Accepting a card is a single undo step. Dismissing hides that suggestion for
that text until the app restarts.

### Check deeper

The "Check deeper" button runs the model over the document one paragraph at a
time, starting with the paragraph at the caret, and shows progress in the
status bar. The model's changes join the panel as Model suggestions. Results are
cached by paragraph text, so checking again only reruns paragraphs that
changed, and a paragraph that is edited loses its model suggestions until it is
checked again. Pressing the button while a check runs cancels it. Code blocks
in Markdown are skipped.

### Rewrite

Selecting text shows a small Rewrite button near the end of the selection, and
the same action is on the right-click menu and on Ctrl+R. It opens a popup with
Fix grammar, Clearer, Shorter, More formal, Friendlier and Paraphrase. The
result appears in the same popup, with the original and the rewrite and the
changed words highlighted, and three buttons: Replace, Try again and Cancel.
Try again samples with some randomness, while the first attempt is greedy.

### First run and settings

On first run the editor opens straight away, with Harper and the style rules
already working. A setup card above the editor offers two downloads, each with
its size, licence, source link, progress and a cancel button:

- "Grammar rules: LanguageTool 6.6, 252 MB". If Java is missing or older than
  version 17, the row says so and shows the command that installs it
  (`sudo apt install default-jre-headless`).
- "Writing model: Qwen3.5 4B, 3.0 GB".

Either download can be skipped and started later from Settings.

Settings is a sheet with these choices:

- English variant: US or UK.
- Theme: Dark, Light or Match system.
- Style rules: passive voice, wordy phrases, filler and hedges, long sentences
  and repeated words, each on or off.
- Model: Qwen3.5 4B or CoEdIT large, each with Download or Delete.
- "Run the model on": Graphics card or Processor. The default is the graphics
  card when a suitable one is found.
- Unload the model after 1, 5 or 15 idle minutes (default 5).
- The personal dictionary and the list of rules that have been turned off, both
  editable.

### Files

Proofread opens and saves UTF-8 `.txt` and `.md` files. It has New, Open
Recent, drag and drop, and `proofread FILE` on the command line, and it keeps a
single instance the way the other apps do. Unsaved text, including an untitled
draft, is backed up as you type and restored on the next launch, as in the
suite's Text app. Closing a document with unsaved changes asks first.

## How checking works

The editor is a `QPlainTextEdit`. Each paragraph (`QTextBlock`) is checked on
its own, and results are cached by engine, settings and paragraph text. After
an edit, a 400 ms pause starts the check of the changed paragraphs, with the
caret's paragraph first.

An issue records its engine, rule ID, group (Correctness or Clarity), title,
message, replacements and an anchor. The anchor is a `QTextCursor` selection, so
Qt keeps the range in place as text is edited around it. An issue is dropped as
soon as the text inside its range changes, which the app detects by comparing
the range against the text it had when checked.

When issues from different engines overlap, one card is shown. If they suggest
the same replacement, the card lists both sources. Otherwise rule engines win
over the model and the style rules, and an issue with a replacement wins over
one without. The builder can refine this.

### Harper

A small Rust crate in the repository, `harper-ffi/`, depends on
`harper-core = "=3.2.0"` and exposes a C function. The function takes UTF-8
text, the dialect and the names of disabled rules, and returns the lints as
JSON with each lint's span, kind, message and suggestions. CMake builds it with
cargo and links it statically. Harper counts positions in Unicode characters and
Qt counts UTF-16 units, so the app converts the spans. Harper runs on a worker
thread, and Markdown documents use Harper's Markdown parser so code and links
aren't checked.

### LanguageTool

The app downloads `https://languagetool.org/download/LanguageTool-6.6.zip`
(251,998,221 bytes, SHA-256
`53600506b399bb5ffe1e4c8dec794fd378212f14aaf38ccef9b6f89314d11631`) and unpacks
it with the system `unzip` into `~/.local/share/Proofread/languagetool/`. It
starts the server with `QProcess` as
`java -Xmx1g -cp languagetool-server.jar org.languagetool.server.HTTPServer --port N`
on a free port. Without `--public`, which the app never passes, the server only
accepts connections from this computer. Right after it starts, the app sends a
short warm-up check, because the first real check is slow. Checks go to
`POST /v2/check` with the language (`en-US` or `en-GB`), the disabled rules, and
either the text or, for Markdown, the `data` form that marks markup so
LanguageTool skips it. At most two requests run at once. The server stops when
the app quits and is restarted once if it crashes. If Java is missing, the
engine shows as unavailable and everything else still works.

### Style rules

The style rules are built into the app and read their phrases from a JSON file
in the app's resources. They cover:

- wordy phrases with shorter replacements, such as "in order to" to "to" and
  "due to the fact that" to "because";
- filler and hedges, such as "it is important to note that" and "basically";
- intensifiers on absolute words, such as "very unique";
- passive voice, found as a form of "be" followed by a past participle, using a
  list of irregular participles;
- sentences longer than 35 words;
- the same word used twice close together within a sentence.

The first version should have about 150 phrase entries, each with a one-line
explanation.

### The model

The build fetches llama.cpp at the pinned release b13710 with CMake's
FetchContent and links it statically. When `glslc` is available it builds the
Vulkan backend. When it isn't, CMake downloads the `glslc` and `libshaderc1`
packages into `.deps/` with `apt-get download`, the way the suite's Text app
fetches MuPDF headers, and runs `glslc` from there. If neither works, the build
is processor-only.

The model runs on its own `QThread`, one request at a time, and can be cancelled
through llama.cpp's abort callback. It is loaded the first time it's needed and
unloaded after the idle time set in Settings. Before llama.cpp starts its GPU
backend, the app sets `GGML_VK_DISABLE_HOST_VISIBLE_VIDMEM=1`, which cut the
load time from 80 s to under 6 s. If `VK_ICD_FILENAMES` or `VK_DRIVER_FILES`
name driver files that don't exist, as on this machine, and the user chose the
graphics card, the app points them at the discrete GPU's manifest in
`/usr/share/vulkan/icd.d/` for its own process only. When more than one GPU is
visible, the app gives llama.cpp only the discrete one in its device list,
because by default llama.cpp splits a model across every GPU it finds, and the
integrated GPU would slow it down.

For CoEdIT, rewrite options it wasn't trained for are mapped to its nearest
instruction ("Make this text more concise" for Shorter), and an option with no
reasonable match is greyed out with a tooltip that names Qwen.

Each model has its own prompt format:

- Qwen uses the ChatML format with an empty `<think></think>` block, which turns
  its reasoning mode off. The correction prompt that worked in testing was: "Fix
  all spelling, grammar and punctuation errors, changing as little as possible:"
  followed by the paragraph, with a system message telling it to reply with the
  rewritten text only.
- CoEdIT uses its own instruction prefixes, such as "Fix grammatical errors in
  this sentence:" and "Make this text more formal:", and gets one sentence at a
  time, because it was trained on single sentences.

For Check deeper, the model's output is compared with the original paragraph
using a word-level diff, and each changed run becomes one Model suggestion. If
the output changes more than about half of the words, it is a rewrite rather
than a correction, and the app discards it.

### Downloads

One downloader built on `QNetworkAccessManager` handles all files. It follows
redirects, resumes interrupted downloads with HTTP Range requests into a
`.part` file, verifies the SHA-256 before renaming the file into place, reports
progress and can be cancelled. Model files come from
`https://huggingface.co/{repo}/resolve/{commit}/{file}`, pinned to a commit:

| Model | Repository and commit | File | Bytes | SHA-256 | Licence |
|---|---|---|---|---|---|
| Qwen3.5 4B | `ggml-org/Qwen3.5-4B-GGUF` at `8d43d974efc48399cb58957ad49c8b26bf5a109c` | `Qwen3.5-4B-Q4_K_M.gguf` | 3,032,091,584 | `217002fa8008ef4fc6d548353a3aebef055a96e6ff8e0e2c0953ef8254a89c14` | Apache-2.0 |
| CoEdIT large | `nvhf/coedit-large-Q6_K-GGUF` at `2963c25752ddba84878ad029df3d8d0c630cebb9` | `coedit-large-q6_k.gguf` | 643,833,600 | `274138561d98e684ff9c192f51006afef3920601859c5ce2e6ee462bbf65e7ce` | CC BY-NC 4.0 |

The CoEdIT file is a GGUF conversion of `grammarly/coedit-large`.

### Where files live

| What | Where |
|---|---|
| Settings | `~/.config/Proofread/Proofread.conf` |
| LanguageTool | `~/.local/share/Proofread/languagetool/` |
| Models | `~/.local/share/Proofread/models/` |
| Personal dictionary | `~/.local/share/Proofread/dictionary.txt` |
| Draft backups | `~/.local/share/Proofread/drafts/` |

## Code layout

The layout follows the suite's Calculator app:

- `src/core/` has no widgets, only Qt Core and Network, and holds everything
  the tests drive: the issue model and anchors, the paragraph cache, the merge
  rule, the word diff, the style rules, the LanguageTool client and server
  manager, the Harper wrapper, the model runner and prompts, the model catalog,
  the downloader and the settings.
- `src/platform/` holds `SingleInstance` and `WindowEffects`, copied from
  Calculator.
- `src/ui/` holds `Theme`, `Icons`, `Widgets`, `TitleBar` and `Presence`,
  copied from Calculator and given this app's accent.
- `src/views/` holds `MainWindow`, the editor view, the suggestion panel and
  cards, the rewrite popup, the setup card, the settings sheet and the status
  bar.
- `src/main.cpp` includes the suite's hidden `--screenshot` and `--do` options.
- `harper-ffi/` is the Rust crate.
- `data/` has the desktop file and the icons, and `resources/` has the Qt
  resource file, the style-rule phrases and the interface icons.
- `install.sh` and `uninstall.sh` work like the suite's. `uninstall.sh --purge`
  also removes the downloads and settings.
- The README is written in the suite's voice, with screenshots.

The app ID is `io.github.soheil_mp.Proofread` and the program is `proofread`.

## Testing

The tests use Qt Test and keep their settings and data under
`build/test-home/`, as in the suite.

- Core tests cover the word diff, the style rules, issue anchors surviving
  edits, the merge rule, the paragraph cache, parsing recorded LanguageTool
  responses, parsing Harper's JSON and converting its offsets (with accented
  letters and emoji), prompt building, the catalog, and the downloader against
  a local `QTcpServer`, including resuming and a checksum failure.
- Integration tests run the real engines and skip themselves when an engine
  isn't available. Harper runs on the sample text and must find the known
  lints. LanguageTool runs if `PROOFREAD_LT_DIR` points to an unpacked copy.
  The model runs if `PROOFREAD_MODEL` points to a GGUF file, and it must fix a
  known sentence.
- A UI test drives an offscreen window: typing produces underlines and cards,
  Accept edits the text in one undo step, and the theme switches.
- Smoke tests render screenshots of the main states with `--screenshot`, as
  Calculator's do.

## Left to the builder

The exact colours, spacing and app icon (an original design in the suite's
style), shortcuts beyond those named here, the details of the merge rule, the
list of style phrases, and whether to show a readability score.
