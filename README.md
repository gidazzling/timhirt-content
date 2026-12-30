# Timhirt cloud content

Everything the app downloads lives in this folder:

```
catalog.json          list of every pack (what the Library screen shows)
packs/<id>.json       one file per exam or notes pack
```

## Put it online for free (GitHub Pages)
1. Create a GitHub account and a **public** repository, for example `timhirt-content`.
2. Upload `catalog.json` and the `packs/` folder.
3. Repository Settings > Pages > Deploy from branch `main` / root.
4. Your catalog address becomes `https://YOUR_USERNAME.github.io/timhirt-content/catalog.json`.
5. Paste it into `kCatalogUrl` in `lib/config.dart` and rebuild the app.

Cloudflare Pages, Netlify and Firebase Hosting work the same way. Files are small JSON, so the
free limits are far more than you need. Users only download a pack once, then use it offline.

## Exam pack
```json
{
  "id": "math-2016-ec",
  "kind": "exam",
  "title": "Mathematics: 2016 National Exam",
  "subject": "Mathematics",
  "minutes": 120,
  "questions": [
    { "q": "Question text", "options": ["A text", "B text", "C text", "D text"],
      "answer": 1, "explain": "Why B is correct", "topic": "Algebra" }
  ]
}
```
`answer` is the position of the right option (0 = first). `topic` powers the topic filters,
weak-topic detection and the statistics. 2 to 6 options per question are fine.

## Notes pack
```json
{
  "id": "calc1", "kind": "notes", "title": "Calculus I", "subject": "Calculus",
  "chapters": [
    { "title": "Limits", "blocks": [
      { "t": "h", "x": "Heading" },
      { "t": "p", "x": "Paragraph" },
      { "t": "list", "x": ["point one", "point two"] },
      { "t": "formula", "x": "f'(x) = lim ..." },
      { "t": "tip", "x": "Key idea box" },
      { "t": "warn", "x": "Watch out box" },
      { "t": "example", "x": "Worked example" },
      { "t": "table", "rows": [["Head 1", "Head 2"], ["a", "b"]] }
    ]}
  ],
  "cards": [ { "f": "Front of card", "b": "Back of card" } ]
}
```
`cards` is optional. It turns the notes into spaced-repetition flashcards.

## Catalog entry
```json
{ "id": "math-2016-ec", "kind": "exam", "title": "...", "subject": "Mathematics",
  "category": "Grade 12 National", "version": 1, "file": "packs/math-2016-ec.json",
  "sizeKb": 40, "count": 60, "minutes": 120, "desc": "...", "free": true }
```
- `category` groups packs in the Library filters (any text you like).
- Raise `version` when you fix or extend a pack. Users then see "Update available".
- `count` is the number of questions (exam) or chapters (notes); notes can add `"cards": 20`.

## Premium packs (activation codes)
Set `"free": false` and add `"codeHashes": [...]`. Generate hashes with:

```
python tools/make_code_hash.py ABCD-1234 WXYZ-5678
```
Sell each code to a buyer (for example over Telegram with Telebirr). The codes themselves never
go online, only their hashes do. This is simple protection that stops casual sharing, not a
bank-grade licence system.

## Rebuild the bundled content
`python tools/build_astu.py cloud_content assets/demo` (Applied Mathematics I) and
`python tools/build_chem1101.py cloud_content assets/demo` (General Chemistry) rebuild the packs.
`assets/demo` holds the same ASTU packs inside the app. Once your cloud address is set you can delete
`assets/demo` and the two `assets:` lines in `pubspec.yaml`.
