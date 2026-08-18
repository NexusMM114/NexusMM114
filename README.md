<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NEXUS // BRUTAL_SYSTEM</title>
  <style>
    :root {
      --bg: #f4f0ea;
      --fg: #0a0a0a;
      --accent-yellow: #ffea00;
      --accent-blue: #0044ff;
      --accent-pink: #ff0055;
      --accent-green: #00ff66;
      --border-width: 3px;
      --shadow-offset: 6px;
      --font-mono: "Courier New", Courier, monospace;
      --font-sans: "Arial Black", Gadget, sans-serif;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg);
      color: var(--fg);
      font-family: var(--font-mono);
      padding: 24px;
      line-height: 1.5;
    }

    /* TYPOGRAPHY */
    h1, h2, h3 {
      font-family: var(--font-sans);
      text-transform: uppercase;
      letter-spacing: -1px;
    }

    h1 {
      font-size: clamp(2rem, 5vw, 3.5rem);
      line-height: 0.95;
    }

    h2 {
      font-size: 1.5rem;
      background: var(--fg);
      color: var(--bg);
      display: inline-block;
      padding: 4px 8px;
      margin-bottom: 16px;
    }

    /* UTILITY / BRUTALIST CONTAINERS */
    .brutal-box {
      background: #ffffff;
      border: var(--border-width) solid var(--fg);
      box-shadow: var(--shadow-offset) var(--shadow-offset) 0 var(--fg);
      padding: 24px;
      margin-bottom: 24px;
      transition: transform 0.1s ease, box-shadow 0.1s ease;
    }

    .brutal-box.dark {
      background: var(--fg);
      color: var(--bg);
      box-shadow: var(--shadow-offset) var(--shadow-offset) 0 var(--accent-pink);
    }

    /* HEADER */
    .header-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 16px;
      background: var(--accent-yellow);
      border: var(--border-width) solid var(--fg);
      box-shadow: var(--shadow-offset) var(--shadow-offset) 0 var(--fg);
      padding: 16px 24px;
      margin-bottom: 24px;
    }

    .status-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-weight: bold;
      background: var(--accent-green);
      border: 2px solid var(--fg);
      padding: 4px 10px;
    }

    .status-dot {
      width: 10px;
      height: 10px;
      background: var(--fg);
    }

    /* GRID SYSTEM */
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 24px;
      margin-bottom: 24px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 24px;
      margin-bottom: 24px;
    }

    /* BUTTONS */
    .btn {
      display: inline-block;
      text-decoration: none;
      font-family: var(--font-sans);
      font-size: 0.9rem;
      text-transform: uppercase;
      color: var(--fg);
      background: var(--accent-pink);
      border: var(--border-width) solid var(--fg);
      padding: 12px 20px;
      box-shadow: 4px 4px 0 var(--fg);
      cursor: pointer;
      font-weight: bold;
      transition: all 0.1s ease;
    }

    .btn:hover {
      transform: translate(-2px, -2px);
      box-shadow: 6px 6px 0 var(--fg);
    }

    .btn:active {
      transform: translate(2px, 2px);
      box-shadow: 2px 2px 0 var(--fg);
    }

    .btn-secondary {
      background: #ffffff;
    }

    .btn-blue {
      background: var(--accent-blue);
      color: #ffffff;
    }

    /* INTERACTIVE INPUTS */
    .brutal-input {
      width: 100%;
      padding: 12px;
      font-family: var(--font-mono);
      font-size: 1rem;
      border: var(--border-width) solid var(--fg);
      background: #ffffff;
      outline: none;
      box-shadow: 3px 3px 0 var(--fg);
      margin-top: 8px;
      margin-bottom: 16px;
    }

    .brutal-input:focus {
      background: var(--accent-yellow);
    }

    /* MONOSPACE CODE / TERMINAL VIEW */
    .terminal {
      background: #000000;
      color: var(--accent-green);
      padding: 16px;
      font-size: 0.85rem;
      border: var(--border-width) solid var(--fg);
      overflow-x: auto;
    }

    /* FOOTER */
    footer {
      border-top: var(--border-width) solid var(--fg);
      padding: 16px 0;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.85rem;
      font-weight: bold;
      text-transform: uppercase;
    }
  </style>
</head>
<body>

  <!-- HEADER -->
  <header class="header-bar">
    <div>
      <h1>NEXUS // SYS_01</h1>
    </div>
    <div class="status-badge">
      <div class="status-dot"></div>
      SYS.ONLINE [PROD]
    </div>
  </header>

  <!-- MAIN DASHBOARD -->
  <main>
    <div class="grid-2">
      <!-- CORE METRICS PANEL -->
      <section class="brutal-box">
        <h2>01 / TELEMETRY</h2>
        <p style="margin-bottom: 16px; font-weight: bold;">SYSTEM METRICS & OPERATIONAL FEED</p>
        <div class="terminal">
          &gt; UPTIME: 99.98%<br />
          &gt; CPU_LOAD: 12.4% [STABLE]<br />
          &gt; MEMORY: 3.2GB / 16.0GB<br />
          &gt; ROUTING: ALL PACKETS VERIFIED
        </div>
        <div style="margin-top: 16px; display: flex; gap: 12px;">
          <button class="btn btn-blue">RELOAD LOGS</button>
          <button class="btn btn-secondary">KILL PROC</button>
        </div>
      </section>

      <!-- ACTION DISPATCH -->
      <section class="brutal-box dark">
        <h2 style="background: var(--accent-pink); color: #fff;">02 / DISPATCH</h2>
        <p style="margin-bottom: 12px;">TRIGGER AUTOMATION HOOKS</p>
        
        <label style="font-size: 0.8rem; text-transform: uppercase; color: #aaa;">Target Endpoint</label>
        <input class="brutal-input" type="text" value="https://api.nexus.sys/v1/webhook" />

        <label style="font-size: 0.8rem; text-transform: uppercase; color: #aaa;">Command Payload</label>
        <input class="brutal-input" type="text" value="EXECUTE_SYNC --force" />

        <button class="btn" style="width: 100%;">SEND PAYLOAD →</button>
      </section>
    </div>

    <!-- CARDS / MODULES -->
    <div class="grid-3">
      <div class="brutal-box" style="background: #eef3ff;">
        <h3>DATABASE</h3>
        <p style="margin: 12px 0; font-size: 0.9rem;">Relational state store with real-time replication.</p>
        <span class="btn btn-secondary" style="font-size: 0.75rem; padding: 6px 12px;">ACTIVE</span>
      </div>

      <div class="brutal-box" style="background: #fff0f5;">
        <h3>BOT RUNTIME</h3>
        <p style="margin: 12px 0; font-size: 0.9rem;">Discord automated ticket routing & moderation engine.</p>
        <span class="btn btn-secondary" style="font-size: 0.75rem; padding: 6px 12px;">SYNCED</span>
      </div>

      <div class="brutal-box" style="background: #f0fff4;">
        <h3>SECURITY</h3>
        <p style="margin: 12px 0; font-size: 0.9rem;">Token authentication and strict access controls.</p>
        <span class="btn btn-secondary" style="font-size: 0.75rem; padding: 6px 12px;">SECURE</span>
      </div>
    </div>
  </main>

  <!-- FOOTER -->
  <footer>
    <span>RAW_BRUTALISM // 2026</span>
    <span>STATUS: DEPLOYED</span>
  </footer>

</body>
</html>
