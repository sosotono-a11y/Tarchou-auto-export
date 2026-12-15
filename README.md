# Tarchou-auto-export<!-- START: Tarchoun Auto Export Live World Clock Bar -->
<div id="tae-world-clock">
  <div class="tae-clock-container">
    <div class="tae-clock-item">
      <span class="tae-flag">🇺🇸</span>
      <div class="tae-clock-info">
        <span class="tae-city">MIAMI, USA</span>
        <span class="tae-time" id="time-miami">--:--:--</span>
      </div>
    </div>

    <div class="tae-clock-item">
      <span class="tae-flag">🇫🇷</span>
      <div class="tae-clock-info">
        <span class="tae-city">FRANCE</span>
        <span class="tae-time" id="time-france">--:--:--</span>
      </div>
    </div>

    <div class="tae-clock-item">
      <span class="tae-flag">🇦🇪</span>
      <div class="tae-clock-info">
        <span class="tae-city">DUBAI, UAE</span>
        <span class="tae-time" id="time-dubai">--:--:--</span>
      </div>
    </div>

    <div class="tae-clock-item">
      <span class="tae-flag">🇹🇳</span>
      <div class="tae-clock-info">
        <span class="tae-city">TUNISIA</span>
        <span class="tae-time" id="time-tunisia">--:--:--</span>
      </div>
    </div>
  </div>
</div>

<style>
  #tae-world-clock {
    background-color: #0d0d0d;
    border-bottom: 1px solid #b08d57;
    padding: 8px 12px;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    width: 100%;
    box-sizing: border-box;
  }
  .tae-clock-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    justify-content: space-around;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
  }
  .tae-clock-item {
    display: flex;
    align-items: center;
    gap: 8px;
    background: #161616;
    border: 1px solid rgba(176, 141, 87, 0.35);
    border-radius: 6px;
    padding: 5px 12px;
  }
  .tae-flag {
    font-size: 1.3rem;
    line-height: 1;
  }
  .tae-clock-info {
    display: flex;
    flex-direction: column;
  }
  .tae-city {
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 0.8px;
    color: #c59b5f;
  }
  .tae-time {
    font-size: 0.9rem;
    font-weight: 600;
    color: #ffffff;
    font-variant-numeric: tabular-nums;
  }
  @media (max-width: 600px) {
    .tae-clock-container {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
    }
    .tae-clock-item {
      padding: 5px 8px;
    }
  }
</style>

<script>
  function updateTaeClocks() {
    const now = new Date();
    const zones = {
      'time-miami': { timeZone: 'America/New_York', hour12: true },
      'time-france': { timeZone: 'Europe/Paris', hour12: false },
      'time-dubai': { timeZone: 'Asia/Dubai', hour12: false },
      'time-tunisia': { timeZone: 'Africa/Tunis', hour12: false }
    };

    for (const [id, opts] of Object.entries(zones)) {
      const el = document.getElementById(id);
      if (el) {
        el.textContent = now.toLocaleTimeString('en-US', {
          timeZone: opts.timeZone,
          hour: '2-digit',
          minute: '2-digit',
          second: '2-digit',
          hour12: opts.hour12
        });
      }
    }
  }
  updateTaeClocks();
  setInterval(updateTaeClocks, 1000);
</script>
<!-- END: Tarchoun Auto Export Live World Clock Bar -->
