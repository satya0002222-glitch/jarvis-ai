<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#070d19" />
  <title>J.A.R.V.I.S. — Personal Assistant</title>
  <style>
    :root {
      --bg: #070d19;
      --panel: #0e1729;
      --panel-2: #14223b;
      --border: #1f355c;
      --text: #eef4ff;
      --muted: #95a9c9;
      --accent: #00d2ff;
      --accent-2: #10b981;
      --accent-3: #f59e0b;
      --danger: #ef4444;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: radial-gradient(circle at top, #102347 0%, var(--bg) 65%);
      color: var(--text);
      min-height: 100vh;
      padding: 14px;
    }

    .app {
      max-width: 780px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .header, .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.35);
    }

    .top-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }

    h1 {
      font-size: 1.35rem;
      color: var(--accent);
      letter-spacing: 0.5px;
    }

    .live-clock {
      font-size: 0.9rem;
      font-weight: 600;
      color: #bae6fd;
      background: var(--panel-2);
      border: 1px solid var(--border);
      padding: 6px 12px;
      border-radius: 999px;
    }

    .subtitle {
      color: var(--muted);
      font-size: 0.88rem;
      margin-top: 6px;
    }

    .badges {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-top: 10px;
    }

    .badge {
      font-size: 0.78rem;
      padding: 5px 10px;
      border-radius: 999px;
      background: var(--panel-2);
      border: 1px solid var(--border);
      color: var(--text);
    }

    .badge.ok {
      border-color: rgba(16, 185, 129, 0.5);
      color: #6ee7b7;
    }

    .card-title {
      font-size: 1rem;
      font-weight: 700;
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .chat-box {
      background: #050912;
      border: 1px solid var(--border);
      border-radius: 12px;
      height: 270px;
      overflow-y: auto;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-bottom: 12px;
    }

    .msg {
      max-width: 86%;
      padding: 10px 12px;
      border-radius: 12px;
      line-height: 1.45;
      font-size: 0.92rem;
      white-space: pre-line;
      word-break: break-word;
    }

    .msg.bot {
      align-self: flex-start;
      background: var(--panel-2);
      border: 1px solid var(--border);
    }

    .msg.user {
      align-self: flex-end;
      background: #0c4a6e;
      border: 1px solid #0284c7;
    }

    .quick-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
      margin-bottom: 12px;
    }

    button {
      font-family: inherit;
      border: 1px solid var(--border);
      background: var(--panel-2);
      color: var(--text);
      padding: 8px 11px;
      border-radius: 10px;
      font-size: 0.84rem;
      cursor: pointer;
      transition: transform 0.08s ease, background 0.15s ease;
    }

    button:active {
      transform: scale(0.97);
    }

    button.primary {
      background: var(--accent);
      color: #031321;
      border-color: var(--accent);
      font-weight: 700;
    }

    button.voice {
      background: var(--accent-2);
      color: #041b12;
      border-color: var(--accent-2);
      font-weight: 700;
    }

    button.warn {
      background: rgba(245, 158, 11, 0.16);
      border-color: rgba(245, 158, 11, 0.5);
      color: #fcd34d;
    }

    button.small {
      padding: 5px 9px;
      font-size: 0.78rem;
    }

    .input-row, .tool-row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 10px;
    }

    input, select, textarea {
      background: #050912;
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 0.92rem;
      font-family: inherit;
      outline: none;
    }

    input[type="text"], input[type="number"] {
      flex: 1;
      min-width: 150px;
    }

    input:focus, select:focus, textarea:focus {
      border-color: var(--accent);
    }

    textarea {
      width: 100%;
      min-height: 76px;
      resize: vertical;
      margin-bottom: 8px;
    }

    .two-col {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 14px;
    }

    .notes-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-height: 220px;
      overflow-y: auto;
    }

    .note-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: #050912;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 9px 12px;
      font-size: 0.88rem;
    }

    .muted, .empty {
      color: var(--muted);
      font-size: 0.86rem;
    }

    .stat-line {
      font-size: 0.86rem;
      color: #cbd5e1;
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="header">
      <div class="top-bar">
        <h1>J.A.R.V.I.S. — Personal Assistant</h1>
        <div class="live-clock" id="liveClock">Loading clock...</div>
      </div>
      <p class="subtitle">All-in-one assistant: chat, commands, timer, stopwatch, notes, reminders, math, unit converter & text tools.</p>
      <div class="badges">
        <span class="badge ok">System: Online</span>
        <span class="badge" id="timerBadge">Timer: Idle</span>
        <span class="badge" id="stopwatchBadge">Stopwatch: 00:00.0</span>
        <span class="badge" id="voiceBadge">Speak: On</span>
      </div>
    </div>

    <div class="card">
      <div class="card-title">
        <span>Command & Chat Console</span>
        <div class="input-row" style="margin:0;">
          <button class="small" onclick="runCommand('help')">Help</button>
          <button class="small" onclick="clearChat()">Clear Chat</button>
        </div>
      </div>

      <div class="chat-box" id="chatBox"></div>

      <div class="quick-grid">
        <button onclick="runCommand('time')">Time</button>
        <button onclick="runCommand('date')">Date</button>
        <button onclick="runCommand('who are you')">Who Are You?</button>
        <button onclick="runCommand('joke')">Joke</button>
        <button onclick="runCommand('quote')">Quote</button>
        <button onclick="startCountdown(10)">10s Timer</button>
        <button onclick="startCountdown(60)">1m Timer</button>
        <button onclick="toggleStopwatch()">Start/Stop Stopwatch</button>
        <button onclick="resetStopwatch()">Reset Stopwatch</button>
        <button onclick="promptNote()">+ Note</button>
        <button onclick="promptReminder()">+ Reminder</button>
        <button onclick="promptWhatsApp()">WhatsApp Link</button>
        <button onclick="googleSearchPrompt()">Web Search</button>
      </div>

      <form class="input-row" onsubmit="handleChatSubmit(event)">
        <input type="text" id="cmdInput" placeholder="Type a command (e.g. time, date, 48*15, note call mom, joke, 100 c to f)" autocomplete="off" />
        <button type="submit" class="primary">Send</button>
      </form>

      <div class="tool-row" style="margin-bottom:0;">
        <button type="button" class="voice" onclick="startVoiceInput()">Mic Input</button>
        <button type="button" id="speakToggleBtn" onclick="toggleSpeak()">Auto-Speak: On</button>
        <button type="button" onclick="stopSpeech()">Stop Voice</button>
      </div>
    </div>

    <div class="two-col">
      <div class="card">
        <div class="card-title">
          <span>Custom Timer & Calculator</span>
        </div>

        <div class="tool-row">
          <input type="number" id="customSec" min="1" max="86400" placeholder="Seconds (e.g. 30)" />
          <button class="warn" onclick="startCustomTimer()">Start Timer</button>
          <button onclick="stopTimer()">Stop</button>
        </div>

        <div class="tool-row">
          <input type="text" id="calcInput" placeholder="Math (e.g. (25+15)*3, 144/12, 2^8)" />
          <button class="primary" onclick="runCalculator()">Calculate</button>
        </div>
        <div class="stat-line" id="calcResult">Result: —</div>

        <hr style="border:none;border-top:1px solid var(--border);margin:12px 0;" />

        <div class="card-title" style="margin-bottom:8px;">
          <span>Unit Converter</span>
        </div>
        <div class="tool-row">
          <input type="number" id="unitVal" step="any" placeholder="Value (e.g. 10)" />
          <select id="unitMode">
            <option value="km_mi">km → miles</option>
            <option value="mi_km">miles → km</option>
            <option value="kg_lb">kg → lb</option>
            <option value="c_f">°C → °F</option>
            <option value="f_c">°F → °C</option>
            <option value="inr_usd">INR → USD (approx 84)</option>
          </select>
          <button onclick="convertUnit()">Convert</button>
        </div>
        <div class="stat-line" id="unitResult">Converted: —</div>
      </div>

      <div class="card">
        <div class="card-title">
          <span>Notes & Reminders</span>
          <button class="small" onclick="clearNotes()">Clear All</button>
        </div>

        <div class="tool-row">
          <input type="text" id="quickNoteInput" placeholder="Write note or reminder..." />
          <button class="primary" onclick="saveQuickNote('Note')">Save Note</button>
          <button onclick="saveQuickNote('Reminder')">Remind</button>
        </div>

        <div class="notes-list" id="notesList"></div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">
        <span>Text Scratchpad & Utility</span>
        <span class="muted" id="textStats">0 chars • 0 words</span>
      </div>
      <textarea id="scratchpad" placeholder="Draft messages, captions, scripts, or study notes here..."></textarea>
      <div class="tool-row" style="margin-bottom:0;">
        <button onclick="transformText('upper')">UPPERCASE</button>
        <button onclick="transformText('lower')">lowercase</button>
        <button onclick="copyScratchpad()">Copy Text</button>
        <button onclick="sendScratchpadToChat()">Send to Chat</button>
        <button onclick="clearScratchpad()">Clear</button>
      </div>
    </div>
  </div>

  <script>
    const liveClock = document.getElementById("liveClock");
    const chatBox = document.getElementById("chatBox");
    const cmdInput = document.getElementById("cmdInput");
    const timerBadge = document.getElementById("timerBadge");
    const stopwatchBadge = document.getElementById("stopwatchBadge");
    const voiceBadge = document.getElementById("voiceBadge");
    const speakToggleBtn = document.getElementById("speakToggleBtn");
    const notesList = document.getElementById("notesList");
    const quickNoteInput = document.getElementById("quickNoteInput");
    const scratchpad = document.getElementById("scratchpad");
    const textStats = document.getElementById("textStats");

    let autoSpeak = true;
    let countdownId = null;
    let swInterval = null;
    let swTenths = 0;
    let swRunning = false;

    let notes = JSON.parse(localStorage.getItem("jarvis_pro_notes_v1") || "[]");

    const jokes = [
      "Why do programmers prefer dark mode? Because light attracts bugs.",
      "I told my computer I needed a break, and now it won't stop sending me kit-kat ads.",
      "Why did the developer go broke? Because he used up all his cache."
    ];

    const quotes = [
      "Small consistent steps every day build massive results over time.",
      "Simplicity is about subtracting the obvious and adding the meaningful.",
      "First make it work, then make it clean, then make it better."
    ];

    function updateClock() {
      const now = new Date();
      liveClock.textContent = now.toLocaleString("en-US", {
        weekday: "short",
        month: "short",
        day: "numeric",
        hour: "2-digit",
        minute: "2-digit",
        second: "2-digit"
      });
    }

    function stopSpeech() {
      if ("speechSynthesis" in window) {
        try { window.speechSynthesis.cancel(); } catch (_) {}
      }
    }

    function speak(text) {
      if (!autoSpeak || !("speechSynthesis" in window)) return;
      try {
        window.speechSynthesis.cancel();
        const utter = new SpeechSynthesisUtterance(text.slice(0, 240));
        utter.lang = "en-US";
        window.speechSynthesis.speak(utter);
      } catch (_) {}
    }

    function addMsg(text, sender = "bot", shouldSpeak = false) {
      const el = document.createElement("div");
      el.className = `msg ${sender}`;
      el.textContent = text;
      chatBox.appendChild(el);
      chatBox.scrollTop = chatBox.scrollHeight;
      if (sender === "bot" && shouldSpeak) speak(text);
    }

    function clearChat() {
      chatBox.innerHTML = "";
      addMsg("Chat cleared. Ready for your next command.", "bot", false);
    }

    function toggleSpeak() {
      autoSpeak = !autoSpeak;
      voiceBadge.textContent = autoSpeak ? "Speak: On" : "Speak: Off";
      speakToggleBtn.textContent = autoSpeak ? "Auto-Speak: On" : "Auto-Speak: Off";
      if (!autoSpeak) stopSpeech();
      else addMsg("Auto-speak enabled.", "bot", true);
    }

    function startVoiceInput() {
      const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SR) {
        addMsg("Speech recognition is not available in this browser. Type your command instead.", "bot", false);
        return;
      }
      const rec = new SR();
      rec.lang = "en-US";
      rec.interimResults = false;
      addMsg("Listening... Speak now.", "bot", false);
      rec.onresult = (e) => {
        const transcript = e.results[0][0].transcript;
        cmdInput.value = transcript;
        runCommand(transcript);
      };
      rec.onerror = () => {
        addMsg("Voice input failed or microphone permission was blocked.", "bot", false);
      };
      rec.start();
    }

    function startCountdown(sec) {
      const total = Number(sec);
      if (!total || total <= 0) return;
      clearInterval(countdownId);
      let left = Math.floor(total);
      timerBadge.textContent = `Timer: ${left}s`;
      addMsg(`Timer started for ${left} seconds.`, "bot", true);

      countdownId = setInterval(() => {
        left -= 1;
        if (left > 0) {
          timerBadge.textContent = `Timer: ${left}s`;
        } else {
          clearInterval(countdownId);
          countdownId = null;
          timerBadge.textContent = "Timer: Done!";
          addMsg("Timer finished!", "bot", true);
          if ("Notification" in window && Notification.permission === "granted") {
            new Notification("J.A.R.V.I.S.", { body: "Your timer has finished!" });
          }
        }
      }, 1000);
    }

    function startCustomTimer() {
      const val = document.getElementById("customSec").value;
      if (!val || Number(val) <= 0) {
        addMsg("Enter a valid number of seconds first.", "bot", false);
        return;
      }
      startCountdown(Number(val));
    }

    function stopTimer() {
      clearInterval(countdownId);
      countdownId = null;
      timerBadge.textContent = "Timer: Stopped";
      addMsg("Timer stopped.", "bot", false);
    }

    function formatStopwatch(tenths) {
      const totalSec = Math.floor(tenths / 10);
      const t = tenths % 10;
      const mins = Math.floor(totalSec / 60);
      const secs = totalSec % 60;
      return `${String(mins).padStart(2, "0")}:${String(secs).padStart(2, "0")}.${t}`;
    }

    function toggleStopwatch() {
      if (swRunning) {
        clearInterval(swInterval);
        swRunning = false;
        addMsg(`Stopwatch paused at ${formatStopwatch(swTenths)}.`, "bot", false);
      } else {
        swRunning = true;
        swInterval = setInterval(() => {
          swTenths += 1;
          stopwatchBadge.textContent = `Stopwatch: ${formatStopwatch(swTenths)}`;
        }, 100);
        addMsg("Stopwatch running.", "bot", false);
      }
    }

    function resetStopwatch() {
      clearInterval(swInterval);
      swRunning = false;
      swTenths = 0;
      stopwatchBadge.textContent = "Stopwatch: 00:00.0";
      addMsg("Stopwatch reset.", "bot", false);
    }

    function renderNotes() {
      notesList.innerHTML = "";
      if (!notes.length) {
        notesList.innerHTML = '<p class="empty">No notes or reminders saved yet.</p>';
        return;
      }
      notes.forEach((item, idx) => {
        const div = document.createElement("div");
        div.className = "note-item";

        const span = document.createElement("span");
        span.textContent = item;

        const btn = document.createElement("button");
        btn.className = "small";
        btn.textContent = "Delete";
        btn.onclick = () => {
          notes.splice(idx, 1);
          localStorage.setItem("jarvis_pro_notes_v1", JSON.stringify(notes));
          renderNotes();
        };

        div.appendChild(span);
        div.appendChild(btn);
        notesList.appendChild(div);
      });
    }

    function addSavedItem(label, text) {
      const clean = (text || "").trim();
      if (!clean) return;
      notes.unshift(`${label}: ${clean}`);
      localStorage.setItem("jarvis_pro_notes_v1", JSON.stringify(notes));
      renderNotes();
      addMsg(`${label} saved: "${clean}"`, "bot", true);
    }

    function saveQuickNote(type) {
      const val = quickNoteInput.value;
      if (!val.trim()) return;
      quickNoteInput.value = "";
      addSavedItem(type, val);
    }

    function clearNotes() {
      notes = [];
      localStorage.setItem("jarvis_pro_notes_v1", "[]");
      renderNotes();
      addMsg("All notes and reminders cleared.", "bot", false);
    }

    function promptNote() {
      const val = prompt("Write a note:");
      if (val) addSavedItem("Note", val);
    }

    function promptReminder() {
      const val = prompt("Write a reminder:");
      if (val) addSavedItem("Reminder", val);
    }

    function promptWhatsApp() {
      const msg = prompt("Enter WhatsApp message:");
      if (!msg || !msg.trim()) return;
      const url = "https://wa.me/?text=" + encodeURIComponent(msg.trim());
      addMsg(`WhatsApp link created:\n${url}`, "bot", false);
      window.open(url, "_blank", "noopener,noreferrer");
    }

    function googleSearchPrompt() {
      const q = prompt("Search Google for:");
      if (!q || !q.trim()) return;
      const url = "https://www.google.com/search?q=" + encodeURIComponent(q.trim());
      addMsg(`Opening Google search for "${q.trim()}"...`, "bot", false);
      window.open(url, "_blank", "noopener,noreferrer");
    }

    function evalMath(expr) {
      const normalized = expr.replace(/\^/g, "**").replace(/[^0-9+\-*/().%\s*]/g, "").trim();
      if (!normalized || !/[0-9]/.test(normalized)) return null;
      try {
        const res = Function(`"use strict"; return (${normalized});`)();
        if (typeof res === "number" && Number.isFinite(res)) {
          return `${expr.trim()} = ${res}`;
        }
      } catch (_) {}
      return null;
    }

    function runCalculator() {
      const expr = document.getElementById("calcInput").value;
      const out = evalMath(expr);
      if (out) {
        document.getElementById("calcResult").textContent = "Result: " + out;
        addMsg(out, "bot", true);
      } else {
        document.getElementById("calcResu
