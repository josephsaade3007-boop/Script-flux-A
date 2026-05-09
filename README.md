<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Script Maître VSL — Réparateur du Peuple</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=Manrope:wght@300;400;500;600;700;800&display=swap');

*,*::before,*::after{margin:0;padding:0;box-sizing:border-box;}

:root {
  --white:   #FFFFFF;
  --off:     #F7F9FC;
  --ice:     #EEF4FF;
  --blue-l:  #C7D9FF;
  --blue:    #3B6EF5;
  --navy:    #0D1B3E;
  --mid:     #8A96B0;
  --border:  #E4EBF8;
  --success: #34C77B;
  --warn:    #F59E0B;
  --red:     #EF4444;
  --meta-bg: #0d1117;
  --meta-b:  #3d5afe;
  --meta-t:  #8ab4f8;
}

body {
  background: #F0F4FB;
  font-family: 'Manrope', sans-serif;
  color: var(--navy);
}

/* PRINT */
@media print {
  header { position: relative; }
  .no-print { display: none; }
  body { background: white; }
  .row { page-break-inside: avoid; }
}

/* ── HEADER ── */
header {
  background: var(--navy);
  padding: 16px 40px;
  display: flex; align-items: center; justify-content: space-between;
  position: sticky; top: 0; z-index: 100;
}
.h-left h1 {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 16px; font-weight: 800; color: white;
}
.h-left p { font-size: 11px; color: var(--mid); margin-top: 2px; }
.h-pills { display: flex; gap: 8px; align-items: center; }
.hpill {
  padding: 4px 12px; border-radius: 20px;
  font-size: 10px; font-weight: 700; letter-spacing: 0.5px;
}
.hp-b { background: rgba(59,110,245,0.25); color: #7aaeff; border: 1px solid rgba(59,110,245,0.3); }
.hp-d { background: rgba(61,90,254,0.2); color: var(--meta-t); border: 1px solid rgba(61,90,254,0.3); }
.hp-g { background: rgba(52,199,123,0.2); color: #5cdd9b; border: 1px solid rgba(52,199,123,0.3); }
.hp-w { background: rgba(245,158,11,0.2); color: #fbbf24; border: 1px solid rgba(245,158,11,0.3); }

/* ── CONTAINER ── */
.wrap { max-width: 1100px; margin: 0 auto; padding: 32px 24px 80px; }

/* ── INTRO ── */
.intro-grid {
  display: grid; grid-template-columns: repeat(4,1fr); gap: 10px;
  margin-bottom: 28px;
}
.ig-card {
  background: white; border: 1.5px solid var(--border);
  border-radius: 12px; padding: 14px 16px;
}
.ig-label {
  font-size: 9px; font-weight: 800; letter-spacing: 2px;
  text-transform: uppercase; color: var(--mid); margin-bottom: 4px;
}
.ig-val {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 13px; font-weight: 700; color: var(--navy);
}

/* ── LEGEND ── */
.legend {
  display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 28px;
}
.leg {
  display: flex; align-items: center; gap: 7px;
  padding: 7px 14px; border-radius: 8px;
  font-size: 11px; font-weight: 700; border: 1.5px solid;
}
.leg-meta { background: rgba(13,17,23,0.05); border-color: rgba(61,90,254,0.25); color: var(--navy); }
.leg-motion { background: var(--ice); border-color: var(--blue-l); color: var(--blue); }
.leg-vo { background: rgba(52,199,123,0.06); border-color: rgba(52,199,123,0.3); color: #1a6640; }
.leg-note { background: rgba(245,158,11,0.06); border-color: rgba(245,158,11,0.25); color: #7a5000; }

/* ── PART HEADER ── */
.part-head {
  display: flex; align-items: center; gap: 14px;
  background: var(--navy); border-radius: 12px;
  padding: 14px 20px; margin: 32px 0 14px;
}
.ph-num {
  width: 36px; height: 36px; border-radius: 9px;
  display: flex; align-items: center; justify-content: center;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 15px; font-weight: 800; flex-shrink: 0;
  background: rgba(255,255,255,0.12); color: white;
}
.ph-info h2 {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 16px; font-weight: 800; color: white;
}
.ph-info p { font-size: 11px; color: rgba(255,255,255,0.45); margin-top: 2px; }
.ph-tags { margin-left: auto; display: flex; gap: 6px; }
.ph-tag {
  font-size: 9px; font-weight: 800; letter-spacing: 1px; text-transform: uppercase;
  padding: 3px 10px; border-radius: 5px;
}
.pt-meta { background: rgba(61,90,254,0.25); color: #8ab4f8; }
.pt-motion { background: rgba(59,110,245,0.25); color: #93c5fd; }
.pt-mix { background: rgba(52,199,123,0.25); color: #6ee7b7; }

/* ── ROW (one shot) ── */
.row {
  display: grid;
  grid-template-columns: 64px 38px 1fr 1fr;
  border: 1.5px solid var(--border);
  border-radius: 12px; overflow: hidden;
  margin-bottom: 8px; background: white;
}

.row.is-meta { border-color: rgba(61,90,254,0.3); }
.row.is-motion { border-color: var(--blue-l); }
.row.is-ext { border-color: rgba(52,199,123,0.35); }

/* TC */
.tc {
  display: flex; flex-direction: column;
  align-items: center; justify-content: center;
  padding: 12px 6px; gap: 4px;
  border-right: 1.5px solid var(--border);
}
.tc-time {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 11px; font-weight: 800; color: var(--navy);
  text-align: center; line-height: 1.3;
}
.tc-dur {
  font-size: 9px; font-weight: 700; color: var(--mid);
  background: var(--off); padding: 2px 6px; border-radius: 4px;
  letter-spacing: 0.5px;
}

/* TYPE STRIPE */
.type-stripe {
  display: flex; align-items: center; justify-content: center;
  border-right: 1.5px solid var(--border);
  writing-mode: vertical-lr;
  font-size: 8px; font-weight: 800; letter-spacing: 2px;
  text-transform: uppercase; padding: 8px 4px;
}
.ts-meta { background: var(--meta-bg); color: var(--meta-t); }
.ts-motion { background: var(--ice); color: var(--blue); }
.ts-ext { background: rgba(52,199,123,0.08); color: var(--success); }
.ts-silence { background: rgba(245,158,11,0.08); color: var(--warn); }

/* VISUAL COL */
.col-vis {
  padding: 14px 16px;
  border-right: 1.5px solid var(--border);
}

.vis-badge {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: 9px; font-weight: 800; letter-spacing: 1.5px;
  text-transform: uppercase; padding: 3px 8px; border-radius: 5px;
  margin-bottom: 8px;
}
.vb-meta { background: var(--meta-bg); color: var(--meta-t); }
.vb-motion { background: var(--ice); color: var(--blue); }
.vb-ext { background: rgba(52,199,123,0.08); color: var(--success); border: 1px solid rgba(52,199,123,0.2); }

/* Thumbnail */
.thumb {
  width: 100%; aspect-ratio: 16/9;
  border-radius: 8px; margin-bottom: 10px;
  display: flex; align-items: center; justify-content: center;
  font-size: 24px; position: relative; overflow: hidden;
}
.th-meta {
  background: linear-gradient(135deg, #0d1117, #1a2035);
  border: 1px solid rgba(255,255,255,0.06);
}
.th-motion {
  background: linear-gradient(135deg, var(--ice), var(--blue-xl, #E8F0FE));
  border: 1px solid var(--blue-l);
}
.th-ext {
  background: linear-gradient(135deg, #f0fff4, #dcfce7);
  border: 1px solid rgba(52,199,123,0.3);
}
.th-label {
  position: absolute; bottom: 6px; right: 6px;
  font-size: 8px; font-weight: 800; letter-spacing: 1px;
  padding: 2px 6px; border-radius: 3px; text-transform: uppercase;
}
.thl-meta { background: rgba(61,90,254,0.8); color: white; }
.thl-motion { background: rgba(59,110,245,0.8); color: white; }
.thl-ext { background: rgba(52,199,123,0.8); color: white; }

.vis-title {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 13px; font-weight: 800; color: var(--navy);
  margin-bottom: 4px; line-height: 1.3;
}
.vis-desc {
  font-size: 11.5px; color: var(--mid); line-height: 1.6;
}
.vis-desc strong { color: var(--navy); font-weight: 600; }

/* AUDIO COL */
.col-audio { padding: 14px 16px; }

.audio-section { margin-bottom: 12px; }
.audio-section:last-child { margin-bottom: 0; }

.a-label {
  font-size: 9px; font-weight: 800; letter-spacing: 1.5px;
  text-transform: uppercase; margin-bottom: 6px;
  display: flex; align-items: center; gap: 6px;
}
.al-vo { color: var(--success); }
.al-silence { color: var(--warn); }
.al-note { color: var(--blue); }

.a-text {
  font-size: 13px; line-height: 1.8; color: #3a4a6b;
}
.a-text strong { color: var(--navy); font-weight: 700; }
.a-text em { color: var(--blue); font-style: normal; font-weight: 600; }

.pause-pill {
  display: inline-flex; align-items: center; gap: 4px;
  background: rgba(245,158,11,0.1); color: var(--warn);
  font-size: 9px; font-weight: 800; letter-spacing: 1px;
  padding: 2px 8px; border-radius: 4px; margin: 0 3px;
  border: 1px solid rgba(245,158,11,0.2);
}

.silence-block {
  background: rgba(245,158,11,0.05);
  border: 1px solid rgba(245,158,11,0.2);
  border-radius: 8px; padding: 10px 14px;
  font-size: 12px; color: #7a5000; line-height: 1.5;
}

.note-block {
  background: var(--ice); border: 1px solid var(--blue-l);
  border-radius: 8px; padding: 10px 14px;
  font-size: 11.5px; color: #2a3a6b; line-height: 1.5;
}
.note-block strong { font-weight: 700; }

.warn-block {
  background: rgba(245,158,11,0.06);
  border-left: 3px solid var(--warn);
  border-radius: 0 8px 8px 0; padding: 10px 14px;
  font-size: 11.5px; color: #7a5000; line-height: 1.5; margin-top: 8px;
}
.warn-block strong { font-weight: 700; }

/* ── TRANSITION ROW ── */
.transition {
  display: flex; align-items: center; gap: 10px;
  padding: 8px 16px; margin: 4px 0;
  background: rgba(13,27,62,0.03); border-radius: 8px;
  font-size: 11px; color: var(--mid); font-weight: 600;
}
.transition::before,.transition::after { content:''; flex:1; height:1px; background:var(--border); }

/* ── CTA SECTION ── */
.cta-section {
  background: white; border: 1.5px solid var(--border);
  border-radius: 14px; padding: 24px; margin-top: 32px;
}
.cta-section h2 {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 16px; font-weight: 800; margin-bottom: 18px;
}
.cta-mock {
  background: var(--off); border: 1.5px solid var(--border);
  border-radius: 12px; padding: 20px;
}
.cta-video {
  background: var(--navy); border-radius: 10px;
  aspect-ratio: 16/9; display: flex; align-items: center;
  justify-content: center; font-size: 28px; margin-bottom: 16px;
}
.cta-btns { display: flex; flex-direction: column; gap: 10px; }

.btn-pro {
  background: var(--blue); border-radius: 11px;
  padding: 16px 22px; display: flex; align-items: center; justify-content: space-between;
}
.btn-pro .lbl {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 14px; font-weight: 800; color: white;
}
.btn-pro .sub { font-size: 10px; color: rgba(255,255,255,0.65); margin-top: 2px; }
.btn-pro .price {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 20px; font-weight: 800; color: white;
}

.btn-call {
  background: white; border: 1.5px solid var(--border);
  border-radius: 11px; padding: 14px 22px;
  display: flex; align-items: center; justify-content: space-between;
}
.btn-call .lbl {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 13px; font-weight: 700; color: var(--navy);
}
.btn-call .sub { font-size: 10px; color: var(--mid); margin-top: 2px; }
.btn-call .cta-link { font-size: 12px; font-weight: 700; color: var(--blue); }

.btn-starter {
  background: var(--off); border: 1.5px solid var(--border);
  border-radius: 9px; padding: 12px 18px;
  display: flex; align-items: center; justify-content: space-between;
}
.btn-starter .lbl { font-size: 12px; color: var(--mid); flex:1; }
.btn-starter .price {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 14px; font-weight: 800; color: var(--mid);
}

.cta-foot { font-size: 10px; color: var(--mid); text-align: center; margin-top: 10px; }

/* ── COL HEADERS ── */
.col-heads {
  display: grid; grid-template-columns: 64px 38px 1fr 1fr;
  gap: 0; margin-bottom: 6px; padding: 0 2px;
}
.ch { font-size: 9px; font-weight: 800; letter-spacing: 1.5px; text-transform: uppercase; color: var(--mid); padding: 0 12px; }
</style>
</head>
<body>

<header>
  <div class="h-left">
    <h1>🎬 Script Maître VSL — Réparateur du Peuple</h1>
    <p>Audio + Visuel · Plan par plan · Document de production complet</p>
  </div>
  <div class="h-pills">
    <span class="hpill hp-d">👓 Meta POV</span>
    <span class="hpill hp-b">🎨 Motion Claude</span>
    <span class="hpill hp-g">🎙 Voix off</span>
    <span class="hpill hp-w">⏱ 10–12 min</span>
  </div>
</header>

<div class="wrap">

  <!-- INTRO -->
  <div class="intro-grid" style="margin-top:8px">
    <div class="ig-card">
      <div class="ig-label">Format visuel</div>
      <div class="ig-val">Meta POV + Motion Design</div>
    </div>
    <div class="ig-card">
      <div class="ig-label">Format audio</div>
      <div class="ig-val">Voix off — zéro visage</div>
    </div>
    <div class="ig-card">
      <div class="ig-label">Durée cible</div>
      <div class="ig-val">10 min 30 – 12 min</div>
    </div>
    <div class="ig-card">
      <div class="ig-label">Offre présentée</div>
      <div class="ig-val">Pro 397€ → Appel / Starter</div>
    </div>
  </div>

  <!-- LEGEND -->
  <div class="legend">
    <div class="leg leg-meta">👓 Lunettes Meta — Terrain filmé en POV</div>
    <div class="leg leg-motion">🎨 Motion Design — Généré par Claude</div>
    <div class="leg leg-vo">🎙 Voix off — Enregistrée au micro</div>
    <div class="leg leg-note">⚠️ Note de production</div>
  </div>

  <!-- COL HEADERS -->
  <div class="col-heads">
    <div class="ch" style="padding-left:14px">TC</div>
    <div class="ch"></div>
    <div class="ch">Visuel à l'écran</div>
    <div class="ch">Audio + Notes</div>
  </div>

  <!-- ══════════════════════════════
       PARTIE 1 — HOOK
  ══════════════════════════════ -->
  <div class="part-head">
    <div class="ph-num">1</div>
    <div class="ph-info">
      <h2>🔴 Le Hook</h2>
      <p>0:00 – 0:45 · Accrocher en moins de 5 secondes · Mix Meta + Motion Design</p>
    </div>
    <div class="ph-tags">
      <span class="ph-tag pt-meta">👓 Meta</span>
      <span class="ph-tag pt-motion">🎨 Motion</span>
    </div>
  </div>

  <!-- Shot 1 -->
  <div class="row is-meta">
    <div class="tc"><div class="tc-time">0:00<br>→<br>0:12</div><div class="tc-dur">12 sec</div></div>
    <div class="type-stripe ts-meta">META</div>
    <div class="col-vis">
      <div class="thumb th-meta">🚗<div class="th-label thl-meta">POV</div></div>
      <div class="vis-badge vb-meta">👓 Lunettes Meta</div>
      <div class="vis-title">Trajet vers le client</div>
      <div class="vis-desc">Vue POV — <strong>mains sur le volant</strong> ou rue qui défile. Aucun visage.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-silence">⏸ Silence</div>
        <div class="silence-block">Son ambiant naturel uniquement — bruits de rue, voiture, métro. Pas de voix.</div>
      </div>
      <div class="warn-block"><strong>🎵 Tip :</strong> Musique légère possible au montage (lo-fi, instrumental). Créer l'ambiance "en route".</div>
    </div>
  </div>

  <!-- Shot 2 -->
  <div class="row is-meta">
    <div class="tc"><div class="tc-time">0:12<br>→<br>0:20</div><div class="tc-dur">8 sec</div></div>
    <div class="type-stripe ts-meta">META</div>
    <div class="col-vis">
      <div class="thumb th-meta">🚪<div class="th-label thl-meta">POV</div></div>
      <div class="vis-badge vb-meta">👓 Lunettes Meta</div>
      <div class="vis-title">Arrivée chez le client</div>
      <div class="vis-desc">On sonne, la porte s'ouvre. Vue subjective — on entre dans l'appart. <strong>Son naturel du client.</strong></div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-silence">⏸ Silence voix off</div>
        <div class="silence-block">Le client parle naturellement ("ah t'es là", "entre"). Ne pas couper ce son — c'est de l'authenticité pure.</div>
      </div>
    </div>
  </div>

  <!-- Shot 3 -->
  <div class="row is-meta">
    <div class="tc"><div class="tc-time">0:20<br>→<br>0:27</div><div class="tc-dur">7 sec</div></div>
    <div class="type-stripe ts-meta">META</div>
    <div class="col-vis">
      <div class="thumb th-meta">📱<div class="th-label thl-meta">POV</div></div>
      <div class="vis-badge vb-meta">👓 Lunettes Meta</div>
      <div class="vis-title">Téléphone cassé sur la table</div>
      <div class="vis-desc"><strong>Écran fissuré</strong> bien visible. Mains qui posent le kit. Gros plan naturel.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-silence">⏸ Silence</div>
        <div class="silence-block">Laisser le son ambiant. Les images parlent seules ici.</div>
      </div>
      <div class="note-block"><strong>💡 Lumière :</strong> Filmer près d'une fenêtre. Lumière naturelle = image pro sans matériel.</div>
    </div>
  </div>

  <div class="transition">Cut → Motion Design · La voix démarre ici</div>

  <!-- Shot 4 -->
  <div class="row is-motion">
    <div class="tc"><div class="tc-time">0:27<br>→<br>0:45</div><div class="tc-dur">18 sec</div></div>
    <div class="type-stripe ts-motion">MOTION</div>
    <div class="col-vis">
      <div class="thumb th-motion">💶<div class="th-label thl-motion">MOTION</div></div>
      <div class="vis-badge vb-motion">🎨 Motion Design</div>
      <div class="vis-title">Scène 1 — "50€ en 20 minutes"</div>
      <div class="vis-desc"><strong>Chiffre en très grand</strong> sur fond blanc/bleu. Animation pop à l'entrée. Reste pendant toute la voix.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "<strong>50 euros.</strong>"<br>
          <span class="pause-pill">⏸ PAUSE 1 SEC</span><br>
          "En 20 minutes."<br>
          <span class="pause-pill">⏸ PAUSE 1 SEC</span><br>
          "C'est ce que je viens de gagner en réparant un iPhone. Dans le 93, chez un client, chez lui."<br><br>
          "Je m'appelle <em>[Prénom]</em>, je suis le Réparateur du Peuple. Et dans les prochaines minutes, je vais te montrer comment des mecs de 18 ans font <strong>500€ par mois</strong> — depuis leur sac à dos."<br><br>
          "Reste jusqu'à la fin — parce qu'à la fin, t'auras accès à quelque chose qui peut changer ton quotidien <strong>dès ce mois-ci</strong>."
        </div>
      </div>
      <div class="warn-block"><strong>⚠️ Delivery :</strong> Les 2 premières phrases — dire chaque mot séparément. Le silence crée la tension. Ne pas meubler.</div>
    </div>
  </div>

  <!-- ══════════════════════════════
       PARTIE 2 — PROBLÈME
  ══════════════════════════════ -->
  <div class="part-head">
    <div class="ph-num">2</div>
    <div class="ph-info">
      <h2>🟠 Le Problème</h2>
      <p>0:45 – 2:30 · Motion Design · Les 3 blocages apparaissent un par un</p>
    </div>
    <div class="ph-tags"><span class="ph-tag pt-motion">🎨 Motion</span></div>
  </div>

  <div class="row is-motion">
    <div class="tc"><div class="tc-time">0:45<br>→<br>2:30</div><div class="tc-dur">1 min 45</div></div>
    <div class="type-stripe ts-motion">MOTION</div>
    <div class="col-vis">
      <div class="thumb th-motion">😤<div class="th-label thl-motion">MOTION</div></div>
      <div class="vis-badge vb-motion">🎨 Motion Design</div>
      <div class="vis-title">Scène 2 — Les 3 blocages</div>
      <div class="vis-desc">Fond sombre (navy). Chaque item apparaît <strong>au moment exact où la voix en parle</strong>.<br><br>Item 1 → "job mal payé"<br>Item 2 → "5 000 balles"<br>Item 3 → "promesses vides"</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Soyons honnêtes."<br><br>
          "T'as peut-être un job le week-end qui te rapporte pas grand chose. Ou t'es étudiant et t'arrives jamais à boucler le mois."<br><br>
          "Ou t'as pas de job du tout, et tu cherches comment faire tes <strong>premiers euros</strong> — sans que ça te prenne 3 ans et toutes tes économies."<br><br>
          "Le problème ? La plupart des trucs qu'on te propose sur internet — c'est soit une <em>arnaque</em>..."<br><br>
          "Soit ça demande une formation à <strong>5 000 balles</strong>..."<br><br>
          "Soit c'est des promesses sans aucun résultat concret."<br><br>
          "Moi j'ai trouvé quelque chose de différent."
          <span class="pause-pill">⏸ PAUSE</span>
          "Et je vais te le <strong>prouver</strong>."
        </div>
      </div>
      <div class="note-block"><strong>💡 Montage :</strong> Synchroniser l'apparition de chaque item avec le mot-clé dans la voix. Décalage max 0.3 sec.</div>
    </div>
  </div>

  <!-- ══════════════════════════════
       PARTIE 3 — SOLUTION
  ══════════════════════════════ -->
  <div class="part-head">
    <div class="ph-num">3</div>
    <div class="ph-info">
      <h2>🔵 La Solution</h2>
      <p>2:30 – 5:00 · Mix — Motion Design pour les chiffres · Meta pour la réparation live</p>
    </div>
    <div class="ph-tags">
      <span class="ph-tag pt-meta">👓 Meta</span>
      <span class="ph-tag pt-motion">🎨 Motion</span>
    </div>
  </div>

  <!-- Shot 5 -->
  <div class="row is-motion">
    <div class="tc"><div class="tc-time">2:30<br>→<br>2:50</div><div class="tc-dur">20 sec</div></div>
    <div class="type-stripe ts-motion">MOTION</div>
    <div class="col-vis">
      <div class="thumb th-motion">📱<div class="th-label thl-motion">MOTION</div></div>
      <div class="vis-badge vb-motion">🎨 Motion Design</div>
      <div class="vis-title">Scène 3 — "Réparer des téléphones"</div>
      <div class="vis-desc">Titre seul, <strong>en très grand</strong>, fond blanc. Rien d'autre. Le mot suffit.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Réparer des téléphones."
          <span class="pause-pill">⏸ PAUSE 1 SEC</span><br><br>
          "C'est tout. Pas de diplôme. Pas de local. Pas de patron. Juste tes mains, un kit de matériel à moins de 100€."
        </div>
      </div>
      <div class="warn-block"><strong>⚠️ Delivery :</strong> "Réparer des téléphones." — 3 mots. Point. Silence. Laisser le mot exister avant de continuer.</div>
    </div>
  </div>

  <div class="transition">Cut → Meta POV · Réparation en live pendant les chiffres</div>

  <!-- Shot 6 -->
  <div class="row is-meta">
    <div class="tc"><div class="tc-time">2:50<br>→<br>3:15</div><div class="tc-dur">25 sec</div></div>
    <div class="type-stripe ts-meta">META</div>
    <div class="col-vis">
      <div class="thumb th-meta">🔩<div class="th-label thl-meta">POV</div></div>
      <div class="vis-badge vb-meta">👓 Lunettes Meta</div>
      <div class="vis-title">Démontage du téléphone</div>
      <div class="vis-desc">POV — <strong>mains qui ouvrent l'iPhone</strong>. Tournevis, ventouse, écran qui se soulève doucement. Gestes précis.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Un écran iPhone cassé ? <strong>50 euros de bénéf.</strong><br>
          Une batterie ? <strong>30 euros.</strong><br>
          5 réparations dans la semaine, c'est <strong>250 euros.</strong>"
        </div>
      </div>
      <div class="note-block"><strong>💡 Montage :</strong> La voix annonce le chiffre → l'image montre les mains qui travaillent. Pas besoin de synchronisation parfaite.</div>
    </div>
  </div>

  <div class="transition">Retour Motion Design · Le grand calcul</div>

  <!-- Shot 7 -->
  <div class="row is-motion">
    <div class="tc"><div class="tc-time">3:15<br>→<br>3:50</div><div class="tc-dur">35 sec</div></div>
    <div class="type-stripe ts-motion">MOTION</div>
    <div class="col-vis">
      <div class="thumb th-motion">📊<div class="th-label thl-motion">MOTION</div></div>
      <div class="vis-badge vb-motion">🎨 Motion Design</div>
      <div class="vis-title">Scène 3 — Le calcul complet</div>
      <div class="vis-desc">3 cartes en séquence : <strong>50€ → 250€/sem → 1 000€/mois</strong>. Chaque carte pop au moment de l'annonce vocale.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Multiplie par 4 — t'es à <strong>1 000 euros par mois</strong>."
          <span class="pause-pill">⏸ PAUSE</span><br><br>
          "Depuis ton appart. Depuis ton quartier. Depuis n'importe où."
        </div>
      </div>
      <div class="warn-block"><strong>⚠️ Delivery :</strong> "1 000 euros par mois" — pause après. Laisser le chiffre s'installer dans la tête.</div>
    </div>
  </div>

  <div class="transition">Cut Meta → Fin de réparation + paiement</div>

  <!-- Shot 8 -->
  <div class="row is-meta">
    <div class="tc"><div class="tc-time">3:50<br>→<br>5:00</div><div class="tc-dur">1 min 10</div></div>
    <div class="type-stripe ts-meta">META</div>
    <div class="col-vis">
      <div class="thumb th-meta">✅<div class="th-label thl-meta">POV</div></div>
      <div class="vis-badge vb-meta">👓 Lunettes Meta</div>
      <div class="vis-title">Téléphone réparé + paiement client</div>
      <div class="vis-desc">Écran neuf — <strong>téléphone qui s'allume</strong>. Client satisfait. Puis paiement — billets ou virement. Son naturel.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Et le marché ? Des millions de téléphones cassés en France. Tes clients existent déjà partout autour de toi — dans ton quartier, sur Leboncoin, sur Facebook."<br><br>
          "<strong>T'as juste à les trouver. Et je vais t'apprendre comment.</strong>"
        </div>
      </div>
      <div class="note-block"><strong>💡 Gold :</strong> Capturer le moment du paiement en POV si possible. Billets dans la main = image la plus forte de toute la VSL.</div>
    </div>
  </div>

  <!-- ══════════════════════════════
       PARTIE 4 — PREUVE
  ══════════════════════════════ -->
  <div class="part-head">
    <div class="ph-num">4</div>
    <div class="ph-info">
      <h2>🟢 La Preuve Sociale — Sous-Traitant</h2>
      <p>5:00 – 6:30 · Motion Design + Vidéo externe + Screenshot WA</p>
    </div>
    <div class="ph-tags"><span class="ph-tag pt-mix">🎥 Mix</span></div>
  </div>

  <!-- Shot 9 -->
  <div class="row is-motion">
    <div class="tc"><div class="tc-time">5:00<br>→<br>5:15</div><div class="tc-dur">15 sec</div></div>
    <div class="type-stripe ts-motion">MOTION</div>
    <div class="col-vis">
      <div class="thumb th-motion">📊<div class="th-label thl-motion">MOTION</div></div>
      <div class="vis-badge vb-motion">🎨 Motion Design</div>
      <div class="vis-title">Scène 4 — Stats sous-traitant</div>
      <div class="vis-desc">3 chiffres clés du sous-traitant : <strong>délai 1ère réparation · revenus mensuels · missions reçues via réseau</strong>. (Chiffres réels à insérer après le tournage.)</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Je vais te montrer quelqu'un que j'ai formé — qui fait maintenant partie de mon réseau de réparateurs."<br><br>
          "Il avait <strong>jamais réparé un téléphone de sa vie</strong> avant qu'on se rencontre."
        </div>
      </div>
    </div>
  </div>

  <!-- Shot 10 -->
  <div class="row is-ext">
    <div class="tc"><div class="tc-time">5:15<br>→<br>6:00</div><div class="tc-dur">45 sec</div></div>
    <div class="type-stripe ts-ext">EXT.</div>
    <div class="col-vis">
      <div class="thumb th-ext">🎥<div class="th-label thl-ext">TÉMOIGNAGE</div></div>
      <div class="vis-badge vb-ext">📹 Vidéo sous-traitant</div>
      <div class="vis-title">Témoignage du sous-traitant</div>
      <div class="vis-desc">Le sous-traitant parle de son parcours, ses résultats, et le système de sous-traitance. <strong>Filmé sur le terrain ou en action.</strong> Max 45–60 sec au montage.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-silence">⏸ Silence voix off</div>
        <div class="silence-block">Le sous-traitant parle seul. Pas de voix off par-dessus. Sous-titres recommandés au montage.</div>
      </div>
      <div class="note-block" style="margin-top:8px">
        <strong>📋 Questions clés à couvrir :</strong><br>
        → Situation avant la formation<br>
        → 1er résultat concret (délai + montant)<br>
        → Revenus actuels<br>
        → Comment fonctionne la sous-traitance<br>
        → Ce qu'il dirait à quelqu'un qui hésite
      </div>
    </div>
  </div>

  <!-- Shot 11 -->
  <div class="row is-ext">
    <div class="tc"><div class="tc-time">6:00<br>→<br>6:10</div><div class="tc-dur">10 sec</div></div>
    <div class="type-stripe ts-ext">SCREEN</div>
    <div class="col-vis">
      <div class="thumb th-ext">💬<div class="th-label thl-ext">WA</div></div>
      <div class="vis-badge vb-ext">📱 Screenshot WhatsApp</div>
      <div class="vis-title">Screenshot WA affiché plein écran</div>
      <div class="vis-desc">Zoom progressif. <strong>Laisser 5 sec minimum</strong> pour que le spectateur puisse lire. Flouter le numéro si besoin.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">"Et là, c'est le message qu'il m'a envoyé sur WhatsApp."</div>
      </div>
      <div class="audio-section">
        <div class="a-label al-silence">⏸ Silence</div>
        <div class="silence-block">5 secondes de silence après la phrase. Laisser lire.</div>
      </div>
    </div>
  </div>

  <!-- Shot 12 -->
  <div class="row is-motion">
    <div class="tc"><div class="tc-time">6:10<br>→<br>6:30</div><div class="tc-dur">20 sec</div></div>
    <div class="type-stripe ts-motion">MOTION</div>
    <div class="col-vis">
      <div class="thumb th-motion">💬<div class="th-label thl-motion">MOTION</div></div>
      <div class="vis-badge vb-motion">🎨 Motion Design</div>
      <div class="vis-title">Citation clé du sous-traitant</div>
      <div class="vis-desc">La phrase la plus forte du témoignage — <strong>reprise en motion design</strong>, en grand, fond blanc. (À définir après tournage.)</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Ce mec gagne de l'argent toutes les semaines. Depuis son appart. Sans patron."<br><br>
          "Et c'est pas un génie."
          <span class="pause-pill">⏸ PAUSE</span><br>
          "<strong>C'est un mec normal. Comme toi.</strong>"
        </div>
      </div>
      <div class="warn-block"><strong>⚠️ Delivery :</strong> "Comme toi." — 2 mots. Les dire en regardant droit dans le micro. Lentement.</div>
    </div>
  </div>

  <!-- ══════════════════════════════
       PARTIE 5 — OFFRE
  ══════════════════════════════ -->
  <div class="part-head">
    <div class="ph-num">5</div>
    <div class="ph-info">
      <h2>🟣 L'Offre Pro</h2>
      <p>6:30 – 9:00 · Motion Design uniquement · Prix visible en permanence</p>
    </div>
    <div class="ph-tags"><span class="ph-tag pt-motion">🎨 Motion</span></div>
  </div>

  <!-- Shot 13 -->
  <div class="row is-motion">
    <div class="tc"><div class="tc-time">6:30<br>→<br>7:00</div><div class="tc-dur">30 sec</div></div>
    <div class="type-stripe ts-motion">MOTION</div>
    <div class="col-vis">
      <div class="thumb th-motion">⚡<div class="th-label thl-motion">MOTION</div></div>
      <div class="vis-badge vb-motion">🎨 Motion Design</div>
      <div class="vis-title">Scène 5 — Titre offre + prix</div>
      <div class="vis-desc">"Formation Pro" + badge <strong>397€</strong> en haut à droite. Fond sombre premium. Le prix reste visible sur toute la partie 5.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Voilà ce que j'ai préparé pour toi."<br><br>
          "Ma <strong>formation Pro</strong>. La formule complète pour passer de zéro à réparateur qui gagne de l'argent — avec moi à côté de toi."
        </div>
      </div>
    </div>
  </div>

  <!-- Shot 14 -->
  <div class="row is-motion">
    <div class="tc"><div class="tc-time">7:00<br>→<br>8:30</div><div class="tc-dur">1 min 30</div></div>
    <div class="type-stripe ts-motion">MOTION</div>
    <div class="col-vis">
      <div class="thumb th-motion">✅<div class="th-label thl-motion">MOTION</div></div>
      <div class="vis-badge vb-motion">🎨 Motion Design</div>
      <div class="vis-title">Scène 5 — Les 6 inclusions</div>
      <div class="vis-desc">Grille 3×2. Chaque carte apparaît une par une. <strong>La garantie (6e carte) est mise en valeur en vert.</strong></div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Dans la formation, t'as :"<br><br>
          "Des <strong>vidéos tournées sur le terrain</strong> — tu vois exactement les gestes, les outils, les astuces."<br><br>
          "Mes <strong>fournisseurs directs</strong> — les pièces que j'achète moi, aux prix pros."<br><br>
          "Comment trouver tes <strong>premiers clients dès la semaine 1</strong> — Leboncoin, Facebook, ton quartier."<br><br>
          "Des <strong>lives hebdo en direct</strong> avec moi pour répondre à toutes tes questions."<br><br>
          "Un <strong>groupe privé</strong> — pour ne jamais rester bloqué seul."<br><br>
          "Et ma promesse : si tu suis tout ce que j'enseigne et que tu fais pas <strong>500 euros en 90 jours — je te rembourse</strong>. Entièrement. Sans condition."
        </div>
      </div>
      <div class="note-block"><strong>💡 Montage :</strong> 1 carte = 1 respiration dans la voix. La garantie (dernière) = pause plus longue avant et après.</div>
    </div>
  </div>

  <!-- ══════════════════════════════
       PARTIE 6 — PRIX + CTA
  ══════════════════════════════ -->
  <div class="part-head">
    <div class="ph-num">6</div>
    <div class="ph-info">
      <h2>🟡 Prix + Urgence + CTA</h2>
      <p>9:00 – 11:30 · Motion Design · Garantie + Bouton · Silence final</p>
    </div>
    <div class="ph-tags"><span class="ph-tag pt-motion">🎨 Motion</span></div>
  </div>

  <!-- Shot 15 -->
  <div class="row is-motion">
    <div class="tc"><div class="tc-time">9:00<br>→<br>9:35</div><div class="tc-dur">35 sec</div></div>
    <div class="type-stripe ts-motion">MOTION</div>
    <div class="col-vis">
      <div class="thumb th-motion">💶<div class="th-label thl-motion">MOTION</div></div>
      <div class="vis-badge vb-motion">🎨 Motion Design</div>
      <div class="vis-title">Le prix — 397€ en grand</div>
      <div class="vis-desc"><strong>397€</strong> animé en pop. Puis mention 3×133€ dessous. Simple, direct, assumé.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Pour rejoindre la formation Pro, c'est <strong>397 euros</strong>."
          <span class="pause-pill">⏸ SILENCE 2 SEC</span><br><br>
          "Ou 3 fois 133 euros si tu préfères étaler."<br><br>
          "Pour te donner une idée — <strong>8 réparations et t'as tout rentabilisé</strong>. 8 téléphones. Faisable en 2 semaines."<br><br>
          "Normalement cette formation est à 497 euros. Pour les personnes qui passent par cette vidéo — <strong>c'est bloqué à 397 euros</strong>."
        </div>
      </div>
      <div class="warn-block"><strong>⚠️ Delivery :</strong> Après "397 euros" — silence de 2 secondes. Ne pas justifier le prix. Juste le dire et se taire.</div>
    </div>
  </div>

  <!-- Shot 16 -->
  <div class="row is-motion">
    <div class="tc"><div class="tc-time">9:35<br>→<br>11:00</div><div class="tc-dur">1 min 25</div></div>
    <div class="type-stripe ts-motion">MOTION</div>
    <div class="col-vis">
      <div class="thumb th-motion">🛡️<div class="th-label thl-motion">MOTION</div></div>
      <div class="vis-badge vb-motion">🎨 Motion Design</div>
      <div class="vis-title">Scène 6 — Garantie + CTA</div>
      <div class="vis-desc">Fond navy. <strong>"500€ / 90 jours ou remboursé"</strong> en grand. Puis bouton CTA vert qui apparaît. Reste visible jusqu'à la fin.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-vo">🎙 Voix off</div>
        <div class="a-text">
          "Ce que je te propose, c'est simple."<br><br>
          "<strong>Clique sur le bouton en dessous.</strong> Réserve un appel gratuit de 15 à 20 minutes. On regarde ta situation ensemble. On vérifie que c'est fait pour toi. Et si oui — je t'explique comment rejoindre."<br><br>
          "Pas de pression. Pas de bullshit. Juste une vraie conversation."<br><br>
          "Je t'attends de l'autre côté."
          <span class="pause-pill">⏸ PAUSE 2 SEC</span><br>
          "À tout de suite."
        </div>
      </div>
      <div class="warn-block"><strong>⚠️ Fin :</strong> Après "à tout de suite" — 3 secondes de silence absolu avant de couper. Le bouton CTA reste à l'écran.</div>
    </div>
  </div>

  <!-- Shot 17 -->
  <div class="row is-meta">
    <div class="tc"><div class="tc-time">11:00<br>→<br>11:30</div><div class="tc-dur">30 sec</div></div>
    <div class="type-stripe ts-meta">META</div>
    <div class="col-vis">
      <div class="thumb th-meta">🔧<div class="th-label thl-meta">POV</div></div>
      <div class="vis-badge vb-meta">👓 Lunettes Meta</div>
      <div class="vis-title">Outro — Retour terrain (optionnel)</div>
      <div class="vis-desc">Mains qui <strong>rangent le kit</strong>, on repart. Boucle narrative avec l'intro. Le bouton CTA reste en overlay.</div>
    </div>
    <div class="col-audio">
      <div class="audio-section">
        <div class="a-label al-silence">⏸ Silence ou musique de fin</div>
        <div class="silence-block">Pas de voix. Son ambiant ou musique légère. Le CTA reste visible en overlay.</div>
      </div>
      <div class="note-block"><strong>💡 Optionnel</strong> mais crée une belle boucle visuelle. Si pas de footage, terminer directement sur la scène 6.</div>
    </div>
  </div>

  <!-- ══════════════════════════════
       PAGE SOUS LA VIDÉO
  ══════════════════════════════ -->
  <div class="cta-section" style="margin-top:36px">
    <h2>📺 Page sous la vidéo — Les 3 boutons</h2>
    <div class="cta-mock">
      <div class="cta-video">🎬</div>
      <div class="cta-btns">

        <div class="btn-pro">
          <div>
            <div class="lbl">✅ Je veux la Formation Pro — Accès immédiat</div>
            <div class="sub">Garantie 500€ / 90 jours · Paiement en 3× disponible</div>
          </div>
          <div class="price">397€</div>
        </div>

        <div class="btn-call">
          <div>
            <div class="lbl">📞 J'ai des questions — Appel gratuit 15–20 min</div>
            <div class="sub">Sans engagement · Réponse à toutes tes questions · On voit si c'est fait pour toi</div>
          </div>
          <div class="cta-link">Réserver →</div>
        </div>

        <div class="btn-starter">
          <div class="lbl">⚡ Commencer par la Starter — formation vidéo seule, sans accompagnement ni garantie</div>
          <div class="price">97€</div>
        </div>

        <div class="cta-foot">Paiement sécurisé · Stripe · Accès immédiat · Paiement 3× disponible pour la Pro (3 × 133€)</div>
      </div>
    </div>
  </div>

</div>
</body>
</html>
