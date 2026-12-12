<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>ASM TRADE - Pro Chart & Custom Script</title>
  <style>
    :root {
      --bg: #131722;
      --panel: #1e222d;
      --border: #2a2e39;
      --text: #d1d4dc;
      --muted: #787b86;
      --green: #089981;
      --red: #f23645;
      --blue: #2962ff;
      --gold: #f5b700;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Trebuchet MS", Roboto, sans-serif; }
    html, body { height: 100%; background: var(--bg); color: var(--text); overflow: hidden; display: flex; flex-direction: column; }

    /* Top Bar (TradingView Style) */
    .topbar {
      height: 40px; background: var(--bg); border-bottom: 1px solid var(--border);
      display: flex; align-items: center; justify-content: space-between; padding: 0 8px; gap: 6px; flex-shrink: 0;
    }
    .top-left { display: flex; align-items: center; gap: 6px; overflow-x: auto; scrollbar-width: none; }
    .top-left::-webkit-scrollbar { display: none; }
    .brand-tag { font-weight: 900; font-size: 13px; color: var(--gold); letter-spacing: 0.4px; white-space: nowrap; }
    .brand-tag span { color: #fff; }
    .sep { width: 1px; height: 20px; background: var(--border); flex-shrink: 0; }

    .tf-select, .sym-select {
      background: transparent; color: #fff; border: 1px solid transparent;
      font-size: 12px; font-weight: 700; padding: 4px 6px; border-radius: 4px; cursor: pointer;
    }
    .tf-select:hover, .sym-select:hover { background: var(--panel); }
    .tf-select option, .sym-select option { background: var(--panel); color: #fff; }

    .fx-btn {
      background: transparent; border: none; color: var(--text); font-size: 12px; font-weight: 600;
      padding: 4px 8px; border-radius: 4px; cursor: pointer; display: flex; align-items: center; gap: 4px; white-space: nowrap;
    }
    .fx-btn:hover { background: var(--panel); color: #fff; }
    .fx-btn strong { color: var(--gold); font-style: italic; font-family: serif; font-size: 14px; }

    .mode-pill {
      display: flex; background: var(--panel); border: 1px solid var(--border); border-radius: 4px; overflow: hidden; flex-shrink: 0;
    }
    .mode-pill button {
      border: none; background: transparent; color: var(--muted); font-size: 10px; font-weight: 800;
      padding: 4px 7px; cursor: pointer;
    }
    .mode-pill button.active.paper { background: var(--green); color: #fff; }
    .mode-pill button.active.live { background: var(--blue); color: #fff; }

    /* Main Workspace: Left Toolbar + Full Chart */
    .workspace { flex: 1; display: flex; position: relative; overflow: hidden; }

    .left-tools {
      width: 38px; background: var(--bg); border-right: 1px solid var(--border);
      display: flex; flex-direction: column; align-items: center; padding: 6px 0; gap: 6px; flex-shrink: 0;
    }
    .tool-btn {
      width: 28px; height: 28px; background: transparent; border: none; color: var(--muted);
      border-radius: 4px; font-size: 14px; cursor: pointer; display: flex; align-items: center; justify-content: center;
    }
    .tool-btn:hover, .tool-btn.active { background: var(--panel); color: var(--blue); }

    .chart-area { flex: 1; position: relative; background: var(--bg); overflow: hidden; touch-action: none; }
    canvas { display: block; width: 100%; height: 100%; }

    /* Floating OHLC & Indicator Legend (Top-Left of Chart) */
    .chart-hud {
      position: absolute; top: 8px; left: 10px; z-index: 5; pointer-events: none;
      font-size: 11px; line-height: 1.45;
    }
    .hud-title { font-size: 13px; font-weight: 700; color: #fff; }
    .hud-price { font-size: 12px; font-weight: 700; }
    .up { color: var(--green); }
    .down { color: var(--red); }
    .hud-inds { margin-top: 3px; display: flex; flex-direction: column; gap: 2px; pointer-events: auto; }
    .hud-ind-row {
      display: inline-flex; align-items: center; gap: 6px; background: rgba(19,23,34,0.72);
      padding: 1px 5px; border-radius: 3px; width: fit-content; font-size: 11px;
    }
    .hud-ind-row button {
      background: none; border: none; color: var(--muted); font-size: 10px; cursor: pointer; padding: 0 2px;
    }
    .hud-ind-row button:hover { color: #fff; }

    /* Timeframe Quick Strip (Bottom of Chart) */
    .tf-strip {
      position: absolute; bottom: 22px; left: 8px; z-index: 5;
      display: flex; gap: 2px; background: rgba(19,23,34,0.85); padding: 2px; border-radius: 4px; border: 1px solid var(--border);
    }
    .tf-chip {
      background: transparent; border: none; color: var(--muted); font-size: 10px; font-weight: 700;
      padding: 3px 6px; border-radius: 3px; cursor: pointer;
    }
    .tf-chip.active { background: var(--blue); color: #fff; }

    /* Scalper & F&O Bottom Bar (Matching Screenshot) */
    .scalper-bar {
      height: 44px; background: var(--bg); border-top: 1px solid var(--border);
      display: flex; align-items: center; justify-content: space-between; padding: 0 8px; gap: 6px; flex-shrink: 0;
    }
    .pnl-box { font-size: 12px; font-weight: 800; white-space: nowrap; }
    .qty-mini {
      width: 54px; background: var(--panel); border: 1px solid var(--border); color: #fff;
      padding: 4px 6px; border-radius: 4px; font-size: 12px; font-weight: 700; text-align: center;
    }
    .scalp-btns { display: flex; gap: 5px; }
    .btn-scalp-buy {
      background: var(--green); color: #fff; border: none; padding: 7px 12px;
      border-radius: 4px; font-size: 11px; font-weight: 800; cursor: pointer;
    }
    .btn-scalp-sell {
      background: var(--red); color: #fff; border: none; padding: 7px 12px;
      border-radius: 4px; font-size: 11px; font-weight: 800; cursor: pointer;
    }

    /* Bottom Navigation */
    .bottom-nav {
      height: 46px; background: var(--bg); border-top: 1px solid var(--border);
      display: flex; justify-content: space-around; align-items: center; flex-shrink: 0;
    }
    .nav-btn {
      background: none; border: none; color: var(--muted); font-size: 10px; font-weight: 700;
      display: flex; flex-direction: column; align-items: center; gap: 2px; cursor: pointer;
    }
    .nav-btn.active { color: var(--blue); }

    /* Overlays / Modals */
    .drawer {
      display: none; position: fixed; inset: 40px 0 46px 0; background: var(--bg);
      z-index: 30; overflow-y: auto; padding: 14px;
    }
    .drawer.open { display: block; }
    .card {
      background: var(--panel); border: 1px solid var(--border); border-radius: 6px;
      padding: 12px; margin-bottom: 12px;
    }
    .card-hdr {
      display: flex; justify-content: space-between; align-items: center;
      font-size: 13px; font-weight: 700; color: var(--gold); margin-bottom: 10px;
    }
    label { display: block; font-size: 11px; color: var(--muted); margin-bottom: 4px; }
    input, select, textarea {
      width: 100%; background: #131722; border: 1px solid var(--border); color: #fff;
      padding: 8px; border-radius: 4px; font-size: 12px; margin-bottom: 8px;
    }
    textarea.code-editor {
      font-family: "Courier New", monospace; font-size: 12px; color: #7ee787; line-height: 1.4;
    }
    .primary-btn {
      width: 100%; background: var(--blue); color: #fff; border: none; padding: 10px;
      border-radius: 4px; font-size: 12px; font-weight: 700; cursor: pointer;
    }
    .wl-row {
      display: flex; justify-content: space-between; padding: 10px 6px;
      border-bottom: 1px solid var(--border); cursor: pointer;
    }
    .wl-row:hover { background: #262b38; }
    table { width: 100%; border-collapse: collapse; font-size: 12px; }
    th, td { padding: 8px 4px; border-bottom: 1px solid var(--border); text-align: left; }
  </style>
</head>
<body>

  <!-- TOP BAR -->
  <div class="topbar">
    <div class="top-left">
      <div class="brand-tag">ASM <span>TRADE</span></div>
      <div class="sep"></div>
      <select id="symSelect" class="sym-select" onchange="onSymbolChange()">
        <option value="NIFTY 50">NIFTY 50</option>
        <option value="BANK NIFTY">BANK NIFTY</option>
        <option value="FINNIFTY">FINNIFTY</option>
        <option value="RELIANCE">RELIANCE</option>
        <option value="TCS">TCS</option>
        <option value="HDFCBANK">HDFCBANK</option>
        <option value="ICICIBANK">ICICIBANK</option>
        <option value="INFY">INFY</option>
        <option value="TATAMOTORS">TATAMOTORS</option>
        <option value="SBIN">SBIN</option>
      </select>
      <div class="sep"></div>
      <select id="tfSelect" class="tf-select" onchange="onTimeframeChange(this.value)">
        <option value="1m">1m</option>
        <option value="3m">3m</option>
        <option value="5m" selected>5m</option>
        <option value="15m">15m</option>
        <option value="30m">30m</option>
        <option value="1h">1H</option>
        <option value="4h">4H</option>
        <option value="1d">1D</option>
        <option value="1wk">1W</option>
      </select>
      <div class="sep"></div>
      <button class="fx-btn" onclick="openDrawer('drawerIndicators')"><strong>fx</strong> Indicators</button>
    </div>

    <div class="mode-pill">
      <button id="mPaper" class="active paper" onclick="setMode('PAPER')">PAPER</button>
      <button id="mLive" onclick="setMode('LIVE')">LIVE</button>
    </div>
  </div>

  <!-- MAIN CHART WORKSPACE -->
  <div class="workspace">
    <!-- Left Drawing Toolbar -->
    <div class="left-tools">
      <button class="tool-btn active" id="toolCross" onclick="setTool('CROSS')" title="Crosshair">✛</button>
      <button class="tool-btn" id="toolTrend" onclick="setTool('TREND')" title="Trend Line">╱</button>
      <button class="tool-btn" id="toolHline" onclick="setTool('HLINE')" title="Horizontal Ray">―</button>
      <button class="tool-btn" onclick="clearDrawings()" title="Clear Drawings">🗑</button>
      <button class="tool-btn" onclick="fetchMarketData()" title="Sync Real NSE Data">↻</button>
    </div>

    <!-- Full-Height Candlestick Canvas -->
    <div class="chart-area" id="chartContainer">
      <div class="chart-hud">
        <div class="hud-title" id="hudTitle">NIFTY 50 · 5m · NSE</div>
        <div class="hud-price up" id="hudPrice">25,921.80 +202.35 (+0.79%)</div>
        <div class="hud-inds" id="hudIndList"></div>
      </div>

      <canvas id="chartCanvas"></canvas>

      <!-- Quick Timeframe Switcher Chips -->
      <div class="tf-strip" id="tfStrip">
        <button class="tf-chip" onclick="onTimeframeChange('1m')">1m</button>
        <button class="tf-chip" onclick="onTimeframeChange('3m')">3m</button>
        <button class="tf-chip active" onclick="onTimeframeChange('5m')">5m</button>
        <button class="tf-chip" onclick="onTimeframeChange('15m')">15m</button>
        <button class="tf-chip" onclick="onTimeframeChange('30m')">30m</button>
        <button class="tf-chip" onclick="onTimeframeChange('1h')">1H</button>
        <button class="tf-chip" onclick="onTimeframeChange('4h')">4H</button>
        <button class="tf-chip" onclick="onTimeframeChange('1d')">1D</button>
        <button class="tf-chip" onclick="onTimeframeChange('1wk')">1W</button>
      </div>
    </div>
  </div>

  <!-- SCALPER / F&O QUICK EXECUTION BAR -->
  <div class="scalper-bar">
    <div class="pnl-box" id="scalpPnl">Bal: ₹1,00,000</div>
    <div style="display:flex;align-items:center;gap:4px;">
      <span style="font-size:10px;color:var(--muted);">Qty</span>
      <input type="number" id="scalpQty" class="qty-mini" value="50" min="1" />
    </div>
    <div class="scalp-btns">
      <button class="btn-scalp-buy" onclick="executeOrder('BUY')">BUY</button>
      <button class="btn-scalp-sell" onclick="executeOrder('SELL')">SELL</button>
    </div>
  </div>

  <!-- BOTTOM NAVIGATION -->
  <div class="bottom-nav">
    <button class="nav-btn" onclick="openDrawer('drawerWatchlist', this)"><span>⭐</span>Watchlist</button>
    <button class="nav-btn active" id="navChart" onclick="closeAllDrawers(this)"><span>📈</span>Chart</button>
    <button class="nav-btn" onclick="openDrawer('drawerIndicators', this)"><span>ƒx</span>Script</button>
    <button class="nav-btn" onclick="openDrawer('drawerPortfolio', this)"><span>💼</span>Portfolio</button>
    <button class="nav-btn" onclick="openDrawer('drawerBroker', this)"><span>🔌</span>Broker API</button>
  </div>

  <!-- DRAWER 1: CUSTOM INDICATOR SCRIPT EDITOR -->
  <div id="drawerIndicators" class="drawer">
    <div class="card">
      <div class="card-hdr">
        <span>Add Built-in or Custom Indicator Script</span>
        <button onclick="closeAllDrawers()" style="background:none;border:none;color:#fff;font-size:16px;">✕</button>
      </div>

      <label>Select Preset or Custom Script</label>
      <select id="presetSelect" onchange="loadPresetScript()">
        <option value="CUSTOM">-- Write My Own Custom Indicator Script --</option>
        <option value="EMA9">EMA 9 (Fast Moving Average)</option>
        <option value="EMA21">EMA 21 (Trend Moving Average)</option>
        <option value="EMA30">EMA 30 (Swing Moving Average)</option>
        <option value="VWAP">VWAP (Intraday Volume Weighted)</option>
        <option value="BB">Bollinger Bands (20, 2)</option>
        <option value="SUPERTREND">Supertrend (10, 3) Signal Line</option>
      </select>

      <label>Indicator Name</label>
      <input type="text" id="scriptName" value="My Custom EMA + Midpoint" />

      <label>Line Color</label>
      <input type="color" id="scriptColor" value="#00e5ff" style="height:34px;padding:2px;" />

      <label>Indicator Script (JavaScript — receives <code>candles</code> array, must return array of numbers or <code>{upper, lower}</code>)</label>
      <textarea id="scriptCode" class="code-editor" rows="9">// Available in each candle: c.open, c.high, c.low, c.close, c.vol
// Return an array of values matching candles.length
const length = 14;
const k = 2 / (length + 1);
let ema = candles[0].close;

return candles.map((c, i) => {
  ema = c.close * k + ema * (1 - k);
  return ema;
});</textarea>

      <button class="primary-btn" onclick="saveAndPlotScript()">Apply & Plot on Chart</button>
    </div>

    <div class="card">
      <div class="card-hdr"><span>Active Chart Scripts</span></div>
      <div id="savedScriptsList"></div>
    </div>
  </div>

  <!-- DRAWER 2: NSE WATCHLIST -->
  <div id="drawerWatchlist" class="drawer">
    <div class="card">
      <div class="card-hdr">
        <span>NSE Indices & Stocks</span>
        <button onclick="closeAllDrawers()" style="background:none;border:none;color:#fff;font-size:16px;">✕</button>
      </div>
      <div id="watchlistItems"></div>
    </div>
  </div>

  <!-- DRAWER 3: PORTFOLIO & POSITIONS -->
  <div id="drawerPortfolio" class="drawer">
    <div class="card">
      <div class="card-hdr">
        <span>Paper & Live Positions</span>
        <button onclick="resetPaper()" style="background:#2a2e39;color:#fff;border:none;padding:4px 8px;border-radius:4px;font-size:11px;">Reset ₹1L</button>
      </div>
      <table>
        <thead><tr><th>Symbol</th><th>Side</th><th>Qty</th><th>Entry</th><th>P&L</th><th></th></tr></thead>
        <tbody id="posBody"></tbody>
      </table>
    </div>
  </div>

  <!-- DRAWER 4: DHANHQ LIVE BROKER API -->
  <div id="drawerBroker" class="drawer">
    <div class="card">
      <div class="card-hdr">
        <span>DhanHQ Real-Money API Settings</span>
        <button onclick="closeAllDrawers()" style="background:none;border:none;color:#fff;font-size:16px;">✕</button>
      </div>
      <label>Dhan Client ID</label>
      <input type="text" id="cfgClientId" placeholder="1100XXXXXX" />
      <label>Dhan Access Token</label>
      <input type="password" id="cfgToken" placeholder="Paste daily DhanHQ token" />
      <label>Static IP Server URL (Oracle / AWS Bridge)</label>
      <input type="text" id="cfgBridge" placeholder="http://YOUR-STATIC-IP:8000/order" />
      <button class="primary-btn" onclick="saveBrokerCfg()">Save API Settings</button>
    </div>
  </div>

  <script>
    // --- SYMBOLS & TIMEFRAME CONFIG ---
    const SYMBOLS = {
      "NIFTY 50":   { yahoo: "%5ENSEI",              base: 25921.80, step: 10 },
      "BANK NIFTY": { yahoo: "%5ENSEBANK",           base: 53410.00, step: 25 },
      "FINNIFTY":   { yahoo: "NIFTY_FIN_SERVICE.NS", base: 24120.00, step: 10 },
      "RELIANCE":   { yahoo: "RELIANCE.NS",          base: 1295.40,  step: 2 },
      "TCS":        { yahoo: "TCS.NS",               base: 4120.00,  step: 5 },
      "HDFCBANK":   { yahoo: "HDFCBANK.NS",          base: 1745.00,  step: 2.5 },
      "ICICIBANK":  { yahoo: "ICICIBANK.NS",         base: 1288.00,  step: 2 },
      "INFY":       { yahoo: "INFY.NS",              base: 1890.00,  step: 2.5 },
      "TATAMOTORS": { yahoo: "TATAMOTORS.NS",        base: 795.00,   step: 1.5 },
      "SBIN":       { yahoo: "SBIN.NS",              base: 842.00,   step: 1.5 }
    };

    const TF_YAHOO = {
      "1m":  { interval: "1m",  range: "1d",  mult: 0.4 },
      "3m":  { interval: "5m",  range: "1d",  mult: 0.7 },
      "5m":  { interval: "5m",  range: "5d",  mult: 1.0 },
      "15m": { interval: "15m", range: "5d",  mult: 1.6 },
      "30m": { interval: "30m", range: "1mo", mult: 2.2 },
      "1h":  { interval: "60m", range: "1mo", mult: 3.0 },
      "4h":  { interval: "60m", range: "3mo", mult: 5.0 },
      "1d":  { interval: "1d",  range: "6mo", mult: 8.5 },
      "1wk": { interval: "1wk", range: "2y",  mult: 16.0 }
    };

    let currentSym = "NIFTY 50";
    let currentTf = "5m";
    let mode = "PAPER";
    let activeTool = "CROSS";
    let candles = [];
    let drawings = [];
    let tempLine = null;
    let crosshair = null;
    let balance = parseFloat(localStorage.getItem("asm_bal")) || 100000;
    let positions = JSON.parse(localStorage.getItem("asm_pos")) || [];

    // Default Custom Scripts
    let scripts = JSON.parse(localStorage.getItem("asm_scripts")) || [
      {
        id: 1, name: "EMA 9", color: "#00e5ff", enabled: true,
        code: "const k=2/10; let e=candles[0].close; return candles.map(c=>(e=c.close*k+e*(1-k)));"
      },
      {
        id: 2, name: "EMA 21", color: "#f5b700", enabled: true,
        code: "const k=2/22; let e=candles[0].close; return candles.map(c=>(e=c.close*k+e*(1-k)));"
      },
      {
        id: 3, name: "VWAP", color: "#e040fb", enabled: true,
        code: "let pv=0,v=0; return candles.map(c=>{const tp=(c.high+c.low+c.close)/3; pv+=tp*c.vol; v+=c.vol; return pv/v;});"
      }
    ];

    // --- FETCH REAL NSE DATA FOR SELECTED SYMBOL & TIMEFRAME ---
    async function fetchMarketData() {
      const symCfg = SYMBOLS[currentSym];
      const tfCfg = TF_YAHOO[currentTf];
      const url = `https://query1.finance.yahoo.com/v8/finance/chart/${symCfg.yahoo}?interval=${tfCfg.interval}&range=${tfCfg.range}`;
      const proxy = `https://api.allorigins.win/raw?url=${encodeURIComponent(url)}`;

      try {
        const res = await fetch(proxy);
        if (!res.ok) throw new Error("Network error");
        const json = await res.json();
        const result = json.chart.result[0];
        const q = result.indicators.quote[0];
        const ts = result.timestamp || [];

        const list = [];
        for (let i = 0; i < q.close.length; i++) {
          if (q.open[i] != null && q.close[i] != null) {
            const d = new Date((ts[i] || Date.now() / 1000) * 1000);
            const label = currentTf.includes("d") || currentTf.includes("wk")
              ? `${d.getDate()}/${d.getMonth() + 1}`
              : `${String(d.getHours()).padStart(2, "0")}:${String(d.getMinutes()).padStart(2, "0")}`;
            list.push({
              open: +q.open[i].toFixed(2),
              high: +q.high[i].toFixed(2),
              low: +q.low[i].toFixed(2),
              close: +q.close[i].toFixed(2),
              vol: q.volume[i] || 1500,
              time: label
            });
          }
        }
        if (list.length > 10) {
          candles = list.slice(-75);
          symCfg.base = result.meta.chartPreviousClose || candles[0].open;
          updateHud();
          renderChart();
          return;
        }
      } catch (e) {
        // Fallback realistic candles scaled by timeframe
      }
      generateFallbackCandles();
    }

    function generateFallbackCandles() {
      const symCfg = SYMBOLS[currentSym];
      const mult = TF_YAHOO[currentTf].mult;
      candles = [];
      let price = symCfg.base - symCfg.step * mult * 8;
      const now = Date.now();
      for (let i = 0; i < 70; i++) {
        const open = price;
        const chg = (Math.random() - 0.47) * symCfg.step * mult * 1.8;
        const close = +(open + chg).toFixed(2);
        const high = +(Math.max(open, close) + Math.random() * symCfg.step * mult * 0.8).toFixed(2);
        const low = +(Math.min(open, close) - Math.random() * symCfg.step * mult * 0.8).toFixed(2);
        const d = new Date(now - (70 - i) * 300000);
        const time = `${String(d.getHours()).padStart(2, "0")}:${String(d.getMinutes()).padStart(2, "0")}`;
        candles.push({ open, high, low, close, vol: Math.floor(1200 + Math.random() * 4000), time });
        price = close;
      }
      updateHud();
      renderChart();
    }

    // --- RUN USER INDICATOR SCRIPTS SAFELY ---
    function runScript(scriptObj) {
      try {
        const fn = new Function("candles", scriptObj.code);
        return fn(candles);
      } catch (err) {
        console.warn("Script error in " + scriptObj.name, err);
        return [];
      }
    }

    // --- TRADINGVIEW-STYLE FULL CANVAS CHART ---
    function renderChart() {
      const canvas = document.getElementById("chartCanvas");
      if (!canvas || candles.length === 0) return;

      const dpr = window.devicePixelRatio || 1;
      const rect = canvas.parentElement.getBoundingClientRect();
      canvas.width = rect.width * dpr;
      canvas.height = rect.height * dpr;
      const ctx = canvas.getContext("2d");
      ctx.scale(dpr, dpr);

      const W = rect.width;
      const H = rect.height;
      const axisW = 62;
      const timeH = 20;
      const cW = W - axisW;
      const cH = H - timeH;

      ctx.fillStyle = "#131722";
      ctx.fillRect(0, 0, W, H);

      // Min/Max calculation
      let minP = Infinity, maxP = -Infinity;
      candles.forEach(c => {
        if (c.low < minP) minP = c.low;
        if (c.high > maxP) maxP = c.high;
      });
      const pad = (maxP - minP) * 0.12 || 5;
      minP -= pad;
      maxP += pad;
      const range = maxP - minP;
      const toY = p => cH - ((p - minP) / range) * cH;
      const toP = y => maxP - (y / cH) * range;

      // Grid & Right Price Scale
      ctx.strokeStyle = "#1e222d";
      ctx.lineWidth = 1;
      ctx.fillStyle = "#787b86";
      ctx.font = "10px sans-serif";
      const rows = 8;
      for (let i = 0; i <= rows; i++) {
        const y = (cH / rows) * i;
        const val = maxP - (range / rows) * i;
        ctx.beginPath();
        ctx.moveTo(0, y);
        ctx.lineTo(cW, y);
        ctx.stroke();
        ctx.fillText(val.toFixed(2), cW + 5, y + 3);
      }

      // Vertical Grid & Time Axis
      const stepX = cW / candles.length;
      for (let i = 0; i < candles.length; i += 14) {
        const x = i * stepX + stepX / 2;
        ctx.beginPath();
        ctx.moveTo(x, 0);
        ctx.lineTo(x, cH);
        ctx.stroke();
        ctx.fillText(candles[i].time || "", x - 12, H - 6);
      }

      // Right & Bottom Axis Borders
      ctx.strokeStyle = "#2a2e39";
      ctx.beginPath();
      ctx.moveTo(cW, 0); ctx.lineTo(cW, H);
      ctx.moveTo(0, cH); ctx.lineTo(W, cH);
      ctx.stroke();

      // Draw Candlesticks
      const bodyW = Math.max(2, stepX * 0.68);
      candles.forEach((c, i) => {
        const x = i * stepX + stepX / 2;
        const up = c.close >= c.open;
        const col = up ? "#089981" : "#f23645";
        ctx.strokeStyle = col;
        ctx.fillStyle = col;

        ctx.beginPath();
        ctx.moveTo(x, toY(c.high));
        ctx.lineTo(x, toY(c.low));
        ctx.stroke();

        const y1 = toY(c.open);
        const y2 = toY(c.close);
        ctx.fillRect(x - bodyW / 2, Math.min(y1, y2), bodyW, Math.max(1.5, Math.abs(y2 - y1)));
      });

      // Draw Custom Indicator Scripts
      let hudHtml = "";
      scripts.filter(s => s.enabled).forEach(s => {
        const out = runScript(s);
        let latestVal = "";
        if (Array.isArray(out)) {
          plotLine(ctx, out, stepX, toY, s.color);
          const lastV = out[out.length - 1];
          if (typeof lastV === "number" && isFinite(lastV)) latestVal = lastV.toFixed(2);
        } else if (out && Array.isArray(out.upper) && Array.isArray(out.lower)) {
          plotLine(ctx, out.upper, stepX, toY, s.color);
          plotLine(ctx, out.lower, stepX, toY, s.color);
          const uLast = out.upper[out.upper.length - 1];
          if (typeof uLast === "number") latestVal = uLast.toFixed(2);
        }
        hudHtml += `
          <div class="hud-ind-row">
            <span style="color:${s.color};font-weight:700;">${s.name}</span>
            <span style="color:${s.color};">${latestVal}</span>
            <button onclick="toggleScript(${s.id})" title="Hide">👁</button>
          </div>`;
      });
      document.getElementById("hudIndList").innerHTML = hudHtml;

      // User Drawings (Trendlines & Horizontal Lines)
      [...drawings, ...(tempLine ? [tempLine] : [])].forEach(d => {
        ctx.strokeStyle = "#2962ff";
        ctx.lineWidth = 1.6;
        ctx.beginPath();
        if (d.type === "HLINE") {
          const y = toY(d.p1);
          ctx.moveTo(0, y); ctx.lineTo(cW, y);
        } else if (d.type === "TREND") {
          ctx.moveTo(d.x1, toY(d.p1));
          ctx.lineTo(d.x2, toY(d.p2));
        }
        ctx.stroke();
      });

      // Current Price Dashed Line & Right Price Pill
      const last = candles[candles.length - 1];
      const yLtp = toY(last.close);
      const ltpCol = last.close >= last.open ? "#089981" : "#f23645";
      ctx.save();
      ctx.setLineDash([3, 3]);
      ctx.strokeStyle = ltpCol;
      ctx.beginPath();
      ctx.moveTo(0, yLtp); ctx.lineTo(cW, yLtp);
      ctx.stroke();
      ctx.restore();

      ctx.fillStyle = ltpCol;
      ctx.fillRect(cW + 1, yLtp - 9, axisW - 2, 18);
      ctx.fillStyle = "#fff";
      ctx.font = "bold 10px sans-serif";
      ctx.fillText(last.close.toFixed(2), cW + 4, yLtp + 3);

      // Crosshair on touch/mouse
      if (crosshair && crosshair.x < cW && crosshair.y < cH) {
        ctx.save();
        ctx.setLineDash([4, 4]);
        ctx.strokeStyle = "#787b86";
        ctx.beginPath();
        ctx.moveTo(crosshair.x, 0); ctx.lineTo(crosshair.x, cH);
        ctx.moveTo(0, crosshair.y); ctx.lineTo(cW, crosshair.y);
        ctx.stroke();
        ctx.restore();

        const cp = toP(crosshair.y);
        ctx.fillStyle = "#363a45";
        ctx.fillRect(cW + 1, crosshair.y - 9, axisW - 2, 18);
        ctx.fillStyle = "#fff";
        ctx.fillText(cp.toFixed(2), cW + 4, crosshair.y + 3);
      }

      // Attach Price Mapper for Interactive Drawing
      canvas._toP = toP;
    }

    function plotLine(ctx, arr, stepX, toY, color) {
      ctx.strokeStyle = color;
      ctx.lineWidth = 1.5;
      ctx.beginPath();
      let started = false;
      arr.forEach((v, i) => {
        if (typeof v !== "number" || !isFinite(v)) return;
        const x = i * stepX + stepX / 2;
        const y = toY(v);
        if (!started) { ctx.moveTo(x, y); started = true; }
        else ctx.lineTo(x, y);
      });
      ctx.stroke();
    }

    // --- DRAWING TOOLS & POINTER EVENTS ---
    const canvasEl = document.getElementById("chartCanvas");
    canvasEl.addEventListener("pointerdown", e => {
      const rect = canvasEl.getBoundingClientRect();
      const x = e.clientX - rect.left;
      const y = e.clientY - rect.top;
      if (!canvasEl._toP) return;
      const p = canvasEl._toP(y);

      if (activeTool === "HLINE") {
        drawings.push({ type: "HLINE", p1: p });
        renderChart();
      } else if (activeTool === "TREND") {
        tempLine = { type: "TREND", x1: x, p1: p, x2: x, p2: p };
      } else {
        crosshair = { x, y };
        renderChart();
      }
    });

    canvasEl.addEventListener("pointermove", e => {
      const rect = canvasEl.getBoundingClientRect();
      const x = e.clientX - rect.left;
      const y = e.clientY - rect.top;
      if (!canvasEl._toP) return;
      if (tempLine) {
        tempLine.x2 = x;
        tempLine.p2 = canvasEl._toP(y);
      } else {
        crosshair = { x, y };
      }
      renderChart();
    });

    canvasEl.addEventListener("pointerup", () => {
      if (tempLine) {
        drawings.push(tempLine);
        tempLine = null;
        renderChart();
      }
    });

    function setTool(t) {
      activeTool = t;
      document.querySelectorAll(".tool-btn").forEach(b => b.classList.remove("active"));
      if (t === "CROSS") document.getElementById("toolCross").classList.add("active");
      if (t === "TREND") document.getElementById("toolTrend").classList.add("active");
      if (t === "HLINE") document.getElementById("toolHline").classList.add("active");
    }

    function clearDrawings() {
      drawings = [];
      renderChart();
    }

    // --- CUSTOM INDICATOR SCRIPT MANAGEMENT ---
    function loadPresetScript() {
      const val = document.getElementById("presetSelect").value;
      const nameEl = document.getElementById("scriptName");
      const codeEl = document.getElementById("scriptCode");
      const colEl = document.getElementById("scriptColor");

      if (val === "EMA9") {
        nameEl.value = "EMA 9"; colEl.value = "#00e5ff";
        codeEl.value = "const k=2/10; let e=candles[0].close; return candles.map(c=>(e=c.close*k+e*(1-k)));";
      } else if (val === "EMA21") {
        nameEl.value = "EMA 21"; colEl.value = "#f5b700";
        codeEl.value = "const k=2/22; let e=candles[0].close; return candles.map(c=>(e=c.close*k+e*(1-k)));";
      } else if (val === "EMA30") {
        nameEl.value = "EMA 30"; colEl.value = "#ff6d00";
        codeEl.value = "const k=2/31; let e=candles[0].close; return candles.map(c=>(e=c.close*k+e*(1-k)));";
      } else if (val === "VWAP") {
        nameEl.value = "VWAP"; colEl.value = "#e040fb";
        codeEl.value = "let pv=0,v=0; return candles.map(c=>{const tp=(c.high+c.low+c.close)/3; pv+=tp*c.vol; v+=c.vol; return pv/v;});";
      } else if (val === "BB") {
        nameEl.value = "Bollinger Bands (20,2)"; colEl.value = "#2962ff";
        codeEl.value = `const p=20, upper=[], lower=[];
for(let i=0;i<candles.length;i++){
  if(i<p-1){upper.push(null);lower.push(null);continue;}
  let s=0; for(let j=0;j<p;j++) s+=candles[i-j].close;
  const m=s/p; let sq=0; for(let j=0;j<p;j++) sq+=Math.pow(candles[i-j].close-m,2);
  const sd=Math.sqrt(sq/p); upper.push(m+2*sd); lower.push(m-2*sd);
}
return { upper, lower };`;
      } else if (val === "SUPERTREND") {
        nameEl.value = "Supertrend (10,3)"; colEl.value = "#00e676";
        codeEl.value = `const mult=3; let trend=[];
for(let i=0;i<candles.length;i++){
  const c=candles[i]; const hl2=(c.high+c.low)/2;
  const atr=(c.high-c.low)*mult;
  trend.push(c.close >= hl2 ? hl2 - atr*0.4 : hl2 + atr*0.4);
}
return trend;`;
      }
    }

    function saveAndPlotScript() {
      const name = document.getElementById("scriptName").value.trim() || "Custom Script";
      const color = document.getElementById("scriptColor").value;
      const code = document.getElementById("scriptCode").value.trim();
      scripts.push({ id: Date.now(), name, color, code, enabled: true });
      localStorage.setItem("asm_scripts", JSON.stringify(scripts));
      renderSavedScripts();
      closeAllDrawers();
      renderChart();
    }

    function toggleScript(id) {
      const s = scripts.find(x => x.id === id);
      if (s) s.enabled = !s.enabled;
      localStorage.setItem("asm_scripts", JSON.stringify(scripts));
      renderSavedScripts();
      renderChart();
    }

    function removeScript(id) {
      scripts = scripts.filter(x => x.id !== id);
      localStorage.setItem("asm_scripts", JSON.stringify(scripts));
      renderSavedScripts();
      renderChart();
    }

    function renderSavedScripts() {
      document.getElementById("savedScriptsList").innerHTML = scripts.map(s => `
        <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px solid var(--border);">
          <span style="font-size:12px;font-weight:700;color:${s.color};">● ${s.name}</span>
          <div style="display:flex;gap:6px;">
            <button onclick="toggleScript(${s.id})" style="background:#2a2e39;color:#fff;border:none;padding:4px 8px;border-radius:4px;font-size:11px;">${s.enabled ? "Hide" : "Show"}</button>
            <button onclick="removeScript(${s.id})" style="background:var(--red);color:#fff;border:none;padding:4px 8px;border-radius:4px;font-size:11px;">Delete</button>
          </div>
        </div>
      `).join("");
    }

    // --- HUD, TIMEFRAMES, ORDERS & NAVIGATION ---
    function updateHud() {
      if (candles.length === 0) return;
      const last = candles[candles.length - 1];
      const base = SYMBOLS[currentSym].base;
      const diff = last.close - base;
      const pct = (diff / base) * 100;
      document.getElementById("hudTitle").textContent = `${currentSym} · ${currentTf.toUpperCase()} · NSE`;
      const pEl = document.getElementById("hudPrice");
      pEl.textContent = `${last.close.toLocaleString("en-IN", { minimumFractionDigits: 2 })} ${diff >= 0 ? "+" : ""}${diff.toFixed(2)} (${pct.toFixed(2)}%)`;
      pEl.className = "hud-price " + (diff >= 0 ? "up" : "down");

      // Total Running P&L in Scalper Bar
      let openPnl = 0;
      positions.forEach(p => {
        const cur = p.symbol === currentSym ? last.close : p.entry;
        openPnl += p.side === "BUY" ? (cur - p.entry) * p.qty : (p.entry - cur) * p.qty;
      });
      const pnlEl = document.getElementById("scalpPnl");
      if (positions.length > 0) {
        pnlEl.textContent = `P&L: ${openPnl >= 0 ? "+" : ""}₹${openPnl.toFixed(0)}`;
        pnlEl.className = "pnl-box " + (openPnl >= 0 ? "up" : "down");
      } else {
        pnlEl.textContent = `Bal: ₹${balance.toLocaleString("en-IN", { maximumFractionDigits: 0 })}`;
        pnlEl.className = "pnl-box";
      }
    }

    function onTimeframeChange(tf) {
      currentTf = tf;
      document.getElementById("tfSelect").value = tf;
      document.querySelectorAll(".tf-chip").forEach(c => {
        c.classList.toggle("active", c.textContent.toLowerCase() === tf.toLowerCase());
      });
      fetchMarketData();
    }

    function onSymbolChange() {
      currentSym = document.getElementById("symSelect").value;
      drawings = [];
      fetchMarketData();
    }

    function setMode(m) {
      mode = m;
      document.getElementById("mPaper").className = m === "PAPER" ? "active paper" : "";
      document.getElementById("mLive").className = m === "LIVE" ? "active live" : "";
    }

    async function executeOrder(side) {
      const qty = parseInt(document.getElementById("scalpQty").value) || 1;
      const ltp = candles[candles.length - 1].close;
      if (mode === "PAPER") {
        positions.push({ id: Date.now(), symbol: currentSym, side, qty, entry: ltp });
        localStorage.setItem("asm_pos", JSON.stringify(positions));
        updateHud();
        renderPositions();
        alert(`PAPER ${side}: ${qty} ${currentSym} @ ₹${ltp}`);
      } else {
        const bridge = document.getElementById("cfgBridge").value.trim();
        const cid = document.getElementById("cfgClientId").value.trim();
        const tok = document.getElementById("cfgToken").value.trim();
        if (!bridge || !cid || !tok) {
          alert("Enter Dhan Client ID, Access Token, and Static IP Bridge URL in Broker API first.");
          return;
        }
        try {
          const r = await fetch(bridge, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ dhanClientId: cid, accessToken: tok, symbol: currentSym, transactionType: side, quantity: qty })
          });
          alert("Dhan Response: " + JSON.stringify(await r.json()));
        } catch (err) {
          alert("Bridge Error: " + err.message);
        }
      }
    }

    function renderPositions() {
      const tbody = document.getElementById("posBody");
      if (positions.length === 0) {
        tbody.innerHTML = `<tr><td colspan="6" style="color:var(--muted);text-align:center;">No active trades</td></tr>`;
        return;
      }
      const ltp = candles[candles.length - 1].close;
      tbody.innerHTML = positions.map(p => {
        const cur = p.symbol === currentSym ? ltp : p.entry;
        const pnl = p.side === "BUY" ? (cur - p.entry) * p.qty : (p.entry - cur) * p.qty;
        return `<tr>
          <td><strong>${p.symbol}</strong></td>
          <td class="${p.side === "BUY" ? "up" : "down"}">${p.side}</td>
          <td>${p.qty}</td>
          <td>${p.entry.toFixed(1)}</td>
          <td class="${pnl >= 0 ? "up" : "down"}">${pnl >= 0 ? "+" : ""}₹${pnl.toFixed(1)}</td>
          <td><button onclick="exitPos(${p.id},${pnl})" style="background:var(--red);color:#fff;border:none;padding:3px 7px;border-radius:3px;font-size:10px;">Exit</button></td>
        </tr>`;
      }).join("");
    }

    function exitPos(id, pnl) {
      balance += pnl;
      localStorage.setItem("asm_bal", balance);
      positions = positions.filter(p => p.id !== id);
      localStorage.setItem("asm_pos", JSON.stringify(positions));
      updateHud();
      renderPositions();
    }

    function resetPaper() {
      balance = 100000;
      positions = [];
      localStorage.setItem("asm_bal", balance);
      localStorage.setItem("asm_pos", JSON.stringify(positions));
      updateHud();
      renderPositions();
    }

    function renderWatchlist() {
      document.getElementById("watchlistItems").innerHTML = Object.keys(SYMBOLS).map(s => `
        <div class="wl-row" onclick="pickSymbol('${s}')">
          <strong>${s}</strong>
          <span style="color:var(--muted);font-size:12px;">NSE · ₹${SYMBOLS[s].base}</span>
        </div>
      `).join("");
    }

    function pickSymbol(s) {
      document.getElementById("symSelect").value = s;
      onSymbolChange();
      closeAllDrawers();
    }

    function openDrawer(id, btn) {
      document.querySelectorAll(".drawer").forEach(d => d.classList.remove("open"));
      document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
      document.getElementById(id).classList.add("open");
      if (btn) btn.classList.add("active");
      if (id === "drawerIndicators") renderSavedScripts();
      if (id === "drawerWatchlist") renderWatchlist();
      if (id === "drawerPortfolio") renderPositions();
    }

    function closeAllDrawers(btn) {
      document.querySelectorAll(".drawer").forEach(d => d.classList.remove("open"));
      document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
      (btn || document.getElementById("navChart")).classList.add("active");
      setTimeout(renderChart, 40);
    }

    function saveBrokerCfg() {
      localStorage.setItem("asm_cid", document.getElementById("cfgClientId").value);
      localStorage.setItem("asm_br", document.getElementById("cfgBridge").value);
      alert("Saved DhanHQ API Settings!");
    }

    // Live tick update every 2s
    setInterval(() => {
      if (candles.length === 0) return;
      const last = candles[candles.length - 1];
      const step = SYMBOLS[currentSym].step * 0.25;
      last.close = +(last.close + (Math.random() - 0.49) * step).toFixed(2);
      if (last.close > last.high) last.high = last.close;
      if (last.close < last.low) last.low = last.close;
      updateHud();
      renderChart();
    }, 2000);

    window.addEventListener("resize", renderChart);
    window.addEventListener("load", () => {
      document.getElementById("cfgClientId").value = localStorage.getItem("asm_cid") || "";
      document.getElementById("cfgBridge").value = localStorage.getItem("asm_br") || "";
      fetchMarketData();
    });
  </script>
</body>
</html>
