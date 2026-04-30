<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Force Field Analysis – Hand Drawn Style</title>
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@400;600;700&family=Architects+Daughter&family=Patrick+Hand&display=swap" rel="stylesheet">
<style>
* { margin:0; padding:0; box-sizing:border-box; }

body {
  background: #f5f0e8;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  min-height: 100vh;
  padding: 20px;
  font-family: 'Caveat', cursive;
}

.poster {
  width: 794px;
  min-height: 1123px;
  background: #fffef9;
  position: relative;
  overflow: hidden;
  border: 2px solid #ccc;
  padding: 40px 44px;
  box-shadow: 4px 4px 20px rgba(0,0,0,0.15);
}

/* ── PAPER TEXTURE ── */
.poster::before {
  content: '';
  position: absolute; inset: 0;
  background-image:
    repeating-linear-gradient(0deg, transparent, transparent 27px, rgba(100,160,200,0.06) 27px, rgba(100,160,200,0.06) 28px);
  pointer-events: none;
  z-index: 0;
}

/* ── ALL CONTENT ABOVE TEXTURE ── */
.poster > * { position: relative; z-index: 2; }

/* ── SVG DECORATIONS (behind content) ── */
.deco-svg {
  position: absolute;
  z-index: 1;
  pointer-events: none;
  opacity: 0.18;
}

/* ── TITLE AREA ── */
.title-area {
  text-align: center;
  margin-bottom: 6px;
  position: relative;
}

.subtitle-label {
  font-family: 'Patrick Hand', cursive;
  font-size: 13px;
  color: #5b9ab5;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 4px;
}

.main-title {
  font-family: 'Caveat', cursive;
  font-size: 58px;
  font-weight: 700;
  color: #2a6b8a;
  line-height: 1;
  text-shadow: 3px 3px 0px rgba(42,107,138,0.15);
  position: relative;
  display: inline-block;
}

.main-title::after {
  content: '';
  display: block;
  height: 4px;
  background: linear-gradient(90deg, transparent, #5bc4e0, #2a6b8a, #5bc4e0, transparent);
  border-radius: 4px;
  margin-top: 2px;
  opacity: 0.5;
}

.topic-title {
  font-family: 'Patrick Hand', cursive;
  font-size: 17px;
  color: #3a8aaa;
  margin-top: 4px;
}

/* ── WAVY DIVIDER ── */
.wavy {
  width: 100%;
  height: 24px;
  margin: 8px 0;
}

/* ── STATUS QUO BADGE ── */
.status-badge {
  text-align: center;
  margin: 4px 0 12px;
}
.status-inner {
  display: inline-block;
  border: 2.5px dashed #5bc4e0;
  border-radius: 30px;
  padding: 5px 28px;
  font-family: 'Patrick Hand', cursive;
  font-size: 14px;
  color: #2a6b8a;
  background: rgba(91,196,224,0.08);
}

/* ── MAIN LAYOUT ── */
.main-grid {
  display: grid;
  grid-template-columns: 1fr 32px 1fr;
  gap: 0 0;
  margin-bottom: 14px;
  min-height: 500px;
}

/* CENTER LINE */
.center-divider {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
}
.center-line {
  width: 3px;
  flex: 1;
  border-left: 3px dashed rgba(42,107,138,0.4);
  margin: 0 auto;
}

/* COLUMNS */
.col { display: flex; flex-direction: column; gap: 8px; padding: 0 8px; }
.col-left { align-items: flex-end; }
.col-right { align-items: flex-start; }

/* COL HEADER */
.col-header {
  font-family: 'Caveat', cursive;
  font-size: 19px;
  font-weight: 700;
  margin-bottom: 6px;
  display: flex;
  align-items: center;
  gap: 6px;
}
.col-left .col-header { color: #2a8a5a; flex-direction: row-reverse; }
.col-right .col-header { color: #c0392b; }

/* FORCE ITEM */
.force-item {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 4px;
}
.col-left .force-item { flex-direction: row-reverse; }

/* STICKY NOTE */
.sticky {
  flex: 1;
  border-radius: 2px 12px 12px 2px;
  padding: 9px 13px;
  font-family: 'Patrick Hand', cursive;
  font-size: 13.5px;
  line-height: 1.4;
  position: relative;
  box-shadow: 2px 3px 6px rgba(0,0,0,0.1), -1px -1px 0 rgba(0,0,0,0.05);
}
.sticky.green {
  background: #d4f5e0;
  border-left: 4px solid #2a8a5a;
  color: #1a5a38;
  border-radius: 2px 12px 12px 2px;
}
.col-left .sticky.green {
  border-radius: 12px 2px 2px 12px;
  border-left: none;
  border-right: 4px solid #2a8a5a;
  text-align: right;
}
.sticky.red {
  background: #fde8e8;
  border-left: 4px solid #c0392b;
  color: #7b1111;
  border-radius: 2px 12px 12px 2px;
}

/* SCORE BADGE */
.score {
  font-family: 'Caveat', cursive;
  font-size: 22px;
  font-weight: 700;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  box-shadow: 1px 2px 4px rgba(0,0,0,0.15);
}
.score.green { background: #2a8a5a; color: white; }
.score.red { background: #c0392b; color: white; }

/* ARROW */
.force-arrow {
  font-size: 18px;
  flex-shrink: 0;
}

/* ── TOTALS ROW ── */
.totals-row {
  display: grid;
  grid-template-columns: 1fr 32px 1fr;
  margin-bottom: 12px;
}
.total-card {
  margin: 0 8px;
  border-radius: 12px;
  padding: 10px 16px;
  display: flex;
  align-items: center;
  gap: 10px;
  border: 2.5px solid;
}
.total-card.green-total {
  background: rgba(212,245,224,0.6);
  border-color: #2a8a5a;
  flex-direction: row-reverse;
  justify-content: flex-start;
}
.total-card.red-total {
  background: rgba(253,232,232,0.6);
  border-color: #c0392b;
}
.total-num {
  font-family: 'Caveat', cursive;
  font-size: 36px;
  font-weight: 700;
  line-height: 1;
}
.total-card.green-total .total-num { color: #2a8a5a; }
.total-card.red-total .total-num { color: #c0392b; }
.total-label {
  font-family: 'Patrick Hand', cursive;
  font-size: 12px;
  color: #666;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* ── INSIGHT BOX ── */
.insight-box {
  background: rgba(255,240,180,0.55);
  border: 2.5px solid #e6c200;
  border-radius: 16px;
  padding: 14px 20px;
  margin-bottom: 12px;
  position: relative;
  font-family: 'Patrick Hand', cursive;
  font-size: 14px;
  color: #5a4200;
  line-height: 1.6;
  box-shadow: 2px 3px 8px rgba(0,0,0,0.07);
}
.insight-box::before {
  content: '💡 Insight Strategis — Lewin\'s Force Field';
  display: block;
  font-family: 'Caveat', cursive;
  font-size: 17px;
  font-weight: 700;
  color: #8a6500;
  margin-bottom: 6px;
}
.insight-box strong { color: #8a3000; }

/* ── CONTEXT TAGS ── */
.context-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 4px;
  flex-wrap: wrap;
  gap: 8px;
}
.company-tags { display: flex; gap: 8px; flex-wrap: wrap; }
.tag {
  font-family: 'Patrick Hand', cursive;
  font-size: 12px;
  background: rgba(91,196,224,0.15);
  border: 1.5px solid #5bc4e0;
  color: #2a6b8a;
  border-radius: 20px;
  padding: 3px 12px;
}
.fw-label {
  font-family: 'Patrick Hand', cursive;
  font-size: 11px;
  color: #aaa;
  text-align: right;
}

/* ── DECORATIVE SVG DRAWINGS ── */
svg.deco { position: absolute; pointer-events: none; z-index: 1; }

/* jellyfish bottom right */
.jelly-svg { bottom: 20px; right: 10px; opacity: 0.12; }
/* wave top */
.wave-top { top: 0; left: 0; opacity: 0.08; }
/* shells */
.shells-svg { bottom: 40px; left: 10px; opacity: 0.12; }
/* bubbles */
.bubbles-svg { top: 80px; right: 30px; opacity: 0.1; }

/* small doodle arrows in columns */
.doodle-arrow {
  font-size: 20px;
  opacity: 0.45;
  align-self: center;
}
.col-left .doodle-arrow { transform: scaleX(-1); }
</style>
</head>
<body>
<div class="poster">

  <!-- DECORATIVE SVG: Jellyfish bottom right -->
  <svg class="deco jelly-svg" width="200" height="280" viewBox="0 0 200 280">
    <ellipse cx="100" cy="80" rx="70" ry="55" fill="none" stroke="#2a6b8a" stroke-width="3"/>
    <ellipse cx="100" cy="80" rx="50" ry="38" fill="none" stroke="#5bc4e0" stroke-width="2"/>
    <path d="M55 120 Q50 160 45 200 Q48 220 52 240" fill="none" stroke="#2a6b8a" stroke-width="2" stroke-linecap="round"/>
    <path d="M75 130 Q72 170 68 210 Q70 230 73 250" fill="none" stroke="#5bc4e0" stroke-width="1.5" stroke-linecap="round"/>
    <path d="M100 135 Q100 175 100 215 Q101 235 102 260" fill="none" stroke="#2a6b8a" stroke-width="2" stroke-linecap="round"/>
    <path d="M125 130 Q128 170 132 210 Q130 230 127 250" fill="none" stroke="#5bc4e0" stroke-width="1.5" stroke-linecap="round"/>
    <path d="M145 120 Q150 160 155 200 Q152 220 148 240" fill="none" stroke="#2a6b8a" stroke-width="2" stroke-linecap="round"/>
    <circle cx="70" cy="70" r="8" fill="none" stroke="#5bc4e0" stroke-width="1.5"/>
    <circle cx="130" cy="65" r="6" fill="none" stroke="#5bc4e0" stroke-width="1.5"/>
  </svg>

  <!-- DECORATIVE SVG: Shells bottom left -->
  <svg class="deco shells-svg" width="160" height="140" viewBox="0 0 160 140">
    <path d="M30 80 Q10 60 20 40 Q30 20 50 30 Q70 40 60 60 Q50 80 30 80Z" fill="none" stroke="#2a6b8a" stroke-width="2"/>
    <path d="M30 80 Q40 65 50 60 M30 80 Q35 68 45 55 M30 80 Q32 70 38 52" fill="none" stroke="#5bc4e0" stroke-width="1.2"/>
    <path d="M110 60 Q90 40 100 20 Q112 5 128 18 Q144 32 130 50 Q116 68 110 60Z" fill="none" stroke="#2a6b8a" stroke-width="2"/>
    <circle cx="55" cy="110" r="18" fill="none" stroke="#5bc4e0" stroke-width="2"/>
    <path d="M42 100 Q55 92 68 100 M40 108 Q55 100 70 108 M42 116 Q55 108 68 116" fill="none" stroke="#2a6b8a" stroke-width="1"/>
    <!-- starfish -->
    <path d="M140 110 L140 90 M140 110 L155 120 M140 110 L150 126 M140 110 L130 126 M140 110 L125 120" fill="none" stroke="#5bc4e0" stroke-width="3" stroke-linecap="round"/>
  </svg>

  <!-- DECORATIVE: bubbles top right area -->
  <svg class="deco bubbles-svg" width="120" height="200" viewBox="0 0 120 200">
    <circle cx="80" cy="30" r="12" fill="none" stroke="#5bc4e0" stroke-width="1.5"/>
    <circle cx="40" cy="70" r="8" fill="none" stroke="#2a6b8a" stroke-width="1.5"/>
    <circle cx="90" cy="100" r="6" fill="none" stroke="#5bc4e0" stroke-width="1.2"/>
    <circle cx="20" cy="130" r="10" fill="none" stroke="#2a6b8a" stroke-width="1.5"/>
    <circle cx="70" cy="160" r="5" fill="none" stroke="#5bc4e0" stroke-width="1"/>
    <circle cx="100" cy="180" r="8" fill="none" stroke="#2a6b8a" stroke-width="1.5"/>
  </svg>

  <!-- DECORATIVE: small fish top left -->
  <svg class="deco" style="top:30px;left:20px;opacity:0.1;" width="80" height="50" viewBox="0 0 80 50">
    <path d="M10 25 Q30 10 55 25 Q30 40 10 25Z" fill="none" stroke="#2a6b8a" stroke-width="2"/>
    <path d="M55 25 L70 10 L70 40 Z" fill="none" stroke="#2a6b8a" stroke-width="2"/>
    <circle cx="22" cy="22" r="3" fill="#2a6b8a"/>
  </svg>

  <!-- DECORATIVE: seaweed left mid -->
  <svg class="deco" style="top:300px;left:0px;opacity:0.09;" width="50" height="200" viewBox="0 0 50 200">
    <path d="M25 200 Q10 170 25 140 Q40 110 25 80 Q10 50 25 20" fill="none" stroke="#2a8a5a" stroke-width="3" stroke-linecap="round"/>
    <path d="M35 200 Q50 175 35 150 Q20 125 35 100 Q50 75 35 50" fill="none" stroke="#5bc4e0" stroke-width="2" stroke-linecap="round"/>
  </svg>

  <!-- ── TITLE ── -->
  <div class="title-area">
    <div class="subtitle-label">✦ Manajemen Perubahan · Lewin's Framework ✦</div>
    <div class="main-title">Force Field Analysis</div>
    <div class="topic-title">Transformasi Digital Perusahaan Indonesia</div>
  </div>

  <!-- WAVY -->
  <svg class="wavy" viewBox="0 0 794 24" preserveAspectRatio="none">
    <path d="M0 12 Q99 2 198 12 Q297 22 396 12 Q495 2 594 12 Q693 22 794 12" fill="none" stroke="#5bc4e0" stroke-width="2" opacity="0.5"/>
    <path d="M0 16 Q99 6 198 16 Q297 26 396 16 Q495 6 594 16 Q693 26 794 16" fill="none" stroke="#2a6b8a" stroke-width="1.2" opacity="0.3"/>
  </svg>

  <!-- STATUS QUO -->
  <div class="status-badge">
    <div class="status-inner">⟡ Status Quo : Adopsi AI & Otomasi ⟡</div>
  </div>

  <!-- MAIN GRID -->
  <div class="main-grid">

    <!-- LEFT: DRIVING -->
    <div class="col col-left">
      <div class="col-header">
        <span>🌊</span>
        <span>Kekuatan Pendorong</span>
      </div>

      <div class="force-item">
        <span class="doodle-arrow">➜</span>
        <div class="sticky green">Tekanan kompetitor global yang sudah pakai AI</div>
        <div class="score green">+5</div>
      </div>

      <div class="force-item">
        <span class="doodle-arrow">➜</span>
        <div class="sticky green">Efisiensi biaya operasional jangka panjang</div>
        <div class="score green">+4</div>
      </div>

      <div class="force-item">
        <span class="doodle-arrow">➜</span>
        <div class="sticky green">Dukungan pemerintah — Roadmap Industri 4.0</div>
        <div class="score green">+4</div>
      </div>

      <div class="force-item">
        <span class="doodle-arrow">➜</span>
        <div class="sticky green">Generasi muda & karyawan baru melek digital</div>
        <div class="score green">+3</div>
      </div>

      <div class="force-item">
        <span class="doodle-arrow">➜</span>
        <div class="sticky green">Permintaan pasar akan layanan berbasis data</div>
        <div class="score green">+3</div>
      </div>
    </div>

    <!-- CENTER -->
    <div class="center-divider">
      <div class="center-line"></div>
    </div>

    <!-- RIGHT: RESTRAINING -->
    <div class="col col-right">
      <div class="col-header">
        <span>🪨</span>
        <span>Kekuatan Penghambat</span>
      </div>

      <div class="force-item">
        <div class="score red">-5</div>
        <div class="sticky red">Budaya kerja birokratis & mindset defensif</div>
        <span class="doodle-arrow" style="transform:none">⬅</span>
      </div>

      <div class="force-item">
        <div class="score red">-5</div>
        <div class="sticky red">SDM belum siap — kesenjangan skill digital</div>
        <span class="doodle-arrow" style="transform:none">⬅</span>
      </div>

      <div class="force-item">
        <div class="score red">-4</div>
        <div class="sticky red">Biaya investasi teknologi & infrastruktur tinggi</div>
        <span class="doodle-arrow" style="transform:none">⬅</span>
      </div>

      <div class="force-item">
        <div class="score red">-4</div>
        <div class="sticky red">Ketakutan karyawan akan kehilangan pekerjaan</div>
        <span class="doodle-arrow" style="transform:none">⬅</span>
      </div>

      <div class="force-item">
        <div class="score red">-3</div>
        <div class="sticky red">Sistem legacy lama susah diintegrasikan</div>
        <span class="doodle-arrow" style="transform:none">⬅</span>
      </div>
    </div>
  </div>

  <!-- WAVY 2 -->
  <svg class="wavy" viewBox="0 0 794 24" preserveAspectRatio="none">
    <path d="M0 12 Q99 22 198 12 Q297 2 396 12 Q495 22 594 12 Q693 2 794 12" fill="none" stroke="#5bc4e0" stroke-width="2" opacity="0.4"/>
  </svg>

  <!-- TOTALS -->
  <div class="totals-row">
    <div>
      <div class="total-card green-total">
        <div>
          <div class="total-label">Total Pendorong</div>
          <div class="total-num">+19</div>
        </div>
        <span style="font-size:26px">🌿</span>
      </div>
    </div>
    <div style="display:flex;align-items:center;justify-content:center;">
      <div style="border-left:2px dashed #ccc; height:50px;"></div>
    </div>
    <div>
      <div class="total-card red-total">
        <span style="font-size:26px">🧱</span>
        <div>
          <div class="total-label">Total Penghambat</div>
          <div class="total-num">-21</div>
        </div>
      </div>
    </div>
  </div>

  <!-- INSIGHT -->
  <div class="insight-box">
    Penghambat (–21) lebih besar dari Pendorong (+19) → perubahan <strong>tidak akan terjadi</strong> hanya dengan menambah teknologi! Naluri kita adalah mendorong lebih keras — tapi Fisika Lewin mengatakan sebaliknya: <strong>hilangkan hambatan dulu</strong>. Lakukan reskilling SDM, bangun budaya adaptif, dan kelola ketakutan karyawan <strong>sebelum</strong> deploy sistem AI baru.
  </div>

  <!-- FOOTER -->
  <div class="context-row">
    <div>
      <div style="font-family:'Patrick Hand',cursive;font-size:11px;color:#aaa;margin-bottom:4px;">Contoh Perusahaan:</div>
      <div class="company-tags">
        <span class="tag">GoTo</span>
        <span class="tag">Bank Mandiri</span>
        <span class="tag">Telkom Indonesia</span>
      </div>
    </div>
    <div class="fw-label">
      Lewin's Force Field Analysis<br>
      Manajemen Perubahan · 2026
    </div>
  </div>

</div>
</body>
</html>
