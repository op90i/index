<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#0f0f0f">
<title>Essay Helper</title>

<style>
:root {
  --bg: #0f0f0f;
  --surface: #212121;
  --surface-2: #2d2d2d;
  --surface-3: #3a3a3a;
  --text: #f1f1f1;
  --muted: #aaaaaa;
  --accent: #ff0033;
  --primary-bg: #f1f1f1;
  --primary-text: #0f0f0f;
  --border: rgba(255,255,255,.1);
  --good: #3ea6ff;
  --nav-bg: rgba(40,40,40,.92);
}
:root[data-theme="light"] {
  --bg: #ffffff;
  --surface: #f2f2f2;
  --surface-2: #e8e8e8;
  --surface-3: #d9d9d9;
  --text: #0f0f0f;
  --muted: #606060;
  --primary-bg: #0f0f0f;
  --primary-text: #ffffff;
  --border: rgba(0,0,0,.12);
  --good: #065fd4;
  --nav-bg: rgba(235,235,235,.94);
}

* { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

html, body { margin: 0; }
body {
  background: var(--bg);
  color: var(--text);
  font-family: Roboto, "Segoe UI", system-ui, -apple-system, Arial, sans-serif;
  line-height: 1.45;
  padding-bottom: 110px;
}

.wrap { max-width: 760px; margin: 0 auto; padding: 0 14px; }

/* ---------- TOP BAR ---------- */
.topbar {
  position: sticky; top: 0; z-index: 20;
  background: var(--bg);
  padding-top: env(safe-area-inset-top);
}
.topbar-row {
  display: flex; align-items: center; justify-content: space-between;
  height: 56px;
}
.logo { display: flex; align-items: center; gap: 8px; font-weight: 700; font-size: 20px; letter-spacing: -.5px; }
.logo-mark {
  width: 30px; height: 22px; border-radius: 6px; background: var(--accent);
  display: grid; place-items: center;
}
.logo-mark svg { width: 13px; height: 13px; fill: #fff; }
.icon-btn {
  width: 40px; height: 40px; border: 0; border-radius: 50%;
  background: transparent; color: var(--text); cursor: pointer;
  display: grid; place-items: center; margin-left: 2px;
}
.icon-btn:hover { background: var(--surface-2); }
.icon-btn svg { width: 22px; height: 22px; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }

/* ---------- CHIPS ---------- */
.chips {
  display: flex; gap: 8px; overflow-x: auto; padding: 4px 0 12px;
  scrollbar-width: none;
}
.chips::-webkit-scrollbar { display: none; }
.chip {
  flex: 0 0 auto; border: 0; cursor: pointer;
  background: var(--surface); color: var(--text);
  padding: 8px 14px; border-radius: 10px;
  font-size: 14px; font-weight: 500; font-family: inherit;
}
.chip:hover { background: var(--surface-2); }
.chip.active { background: var(--primary-bg); color: var(--primary-text); }

/* ---------- CARDS ---------- */
.card {
  background: var(--surface);
  border-radius: 16px;
  padding: 14px;
  margin-bottom: 12px;
}
.card h2 { margin: 0 0 6px; font-size: 18px; }
.card h3 { margin: 14px 0 4px; font-size: 15px; }
.card p, .card li { color: var(--muted); font-size: 14px; margin: 4px 0; }
.card ul { padding-left: 20px; margin: 4px 0; }
.card-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 8px; }
.card-title { font-weight: 600; font-size: 15px; }
.sub { color: var(--muted); font-size: 12.5px; }

.view { display: none; }
.view.active { display: block; }

/* ---------- EDITOR ---------- */
.editor-box {
  position: relative;
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 12px;
  overflow: hidden;
}
.editor-box:focus-within { border-color: var(--good); }
.backdrop, #essay {
  margin: 0; padding: 14px;
  font-family: inherit; font-size: 16px; line-height: 1.6;
  letter-spacing: normal; word-spacing: normal;
  white-space: pre-wrap; word-wrap: break-word; overflow-wrap: break-word;
  border: 0; width: 100%;
}
.backdrop {
  position: absolute; inset: 0;
  color: transparent; pointer-events: none; overflow: hidden;
}
.backdrop .err {
  text-decoration: underline wavy #ff4e45;
  text-decoration-thickness: 1.5px;
  text-underline-offset: 4px;
}
#essay {
  position: relative; display: block;
  min-height: 260px; resize: none; overflow: hidden;
  background: transparent; color: var(--text); outline: none;
}
#essay::placeholder { color: var(--muted); }

/* stats */
.stats { display: flex; gap: 8px; flex-wrap: wrap; margin: 12px 0 4px; }
.stat {
  background: var(--surface-2); border-radius: 999px;
  padding: 5px 12px; font-size: 12.5px; color: var(--muted);
}
.stat b { color: var(--text); font-weight: 600; margin-right: 3px; }

/* score */
.score-row { display: flex; align-items: center; justify-content: space-between; margin: 12px 0 6px; }
.score-num { font-size: 22px; font-weight: 700; }
.score-num small { font-size: 13px; color: var(--muted); font-weight: 400; }
.bar { height: 6px; background: var(--surface-3); border-radius: 999px; overflow: hidden; }
.bar-fill { height: 100%; width: 0; background: var(--good); border-radius: 999px; transition: width .35s ease, background .35s; }

/* ---------- BUTTONS ---------- */
.btn-row { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
.btn {
  border: 0; cursor: pointer; font-family: inherit;
  padding: 10px 18px; border-radius: 999px;
  font-size: 14px; font-weight: 600;
  background: var(--surface-2); color: var(--text);
  display: inline-flex; align-items: center; gap: 6px;
}
.btn:hover { background: var(--surface-3); }
.btn.primary { background: var(--primary-bg); color: var(--primary-text); }
.btn.primary:hover { opacity: .88; }
.btn.danger { color: #ff6b6b; }
.btn svg { width: 17px; height: 17px; fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }

/* ---------- CHOICES ---------- */
#choicesPanel { display: none; border: 1px solid var(--good); }
.orig {
  background: var(--bg); border-radius: 10px; padding: 10px 12px;
  font-size: 14.5px; margin: 8px 0 10px; color: var(--muted);
}
.orig b { color: var(--text); display: block; font-size: 12px; text-transform: uppercase; letter-spacing: .5px; margin-bottom: 2px; }
.choiceBox {
  background: var(--surface-2); border-radius: 12px;
  padding: 11px 13px; margin: 8px 0; cursor: pointer; font-size: 15px;
  border: 1px solid transparent;
}
.choiceBox:hover { background: var(--surface-3); border-color: var(--good); }
.choiceBox .tag { display: block; font-size: 11.5px; color: var(--good); font-weight: 600; margin-bottom: 2px; text-transform: uppercase; letter-spacing: .4px; }

/* ---------- INPUTS ---------- */
input[type=text] {
  width: 100%; background: var(--bg); color: var(--text);
  border: 1px solid var(--border); border-radius: 10px;
  padding: 11px 12px; font-size: 15px; font-family: inherit; outline: none;
}
input[type=text]:focus { border-color: var(--good); }
.field-row { display: flex; gap: 8px; }
.field-row > * { flex: 1; }
.field-row .btn { flex: 0 0 auto; }

.list-item {
  display: flex; align-items: center; justify-content: space-between; gap: 10px;
  padding: 10px 2px; border-bottom: 1px solid var(--border); font-size: 14.5px;
}
.list-item:last-child { border-bottom: 0; }
.list-item .arrow { color: var(--muted); margin: 0 6px; }
.list-item .acts { display: flex; gap: 6px; flex: 0 0 auto; }
.mini {
  border: 0; cursor: pointer; font-family: inherit; font-size: 13px; font-weight: 600;
  padding: 6px 12px; border-radius: 999px; background: var(--surface-2); color: var(--text);
}
.mini:hover { background: var(--surface-3); }
.empty { color: var(--muted); font-size: 14px; padding: 8px 0; }

/* ---------- BOTTOM NAV ---------- */
.bottom-nav {
  position: fixed; left: 50%; transform: translateX(-50%);
  bottom: calc(14px + env(safe-area-inset-bottom));
  z-index: 30;
  display: flex; gap: 4px; padding: 6px;
  background: var(--nav-bg);
  backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
  border: 1px solid var(--border);
  border-radius: 999px;
  box-shadow: 0 6px 24px rgba(0,0,0,.35);
}
.nav-btn {
  width: 56px; height: 44px; border: 0; border-radius: 999px;
  background: transparent; color: var(--muted); cursor: pointer;
  display: grid; place-items: center;
}
.nav-btn svg { width: 23px; height: 23px; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
.nav-btn.active { background: var(--surface-3); color: var(--text); }
.nav-btn:hover { color: var(--text); }

footer { text-align: center; color: var(--muted); font-size: 12px; margin: 18px 0 0; }

/* toast */
#toast {
  position: fixed; left: 50%; bottom: 90px; transform: translate(-50%, 20px);
  background: var(--primary-bg); color: var(--primary-text);
  padding: 10px 18px; border-radius: 10px; font-size: 14px; font-weight: 500;
  opacity: 0; pointer-events: none; transition: .25s; z-index: 40;
}
#toast.show { opacity: 1; transform: translate(-50%, 0); }

/* ---------- PRINT ---------- */
#printArea { display: none; }
@media print {
  body > *:not(#printArea) { display: none !important; }
  #printArea {
    display: block; color: #000; background: #fff;
    font: 12pt/1.7 Georgia, "Times New Roman", serif; white-space: pre-wrap;
  }
}
</style>
</head>

<body>

<header class="topbar">
  <div class="wrap">
    <div class="topbar-row">
      <div class="logo">
        <div class="logo-mark">
          <svg viewBox="0 0 24 24"><path d="M3 17.25V21h3.75L17.8 9.94l-3.75-3.75L3 17.25zM20.7 7.04a1 1 0 0 0 0-1.41l-2.34-2.34a1 1 0 0 0-1.41 0l-1.83 1.83 3.75 3.75 1.83-1.83z"/></svg>
        </div>
        Essay Helper
      </div>
      <div>
        <button class="icon-btn" onclick="toggleTheme()" title="Dark / Light" aria-label="Toggle theme">
          <svg viewBox="0 0 24 24"><path d="M21 12.8A9 9 0 1 1 11.2 3a7 7 0 0 0 9.8 9.8z"/></svg>
        </button>
        <button class="icon-btn" onclick="openWebsite()" title="My Website" aria-label="My Website">
          <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3a14 14 0 0 1 0 18M12 3a14 14 0 0 0 0 18"/></svg>
        </button>
      </div>
    </div>
    <nav class="chips" id="chips">
      <button class="chip active" data-view="write" onclick="showView('write')">Write</button>
      <button class="chip" data-view="structure" onclick="showView('structure')">Structure</button>
      <button class="chip" data-view="intro" onclick="showView('intro')">Intro</button>
      <button class="chip" data-view="dictionary" onclick="showView('dictionary')">Dictionary</button>
      <button class="chip" data-view="saved" onclick="showView('saved')">Saved</button>
    </nav>
  </div>
</header>

<main class="wrap">

  <!-- WRITE -->
  <section class="view active" id="view-write">
    <div class="card">
      <div class="editor-box">
        <div class="backdrop" id="backdrop" aria-hidden="true"></div>
        <textarea id="essay" placeholder="Start writing your essay here…" spellcheck="false"></textarea>
      </div>

      <div class="stats" id="stats"></div>

      <div class="score-row">
        <div class="card-title">Essay score</div>
        <div class="score-num" id="scoreNum">0<small>/100</small></div>
      </div>
      <div class="bar"><div class="bar-fill" id="scoreFill"></div></div>
      <div class="sub" id="scoreNote" style="margin-top:6px"></div>

      <div class="btn-row">
        <button class="btn primary" onclick="superSmart()">
          <svg viewBox="0 0 24 24"><path d="M12 3l1.8 5.2L19 10l-5.2 1.8L12 17l-1.8-5.2L5 10l5.2-1.8z"/></svg>
          Super Smart
        </button>
        <button class="btn" onclick="undo()">Undo</button>
        <button class="btn" onclick="exportPDF()">Export PDF</button>
        <button class="btn danger" onclick="clearText()">Clear</button>
      </div>
    </div>

    <div class="card" id="choicesPanel"></div>
  </section>

  <!-- STRUCTURE -->
  <section class="view" id="view-structure">
    <div class="card">
      <h2>Essay structure</h2>
      <p>A clear essay has three parts.</p>
      <h3>1. Introduction</h3>
      <ul><li>Hook the reader</li><li>Give a little background</li><li>State your main idea (thesis)</li></ul>
      <h3>2. Body</h3>
      <ul><li>One idea per paragraph</li><li>Start each paragraph with a topic sentence</li><li>Support it with examples or evidence</li></ul>
      <h3>3. Conclusion</h3>
      <ul><li>Restate your thesis in new words</li><li>Sum up your key points</li><li>End with a strong closing thought</li></ul>
    </div>
  </section>

  <!-- INTRO -->
  <section class="view" id="view-intro">
    <div class="card">
      <h2>About Essay Helper</h2>
      <p>An educational demo project. It checks spelling, scores your essay, and suggests sentence improvements one sentence at a time.</p>
      <h3>How to use</h3>
      <ul>
        <li>Write or paste your essay in the Write tab.</li>
        <li>Red wavy lines mark words from your dictionary.</li>
        <li>Press <b>Super Smart</b> and pick the best version of each sentence.</li>
        <li>Add your own corrections in the Dictionary tab.</li>
      </ul>
    </div>
  </section>

  <!-- DICTIONARY -->
  <section class="view" id="view-dictionary">
    <div class="card">
      <h2>Dictionary editor</h2>
      <p>Words on the left are replaced with the version on the right.</p>
      <div class="field-row" style="margin-top:10px">
        <input type="text" id="wrongWord" placeholder="Wrong" autocapitalize="off" autocomplete="off">
        <input type="text" id="correctWord" placeholder="Correct" autocapitalize="off" autocomplete="off">
        <button class="btn primary" onclick="addCorrection()">Add</button>
      </div>
    </div>
    <div class="card" id="dictList"></div>
  </section>

  <!-- SAVED -->
  <section class="view" id="view-saved">
    <div class="card">
      <h2>Save this essay</h2>
      <div class="field-row" style="margin-top:8px">
        <input type="text" id="saveName" placeholder="Essay name" autocomplete="off">
        <button class="btn primary" onclick="saveEssay()">Save</button>
      </div>
    </div>
    <div class="card" id="savedList"></div>
  </section>

  <footer>Yeh Mene Bana Hai 2026 – Educational Use</footer>
</main>

<!-- BOTTOM NAV -->
<nav class="bottom-nav" id="bottomNav">
  <button class="nav-btn active" data-view="write" onclick="showView('write')" aria-label="Write">
    <svg viewBox="0 0 24 24"><path d="M3 11l9-8 9 8v9a1 1 0 0 1-1 1h-5v-6H9v6H4a1 1 0 0 1-1-1z"/></svg>
  </button>
  <button class="nav-btn" onclick="showView('write'); superSmart()" aria-label="Super Smart">
    <svg viewBox="0 0 24 24"><path d="M12 3l1.8 5.2L19 10l-5.2 1.8L12 17l-1.8-5.2L5 10l5.2-1.8z"/><path d="M19 16l.7 1.8L21.5 18.5l-1.8.7L19 21l-.7-1.8-1.8-.7 1.8-.7z"/></svg>
  </button>
  <button class="nav-btn" data-view="dictionary" onclick="showView('dictionary')" aria-label="Dictionary">
    <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 8v8M8 12h8"/></svg>
  </button>
  <button class="nav-btn" data-view="saved" onclick="showView('saved')" aria-label="Saved">
    <svg viewBox="0 0 24 24"><path d="M6 3h12a1 1 0 0 1 1 1v17l-7-4-7 4V4a1 1 0 0 1 1-1z"/></svg>
  </button>
</nav>

<div id="toast"></div>
<div id="printArea"></div>

<script>
const $ = id => document.getElementById(id);
const essay = $("essay");

let undoStack = [];

const defaultCorrections = {
  alot: "a lot", teh: "the", becuase: "because",
  dont: "do not", cant: "cannot",
  freind: "friend", sucess: "success"
};

const synonyms = {
  good: ["excellent", "superb", "outstanding", "fine"],
  bad: ["terrible", "poor", "dreadful", "unfavorable"],
  big: ["huge", "enormous", "massive", "substantial"],
  small: ["tiny", "minute", "modest", "compact"],
  important: ["crucial", "essential", "significant"],
  very: ["extremely", "remarkably", "highly"],
  help: ["assist", "support", "aid"],
  show: ["demonstrate", "illustrate", "reveal"],
  get: ["obtain", "acquire", "gain"],
  use: ["utilize", "employ", "apply"],
  think: ["believe", "consider", "reckon"],
  happy: ["delighted", "joyful", "content"],
  sad: ["unhappy", "sorrowful", "gloomy"],
  hard: ["difficult", "challenging", "demanding"],
  easy: ["simple", "effortless", "straightforward"],
  many: ["numerous", "countless", "several"],
  also: ["moreover", "furthermore", "additionally"],
  but: ["however", "yet", "nevertheless"]
};

let corrections = loadJSON("eh_corrections", defaultCorrections);

/* ---------- helpers ---------- */
function loadJSON(key, fallback) {
  try {
    const v = localStorage.getItem(key);
    return v ? JSON.parse(v) : fallback;
  } catch (e) { return fallback; }
}
function saveJSON(key, val) {
  try { localStorage.setItem(key, JSON.stringify(val)); } catch (e) {}
}
function escapeHtml(s) {
  return s.replace(/[&<>"]/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" }[c]));
}
function escapeRegex(s) { return s.replace(/[.*+?^${}()|[\]\\]/g, "\\$&"); }

function toast(msg) {
  const t = $("toast");
  t.textContent = msg;
  t.classList.add("show");
  clearTimeout(toast._t);
  toast._t = setTimeout(() => t.classList.remove("show"), 1800);
}

/* ---------- views ---------- */
function showView(name) {
  document.querySelectorAll(".view").forEach(v => v.classList.toggle("active", v.id === "view-" + name));
  document.querySelectorAll("#chips .chip").forEach(c => c.classList.toggle("active", c.dataset.view === name));
  document.querySelectorAll("#bottomNav .nav-btn").forEach(b => {
    if (b.dataset.view) b.classList.toggle("active", b.dataset.view === name);
  });
  window.scrollTo({ top: 0, behavior: "smooth" });
  if (name === "saved") renderSaved();
  if (name === "dictionary") renderDict();
}

/* ---------- theme ---------- */
function toggleTheme() {
  const root = document.documentElement;
  const next = root.dataset.theme === "light" ? "dark" : "light";
  applyTheme(next);
  try { localStorage.setItem("eh_theme", next); } catch (e) {}
}
function applyTheme(t) {
  document.documentElement.dataset.theme = t;
  document.querySelector('meta[name="theme-color"]').content = t === "light" ? "#ffffff" : "#0f0f0f";
}
(function () {
  let t = "dark";
  try { t = localStorage.getItem("eh_theme") || "dark"; } catch (e) {}
  applyTheme(t);
})();

/* ---------- corrections ---------- */
function mistakeRegex() {
  const keys = Object.keys(corrections).filter(Boolean).map(escapeRegex);
  return keys.length ? new RegExp("\\b(" + keys.join("|") + ")\\b", "gi") : null;
}

function matchCase(original, replacement) {
  if (original.length > 1 && original === original.toUpperCase()) return replacement.toUpperCase();
  if (original[0] === original[0].toUpperCase() && original[0] !== original[0].toLowerCase())
    return replacement[0].toUpperCase() + replacement.slice(1);
  return replacement;
}

function applyCorrections(text) {
  const re = mistakeRegex();
  if (!re) return text;
  return text.replace(re, m => matchCase(m, corrections[m.toLowerCase()] || m));
}

/* ---------- live underline ---------- */
function underlineMistakes() {
  const re = mistakeRegex();
  let html = escapeHtml(essay.value);
  if (re) html = html.replace(re, '<span class="err">$1</span>');
  $("backdrop").innerHTML = html + "\n";
}

function autoGrow() {
  essay.style.height = "auto";
  essay.style.height = Math.max(260, essay.scrollHeight) + "px";
}

function countMistakes(text) {
  const re = mistakeRegex();
  return re ? (text.match(re) || []).length : 0;
}

/* ---------- stats + score ---------- */
function updateStats() {
  const t = essay.value;
  const words = (t.match(/\b[\w']+\b/g) || []);
  const w = words.length;
  const c = t.replace(/\s/g, "").length;
  const s = (t.match(/[^.!?\s][^.!?]*[.!?]+|[^.!?\s][^.!?]*$/g) || []).length;
  const p = t.split("\n").filter(x => x.trim()).length;

  $("stats").innerHTML =
    `<span class="stat"><b>${w}</b>words</span>` +
    `<span class="stat"><b>${c}</b>characters</span>` +
    `<span class="stat"><b>${s}</b>sentences</span>` +
    `<span class="stat"><b>${p}</b>paragraphs</span>`;

  scoreEssay(w, s, p, words);
  autoGrow();
  underlineMistakes();
}

function scoreEssay(w, s, p, words) {
  let score = 0, note = "Start writing to see your score.";
  if (w > 0) {
    const avg = s ? w / s : w;
    const unique = new Set(words.map(x => x.toLowerCase())).size;
    const variety = unique / w;
    const mistakes = countMistakes(essay.value);

    score += Math.min(25, Math.round((w / 150) * 25));
    score += Math.min(20, Math.round((s / 5) * 20));
    score += Math.min(15, Math.round((p / 3) * 15));
    score += (avg >= 8 && avg <= 25) ? 20 : 8;
    score += variety >= 0.5 ? 10 : 5;
    score += 10;
    score -= mistakes * 3;
    score = Math.max(0, Math.min(100, score));

    const tips = [];
    if (w < 150) tips.push("aim for 150+ words");
    if (p < 3) tips.push("use 3+ paragraphs");
    if (avg > 25) tips.push("shorten long sentences");
    if (mistakes) tips.push(mistakes + " spelling issue" + (mistakes > 1 ? "s" : ""));
    note = tips.length ? "Tips: " + tips.join(" · ") : "Looking great!";
  }
  $("scoreNum").innerHTML = `${score}<small>/100</small>`;
  const fill = $("scoreFill");
  fill.style.width = score + "%";
  fill.style.background = score >= 75 ? "#2ba640" : score >= 45 ? "var(--good)" : "#f2a000";
  $("scoreNote").textContent = note;
}

essay.addEventListener("input", updateStats);

/* ---------- SUPER SMART ---------- */
let pending = [], index = 0, currentOpts = [];

function enhanceSentence(s) {
  return s.replace(/[A-Za-z]+/g, w => {
    const list = synonyms[w.toLowerCase()];
    if (!list || Math.random() < 0.25) return w;
    return matchCase(w, list[Math.floor(Math.random() * list.length)]);
  });
}

function superSmart() {
  const t = essay.value;
  if (!t.trim()) { toast("Write something first"); return; }
  undoStack.push(t);
  pending = t.match(/[^.!?\n]+[.!?]*[ \t]*|[.!?]+[ \t]*|\n+/g) || [];
  index = 0;
  $("choicesPanel").style.display = "block";
  processNext();
  $("choicesPanel").scrollIntoView({ behavior: "smooth", block: "nearest" });
}

function processNext() {
  // skip line breaks / empty chunks
  while (index < pending.length && !/[A-Za-z0-9]/.test(pending[index])) index++;

  if (index >= pending.length) { finishSmart(); return; }

  const orig = pending[index];
  const lead = orig.match(/^\s*/)[0];
  const trail = orig.match(/\s*$/)[0];
  const core = orig.trim();
  const corrected = applyCorrections(core);

  const set = [{ text: corrected, tag: corrected === core ? "Keep as is" : "Corrected" }];
  for (let i = 0; i < 12 && set.length < 3; i++) {
    const e = enhanceSentence(corrected);
    if (!set.some(o => o.text === e)) set.push({ text: e, tag: "Enhanced" });
  }
  currentOpts = set.map(o => ({ ...o, full: lead + o.text + trail }));

  const total = pending.filter(x => /[A-Za-z0-9]/.test(x)).length;
  const doneCount = pending.slice(0, index).filter(x => /[A-Za-z0-9]/.test(x)).length;

  $("choicesPanel").innerHTML =
    `<div class="card-head"><div class="card-title">Pick the best version</div>` +
    `<div class="sub">Sentence ${doneCount + 1} of ${total}</div></div>` +
    `<div class="bar"><div class="bar-fill" style="width:${(doneCount / total) * 100}%"></div></div>` +
    `<div class="orig"><b>Original</b>${escapeHtml(core)}</div>` +
    currentOpts.map((o, i) =>
      `<div class="choiceBox" onclick="pick(${i})"><span class="tag">${o.tag}</span>${escapeHtml(o.text)}</div>`
    ).join("") +
    `<div class="btn-row">` +
      `<button class="btn" onclick="skipSentence()">Keep original</button>` +
      `<button class="btn" onclick="finishSmart()">Done</button>` +
      `<button class="btn danger" onclick="cancelSmart()">Cancel</button>` +
    `</div>`;
}

function pick(i) {
  pending[index] = currentOpts[i].full;
  index++;
  processNext();
}
function skipSentence() { index++; processNext(); }

function finishSmart() {
  $("choicesPanel").style.display = "none";
  essay.value = pending.join("");
  updateStats();
  toast("Essay updated");
}
function cancelSmart() {
  $("choicesPanel").style.display = "none";
  undoStack.pop();
}

/* ---------- SAVE / LOAD ---------- */
function saveEssay() {
  const n = $("saveName").value.trim();
  if (!n) { toast("Enter a name"); return; }
  if (!essay.value.trim()) { toast("Nothing to save"); return; }
  try {
    localStorage.setItem("essay_" + n, essay.value);
    $("saveName").value = "";
    toast("Saved “" + n + "”");
    renderSaved();
  } catch (e) { toast("Storage is full"); }
}

function renderSaved() {
  let keys = [];
  try { keys = Object.keys(localStorage).filter(x => x.startsWith("essay_")); } catch (e) {}
  $("savedList").innerHTML = keys.length
    ? keys.map(k => {
        const name = k.slice(6);
        const safe = encodeURIComponent(name);
        let words = 0;
        try { words = (localStorage.getItem(k).match(/\b[\w']+\b/g) || []).length; } catch (e) {}
        return `<div class="list-item"><div><div>${escapeHtml(name)}</div><div class="sub">${words} words</div></div>` +
          `<div class="acts"><button class="mini" onclick="loadEssay('${safe}')">Open</button>` +
          `<button class="mini" onclick="deleteEssay('${safe}')">Delete</button></div></div>`;
      }).join("")
    : `<div class="empty">No saved essays yet.</div>`;
}

function loadEssay(enc) {
  const name = decodeURIComponent(enc);
  try {
    const v = localStorage.getItem("essay_" + name);
    if (v === null) return;
    undoStack.push(essay.value);
    essay.value = v;
  } catch (e) { return; }
  updateStats();
  showView("write");
  toast("Opened “" + name + "”");
}

function deleteEssay(enc) {
  const name = decodeURIComponent(enc);
  if (!confirm("Delete “" + name + "”?")) return;
  try { localStorage.removeItem("essay_" + name); } catch (e) {}
  renderSaved();
}

/* ---------- DICTIONARY ---------- */
function addCorrection() {
  const w = $("wrongWord").value.trim().toLowerCase();
  const c = $("correctWord").value.trim();
  if (!w || !c) { toast("Fill both fields"); return; }
  corrections[w] = c;
  saveJSON("eh_corrections", corrections);
  $("wrongWord").value = "";
  $("correctWord").value = "";
  renderDict();
  updateStats();
}

function removeCorrection(enc) {
  delete corrections[decodeURIComponent(enc)];
  saveJSON("eh_corrections", corrections);
  renderDict();
  updateStats();
}

function renderDict() {
  const entries = Object.entries(corrections);
  $("dictList").innerHTML = entries.length
    ? entries.map(([a, b]) =>
        `<div class="list-item"><div>${escapeHtml(a)}<span class="arrow">➜</span>${escapeHtml(b)}</div>` +
        `<div class="acts"><button class="mini" onclick="removeCorrection('${encodeURIComponent(a)}')">Remove</button></div></div>`
      ).join("")
    : `<div class="empty">Your dictionary is empty.</div>`;
}

/* ---------- OTHER ---------- */
function undo() {
  if (!undoStack.length) { toast("Nothing to undo"); return; }
  essay.value = undoStack.pop();
  updateStats();
}

function clearText() {
  if (essay.value && !confirm("Clear the whole essay?")) return;
  undoStack.push(essay.value);
  essay.value = "";
  updateStats();
}

function exportPDF() {
  $("printArea").textContent = essay.value;
  window.print();
}

function openWebsite() {
  window.open("https://op90i.github.io/cookp/", "_blank", "noopener");
}

renderDict();
renderSaved();
updateStats();
</script>

</body>
</html>
