[Terengganu-Trip-25-27-Dec-2026 (1).html](https://github.com/user-attachments/files/36646095/Terengganu-Trip-25-27-Dec-2026.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Terengganu by ECRL — 25–27 Dec 2026</title>
<style>
  :root{
    --sky:#8fd6ff; --sea:#0e9bc4; --deep:#085e7d; --sun:#ffb703; --sand:#fff3d6;
    --coral:#ff6b6b; --leaf:#2fbf71; --ink:#173a4d; --card:#ffffff;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:"Comic Sans MS","Segoe UI",system-ui,sans-serif;background:linear-gradient(180deg,var(--sky) 0%,#c9ecff 45%,var(--sand) 100%);color:var(--ink);min-height:100vh}
  .wrap{max-width:1100px;margin:0 auto;padding:24px 16px 60px}
  header{text-align:center;padding-top:8px}
  header h1{font-size:2.1rem;letter-spacing:.5px;text-shadow:2px 2px 0 #fff}
  header p.sub{margin-top:6px;font-size:1rem;opacity:.85}
  .hero{display:block;width:100%;max-width:760px;margin:18px auto 8px;border-radius:24px;box-shadow:0 10px 0 rgba(8,94,125,.15)}
  .badges{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin:14px 0 8px}
  .badge{background:var(--card);border:3px solid var(--ink);border-radius:999px;padding:6px 16px;font-weight:700;font-size:.9rem;box-shadow:3px 3px 0 rgba(8,94,125,.2)}
  .badge.b1{background:#ffe3ec;border-color:var(--coral)}
  .badge.b2{background:#e0f7e9;border-color:var(--leaf)}
  .badge.b3{background:#fff0cc;border-color:var(--sun)}
  h2{margin:36px 0 14px;font-size:1.5rem;display:flex;align-items:center;gap:10px}
  h2 .dot{width:14px;height:14px;border-radius:50%;background:var(--coral);border:2px solid var(--ink)}
  .notice{background:#fff;border:3px dashed var(--coral);border-radius:18px;padding:14px 18px;margin:12px 0;font-size:.95rem;box-shadow:4px 4px 0 rgba(8,94,125,.12)}
  .notice b{color:var(--coral)}
  /* itinerary cards */
  .days{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:18px}
  .day{background:var(--card);border:3px solid var(--ink);border-radius:22px;padding:16px;box-shadow:6px 6px 0 rgba(8,94,125,.18);position:relative}
  .day .tab{position:absolute;top:-16px;left:16px;background:var(--sun);border:3px solid var(--ink);border-radius:12px;padding:2px 12px;font-weight:800;font-size:.85rem;box-shadow:3px 3px 0 rgba(8,94,125,.25)}
  .day h3{margin:14px 0 10px;font-size:1.1rem}
  .step{margin:10px 0;padding-left:10px;border-left:4px solid var(--leaf)}
  .step .t{font-size:.75rem;font-weight:800;color:var(--deep);text-transform:uppercase;letter-spacing:.5px}
  .step p{font-size:.92rem;line-height:1.45;margin-top:2px}
  .step a{display:inline-block;margin-top:5px;font-size:.85rem;font-weight:700;color:#fff;background:var(--sea);text-decoration:none;border:2px solid var(--ink);border-radius:10px;padding:2px 10px;box-shadow:2px 2px 0 rgba(8,94,125,.3)}
  .step a:hover{background:var(--deep)}
  /* places grid */
  .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px}
  .place{background:var(--card);border:3px solid var(--ink);border-radius:20px;padding:14px;display:flex;flex-direction:column;gap:6px;box-shadow:5px 5px 0 rgba(8,94,125,.15);transition:transform .15s}
  .place:hover{transform:translateY(-4px) rotate(-.5deg)}
  .place .top{display:flex;align-items:center;gap:10px}
  .place .pic{width:46px;height:46px;flex:none}
  .place .name{font-weight:800;font-size:.98rem;line-height:1.25}
  .place .meta{font-size:.82rem;opacity:.8}
  .stars{color:var(--sun);font-size:.95rem;letter-spacing:1px}
  .rate{font-weight:800}
  .tag{display:inline-block;font-size:.72rem;font-weight:800;border:2px solid var(--ink);border-radius:999px;padding:1px 10px;background:#e0f7e9}
  .place a{margin-top:6px;text-align:center;font-weight:800;font-size:.85rem;color:#fff;background:var(--coral);text-decoration:none;border:2px solid var(--ink);border-radius:12px;padding:5px 10px;box-shadow:2px 2px 0 rgba(8,94,125,.3)}
  .place a:hover{background:#e14f4f}
  footer{text-align:center;margin-top:44px;font-size:.85rem;opacity:.75}
  /* ✨ cute animations */
  @keyframes drift{from{transform:translateX(-40px)}to{transform:translateX(40px)}}
  @keyframes bob{0%,100%{transform:translateY(0)}50%{transform:translateY(-6px)}}
  @keyframes spin{to{transform:rotate(360deg)}}
  @keyframes roll{0%{transform:translateX(0)}100%{transform:translateX(-240px)}}
  @keyframes sway{0%,100%{transform:rotate(-3deg)}50%{transform:rotate(3deg)}}
  @keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.25)}}
  @keyframes pop{from{opacity:0;transform:translateY(18px) scale(.96)}to{opacity:1;transform:none}}
  @keyframes wiggle{0%,100%{transform:rotate(-2deg)}50%{transform:rotate(2deg)}}
  .hero .cloud{animation:drift 9s ease-in-out infinite alternate}
  .hero .cloud2{animation:drift 13s ease-in-out infinite alternate-reverse}
  .hero .sun{transform-origin:650px 70px;animation:spin 40s linear infinite}
  .hero .train{animation:bob 3s ease-in-out infinite}
  .hero .train-body{animation:wiggle 4s ease-in-out infinite}
  .hero .puff{animation:drift 2.2s ease-in infinite alternate;opacity:.8}
  .hero .wave1{animation:drift 5s ease-in-out infinite alternate}
  .hero .wave2{animation:drift 7s ease-in-out infinite alternate-reverse}
  .hero .palm{transform-origin:300px 232px;animation:sway 4s ease-in-out infinite}
  .badge{animation:bob 2.6s ease-in-out infinite}
  .badge.b2{animation-delay:.4s}.badge.b3{animation-delay:.8s}
  h2 .dot{animation:pulse 2.4s ease-in-out infinite}
  .day,.place{animation:pop .55s ease-out backwards}
  .day:nth-child(2){animation-delay:.12s}.day:nth-child(3){animation-delay:.24s}.day:nth-child(4){animation-delay:.36s}
  .place:nth-child(2n){animation-delay:.1s}.place:nth-child(3n){animation-delay:.2s}.place:nth-child(4n){animation-delay:.3s}
  .day .tab{animation:wiggle 3.5s ease-in-out infinite}
  .place .pic{animation:bob 3.2s ease-in-out infinite}
  .place:nth-child(2n) .pic{animation-delay:.5s}.place:nth-child(3n) .pic{animation-delay:1s}
  @media (prefers-reduced-motion: reduce){.hero *,.badge,h2 .dot,.day,.place,.day .tab,.place .pic{animation:none !important}}
  .rail{height:14px;margin-top:30px;background:repeating-linear-gradient(90deg,var(--deep) 0 26px,transparent 26px 44px);border-top:5px solid var(--deep);border-bottom:5px solid var(--deep);border-radius:6px;opacity:.55}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <svg class="hero" viewBox="0 0 760 300" role="img" aria-label="Cartoon train by the sea">
      <rect width="760" height="300" fill="#8fd6ff"/>
      <circle class="sun" cx="650" cy="70" r="46" fill="#ffb703" stroke="#173a4d" stroke-width="5"/>
      <g class="cloud" fill="#ffffff" stroke="#bcd9e8" stroke-width="2">
        <ellipse cx="150" cy="60" rx="70" ry="26"/><ellipse cx="210" cy="50" rx="55" ry="22"/>
        <g class="cloud2"><ellipse cx="520" cy="110" rx="60" ry="20"/></g>
      </g>
      <rect y="230" width="760" height="70" fill="#0e9bc4"/>
      <path class="wave1" d="M0 230 Q 120 214 240 230 T 480 230 T 760 230" fill="none" stroke="#ffffff" stroke-width="5" opacity=".5"/>
      <path class="wave2" d="M0 250 Q 140 238 280 250 T 560 250 T 760 250" fill="none" stroke="#ffffff" stroke-width="4" opacity=".35"/>
      <!-- mosque silhouette -->
      <g stroke="#173a4d" stroke-width="4" fill="#f3f7fa">
        <rect x="590" y="176" width="90" height="56"/>
        <path d="M590 176 Q635 138 680 176 Z"/>
        <circle cx="635" cy="163" r="13" fill="#8fd6ff"/>
        <rect x="575" y="130" width="10" height="102" rx="5"/><circle cx="580" cy="126" r="7" fill="#ffb703"/>
        <rect x="690" y="130" width="10" height="102" rx="5"/><circle cx="695" cy="126" r="7" fill="#ffb703"/>
      </g>
      <!-- hills -->
      <path d="M380 232 Q 440 178 500 232 Z" fill="#2fbf71" stroke="#173a4d" stroke-width="4"/>
      <path d="M60 232 Q 130 190 200 232 Z" fill="#2fbf71" stroke="#173a4d" stroke-width="4"/>
      <!-- palms -->
      <g class="palm" stroke="#173a4d" stroke-width="4" fill="none">
        <path d="M300 232 Q 305 190 298 168"/>
        <path d="M298 168 Q 278 156 268 168 M298 168 Q 318 154 330 166 M298 168 Q 296 146 284 142 M298 168 Q 302 148 314 144" stroke-width="6"/>
      </g>
      <!-- rail bed -->
      <rect y="232" width="760" height="14" fill="#c9a15f" stroke="#173a4d" stroke-width="4"/>
      <!-- train -->
      <g class="train" stroke="#173a4d" stroke-width="5">
        <rect x="330" y="150" width="200" height="66" rx="26" fill="#0e9bc4"/>
        <rect x="520" y="158" width="130" height="58" rx="22" fill="#0e9bc4"/>
        <rect x="348" y="166" width="46" height="26" rx="10" fill="#c9ecff"/>
        <rect x="410" y="166" width="46" height="26" rx="10" fill="#c9ecff"/>
        <rect x="470" y="166" width="46" height="26" rx="10" fill="#c9ecff"/>
        <rect x="538" y="172" width="42" height="24" rx="9" fill="#c9ecff"/>
        <rect x="596" y="172" width="42" height="24" rx="9" fill="#c9ecff"/>
        <rect x="330" y="208" width="320" height="12" rx="6" fill="#ffb703"/>
      </g>
      <g class="train" stroke="#173a4d" stroke-width="5" fill="#173a4d">
        <circle cx="370" cy="226" r="13"/><circle cx="430" cy="226" r="13"/><circle cx="560" cy="226" r="13"/><circle cx="620" cy="226" r="13"/>
      </g>
      <g class="train" fill="#fff">
        <circle cx="370" cy="226" r="4"/><circle cx="430" cy="226" r="4"/><circle cx="560" cy="226" r="4"/><circle cx="620" cy="226" r="4"/>
      </g>
      <!-- speed puffs -->
      <g class="puff" fill="#ffffff" stroke="#bcd9e8" stroke-width="2">
        <ellipse cx="215" cy="198" rx="28" ry="13"/><ellipse cx="172" cy="206" rx="22" ry="11"/><ellipse cx="136" cy="212" rx="15" ry="9"/>
      </g>
      <g class="train" stroke="#173a4d" stroke-width="5">
        <!-- pantograph -->
        <path d="M508 118 L518 150 M528 118 L518 150 M518 150 L518 156" fill="none"/>
        <circle cx="518" cy="115" r="4.5" fill="#173a4d"/>
        <!-- rear car -->
        <rect x="250" y="156" width="112" height="66" rx="18" fill="#0e9bc4"/>
        <rect x="266" y="172" width="34" height="24" rx="9" fill="#c9ecff"/>
        <rect x="312" y="172" width="34" height="24" rx="9" fill="#c9ecff"/>
        <rect x="254" y="208" width="104" height="12" rx="6" fill="#ffb703"/>
        <!-- gangway -->
        <rect x="358" y="170" width="26" height="34" rx="8" fill="#085e7d"/>
        <!-- lead car -->
        <rect x="380" y="150" width="282" height="72" rx="30" fill="#0e9bc4"/>
        <path d="M656 150 Q704 154 712 184 Q717 206 700 220 Q694 222 682 222 L660 222 Z" fill="#0e9bc4"/>
        <rect x="400" y="166" width="36" height="24" rx="9" fill="#c9ecff"/>
        <rect x="446" y="166" width="36" height="24" rx="9" fill="#c9ecff"/>
        <rect x="492" y="166" width="36" height="24" rx="9" fill="#c9ecff"/>
        <rect x="538" y="166" width="36" height="24" rx="9" fill="#c9ecff"/>
        <rect x="384" y="206" width="330" height="12" rx="6" fill="#ffb703"/>
        <!-- cute face on the nose -->
        <circle cx="674" cy="180" r="4.5" fill="#173a4d" stroke="none"/>
        <circle cx="688" cy="180" r="4.5" fill="#173a4d" stroke="none"/>
        <path d="M672 189 Q681 196 690 189" fill="none" stroke="#173a4d" stroke-width="3"/>
        <circle cx="665" cy="188" r="3.5" fill="#ff9bb0" stroke="none"/>
        <circle cx="697" cy="188" r="3.5" fill="#ff9bb0" stroke="none"/>
      </g>
      <g class="train" stroke="#173a4d" stroke-width="5" fill="#173a4d">
        <circle cx="296" cy="226" r="13"/><circle cx="420" cy="226" r="13"/><circle cx="480" cy="226" r="13"/><circle cx="540" cy="226" r="13"/><circle cx="600" cy="226" r="13"/><circle cx="660" cy="226" r="13"/>
      </g>
      <g class="train" fill="#fff">
        <circle cx="296" cy="226" r="4"/><circle cx="420" cy="226" r="4"/><circle cx="480" cy="226" r="4"/><circle cx="540" cy="226" r="4"/><circle cx="600" cy="226" r="4"/><circle cx="660" cy="226" r="4"/>
      </g>
      <text x="380" y="290" text-anchor="middle" font-size="20" font-weight="bold" fill="#085e7d" font-family="Comic Sans MS, sans-serif">Gombak ➜ Kuala Terengganu · 3 hours of fun!</text>
    </svg>
    <h1 data-eragon-text="title">Terengganu by ECRL 🚆🌴</h1>
    <p class="sub" data-eragon-text="subtitle">25 – 27 December 2026 · Gombak ➜ Kuala Terengganu ➜ Gombak · ~3 hrs each way</p>
    <div class="badges">
      <span class="badge b1">🎟️ Tickets booked — let's go!</span>
      <span class="badge b2">⛈️ Monsoon: no islands, no sea swimming</span>
      <span class="badge b3">🎫 ECRL fare ~RM95–125 one way</span>
    </div>
    <div class="notice"><b>Monsoon reminder:</b> no island trips or sea swimming in December — big waves are for watching from the shore, not swimming. Ratings are indicative Google ratings.</div>
  </header>

  <h2><span class="dot"></span>Where to go — the 3 days ⭐</h2>
  <div class="days" id="days"></div>

  <h2><span class="dot"></span>Highest-reviewed places ⭐</h2>
  <div class="grid" id="places"></div>

  <div class="rail"></div>
  <footer data-eragon-text="footer">Terengganu trip 25–27 Dec 2026 · ECRL service launched 12 Dec 2026 · Islands closed Oct–Feb (monsoon)</footer>
</div>
<script>
async function main(){
  const days = [{"day": 1, "date": "Fri 25 Dec", "title": "Arrival + Chinatown evening", "icon": "street", "steps": [{"time": "Midday", "text": "Arrive Kuala Nerus (~3h ride), check in near Chinatown / Waterfront."}, {"time": "Afternoon", "text": "KT Chinatown (Jalan Kampung Cina): murals, turtle arch, Ho Ann Kiong Temple, White Mosque. ⭐ 4.4"}, {"time": "Evening", "text": "Chinatown street food — keropok lekor, nasi dagang, satay; sunset stroll at KT Waterfront. ⭐ 4.4"}]}, {"day": 2, "date": "Sat 26 Dec", "title": "Best of KT city day", "icon": "mosque", "steps": [{"time": "Morning", "text": "Crystal Mosque (Masjid Kristal), Taman Tamadun Islam — top-rated must-see. ⭐ 4.5"}, {"time": "Late morning", "text": "Islamic Civilization Park monument replicas + Terengganu State Museum (Losong). ⭐ 4.4 each"}, {"time": "Lunch", "text": "Pasar Payang Central Market — batik, songket, kuih; try nasi kerabu or laksam. ⭐ 4.3"}, {"time": "Sunset", "text": "Bukit Puteri fort hill view, then Pantai Batu Burok for the famous sunset (no swimming, monsoon). ⭐ 4.4"}]}, {"day": 3, "date": "Sun 27 Dec", "title": "Day trip + homeward", "icon": "van", "steps": [{"time": "Best reviewed", "text": "Kemaman / Chukai: Kopitiam coffee, satar & otak-otak, then Pantai Kemasik. ⭐ 4.4–4.5"}, {"time": "Quieter", "text": "Marang / Setiu: fishing villages, fish-cracker workshops, Pantai Bidara. ⭐ 4.3"}, {"time": "Or chill", "text": "KT day: batik painting workshop, heritage walk, keropok lekor stalls in Losong. ⭐ 4.5"}, {"time": "Evening", "text": "Souvenir run + ECRL home from Kuala Nerus (ticket booked)."}]}];
  const places = [{"name": "Crystal Mosque (Masjid Kristal)", "area": "Taman Tamadun Islam", "rating": "4.5", "type": "Must-see", "icon": "mosque"}, {"name": "Keropok Lekor stalls, Losong", "area": "Losong", "rating": "4.5", "type": "Local food", "icon": "food"}, {"name": "Pantai Kemasik", "area": "Kemaman day trip", "rating": "4.5", "type": "Beach viewpoint", "icon": "beach"}, {"name": "KT Chinatown (Jalan Kampung Cina)", "area": "City centre", "rating": "4.4", "type": "Heritage walk", "icon": "street"}, {"name": "Terengganu State Museum", "area": "Losong", "rating": "4.4", "type": "Museum", "icon": "museum"}, {"name": "Pantai Batu Burok", "area": "Batu Burok", "rating": "4.4", "type": "Sunset beach", "icon": "beach"}, {"name": "Islamic Civilization Park", "area": "Pulau Wan Man", "rating": "4.4", "type": "Monument park", "icon": "park"}, {"name": "Kemaman Kopitiam (Hai Peng), Chukai", "area": "Kemaman day trip", "rating": "4.4", "type": "Food stop", "icon": "food"}, {"name": "Pasar Payang (Central Market)", "area": "City centre", "rating": "4.3", "type": "Shopping & kuih", "icon": "market"}, {"name": "Bukit Puteri", "area": "Waterfront", "rating": "4.3", "type": "Viewpoint & fort", "icon": "hill"}, {"name": "Pantai Bidara, Marang", "area": "Marang day trip", "rating": "4.3", "type": "Quiet beach", "icon": "beach"}, {"name": "KT River cruise (Tanjung Demong jetty)", "area": "KT river", "rating": "4.2", "type": "River cruise", "icon": "boat"}];

  const icons = {
    train: '<circle cx="24" cy="24" r="21" fill="#0e9bc4" stroke="#173a4d" stroke-width="3"/><rect x="12" y="13" width="24" height="15" rx="6" fill="#c9ecff" stroke="#173a4d" stroke-width="3"/><circle cx="16" cy="34" r="4" fill="#173a4d"/><circle cx="32" cy="34" r="4" fill="#173a4d"/>',
    mosque: '<circle cx="24" cy="24" r="21" fill="#8fd6ff" stroke="#173a4d" stroke-width="3"/><path d="M24 10 Q33 20 30 32 H18 Q15 20 24 10Z" fill="#fff" stroke="#173a4d" stroke-width="3"/><rect x="14" y="32" width="20" height="6" fill="#0e9bc4" stroke="#173a4d" stroke-width="2"/>',
    van: '<circle cx="24" cy="24" r="21" fill="#ffb703" stroke="#173a4d" stroke-width="3"/><rect x="9" y="17" width="22" height="12" rx="3" fill="#fff" stroke="#173a4d" stroke-width="3"/><rect x="31" y="20" width="9" height="9" rx="2" fill="#fff" stroke="#173a4d" stroke-width="3"/><circle cx="15" cy="32" r="4" fill="#173a4d"/><circle cx="34" cy="32" r="4" fill="#173a4d"/>',
    street: '<circle cx="24" cy="24" r="21" fill="#ff6b6b" stroke="#173a4d" stroke-width="3"/><rect x="10" y="22" width="28" height="12" fill="#fff" stroke="#173a4d" stroke-width="3"/><path d="M10 22 L14 16 H34 L38 22Z" fill="#ffb703" stroke="#173a4d" stroke-width="3"/>',
    museum: '<circle cx="24" cy="24" r="21" fill="#2fbf71" stroke="#173a4d" stroke-width="3"/><path d="M12 20 L24 11 L36 20Z" fill="#fff" stroke="#173a4d" stroke-width="3"/><rect x="13" y="20" width="22" height="12" fill="#fff" stroke="#173a4d" stroke-width="3"/><path d="M17 24v6M21 24v6M27 24v6M31 24v6" stroke="#173a4d" stroke-width="2.5"/>',
    market: '<circle cx="24" cy="24" r="21" fill="#ffb703" stroke="#173a4d" stroke-width="3"/><path d="M11 16 Q24 8 37 16 L35 22 Q24 16 13 22Z" fill="#ff6b6b" stroke="#173a4d" stroke-width="3"/><rect x="15" y="24" width="18" height="9" fill="#fff" stroke="#173a4d" stroke-width="3"/>',
    hill: '<circle cx="24" cy="24" r="21" fill="#2fbf71" stroke="#173a4d" stroke-width="3"/><path d="M8 33 L24 13 L40 33Z" fill="#fff3d6" stroke="#173a4d" stroke-width="3"/><circle cx="24" cy="10" r="3" fill="#ff6b6b" stroke="#173a4d" stroke-width="2"/>',
    beach: '<circle cx="24" cy="24" r="21" fill="#0e9bc4" stroke="#173a4d" stroke-width="3"/><path d="M8 28 Q16 24 24 28 T40 28 V38 H8Z" fill="#fff3d6" stroke="#173a4d" stroke-width="3"/><path d="M30 12 Q26 16 28 24" stroke="#173a4d" stroke-width="3" fill="none"/><path d="M30 12 Q36 12 38 17 Q33 16 30 17 M30 12 Q24 11 22 16 Q27 15 30 16" fill="#2fbf71" stroke="#173a4d" stroke-width="2.5"/>',
    park: '<circle cx="24" cy="24" r="21" fill="#8fd6ff" stroke="#173a4d" stroke-width="3"/><rect x="17" y="26" width="14" height="10" fill="#fff" stroke="#173a4d" stroke-width="3"/><path d="M17 26 Q24 16 31 26Z" fill="#8fd6ff" stroke="#173a4d" stroke-width="3"/><circle cx="24" cy="17" r="3" fill="#ffb703" stroke="#173a4d" stroke-width="2"/>',
    food: '<circle cx="24" cy="24" r="21" fill="#ff6b6b" stroke="#173a4d" stroke-width="3"/><path d="M13 24 Q24 34 35 24" fill="none" stroke="#173a4d" stroke-width="3"/><circle cx="17" cy="20" r="4" fill="#fff3d6" stroke="#173a4d" stroke-width="2.5"/><circle cx="25" cy="18" r="4" fill="#fff3d6" stroke="#173a4d" stroke-width="2.5"/><circle cx="32" cy="20" r="4" fill="#fff3d6" stroke="#173a4d" stroke-width="2.5"/>',
    boat: '<circle cx="24" cy="24" r="21" fill="#0e9bc4" stroke="#173a4d" stroke-width="3"/><path d="M11 26 H37 L32 33 H16Z" fill="#ffb703" stroke="#173a4d" stroke-width="3"/><rect x="23" y="14" width="2.5" height="12" fill="#173a4d"/><path d="M25 14 L34 22 H25Z" fill="#fff" stroke="#173a4d" stroke-width="2.5"/>'
  };

  const d = document.getElementById("days");
  d.innerHTML = days.map(day => `
    <div class="day">
      <span class="tab">Day ${day.day}</span>
      <h3>${day.date} · ${day.title}</h3>
      ${day.steps.map(s => `
        <div class="step">
          <div class="t">${s.time}</div>
          <p>${s.text}</p>
        </div>`).join("")}
    </div>`).join("");

  const p = document.getElementById("places");
  p.innerHTML = places.map(pl => `
    <div class="place">
      <div class="top">
        <svg class="pic" viewBox="0 0 48 48">${icons[pl.icon] || icons.beach}</svg>
        <div>
          <div class="name">${pl.name}</div>
          <div class="meta">${pl.area}</div>
        </div>
      </div>
      <div><span class="stars">★</span> <span class="rate">${pl.rating}</span> <span class="tag">${pl.type}</span></div>
    </div>`).join("");
}
main().catch(e => { console.error(e); document.body.insertAdjacentHTML("beforeend", `<p style="color:#b00;text-align:center">Failed to load data: ${e}</p>`); });

</script>
</body>
</html>
