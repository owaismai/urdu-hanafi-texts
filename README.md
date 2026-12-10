# Urdu Hanafi texts

Classical Urdu tafsir and fatawa of the Hanafi scholars of the subcontinent, as plain searchable text, with a link to
the source page or the printed scan for every page.

Only works whose authors died more than 60 years ago are published here (public domain in Pakistan and India, life +
60 years). The texts are given as they are, for study and search; nothing has been added, shortened or "corrected"
except the removal of repeated text.

| Book | Author | Died | Pages here | How the text was made |
|---|---|---|---|---|
| [Bayan al-Qur'an (Urdu)](books/bayan-quran/) بیان القرآن | Ashraf Ali Thanwi | 1943 | 2569 | typed text (equranlibrary.com) |
| [Tafsir-e-Usmani (Urdu)](books/tafsir-usmani/) تفسیر عثمانی | Shabbir Ahmad Usmani | 1949 | 5094 | typed text (equranlibrary.com) |
| [Tafsir Haqqani (Urdu)](books/tafsir-haqqani/) تفسیر حقانی | Abdul Haq Haqqani Dehlawi | 1917 | 1601 | typed text (equranlibrary.com) |
| [Kashf al-Rahman (Urdu)](books/kashf-rahman/) کشف الرحمٰن | Ahmad Saeed Dehlawi | 1959 | 6002 | typed text (equranlibrary.com) |
| [Imdad al-Fatawa](books/imdad-fatawa/) امداد الفتاویٰ | Ashraf Ali Thanwi | 1943 | 3 | OCR of the archive.org scans |

## Layout

- `books/<book>/README.md`: the book, its author, the source and how complete it is.
- `books/<book>/*.md`: the text, one file per surah (tafsir) or per volume (scanned books). Each page has a heading
  (surah and ayah, or volume and scan page) and a link to its source.
- `data/<book>.jsonl`: the same pages as JSON lines (`vol`, `heading`, `url`, `text`), for search tools.

## Machine-read books

Books marked *OCR* were read from scans on archive.org by a local vision model (gemma3 27b) with a check against
Tesseract. Most words are right; some are not. Every page links to its scan page. Corrections are welcome as pull
requests: please quote the scan page you checked.

Updated 2026-12-10 UTC. More pages are added as the scans are read.
