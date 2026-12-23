# Hire family tree: guide for editing

This guide goes with **`family-tree.html`**, a single web page showing the Hire family of Vadodara.

- Live page: https://claude.ai/artifact/2t7FpftpNXzJP1SpRWgHKb (private to its owner)
- Last updated: 2026-12-23

---

## Part 1. For the family: how to ask for a change

1. Start a chat with Claude and attach **both** files: this guide and the latest `family-tree.html`.
2. Say: *"Read the guide first, then make these changes."*
3. List the changes in any of these forms. Leave out anything you don't know.

```
Add child:       Rahul → Name, Name
Add wife:        Bhupendra = wife's name: Name Hire
Add husband:     Archana = husband's name: Name Surname
Add details:     Kishanrao: born 1885, died 1950, worked as ..., from ...
Add a story:     Nanibai: story: "..."
Correct a name:  Khaderao should be Khanderao
Remove someone:  Remove ...
Add photo:       Marutirao: photo attached
```

4. Save the new `family-tree.html` Claude gives you, and use that one next time.

If two people share a name, say which one you mean, for example "Priyanka, wife of Devang".

---

## Part 2. For Claude: how the file works

### Ground rules

- `family-tree.html` is the source of truth. If it disagrees with the snapshot in Part 3, trust the HTML.
- Only add facts the user gives. Don't invent dates, relationships, stories or photos. If a relationship is unclear, ask or state your assumption.
- Every new piece of family text needs a Gujarati and a Marathi entry in `WORDS`. Show new spellings to the user in a table so they can check them.
- Many people in layers 6 to 8 may be living, and some may be children. Be careful with full birth dates and photos, and remind the user before the page is shared.
- Edit only the block between `EDIT YOUR FAMILY HERE` and `END OF EDITABLE BLOCK` unless the user asks for a change to the design or behaviour.
- To update the live page, republish to the same artifact link, from an account that can edit it. Read the live version first, in case it is newer than the attached file.

### How the page is built

One HTML file with no build step or libraries. It loads only two web fonts, for Gujarati and Marathi.

| Part of the file | What it holds |
|---|---|
| `<style>` | Layout, colour themes, day and night mode, screen sizes |
| `<body>` | Navbar, description bar, canvas, zoom and colour controls, side panel |
| First `<script>` | **All the family data (the editable block)** |
| Second `<script>` | The code that draws the tree and handles dragging, zooming, search and languages |

Flow: `PEOPLE` → `buildFamily()` checks entries and works out layers → `render()` draws the cards in the chosen language → `layout()` positions cards and lines → `home()` sets the opening view.

### The data block

| Name | Purpose |
|---|---|
| `FAMILY` | Page title, introduction in the history panel, small note on the canvas (empty = hidden) |
| `STORY` | Description bar: `menu` (navbar link), `title`, `text` (paragraphs; `**bold**` works) |
| `PEOPLE` | One entry per descendant, with husband or wife inside `partner` |
| `GENERATIONS` | One history chapter per layer, oldest first. `name` is also the label under "Layer N" |
| `WORDS` | Translations: `'English': ['ગુજરાતી', 'मराठी']` |
| `FLAGS` | Small country flags, used only if a person has `country` |

### A person

```js
{ id: 'marutirao', parent: 'kishanrao', name: 'Marutirao Hire', born: 1916, died: 1992,
  work: 'Barber at Laxmi Vilas Palace',
  bio: 'Barber at Laxmi Vilas Palace.',
  story: 'A longer text for the side panel.',
  partner: { name: 'Anandibai Hire', born: 1922, died: 2003 } },
```

| Field | Notes |
|---|---|
| `id` | Required, unique, lowercase. Never change an existing one: children point to it |
| `name` | Required |
| `parent` | The parent's `id`. Only the founder has none |
| `born`, `died` | A year (`1916`) or a full date (`'1916-05-20'`) |
| `bio` | One short line on the card, about 45 characters |
| `work`, `place`, `story` | Shown in the side panel. `work` and `place` are also searchable |
| `events` | `[[1946, 'Married ...'], [1980, 'Retired']]` |
| `country` | Two-letter code such as `'IN'`; shows a flag |
| `photo` | Image. On the claude.ai page it must be embedded as a `data:` URI (resize to about 300 × 300 px first) or uploaded with the page. Without one, the card shows initials |
| `partner` | Same fields as a person, but no `id` or `parent` |
| `blank: true` | Dashed placeholder card for an unknown name |

- Siblings appear left to right in the order they are listed.
- Children always belong to the descendant's `id`, never to the partner.
- Each person can have one partner. Remarriages and half-siblings need a code change.
- If two people share a first name, give the second a longer `id`, such as `priyanka-mahendra`.
- Ramajirao's `id` is `ramaji`, from an earlier spelling. Leave it.

### Translations

- The English key must match the text in the data exactly, including the full stop and curly apostrophes (`’`).
- Names are looked up whole first, then word by word. A new first name needs one line; `Hire` is already there.
- Numbers and dates need no translation.
- Missing entries appear in English and don't break the page.
- Buttons and labels are in `UI` in the second script, once each for `en`, `gu` and `mr`.

### Common jobs

| Job | Steps |
|---|---|
| Add a child | Add an entry with the right `parent`, under its `// Layer N` comment; add the name to `WORDS` |
| Add a husband or wife | Add `partner: { name: '...' }` to the descendant; add the name to `WORDS` |
| Insert a missing ancestor | Add the ancestor, then change the `parent` of the person below. Later layers move down by themselves; add one more `GENERATIONS` line |
| Start a new layer | Add the people, plus one `GENERATIONS` line and its translation |
| Correct a spelling | Change `name`, then the matching `WORDS` key and any story that mentions it |
| Remove a person | Remove the entry, and move or remove their children first |
| Change the description bar | Edit `STORY.text`, then the matching `WORDS` keys |
| Change a colour theme | Edit its `[data-color=...]` line: `--h` hue, `--c` strength, `--a` date colour |

### Check before handing it back

Save this as `check.js` beside the HTML and run `node check.js`:

```js
const fs = require('fs'), vm = require('vm');
const html = fs.readFileSync('family-tree.html', 'utf8');
const code = html.match(/<script>([\s\S]*?)<\/script>/)[1];
const { FAMILY, STORY, PEOPLE, GENERATIONS, WORDS } =
  vm.runInNewContext(code + ';({ FAMILY, STORY, PEOPLE, GENERATIONS, WORDS })');
const problems = [], byId = new Map();
for (const p of PEOPLE) {
  if (!p.id || !p.name) problems.push(`Missing id or name: ${JSON.stringify(p)}`);
  if (byId.has(p.id)) problems.push(`Duplicate id: ${p.id}`);
  byId.set(p.id, p);
}
const layerOf = (p, seen = new Set()) => {
  if (seen.has(p.id)) { problems.push(`Circular parents at ${p.id}`); return 1; }
  seen.add(p.id);
  return p.parent && byId.has(p.parent) ? 1 + layerOf(byId.get(p.parent), seen) : 1;
};
let layers = 0;
for (const p of PEOPLE) {
  if (p.parent && !byId.has(p.parent)) problems.push(`${p.name}: unknown parent "${p.parent}"`);
  layers = Math.max(layers, layerOf(p));
}
const has = text => Object.hasOwn(WORDS, text);
const need = text => { if (text && !has(text)) problems.push(`No translation: ${text}`); };
const everyone = PEOPLE.flatMap(p => p.partner ? [p, p.partner] : [p]);
for (const p of everyone) {
  if (p.name && !has(p.name)) p.name.split(/\s+/).forEach(need);
  [p.place, p.work, p.bio, p.story].forEach(need);
  (p.events || []).forEach(e => need(e[1]));
}
[FAMILY.title, FAMILY.intro, FAMILY.note, STORY.menu, STORY.title, ...STORY.text].forEach(need);
GENERATIONS.forEach(g => { need(g.name); need(g.story); (g.events || []).forEach(e => need(e[1])); });
if (GENERATIONS.length < layers) problems.push(`${layers} layers but only ${GENERATIONS.length} GENERATIONS entries`);
console.log(`${everyone.length} people, ${layers} layers`);
console.log(problems.length ? problems.join('\n') : 'No problems found');
process.exitCode = problems.length ? 1 : 0;
```

Then open the page and check that:
- there is no red error bar at the top
- the new people are in the right place, and their side panel shows the right parents, partner and children
- names and card text aren't cut off in English, Gujarati and Marathi
- a phone width of about 390 px still works

Finish by giving the user the updated `family-tree.html`, and update Part 3 of this guide.

---

## Part 3. The family so far

50 people in eight layers. ═ joins a couple. Everyone's surname is Hire.

```
Nathuji
└─ Ramajirao
   └─ Jagajirao (Jagojirao)
      └─ Kishanrao ═ Nanibai
         ├─ Marutirao ═ Anandibai
         │  ├─ Prabhaker ═ Sudhabai
         │  │  ├─ Rahul ═ Harshada
         │  │  │  ├─ Vani
         │  │  │  └─ Brinda
         │  │  └─ Archana
         │  ├─ Khaderao ═ Asha
         │  │  ├─ Milind ═ Leena
         │  │  │  └─ Vedant
         │  │  ├─ Parag ═ Dhanashri
         │  │  └─ Madhuri
         │  ├─ Vinayak ═ Nalini
         │  │  ├─ Gayatri
         │  │  ├─ Aarti
         │  │  └─ Devang ═ Priyanka
         │  │     └─ Manasvi
         │  ├─ Narendra ═ Chaya
         │  │  ├─ Kalyani
         │  │  ├─ Krishna
         │  │  └─ Bhupendra
         │  ├─ Mahendra ═ Jyoti
         │  │  ├─ Priyanka
         │  │  ├─ Kalindi
         │  │  └─ Nitish
         │  ├─ Sunil ═ Manisha
         │  │  ├─ Mansi
         │  │  └─ Aditya
         │  ├─ Sulbha
         │  └─ Nandini
         ├─ Narharirao ═ Kantabai
         │  └─ Shakuntala
         ├─ Gangubai
         └─ Rangubai
```

### Details recorded

| Person | Details |
|---|---|
| Nathuji | Came to Vadodara with the Mashalchi group (royal torchbearers), around the Maratha takeover of 1732–1734 |
| Marutirao | 1916–1992. Barber at Laxmi Vilas Palace |
| Anandibai | 1922–2003 |

### Questions still open

- Should "Khaderao" be spelled **Khanderao** in English? The Gujarati and Marathi already use that form.
- Is Krishna કૃષ્ણા / कृष्णा (used now) or કૃષ્ણ / कृष्ण?
- Two people are named Priyanka Hire: Devang's wife, and the child of Mahendra and Jyoti. Add a short line to each card to tell them apart?
- Is Brinda બ્રિન્દા / ब्रिंदा (used now) or વૃંદા / वृंदा?
- Is the formal word for barber, કેશકર્તનકાર / केशकर्तनकार, the right choice?
- Were there other ancestors between Nathuji (1730s) and Marutirao (born 1916)? Only three people cover about 180 years.
- The parent links from Nathuji to Kishanrao were read from "after ...", meaning child of. Please confirm.
