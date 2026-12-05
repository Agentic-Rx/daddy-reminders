# El Haji Musa “Daddy” Reminders

100 direct instructions from the Qur'an and the adab of the Prophet ﷺ, built as a single static page in the same format as the [Quran Order Map](https://ihinds.github.io/quran-order-map/).

This is not original scholarship. It gathers a widely shared list of Qur'anic instructions, checks each reference, and links every one to its source so readers can verify it. We ask Allah to accept it as sadaqah jariyah and to forgive any mistake made here.

**What it shows**

- **Today's reminder**: one instruction a day, going through all 100 in turn, with Copy, WhatsApp, card and practise buttons
- **Where the 100 sit in the mushaf**: a 114-bar map of how many instructions come from each surah, in mushaf order or revelation order. Tap a bar to see its instructions.
- **Mecca & Medina**: a side-by-side comparison of the instructions from Meccan and Medinan surahs, plus a 100-square grid coloured by surah type
- **Ten themes**: a stacked bar for each theme, coloured either by Meccan / Medinan or by command / prohibition. Tap a segment to see its instructions.
- **The 100 instructions**: the full list in 1–100, mushaf, revelation or theme order, with Meccan / Medinan / Practising / Saved filters and search in a toolbar that stays on screen
- **Prophetic adab**: 24 authentic hadith on everyday manners, linked to Sunnah.com
- **Daily adab checklist**: 14 daily habits, with a streak and a 20-week calendar
- **100-day journey**, **quiz & flashcards**, **tasbih counter**, **reminder card maker** (PNG images), **reflection journal**, and a **My progress** dashboard with backup and restore
- A contents bar with bookmarks to every section, scroll tracking, shareable `#` links on each heading, ⓘ source pop-ups, and dark mode

Blue marks Meccan surahs and gold marks Medinan ones throughout, the same as in the Quran Order Map.

## View it

**Live site:** https://agentic-rx.github.io/daddy-reminders/

To publish your own copy with GitHub Pages:

```bash
cd daddy-reminders
git init && git add . && git commit -m "El Haji Musa Daddy Reminders"
git branch -M main
git remote add origin https://github.com/Agentic-Rx/daddy-reminders.git
git push -u origin main
```

Then go to **Settings → Pages → Deploy from a branch → `main` / root**. The site will be live at `https://agentic-rx.github.io/daddy-reminders/`.

## Sources

- [Quran.com](https://quran.com) for every verse reference
- Tanzil, [Quran Metadata](https://tanzil.net/docs/quran_metadata) and [Revelation Order](https://tanzil.net/docs/revelation_order), for surah names, verse counts, Meccan / Medinan type and revelation order (the same data as the Quran Order Map)
- [Sunnah.com](https://sunnah.com): Sahih al-Bukhari, Sahih Muslim, Sunan Abi Dawud, Jami' at-Tirmidhi and Sunan Ibn Majah
- Jalal al-Din as-Suyuti, *al-Itqan fi 'Ulum al-Qur'an*, on Meccan and Medinan characteristics

## Notes

- Instruction wording is a paraphrase of meaning, not a translation.
- **Correction:** #29 in the circulated list (“Do not spy and backbite, 2:283”) repeated #30 and cited the wrong verse. It now reads “Do not conceal testimony (2:283)”. Items #46, #49, #75 and #90 were reworded to match their verses more closely.
- An instruction's Meccan / Medinan colour follows its main verse's surah. Scholars differ on the classification of about a dozen surahs.
- Hadith numbering differs between editions.
- Personal progress is stored only in the reader's browser.

## Editing

All content is in the `<script>` near the end of `index.html`: `Q` (the 100 instructions), `H` (hadith), `D` (daily checklist) and `CATS` (themes). The surah data (`AR`, `V`, `S`, `CHRON`, `MED`) is shared with the Quran Order Map.
