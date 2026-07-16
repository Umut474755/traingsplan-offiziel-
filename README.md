import { useState } from "react";

const days = [
  {
    day: "Montag",
    type: "UPPER A",
    typeColor: "#c8102e",
    typeBg: "rgba(200,16,46,0.15)",
    sub: "Horizontal Push/Pull · ~55 Min",
    sections: [
      {
        label: "AKTIVIERUNG · 5 MIN",
        exercises: [
          { name: "Shoulder Circles + Arm Swings", detail: "Schulter mobilisieren", sets: "2 × 15", note: "langsam" },
          { name: "Scapula Push-Up", detail: "Schulterblatt aktivieren", sets: "2 × 10", note: "kontrolliert" },
        ],
      },
      {
        label: "KRAFT · PRIMÄR",
        exercises: [
          { name: "Archer Push-Up", detail: "Schwerer einseitiger Horizontalpress", sets: "5 × 4–6", note: "3 Min Pause, explosiv hoch" },
          { name: "KB Bent-Over Row (beidarmig)", detail: "Oberkörper 45° geneigt, beide KBs", sets: "5 × 6–8", note: "Schulterblatt zusammen, 2 Min Pause" },
        ],
      },
      {
        label: "HYPERTROPHIE",
        exercises: [
          { name: "KB Floor Press (beide)", detail: "Liegend drücken, 2 × 12 kg", sets: "4 × 10–12", note: "kontrolliert runter, explosiv hoch" },
          { name: "KB Single-Arm Row", detail: "Einseitig, Knie auf Stuhl", sets: "4 × 10 / Seite", note: "Ellbogen nah am Körper" },
          { name: "Pike Push-Up (Füße erhöht)", detail: "Schulter-Overhead-Muster", sets: "3 × 10–15", note: "je höher die Füße, desto schwerer" },
          { name: "KB Halos", detail: "Schulterstabilität + Rotation", sets: "3 × 8 / Seite", note: "langsam, Core aktiv" },
        ],
      },
      {
        label: "FINISHER · MMA",
        exercises: [
          { name: "Explosive Push-Up → KB Row Superset", detail: "10 Push-Ups + 8 Rows ohne Pause", sets: "3 Runden", note: "90 Sek Pause nach jeder Runde" },
        ],
      },
    ],
  },
  {
    day: "Dienstag",
    type: "LOWER A",
    typeColor: "#7eb8e8",
    typeBg: "rgba(126,184,232,0.12)",
    sub: "Squat + Hinge · ~55 Min",
    sections: [
      {
        label: "AKTIVIERUNG",
        exercises: [
          { name: "Hip 90/90 Stretch", detail: "Hüftmobilität", sets: "2 × 60 Sek", note: "" },
          { name: "Glute Bridge", detail: "Po + hintere Kette aktivieren", sets: "2 × 15", note: "" },
        ],
      },
      {
        label: "KRAFT · PRIMÄR",
        exercises: [
          { name: "Pistol Squat", detail: "Einbeinige Kniestärke — höchstes Calisthenics-Niveau", sets: "5 × 3–5 / Seite", note: "Progression: Stuhl → Wand → frei" },
          { name: "KB Romanian Deadlift (einbeinig)", detail: "Hinge, beide KBs in den Händen", sets: "5 × 5–7 / Seite", note: "Spannung in Hamstrings halten" },
        ],
      },
      {
        label: "HYPERTROPHIE",
        exercises: [
          { name: "Bulgarian Split Squat", detail: "Hinteres Bein auf Stuhl, KB in Händen", sets: "4 × 10–12 / Seite", note: "Pause 1 Sek unten" },
          { name: "KB Sumo Deadlift", detail: "Beide KBs zwischen den Beinen", sets: "4 × 10–12", note: "Hüfte zurück, Rücken gerade" },
          { name: "Nordic Hamstring Curl", detail: "Füße unter Sofa/Bett klemmen", sets: "3 × 4–6", note: "Hände auffangen am Boden" },
          { name: "KB Goblet Squat", detail: "Eine KB am Körper, tiefe Position", sets: "3 × 15", note: "Pause unten für Mobilität" },
        ],
      },
      {
        label: "EXPLOSIVITÄT",
        exercises: [
          { name: "Jump Squat → Broad Jump", detail: "Alaktische Beinexplosivität", sets: "4 × 5", note: "maximal explosiv, 2 Min Pause" },
        ],
      },
    ],
  },
  {
    day: "Mittwoch",
    type: "CARDIO A",
    typeColor: "#c9a84c",
    typeBg: "rgba(201,168,76,0.12)",
    sub: "Alaktisch + Aerob · ~50 Min",
    cardio: [
      {
        zone: "ALAKTISCH ⚡",
        color: "#c8102e",
        bg: "rgba(200,16,46,0.08)",
        desc: "ATP-PCr System · unter 10 Sek · vollständige Erholung",
        lines: [
          { t: "8 × 10m Sprint (draußen/Treppen) — 90 Sek Pause", indent: false },
          { t: "6 × 5 KB Swings maximal explosiv — 2 Min Pause", indent: false },
          { t: "Total: ~20 Minuten inkl. Pausen", gold: true },
        ],
      },
      {
        zone: "AEROB 🫁",
        color: "#7ecb7e",
        bg: "rgba(126,203,126,0.08)",
        desc: "Zone 2 · HF 130–150 BPM · Nasenatmung anstreben",
        lines: [
          { t: "25 Min stetiges Laufen / Seilspringen / Radfahren", indent: false },
          { t: "Gleichmäßiges Tempo — du solltest noch sprechen können", indent: false },
          { t: "Total: 25 Minuten", gold: true },
        ],
      },
    ],
  },
  {
    day: "Donnerstag",
    type: "UPPER B",
    typeColor: "#c8102e",
    typeBg: "rgba(200,16,46,0.15)",
    sub: "Vertikal Push + KB Zug · ~55 Min",
    sections: [
      {
        label: "AKTIVIERUNG",
        exercises: [
          { name: "Wall Slides", detail: "Schulterblatt-Kontrolle", sets: "2 × 12", note: "Rücken flach an der Wand" },
        ],
      },
      {
        label: "KRAFT · PRIMÄR",
        exercises: [
          { name: "Handstand Push-Up (an der Wand)", detail: "Vertikaler Druck — Schultern + Trizeps", sets: "5 × 3–5", note: "Nose-to-Wall, Ellbogen 45°, 3 Min Pause" },
          { name: "KB Double Clean", detail: "Beide KBs explosiv in Rack-Position", sets: "5 × 5", note: "Hüfte treibt, Arme folgen nur" },
        ],
      },
      {
        label: "HYPERTROPHIE",
        exercises: [
          { name: "KB Overhead Press (einseitig)", detail: "Schulter + Core-Stabilität", sets: "4 × 8–10 / Seite", note: "keine Ausweichbewegung im Rumpf" },
          { name: "KB Double Row (beidarmig)", detail: "Oberkörper geneigt, beide KBs", sets: "4 × 10–12", note: "Ellbogen hoch, Schulterblatt zusammen" },
          { name: "KB Upright Row", detail: "Schulterbreite + obere Traps", sets: "3 × 12", note: "Ellbogen führen die Bewegung" },
          { name: "Dips zwischen zwei Stühlen", detail: "Trizeps + untere Brust", sets: "3 × max", note: "aufrecht = Trizeps, geneigt = Brust" },
        ],
      },
      {
        label: "CORE · ROTATION MMA",
        exercises: [
          { name: "KB Woodchop (diagonal)", detail: "Rotationskraft wie ein Hook-Punch", sets: "3 × 10 / Seite", note: "Hüfte rotiert mit — nicht nur Arme" },
        ],
      },
    ],
  },
  {
    day: "Freitag",
    type: "FULL BODY A",
    typeColor: "#7ecb7e",
    typeBg: "rgba(126,203,126,0.12)",
    sub: "Kraft + Explosivität · ~60 Min",
    sections: [
      {
        label: "AKTIVIERUNG",
        exercises: [
          { name: "Bear Crawl + Inchworm + World's Greatest Stretch", detail: "Ganzkörper mobilisieren", sets: "2 × 30m", note: "" },
        ],
      },
      {
        label: "POWER · ALAKTISCH",
        exercises: [
          { name: "KB Swing (2 × 12 kg, beidarmig)", detail: "Hüftexplosion — Fundament der MMA-Kraft", sets: "6 × 6", note: "maximal explosiv, 2 Min Pause" },
          { name: "Clap Push-Up", detail: "Oberkörper-Explosivkraft", sets: "5 × 5", note: "vollständige Streckung, 2 Min Pause" },
        ],
      },
      {
        label: "KRAFT-HYPERTROPHIE SUPERSETS",
        exercises: [
          { name: "A1: KB Double Row  +  A2: KB Goblet Squat", detail: "ohne Pause zwischen A1 → A2", sets: "4 × 10 / 4 × 12", note: "90 Sek nach A2" },
          { name: "B1: Pike Push-Up (Füße erhöht)  +  B2: KB RDL", detail: "", sets: "4 × 10 / 4 × 10", note: "90 Sek nach B2" },
          { name: "C1: KB Bent-Over Row  +  C2: Archer Push-Up", detail: "", sets: "3 × 10 / 3 × 6", note: "90 Sek nach C2" },
        ],
      },
      {
        label: "CORE + STABILITÄT",
        exercises: [
          { name: "Hollow Body Hold", detail: "", sets: "3 × 30–45 Sek", note: "Lendenwirbel am Boden" },
          { name: "KB Suitcase Carry (einseitig)", detail: "10m hin und zurück", sets: "3 × 4 Längen", note: "Core verhindert Seitenneigung" },
        ],
      },
    ],
  },
  {
    day: "Samstag",
    type: "LOWER B + CARDIO",
    typeColor: "#7eb8e8",
    typeBg: "rgba(126,184,232,0.12)",
    sub: "Hinge-Dominanz + Laktisches Cardio · ~65 Min",
    sections: [
      {
        label: "KRAFT · PRIMÄR",
        exercises: [
          { name: "Shrimp Squat", detail: "Hinteres Bein hängt — maximale Knieforderung", sets: "5 × 3–5 / Seite", note: "Progression: Stuhl → frei" },
          { name: "KB Single-Arm Swing", detail: "Rotationskomponente + Hüftexplosion", sets: "5 × 6 / Seite", note: "sauber, keine Schulterrotation" },
        ],
      },
      {
        label: "HYPERTROPHIE",
        exercises: [
          { name: "Step-Up (Stuhl/Treppe) mit KB", detail: "Einseitige Beinarbeit + Gluteus", sets: "4 × 10 / Seite", note: "Druck durch Ferse" },
          { name: "KB Stiff-Leg Deadlift", detail: "Maximale Hamstring-Dehnung", sets: "4 × 10–12", note: "Hüfte führt zurück, Rücken gerade" },
          { name: "Cossack Squat (Bodyweight)", detail: "Adduktoren + Hüftmobilität für MMA", sets: "3 × 8 / Seite", note: "essentiell für Kampfsport-Hüfte" },
        ],
      },
    ],
    cardio: [
      {
        zone: "LAKTISCH 🔥",
        color: "#7eb8e8",
        bg: "rgba(126,184,232,0.08)",
        desc: "Glykolytisches System · 30–90 Sek Intensität · Säuretoleranz",
        lines: [
          { t: "Tabata: 8 × (20 Sek max / 10 Sek Pause)", indent: false },
          { t: "→ Runden 1–4: KB Swing beidarmig", indent: true },
          { t: "→ Runden 5–8: Burpee ohne KB", indent: true },
          { t: "3 Min Gehpause", indent: false },
          { t: "2. Block: 5 × 40 Sek KB Clean & Press · 20 Sek Pause", indent: false },
          { t: "Total: ~25 Minuten", gold: true },
        ],
      },
    ],
  },
  {
    day: "Sonntag",
    type: "FULL BODY B",
    typeColor: "#7ecb7e",
    typeBg: "rgba(126,203,126,0.12)",
    sub: "Hypertrophie-Fokus · ~60 Min",
    sections: [
      {
        label: "GANZKÖRPER SUPERSETS",
        exercises: [
          { name: "A1: KB Double Row  +  A2: Diamond Push-Up", detail: "Rücken + Trizeps", sets: "4 × 12 / 4 × 10", note: "60 Sek zwischen, 90 Sek nach A2" },
          { name: "B1: Bulgarian Split Squat + KB  +  B2: KB RDL", detail: "Quad + Hamstring", sets: "4 × 10 / 4 × 12", note: "90 Sek nach B2" },
          { name: "C1: KB Floor Press  +  C2: KB Bent-Over Row", detail: "Brust + Rücken", sets: "4 × 12 / 4 × 10", note: "90 Sek nach C2" },
          { name: "D1: Goblet Squat (Pause unten)  +  D2: KB Swing", detail: "Mobilität + Hüfte", sets: "3 × 15 / 3 × 15", note: "60 Sek nach D2" },
        ],
      },
      {
        label: "ACCESSORY · CORE",
        exercises: [
          { name: "KB Windmill", detail: "Schulter + Hüfte + Lateralflexion — MMA-Gold", sets: "3 × 6 / Seite", note: "langsam, Blick auf KB oben" },
          { name: "L-Sit (zwischen zwei Stühlen)", detail: "Core + Hüftflexoren + Trizeps", sets: "4 × max (Sek)", note: "Progression: Tucked → voll gestreckt" },
          { name: "Hollow Body Hold", detail: "Core-Grundlage", sets: "3 × 40 Sek", note: "Lendenwirbel am Boden" },
        ],
      },
    ],
  },
];

const principles = [
  { t: "Progressive Overload", d: "Jede Woche 1 Wdh mehr oder 1 Set mehr — erst dann Schwierigkeit erhöhen" },
  { t: "12 kg zu leicht?", d: "Tempo verlangsamen (4 Sek runter), Einbeinvarianten, weniger Pause — mehr Reiz ohne mehr Gewicht" },
  { t: "Pistol Squat Progression", d: "Stuhl → Wand → frei — niemals bei Knieschmerzen durchbeißen" },
  { t: "Deload Woche 5", d: "Alle Sets und Reps halbieren — Erholung ist aktives Training" },
  { t: "Schlaf + Ernährung", d: "Ohne 7–9h Schlaf und Kalorienüberschuss kein Muskelaufbau — egal wie gut der Plan ist" },
  { t: "Energiesystem-Rotation", d: "Alaktisch (Mi Block 1) · Aerob (Mi Block 2) · Laktisch (Sa) — alle 3 Systeme jede Woche" },
];

function DayCard({ d, index }) {
  const [open, setOpen] = useState(index === 0);
  return (
    <div style={{
      background: "#141414",
      border: `1px solid ${open ? "#555" : "#2a2a2a"}`,
      borderRadius: 8,
      marginBottom: 10,
      overflow: "hidden",
      transition: "border-color .2s"
    }}>
      <div
        onClick={() => setOpen(!open)}
        style={{
          display: "flex", alignItems: "center", gap: 12,
          padding: "14px 16px", cursor: "pointer",
          background: open ? "rgba(255,255,255,0.02)" : "transparent"
        }}
      >
        <span style={{
          background: d.typeBg, color: d.typeColor,
          border: `1px solid ${d.typeColor}`,
          fontSize: 10, fontWeight: 800, letterSpacing: 2,
          padding: "3px 9px", borderRadius: 4,
          whiteSpace: "nowrap", textTransform: "uppercase", flexShrink: 0
        }}>{d.type}</span>
        <div style={{ flex: 1, minWidth: 0 }}>
          <div style={{ fontWeight: 700, fontSize: 13, textTransform: "uppercase", letterSpacing: 1 }}>{d.day}</div>
          <div style={{ fontSize: 11, color: "#777", marginTop: 2 }}>{d.sub}</div>
        </div>
        <span style={{
          color: "#666", fontSize: 12, flexShrink: 0,
          transform: open ? "rotate(180deg)" : "rotate(0)",
          transition: "transform .25s", display: "block"
        }}>▼</span>
      </div>

      {open && (
        <div style={{ borderTop: "1px solid #222", padding: 16 }}>
          {d.sections && d.sections.map((s, si) => (
            <div key={si}>
              <div style={{ fontSize: 10, letterSpacing: 3, color: "#c8102e", textTransform: "uppercase", margin: `${si === 0 ? 0 : 18}px 0 8px` }}>{s.label}</div>
              <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 12 }}>
                <thead>
                  <tr>{["Übung", "Sets / Reps", "Hinweis"].map(h => (
                    <th key={h} style={{ textAlign: "left", fontSize: 10, letterSpacing: 1, color: "#555", textTransform: "uppercase", padding: "4px 6px", borderBottom: "1px solid #222" }}>{h}</th>
                  ))}</tr>
                </thead>
                <tbody>
                  {s.exercises.map((e, ei) => (
                    <tr key={ei} style={{ borderBottom: "1px solid rgba(255,255,255,0.04)" }}>
                      <td style={{ padding: "9px 6px", verticalAlign: "top" }}>
                        <div style={{ fontWeight: 600, color: "#f0ece4" }}>{e.name}</div>
                        {e.detail && <div style={{ fontSize: 11, color: "#666", marginTop: 2 }}>{e.detail}</div>}
                      </td>
                      <td style={{ padding: "9px 6px", color: "#c9a84c", fontWeight: 700, whiteSpace: "nowrap", verticalAlign: "top", fontSize: 12 }}>{e.sets}</td>
                      <td style={{ padding: "9px 6px", color: "#666", fontSize: 11, verticalAlign: "top" }}>{e.note}</td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          ))}

          {d.cardio && d.cardio.map((z, zi) => (
            <div key={zi} style={{
              marginTop: zi === 0 && d.sections ? 18 : zi === 0 ? 0 : 12,
              borderLeft: `3px solid ${z.color}`,
              background: z.bg,
              borderRadius: "0 6px 6px 0",
              padding: "12px 14px"
            }}>
              <div style={{ fontWeight: 800, fontSize: 13, color: z.color, letterSpacing: 1, textTransform: "uppercase", marginBottom: 3 }}>{z.zone}</div>
              <div style={{ fontSize: 11, color: "#777", marginBottom: 8 }}>{z.desc}</div>
              {z.lines.map((l, li) => (
                <div key={li} style={{
                  fontSize: 12, marginBottom: 3,
                  paddingLeft: l.indent ? 12 : 0,
                  color: l.gold ? "#c9a84c" : l.indent ? "#888" : "#e0dcd4"
                }}>{l.t}</div>
              ))}
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

export default function App() {
  const [showPrinciples, setShowPrinciples] = useState(false);

  return (
    <div style={{ background: "#0a0a0a", minHeight: "100vh", color: "#f0ece4", fontFamily: "system-ui, -apple-system, sans-serif", fontSize: 14 }}>

      {/* HERO */}
      <div style={{ background: "#141414", borderBottom: "3px solid #c8102e", padding: "36px 20px 24px", textAlign: "center" }}>
        <div style={{ fontSize: 10, letterSpacing: 4, color: "#c8102e", textTransform: "uppercase", marginBottom: 8 }}>Athleten Programm · Kraft & Masse</div>
        <div style={{ fontSize: "clamp(34px,8vw,58px)", fontWeight: 900, letterSpacing: 2, lineHeight: 1, textTransform: "uppercase" }}>
          MMA <span style={{ color: "#c8102e" }}>POWER</span> BLOCK
        </div>
        <div style={{ fontSize: 11, color: "#777", marginTop: 10 }}>Calisthenics · 2 × 12 kg Kettlebells · Ohne Stange</div>
      </div>

      {/* STATS */}
      <div style={{ display: "flex", background: "#181818", borderBottom: "1px solid #222", flexWrap: "wrap" }}>
        {[["7","Tage/Wo"],["4","Upper/Lower"],["3","Full Body"],["2","Cardio"],["1","Rest"]].map(([n, l]) => (
          <div key={l} style={{ flex: 1, minWidth: 60, padding: "12px 6px", textAlign: "center", borderRight: "1px solid #222" }}>
            <div style={{ fontSize: 24, fontWeight: 900, color: "#c9a84c", lineHeight: 1 }}>{n}</div>
            <div style={{ fontSize: 9, letterSpacing: 1.5, color: "#666", marginTop: 3, textTransform: "uppercase" }}>{l}</div>
          </div>
        ))}
      </div>

      {/* CONTENT */}
      <div style={{ maxWidth: 760, margin: "0 auto", padding: "20px 12px 40px" }}>
        <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 16, paddingBottom: 10, borderBottom: "1px solid #222" }}>
          <span style={{ width: 3, height: 20, background: "#c8102e", borderRadius: 2, display: "inline-block", flexShrink: 0 }} />
          <span style={{ fontWeight: 900, fontSize: 18, textTransform: "uppercase", letterSpacing: 2 }}>Wochenplan</span>
        </div>

        {days.map((d, i) => <DayCard key={i} d={d} index={i} />)}

        {/* PRINCIPLES TOGGLE */}
        <div style={{ marginTop: 24, background: "#141414", border: "1px solid #2a2a2a", borderRadius: 8, overflow: "hidden" }}>
          <div
            onClick={() => setShowPrinciples(!showPrinciples)}
            style={{ display: "flex", alignItems: "center", justifyContent: "space-between", padding: "14px 16px", cursor: "pointer" }}
          >
            <span style={{ fontWeight: 800, fontSize: 13, textTransform: "uppercase", letterSpacing: 2, color: "#c8102e" }}>Programm-Prinzipien</span>
            <span style={{ color: "#666", fontSize: 12, transform: showPrinciples ? "rotate(180deg)" : "rotate(0)", transition: "transform .25s" }}>▼</span>
          </div>
          {showPrinciples && (
            <div style={{ borderTop: "1px solid #222", padding: 16 }}>
              {principles.map((p, i) => (
                <div key={i} style={{ display: "flex", gap: 10, marginBottom: 10, fontSize: 12 }}>
                  <span style={{ color: "#c8102e", flexShrink: 0, marginTop: 1 }}>▸</span>
                  <span><span style={{ color: "#f0ece4", fontWeight: 600 }}>{p.t}: </span><span style={{ color: "#888" }}>{p.d}</span></span>
                </div>
              ))}
            </div>
          )}
        </div>

        <div style={{ textAlign: "center", padding: "20px 0 0", fontSize: 10, color: "#333", letterSpacing: 2, textTransform: "uppercase" }}>
          MMA Power Block · Ohne Stange · 2 × 12 kg Kettlebell
        </div>
      </div>
    </div>
  );
}