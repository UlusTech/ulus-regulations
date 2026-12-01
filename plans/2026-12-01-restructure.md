# Restructure plan: Ulus's public repo

Date: 2026-12-01. Status: agreed direction, decisions in progress. v1 was reviewed by a fresh reader. This version folds in that review, Who's notes, and ideas from an earlier writing-regulation draft (17.10.2025).

## What the repo is for

It shows everything about Ulus to anyone: the rules, the colors, the things we wrote, and who does what. Ulus should be open and visible, so people can see what we're working on and how we decide.

- It moves to a new Ulus-wide GitHub organization. The name is not picked yet. Candidates: `ulus-org/ulus`, `ulusorg/ulus`, `UlusTech/ulus`, `UlusTech/ulus-org`. `ulus` itself is taken on GitHub by an unrelated account, Who has since created both `ulus-org` and `ulusorg`. GitHub redirects old links after a rename or transfer.
- Git and Markdown are the master copy. The website (ulus.me) and PDFs are generated from it. The README currently says the opposite ("only one unit's project; the website is authoritative"), so it gets rewritten.

## What exists today

- **One real regulation.** `proje-bilgisi-mimarisi.md` sets which info files every project has. It is about 85% done.
- **Thin drafts.**
  - `video.md`
  - REST API, which has headings only
  - `birimler-ve-projeler.md`
  - `sunucu-güvenliği.md` and `environment-degiskenleri.md`, one line each
- **An older writing-regulation draft exists as a PDF, outside the repo.** It was written in Google Docs on 17.10.2025 and never finished. The repo copy is a title only.
- **Twelve empty root files** (GOVERNANCE, MANIFESTO, SECURITY, …) and a joke FAQ.
- **Never committed, so not public yet.**
  - `forbiden-coms-and-orgs.md`. It contains profanity and calls a named company a possible scam.
  - The July design-token experiment: a Tailwind palette plus a `sand` ramp, a Python generator, `outputs/` and a Bun/Tailwind setup.
- **Upstream is two commits ahead of the local copy.** Those commits fix the domain to ulus.me and add units and projects; Haber now sits under Medya.
- **Links to files that don't exist:** `şeffaflık-ve-berraklık.md`, CHANGELOG, CONTRIBUTING, PERFORMANCE, LICENSE.
- **Nothing outside links to this repo yet.** Moving files now is cheap; later it won't be.

## What we wrote before (history)

In October 2025 we drafted a writing regulation in Google Docs (the PDF dated 17.10.2025). It was never finished, and a lot has changed since. It is a record of how we thought then, not a set of rules this plan has to follow. The ideas below are worth weighing again, and each one is kept, changed or dropped when the founding set is written.

- **Who writes and who approves.** Anyone could write a regulation, but only ÜYK members could propose one. ÜYK decided in a meeting that every member had to attend, and that covered unit regulations too.
- **No author.** Regulations belonged to Ulus collectively and were to carry no personal opinion.
- **Oversight.** Every member was meant to watch that regulations were followed, and a board called the İstatistik, Araştırma ve Denetim Kurulu audited them.
- **Sections.** Every regulation had:
  - **Giriş**: a plain summary and the regulation's goals
  - **İçerik**: a table of contents
  - topic sections
  - **Kavramlar ve Konseptler**: terms explained, optional
  - **Kaynaklar**: sources, optional
- **Format.** It was written in Google Docs, in Times New Roman, on A4 pages. That conflicts with `proje-bilgisi-mimarisi`, which requires Markdown in Git, and this plan proposes Markdown as the master copy.

## Proposed layout

Organized by **who owns it**. A unit's colors are decided by that unit's regulation, so they live next to it.

```
/                            Ulus as a whole
├─ README.md, README.en.md   what Ulus is, how to find things
├─ MANIFESTO.md              values
├─ GOVERNANCE.md             ÜYK, any other boards, units, how decisions are made
├─ CODE_OF_CONDUCT.md
├─ CONTRIBUTING.md           how anyone drafts or suggests a change
├─ SECURITY.md               how to report a security problem
├─ GLOSSARY.md               shared terms
├─ CHANGELOG.md              what changed, readable
├─ LICENSE                   plus per-file licences (see Licensing)
├─ yonetmelikler/            org-wide regulations
├─ kararlar/                 ÜYK decision record: what was approved, when
├─ kimlik/                   Ulus brand: logo, colors, type
├─ yazilar/                  things we wrote (to be defined)
├─ birimler/
│  ├─ tech/                  README, yonetmelikler/, kimlik/
│  ├─ medya/
│  │  └─ haber/              sub-units nest under their parent
│  ├─ eglence/  akademi/  topluluk/
├─ araclar/                  checker and PDF export scripts
└─ plans/                    plans like this one (history, not rules)
```

### Each regulation

- **Gets a permanent number**, e.g. `Y-0001`, kept forever even if the file moves. People cite the number, not the file path. There is one sequence across all of Ulus, so a number alone says which regulation it is, whichever unit owns it.
- **Has numbered articles (madde)**, so someone can cite "Y-0003 madde 4" exactly.
- **Starts with a short info block** at the top of the file:
  - number, title, status (taslak → yürürlükte → mülga)
  - date it took effect, date last changed
  - which regulation it replaces, if any
- **Has no author field, and no scope or owner field.** The folder already says which unit it belongs to.
- **Drafts are clearly marked** as not binding wherever they're shown.

### How a change becomes official

The official record lives in the repo, not in GitHub's database.

1. Anyone writes or edits a draft on a branch.
2. A ÜYK member proposes it.
3. ÜYK decides, under the meeting rules GOVERNANCE sets.
4. The decision is written to `kararlar/` with the date and outcome, and the change is merged with a reference to that decision.

A version tag at each effective date gives a citable snapshot.

Git records a name on every commit. That is the person who typed the change, not the regulation's author, and CONTRIBUTING says so. Anyone who wants to stay anonymous can have a ÜYK member commit for them.

## Licensing

A licence can't be taken back once something is published under it, so ÜYK decides this before any licence file is added.

- Text: an open licence, e.g. CC BY-SA 4.0. Scripts: e.g. MIT.
- Logos and brand marks stay reserved. Their use is governed by the brand regulation.
- Per-file licences follow REUSE, a standard way to label each file with its own licence, so one repo can mix all three.
- The licence section of `proje-bilgisi-mimarisi` currently says "we recommend licences that forbid verbatim redistribution", which contradicts the sentences around it. Ask Who what was meant.

## Order of work

### Before anything moves: decisions

| Decision | Recommendation |
|---|---|
| ~~Is Ulus registered?~~ **Decided:** not registered yet. | The regulations are Ulus's highest rules for now. GOVERNANCE notes that a future statute (tüzük) would outrank them. |
| Who sits on ÜYK, and do they use Git? | Needed before Phase 1. If some don't use Git, a member commits decisions for them. |
| Where the repo lives. **Leaning:** a new Ulus-wide org, e.g. `ulus-org` or `ulusorg`, with the repo named `ulus`. | Who picks the name. Ulus-wide material isn't filed under Tech, and moving is cheapest now, together with the rename. |
| Markdown master + PDF export, instead of Google Docs | Yes. One copy, versioned, publishable. Needs ÜYK. |
| How ÜYK decides | A quorum (e.g. a majority present) rather than the 2025 draft's "everyone attends", so one absence can't block every decision. |
| ~~Which copy of the colors is the master~~ **Decided:** the regulation always wins. | No unit's colors are decided yet. Each unit's regulation will state its colors, and the design files follow it. The July Tailwind palette does not become canonical. |
| Regulation font: Times New Roman (2025 draft) or an open font | An open font. `ulus-design-system` already requires open-licence (OFL) fonts, and Times New Roman is proprietary. |
| Licence for the repo's text and scripts | ÜYK decides. Until then the repo ships with no licence file. |
| Filenames: ASCII (`seffaflik.md`) or Turkish (`şeffaflık.md`) | ASCII. Titles inside stay Turkish. URLs stay clean. |
| ~~The forbidden-companies list~~ **Parked** by Who. | It stays uncommitted and out of the public repo. It isn't part of any phase for now. |
| Language | Turkish. English for READMEs; translations later. |
| Media files (logo, video intro image) | `proje-bilgisi-mimarisi` currently bans image and video files from Git. The writing regulation adds an exception for brand and illustration files. Vector (SVG) is preferred as the source. |

### Phase 0: Clear the ground (Tech, Who alone)

1. Pull the two upstream commits and merge the local edit.
2. Set the July design experiment aside. Commit nothing of it here until the color decision is made.
3. Clear the noise:
   - Drop the joke FAQ, the stray `outputs/nvim`, the hello-world `index.ts` and the Deno leftovers.
   - Keep Bun, since the Phase 5 scripts need it. Rewrite the project `CLAUDE.md` for this repo.
   - Delete the empty files that aren't in the new layout: `AGENTS.md`, `ulus-office.md` (ask Who where the music link goes) and `deployment.md`. The empty root files that are in the layout stay as placeholders.
4. Who picks which org hosts the repo. `ulus-org` and `ulusorg` both exist now, owned personally by Who until Ulus is registered. Then the repo is transferred and renamed. Create the new layout and move the drafts in as `taslak`, each with its number. `UlusVideoIntro.png` goes into `kimlik/`. Haber goes under Medya, as upstream's registry already shows, after confirming with Medya.
5. Rewrite the README and add CONTRIBUTING. Where the README says Git is the master copy, mark it as a proposal awaiting ÜYK. No LICENSE yet.

### Phase 1: Founding set (ÜYK, approved together)

These depend on each other, since the process needs GOVERNANCE to say who ÜYK is. So they go to ÜYK as one package.

1. **Yönetmelik Yazım Yönetmeliği.** Written fresh for today, taking what still holds from the 2025 draft, plus:
   - the Markdown change
   - numbering and articles
   - the info block
   - the normative words, both positive and negative: *zorunludur / yasaktır / önerilir / önerilmez / isteğe bağlıdır*
2. **GOVERNANCE.**
   - ÜYK: members and the meeting rule (quorum)
   - any other boards, such as an audit board like the 2025 draft's İstatistik, Araştırma ve Denetim Kurulu, if Ulus still wants one
   - what a birim and a sub-unit are, and how one is founded or closed
   - what semi-independent means in practice
   - membership
   - how regulations relate to any legal statute
3. **The regulation process.** Write, propose, decide, record, amend, repeal. This can be a section of GOVERNANCE.
4. **GLOSSARY.**

### Phase 2: Who Ulus is (ÜYK)

1. **MANIFESTO.** No lock-in, protocols over implementations, self-hostable, knowledge without elitism.
2. **Şeffaflık.** What is public by default and what isn't. This is the heart of the repo's purpose.
3. **CODE_OF_CONDUCT.**
4. **Yaptırım ve İtiraz.** How rules are enforced, what the sanctions are, and how to appeal.
5. **Birimler ve Projeler.** A rework covering the unit tree and the project registry.

### Phase 3: Rules for everyone (ÜYK, mostly drafted by Tech)

1. **Proje Bilgisi Mimarisi.** Finish it.
2. **Araç ve Tedarikçi Seçimi.** Criteria for choosing tools: open, self-hostable, no lock-in. The forbidden list is parked.
3. **Lisanslama.**
4. **Marka ve Görsel Kimlik.** Logo, Ulus colors, typography, and how units may use the Ulus name. Video intros become a section of it, using the font decided above.
5. **Hesap ve Erişim Güvenliği.** 2FA, keys rather than passwords, shared accounts, and removing access when someone leaves.
6. **Kişisel Veri ve Gizlilik.** KVKK, Turkey's personal data law.
7. **Yapay Zekâ Kullanımı.** Org-wide AI use. Units add their own specifics.
8. **Çıkar Çatışması.** Conflicts of interest and disputes between units.
9. **Dış İletişim.** Who speaks for Ulus, and which accounts are official.
10. **Mali Şeffaflık ve Bağış.** Core for a non-profit.
11. **Kayıt Saklama.** What gets kept and for how long.

### Phase 4: Unit regulations (units draft, ÜYK approves)

- Every unit: a **Birim Yönetmeliği** from a shared template, covering purpose, roles, how it decides, and its colors.
- **Tech:** REST API, server security, env and secrets, deployment, Git workflow. Tech's existing design-thinking guide (`ulus-system-design-standards`) is linked, not copied.
- **Medya / Haber:** yayın ilkeleri, covering sources, corrections and AI in news.
- **Others** write their own; Tech helps with the template.

### Phase 5: Tools and publishing (Tech)

1. A checker that runs on every change. It finds broken links, missing info blocks and unlisted files.
2. PDF export in the style the writing regulation sets.
3. Rendering on ulus.me from this repo.
4. Default CONTRIBUTING / SECURITY / CODE_OF_CONDUCT for all UlusTech repos, published via the org's `.github` repo.

## Still open

- **What `yazilar/` holds.** Articles, essays, research, announcements? And who may publish there?
- **Should unit regulations ever live in unit-owned repos?** The old `.gitmodules` note proposed this. Recommendation: no, keep them here so everything is visible in one place.
