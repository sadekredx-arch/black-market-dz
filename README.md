<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Black Market DZ — سيرفر BARRY ME (One State RP)</title>
  <style>
    :root {
      --bg: #090b0e;
      --card: #12161d;
      --line: #252c38;
      --text: #f3f4f6;
      --muted: #9ca3af;
      --red: #dc2626;
      --red-glow: rgba(220, 38, 38, 0.35);
      --ok: #16a34a;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 24px;
      font-family: system-ui, -apple-system, sans-serif;
      background: radial-gradient(circle at top, #1b0d10 0%, var(--bg) 55%);
      color: var(--text);
    }
    .wrap { max-width: 820px; margin: auto; display: grid; gap: 18px; }
    .card {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 22px;
    }
    .header { display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; }
    .title { margin: 0; font-size: 26px; letter-spacing: 0.5px; }
    .badges { display: flex; gap: 8px; flex-wrap: wrap; }
    .tag {
      background: rgba(220, 38, 38, 0.16);
      border: 1px solid rgba(220, 38, 38, 0.5);
      color: #fca5a5;
      padding: 6px 12px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 13px;
    }
    .server-tag {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid #3b4455;
      color: #e5e7eb;
      padding: 6px 12px;
      border-radius: 999px;
      font-weight: 800;
      font-size: 13px;
      letter-spacing: 0.4px;
    }
    .perks {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
      margin-top: 16px;
    }
    .perk {
      background: #0d1016;
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 14px;
    }
    .perk strong { display: block; color: #f87171; margin-bottom: 4px; }
    .perk span { color: var(--muted); font-size: 14px; }

    .bar-head { display: flex; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 10px; flex-wrap: wrap; }
    .bar-track {
      width: 100%;
      height: 18px;
      background: #1d222c;
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid #323a4a;
    }
    .bar-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #991b1b, var(--red));
      box-shadow: 0 0 18
