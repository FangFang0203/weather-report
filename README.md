# weather-report
<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>台南天氣預報產生器</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    background: #f5f4f0;
    min-height: 100vh;
    display: flex;
    align-items: flex-start;
    justify-content: center;
    padding: 2rem 1rem;
  }

  .card {
    background: #fff;
    border-radius: 16px;
    padding: 2rem;
    width: 100%;
    max-width: 560px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  }

  h1 {
    font-size: 18px;
    font-weight: 600;
    color: #1a1a1a;
    margin-bottom: 4px;
  }

  .subtitle {
    font-size: 13px;
    color: #888;
    margin-bottom: 1.75rem;
  }

  .status {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    color: #888;
    margin-bottom: 1.25rem;
    min-height: 20px;
  }

  .status.ok { color: #2d7a4f; }
  .status.err { color: #c0392b; }
  .status.loading { color: #555; }

  .dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: #ccc;
    flex-shrink: 0;
  }
  .ok .dot { background: #2d7a4f; }
  .err .dot { background: #c0392b; }
  .loading .dot { background: #888; animation: pulse 1s ease-in-out infinite; }

  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.3} }
  @keyframes spin { from{transform:rotate(0)} to{transform:rotate(360deg)} }

  /* day buttons */
  .day-row {
    display: flex;
    gap: 6px;
    margin-bottom: 1.5rem;
    flex-wrap: wrap;
  }

  .day-row label {
    font-size: 12px;
    color: #999;
    align-self: center;
    margin-right: 2px;
  }

  .day-btn {
    padding: 6px 12px;
    font-size: 13px;
    border-radius: 8px;
    border: 1px solid #e0e0e0;
    background: #fafafa;
    color: #555;
    cursor: pointer;
    transition: all 0.15s;
  }

  .day-btn:hover { border-color: #bbb; background: #f0f0f0; }

  .day-btn.active {
    background: #1a1a1a;
    color: #fff;
    border-color: #1a1a1a;
    font-weight: 500;
  }

  /* fields */
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 1.5rem;
  }

  .field label {
    display: block;
    font-size: 12px;
    color: #888;
    margin-bottom: 5px;
    font-weight: 500;
    letter-spacing: 0.02em;
  }

  .field input {
    width: 100%;
    padding: 9px 12px;
    font-size: 14px;
    border: 1px solid #e5e5e5;
    border-radius: 8px;
    background: #fafafa;
    color: #1a1a1a;
    outline: none;
    transition: border-color 0.15s;
  }

  .field input:focus { border-color: #999; background: #fff; }
  .field input.filled { background: #fff; border-color: #d0d0d0; }

  /* api key row */
  .apikey-row {
    margin-bottom: 1.5rem;
  }

  .apikey-row label {
    display: block;
    font-size: 12px;
    color: #888;
    margin-bottom: 5px;
    font-weight: 500;
  }

  .apikey-row input {
    width: 100%;
    padding: 9px 12px;
    font-size: 13px;
    border: 1px solid #e5e5e5;
    border-radius: 8px;
    background: #fafafa;
    color: #1a1a1a;
    outline: none;
    font-family: monospace;
  }

  .apikey-row input:focus { border-color: #999; background: #fff; }

  /* buttons */
  .btn-row {
    display: flex;
    gap: 10px;
    margin-bottom: 1.5rem;
    flex-wrap: wrap;
  }

  .btn-primary {
    padding: 10px 24px;
    font-size: 14px;
    font-weight: 600;
    border-radius: 8px;
    border: none;
    background: #1a1a1a;
    color: #fff;
    cursor: pointer;
    transition: opacity 0.15s;
  }

  .btn-primary:hover { opacity: 0.85; }
  .btn-primary:disabled { opacity: 0.4; cursor: not-allowed; }

  .btn-secondary {
    padding: 10px 18px;
    font-size: 13px;
    border-radius: 8px;
    border: 1px solid #e0e0e0;
    background: #fff;
    color: #555;
    cursor: pointer;
    transition: all 0.15s;
  }

  .btn-secondary:hover { border-color: #bbb; background: #f5f5f5; }

  /* output */
  .output {
    display: none;
    background: #f8f7f3;
    border-radius: 10px;
    padding: 1.25rem;
    border: 1px solid #e8e7e2;
  }

  .output-label {
    font-size: 11px;
    color: #aaa;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin-bottom: 10px;
    font-weight: 600;
  }

  .output-text {
    font-size: 15px;
    line-height: 1.85;
    color: #1a1a1a;
    white-space: pre-line;
  }

  .copy-btn {
    margin-top: 12px;
    padding: 7px 16px;
    font-size: 13px;
    border-radius: 7px;
    border: 1px solid #ddd;
    background: #fff;
    color: #444;
    cursor: pointer;
  }

  .copy-btn:hover { background: #f5f5f5; }

  .divider {
    border: none;
    border-top: 1px solid #f0f0f0;
    margin: 1.5rem 0;
  }

  .hint {
    font-size: 12px;
    color: #aaa;
    margin-top: 8px;
    line-height: 1.6;
  }

  .hint a { color: #555; }
</style>
</head>
<body>
<div class="card">
  <h1>台南天氣預報產生器</h1>
  <p class="subtitle">自動抓取中央氣象署資料，一鍵產生預報文字</p>

  <div class="apikey-row">
    <label>Anthropic API Key</label>
    <input type="password" id="apikey" placeholder="sk-ant-..." />
    <p class="hint">前往 <a href="https://console.anthropic.com/settings/keys" target="_blank">console.anthropic.com</a> 取得 API Key。輸入後存於瀏覽器本機，不會上傳。</p>
  </div>

  <hr class="divider" />

  <div id="status-bar" class="status">
    <span class="dot"></span>
    <span id="status-text">請輸入 API Key 後選擇日期</span>
  </div>

  <div class="day-row">
    <label>星期</label>
    <button class="day-btn" onclick="selectDay(0)" id="btn-0">日</button>
    <button class="day-btn" onclick="selectDay(1)" id="btn-1">一</button>
    <button class="day-btn" onclick="selectDay(2)" id="btn-2">二</button>
    <button class="day-btn" onclick="selectDay(3)" id="btn-3">三</button>
    <button class="day-btn" onclick="selectDay(4)" id="btn-4">四</button>
    <button class="day-btn" onclick="selectDay(5)" id="btn-5">五</button>
    <button class="day-btn" onclick="selectDay(6)" id="btn-6">六</button>
  </div>

  <div class="grid">
    <div class="field">
      <label>日期</label>
      <input type="text" id="date" placeholder="6/10" />
    </div>
    <div class="field">
      <label>天氣狀況</label>
      <input type="text" id="weather" placeholder="自動填入..." />
    </div>
    <div class="field">
      <label>天氣系統</label>
      <input type="text" id="system" placeholder="自動填入..." />
    </div>
    <div class="field">
      <label>特別注意事項</label>
      <input type="text" id="warning" placeholder="自動填入..." />
    </div>
    <div class="field">
      <label>陣風等級</label>
      <input type="text" id="wind" placeholder="自動填入..." />
    </div>
    <div class="field">
      <label>安全建議（選填）</label>
      <input type="text" id="safety" placeholder="高空吊掛作業請加強防護" />
    </div>
  </div>

  <div class="btn-row">
    <button class="btn-primary" onclick="fetchWeather()" id="fetch-btn">抓取天氣</button>
    <button class="btn-secondary" onclick="generate()">產生預報</button>
  </div>

  <div class="output" id="output">
    <div class="output-label">預覽</div>
    <div class="output-text" id="result-text"></div>
    <button class="copy-btn" onclick="copyText()" id="copy-btn">複製</button>
  </div>
</div>

<script>
  let selectedDay = new Date().getDay();

  // 載入儲存的 API Key
  const saved = localStorage.getItem('anthropic_key');
  if (saved) document.getElementById('apikey').value = saved;

  document.getElementById('apikey').addEventListener('change', () => {
    localStorage.setItem('anthropic_key', document.getElementById('apikey').value.trim());
  });

  function setStatus(msg, state) {
    const bar = document.getElementById('status-bar');
    bar.className = 'status ' + (state || '');
    document.getElementById('status-text').textContent = msg;
  }

  function selectDay(d) {
    selectedDay = d;
    for (let i = 0; i <= 6; i++) {
      document.getElementById('btn-' + i).classList.toggle('active', i === d);
    }
    const now = new Date();
    const target = new Date(now);
    target.setDate(now.getDate() + (d - now.getDay()));
    document.getElementById('date').value = `${target.getMonth()+1}/${target.getDate()}`;
  }

  async function fetchWeather() {
    const key = document.getElementById('apikey').value.trim();
    if (!key) { setStatus('請先填入 Anthropic API Key', 'err'); return; }

    localStorage.setItem('anthropic_key', key);

    const dayNames = ['日','一','二','三','四','五','六'];
    const dateVal = document.getElementById('date').value;
    const now = new Date();
    const target = new Date(now);
    target.setDate(now.getDate() + (selectedDay - now.getDay()));
    const fullDate = `${target.getFullYear()}年${target.getMonth()+1}月${target.getDate()}日`;

    setStatus(`正在查詢台南市 ${dateVal} 天氣...`, 'loading');
    document.getElementById('fetch-btn').disabled = true;

    const prompt = `請搜尋台南市 ${fullDate}（週${dayNames[selectedDay]}）最新天氣預報。只回傳以下純 JSON，不得有其他文字：
{"weather":"天氣狀況（如：全天有陣雨）","system":"天氣系統（如：滯留鋒面與西南氣流）","warning":"注意事項（如：強風、午後雷陣雨）","wind":"風力（如：陣風 8-9 級，19-22 m/s）"}`;

    try {
      const res = await fetch('https://api.anthropic.com/v1/messages', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'x-api-key': key,
          'anthropic-version': '2023-06-01',
          'anthropic-dangerous-direct-browser-access': 'true'
        },
        body: JSON.stringify({
          model: 'claude-sonnet-4-20250514',
          max_tokens: 500,
          tools: [{ type: 'web_search_20250305', name: 'web_search' }],
          messages: [{ role: 'user', content: prompt }]
        })
      });

      if (!res.ok) {
        const err = await res.json();
        throw new Error(err.error?.message || `HTTP ${res.status}`);
      }

      const data = await res.json();
      const textBlock = data.content.find(b => b.type === 'text');
      if (!textBlock) throw new Error('未收到資料');

      const raw = textBlock.text.replace(/```json|```/g,'').trim();
      const parsed = JSON.parse(raw);

      ['weather','system','warning','wind'].forEach(k => {
        const el = document.getElementById(k);
        el.value = parsed[k] || '';
        el.classList.add('filled');
      });

      setStatus(`✓ 台南市 ${dateVal} 天氣已載入`, 'ok');
    } catch(e) {
      setStatus('抓取失敗：' + e.message, 'err');
    } finally {
      document.getElementById('fetch-btn').disabled = false;
    }
  }

  function generate() {
    const date    = document.getElementById('date').value || '?/?';
    const weather = document.getElementById('weather').value;
    const system  = document.getElementById('system').value;
    const warning = document.getElementById('warning').value;
    const wind    = document.getElementById('wind').value;
    const safety  = document.getElementById('safety').value;

    let text = `本週氣候更新\n受${system}影響，今天（${date}）${weather}。`;
    if (warning) text += `\n需特別注意${warning}`;
    if (wind)    text += `，傍晚前陣風可達 ${wind}`;
    if (warning || wind) text += '。';
    if (safety)  text += `\n若有高空或吊掛作業請務必加強安全防護。`;

    document.getElementById('result-text').textContent = text;
    document.getElementById('output').style.display = 'block';
  }

  function copyText() {
    const text = document.getElementById('result-text').textContent;
    navigator.clipboard.writeText(text).then(() => {
      const btn = document.getElementById('copy-btn');
      btn.textContent = '已複製 ✓';
      setTimeout(() => btn.textContent = '複製', 2000);
    });
  }

  // 預設選今天
  selectDay(selectedDay);
</script>
</body>
</html>
