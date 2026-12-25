# Proofread Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build Proofread, a Qt 6 writing app for KDE Plasma that checks text with Harper, LanguageTool and built-in style rules as you type, and uses a Hugging Face model run in-process by llama.cpp for deeper checks and rewrites.

**Architecture:** A widget-free core library (`proofread_core`) holds the issue model, the three rule engines behind one `ParagraphChecker` interface, the document checker that tracks issues with `QTextCursor` anchors, downloads, prompts and the model service. A second library (`proofread_llm`) wraps llama.cpp. The interface (`proofread_ui`) reuses the linux-apps suite's chrome, copied from Calculator, and adds the editor, the suggestion panel, the rewrite popup, the setup card and the settings sheet.

**Tech Stack:** C++20, Qt 6.5+ (Core, Gui, Widgets, Network, DBus, Concurrent, Test), CMake 3.21+, Ninja, llama.cpp b13710 (Vulkan or CPU), Rust with harper-core 3.2.0, LanguageTool 6.6 (Java server, downloaded at run time).

**Spec:** `docs/superpowers/specs/2026-12-25-proofread-design.md`

## Global Constraints

- App ID `io.github.soheil_mp.Proofread`, program `proofread`, project version `0.1.0`, MIT licence (`LICENSE`, copyright "2026 soheil-mp").
- C++20, `-Wall -Wextra -Wno-unused-parameter`, Qt 6.5 or newer, CMake 3.21 or newer.
- The build never needs root.
- llama.cpp comes from `https://github.com/ggml-org/llama.cpp/archive/refs/tags/b13710.tar.gz`, SHA-256 `e2d99214ae8c58cb5ff5f10325a5787d4bb314bc7a29ffa0eaba278af838388e`, linked statically.
- Harper comes from crates.io as `harper-core = "=3.2.0"`.
- LanguageTool: `https://languagetool.org/download/LanguageTool-6.6.zip`, 251,998,221 bytes, SHA-256 `53600506b399bb5ffe1e4c8dec794fd378212f14aaf38ccef9b6f89314d11631`, unpacked to `~/.local/share/Proofread/languagetool/LanguageTool-6.6/`. Started as `java -Xmx1g -cp languagetool-server.jar org.languagetool.server.HTTPServer --port N`, never with `--public`.
- Models, URL form `https://huggingface.co/{repo}/resolve/{commit}/{file}`:
  - `qwen3.5-4b`, "Qwen3.5 4B": `ggml-org/Qwen3.5-4B-GGUF`, commit `8d43d974efc48399cb58957ad49c8b26bf5a109c`, `Qwen3.5-4B-Q4_K_M.gguf`, 3,032,091,584 bytes, SHA-256 `217002fa8008ef4fc6d548353a3aebef055a96e6ff8e0e2c0953ef8254a89c14`, Apache-2.0. Default.
  - `coedit-large`, "CoEdIT large": `nvhf/coedit-large-Q6_K-GGUF`, commit `2963c25752ddba84878ad029df3d8d0c630cebb9`, `coedit-large-q6_k.gguf`, 643,833,600 bytes, SHA-256 `274138561d98e684ff9c192f51006afef3920601859c5ce2e6ee462bbf65e7ce`, CC BY-NC 4.0, labelled non-commercial.
- Paths: settings `~/.config/Proofread/Proofread.conf` (`QSettings("Proofread", "Proofread")`); data `~/.local/share/Proofread/` with `languagetool/`, `models/`, `dictionary.txt`, `drafts/`.
- No user text leaves the computer. The only network requests are the downloads above and requests to the local LanguageTool server on `127.0.0.1`.
- Nothing runs while the app is idle: only single-shot timers started by an edit, a download, server start-up or the model's idle unload. No periodic timers, no animations at rest.
- `GGML_VK_DISABLE_HOST_VISIBLE_VIDMEM=1` is set before llama.cpp is first used.
- Theme: Dark (default), Light, Match system, using the suite's `Theme` namespace.
- Tests use Qt Test with `QT_QPA_PLATFORM=offscreen` and `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_CACHE_HOME` under `build/test-home/`.
- Every commit message ends with these two lines:
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`
  `Claude-Session: https://claude.ai/code/session_01U55EqGW9r66jm3tCaweKvN`
- Suite source to copy from: `~/Documents/Github Repositories/linux-apps/calculator/`.

## Review Focus

- Typing while a check is in flight. An engine's result for an older version of a paragraph must never be applied to the new text. Test: `tst_checker::staleResultIsDropped` (Task 6).
- Text with emoji, accented letters and other characters outside ASCII. Harper counts code points and Qt counts UTF-16 units, so underlines must still cover exactly the right words. Tests: `tst_harper::emojiOffsets` (Task 4) and `tst_checker::underlineAfterEmoji` (Task 6).
- Accepting a card after the text under it changed. It must refuse, leaving the text alone. Test: `tst_checker::staleAcceptRefused` (Task 6).
- Pasting a very long document. The window must stay responsive and the caret's paragraph must be checked first. Test: `tst_checker::largePasteStaysResponsive` (Task 6).
- LanguageTool's server dying, or Java missing. Harper and the style rules must keep working and the status must say what happened. Test: `tst_languagetool::serverCrashRestartsOnceThenFails` (Task 5).

---

## File structure

```
CMakeLists.txt                 targets, tests, install rules
cmake/FetchGlslc.cmake         finds glslc or fetches it into .deps/ without root
cmake/HarperFfi.cmake          builds harper-ffi with cargo, imports it as proofread_harper
harper-ffi/                    Rust crate: Cargo.toml, src/lib.rs, include/harper_ffi.h
src/main.cpp                   start-up, single instance, --screenshot/--do harness
src/PaintThread.h              copied from Calculator
src/core/                      no widgets
  Issue.h/.cpp                 Issue, Engine, Group, engineName()
  ParagraphChecker.h           CheckContext, StyleOptions, ParagraphChecker
  AppPaths.h/.cpp              data folders
  TextUnits.h/.cpp             CodePointMap, countWords(), readingTime()
  WordDiff.h/.cpp              wordDiff(), changedWordRatio()
  Markdown.h/.cpp              markdownCodeBlocks()
  StyleRules.h/.cpp            built-in style checker (+ StyleChecker engine)
  HarperChecker.h/.cpp         Harper engine over the FFI
  LanguageTool.h/.cpp          request body, annotation, response parsing, Java version
  LanguageToolServer.h/.cpp    server process lifecycle
  LanguageToolChecker.h/.cpp   LanguageTool engine over HTTP
  IssueMerge.h/.cpp            TrackedIssue, mergeIssues()
  ParagraphCache.h/.cpp        result cache
  PersonalDictionary.h/.cpp    the user's word list
  Settings.h/.cpp              typed settings
  DocumentChecker.h/.cpp       runs engines over a QTextDocument
  Downloader.h/.cpp            resumable, verified downloads
  ModelCatalog.h/.cpp          the two models and the LanguageTool package
  Installer.h/.cpp             downloads + unzip + removal
  Prompts.h/.cpp               Task, buildPrompt(), cleanOutput(), splitSentences()
  Generator.h                  abstract text generator
  ModelService.h/.cpp          worker thread, queue, idle unload
  DeepCheck.h/.cpp             Check deeper over a document
  TextFile.h/.cpp              UTF-8 read/write
  DraftStore.h/.cpp            unsaved-text backup
src/llm/
  GpuSetup.h/.cpp              Vulkan environment fixes
  LlamaRunner.h/.cpp           Generator implemented with llama.cpp
src/platform/                  SingleInstance, WindowEffects (copied)
src/ui/                        Theme, Icons, Widgets, TitleBar, Presence (copied, adapted)
src/views/
  MainWindow.h/.cpp            assembles everything, run(action)
  EditorView.h/.cpp            QPlainTextEdit with underlines and the rewrite button
  SuggestionPanel.h/.cpp       header counts + cards
  SuggestionCard.h/.cpp        one suggestion
  StatusBar.h/.cpp             words, reading time, engine states
  SetupCard.h/.cpp             first-run downloads
  RewritePopup.h/.cpp          rewrite options and result
  Sheet.h/.cpp                 copied from Calculator
  SettingsSheet.h/.cpp         settings
resources/proofread.qrc, resources/style-rules.json, resources/ui/, resources/ui-light/
data/proofread.desktop.in, data/icons/proofread.svg, data/icons/proofread-{16..512}.png
tests/fixtures/sample.txt, tests/fixtures/lt-response.json, tests/fixtures/fake-java.sh
tests/tst_core.cpp tst_style.cpp tst_harper.cpp tst_languagetool.cpp tst_checker.cpp
tests/tst_downloader.cpp tst_prompts.cpp tst_model.cpp tst_files.cpp tst_engines.cpp tst_ui.cpp
install.sh uninstall.sh README.md LICENSE .gitignore
```

Build and test commands used throughout:

```bash
cmake -S . -B build -G Ninja -DPROOFREAD_BUILD_TESTS=ON
cmake --build build
ctest --test-dir build --output-on-failure -R <test>
```

---

### Task 1: Project skeleton with the suite's chrome

**Files:**
- Create: `CMakeLists.txt`, `.gitignore`, `LICENSE`, `src/main.cpp`, `src/PaintThread.h`, `src/platform/*`, `src/ui/*`, `src/views/Sheet.{h,cpp}`, `src/views/MainWindow.{h,cpp}`, `src/views/EditorView.{h,cpp}`, `resources/proofread.qrc`, `resources/ui/`, `resources/ui-light/`, `data/proofread.desktop.in`, `data/icons/proofread.svg`, `data/icons/proofread-{16,22,24,32,48,64,128,256,512}.png`
- Test: `tests/tst_ui.cpp`

**Interfaces:**
- Produces: CMake targets `proofread_core` (static, empty for now except `AppPaths`), `proofread_ui` (static), executable `proofread`; function `proofread_add_test(NAME <n> SOURCES <files...> LIBS <libs...>)` that sets the offscreen and XDG environment; option `PROOFREAD_BUILD_TESTS` (default OFF).
- Produces: `class MainWindow : public QWidget { explicit MainWindow(bool persistent, QWidget *parent = nullptr); EditorView *editor() const; void run(const QString &action); }`. `persistent == false` means no settings writes, no server, no downloads, no drafts. `run()` accepts `type:TEXT` (moves the caret to the end of the document, then types), `theme:dark|light` and `wait:MS` in this task.
- Produces: `class EditorView : public QPlainTextEdit { explicit EditorView(QWidget *parent = nullptr); static constexpr int kColumnWidth = 760; }`, with viewport margins that centre a column at most 760 px wide.
- Produces: `namespace AppPaths { QString dataDir(); QString languageToolDir(); QString modelsDir(); QString dictionaryFile(); QString draftsDir(); }` in `src/core/AppPaths.{h,cpp}`, rooted at `QStandardPaths::writableLocation(GenericDataLocation) + "/Proofread"`.
- Produces: `Theme::correctnessColor()` and `Theme::clarityColor()` in `src/ui/Theme.{h,cpp}`, replacing Calculator's `accentTop/accentBottom/errorColor`; `Theme::accent()` returns `clarityColor()`.

- [ ] **Step 1: Copy the chrome.** Copy from Calculator: `src/PaintThread.h`, `src/platform/{SingleInstance,WindowEffects}.{h,cpp}`, `src/ui/{Theme,Icons,Widgets,TitleBar,Presence}.{h,cpp}`, `src/views/Sheet.{h,cpp}`, `resources/ui/`, `resources/ui-light/`. Rename "Calculator"/`CALC_` to "Proofread"/`PROOFREAD_`, drop the calculator-only icons (modes, keys, converter categories) and add `Icons::Icon::{Menu, Sparkle, Rewrite, Settings, Panel, Download, File}`. Set the two group colours so they are muted, red-leaning and blue-leaning, and meet the contrast test in Step 3.

- [ ] **Step 2: Write the failing UI test** in `tests/tst_ui.cpp`:

```cpp
void TstUi::opensWithEditorAndTitleBar()
{
    MainWindow w(false);
    w.resize(1100, 720);
    w.show();
    QVERIFY(QTest::qWaitForWindowExposed(&w));
    QVERIFY(w.editor());
    QVERIFY(w.findChild<TitleBar *>());
    w.run(QStringLiteral("type:Hello world"));
    QCOMPARE(w.editor()->toPlainText(), QStringLiteral("Hello world"));
    // the text column is centred and at most 760 px wide
    const QMargins m = w.editor()->viewportMargins();
    QVERIFY(w.editor()->width() - m.left() - m.right() <= EditorView::kColumnWidth + 1);
}

void TstUi::groupColoursAreVisibleInBothThemes()
{
    for (auto scheme : {Theme::Scheme::Dark, Theme::Scheme::Light}) {
        Theme::setScheme(scheme);
        QVERIFY(contrast(Theme::correctnessColor(), Theme::colors().basalt) >= 3.0);
        QVERIFY(contrast(Theme::clarityColor(), Theme::colors().basalt) >= 3.0);
    }
}
```

`contrast()` is the WCAG helper from Calculator's `tests/tst_theme.cpp`; copy it into the test.

- [ ] **Step 3: Run it to see it fail.** Run the build commands with `-R tst_ui`. Expected: configure or compile failure, because `MainWindow`, `EditorView` and the new theme functions don't exist.

- [ ] **Step 4: Write `CMakeLists.txt`, `main.cpp`, `MainWindow` and `EditorView`.** Follow Calculator's `CMakeLists.txt`, with `proofread_add_test` modelled on the Text app's `umbra_add_test` (environment `QT_QPA_PLATFORM=offscreen;XDG_CONFIG_HOME=${CMAKE_BINARY_DIR}/test-home/config;XDG_DATA_HOME=…/data;XDG_CACHE_HOME=…/cache`). `main.cpp` follows Calculator's `main.cpp`: preflight with `--help`, `--version` and `--quit`, a positional `[file]` argument, hidden `--screenshot FILE`, `--do ACTIONS`, `--size WxH` and `--wait MS`, Fusion style, `Theme::uiFont(10)`, `Theme::styleApplication`, `SingleInstance`. The window is a frameless `TitleBar` (menu button on the left, window buttons on the right) over an `EditorView` filling the rest. The desktop file follows Calculator's with `Categories=Qt;KDE;Office;TextTools;`, `MimeType=text/plain;text/markdown;`, `Keywords=grammar;spelling;proofread;writing;style;`. Draw an original icon in `data/icons/proofread.svg` (the suite's rounded square, a pen nib with a small check mark, no Grammarly shapes or colours) and render the nine PNG sizes with `magick -background none data/icons/proofread.svg -resize NxN data/icons/proofread-N.png`. `.gitignore` is Calculator's plus `.deps/`, `harper-ffi/target/`, `test-home/`.

- [ ] **Step 5: Add a smoke test** in `CMakeLists.txt`, following Calculator's `calc_smoke`: `proofread_smoke(empty "type:Proofread checks your writing.")` writes `build/smoke-empty.png`.

- [ ] **Step 6: Run the tests.** `ctest --test-dir build --output-on-failure`. Expected: `tst_ui` and `smoke_empty` pass. Open `build/smoke-empty.png` and check that it shows the suite's dark chrome with the text in a centred column.

- [ ] **Step 7: Commit** with message "Add the project skeleton with the suite's window and theme".

---

### Task 2: Core text basics

**Files:**
- Create: `src/core/Issue.{h,cpp}`, `src/core/ParagraphChecker.h`, `src/core/TextUnits.{h,cpp}`, `src/core/WordDiff.{h,cpp}`, `src/core/Markdown.{h,cpp}`
- Test: `tests/tst_core.cpp`

**Interfaces:**
- Produces, `Issue.h`:
  ```cpp
  enum class Engine { Harper, LanguageTool, Style, Model };
  enum class Group { Correctness, Clarity };
  struct Issue {
      Engine engine = Engine::Style;
      Group group = Group::Correctness;
      QString ruleId;            // "SpellCheck", "MORFOLOGIK_RULE_EN_US", "style.wordy", "model.correction"
      QString title;             // "Spelling", "Wordy phrase"
      QString message;           // one line
      QStringList replacements;  // "" is a valid replacement (delete)
      int start = 0;             // UTF-16 offset in the checked paragraph
      int length = 0;
      bool spelling = false;     // offers "Add to dictionary"
  };
  QString engineName(Engine engine); // "Harper", "LanguageTool", "Style", "Model"
  Q_DECLARE_METATYPE(Issue) and QList<Issue>, registered in a static initialiser
  ```
- Produces, `ParagraphChecker.h`:
  ```cpp
  struct StyleOptions { bool passive = true, wordy = true, filler = true, longSentences = true, repeats = true; };
  struct CheckContext {
      QString language = QStringLiteral("en-US");   // or "en-GB"
      bool markdown = false;
      QStringList disabledRules;                      // rule ids of any engine
      StyleOptions style;
      QByteArray hash() const;                        // SHA-1 of every field; equal contexts give equal hashes
  };
  class ParagraphChecker : public QObject {
      Q_OBJECT
  public:
      using QObject::QObject;
      virtual Engine engine() const = 0;
      virtual bool available() const = 0;
      // Emits finished() with the same ticket later, never from inside check().
      virtual void check(quint64 ticket, const QString &paragraph, const CheckContext &context) = 0;
  Q_SIGNALS:
      void finished(quint64 ticket, const QList<Issue> &issues);
      void availabilityChanged();
  };
  ```
- Produces, `TextUnits.h`: `class CodePointMap { explicit CodePointMap(const QString &text); int toUtf16(int codePoint) const; int codePoints() const; };` `int countWords(const QString &text);` `QString readingTime(int words);` (238 words a minute, rounded up: `""` for 0, `"1 min read"`, `"2 min read"`).
- Produces, `WordDiff.h`: `struct DiffHunk { int start = 0; int length = 0; QString replacement; bool operator==(const DiffHunk &) const = default; };` `QList<DiffHunk> wordDiff(const QString &original, const QString &revised);` `double changedWordRatio(const QString &original, const QString &revised);`
- Produces, `Markdown.h`: `QSet<int> markdownCodeBlocks(const QTextDocument *document);` block numbers inside fenced code (lines between ``` or ~~~ fences, fences included) or indented by four spaces or a tab after a blank line.

- [ ] **Step 1: Write the failing tests** in `tests/tst_core.cpp`:

```cpp
void TstCore::codePointMapHandlesSurrogates()
{
    const QString s = QStringLiteral("a😀b é");          // 😀 is two UTF-16 units
    CodePointMap m(s);
    QCOMPARE(m.codePoints(), 5);
    QCOMPARE(m.toUtf16(0), 0);
    QCOMPARE(m.toUtf16(2), 3);                           // 'b'
    QCOMPARE(m.toUtf16(5), s.size());                    // end
}

void TstCore::wordCountAndReadingTime()
{
    QCOMPARE(countWords(QStringLiteral("It's a test, isn't it?")), 5);
    QCOMPARE(readingTime(0), QString());
    QCOMPARE(readingTime(1), QStringLiteral("1 min read"));
    QCOMPARE(readingTime(239), QStringLiteral("2 min read"));
}

void TstCore::wordDiffFindsMinimalHunks()
{
    const QString a = QStringLiteral("Their going to announce there decision tomorow.");
    const QString b = QStringLiteral("They're going to announce their decision tomorrow.");
    const auto hunks = wordDiff(a, b);
    QCOMPARE(hunks.size(), 3);
    QCOMPARE(hunks[0], (DiffHunk{0, 5, QStringLiteral("They're")}));
    QCOMPARE(a.mid(hunks[1].start, hunks[1].length), QStringLiteral("there"));
    QCOMPARE(hunks[1].replacement, QStringLiteral("their"));
    QCOMPARE(a.mid(hunks[2].start, hunks[2].length), QStringLiteral("tomorow"));
}

void TstCore::wordDiffInsertionAndDeletion()
{
    const auto ins = wordDiff(QStringLiteral("over three years show"), QStringLiteral("over three years, show"));
    QCOMPARE(ins.size(), 1);
    QCOMPARE(ins[0].length, 0);
    QCOMPARE(ins[0].replacement, QStringLiteral(","));
    const auto del = wordDiff(QStringLiteral("the the cat"), QStringLiteral("the cat"));
    QCOMPARE(del.size(), 1);
    QCOMPARE(del[0].replacement, QString());
}

void TstCore::changedWordRatio()
{
    QCOMPARE(::changedWordRatio(QStringLiteral("a b c d"), QStringLiteral("a b c d")), 0.0);
    QCOMPARE(::changedWordRatio(QStringLiteral("a b c d"), QStringLiteral("a x c y")), 0.5);
}

void TstCore::markdownCodeBlocks()
{
    QTextDocument d(QStringLiteral("Text\n```\ncode here\n```\nMore\n\n    indented code\nEnd"));
    QCOMPARE(::markdownCodeBlocks(&d), (QSet<int>{1, 2, 3, 6}));
}

void TstCore::contextHashIsStable()
{
    CheckContext a, b;
    QCOMPARE(a.hash(), b.hash());
    b.language = QStringLiteral("en-GB");
    QVERIFY(a.hash() != b.hash());
}
```

- [ ] **Step 2: Run** with `-R tst_core`. Expected: compile failure (missing headers).

- [ ] **Step 3: Implement.** `wordDiff` tokenizes both strings into words (runs of letters, digits and the apostrophes `'` and `’`), single punctuation characters and whitespace runs, runs a longest-common-subsequence diff over the tokens, and returns hunks in original UTF-16 offsets. Two hunks separated only by one whitespace token merge into one hunk. A hunk that only inserts or deletes whitespace is dropped. A hunk that deletes words also takes in one neighbouring whitespace token (the one after it, or the one before it at the end of the text), so accepting it doesn't leave a double space. `changedWordRatio` counts word tokens of the original that are not in the LCS, divided by the original's word count (0 for an empty original).

- [ ] **Step 4: Run** with `-R tst_core`. Expected: all pass.

- [ ] **Step 5: Commit** "Add the issue model, text offsets, word diff and Markdown code detection".

---

### Task 3: Built-in style rules

**Files:**
- Create: `src/core/StyleRules.{h,cpp}`, `resources/style-rules.json` (add to `resources/proofread.qrc` and to `proofread_core` as its own `core.qrc` so the core tests can load it)
- Test: `tests/tst_style.cpp`

**Interfaces:**
- Consumes: `Issue`, `StyleOptions`, `ParagraphChecker` (Task 2).
- Produces:
  ```cpp
  class StyleRules {
  public:
      static StyleRules fromJson(const QByteArray &json, QString *error = nullptr);
      static const StyleRules &builtIn();                      // :/core/style-rules.json
      QList<Issue> check(const QString &paragraph, const StyleOptions &options) const;
      int phraseCount() const;
  };
  class StyleChecker : public ParagraphChecker {               // engine() == Engine::Style, always available
      // check() runs StyleRules::builtIn().check() and emits finished() through a queued call
  };
  ```
- Rule ids: `style.wordy`, `style.filler`, `style.intensifier`, `style.passive`, `style.long-sentence`, `style.repeat`. All style issues are `Group::Clarity`. Titles: "Wordy phrase", "Filler", "Intensifier", "Passive voice", "Long sentence", "Repeated word".
- JSON shape:
  ```json
  { "phrases": [ { "match": "in order to", "replace": ["to"], "kind": "wordy",
                   "message": "\"To\" says the same thing in fewer words." } ],
    "participles": ["made", "done", "written", "..."],
    "absolutes": ["unique", "perfect", "essential", "..."] }
  ```
  `kind` is `wordy` or `filler`. Matching is case-insensitive on whole words, and the replacement keeps the matched text's initial capital.

- [ ] **Step 1: Write the failing tests** in `tests/tst_style.cpp`:

```cpp
void TstStyle::builtInHasEnoughPhrases() { QVERIFY(StyleRules::builtIn().phraseCount() >= 150); }

void TstStyle::wordyPhraseWithCapital()
{
    const auto issues = StyleRules::builtIn().check(QStringLiteral("In order to win, we trained."), {});
    QVERIFY(!issues.isEmpty());
    QCOMPARE(issues[0].ruleId, QStringLiteral("style.wordy"));
    QCOMPARE(issues[0].start, 0);
    QCOMPARE(issues[0].length, 11);
    QCOMPARE(issues[0].replacements.value(0), QStringLiteral("To"));
    QCOMPARE(issues[0].group, Group::Clarity);
}

void TstStyle::fillerIsRemoved()
{
    const QString p = QStringLiteral("It is important to note that the results are new.");
    const auto issues = StyleRules::builtIn().check(p, {});
    QCOMPARE(issues.value(0).ruleId, QStringLiteral("style.filler"));
    QCOMPARE(issues.value(0).replacements.value(0), QString());
}

void TstStyle::passiveVoice()
{
    const QString p = QStringLiteral("The decision was made by the committee.");
    const auto issues = StyleRules::builtIn().check(p, {});
    const auto it = std::find_if(issues.begin(), issues.end(), [](const Issue &i) { return i.ruleId == QLatin1String("style.passive"); });
    QVERIFY(it != issues.end());
    QCOMPARE(p.mid(it->start, it->length), QStringLiteral("was made"));
}

void TstStyle::intensifiedAbsolute()
{
    const auto issues = StyleRules::builtIn().check(QStringLiteral("A very unique idea."), {});
    QCOMPARE(issues.value(0).ruleId, QStringLiteral("style.intensifier"));
    QCOMPARE(issues.value(0).replacements.value(0), QStringLiteral("unique"));
}

void TstStyle::longSentenceAndRepeats()
{
    QString longOne;
    for (int i = 0; i < 36; ++i) longOne += QStringLiteral("word%1 ").arg(i);
    longOne += QLatin1Char('.');
    QCOMPARE(StyleRules::builtIn().check(longOne, {}).value(0).ruleId, QStringLiteral("style.long-sentence"));
    const auto rep = StyleRules::builtIn().check(QStringLiteral("The results were clear, and the results were strong."), {});
    QVERIFY(std::any_of(rep.begin(), rep.end(), [](const Issue &i) { return i.ruleId == QLatin1String("style.repeat"); }));
}

void TstStyle::optionsTurnRulesOff()
{
    StyleOptions off; off.passive = false;
    const auto issues = StyleRules::builtIn().check(QStringLiteral("The decision was made."), off);
    QVERIFY(std::none_of(issues.begin(), issues.end(), [](const Issue &i) { return i.ruleId == QLatin1String("style.passive"); }));
}

void TstStyle::badJsonReportsError()
{
    QString error;
    StyleRules::fromJson("{", &error);
    QVERIFY(!error.isEmpty());
}
```

- [ ] **Step 2: Run** with `-R tst_style`. Expected: compile failure.

- [ ] **Step 3: Implement `StyleRules` and `StyleChecker`, and write `style-rules.json`** with at least 150 phrase entries, split between wordy phrases (with replacements) and filler or hedges (replacement `""`), each with a one-line message. Passive voice is a form of "be" (`am is are was were be been being`) followed, optionally after one adverb ending in "-ly", by a word ending in "-ed" or listed in `participles` (at least 150 irregular participles). A long sentence has more than 35 words. A repeated word is the same content word (four letters or more, not in a short stop list) used twice within ten words in one sentence; the issue covers the second use and has no replacement.

- [ ] **Step 4: Run** with `-R tst_style`. Expected: all pass.

- [ ] **Step 5: Commit** "Add the built-in style rules".

---

### Task 4: Harper engine

**Files:**
- Create: `harper-ffi/Cargo.toml`, `harper-ffi/src/lib.rs`, `harper-ffi/include/harper_ffi.h`, `cmake/HarperFfi.cmake`, `src/core/HarperChecker.{h,cpp}`, `tests/fixtures/sample.txt`
- Modify: `CMakeLists.txt` (include the cmake file, link `proofread_harper` into `proofread_core`)
- Test: `tests/tst_harper.cpp`

**Interfaces:**
- Consumes: `Issue`, `CheckContext`, `ParagraphChecker`, `CodePointMap` (Task 2).
- Produces, C ABI in `harper_ffi.h`:
  ```c
  // Lints UTF-8 text. Returns a JSON array the caller frees with harper_free_string().
  char *harper_lint_json(const char *utf8_text, int markdown, int british, const char *disabled_rules_csv);
  void harper_free_string(char *s);
  void harper_warm_up(void);   // loads the curated dictionary and builds both lint groups
  ```
  JSON element: `{"rule":"SpellCheck","kind":"Spelling","start":12,"end":18,"message":"…","suggestions":[{"kind":"replace","text":"library"},{"kind":"insert_after","text":","},{"kind":"remove"}]}`, with `start`/`end` in code points.
- Produces, `HarperChecker.h`:
  ```cpp
  class HarperChecker : public ParagraphChecker {
  public:
      explicit HarperChecker(QObject *parent = nullptr);
      Engine engine() const override { return Engine::Harper; }
      bool available() const override { return true; }
      void check(quint64 ticket, const QString &paragraph, const CheckContext &context) override; // QtConcurrent::run
      static QList<Issue> lintNow(const QString &paragraph, const CheckContext &context);
      static QList<Issue> parseJson(const QByteArray &json, const QString &paragraph);
      static void warmUpInBackground();
  };
  ```
- Mapping: `kind` in {Readability, Redundancy, Repetition, Style, Enhancement, Wordiness} gives `Group::Clarity`, any other kind `Group::Correctness`. Title is the kind split at capitals ("WordChoice" gives "Word choice"). `spelling = kind == "Spelling"`. `insert_after` becomes the original text plus the inserted text; `remove` becomes `""`.

- [ ] **Step 1: Write `tests/fixtures/sample.txt`** with exactly this text (one line):

```
Me and him goes to the libary yesterday, and we has borrowed three book. Their going to announce there decision tomorow, which effect alot of people. In order to make a decision, the decision was made by the committee very quickly. It is important to note that the results are very unique. The results of the study, which was conducted over three years show that participants who exercises regularly sleeps better then those who dont.
```

- [ ] **Step 2: Write the failing tests** in `tests/tst_harper.cpp`:

```cpp
static bool flags(const QList<Issue> &issues, const QString &text, const QString &word, const QString &fix = {})
{
    return std::any_of(issues.begin(), issues.end(), [&](const Issue &i) {
        return text.mid(i.start, i.length) == word && (fix.isEmpty() || i.replacements.contains(fix));
    });
}

void TstHarper::findsKnownProblemsInSample()
{
    QFile f(QStringLiteral(PROOFREAD_FIXTURES "/sample.txt"));
    QVERIFY(f.open(QIODevice::ReadOnly));
    const QString text = QString::fromUtf8(f.readAll()).trimmed();
    const auto issues = HarperChecker::lintNow(text, {});
    QVERIFY(flags(issues, text, QStringLiteral("libary"), QStringLiteral("library")));
    QVERIFY(flags(issues, text, QStringLiteral("tomorow"), QStringLiteral("tomorrow")));
    QVERIFY(flags(issues, text, QStringLiteral("then"), QStringLiteral("than")));
    QVERIFY(flags(issues, text, QStringLiteral("alot")));
}

void TstHarper::emojiOffsets()
{
    const QString text = QStringLiteral("😀😀 I saw the libary today.");
    const auto issues = HarperChecker::lintNow(text, {});
    QVERIFY(flags(issues, text, QStringLiteral("libary"), QStringLiteral("library")));
}

void TstHarper::parseMapsSuggestions()
{
    const QString text = QStringLiteral("over three years show");
    const QByteArray json = R"([{"rule":"CommaFixes","kind":"Punctuation","start":11,"end":16,
        "message":"Add a comma.","suggestions":[{"kind":"insert_after","text":","}]}])";
    const auto issues = HarperChecker::parseJson(json, text);
    QCOMPARE(issues.size(), 1);
    QCOMPARE(issues[0].replacements, QStringList{QStringLiteral("years,")});
    QCOMPARE(issues[0].group, Group::Correctness);
    QCOMPARE(issues[0].title, QStringLiteral("Punctuation"));
}

void TstHarper::disabledRulesAreSkipped()
{
    CheckContext c; c.disabledRules = {QStringLiteral("SpellCheck")};
    const QString text = QStringLiteral("I saw the libary.");
    QVERIFY(!flags(HarperChecker::lintNow(text, c), text, QStringLiteral("libary")));
}

void TstHarper::checkIsAsynchronous()
{
    HarperChecker h;
    QSignalSpy spy(&h, &ParagraphChecker::finished);
    h.check(7, QStringLiteral("I saw the libary."), {});
    QCOMPARE(spy.count(), 0);               // never from inside check()
    QVERIFY(spy.wait(10000));
    QCOMPARE(spy.at(0).at(0).toULongLong(), 7ULL);
}
```

`PROOFREAD_FIXTURES` is a compile definition pointing at `tests/fixtures`.

- [ ] **Step 3: Run** with `-R tst_harper`. Expected: compile failure.

- [ ] **Step 4: Write the crate and the CMake glue.** `Cargo.toml`: `[lib] crate-type = ["staticlib"]`, dependencies `harper-core = "=3.2.0"`, `serde = { version = "1", features = ["derive"] }`, `serde_json = "1"`, `[profile.release] lto = true, codegen-units = 1`. In `lib.rs`, keep one `LintGroup::new_curated(FstDictionary::curated(), dialect)` per dialect (American, British) in a `static Mutex<HashMap<…>>` created on first use. Per call, set `config.set_rule_enabled(rule, false)` for each disabled rule and re-enable rules that are no longer disabled, build the document with `Document::new_markdown_default_curated` or `Document::new_plain_english_curated`, and call `organized_lints` to get each lint with its rule name. The kind string is `format!("{:?}", lint.lint_kind)`. `cmake/HarperFfi.cmake` runs `cargo build --release --manifest-path harper-ffi/Cargo.toml --target-dir ${CMAKE_BINARY_DIR}/harper-target` through `add_custom_command` (output `libharper_ffi.a`, depends on the crate's files), and creates an imported static library `proofread_harper` with the include directory and `INTERFACE_LINK_LIBRARIES "dl;pthread;m"`. Stop with a clear message when cargo is missing ("Install Rust from https://rustup.rs").

- [ ] **Step 5: Implement `HarperChecker`.** `lintNow` converts the paragraph to UTF-8, calls the FFI, frees the string and calls `parseJson`, which maps code-point spans to UTF-16 with `CodePointMap`.

- [ ] **Step 6: Run** with `-R tst_harper`. Expected: all pass. The first build downloads crates and takes a few minutes.

- [ ] **Step 7: Commit** "Add the Harper engine through a small Rust library".

---

### Task 5: LanguageTool engine

**Files:**
- Create: `src/core/LanguageTool.{h,cpp}`, `src/core/LanguageToolServer.{h,cpp}`, `src/core/LanguageToolChecker.{h,cpp}`, `tests/fixtures/lt-response.json`, `tests/fixtures/fake-java.sh`
- Test: `tests/tst_languagetool.cpp`, `tests/tst_engines.cpp` (integration part)

**Interfaces:**
- Consumes: `Issue`, `CheckContext`, `ParagraphChecker` (Task 2).
- Produces, `LanguageTool.h`:
  ```cpp
  namespace LanguageTool {
  // Form-encoded body for POST /v2/check: language, text (or data= for Markdown), disabledRules.
  QByteArray requestBody(const QString &paragraph, const CheckContext &context);
  // {"annotation":[{"text":"…"},{"markup":"**"},…]} so LanguageTool skips Markdown syntax.
  QString annotationJson(const QString &markdownParagraph);
  QList<Issue> parseResponse(const QByteArray &json, QString *error = nullptr);
  // Major version from `java -version` output: "openjdk version \"25.0.5.1\"" gives 25, "1.8.0_392" gives 8, else -1.
  int javaMajorVersion(const QString &output);
  constexpr int kMinimumJava = 17;
  }
  ```
- Produces, `LanguageToolServer.h`:
  ```cpp
  class LanguageToolServer : public QObject {
      Q_OBJECT
  public:
      enum class State { NotInstalled, NoJava, Stopped, Starting, Ready, Failed };
      Q_ENUM(State)
      // installDir holds languagetool-server.jar.
      explicit LanguageToolServer(QString installDir, QString javaProgram = QStringLiteral("java"), QObject *parent = nullptr);
      ~LanguageToolServer() override;          // stops the process
      State state() const;
      QUrl baseUrl() const;                    // http://127.0.0.1:<port>
      void start();
      void stop();
      static constexpr int kStartTimeoutMs = 60000;
  Q_SIGNALS:
      void stateChanged(LanguageToolServer::State state);
  };
  ```
- Produces, `LanguageToolChecker.h`: `class LanguageToolChecker : public ParagraphChecker { explicit LanguageToolChecker(LanguageToolServer *server, QObject *parent = nullptr); Engine engine() const override; bool available() const override; void check(...) override; static constexpr int kMaxInFlight = 2; };` `available()` is true only in `State::Ready`, and `availabilityChanged()` follows the server's state. Checks made while unavailable finish with no issues.
- Mapping: `issueType` "style" or "register", or `rule.category.id` in {STYLE, REDUNDANCY, PLAIN_ENGLISH, REPETITIONS_STYLE}, gives `Group::Clarity`; anything else `Group::Correctness`. Title is `shortMessage` when not empty, else `rule.category.name`. `spelling = issueType == "misspelling"`. `disabledRules` sends only ids matching `^[A-Z0-9_]+$`.

- [ ] **Step 1: Record the fixture.** Save a real `/v2/check` response for the text "Me and him goes to the libary yesterday." with `language=en-US` as `tests/fixtures/lt-response.json`, using the server from the measurements (`java -cp languagetool-server.jar org.languagetool.server.HTTPServer --port 8099`, then `curl -d language=en-US --data-urlencode 'text=…' localhost:8099/v2/check`). It contains `CONFUSION_OF_ME_I` at offset 0 and `MORFOLOGIK_RULE_EN_US` on "libary".

- [ ] **Step 2: Write `tests/fixtures/fake-java.sh`**, an executable stand-in for Java: with `-version` it prints `openjdk version "25.0.5.1" 2026-11-17` to stderr and exits 0. Otherwise it finds the value after `--port`, and if `FAKE_JAVA_CRASH` is set it exits 1 at once. If not, it creates a temporary folder holding the file `v2/languages` containing `[]` and runs `exec python3 -m http.server --bind 127.0.0.1 "$port" --directory "$dir"`.

- [ ] **Step 3: Write the failing tests** in `tests/tst_languagetool.cpp`:

```cpp
void TstLanguageTool::parsesRecordedResponse()
{
    QFile f(QStringLiteral(PROOFREAD_FIXTURES "/lt-response.json"));
    QVERIFY(f.open(QIODevice::ReadOnly));
    QString error;
    const auto issues = LanguageTool::parseResponse(f.readAll(), &error);
    QVERIFY(error.isEmpty());
    const auto me = std::find_if(issues.begin(), issues.end(), [](const Issue &i) { return i.ruleId == QLatin1String("CONFUSION_OF_ME_I"); });
    QVERIFY(me != issues.end());
    QCOMPARE(me->start, 0); QCOMPARE(me->length, 2);
    QCOMPARE(me->replacements.value(0), QStringLiteral("I"));
    const auto sp = std::find_if(issues.begin(), issues.end(), [](const Issue &i) { return i.spelling; });
    QVERIFY(sp != issues.end());
    QCOMPARE(sp->engine, Engine::LanguageTool);
}

void TstLanguageTool::requestBodyFiltersRules()
{
    CheckContext c; c.language = QStringLiteral("en-GB");
    c.disabledRules = {QStringLiteral("EN_QUOTES"), QStringLiteral("SpellCheck"), QStringLiteral("style.wordy")};
    const QUrlQuery q(QString::fromUtf8(LanguageTool::requestBody(QStringLiteral("Hi & bye"), c)));
    QCOMPARE(q.queryItemValue(QStringLiteral("language")), QStringLiteral("en-GB"));
    QCOMPARE(q.queryItemValue(QStringLiteral("disabledRules")), QStringLiteral("EN_QUOTES"));
    QCOMPARE(q.queryItemValue(QStringLiteral("text"), QUrl::FullyDecoded), QStringLiteral("Hi & bye"));
}

void TstLanguageTool::markdownUsesAnnotation()
{
    const auto doc = QJsonDocument::fromJson(LanguageTool::annotationJson(QStringLiteral("## A **bold** [link](http://x.y) and `code`")).toUtf8());
    QString text, markup;
    for (const auto &part : doc[QStringLiteral("annotation")].toArray()) {
        text += part[QStringLiteral("text")].toString();
        markup += part[QStringLiteral("markup")].toString();
    }
    QCOMPARE(text, QStringLiteral("A bold link and "));
    QVERIFY(markup.contains(QStringLiteral("`code`")));
    QVERIFY(markup.contains(QStringLiteral("](http://x.y)")));
}

void TstLanguageTool::javaVersions()
{
    QCOMPARE(LanguageTool::javaMajorVersion(QStringLiteral("openjdk version \"25.0.5.1\" 2026-11-17")), 25);
    QCOMPARE(LanguageTool::javaMajorVersion(QStringLiteral("java version \"1.8.0_392\"")), 8);
    QCOMPARE(LanguageTool::javaMajorVersion(QStringLiteral("nonsense")), -1);
}

void TstLanguageTool::missingJarIsNotInstalled()
{
    LanguageToolServer s(QStringLiteral("/nonexistent"));
    s.start();
    QCOMPARE(s.state(), LanguageToolServer::State::NotInstalled);
}

void TstLanguageTool::serverStartsAndStops()      // with the fake Java
{
    QTemporaryDir dir; QFile(dir.filePath(QStringLiteral("languagetool-server.jar"))).open(QIODevice::WriteOnly);
    LanguageToolServer s(dir.path(), QStringLiteral(PROOFREAD_FIXTURES "/fake-java.sh"));
    QSignalSpy spy(&s, &LanguageToolServer::stateChanged);
    s.start();
    QTRY_COMPARE_WITH_TIMEOUT(s.state(), LanguageToolServer::State::Ready, 15000);
    QCOMPARE(s.baseUrl().host(), QStringLiteral("127.0.0.1"));
    s.stop();
    QCOMPARE(s.state(), LanguageToolServer::State::Stopped);
}

void TstLanguageTool::serverCrashRestartsOnceThenFails()
{
    qputenv("FAKE_JAVA_CRASH", "1");
    QTemporaryDir dir; QFile(dir.filePath(QStringLiteral("languagetool-server.jar"))).open(QIODevice::WriteOnly);
    LanguageToolServer s(dir.path(), QStringLiteral(PROOFREAD_FIXTURES "/fake-java.sh"));
    QSignalSpy spy(&s, &LanguageToolServer::stateChanged);
    s.start();
    QTRY_COMPARE_WITH_TIMEOUT(s.state(), LanguageToolServer::State::Failed, 15000);
    const int starts = std::count_if(spy.begin(), spy.end(), [](const QList<QVariant> &a) {
        return a.at(0).value<LanguageToolServer::State>() == LanguageToolServer::State::Starting; });
    QCOMPARE(starts, 2);                          // the first start and one restart
    qunsetenv("FAKE_JAVA_CRASH");
}
```

And in `tests/tst_engines.cpp` (skips itself unless `PROOFREAD_LT_DIR` is set):

```cpp
void TstEngines::languageToolChecksMarkdownOffsets()
{
    const QByteArray dir = qgetenv("PROOFREAD_LT_DIR");
    if (dir.isEmpty()) QSKIP("Set PROOFREAD_LT_DIR to an unpacked LanguageTool-6.6 folder");
    LanguageToolServer server(QString::fromLocal8Bit(dir));
    LanguageToolChecker checker(&server);
    server.start();
    QTRY_COMPARE_WITH_TIMEOUT(server.state(), LanguageToolServer::State::Ready, 90000);
    CheckContext c; c.markdown = true;
    const QString p = QStringLiteral("**Bold** text with a libary.");
    QSignalSpy spy(&checker, &ParagraphChecker::finished);
    checker.check(1, p, c);
    QVERIFY(spy.wait(30000));
    const auto issues = spy.at(0).at(1).value<QList<Issue>>();
    QVERIFY(std::any_of(issues.begin(), issues.end(), [&](const Issue &i) { return p.mid(i.start, i.length) == QLatin1String("libary"); }));
}
```

- [ ] **Step 4: Run** with `-R tst_languagetool`. Expected: compile failure.

- [ ] **Step 5: Implement.** `start()`: set `NotInstalled` when the jar is missing. Otherwise run `javaProgram -version` asynchronously and set `NoJava` when the program is missing or its version is below 17. Then pick a free port by binding a `QTcpServer` to `127.0.0.1:0` and closing it, start the process with `-Xmx1g -cp languagetool-server.jar org.languagetool.server.HTTPServer --port N` in `installDir`, and poll `GET /v2/languages` every 250 ms (a single-shot timer re-armed after each reply) until it answers 200 or 60 s pass. When it answers, send one warm-up `POST /v2/check` with "This is a warm-up check." (a failure is only logged) and set `Ready`. An unexpected exit restarts the server once, and a second exit or the timeout sets `Failed`. `stop()` terminates the process, kills it after 2 s, and sets `Stopped`. `annotationJson` treats these as markup: leading `#` runs with their space, list markers (`- `, `* `, `+ `, `1. `), `> `, `**`, `__`, `*`, `_` emphasis markers, whole inline code spans, the `](url)` part of links and images (and the `[` or `![`), HTML tags and bare URLs. `LanguageToolChecker` posts with `QNetworkAccessManager`, queues requests beyond two in flight, and maps offsets straight through, since LanguageTool counts UTF-16 units like Qt.

- [ ] **Step 6: Run** with `-R "tst_languagetool|tst_engines"`. Expected: `tst_languagetool` passes. `tst_engines` passes with `PROOFREAD_LT_DIR=/tmp/claude-1000/s/329977914552/scratchpad/lt/LanguageTool-6.6` (or a fresh unpacked copy) and skips without it.

- [ ] **Step 7: Commit** "Add the LanguageTool engine and its local server".

---

### Task 6: The document checker

**Files:**
- Create: `src/core/IssueMerge.{h,cpp}`, `src/core/ParagraphCache.{h,cpp}`, `src/core/PersonalDictionary.{h,cpp}`, `src/core/Settings.{h,cpp}`, `src/core/DocumentChecker.{h,cpp}`
- Test: `tests/tst_checker.cpp`

**Interfaces:**
- Consumes: Task 2 types, `markdownCodeBlocks()`.
- Produces, `IssueMerge.h`:
  ```cpp
  struct TrackedIssue {
      quint64 id = 0;
      Issue issue;
      QTextCursor anchor;        // selection over the issue's range in the document
      QString original;          // the range's text when checked
      bool fresh() const;        // anchor.selectedText() == original
      int position() const;      // anchor.selectionStart()
  };
  // Document order. Overlapping issues become one: identical first replacements merge (the card lists
  // both engines through `alsoFrom`); otherwise Harper and LanguageTool beat Style and Model, and an
  // issue with a replacement beats one without.
  QList<TrackedIssue> mergeIssues(QList<TrackedIssue> issues);
  ```
  Add `QList<Engine> alsoFrom;` to `TrackedIssue` for the merged sources.
- Produces, `ParagraphCache.h`: `class ParagraphCache { void insert(Engine engine, const QByteArray &contextHash, const QString &text, const QList<Issue> &issues); std::optional<QList<Issue>> find(Engine engine, const QByteArray &contextHash, const QString &text) const; void clear(); static constexpr int kCapacity = 4000; };` (least recently used is evicted).
- Produces, `PersonalDictionary.h`: `class PersonalDictionary { explicit PersonalDictionary(QString path); bool contains(const QString &word) const; void add(const QString &word); void remove(const QString &word); QStringList words() const; };`. It keeps one word per line, saves on every change with `QSaveFile`, and matches exactly or case-insensitively when the stored word is all lower case.
- Produces, `Settings.h`:
  ```cpp
  class Settings : public QObject {
      Q_OBJECT
  public:
      explicit Settings(QObject *parent = nullptr);   // QSettings("Proofread", "Proofread")
      QString variant() const;           void setVariant(const QString &v);          // "en-US" (default) or "en-GB"
      StyleOptions styleOptions() const; void setStyleOptions(const StyleOptions &o);
      QStringList disabledRules() const; void setDisabledRules(const QStringList &rules);
      QString modelId() const;           void setModelId(const QString &id);         // default "qwen3.5-4b"
      bool useGpu() const;               void setUseGpu(bool on);                    // default true
      int unloadMinutes() const;         void setUnloadMinutes(int minutes);         // 1, 5 (default) or 15
      QString scheme() const;            void setScheme(const QString &id);          // "dark" (default), "light", "system"
      QStringList recentFiles() const;   void addRecentFile(const QString &path);    // newest first, at most 10
      bool setupHidden() const;          void setSetupHidden(bool hidden);
      CheckContext checkContext(bool markdown) const;
  Q_SIGNALS:
      void changed();
  };
  ```
- Produces, `DocumentChecker.h`:
  ```cpp
  class DocumentChecker : public QObject {
      Q_OBJECT
  public:
      explicit DocumentChecker(QTextDocument *document, QObject *parent = nullptr);
      void addEngine(ParagraphChecker *engine);           // not owned
      void setContext(const CheckContext &context);       // drops results and rechecks everything
      CheckContext context() const;
      void setDictionary(PersonalDictionary *dictionary); // spelling issues for listed words are hidden
      void setCaretBlock(int blockNumber);                // checked first
      QList<TrackedIssue> issues() const;                 // merged, fresh, not dismissed, not in the dictionary
      const TrackedIssue *issue(quint64 id) const;
      bool accept(quint64 id, int replacementIndex = 0);  // one undo step; false when not fresh
      void dismiss(quint64 id);                           // hidden while that text is unchanged, until restart
      void setModelIssues(int blockNumber, const QString &paragraphText, const QList<Issue> &issues);
      void clearModelIssues();
      void recheckAll();
      int pending() const;
      static constexpr int kDebounceMs = 400;
      static constexpr int kBatch = 50;                   // paragraphs dispatched per event-loop turn
  Q_SIGNALS:
      void issuesChanged();
      void pendingChanged(int pending);
  };
  ```

- [ ] **Step 1: Write the failing tests** in `tests/tst_checker.cpp`, using a fake engine:

```cpp
// Flags every "teh" as spelling, after `delayMs`, and counts calls.
class FakeEngine : public ParagraphChecker {
public:
    int delayMs = 0; int calls = 0; Engine kind = Engine::Harper;
    Engine engine() const override { return kind; }
    bool available() const override { return true; }
    void check(quint64 t, const QString &p, const CheckContext &) override {
        ++calls;
        QList<Issue> out;
        for (int i = p.indexOf(QLatin1String("teh")); i >= 0; i = p.indexOf(QLatin1String("teh"), i + 1))
            out << Issue{kind, Group::Correctness, QStringLiteral("SpellCheck"), QStringLiteral("Spelling"), {}, {QStringLiteral("the")}, i, 3, true};
        QTimer::singleShot(delayMs, this, [=, this] { emit finished(t, out); });
    }
};

void TstChecker::findsAndAccepts()
{
    QTextDocument doc(QStringLiteral("I saw teh cat."));
    DocumentChecker c(&doc); FakeEngine e; c.addEngine(&e);
    QTRY_COMPARE(c.issues().size(), 1);
    QVERIFY(c.accept(c.issues()[0].id));
    QCOMPARE(doc.toPlainText(), QStringLiteral("I saw the cat."));
    doc.undo();
    QCOMPARE(doc.toPlainText(), QStringLiteral("I saw teh cat."));   // one undo step
}

void TstChecker::issueFollowsEditsBefore()
{
    QTextDocument doc(QStringLiteral("I saw teh cat."));
    DocumentChecker c(&doc); FakeEngine e; c.addEngine(&e);
    QTRY_COMPARE(c.issues().size(), 1);
    QTextCursor(&doc).insertText(QStringLiteral("Yesterday "));
    QCOMPARE(c.issues().value(0).anchor.selectedText(), QStringLiteral("teh"));
}

void TstChecker::staleResultIsDropped()
{
    QTextDocument doc(QStringLiteral("teh"));
    DocumentChecker c(&doc); FakeEngine e; e.delayMs = 300; c.addEngine(&e);
    QTest::qWait(DocumentChecker::kDebounceMs + 50);      // dispatched, not answered
    QTextCursor cur(&doc); cur.select(QTextCursor::Document); cur.insertText(QStringLiteral("abc"));
    QTest::qWait(400);
    QVERIFY(c.issues().isEmpty());
}

void TstChecker::staleAcceptRefused()
{
    QTextDocument doc(QStringLiteral("I saw teh cat."));
    DocumentChecker c(&doc); FakeEngine e; c.addEngine(&e);
    QTRY_COMPARE(c.issues().size(), 1);
    const quint64 id = c.issues()[0].id;
    QTextCursor cur(&doc); cur.setPosition(7); cur.insertText(QStringLiteral("x"));  // "texh"
    QVERIFY(!c.accept(id));
    QCOMPARE(doc.toPlainText(), QStringLiteral("I saw texh cat."));
}

void TstChecker::underlineAfterEmoji()
{
    QTextDocument doc(QStringLiteral("😀 teh"));
    DocumentChecker c(&doc); FakeEngine e; c.addEngine(&e);
    QTRY_COMPARE(c.issues().size(), 1);
    QCOMPARE(c.issues()[0].anchor.selectedText(), QStringLiteral("teh"));
}

void TstChecker::dictionaryAndDismiss()
{
    QTemporaryDir dir;
    PersonalDictionary dict(dir.filePath(QStringLiteral("dictionary.txt")));
    QTextDocument doc(QStringLiteral("teh and teh"));
    DocumentChecker c(&doc); FakeEngine e; c.addEngine(&e);
    QTRY_COMPARE(c.issues().size(), 2);
    c.dismiss(c.issues()[0].id);
    QCOMPARE(c.issues().size(), 1);
    dict.add(QStringLiteral("teh")); c.setDictionary(&dict);
    QTRY_COMPARE(c.issues().size(), 0);
    QVERIFY(PersonalDictionary(dir.filePath(QStringLiteral("dictionary.txt"))).contains(QStringLiteral("Teh")));
}

void TstChecker::cacheAvoidsRechecking()
{
    QTextDocument doc(QStringLiteral("teh\nteh"));
    DocumentChecker c(&doc); FakeEngine e; c.addEngine(&e);
    QTRY_COMPARE(c.issues().size(), 2);
    QCOMPARE(e.calls, 1);                                 // same paragraph text checked once
}

void TstChecker::mergeKeepsOneCard()
{
    QTextDocument doc(QStringLiteral("I saw teh cat."));
    DocumentChecker c(&doc); FakeEngine a, b; b.kind = Engine::LanguageTool;
    c.addEngine(&a); c.addEngine(&b);
    QTRY_COMPARE(c.issues().size(), 1);
    QTRY_COMPARE(c.issues()[0].alsoFrom.size(), 1);
}

void TstChecker::markdownCodeIsSkipped()
{
    QTextDocument doc(QStringLiteral("```\nteh\n```\nteh"));
    DocumentChecker c(&doc); FakeEngine e; c.addEngine(&e);
    CheckContext ctx; ctx.markdown = true; c.setContext(ctx);
    QTRY_COMPARE(c.issues().size(), 1);
    QCOMPARE(c.issues()[0].anchor.block().blockNumber(), 3);
}

void TstChecker::largePasteStaysResponsive()
{
    QStringList paras; for (int i = 0; i < 2000; ++i) paras << QStringLiteral("Paragraph %1 has teh word.").arg(i);
    QTextDocument doc;
    DocumentChecker c(&doc); FakeEngine e; c.addEngine(&e);
    c.setCaretBlock(1500);
    QList<int> firstBlocks;                               // blocks of the first issues to arrive
    connect(&c, &DocumentChecker::issuesChanged, [&] {
        if (firstBlocks.isEmpty()) for (const auto &t : c.issues()) firstBlocks << t.anchor.block().blockNumber();
    });
    doc.setPlainText(paras.join(QLatin1Char('\n')));
    QTRY_VERIFY_WITH_TIMEOUT(!firstBlocks.isEmpty(), 5000);
    QVERIFY(std::all_of(firstBlocks.begin(), firstBlocks.end(), [](int b) { return b >= 1500; }));
    QElapsedTimer t; qint64 worst = 0;                     // no event-loop turn blocks for long
    while (c.pending() > 0) { t.start(); QCoreApplication::processEvents(); worst = std::max(worst, t.elapsed()); }
    QVERIFY(worst < 200);
    QCOMPARE(c.issues().size(), 2000);
}

void TstChecker::modelIssuesDropWhenParagraphEdited()
{
    QTextDocument doc(QStringLiteral("We go home and rest."));
    DocumentChecker c(&doc);
    Issue i{Engine::Model, Group::Correctness, QStringLiteral("model.correction"), QStringLiteral("Suggested by the model"),
            QStringLiteral("Change “go” to “went”"), {QStringLiteral("went")}, 3, 2, false};
    c.setModelIssues(0, doc.toPlainText(), {i});
    QCOMPARE(c.issues().size(), 1);
    QTextCursor cur(&doc); cur.movePosition(QTextCursor::End); cur.insertText(QStringLiteral(" Later."));   // edit elsewhere in the paragraph
    QCOMPARE(c.issues().size(), 0);
}

void TstChecker::settingsDefaultsAndRecent()
{
    Settings s;
    QCOMPARE(s.variant(), QStringLiteral("en-US"));
    QCOMPARE(s.modelId(), QStringLiteral("qwen3.5-4b"));
    QCOMPARE(s.unloadMinutes(), 5);
    for (int i = 0; i < 12; ++i) s.addRecentFile(QStringLiteral("/tmp/f%1.txt").arg(i));
    QCOMPARE(s.recentFiles().size(), 10);
    QCOMPARE(s.recentFiles().first(), QStringLiteral("/tmp/f11.txt"));
}
```

(Each test function starts with `QSettings("Proofread", "Proofread").clear()`.)

- [ ] **Step 2: Run** with `-R tst_checker`. Expected: compile failure.

- [ ] **Step 3: Implement.** `DocumentChecker` listens to `QTextDocument::contentsChange` and marks the touched blocks dirty. A single-shot 400 ms timer then queues dirty, non-empty, non-code blocks in this order: the caret block, the blocks after it, then the blocks before it. Each event-loop turn dispatches at most 50 blocks to every available engine, using the cache first. A ticket records the block number, engine and dispatched text, and a result is applied only if the block's text still equals the dispatched text (the result is cached in both cases). Results become `TrackedIssue`s with cursors set from block position plus issue offset. `issues()` filters by `fresh()`, the dismiss set (a key of engine, rule, original text, first replacement and paragraph text), and the dictionary for `spelling` issues, then runs `mergeIssues`. `accept` wraps the edit in `beginEditBlock()/endEditBlock()`. An engine's `availabilityChanged` to available triggers a recheck for that engine. Model issues are kept per block together with the paragraph text they were made for, and are dropped as soon as that block's text differs from it. `issuesChanged` is emitted at most once per event-loop turn.

- [ ] **Step 4: Run** with `-R tst_checker`. Expected: all pass.

- [ ] **Step 5: Commit** "Add the document checker with anchored, merged suggestions".

---

### Task 7: Editor underlines, suggestion panel and status bar

**Files:**
- Create: `src/views/SuggestionPanel.{h,cpp}`, `src/views/SuggestionCard.{h,cpp}`, `src/views/StatusBar.{h,cpp}`
- Modify: `src/views/EditorView.{h,cpp}`, `src/views/MainWindow.{h,cpp}`, `CMakeLists.txt`
- Test: `tests/tst_ui.cpp`

**Interfaces:**
- Consumes: `DocumentChecker`, `TrackedIssue`, `StyleChecker`, `HarperChecker`, `LanguageToolServer`, `LanguageToolChecker`, `Settings`, `PersonalDictionary`, `countWords`, `readingTime`.
- Produces, additions to `EditorView`:
  ```cpp
  void setIssues(const QList<TrackedIssue> &issues);   // extra selections
  void setActiveIssue(quint64 id);                      // 0 = none
  quint64 activeIssue() const;
  quint64 issueAt(int position) const;
  Q_SIGNAL void issueActivated(quint64 id);             // caret moved into, or click on, an underlined range
  ```
  Rule issues use `QTextCharFormat::SpellCheckUnderline` in their group colour and model issues use `Qt::DotLine` underlines. The active issue also gets a background of its colour at 18% opacity.
- Produces, `SuggestionPanel`:
  ```cpp
  class SuggestionPanel : public QWidget {
      Q_OBJECT
  public:
      explicit SuggestionPanel(QWidget *parent = nullptr);
      void setIssues(const QList<TrackedIssue> &issues);
      void setActive(quint64 id);
      int count(Group group) const;
      static constexpr int kWidth = 320;
  Q_SIGNALS:
      void activated(quint64 id);
      void accepted(quint64 id, int replacementIndex);
      void dismissed(quint64 id);
      void addToDictionary(quint64 id);
      void disableRule(quint64 id);
  };
  ```
- Produces, `StatusBar`: `void setWords(int words); void setEngineText(const QString &text);`
- Produces, `MainWindow`: `SuggestionPanel *panel() const; DocumentChecker *checker() const; void setPanelVisible(bool visible);` and new `run()` actions `accept:first`, `dismiss:first`, `panel:hide`, `panel:show`, `next`. A persistent window starts the LanguageTool server from `AppPaths::languageToolDir() + "/LanguageTool-6.6"` (or `PROOFREAD_LT_DIR`) when installed. A non-persistent one uses only Style and Harper.

- [ ] **Step 1: Write the failing tests** in `tests/tst_ui.cpp`:

```cpp
void TstUi::typingShowsUnderlineAndCard()
{
    MainWindow w(false); w.resize(1100, 720); w.show();
    QVERIFY(QTest::qWaitForWindowExposed(&w));
    w.run(QStringLiteral("type:I saw the libary in order to read."));
    QTRY_VERIFY_WITH_TIMEOUT(w.panel()->count(Group::Correctness) >= 1, 10000);
    QTRY_VERIFY(w.panel()->count(Group::Clarity) >= 1);
    QVERIFY(!w.editor()->extraSelections().isEmpty());
}

void TstUi::acceptFromCardIsOneUndoStep()
{
    MainWindow w(false); w.show();
    w.run(QStringLiteral("type:We met in order to talk."));
    QTRY_VERIFY_WITH_TIMEOUT(w.panel()->count(Group::Clarity) >= 1, 10000);
    w.run(QStringLiteral("accept:first"));
    QCOMPARE(w.editor()->toPlainText(), QStringLiteral("We met to talk."));
    w.editor()->undo();
    QCOMPARE(w.editor()->toPlainText(), QStringLiteral("We met in order to talk."));
}

void TstUi::clickingUnderlineActivatesCard()
{
    MainWindow w(false); w.show();
    w.run(QStringLiteral("type:I saw the libary."));
    QTRY_VERIFY_WITH_TIMEOUT(w.panel()->count(Group::Correctness) >= 1, 10000);
    QTextCursor c = w.editor()->textCursor(); c.setPosition(12); w.editor()->setTextCursor(c);
    QTRY_VERIFY(w.editor()->activeIssue() != 0);
}

void TstUi::statusBarCountsWords()
{
    MainWindow w(false); w.show();
    w.run(QStringLiteral("type:One two three."));
    QTRY_VERIFY(w.findChild<StatusBar *>()->findChild<QLabel *>(QStringLiteral("words"))->text().startsWith(QStringLiteral("3 words")));
}

void TstUi::idleWindowHasNoActiveTimers()
{
    MainWindow w(false); w.show();
    w.run(QStringLiteral("type:Settled text."));
    QTRY_COMPARE_WITH_TIMEOUT(w.checker()->pending(), 0, 10000);
    QTest::qWait(500);
    const auto timers = w.findChildren<QTimer *>();
    QVERIFY(std::none_of(timers.begin(), timers.end(), [](QTimer *t) { return t->isActive(); }));
}
```

- [ ] **Step 2: Run** with `-R tst_ui`. Expected: compile failure.

- [ ] **Step 3: Implement.** Lay out the window as the spec's sketch shows: title bar, editor and the 320 px panel side by side, and the status bar at the bottom. A title-bar button with `Icons::Icon::Panel` hides and shows the panel. Until Task 8 adds `languageToolHome()`, the window uses `AppPaths::languageToolDir() + "/LanguageTool-6.6"` directly. The panel header shows "N Correctness" and "N Clarity". The cards are in a scroll area, in document order. Each card shows its title, the replaced text struck through next to the first replacement (or "Remove" or "Add"), the message, Accept and Dismiss buttons, and a menu with "Add to dictionary" (spelling only), "Turn off this rule" and the source ("Found by Harper", "and LanguageTool" for merged issues). The active card is expanded and scrolled into view, and the others collapse to their title and change. F8 and Shift+F8 move the caret to the next and previous issue. "Turn off this rule" adds the rule id to `Settings::disabledRules()` (persistent windows) and calls `setContext`. The status bar shows "N words · M min read" on the left and the engine states on the right ("Rules ready", "LanguageTool starting", "LanguageTool needs Java 17", "LanguageTool not installed").

- [ ] **Step 4: Run** with `-R tst_ui`. Expected: all pass.

- [ ] **Step 5: Add smoke tests** `proofread_smoke(suggestions "type:<the sample text>" "wait:1500")` and `proofread_smoke(light "theme:light" "type:<the sample text>" "wait:1500")`, run `ctest -R smoke`, and look at both PNGs: underlines visible, cards readable in both themes.

- [ ] **Step 6: Commit** "Show suggestions as underlines and cards".

---

### Task 8: Downloads, the setup card and the model catalog

**Files:**
- Create: `src/core/Downloader.{h,cpp}`, `src/core/ModelCatalog.{h,cpp}`, `src/core/Installer.{h,cpp}`, `src/views/SetupCard.{h,cpp}`
- Modify: `src/views/MainWindow.{h,cpp}`
- Test: `tests/tst_downloader.cpp`, `tests/tst_ui.cpp`

**Interfaces:**
- Produces, `Downloader.h`:
  ```cpp
  struct DownloadSpec { QUrl url; QString targetPath; qint64 size = -1; QByteArray sha256Hex; };
  class Downloader : public QObject {
      Q_OBJECT
  public:
      explicit Downloader(QObject *parent = nullptr);
      void start(const DownloadSpec &spec);   // resumes targetPath + ".part" when present
      void cancel();                          // keeps the .part file
      bool running() const;
  Q_SIGNALS:
      void progress(qint64 received, qint64 total);   // at most every 100 ms
      void finished(bool ok, const QString &error);
  };
  ```
- Produces, `ModelCatalog.h`:
  ```cpp
  enum class PromptFormat { ChatMlNoThink, CoEdit };
  struct ModelInfo { QString id, name, repo, commit, file; qint64 size; QByteArray sha256Hex; QString licence; PromptFormat format; bool nonCommercial; };
  const QList<ModelInfo> &modelCatalog();          // qwen3.5-4b, coedit-large, values from Global Constraints
  const ModelInfo *modelById(const QString &id);
  const ModelInfo &defaultModel();                  // qwen3.5-4b
  QUrl modelUrl(const ModelInfo &model);
  QString modelPath(const ModelInfo &model);        // AppPaths::modelsDir() + "/" + file
  DownloadSpec languageToolDownload();               // target AppPaths::languageToolDir() + "/LanguageTool-6.6.zip"
  QString languageToolHome();                        // AppPaths::languageToolDir() + "/LanguageTool-6.6"
  ```
- Produces, `Installer.h`:
  ```cpp
  class Installer : public QObject {
      Q_OBJECT
  public:
      enum class Item { LanguageTool, Model };
      Q_ENUM(Item)
      explicit Installer(QObject *parent = nullptr);
      void installLanguageTool();                   // download, verify, `unzip -q zip -d languageToolDir()`, delete zip
      void installModel(const ModelInfo &model);
      void cancel(Item item);
      bool busy(Item item) const;
      static bool languageToolInstalled();          // languageToolHome()/languagetool-server.jar exists
      static bool modelInstalled(const ModelInfo &model);   // file exists with the catalog size
      static bool removeModel(const ModelInfo &model);
  Q_SIGNALS:
      void progress(Installer::Item item, qint64 received, qint64 total);
      void finished(Installer::Item item, bool ok, const QString &error);
  };
  ```
- Produces, `SetupCard`: a widget above the editor with one row per item (name, size, licence, source link, Download or Cancel button, progress bar, error text) and a "Hide" link that calls `Settings::setSetupHidden(true)`. Its first line reads "Your writing never leaves this computer. Only these downloads use the internet." It checks Java once with `java -version` through `QProcess` and shows "LanguageTool needs Java 17 or newer: sudo apt install default-jre-headless" when needed. It is shown when either item is missing and the setup isn't hidden. `MainWindow::run("setup")` shows it.

- [ ] **Step 1: Write the failing tests** in `tests/tst_downloader.cpp`. They serve bytes from a helper defined in the test file, `class TestServer : public QTcpServer { explicit TestServer(QByteArray body); QUrl url() const; qint64 dropAfter = -1; qint64 lastRangeStart = -1; }`, which speaks enough HTTP/1.1 for GET with and without `Range` and closes the connection after `dropAfter` body bytes when that is not -1. `payload(n)` returns n deterministic bytes and `sha256Hex()` hashes them:

```cpp
void TstDownloader::downloadsAndVerifies()
{
    TestServer server(payload(200000));
    QTemporaryDir dir;
    Downloader d; QSignalSpy done(&d, &Downloader::finished);
    d.start({server.url(), dir.filePath(QStringLiteral("f.bin")), 200000, sha256Hex(payload(200000))});
    QVERIFY(done.wait(10000));
    QCOMPARE(done.at(0).at(0).toBool(), true);
    QVERIFY(QFile::exists(dir.filePath(QStringLiteral("f.bin"))));
    QVERIFY(!QFile::exists(dir.filePath(QStringLiteral("f.bin.part"))));
}

void TstDownloader::resumesWithRange()
{
    TestServer server(payload(200000)); server.dropAfter = 50000;
    QTemporaryDir dir; const QString target = dir.filePath(QStringLiteral("f.bin"));
    Downloader d; QSignalSpy done(&d, &Downloader::finished);
    d.start({server.url(), target, 200000, sha256Hex(payload(200000))});
    QVERIFY(done.wait(10000));
    QCOMPARE(done.at(0).at(0).toBool(), false);           // connection dropped
    server.dropAfter = -1;
    d.start({server.url(), target, 200000, sha256Hex(payload(200000))});
    QVERIFY(done.wait(10000));
    QCOMPARE(done.at(1).at(0).toBool(), true);
    QCOMPARE(server.lastRangeStart, 50000);
}

void TstDownloader::checksumMismatchDeletesPart()
{
    TestServer server(payload(1000));
    QTemporaryDir dir; const QString target = dir.filePath(QStringLiteral("f.bin"));
    Downloader d; QSignalSpy done(&d, &Downloader::finished);
    d.start({server.url(), target, 1000, QByteArray(64, '0')});
    QVERIFY(done.wait(10000));
    QCOMPARE(done.at(0).at(0).toBool(), false);
    QVERIFY(!QFile::exists(target) && !QFile::exists(target + QStringLiteral(".part")));
}

void TstDownloader::catalogValues()
{
    const ModelInfo &q = defaultModel();
    QCOMPARE(q.id, QStringLiteral("qwen3.5-4b"));
    QCOMPARE(modelUrl(q).toString(), QStringLiteral("https://huggingface.co/ggml-org/Qwen3.5-4B-GGUF/resolve/8d43d974efc48399cb58957ad49c8b26bf5a109c/Qwen3.5-4B-Q4_K_M.gguf"));
    QCOMPARE(q.size, 3032091584LL);
    QVERIFY(modelById(QStringLiteral("coedit-large"))->nonCommercial);
    QCOMPARE(languageToolDownload().size, 251998221LL);
}
```

And in `tests/tst_ui.cpp`:

```cpp
void TstUi::setupCardListsBothDownloads()
{
    MainWindow w(false); w.show();
    w.run(QStringLiteral("setup"));
    auto *card = w.findChild<SetupCard *>();
    QVERIFY(card && card->isVisible());
    const QString text = collectText(card);
    QVERIFY(text.contains(QStringLiteral("LanguageTool 6.6")));
    QVERIFY(text.contains(QStringLiteral("Qwen3.5 4B")));
}
```

(`collectText` joins the text of every `QLabel` inside a widget.)

- [ ] **Step 2: Run** with `-R "tst_downloader|tst_ui"`. Expected: compile failure.

- [ ] **Step 3: Implement.** `Downloader` uses `QNetworkAccessManager` with `RedirectPolicy NoLessSafeRedirectPolicy` (Hugging Face redirects to its file store). It sends `Range: bytes=N-` when a `.part` file of N bytes exists, starts over when the reply is 200 instead of 206, appends to the `.part` file, hashes the whole file when done, renames it into place on a match, and deletes the `.part` file on a mismatch. A network error keeps the `.part` file. `Installer::installLanguageTool` runs `unzip` with `QProcess` after verifying the zip and reports "unzip is missing: sudo apt install unzip" if it can't start.

- [ ] **Step 4: Run** with `-R "tst_downloader|tst_ui"`. Expected: all pass.

- [ ] **Step 5: Commit** "Add verified, resumable downloads and the setup card".

---

### Task 9: llama.cpp, GPU setup and prompts

**Files:**
- Create: `cmake/FetchGlslc.cmake`, `src/llm/GpuSetup.{h,cpp}`, `src/llm/LlamaRunner.{h,cpp}`, `src/core/Generator.h`, `src/core/Prompts.{h,cpp}`
- Modify: `CMakeLists.txt` (FetchContent llama.cpp, `proofread_llm` target), `src/main.cpp` (call `GpuSetup::apply()` first)
- Test: `tests/tst_prompts.cpp`, `tests/tst_engines.cpp` (model part)

**Interfaces:**
- Consumes: `PromptFormat` (Task 8).
- Produces, `Generator.h`:
  ```cpp
  struct GenerateOptions { int maxTokens = 512; double temperature = 0.0; quint32 seed = 0; };
  class Generator {
  public:
      virtual ~Generator() = default;
      virtual bool load(const QString &modelPath, bool useGpu, QString *error) = 0;
      virtual void unload() = 0;
      virtual bool loaded() const = 0;
      virtual bool usingGpu() const = 0;
      // nullopt when cancelled or failed (then *error says why, empty when cancelled)
      virtual std::optional<QString> generate(const QString &prompt, const GenerateOptions &options,
                                              const std::atomic_bool &cancel, QString *error) = 0;
  };
  ```
- Produces, `LlamaRunner : public Generator` in `src/llm/LlamaRunner.{h,cpp}`.
- Produces, `GpuSetup.h`:
  ```cpp
  namespace GpuSetup {
  // Variables to set (an empty value means unset) for llama.cpp's Vulkan backend.
  QList<std::pair<QByteArray, QByteArray>> vulkanEnvironment(const QProcessEnvironment &env, const QString &manifestDir);
  void apply();   // vulkanEnvironment(systemEnvironment(), "/usr/share/vulkan/icd.d") through qputenv/qunsetenv
  }
  ```
- Produces, `Prompts.h`:
  ```cpp
  enum class Task { Correct, FixGrammar, Clearer, Shorter, MoreFormal, Friendlier, Paraphrase };
  QString taskLabel(Task task);    // "Fix grammar", "Clearer", "Shorter", "More formal", "Friendlier", "Paraphrase"; Correct: "Check"
  std::optional<QString> buildPrompt(PromptFormat format, Task task, const QString &text);   // nullopt if unsupported
  QString cleanOutput(const QString &raw, const QString &input);
  QStringList splitSentences(const QString &paragraph);   // concatenation equals the paragraph
  ```
- Prompt text:
  - ChatML: `"<|im_start|>system\nYou are a proofreader. Rewrite the user's text as instructed. Reply with the rewritten text only, nothing else.<|im_end|>\n<|im_start|>user\n" + instruction + " " + text + "<|im_end|>\n<|im_start|>assistant\n<think>\n\n</think>\n\n"`. Instructions: Correct and FixGrammar "Fix all spelling, grammar and punctuation errors, changing as little as possible:", Clearer "Rewrite this text so it is clearer and easier to read, keeping its meaning:", Shorter "Rewrite this text so it is shorter, keeping its meaning:", MoreFormal "Make this text more formal:", Friendlier "Make this text friendlier and warmer, keeping its meaning:", Paraphrase "Paraphrase this text:".
  - CoEdIT: `instruction + " " + text` with Correct and FixGrammar "Fix grammatical errors in this sentence:", Clearer "Rewrite to make this easier to understand:", Shorter "Make this text more concise:", MoreFormal "Write this more formally:", Paraphrase "Paraphrase this:", Friendlier unsupported.

- [ ] **Step 1: Write the failing tests** in `tests/tst_prompts.cpp`:

```cpp
void TstPrompts::chatMlTurnsThinkingOff()
{
    const auto p = buildPrompt(PromptFormat::ChatMlNoThink, Task::Correct, QStringLiteral("He go home."));
    QVERIFY(p);
    QVERIFY(p->endsWith(QStringLiteral("<|im_start|>assistant\n<think>\n\n</think>\n\n")));
    QVERIFY(p->contains(QStringLiteral("changing as little as possible: He go home.")));
}

void TstPrompts::coeditMapping()
{
    QCOMPARE(*buildPrompt(PromptFormat::CoEdit, Task::Shorter, QStringLiteral("x")), QStringLiteral("Make this text more concise: x"));
    QVERIFY(!buildPrompt(PromptFormat::CoEdit, Task::Friendlier, QStringLiteral("x")));
}

void TstPrompts::cleanOutput()
{
    const QString in = QStringLiteral("He go home.");
    QCOMPARE(::cleanOutput(QStringLiteral("<think>\nhm\n</think>\n\nHe goes home.<|im_end|>"), in), QStringLiteral("He goes home."));
    QCOMPARE(::cleanOutput(QStringLiteral("\"He goes home.\""), in), QStringLiteral("He goes home."));
    QCOMPARE(::cleanOutput(QStringLiteral("He goes home.</s>"), in), QStringLiteral("He goes home."));
}

void TstPrompts::splitSentencesKeepsText()
{
    const QString p = QStringLiteral("Dr. Smith arrived. He sat down!  Was it 3.5 hours? Yes");
    const QStringList s = splitSentences(p);
    QCOMPARE(s.join(QString()), p);
    QCOMPARE(s.size(), 4);
}

void TstPrompts::gpuEnvironmentFixesMissingDriverFile()
{
    QTemporaryDir icd;
    for (auto n : {"nvidia_icd.json", "intel_icd.json", "lvp_icd.json"}) QFile(icd.filePath(QString::fromLatin1(n))).open(QIODevice::WriteOnly);
    QProcessEnvironment env;
    env.insert(QStringLiteral("VK_ICD_FILENAMES"), QStringLiteral("/nope/intel_icd.x86_64.json"));
    const auto vars = GpuSetup::vulkanEnvironment(env, icd.path());
    const auto find = [&](const char *k) { for (auto &p : vars) if (p.first == k) return p.second; return QByteArray("<absent>"); };
    QCOMPARE(find("GGML_VK_DISABLE_HOST_VISIBLE_VIDMEM"), QByteArray("1"));
    QCOMPARE(find("VK_ICD_FILENAMES"), (icd.filePath(QStringLiteral("nvidia_icd.json")) + QLatin1Char(':') + icd.filePath(QStringLiteral("intel_icd.json"))).toLocal8Bit());
}

void TstPrompts::gpuEnvironmentLeavesWorkingSetupAlone()
{
    QTemporaryDir icd; QFile(icd.filePath(QStringLiteral("nvidia_icd.json"))).open(QIODevice::WriteOnly);
    QProcessEnvironment env;
    env.insert(QStringLiteral("VK_ICD_FILENAMES"), icd.filePath(QStringLiteral("nvidia_icd.json")));
    const auto vars = GpuSetup::vulkanEnvironment(env, icd.path());
    QCOMPARE(vars.size(), 1);                              // only the memory setting
}
```

And in `tests/tst_engines.cpp` (skips unless `PROOFREAD_MODEL` names a GGUF file; `PROOFREAD_MODEL_FORMAT=coedit` selects CoEdIT):

```cpp
void TstEngines::modelFixesKnownSentence()
{
    const QString path = qEnvironmentVariable("PROOFREAD_MODEL");
    if (path.isEmpty()) QSKIP("Set PROOFREAD_MODEL to a GGUF file");
    const auto format = qEnvironmentVariable("PROOFREAD_MODEL_FORMAT") == QLatin1String("coedit") ? PromptFormat::CoEdit : PromptFormat::ChatMlNoThink;
    LlamaRunner r; QString error;
    QVERIFY2(r.load(path, true, &error), qPrintable(error));
    std::atomic_bool cancel = false;
    const QString in = QStringLiteral("He go to the libary yesterday.");
    const auto out = r.generate(*buildPrompt(format, Task::Correct, in), {}, cancel, &error);
    QVERIFY2(out, qPrintable(error));
    const QString fixed = cleanOutput(*out, in);
    QVERIFY(fixed.contains(QStringLiteral("library")));
    QVERIFY(fixed.contains(QStringLiteral("went")));
}

void TstEngines::modelCancels()
{
    const QString path = qEnvironmentVariable("PROOFREAD_MODEL");
    if (path.isEmpty()) QSKIP("Set PROOFREAD_MODEL to a GGUF file");
    LlamaRunner r; QString error; QVERIFY(r.load(path, true, &error));
    std::atomic_bool cancel = true;
    QVERIFY(!r.generate(QStringLiteral("Write a long story."), {2000}, cancel, &error));
    QVERIFY(error.isEmpty());
}
```

- [ ] **Step 2: Run** with `-R tst_prompts`. Expected: compile failure.

- [ ] **Step 3: Write the CMake parts.** `FetchContent_Declare(llama URL <tarball> URL_HASH SHA256=<hash>)`, with `BUILD_SHARED_LIBS OFF`, `LLAMA_BUILD_COMMON OFF`, `GGML_NATIVE ON` and `GGML_VULKAN` set from `proofread_find_glslc()`. `cmake/FetchGlslc.cmake` defines `proofread_find_glslc(<out_var>)`: it returns `find_program(glslc)` when that works. Otherwise it runs `apt-get download glslc libshaderc1` into `${CMAKE_SOURCE_DIR}/.deps`, extracts each package with `dpkg-deb -x` into `.deps/root`, writes `${CMAKE_BINARY_DIR}/glslc` as a shell wrapper that sets `LD_LIBRARY_PATH` to `.deps/root/usr/lib/x86_64-linux-gnu` and runs `.deps/root/usr/bin/glslc`, and returns that wrapper. It returns an empty value (and prints "GPU support off: …") when that fails or `find_package(Vulkan)` fails. Pass the wrapper as `Vulkan_GLSLC_EXECUTABLE`. The `proofread_llm` target holds `GpuSetup` and `LlamaRunner` and links `llama`. Option `PROOFREAD_GPU` (default ON) can force the CPU build. During development, `-DFETCHCONTENT_SOURCE_DIR_LLAMA=/tmp/claude-1000/s/329977914552/scratchpad/src/llama.cpp-b13710` reuses the scratch copy.

- [ ] **Step 4: Implement `GpuSetup`, `Prompts` and `LlamaRunner`.** `splitSentences` ends a sentence after `.`, `!` or `?` (plus any closing quotes or brackets) when whitespace and then an upper-case letter, a digit or an opening quote follow, except after "Dr.", "Mr.", "Mrs.", "Ms.", "Prof.", "St.", "vs.", "etc.", "e.g." and "i.e."; each piece keeps its trailing whitespace. `vulkanEnvironment` always returns `GGML_VK_DISABLE_HOST_VISIBLE_VIDMEM=1`. For each of `VK_ICD_FILENAMES` and `VK_DRIVER_FILES` that is set and lists a file that doesn't exist, it returns the existing manifests in `manifestDir`, joined with `:`, with names starting `lvp` left out and `nvidia_icd.json` first, or an empty value to unset the variable when there are none. `LlamaRunner` follows `examples/simple/simple.cpp` of b13710 (the `llama_batch_ext` and `llama_process` API, the encoder step and decoder start token for T5). It calls `llama_backend_init()` once. When `useGpu` is set, it gives `llama_model_params.devices` only the devices of type `GGML_BACKEND_DEVICE_TYPE_GPU`, which excludes the integrated GPU, and sets `n_gpu_layers = 999`. Without a GPU, or when `useGpu` is false, it passes an empty device list and sets `op_offload = false`. It uses `n_ctx = 4096`, calls `llama_memory_clear` before each request, samples greedily at temperature 0 or with `temp` and `dist(seed)` otherwise, stops at end of generation or `maxTokens`, and wires `cancel` into `llama_set_abort_callback`. Silence llama.cpp's log with `llama_log_set` unless `PROOFREAD_DEBUG` is set.

- [ ] **Step 5: Run** with `-R "tst_prompts|tst_engines"`, then again with `PROOFREAD_MODEL=/tmp/claude-1000/s/329977914552/scratchpad/models/Qwen3.5-4B-Q4_K_M.gguf`, and a third time with the CoEdIT file and `PROOFREAD_MODEL_FORMAT=coedit`. Expected: everything passes. The Qwen run loads in under 10 s on the RTX 3060.

- [ ] **Step 6: Commit** "Run Hugging Face models in-process with llama.cpp".

---

### Task 10: Model service and Check deeper

**Files:**
- Create: `src/core/ModelService.{h,cpp}`, `src/core/DeepCheck.{h,cpp}`
- Modify: `src/views/MainWindow.{h,cpp}`, `src/views/StatusBar.cpp`
- Test: `tests/tst_model.cpp`, `tests/tst_ui.cpp`

**Interfaces:**
- Consumes: `Generator`, `Task`, `buildPrompt`, `cleanOutput`, `splitSentences`, `PromptFormat`, `DocumentChecker::setModelIssues`, `wordDiff`, `changedWordRatio`, `markdownCodeBlocks`.
- Produces, `ModelService.h`:
  ```cpp
  class ModelService : public QObject {
      Q_OBJECT
  public:
      enum class State { NoModel, Idle, Loading, Busy, Failed };
      Q_ENUM(State)
      explicit ModelService(std::unique_ptr<Generator> generator, QObject *parent = nullptr);
      ~ModelService() override;                        // cancels, unloads, joins the thread
      void setModel(const QString &path, PromptFormat format);   // empty path: NoModel
      PromptFormat format() const;
      bool supports(Task task) const;                  // buildPrompt(format, task, "x") has a value
      void setUseGpu(bool on);                         // takes effect at the next load
      void setUnloadAfter(int minutes);
      quint64 request(Task task, const QString &text, double temperature = 0.0);
      void cancel(quint64 id);
      void cancelAll();
      State state() const;
      bool usingGpu() const;
  Q_SIGNALS:
      void stateChanged(ModelService::State state);
      void finished(quint64 id, const QString &output);   // already cleaned
      void failed(quint64 id, const QString &error);
  };
  ```
  With the CoEdIT format, `Task::Correct` splits the text with `splitSentences`, runs one prompt per sentence, and rejoins the outputs, keeping each sentence's original trailing whitespace. `maxTokens` is twice the input's word count plus 64, capped at 1024. The idle unload is one single-shot timer started when the queue empties.
- Produces, `DeepCheck.h`:
  ```cpp
  QList<Issue> modelIssues(const QString &original, const QString &corrected);   // empty when changedWordRatio > 0.5
  class DeepCheck : public QObject {
      Q_OBJECT
  public:
      DeepCheck(QTextDocument *document, DocumentChecker *checker, ModelService *model, QObject *parent = nullptr);
      void start(int caretBlock);    // caret block to the end, then the start to the caret
      void cancel();
      bool running() const;
  Q_SIGNALS:
      void progress(int done, int total);
      void finishedAll(bool cancelled);
  };
  ```
  Model issues have `engine = Model`, `group = Correctness`, `ruleId = "model.correction"`, `title = "Suggested by the model"`, and a message of `Change “X” to “Y”`, `Remove “X”` or `Add “Y”`. Results are cached by format and paragraph text. Empty paragraphs and Markdown code blocks are skipped.
- Produces, `MainWindow`: the "Check deeper" title-bar button (disabled with the tooltip "Download a model in Settings first" when no model is installed, and labelled "Stop" while running), and `run("deep")` with a test hook `MainWindow::setGeneratorForTests(std::unique_ptr<Generator>)`. The status bar shows "Model loading", "Checking N of M paragraphs", "Model idle (GPU)" or "Model idle (CPU)".

- [ ] **Step 1: Write the failing tests** in `tests/tst_model.cpp`, with a fake generator:

```cpp
// Replaces "teh" with "the" and "go" with "went"; records prompts; can be slow.
class FakeGenerator : public Generator {
public:
    QStringList prompts; int delayMs = 0; bool isLoaded = false; int loads = 0;
    bool load(const QString &, bool, QString *) override { isLoaded = true; ++loads; return true; }
    void unload() override { isLoaded = false; }
    bool loaded() const override { return isLoaded; }
    bool usingGpu() const override { return false; }
    std::optional<QString> generate(const QString &p, const GenerateOptions &, const std::atomic_bool &cancel, QString *) override {
        prompts << p;
        for (int i = 0; i < delayMs / 10; ++i) { if (cancel) return std::nullopt; QThread::msleep(10); }
        const QString input = p.section(QStringLiteral(": "), -1).section(QStringLiteral("<|im_end|>"), 0, 0);
        return QString(input).replace(QStringLiteral("teh"), QStringLiteral("the")).replace(QStringLiteral(" go "), QStringLiteral(" went "));
    }
};

void TstModel::requestFinishes()
{
    auto gen = std::make_unique<FakeGenerator>();
    ModelService m(std::move(gen)); m.setModel(QStringLiteral("/fake.gguf"), PromptFormat::ChatMlNoThink);
    QSignalSpy done(&m, &ModelService::finished);
    const quint64 id = m.request(Task::Correct, QStringLiteral("I saw teh cat."));
    QVERIFY(done.wait(5000));
    QCOMPARE(done.at(0).at(0).toULongLong(), id);
    QCOMPARE(done.at(0).at(1).toString(), QStringLiteral("I saw the cat."));
}

void TstModel::coeditCorrectsSentenceBySentence()
{
    auto gen = std::make_unique<FakeGenerator>(); auto *raw = gen.get();
    ModelService m(std::move(gen)); m.setModel(QStringLiteral("/fake.gguf"), PromptFormat::CoEdit);
    QSignalSpy done(&m, &ModelService::finished);
    m.request(Task::Correct, QStringLiteral("I saw teh cat. We go home."));
    QVERIFY(done.wait(5000));
    QCOMPARE(raw->prompts.size(), 2);
    QVERIFY(!m.supports(Task::Friendlier));
}

void TstModel::cancelStopsWork()
{
    auto gen = std::make_unique<FakeGenerator>(); gen->delayMs = 3000;
    ModelService m(std::move(gen)); m.setModel(QStringLiteral("/fake.gguf"), PromptFormat::ChatMlNoThink);
    QSignalSpy done(&m, &ModelService::finished);
    const quint64 id = m.request(Task::Correct, QStringLiteral("teh"));
    QTest::qWait(100); m.cancel(id);
    QTRY_COMPARE_WITH_TIMEOUT(m.state(), ModelService::State::Idle, 2000);
    QCOMPARE(done.count(), 0);
}

void TstModel::unloadsWhenIdle()
{
    auto gen = std::make_unique<FakeGenerator>(); auto *raw = gen.get();
    ModelService m(std::move(gen)); m.setModel(QStringLiteral("/fake.gguf"), PromptFormat::ChatMlNoThink);
    m.setUnloadAfter(0);                                  // 0 = immediately, for tests
    QSignalSpy done(&m, &ModelService::finished);
    m.request(Task::Correct, QStringLiteral("teh"));
    QVERIFY(done.wait(5000));
    QTRY_VERIFY(!raw->loaded());
}

void TstModel::modelIssuesFromDiff()
{
    const auto issues = modelIssues(QStringLiteral("We go home tomorow."), QStringLiteral("We went home tomorrow."));
    QCOMPARE(issues.size(), 2);
    QCOMPARE(issues[0].message, QStringLiteral("Change “go” to “went”"));
    QVERIFY(modelIssues(QStringLiteral("a b c d"), QStringLiteral("w x y z")).isEmpty());   // a rewrite, not a correction
}

void TstModel::deepCheckAddsModelIssuesAndSkipsCode()
{
    QTextDocument doc(QStringLiteral("We go home.\n```\nwe go\n```\nI saw teh cat."));
    DocumentChecker checker(&doc);
    CheckContext ctx; ctx.markdown = true; checker.setContext(ctx);
    ModelService m(std::make_unique<FakeGenerator>()); m.setModel(QStringLiteral("/fake.gguf"), PromptFormat::ChatMlNoThink);
    DeepCheck deep(&doc, &checker, &m);
    QSignalSpy done(&deep, &DeepCheck::finishedAll);
    deep.start(0);
    QVERIFY(done.wait(5000));
    const auto issues = checker.issues();
    QCOMPARE(issues.size(), 2);
    QVERIFY(std::all_of(issues.begin(), issues.end(), [](const TrackedIssue &t) { return t.issue.engine == Engine::Model; }));
}
```

`setUnloadAfter(0)` means "unload as soon as the queue is empty", and the settings only offer 1, 5 and 15.

And in `tests/tst_ui.cpp`:

```cpp
void TstUi::checkDeeperShowsModelCards()
{
    MainWindow w(false);
    w.setGeneratorForTests(std::make_unique<FakeGenerator>());
    w.show();
    w.run(QStringLiteral("type:We go home."));
    w.run(QStringLiteral("deep"));
    QTRY_VERIFY_WITH_TIMEOUT(w.panel()->count(Group::Correctness) >= 1, 5000);
}
```

(Move `FakeGenerator` into `tests/FakeGenerator.h` so both tests share it.)

- [ ] **Step 2: Run** with `-R "tst_model|tst_ui"`. Expected: compile failure.

- [ ] **Step 3: Implement** `ModelService` (a worker `QObject` moved to a `QThread` that owns the generator; requests go through queued calls; cancellation sets the request's `std::atomic_bool`), `DeepCheck`, and the button, status text and test hook in `MainWindow`. In a persistent window, the service gets a `LlamaRunner` and the installed model from `Settings::modelId()`.

- [ ] **Step 4: Run** with `-R "tst_model|tst_ui"`. Expected: all pass.

- [ ] **Step 5: Commit** "Add Check deeper with the model service".

---

### Task 11: Rewrite

**Files:**
- Create: `src/views/RewritePopup.{h,cpp}`
- Modify: `src/views/EditorView.{h,cpp}`, `src/views/MainWindow.{h,cpp}`
- Test: `tests/tst_ui.cpp`

**Interfaces:**
- Consumes: `ModelService::request/supports/cancel`, `Task`, `taskLabel`, `wordDiff`.
- Produces, `RewritePopup.h`:
  ```cpp
  class RewritePopup : public QWidget {
      Q_OBJECT
  public:
      RewritePopup(ModelService *model, QWidget *window);
      void openFor(const QString &text, const QRect &selectionRect);   // window coordinates
      void choose(Task task);
      void tryAgain();                                                  // temperature 0.7, new seed
      QString result() const;
  Q_SIGNALS:
      void replaceRequested(const QString &text);
      void closed();
  };
  ```
- Produces, `EditorView`: `Q_SIGNAL void rewriteRequested();` emitted by Ctrl+R, by the right-click menu item "Rewrite…", and by a small "Rewrite" button shown just below the end of a selection of two words or more. `QRect selectionRect() const;` returns the selection's bounding rectangle in window coordinates.
- Produces, `MainWindow::run()` actions `select:all` and `rewrite:<fix|clearer|shorter|formal|friendlier|paraphrase>`, plus `replace` to press Replace.

- [ ] **Step 1: Write the failing tests** in `tests/tst_ui.cpp`:

```cpp
void TstUi::rewriteReplacesSelection()
{
    MainWindow w(false); w.setGeneratorForTests(std::make_unique<FakeGenerator>()); w.show();
    w.run(QStringLiteral("type:I saw teh cat."));
    w.run(QStringLiteral("select:all"));
    w.run(QStringLiteral("rewrite:fix"));
    auto *popup = w.findChild<RewritePopup *>();
    QVERIFY(popup && popup->isVisible());
    QTRY_COMPARE_WITH_TIMEOUT(popup->result(), QStringLiteral("I saw the cat."), 5000);
    w.run(QStringLiteral("replace"));
    QCOMPARE(w.editor()->toPlainText(), QStringLiteral("I saw the cat."));
    w.editor()->undo();
    QCOMPARE(w.editor()->toPlainText(), QStringLiteral("I saw teh cat."));
}

void TstUi::rewriteButtonFollowsSelection()
{
    MainWindow w(false); w.show();
    w.run(QStringLiteral("type:Two words here."));
    w.run(QStringLiteral("select:all"));
    auto *button = w.editor()->findChild<QWidget *>(QStringLiteral("rewriteButton"));
    QVERIFY(button && button->isVisible());
    QTextCursor c = w.editor()->textCursor(); c.clearSelection(); w.editor()->setTextCursor(c);
    QVERIFY(!button->isVisible());
}

void TstUi::cancelLeavesTextAlone()
{
    MainWindow w(false); w.setGeneratorForTests(std::make_unique<FakeGenerator>()); w.show();
    w.run(QStringLiteral("type:I saw teh cat."));
    w.run(QStringLiteral("select:all"));
    w.run(QStringLiteral("rewrite:shorter"));
    QTest::keyClick(w.findChild<RewritePopup *>(), Qt::Key_Escape);
    QCOMPARE(w.editor()->toPlainText(), QStringLiteral("I saw teh cat."));
}
```

- [ ] **Step 2: Run** with `-R tst_ui`. Expected: compile failure.

- [ ] **Step 3: Implement.** The popup is a `Theme::polishPopup` card placed below the selection, or above it when there's no room. It first lists the six options, with any the model doesn't support greyed out and the tooltip "Not available with CoEdIT: choose Qwen3.5 4B in Settings". While the model works it shows a short "Rewriting…" line. It then shows the original and the rewrite, the rewrite's changed words highlighted from `wordDiff`, and the Replace, Try again and Cancel buttons. Esc cancels the request and closes the popup. Replace edits the selection in one undo step. A selection edited while the popup is open closes the popup.

- [ ] **Step 4: Run** with `-R tst_ui`. Expected: all pass.

- [ ] **Step 5: Commit** "Add rewriting of selected text".

---

### Task 12: Settings, files and drafts

**Files:**
- Create: `src/views/SettingsSheet.{h,cpp}`, `src/core/TextFile.{h,cpp}`, `src/core/DraftStore.{h,cpp}`
- Modify: `src/views/MainWindow.{h,cpp}`, `src/main.cpp`
- Test: `tests/tst_files.cpp`, `tests/tst_ui.cpp`

**Interfaces:**
- Consumes: `Settings`, `Installer`, `PersonalDictionary`, `ModelService`, `modelCatalog()`, `Theme::setScheme`, `SingleInstance`, `Sheet`.
- Produces, `TextFile.h`: `std::optional<QString> readTextFile(const QString &path, QString *error);` (UTF-8, drops a BOM, refuses files with NUL bytes and files over 20 MB with a message) and `bool writeTextFile(const QString &path, const QString &text, QString *error);` (`QSaveFile`, UTF-8, keeps the file's permissions).
- Produces, `DraftStore.h`:
  ```cpp
  class DraftStore {
  public:
      explicit DraftStore(QString dir);
      void save(const QString &filePath, const QString &text);           // filePath empty for untitled
      std::optional<std::pair<QString, QString>> load() const;           // {filePath, text}
      void clear();
  };
  ```
  It writes `draft.json` with `QSaveFile`.
- Produces, `SettingsSheet : public Sheet`, built with `SettingsSheet(QWidget *window, Settings *settings, Installer *installer, PersonalDictionary *dictionary)`. It has the rows listed in the spec's Settings section, with `SegmentedControl`s named `variant` (US, UK), `theme` (Dark, Light, Match system), `device` (Graphics card, Processor) and `unload` (1, 5, 15 minutes), switches for the five style rules, one row per catalog model (Download, progress, Delete, licence, a "Non-commercial" tag for CoEdIT), and editable lists for the dictionary and the disabled rules.
- Produces, `MainWindow`: `bool openFile(const QString &path); bool save(); bool saveAs(const QString &path); void newDocument(); bool maybeClose();` and the title "Name.md •" when modified, "Untitled" for a new document, set both as the window title and in the title bar. The `.md` and `.markdown` suffixes turn on Markdown checking. `run()` gains `open:PATH`, `settings` and `new`. Drag and drop opens a dropped file. `main.cpp` opens the positional file, and a second launch sends `{"file": path, "token": …}` to the running instance, which opens it after `maybeClose()`.

- [ ] **Step 1: Write the failing tests** in `tests/tst_files.cpp`:

```cpp
void TstFiles::readStripsBomAndRefusesBinary()
{
    QTemporaryDir dir;
    const QString a = dir.filePath(QStringLiteral("a.txt"));
    { QFile f(a); f.open(QIODevice::WriteOnly); f.write("\xEF\xBB\xBFHéllo"); }
    QString error;
    QCOMPARE(*readTextFile(a, &error), QStringLiteral("Héllo"));
    const QString b = dir.filePath(QStringLiteral("b.bin"));
    { QFile f(b); f.open(QIODevice::WriteOnly); f.write(QByteArray("ab\0cd", 5)); }
    QVERIFY(!readTextFile(b, &error));
    QVERIFY(!error.isEmpty());
}

void TstFiles::writeIsAtomicAndKeepsPermissions()
{
    QTemporaryDir dir; const QString p = dir.filePath(QStringLiteral("n.md"));
    QString error;
    QVERIFY(writeTextFile(p, QStringLiteral("one"), &error));
    QFile::setPermissions(p, QFile::ReadOwner | QFile::WriteOwner);
    QVERIFY(writeTextFile(p, QStringLiteral("two"), &error));
    QCOMPARE(*readTextFile(p, &error), QStringLiteral("two"));
    QVERIFY(!(QFile::permissions(p) & (QFile::ReadGroup | QFile::ReadOther)));
}

void TstFiles::draftRoundTrip()
{
    QTemporaryDir dir;
    DraftStore s(dir.path());
    QVERIFY(!s.load());
    s.save(QString(), QStringLiteral("unsaved words"));
    const auto d = DraftStore(dir.path()).load();
    QVERIFY(d);
    QCOMPARE(d->first, QString());
    QCOMPARE(d->second, QStringLiteral("unsaved words"));
    s.clear();
    QVERIFY(!s.load());
}
```

And in `tests/tst_ui.cpp`:

```cpp
void TstUi::openSaveAndTitle()
{
    QTemporaryDir dir; const QString p = dir.filePath(QStringLiteral("Essay.md"));
    QString error; writeTextFile(p, QStringLiteral("# Title\n\nSome text."), &error);
    MainWindow w(false); w.show();
    QVERIFY(w.openFile(p));
    QVERIFY(w.checker()->context().markdown);
    QVERIFY(w.windowTitle().startsWith(QStringLiteral("Essay.md")));
    w.run(QStringLiteral("type: More."));
    QVERIFY(w.windowTitle().contains(QStringLiteral("•")));
    QVERIFY(w.save());
    QVERIFY(!w.windowTitle().contains(QStringLiteral("•")));
    QVERIFY(readTextFile(p, &error)->endsWith(QStringLiteral(" More.")));
}

void TstUi::settingsChangeVariantAndTheme()
{
    QSettings(QStringLiteral("Proofread"), QStringLiteral("Proofread")).clear();
    MainWindow w(true); w.show();
    w.run(QStringLiteral("settings"));
    auto *sheet = w.findChild<SettingsSheet *>();
    QVERIFY(sheet);
    sheet->findChild<SegmentedControl *>(QStringLiteral("variant"))->setCurrent(1);
    QTRY_COMPARE(w.checker()->context().language, QStringLiteral("en-GB"));
    sheet->findChild<SegmentedControl *>(QStringLiteral("theme"))->setCurrent(1);
    QTRY_VERIFY(Theme::isLight());
}

void TstUi::draftRestoredAfterRestart()
{
    QSettings(QStringLiteral("Proofread"), QStringLiteral("Proofread")).clear();
    {
        MainWindow w(true); w.show();
        w.run(QStringLiteral("type:Words I never saved."));
        QTest::qWait(1500);                                  // draft backup is debounced by 1 s
    }
    MainWindow again(true); again.show();
    QCOMPARE(again.editor()->toPlainText(), QStringLiteral("Words I never saved."));
}
```

(A persistent window in tests writes under `build/test-home/`, and it doesn't start LanguageTool or the model there because neither is installed. `TstUi::init()` clears `QSettings("Proofread", "Proofread")` and removes `AppPaths::draftsDir()` before every test.)

- [ ] **Step 2: Run** with `-R "tst_files|tst_ui"`. Expected: compile failure.

- [ ] **Step 3: Implement.** A persistent window saves a draft one second after the last edit (single-shot), clears it after a successful save or an explicit discard, and on start restores the draft before opening any file argument. The menu has New, Open…, Open Recent (from `Settings::recentFiles()`), Save, Save As…, Settings…, About and Quit, with the standard shortcuts (Ctrl+N, Ctrl+O, Ctrl+S, Ctrl+Shift+S, Ctrl+, , Ctrl+Q). The close and New paths call `maybeClose()`, which asks "Save changes to Name?" with Save, Discard and Cancel. Settings changes apply at once: the variant, style options and disabled rules through `DocumentChecker::setContext`, the theme through `Theme::setScheme`, the model, device and unload time through `ModelService`, and dictionary edits through `setDictionary`.

- [ ] **Step 4: Run** the whole suite with `ctest --test-dir build --output-on-failure`. Expected: all pass.

- [ ] **Step 5: Commit** "Add settings, file handling and draft backups".

---

### Task 13: Install, README and final checks

**Files:**
- Create: `install.sh`, `uninstall.sh`, `README.md`, `docs/screenshots/*.png`
- Modify: `CMakeLists.txt` (install rules, smoke tests)

**Interfaces:**
- Consumes: everything above.

- [ ] **Step 1: Add the smoke tests** for each main state: `empty`, `suggestions`, `light`, `setup`, `settings`, `rewrite` (with the fake generator enabled by `PROOFREAD_FAKE_MODEL=1`, which `main.cpp` honours only together with `--screenshot`), and `deep`.

- [ ] **Step 2: Write `install.sh` and `uninstall.sh`** after Calculator's. `install.sh` checks for `cmake` and `cargo` and names the packages to install (`sudo apt install cmake ninja-build g++ qt6-base-dev libkf6windowsystem-dev unzip`, Rust from rustup.rs). It builds into `build-release`, runs the tests with `--test`, closes a running copy with `proofread --quit`, installs to `~/.local` (binary, desktop file, icons), and with `--desktop-icon` adds the launcher. `uninstall.sh` removes those files, and with `--purge` also removes `~/.local/share/Proofread` and `~/.config/Proofread`.

- [ ] **Step 3: Install and try it by hand.** Run `./install.sh --test`. Launch `proofread`, download LanguageTool and Qwen from the setup card, open `tests/fixtures/sample.txt`, and check that cards appear from all three rule engines, that Check deeper adds model cards within a few seconds on the GPU, that a rewrite works, and that after 5 idle minutes `nvidia-smi` no longer lists the process.

- [ ] **Step 4: Take the README screenshots** with `--screenshot` (`window.png`, `suggestions.png`, `rewrite.png`, `settings.png`, `light.png`) into `docs/screenshots/`.

- [ ] **Step 5: Write `README.md`** in the suite's voice (see Calculator's and Text's READMEs). Cover what the app does; the three rule engines and the model and what each one catches; the two models with their sizes and licences (CoEdIT non-commercial); privacy (nothing leaves the computer except the downloads); the GPU notes (the app fixes a `VK_ICD_FILENAMES` that names missing files, for its own process only); installing and uninstalling; keyboard shortcuts; where files live; the project layout; and development (building with tests, the `PROOFREAD_LT_DIR` and `PROOFREAD_MODEL` variables for the integration tests).

- [ ] **Step 6: Run everything once more.** `ctest --test-dir build --output-on-failure` and the integration tests with both environment variables set. Expected: all pass.

- [ ] **Step 7: Commit and push** "Add install scripts, README and screenshots", then `git push`.
