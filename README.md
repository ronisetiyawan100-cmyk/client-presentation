# Client Presentation Template + Agent Skill

A general slide deck template **and AI-agent skill** so anyone can make a
client presentation — pitch, proposal, progress report, or closing. Use it
by hand (fill in the blanks) or let an AI agent (Claude Code, etc.) build
the deck for you from a short brief. Written in Markdown, compatible with
[Marp](https://marp.app/) so it exports cleanly to PDF, PowerPoint, or HTML.

> **English first, Indonesian below / Bahasa Inggris dulu, Bahasa Indonesia di bawah.**

## What's inside

| File | What it is |
|---|---|
| `SKILL.md` | Agent skill: brief questions, slide structures, writing/design rules, Marp export — point your AI agent at this |
| `slides/client-presentation.md` | The main blank deck — replace every `[bracket]` |
| `slides/example-filled.md` | The same deck filled in with a **fictional sample company**, clearly labeled, so you can see how each slide should read |
| `guides/structure.md` | Slide-by-slide structure guide: pitch, proposal, progress report, closing |
| `guides/checklist.md` | Pre-presentation checklist (content, design, delivery) |
| `template/blank-slide.md` | Copy-paste slide snippets (title, agenda, pricing table, timeline, Q&A) |

## Use with an AI agent (Claude Code & friends)

`SKILL.md` teaches an agent the whole workflow: ask the brief, pick the
structure, write and design the deck, export it. Install it once:

```bash
git clone https://github.com/ronisetiyawan100-cmyk/client-presentation.git
cd client-presentation

# Claude Code — personal skill (available in every project)
mkdir -p ~/.claude/skills/client-presentation
cp SKILL.md ~/.claude/skills/client-presentation/SKILL.md

# …or project skill (only inside one project)
mkdir -p .claude/skills/client-presentation
cp SKILL.md .claude/skills/client-presentation/SKILL.md
```

Keep the cloned repo around — the skill reads the templates and guides in
`slides/`, `guides/`, and `template/`. Then just ask, for example:

> "Buat presentasi proposal untuk client PT Contoh, jasa redesign website,
> budget Rp15–25 jt, timeline 6 minggu, ekspor PDF."
>
> "Make an 8-slide pitch deck for a bakery chain: slow online ordering is
> the problem, we propose a pre-order system, decision needed Friday."

The agent asks only the brief questions still missing, builds the Marp deck,
runs the checklist, and exports PDF/PPTX/HTML. Other agents without a skill
system: tell them to read `SKILL.md` first, then follow it.

## How to use (by hand)

1. Copy `slides/client-presentation.md` and rename it for your client.
2. Replace every `[bracketed placeholder]` with your content.
3. Delete slides you don't need — a short deck beats a padded one.
4. Export with Marp:
   - VS Code: install the **Marp for VS Code** extension → preview → export PDF/PPTX.
   - CLI: `npx @marp-team/marp-cli slides/client-presentation.md --pdf`
5. Customize the look in the front matter: `theme`, `size: 16:9`, colors via the
   `style:` block. Keep one accent color and lots of white space.

## Rules of thumb

- One message per slide. If a slide needs two headlines, split it.
- Headline = the takeaway, not the topic ("Sales grew 20%" beats "Sales").
- Numbers need a comparison: before/after, vs. target, vs. competitor.
- End every deck with one clear next step and a date.
- Never invent results. Use sample data only when it is labeled as a sample.

## License

MIT — free to use, copy, and adapt for your own client work. See `LICENSE`.

---

## Bahasa Indonesia

Template slide **plus skill AI-agent** presentasi client yang general — agar
semua orang bisa buat presentasi ke client apa saja: pitch, proposal, laporan
progres, atau closing. Bisa diisi manual, bisa juga dibuatkan agent AI
(Claude Code, dll.) dari brief singkat. Ditulis dalam Markdown dan kompatibel
dengan [Marp](https://marp.app/), jadi bisa diekspor ke PDF, PowerPoint,
atau HTML.

### Isi repo

| File | Keterangan |
|---|---|
| `SKILL.md` | Skill agent: pertanyaan brief, struktur slide, aturan tulis/desain, ekspor Marp — arahkan agent AI Anda ke file ini |
| `slides/client-presentation.md` | Deck kosong utama — ganti semua `[kurung siku]` |
| `slides/example-filled.md` | Deck yang sama, terisi **perusahaan contoh fiktif** (diberi label jelas) |
| `guides/structure.md` | Panduan struktur per slide: pitch, proposal, laporan progres, closing |
| `guides/checklist.md` | Checklist sebelum presentasi |
| `template/blank-slide.md` | Potongan slide siap salin-tempel |

### Pakai dengan agent AI (Claude Code dll.)

`SKILL.md` mengajarkan agent alur lengkapnya: tanya brief, pilih struktur,
tulis dan desain deck, lalu ekspor. Pasang sekali:

```bash
git clone https://github.com/ronisetiyawan100-cmyk/client-presentation.git
cd client-presentation
mkdir -p ~/.claude/skills/client-presentation
cp SKILL.md ~/.claude/skills/client-presentation/SKILL.md
```

Simpan folder clone-nya — skill membaca template dan panduan di `slides/`,
`guides/`, dan `template/`. Setelah itu tinggal minta, misalnya:
"Buat presentasi proposal untuk client PT Contoh, ekspor PDF."
Agent lain tanpa sistem skill: suruh baca `SKILL.md` dulu, lalu ikuti isinya.

### Cara pakai (manual)

1. Salin `slides/client-presentation.md`, ganti nama sesuai client.
2. Ganti semua `[placeholder]` dengan isi Anda.
3. Hapus slide yang tidak perlu.
4. Ekspor dengan Marp (ekstensi VS Code atau CLI di atas).
5. Atur tampilan di front matter: tema, ukuran 16:9, warna aksen.

### Prinsip

- Satu pesan per slide; judul slide = kesimpulan, bukan topik.
- Angka selalu diberi pembanding.
- Tutup dengan satu langkah berikutnya yang jelas + tanggal.
- Jangan mengarang hasil; data contoh harus diberi label contoh.

Lisensi MIT — bebas dipakai dan diadaptasi. Lihat `LICENSE`.
