/workspace/H-c-t-v-ng1$ /bin/bash -lc 'pwd && rg --files | head -n 50'
/workspace/H-c-t-v-ng1
README.md
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'find .. -name AGENTS.md -print'
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'cat > index.html <<'"'"'EOF'"'"'
<!doctype html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Deutsch Vocab AI Coach</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <header>
      <h1>📘 Deutsch Vocab AI Coach</h1>
      <p>Học từ vựng tiếng Đức theo ngày (tối đa 20 từ/ngày), có bảng phân tích + bài tập mỗi 10 từ.</p>
    </header>

    <main>
      <aside class="panel history">
        <h2>📁 Folder theo ngày</h2>
        <div class="history-controls">
          <label>
            Ngày học
            <input id="studyDate" type="date" />
          </label>
          <button id="loadDayBtn" type="button">Mở folder ngày</button>
        </div>
        <ul id="dayList"></ul>
        <button id="exportBtn" type="button" class="secondary">Xuất dữ liệu JSON</button>
      </aside>

      <section class="panel workspace">
        <h2>⚙️ Cài đặt AI</h2>
        <div class="grid-two">
          <label>
            API Key (OpenAI-compatible)
            <input id="apiKey" type="password" placeholder="sk-..." />
          </label>
          <label>
            Model
            <input id="model" type="text" value="gpt-4o-mini" />
          </label>
        </div>
        <label>
          API Endpoint
          <input id="endpoint" type="text" value="https://api.openai.com/v1/chat/completions" />
        </label>

        <h2>📝 Nhập danh sách từ mới</h2>
        <p class="hint">Dán mỗi từ 1 dòng (hoặc phân cách bằng dấu phẩy). Ví dụ: <code>der Tisch</code>, <code>gehen</code>, <code>die Entscheidung</code>.</p>
        <textarea id="wordInput" rows="8" placeholder="Nhập tối đa 20 từ cho ngày đã chọn..."></textarea>

        <div class="actions">
          <button id="generateBtn" type="button">Tạo bảng học với AI</button>
          <button id="clearBtn" type="button" class="secondary">Xóa form</button>
        </div>

        <p id="status" class="status"></p>
      </section>
    </main>

    <section id="result" class="panel hidden">
      <h2>📚 Bảng từ vựng</h2>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>#</th>
              <th>Từ</th>
              <th>Loại từ</th>
              <th>Giống + Số nhiều (nếu danh từ)</th>
              <th>Nghĩa tiếng Việt</th>
              <th>Giải thích einfache Deutsch</th>
              <th>Ví dụ</th>
            </tr>
          </thead>
          <tbody id="vocabBody"></tbody>
        </table>
      </div>

      <h3>🧪 Bài tập vận dụng (mỗi 10 từ)</h3>
      <div id="quizList"></div>

      <h3>💡 Fact / Đồng nghĩa / Lưu ý</h3>
      <ul id="notesList"></ul>
    </section>

    <template id="dayItemTemplate">
      <li>
        <button type="button" class="open-day"></button>
      </li>
    </template>

    <script src="app.js"></script>
  </body>
</html>
EOF'
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'cat > styles.css <<'"'"'EOF'"'"'
:root {
  --bg: #f6f8fc;
  --panel: #ffffff;
  --line: #dfe6f0;
  --text: #13213f;
  --muted: #5e6b85;
  --primary: #2f5bd3;
  --primary-hover: #2349ad;
}

* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
  color: var(--text);
  background: var(--bg);
}

header {
  padding: 20px;
  background: linear-gradient(120deg, #2f5bd3, #6b8cff);
  color: white;
}
header h1 { margin: 0 0 8px 0; }
header p { margin: 0; opacity: 0.95; }

main {
  display: grid;
  grid-template-columns: 320px 1fr;
  gap: 16px;
  padding: 16px;
}

.panel {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 12px;
  padding: 16px;
}

h2, h3 { margin-top: 0; }

label { display: block; font-weight: 600; margin-bottom: 10px; }
input, textarea, button {
  width: 100%;
  margin-top: 6px;
  border-radius: 8px;
  border: 1px solid #c8d4e4;
  padding: 10px;
  font-size: 14px;
}

textarea { resize: vertical; }

button {
  cursor: pointer;
  background: var(--primary);
  color: white;
  border: 0;
  font-weight: 600;
}
button:hover { background: var(--primary-hover); }
button.secondary {
  background: #e7ecf7;
  color: #2d3e65;
}
button.secondary:hover { background: #dbe4f4; }

.grid-two {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.history-controls {
  display: grid;
  gap: 8px;
}

#dayList {
  list-style: none;
  padding: 0;
  margin: 14px 0;
  max-height: 320px;
  overflow: auto;
}
#dayList .open-day {
  text-align: left;
  margin-bottom: 8px;
}

.actions {
  display: flex;
  gap: 10px;
}
.actions button { flex: 1; }

.status { min-height: 20px; color: var(--muted); }
.hint { color: var(--muted); }
.hidden { display: none; }

#result { margin: 0 16px 16px; }
.table-wrap { overflow-x: auto; }

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}
th, td {
  border: 1px solid var(--line);
  padding: 10px;
  vertical-align: top;
}
th { background: #f0f4fc; }

#quizList article {
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 10px 12px;
  margin-bottom: 8px;
  background: #fbfcff;
}

@media (max-width: 920px) {
  main { grid-template-columns: 1fr; }
  .grid-two { grid-template-columns: 1fr; }
}
EOF'
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'cat > app.js <<'"'"'EOF'"'"'
const STORAGE_KEY = "de_vocab_ai_days_v1";

const els = {
  studyDate: document.getElementById("studyDate"),
  loadDayBtn: document.getElementById("loadDayBtn"),
  dayList: document.getElementById("dayList"),
  apiKey: document.getElementById("apiKey"),
  model: document.getElementById("model"),
  endpoint: document.getElementById("endpoint"),
  wordInput: document.getElementById("wordInput"),
  generateBtn: document.getElementById("generateBtn"),
  clearBtn: document.getElementById("clearBtn"),
  status: document.getElementById("status"),
  result: document.getElementById("result"),
  vocabBody: document.getElementById("vocabBody"),
  quizList: document.getElementById("quizList"),
  notesList: document.getElementById("notesList"),
  exportBtn: document.getElementById("exportBtn"),
  dayItemTemplate: document.getElementById("dayItemTemplate")
};

init();

function init() {
  els.studyDate.valueAsDate = new Date();
  bindEvents();
  renderDayList();
}

function bindEvents() {
  els.generateBtn.addEventListener("click", onGenerate);
  els.clearBtn.addEventListener("click", () => {
    els.wordInput.value = "";
    setStatus("Đã xóa form.");
  });
  els.loadDayBtn.addEventListener("click", () => loadDay(els.studyDate.value));
  els.exportBtn.addEventListener("click", exportData);
}

function parseWords(raw) {
  return raw
    .split(/[\n,]/)
    .map((w) => w.trim())
    .filter(Boolean);
}

async function onGenerate() {
  const dateKey = els.studyDate.value;
  if (!dateKey) {
    setStatus("Vui lòng chọn ngày học.", true);
    return;
  }

  const words = parseWords(els.wordInput.value);
  if (!words.length) {
    setStatus("Bạn chưa nhập từ mới.", true);
    return;
  }

  if (words.length > 20) {
    setStatus("Mỗi ngày tối đa 20 từ. Vui lòng giảm số lượng từ.", true);
    return;
  }

  if (!els.apiKey.value.trim()) {
    setStatus("Vui lòng nhập API Key để AI phân tích chuẩn nghĩa từ.", true);
    return;
  }

  setStatus("Đang gọi AI để tạo bảng học...");
  els.generateBtn.disabled = true;

  try {
    const aiData = await callAI(words);
    const payload = {
      date: dateKey,
      words,
      generatedAt: new Date().toISOString(),
      result: aiData
    };

    saveDay(payload);
    renderResult(aiData);
    renderDayList();
    setStatus(`Đã tạo xong folder ngày ${dateKey} với ${words.length} từ.`);
  } catch (error) {
    setStatus(`Lỗi khi tạo dữ liệu: ${error.message}`, true);
  } finally {
    els.generateBtn.disabled = false;
  }
}

async function callAI(words) {
  const endpoint = els.endpoint.value.trim();
  const model = els.model.value.trim() || "gpt-4o-mini";
  const apiKey = els.apiKey.value.trim();

  const systemPrompt = `Bạn là giáo viên tiếng Đức cho người Việt. Hãy trả về JSON hợp lệ, chính xác ngữ nghĩa.`;
  const userPrompt = `Dữ liệu từ mới: ${JSON.stringify(words)}
Yêu cầu trả về JSON object với schema:
{
  "entries": [
    {
      "word": "string",
      "partOfSpeech": "noun|verb|other",
      "nounInfo": {"article": "der|die|das|", "plural": "string"},
      "vietnameseMeaning": "string",
      "simpleGerman": "string",
      "example": "string"
    }
  ],
  "exercises": [
    {
      "title": "Bài tập 1 (10 từ đầu)",
      "type": "fill_blank|choose_word",
      "questions": ["string", "string", "..."]
    }
  ],
  "notes": ["fact / từ đồng nghĩa / lưu ý nhầm lẫn nếu có"]
}
Nguyên tắc:
- Giữ đúng thứ tự từ đầu vào.
- Danh từ phải có giống + số nhiều.
- Nghĩa tiếng Việt phải chuẩn và tự nhiên.
- simpleGerman phải dễ hiểu cho người học A1-A2.
- Cứ mỗi 10 từ tạo 1 bài tập (dạng điền chỗ trống hoặc chọn từ phù hợp).
- Nếu không chắc loại từ, dùng other.
- Chỉ trả JSON, không markdown.`;

  const res = await fetch(endpoint, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${apiKey}`
    },
    body: JSON.stringify({
      model,
      messages: [
        { role: "system", content: systemPrompt },
        { role: "user", content: userPrompt }
      ],
      temperature: 0.2,
      response_format: { type: "json_object" }
    })
  });

  if (!res.ok) {
    const text = await res.text();
    throw new Error(`HTTP ${res.status}: ${text.slice(0, 300)}`);
  }

  const json = await res.json();
  const content = json?.choices?.[0]?.message?.content;
  if (!content) {
    throw new Error("AI không trả nội dung.");
  }

  let parsed;
  try {
    parsed = JSON.parse(content);
  } catch {
    throw new Error("AI trả về không phải JSON hợp lệ.");
  }

  if (!Array.isArray(parsed.entries) || !Array.isArray(parsed.exercises)) {
    throw new Error("JSON thiếu entries hoặc exercises.");
  }

  return parsed;
}

function renderResult(data) {
  els.result.classList.remove("hidden");
  els.vocabBody.innerHTML = "";
  els.quizList.innerHTML = "";
  els.notesList.innerHTML = "";

  data.entries.forEach((entry, idx) => {
    const tr = document.createElement("tr");
    const nounText = entry.partOfSpeech === "noun"
      ? `${entry.nounInfo?.article || ""} | ${entry.nounInfo?.plural || "(chưa có)"}`
      : "-";

    tr.innerHTML = `
      <td>${idx + 1}</td>
      <td>${escapeHtml(entry.word || "")}</td>
      <td>${escapeHtml(entry.partOfSpeech || "other")}</td>
      <td>${escapeHtml(nounText)}</td>
      <td>${escapeHtml(entry.vietnameseMeaning || "")}</td>
      <td>${escapeHtml(entry.simpleGerman || "")}</td>
      <td>${escapeHtml(entry.example || "")}</td>
    `;
    els.vocabBody.appendChild(tr);
  });

  data.exercises.forEach((ex, i) => {
    const card = document.createElement("article");
    const questions = (ex.questions || []).map((q) => `<li>${escapeHtml(q)}</li>`).join("");
    card.innerHTML = `
      <h4>${i + 1}. ${escapeHtml(ex.title || "Bài tập")}</h4>
      <p><strong>Loại:</strong> ${escapeHtml(ex.type || "")}</p>
      <ol>${questions}</ol>
    `;
    els.quizList.appendChild(card);
  });

  (data.notes || []).forEach((note) => {
    const li = document.createElement("li");
    li.textContent = note;
    els.notesList.appendChild(li);
  });
}

function getDaysData() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
  } catch {
    return {};
  }
}

function saveDay(payload) {
  const all = getDaysData();
  all[payload.date] = payload;
  localStorage.setItem(STORAGE_KEY, JSON.stringify(all));
}

function loadDay(dateKey) {
  if (!dateKey) return;
  const all = getDaysData();
  const day = all[dateKey];
  if (!day) {
    setStatus(`Chưa có dữ liệu cho ngày ${dateKey}.`, true);
    return;
  }

  els.wordInput.value = day.words.join("\n");
  renderResult(day.result);
  setStatus(`Đã mở folder ngày ${dateKey}.`);
}

function renderDayList() {
  const all = getDaysData();
  const dates = Object.keys(all).sort((a, b) => (a < b ? 1 : -1));
  els.dayList.innerHTML = "";

  dates.forEach((dateKey) => {
    const node = els.dayItemTemplate.content.firstElementChild.cloneNode(true);
    const btn = node.querySelector(".open-day");
    const count = all[dateKey]?.words?.length || 0;
    btn.textContent = `${dateKey} — ${count} từ`;
    btn.addEventListener("click", () => {
      els.studyDate.value = dateKey;
      loadDay(dateKey);
    });
    els.dayList.appendChild(node);
  });
}

function exportData() {
  const data = getDaysData();
  const blob = new Blob([JSON.stringify(data, null, 2)], { type: "application/json" });
  const url = URL.createObjectURL(blob);

  const a = document.createElement("a");
  a.href = url;
  a.download = `deutsch-vocab-ai-${new Date().toISOString().slice(0, 10)}.json`;
  a.click();

  URL.revokeObjectURL(url);
  setStatus("Đã xuất dữ liệu JSON.");
}

function setStatus(message, isError = false) {
  els.status.textContent = message;
  els.status.style.color = isError ? "#b42318" : "#5e6b85";
}

function escapeHtml(value) {
  return String(value)
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/\"/g, "&quot;")
    .replace(/'"'"'/g, "&#039;");
}
EOF'
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'cat > README.md <<'"'"'EOF'"'"'
# Deutsch Vocab AI Coach

Web app học từ vựng tiếng Đức tích hợp AI cho người Việt.

## Tính năng chính

- Nhập danh sách từ mới tiếng Đức (mỗi ngày tối đa **20 từ**).
- AI tạo bảng học gồm:
  - Loại từ.
  - Nếu là danh từ: giống từ + dạng số nhiều.
  - Nghĩa tiếng Việt chính xác.
  - Giải thích bằng **einfache Deutsch**.
  - Ví dụ cho từng từ.
- Cứ mỗi **10 từ** tạo **1 bài tập vận dụng** (điền chỗ trống/chọn từ phù hợp).
- Kèm phần **Fact / từ đồng nghĩa / lưu ý nhầm lẫn**.
- Mỗi ngày học lưu thành một “folder” riêng trong localStorage, có thể mở lại và xuất JSON.

## Chạy ứng dụng

Bạn có thể mở trực tiếp `index.html` hoặc chạy local server:

```bash
python3 -m http.server 4173
```

Sau đó truy cập: `http://localhost:4173`

## Cấu hình AI

Ứng dụng dùng endpoint OpenAI-compatible (mặc định):

- Endpoint: `https://api.openai.com/v1/chat/completions`
- Nhập API Key và model trước khi bấm **Tạo bảng học với AI**.

> Lưu ý: Không có API key thì app sẽ không gọi AI được.
EOF'
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'python3 -m http.server 4173 >/tmp/http.log 2>&1 & echo $!'
3571
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'cat /tmp/http.log | tail -n 20 && ps -p 3571 -f'
UID          PID    PPID  C STIME TTY          TIME CMD
root        3571       1  0 13:31 ?        00:00:00 [bash] <defunct>
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'nohup python3 -m http.server 4173 > /tmp/http.log 2>&1 & echo $!'
3581
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'sleep 1; curl -I http://127.0.0.1:4173 | head'
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
curl: (7) Failed to connect to 127.0.0.1 port 4173 after 0 ms: Couldn't connect to server
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'cat /tmp/http.log'
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'ps -p 3581 -f'
UID          PID    PPID  C STIME TTY          TIME CMD
root        3581       1  0 13:32 ?        00:00:00 [bash] <defunct>
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'python3 -m http.server 4173'
Serving HTTP on 0.0.0.0 port 4173 (http://0.0.0.0:4173/) ...
172.31.3.68 - - [23/Feb/2026 13:32:18] "GET / HTTP/1.1" 200 -
172.31.3.68 - - [23/Feb/2026 13:32:18] "GET /styles.css HTTP/1.1" 200 -
172.31.3.68 - - [23/Feb/2026 13:32:18] "GET /app.js HTTP/1.1" 200 -
^C
Keyboard interrupt received, exiting.
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'git status --short && nl -ba index.html | sed -n '"'"'1,220p'"'"' && nl -ba app.js | sed -n '"'"'1,320p'"'"' && nl -ba styles.css | sed -n '"'"'1,260p'"'"' && nl -ba README.md | sed -n '"'"'1,220p'"'"''
M README.md
?? app.js
?? index.html
?? styles.css
     1	<!doctype html>
     2	<html lang="vi">
     3	  <head>
     4	    <meta charset="UTF-8" />
     5	    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
     6	    <title>Deutsch Vocab AI Coach</title>
     7	    <link rel="stylesheet" href="styles.css" />
     8	  </head>
     9	  <body>
    10	    <header>
    11	      <h1>📘 Deutsch Vocab AI Coach</h1>
    12	      <p>Học từ vựng tiếng Đức theo ngày (tối đa 20 từ/ngày), có bảng phân tích + bài tập mỗi 10 từ.</p>
    13	    </header>
    14	
    15	    <main>
    16	      <aside class="panel history">
    17	        <h2>📁 Folder theo ngày</h2>
    18	        <div class="history-controls">
    19	          <label>
    20	            Ngày học
    21	            <input id="studyDate" type="date" />
    22	          </label>
    23	          <button id="loadDayBtn" type="button">Mở folder ngày</button>
    24	        </div>
    25	        <ul id="dayList"></ul>
    26	        <button id="exportBtn" type="button" class="secondary">Xuất dữ liệu JSON</button>
    27	      </aside>
    28	
    29	      <section class="panel workspace">
    30	        <h2>⚙️ Cài đặt AI</h2>
    31	        <div class="grid-two">
    32	          <label>
    33	            API Key (OpenAI-compatible)
    34	            <input id="apiKey" type="password" placeholder="sk-..." />
    35	          </label>
    36	          <label>
    37	            Model
    38	            <input id="model" type="text" value="gpt-4o-mini" />
    39	          </label>
    40	        </div>
    41	        <label>
    42	          API Endpoint
    43	          <input id="endpoint" type="text" value="https://api.openai.com/v1/chat/completions" />
    44	        </label>
    45	
    46	        <h2>📝 Nhập danh sách từ mới</h2>
    47	        <p class="hint">Dán mỗi từ 1 dòng (hoặc phân cách bằng dấu phẩy). Ví dụ: <code>der Tisch</code>, <code>gehen</code>, <code>die Entscheidung</code>.</p>
    48	        <textarea id="wordInput" rows="8" placeholder="Nhập tối đa 20 từ cho ngày đã chọn..."></textarea>
    49	
    50	        <div class="actions">
    51	          <button id="generateBtn" type="button">Tạo bảng học với AI</button>
    52	          <button id="clearBtn" type="button" class="secondary">Xóa form</button>
    53	        </div>
    54	
    55	        <p id="status" class="status"></p>
    56	      </section>
    57	    </main>
    58	
    59	    <section id="result" class="panel hidden">
    60	      <h2>📚 Bảng từ vựng</h2>
    61	      <div class="table-wrap">
    62	        <table>
    63	          <thead>
    64	            <tr>
    65	              <th>#</th>
    66	              <th>Từ</th>
    67	              <th>Loại từ</th>
    68	              <th>Giống + Số nhiều (nếu danh từ)</th>
    69	              <th>Nghĩa tiếng Việt</th>
    70	              <th>Giải thích einfache Deutsch</th>
    71	              <th>Ví dụ</th>
    72	            </tr>
    73	          </thead>
    74	          <tbody id="vocabBody"></tbody>
    75	        </table>
    76	      </div>
    77	
    78	      <h3>🧪 Bài tập vận dụng (mỗi 10 từ)</h3>
    79	      <div id="quizList"></div>
    80	
    81	      <h3>💡 Fact / Đồng nghĩa / Lưu ý</h3>
    82	      <ul id="notesList"></ul>
    83	    </section>
    84	
    85	    <template id="dayItemTemplate">
    86	      <li>
    87	        <button type="button" class="open-day"></button>
    88	      </li>
    89	    </template>
    90	
    91	    <script src="app.js"></script>
    92	  </body>
    93	</html>
     1	const STORAGE_KEY = "de_vocab_ai_days_v1";
     2	
     3	const els = {
     4	  studyDate: document.getElementById("studyDate"),
     5	  loadDayBtn: document.getElementById("loadDayBtn"),
     6	  dayList: document.getElementById("dayList"),
     7	  apiKey: document.getElementById("apiKey"),
     8	  model: document.getElementById("model"),
     9	  endpoint: document.getElementById("endpoint"),
    10	  wordInput: document.getElementById("wordInput"),
    11	  generateBtn: document.getElementById("generateBtn"),
    12	  clearBtn: document.getElementById("clearBtn"),
    13	  status: document.getElementById("status"),
    14	  result: document.getElementById("result"),
    15	  vocabBody: document.getElementById("vocabBody"),
    16	  quizList: document.getElementById("quizList"),
    17	  notesList: document.getElementById("notesList"),
    18	  exportBtn: document.getElementById("exportBtn"),
    19	  dayItemTemplate: document.getElementById("dayItemTemplate")
    20	};
    21	
    22	init();
    23	
    24	function init() {
    25	  els.studyDate.valueAsDate = new Date();
    26	  bindEvents();
    27	  renderDayList();
    28	}
    29	
    30	function bindEvents() {
    31	  els.generateBtn.addEventListener("click", onGenerate);
    32	  els.clearBtn.addEventListener("click", () => {
    33	    els.wordInput.value = "";
    34	    setStatus("Đã xóa form.");
    35	  });
    36	  els.loadDayBtn.addEventListener("click", () => loadDay(els.studyDate.value));
    37	  els.exportBtn.addEventListener("click", exportData);
    38	}
    39	
    40	function parseWords(raw) {
    41	  return raw
    42	    .split(/[\n,]/)
    43	    .map((w) => w.trim())
    44	    .filter(Boolean);
    45	}
    46	
    47	async function onGenerate() {
    48	  const dateKey = els.studyDate.value;
    49	  if (!dateKey) {
    50	    setStatus("Vui lòng chọn ngày học.", true);
    51	    return;
    52	  }
    53	
    54	  const words = parseWords(els.wordInput.value);
    55	  if (!words.length) {
    56	    setStatus("Bạn chưa nhập từ mới.", true);
    57	    return;
    58	  }
    59	
    60	  if (words.length > 20) {
    61	    setStatus("Mỗi ngày tối đa 20 từ. Vui lòng giảm số lượng từ.", true);
    62	    return;
    63	  }
    64	
    65	  if (!els.apiKey.value.trim()) {
    66	    setStatus("Vui lòng nhập API Key để AI phân tích chuẩn nghĩa từ.", true);
    67	    return;
    68	  }
    69	
    70	  setStatus("Đang gọi AI để tạo bảng học...");
    71	  els.generateBtn.disabled = true;
    72	
    73	  try {
    74	    const aiData = await callAI(words);
    75	    const payload = {
    76	      date: dateKey,
    77	      words,
    78	      generatedAt: new Date().toISOString(),
    79	      result: aiData
    80	    };
    81	
    82	    saveDay(payload);
    83	    renderResult(aiData);
    84	    renderDayList();
    85	    setStatus(`Đã tạo xong folder ngày ${dateKey} với ${words.length} từ.`);
    86	  } catch (error) {
    87	    setStatus(`Lỗi khi tạo dữ liệu: ${error.message}`, true);
    88	  } finally {
    89	    els.generateBtn.disabled = false;
    90	  }
    91	}
    92	
    93	async function callAI(words) {
    94	  const endpoint = els.endpoint.value.trim();
    95	  const model = els.model.value.trim() || "gpt-4o-mini";
    96	  const apiKey = els.apiKey.value.trim();
    97	
    98	  const systemPrompt = `Bạn là giáo viên tiếng Đức cho người Việt. Hãy trả về JSON hợp lệ, chính xác ngữ nghĩa.`;
    99	  const userPrompt = `Dữ liệu từ mới: ${JSON.stringify(words)}
   100	Yêu cầu trả về JSON object với schema:
   101	{
   102	  "entries": [
   103	    {
   104	      "word": "string",
   105	      "partOfSpeech": "noun|verb|other",
   106	      "nounInfo": {"article": "der|die|das|", "plural": "string"},
   107	      "vietnameseMeaning": "string",
   108	      "simpleGerman": "string",
   109	      "example": "string"
   110	    }
   111	  ],
   112	  "exercises": [
   113	    {
   114	      "title": "Bài tập 1 (10 từ đầu)",
   115	      "type": "fill_blank|choose_word",
   116	      "questions": ["string", "string", "..."]
   117	    }
   118	  ],
   119	  "notes": ["fact / từ đồng nghĩa / lưu ý nhầm lẫn nếu có"]
   120	}
   121	Nguyên tắc:
   122	- Giữ đúng thứ tự từ đầu vào.
   123	- Danh từ phải có giống + số nhiều.
   124	- Nghĩa tiếng Việt phải chuẩn và tự nhiên.
   125	- simpleGerman phải dễ hiểu cho người học A1-A2.
   126	- Cứ mỗi 10 từ tạo 1 bài tập (dạng điền chỗ trống hoặc chọn từ phù hợp).
   127	- Nếu không chắc loại từ, dùng other.
   128	- Chỉ trả JSON, không markdown.`;
   129	
   130	  const res = await fetch(endpoint, {
   131	    method: "POST",
   132	    headers: {
   133	      "Content-Type": "application/json",
   134	      Authorization: `Bearer ${apiKey}`
   135	    },
   136	    body: JSON.stringify({
   137	      model,
   138	      messages: [
   139	        { role: "system", content: systemPrompt },
   140	        { role: "user", content: userPrompt }
   141	      ],
   142	      temperature: 0.2,
   143	      response_format: { type: "json_object" }
   144	    })
   145	  });
   146	
   147	  if (!res.ok) {
   148	    const text = await res.text();
   149	    throw new Error(`HTTP ${res.status}: ${text.slice(0, 300)}`);
   150	  }
   151	
   152	  const json = await res.json();
   153	  const content = json?.choices?.[0]?.message?.content;
   154	  if (!content) {
   155	    throw new Error("AI không trả nội dung.");
   156	  }
   157	
   158	  let parsed;
   159	  try {
   160	    parsed = JSON.parse(content);
   161	  } catch {
   162	    throw new Error("AI trả về không phải JSON hợp lệ.");
   163	  }
   164	
   165	  if (!Array.isArray(parsed.entries) || !Array.isArray(parsed.exercises)) {
   166	    throw new Error("JSON thiếu entries hoặc exercises.");
   167	  }
   168	
   169	  return parsed;
   170	}
   171	
   172	function renderResult(data) {
   173	  els.result.classList.remove("hidden");
   174	  els.vocabBody.innerHTML = "";
   175	  els.quizList.innerHTML = "";
   176	  els.notesList.innerHTML = "";
   177	
   178	  data.entries.forEach((entry, idx) => {
   179	    const tr = document.createElement("tr");
   180	    const nounText = entry.partOfSpeech === "noun"
   181	      ? `${entry.nounInfo?.article || ""} | ${entry.nounInfo?.plural || "(chưa có)"}`
   182	      : "-";
   183	
   184	    tr.innerHTML = `
   185	      <td>${idx + 1}</td>
   186	      <td>${escapeHtml(entry.word || "")}</td>
   187	      <td>${escapeHtml(entry.partOfSpeech || "other")}</td>
   188	      <td>${escapeHtml(nounText)}</td>
   189	      <td>${escapeHtml(entry.vietnameseMeaning || "")}</td>
   190	      <td>${escapeHtml(entry.simpleGerman || "")}</td>
   191	      <td>${escapeHtml(entry.example || "")}</td>
   192	    `;
   193	    els.vocabBody.appendChild(tr);
   194	  });
   195	
   196	  data.exercises.forEach((ex, i) => {
   197	    const card = document.createElement("article");
   198	    const questions = (ex.questions || []).map((q) => `<li>${escapeHtml(q)}</li>`).join("");
   199	    card.innerHTML = `
   200	      <h4>${i + 1}. ${escapeHtml(ex.title || "Bài tập")}</h4>
   201	      <p><strong>Loại:</strong> ${escapeHtml(ex.type || "")}</p>
   202	      <ol>${questions}</ol>
   203	    `;
   204	    els.quizList.appendChild(card);
   205	  });
   206	
   207	  (data.notes || []).forEach((note) => {
   208	    const li = document.createElement("li");
   209	    li.textContent = note;
   210	    els.notesList.appendChild(li);
   211	  });
   212	}
   213	
   214	function getDaysData() {
   215	  try {
   216	    return JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
   217	  } catch {
   218	    return {};
   219	  }
   220	}
   221	
   222	function saveDay(payload) {
   223	  const all = getDaysData();
   224	  all[payload.date] = payload;
   225	  localStorage.setItem(STORAGE_KEY, JSON.stringify(all));
   226	}
   227	
   228	function loadDay(dateKey) {
   229	  if (!dateKey) return;
   230	  const all = getDaysData();
   231	  const day = all[dateKey];
   232	  if (!day) {
   233	    setStatus(`Chưa có dữ liệu cho ngày ${dateKey}.`, true);
   234	    return;
   235	  }
   236	
   237	  els.wordInput.value = day.words.join("\n");
   238	  renderResult(day.result);
   239	  setStatus(`Đã mở folder ngày ${dateKey}.`);
   240	}
   241	
   242	function renderDayList() {
   243	  const all = getDaysData();
   244	  const dates = Object.keys(all).sort((a, b) => (a < b ? 1 : -1));
   245	  els.dayList.innerHTML = "";
   246	
   247	  dates.forEach((dateKey) => {
   248	    const node = els.dayItemTemplate.content.firstElementChild.cloneNode(true);
   249	    const btn = node.querySelector(".open-day");
   250	    const count = all[dateKey]?.words?.length || 0;
   251	    btn.textContent = `${dateKey} — ${count} từ`;
   252	    btn.addEventListener("click", () => {
   253	      els.studyDate.value = dateKey;
   254	      loadDay(dateKey);
   255	    });
   256	    els.dayList.appendChild(node);
   257	  });
   258	}
   259	
   260	function exportData() {
   261	  const data = getDaysData();
   262	  const blob = new Blob([JSON.stringify(data, null, 2)], { type: "application/json" });
   263	  const url = URL.createObjectURL(blob);
   264	
   265	  const a = document.createElement("a");
   266	  a.href = url;
   267	  a.download = `deutsch-vocab-ai-${new Date().toISOString().slice(0, 10)}.json`;
   268	  a.click();
   269	
   270	  URL.revokeObjectURL(url);
   271	  setStatus("Đã xuất dữ liệu JSON.");
   272	}
   273	
   274	function setStatus(message, isError = false) {
   275	  els.status.textContent = message;
   276	  els.status.style.color = isError ? "#b42318" : "#5e6b85";
   277	}
   278	
   279	function escapeHtml(value) {
   280	  return String(value)
   281	    .replace(/&/g, "&amp;")
   282	    .replace(/</g, "&lt;")
   283	    .replace(/>/g, "&gt;")
   284	    .replace(/\"/g, "&quot;")
   285	    .replace(/'/g, "&#039;");
   286	}
     1	:root {
     2	  --bg: #f6f8fc;
     3	  --panel: #ffffff;
     4	  --line: #dfe6f0;
     5	  --text: #13213f;
     6	  --muted: #5e6b85;
     7	  --primary: #2f5bd3;
     8	  --primary-hover: #2349ad;
     9	}
    10	
    11	* { box-sizing: border-box; }
    12	body {
    13	  margin: 0;
    14	  font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    15	  color: var(--text);
    16	  background: var(--bg);
    17	}
    18	
    19	header {
    20	  padding: 20px;
    21	  background: linear-gradient(120deg, #2f5bd3, #6b8cff);
    22	  color: white;
    23	}
    24	header h1 { margin: 0 0 8px 0; }
    25	header p { margin: 0; opacity: 0.95; }
    26	
    27	main {
    28	  display: grid;
    29	  grid-template-columns: 320px 1fr;
    30	  gap: 16px;
    31	  padding: 16px;
    32	}
    33	
    34	.panel {
    35	  background: var(--panel);
    36	  border: 1px solid var(--line);
    37	  border-radius: 12px;
    38	  padding: 16px;
    39	}
    40	
    41	h2, h3 { margin-top: 0; }
    42	
    43	label { display: block; font-weight: 600; margin-bottom: 10px; }
    44	input, textarea, button {
    45	  width: 100%;
    46	  margin-top: 6px;
    47	  border-radius: 8px;
    48	  border: 1px solid #c8d4e4;
    49	  padding: 10px;
    50	  font-size: 14px;
    51	}
    52	
    53	textarea { resize: vertical; }
    54	
    55	button {
    56	  cursor: pointer;
    57	  background: var(--primary);
    58	  color: white;
    59	  border: 0;
    60	  font-weight: 600;
    61	}
    62	button:hover { background: var(--primary-hover); }
    63	button.secondary {
    64	  background: #e7ecf7;
    65	  color: #2d3e65;
    66	}
    67	button.secondary:hover { background: #dbe4f4; }
    68	
    69	.grid-two {
    70	  display: grid;
    71	  grid-template-columns: 1fr 1fr;
    72	  gap: 12px;
    73	}
    74	
    75	.history-controls {
    76	  display: grid;
    77	  gap: 8px;
    78	}
    79	
    80	#dayList {
    81	  list-style: none;
    82	  padding: 0;
    83	  margin: 14px 0;
    84	  max-height: 320px;
    85	  overflow: auto;
    86	}
    87	#dayList .open-day {
    88	  text-align: left;
    89	  margin-bottom: 8px;
    90	}
    91	
    92	.actions {
    93	  display: flex;
    94	  gap: 10px;
    95	}
    96	.actions button { flex: 1; }
    97	
    98	.status { min-height: 20px; color: var(--muted); }
    99	.hint { color: var(--muted); }
   100	.hidden { display: none; }
   101	
   102	#result { margin: 0 16px 16px; }
   103	.table-wrap { overflow-x: auto; }
   104	
   105	table {
   106	  width: 100%;
   107	  border-collapse: collapse;
   108	  font-size: 14px;
   109	}
   110	th, td {
   111	  border: 1px solid var(--line);
   112	  padding: 10px;
   113	  vertical-align: top;
   114	}
   115	th { background: #f0f4fc; }
   116	
   117	#quizList article {
   118	  border: 1px solid var(--line);
   119	  border-radius: 10px;
   120	  padding: 10px 12px;
   121	  margin-bottom: 8px;
   122	  background: #fbfcff;
   123	}
   124	
   125	@media (max-width: 920px) {
   126	  main { grid-template-columns: 1fr; }
   127	  .grid-two { grid-template-columns: 1fr; }
   128	}
     1	# Deutsch Vocab AI Coach
     2	
     3	Web app học từ vựng tiếng Đức tích hợp AI cho người Việt.
     4	
     5	## Tính năng chính
     6	
     7	- Nhập danh sách từ mới tiếng Đức (mỗi ngày tối đa **20 từ**).
     8	- AI tạo bảng học gồm:
     9	  - Loại từ.
    10	  - Nếu là danh từ: giống từ + dạng số nhiều.
    11	  - Nghĩa tiếng Việt chính xác.
    12	  - Giải thích bằng **einfache Deutsch**.
    13	  - Ví dụ cho từng từ.
    14	- Cứ mỗi **10 từ** tạo **1 bài tập vận dụng** (điền chỗ trống/chọn từ phù hợp).
    15	- Kèm phần **Fact / từ đồng nghĩa / lưu ý nhầm lẫn**.
    16	- Mỗi ngày học lưu thành một “folder” riêng trong localStorage, có thể mở lại và xuất JSON.
    17	
    18	## Chạy ứng dụng
    19	
    20	Bạn có thể mở trực tiếp `index.html` hoặc chạy local server:
    21	
    22	```bash
    23	python3 -m http.server 4173
    24	```
    25	
    26	Sau đó truy cập: `http://localhost:4173`
    27	
    28	## Cấu hình AI
    29	
    30	Ứng dụng dùng endpoint OpenAI-compatible (mặc định):
    31	
    32	- Endpoint: `https://api.openai.com/v1/chat/completions`
    33	- Nhập API Key và model trước khi bấm **Tạo bảng học với AI**.
    34	
    35	> Lưu ý: Không có API key thì app sẽ không gọi AI được.
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'nl -ba app.js | sed -n '"'"'1,220p'"'"''
1	const STORAGE_KEY = "de_vocab_ai_days_v1";
     2	
     3	const els = {
     4	  studyDate: document.getElementById("studyDate"),
     5	  loadDayBtn: document.getElementById("loadDayBtn"),
     6	  dayList: document.getElementById("dayList"),
     7	  apiKey: document.getElementById("apiKey"),
     8	  model: document.getElementById("model"),
     9	  endpoint: document.getElementById("endpoint"),
    10	  wordInput: document.getElementById("wordInput"),
    11	  generateBtn: document.getElementById("generateBtn"),
    12	  clearBtn: document.getElementById("clearBtn"),
    13	  status: document.getElementById("status"),
    14	  result: document.getElementById("result"),
    15	  vocabBody: document.getElementById("vocabBody"),
    16	  quizList: document.getElementById("quizList"),
    17	  notesList: document.getElementById("notesList"),
    18	  exportBtn: document.getElementById("exportBtn"),
    19	  dayItemTemplate: document.getElementById("dayItemTemplate")
    20	};
    21	
    22	init();
    23	
    24	function init() {
    25	  els.studyDate.valueAsDate = new Date();
    26	  bindEvents();
    27	  renderDayList();
    28	}
    29	
    30	function bindEvents() {
    31	  els.generateBtn.addEventListener("click", onGenerate);
    32	  els.clearBtn.addEventListener("click", () => {
    33	    els.wordInput.value = "";
    34	    setStatus("Đã xóa form.");
    35	  });
    36	  els.loadDayBtn.addEventListener("click", () => loadDay(els.studyDate.value));
    37	  els.exportBtn.addEventListener("click", exportData);
    38	}
    39	
    40	function parseWords(raw) {
    41	  return raw
    42	    .split(/[\n,]/)
    43	    .map((w) => w.trim())
    44	    .filter(Boolean);
    45	}
    46	
    47	async function onGenerate() {
    48	  const dateKey = els.studyDate.value;
    49	  if (!dateKey) {
    50	    setStatus("Vui lòng chọn ngày học.", true);
    51	    return;
    52	  }
    53	
    54	  const words = parseWords(els.wordInput.value);
    55	  if (!words.length) {
    56	    setStatus("Bạn chưa nhập từ mới.", true);
    57	    return;
    58	  }
    59	
    60	  if (words.length > 20) {
    61	    setStatus("Mỗi ngày tối đa 20 từ. Vui lòng giảm số lượng từ.", true);
    62	    return;
    63	  }
    64	
    65	  if (!els.apiKey.value.trim()) {
    66	    setStatus("Vui lòng nhập API Key để AI phân tích chuẩn nghĩa từ.", true);
    67	    return;
    68	  }
    69	
    70	  setStatus("Đang gọi AI để tạo bảng học...");
    71	  els.generateBtn.disabled = true;
    72	
    73	  try {
    74	    const aiData = await callAI(words);
    75	    const payload = {
    76	      date: dateKey,
    77	      words,
    78	      generatedAt: new Date().toISOString(),
    79	      result: aiData
    80	    };
    81	
    82	    saveDay(payload);
    83	    renderResult(aiData);
    84	    renderDayList();
    85	    setStatus(`Đã tạo xong folder ngày ${dateKey} với ${words.length} t.`);
    86	  } catch (error) {
    87	    setStatus(`Lỗi khi tạo dữ liệu: ${error.message}`, true);
    88	  } finally {
    89	    els.generateBtn.disabled = false;
    90	  }
    91	}
    92	
    93	async function callAI(words) {
    94	  const endpoint = els.endpoint.value.trim();
    95	  const model = els.model.value.trim() || "gpt-4o-mini";
    96	  const apiKey = els.apiKey.value.trim();
    97	
    98	  const systemPrompt = `Bạn là giáo viên tiếng Đức cho người Việt. Hãy trả về JSON hợp lệ, chính xác ngữ nghĩa.`;
    99	  const userPrompt = `Dữ liệu từ mới: ${JSON.stringify(words)}
   100	Yêu cầu trả về JSON object với schema:
   101	{
   102	  "entries": [
   103	    {
   104	      "word": "string",
   105	      "partOfSpeech": "noun|verb|other",
   106	      "nounInfo": {"article": "der|die|das|", "plural": "string"},
   107	      "vietnameseMeaning": "string",
   108	      "simpleGerman": "string",
   109	      "example": "string"
   110	    }
   111	  ],
   112	  "exercises": [
   113	    {
   114	      "title": "Bài tập 1 (10 từ đầu)",
   115	      "type": "fill_blank|choose_word",
   116	      "questions": ["string", "string", "..."]
   117	    }
   118	  ],
   119	  "notes": ["fact / từ đồng nghĩa / lưu ý nhầm lẫn nếu có"]
   120	}
   121	Nguyên tắc:
   122	- Giữ đúng thứ tự từ đầu vào.
   123	- Danh từ phải có giống + số nhiều.
   124	- Nghĩa tiếng Việt phải chuẩn và tự nhiên.
   125	- simpleGerman phải dễ hiểu cho người học A1-A2.
   126	- Cứ mỗi 10 từ tạo 1 bài tập (dạng điền chỗ trống hoặc chọn từ phù hợp).
   127	- Nếu không chắc loại từ, dùng other.
   128	- Chỉ trả JSON, không markdown.`;
   129	
   130	  const res = await fetch(endpoint, {
   131	    method: "POST",
   132	    headers: {
   133	      "Content-Type": "application/json",
   134	      Authorization: `Bearer ${apiKey}`
   135	    },
   136	    body: JSON.stringify({
   137	      model,
   138	      messages: [
   139	        { role: "system", content: systemPrompt },
   140	        { role: "user", content: userPrompt }
   141	      ],
   142	      temperature: 0.2,
   143	      response_format: { type: "json_object" }
   144	    })
   145	  });
   146	
   147	  if (!res.ok) {
   148	    const text = await res.text();
   149	    throw new Error(`HTTP ${res.status}: ${text.slice(0, 300)}`);
   150	  }
   151	
   152	  const json = await res.json();
   153	  const content = json?.choices?.[0]?.message?.content;
   154	  if (!content) {
   155	    throw new Error("AI không trả nội dung.");
   156	  }
   157	
   158	  let parsed;
   159	  try {
   160	    parsed = JSON.parse(content);
   161	  } catch {
   162	    throw new Error("AI trả về không phải JSON hợp lệ.");
   163	  }
   164	
   165	  if (!Array.isArray(parsed.entries) || !Array.isArray(parsed.exercises)) {
   166	    throw new Error("JSON thiếu entries hoặc exercises.");
   167	  }
   168	
   169	  return parsed;
   170	}
   171	
   172	function renderResult(data) {
   173	  els.result.classList.remove("hidden");
   174	  els.vocabBody.innerHTML = "";
   175	  els.quizList.innerHTML = "";
   176	  els.notesList.innerHTML = "";
   177	
   178	  data.entries.forEach((entry, idx) => {
   179	    const tr = document.createElement("tr");
   180	    const nounText = entry.partOfSpeech === "noun"
   181	      ? `${entry.nounInfo?.article || ""} | ${entry.nounInfo?.plural || "(chưa có)"}`
   182	      : "-";
   183	
   184	    tr.innerHTML = `
   185	      <td>${idx + 1}</td>
   186	      <td>${escapeHtml(entry.word || "")}</td>
   187	      <td>${escapeHtml(entry.partOfSpeech || "other")}</td>
   188	      <td>${escapeHtml(nounText)}</td>
   189	      <td>${escapeHtml(entry.vietnameseMeaning || "")}</td>
   190	      <td>${escapeHtml(entry.simpleGerman || "")}</td>
   191	      <td>${escapeHtml(entry.example || "")}</td>
   192	    `;
   193	    els.vocabBody.appendChild(tr);
   194	  });
   195	
   196	  data.exercises.forEach((ex, i) => {
   197	    const card = document.createElement("article");
   198	    const questions = (ex.questions || []).map((q) => `<li>${escapeHtml(q)}</li>`).join("");
   199	    card.innerHTML = `
   200	      <h4>${i + 1}. ${escapeHtml(ex.title || "Bài tập")}</h4>
   201	      <p><strong>Loại:</strong> ${escapeHtml(ex.type || "")}</p>
   202	      <ol>${questions}</ol>
   203	    `;
   204	    els.quizList.appendChild(card);
   205	  });
   206	
   207	  (data.notes || []).forEach((note) => {
   208	    const li = document.createElement("li");
   209	    li.textContent = note;
   210	    els.notesList.appendChild(li);
   211	  });
   212	}
   213	
   214	function getDaysData() {
   215	  try {
   216	    return JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
   217	  } catch {
   218	    return {};
   219	  }
   220	}
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'nl -ba app.js | sed -n '"'"'220,320p'"'"''
220	}
   221	
   222	function saveDay(payload) {
   223	  const all = getDaysData();
   224	  all[payload.date] = payload;
   225	  localStorage.setItem(STORAGE_KEY, JSON.stringify(all));
   226	}
   227	
   228	function loadDay(dateKey) {
   229	  if (!dateKey) return;
   230	  const all = getDaysData();
   231	  const day = all[dateKey];
   232	  if (!day) {
   233	    setStatus(`Chưa có dữ liệu cho ngày ${dateKey}.`, true);
   234	    return;
   235	  }
   236	
   237	  els.wordInput.value = day.words.join("\n");
   238	  renderResult(day.result);
   239	  setStatus(`Đã mở folder ngày ${dateKey}.`);
   240	}
   241	
   242	function renderDayList() {
   243	  const all = getDaysData();
   244	  const dates = Object.keys(all).sort((a, b) => (a < b ? 1 : -1));
   245	  els.dayList.innerHTML = "";
   246	
   247	  dates.forEach((dateKey) => {
   248	    const node = els.dayItemTemplate.content.firstElementChild.cloneNode(true);
   249	    const btn = node.querySelector(".open-day");
   250	    const count = all[dateKey]?.words?.length || 0;
   251	    btn.textContent = `${dateKey} — ${count} từ`;
   252	    btn.addEventListener("click", () => {
   253	      els.studyDate.value = dateKey;
   254	      loadDay(dateKey);
   255	    });
   256	    els.dayList.appendChild(node);
   257	  });
   258	}
   259	
   260	function exportData() {
   261	  const data = getDaysData();
   262	  const blob = new Blob([JSON.stringify(data, null, 2)], { type: "application/json" });
   263	  const url = URL.createObjectURL(blob);
   264	
   265	  const a = document.createElement("a");
   266	  a.href = url;
   267	  a.download = `deutsch-vocab-ai-${new Date().toISOString().slice(0, 10)}.json`;
   268	  a.click();
   269	
   270	  URL.revokeObjectURL(url);
   271	  setStatus("Đã xuất dữ liệu JSON.");
   272	}
   273	
   274	function setStatus(message, isError = false) {
   275	  els.status.textContent = message;
   276	  els.status.style.color = isError ? "#b42318" : "#5e6b85";
   277	}
   278	
   279	function escapeHtml(value) {
   280	  return String(value)
   281	    .replace(/&/g, "&amp;")
   282	    .replace(/</g, "&lt;")
   283	    .replace(/>/g, "&gt;")
   284	    .replace(/\"/g, "&quot;")
   285	    .replace(/'/g, "&#039;");
   286	}
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'node --check app.js'
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'python3 -m http.server 4173 >/tmp/http.log 2>&1 & pid=$!; sleep 1; curl -I http://127.0.0.1:4173; kill $pid'
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0  3054    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.10.19
Date: Mon, 23 Feb 2026 13:32:32 GMT
Content-type: text/html
Content-Length: 3054
Last-Modified: Mon, 23 Feb 2026 13:30:53 GMT
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'git add README.md index.html styles.css app.js && git commit -m "feat: build German vocabulary AI learning web app"'
[work 5a3b7b3] feat: build German vocabulary AI learning web app
 4 files changed, 542 insertions(+), 1 deletion(-)
 create mode 100644 app.js
 create mode 100644 index.html
 create mode 100644 styles.css
/workspace/H-c-t-v-ng1$ /bin/bash -lc 'git status --short'
