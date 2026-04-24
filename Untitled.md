ModalForm Vorlage für Charaktertemplate:
```json
{
  "id": "charakterForm",
  "title": "Neuen Charakter anlegen",
  "fields": [
    { "type": "text", "id": "name", "label": "Name", "required": true, "placeholder": "z. B. Mara Yilmaz" },
    { "type": "select", "id": "rolle", "label": "Rolle", "options": [
      { "label": "Held:in", "value": "held" },
      { "label": "Antagonist:in", "value": "antagonist" },
      { "label": "Mentor:in", "value": "mentor" },
      { "label": "Nebenfigur", "value": "nebenfigur" }
    ]},
    { "type": "text", "id": "beruf", "label": "Beruf", "placeholder": "z. B. Ermittlerin" },
    { "type": "number", "id": "alter", "label": "Alter", "min": 0, "max": 150, "step": 1 },
    { "type": "select", "id": "geschlecht", "label": "Geschlecht", "options": [
      { "label": "weiblich", "value": "weiblich" },
      { "label": "männlich", "value": "männlich" },
      { "label": "divers", "value": "divers" },
      { "label": "keine Angabe", "value": "keine-angabe" }
    ]}
  ]
}
```

Templater Code für Charakter Formular aus Modalform:
```
<%*
const mf = app.plugins.plugins["modalforms"]?.api;
if (!mf) { tR += "Modal Forms Plugin nicht gefunden."; return; }

const res = await mf.openForm("charakterForm"); // IDs müssen mit dem JSON oben übereinstimmen
if (!res?.name) { tR += "Abgebrochen."; return; }

// Dateiname setzen: "<Name> — Charakter"
const safeName = String(res.name).trim();
await tp.file.rename(`${safeName} — Charakter`);

// Frontmatter + Überschrift schreiben
const fm = {
  Name: safeName,
  Rolle: res.rolle ?? "",
  Beruf: res.beruf ?? "",
  Alter: (res.alter ?? "").toString(),
  Geschlecht: res.geschlecht ?? "",
  Typ: "Charakter"
};

function toYaml(obj){
  return Object.entries(obj)
    .map(([k,v]) => `${k}: ${typeof v === "string" ? `"${v.replace(/"/g,'\\"')}"` : v}`)
    .join("\n");
}

tR += `---\n${toYaml(fm)}\n---\n\n# ${safeName}\n\n## Kurzprofil\n- **Rolle:** ${fm.Rolle}\n- **Beruf:** ${fm.Beruf}\n- **Alter:** ${fm.Alter}\n- **Geschlecht:** ${fm.Geschlecht}\n\n## Hintergrund\n\n## Motivation & Ziele\n\n## Beziehungen\n\n## Konflikte & Schwächen\n\n## Notizen\n`;
%>
```

