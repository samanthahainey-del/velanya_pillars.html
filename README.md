# velanya_pillars.html
I am building a webpage. Please create a file called velanya_pillars.html and paste exactly the following code into it, then open it in the browser so I can see it rendered. Do not change anything.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Velanya — The Five Pillars</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,200;0,9..144,300;1,9..144,200;1,9..144,300&family=Lora:ital,wght@0,400;0,500;1,400;1,500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: #faf7f8; color: #0a0806; font-family: 'Lora', serif; }
  .vpi { background: #faf7f8; border-top: 1px solid #e4dbd4; padding: 140px 88px; }
  .vpi-hd { max-width: 1100px; margin: 0 auto 80px; text-align: center; display: flex; flex-direction: column; align-items: center; }
  .vpi-label { font-family: 'Lora', serif; font-size: 10px; letter-spacing: 0.3em; color: #C47A8A; text-transform: uppercase; display: block; margin-bottom: 24px; }
  .vpi-title { font-family: 'Fraunces', serif; font-weight: 200; font-style: italic; font-size: clamp(38px, 4.5vw, 64px); color: #0a0806; line-height: 1.05; letter-spacing: -0.025em; margin-bottom: 24px; }
  .vpi-title em { color: #D48FA3; font-style: normal; }
  .vpi-intro { font-family: 'Lora', serif; font-size: clamp(15px, 1.4vw, 18px); color: #7a6058; line-height: 1.85; max-width: 520px; }
  .vpi-intro em { color: #2a1e18; font-style: italic; }
  .vpi-grid { max-width: 1100px; margin: 0 auto; display: grid; grid-template-columns: repeat(5, 1fr); gap: 1px; background: #e4dbd4; }
  .vpi-card { background: #faf7f8; padding: 48px 28px 40px; display: flex; flex-direction: column; cursor: default; transition: background 0.3s; position: relative; overflow: hidden; }
  .vpi-card::after { content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 2px; background: #D48FA3; transform: scaleX(0); transform-origin: left; transition: transform 0.4s ease; }
  .vpi-card:hover { background: #fff; }
  .vpi-card:hover::after { transform: scaleX(1); }
  .vpi-card:hover .vpi-verb { opacity: 1; letter-spacing: 0.34em; }
  .vpi-card:hover .vpi-anchor { color: #0a0806; }
  .vpi-verb { font-family: 'Lora', serif; font-size: 9px; letter-spacing: 0.28em; text-transform: uppercase; color: #C47A8A; display: block; margin-bottom: 12px; opacity: 0.7; transition: opacity 0.3s, letter-spacing 0.3s; }
  .vpi-name { font-family: 'Fraunces', serif; font-weight: 200; font-style: normal; font-size: clamp(17px, 1.5vw, 20px); color: #0a0806; line-height: 1.25; letter-spacing: -0.015em; margin-bottom: 24px; }
  .vpi-rule { width: 20px; height: 1px; background: #D48FA3; opacity: 0.4; display: block; margin-bottom: 24px; }
  .vpi-anchor { font-family: 'Fraunces', serif; font-weight: 200; font-style: italic; font-size: clamp(13px, 1.2vw, 15px); color: #3a2820; line-height: 1.6; letter-spacing: -0.01em; margin-bottom: 20px; flex: 1; transition: color 0.3s; }
  .vpi-anchor em { color: #D48FA3; font-style: normal; }
  .vpi-desc { font-family: 'Lora', serif; font-size: 12px; color: #7a6058; line-height: 1.8; }
  .vpi-tease { font-family: 'Fraunces', serif; font-weight: 200; font-style: italic; font-size: 12px; color: #C47A8A; margin-top: 16px; display: block; opacity: 0; transform: translateY(4px); transition: opacity 0.3s, transform 0.3s; }
  .vpi-card:hover .vpi-tease { opacity: 1; transform: translateY(0); }
  .vpi-footer { max-width: 1100px; margin: 72px auto 0; display: flex; align-items: center; justify-content: space-between; border-top: 1px solid #e4dbd4; padding-top: 48px; gap: 40px; }
  .vpi-footer-text { font-family: 'Fraunces', serif; font-weight: 200; font-style: italic; font-size: clamp(20px, 2.2vw, 28px); color: #0a0806; letter-spacing: -0.015em; line-height: 1.35; }
  .vpi-footer-text em { color: #D48FA3; font-style: normal; }
  .vpi-btn { display: inline-block; font-family: 'Lora', serif; font-size: 10px; letter-spacing: 0.28em; text-transform: uppercase; color: #0a0806; background: #D48FA3; border: none; padding: 17px 48px; cursor: pointer; text-decoration: none; white-space: nowrap; flex-shrink: 0; transition: all 0.3s; }
  .vpi-btn:hover { background: #0a0806; color: #D48FA3; }
  @media (max-width: 1024px) { .vpi-grid { grid-template-columns: repeat(3, 1fr); } }
  @media (max-width: 768px) { .vpi { padding: 80px 24px; } .vpi-grid { grid-template-columns: 1fr; } .vpi-footer { flex-direction: column; gap: 32px; text-align: center; } .vpi-tease { opacity: 1; transform: none; } }
</style>
</head>
<body>
<section class="vpi">
  <div class="vpi-hd">
    <span class="vpi-label">The Return to Aliveness™ · The Pathway</span>
    <div class="vpi-title">Five ways she comes<br>back to <em>herself.</em></div>
    <p class="vpi-intro">Not five things to fix. Five territories to <em>reclaim.</em><br>Each one unlocks the next. Together they are irreversible.</p>
  </div>
  <div class="vpi-grid">
    <div class="vpi-card">
      <span class="vpi-verb">Return</span>
      <div class="vpi-name">Embodied Aliveness</div>
      <span class="vpi-rule"></span>
      <div class="vpi-anchor">She has been living above her neck for years. This is the way <em>back down.</em></div>
      <div class="vpi-desc">She stops managing her body and starts living in it. Sensation returns. Numbness lifts. She remembers what it feels like to actually be here.</div>
      <span class="vpi-tease">She exhaled for the first time in years. ✦</span>
    </div>
    <div class="vpi-card">
      <span class="vpi-verb">Remember</span>
      <div class="vpi-name">Self-Trust & Truth</div>
      <span class="vpi-rule"></span>
      <div class="vpi-anchor">The confusion was never real. It was just self-abandonment <em>with better manners.</em></div>
      <div class="vpi-desc">The second-guessing stops. The loops end. She stops outsourcing her truth and starts making decisions from the inside out.</div>
      <span class="vpi-tease">She already knew. She just needed to trust it. ✦</span>
    </div>
    <div class="vpi-card">
      <span class="vpi-verb">Reclaim</span>
      <div class="vpi-name">Sensuality & Desire</div>
      <span class="vpi-rule"></span>
      <div class="vpi-anchor">She didn't have a desire problem.<br>She had a <em>permission problem.</em></div>
      <div class="vpi-desc">She stops editing her hunger. Desire stops being dangerous and starts being directional. She lets herself want — fully, without apology.</div>
      <span class="vpi-tease">Turns out, wanting more was always the point. ✦</span>
    </div>
    <div class="vpi-card">
      <span class="vpi-verb">Relate</span>
      <div class="vpi-name">Love, Standards & Secure Relating</div>
      <span class="vpi-rule"></span>
      <div class="vpi-anchor">She stopped mistaking being <em>needed</em> for being <em>chosen.</em></div>
      <div class="vpi-desc">She stops shrinking for love and starts choosing it. Standards replace over-giving. She becomes someone who receives as well as she gives.</div>
      <span class="vpi-tease">She stopped calling confusion chemistry. ✦</span>
    </div>
    <div class="vpi-card">
      <span class="vpi-verb">Radiate</span>
      <div class="vpi-name">Embodied Power & Expression</div>
      <span class="vpi-rule"></span>
      <div class="vpi-anchor">Her power lives in her presence, her voice, and her willingness to be <em>fully expressed.</em></div>
      <div class="vpi-desc">She stops over-explaining and starts expressing. Self-possession becomes her natural state. Rooms feel her before she speaks.</div>
      <span class="vpi-tease">She spent years being impressive. She just became magnetic. ✦</span>
    </div>
  </div>
  <div class="vpi-footer">
    <div class="vpi-footer-text">She didn't find herself.<br>She <em>stopped leaving.</em></div>
    <a href="#" class="vpi-btn">Begin the Return</a>
  </div>
</section>
</body>
</html>
