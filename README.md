# HaBayit - downloadable books

Public distribution repository of the HaBayit app (free, non-commercial). The app lists the books from `manifest.json` and downloads a book only when the user taps Download. Nothing identifying the user is sent.

This repository holds only books that are cleared for distribution, each with its credit line and licence in `manifest.json`. The master copy of all books is kept in a separate private repository.

Layout: `manifest.json` lists every pack (id, work, part, version, size, sha256, titles in he/en/fr, credit line, licence, minimum app version). The pack files are in `packs/`. The app checks size and sha256 after each download.

Two versions of every part: the Lemberg edition (public domain, with commentator anchors) and the vowelled Torat Emet text (`_nikud`, CC BY-NC, no anchors). `variant` in the manifest tells them apart; the app lets the user choose.

Status: first packs added, 8 Dec 2026: the four parts of the Shulchan Aruch (Orach Chayim, Yoreh De'ah, Even HaEzer, Choshen Mishpat; public-domain Lemberg editions with the Rema's glosses kept separate). They need app version 2 or later, which has the Shulchan Aruch reader (not yet released).

Added 17 Dec 2026: commentaries on the Shulchan Aruch (work `sa_commentary`): Taz, Magen Avraham and Mishnah Berurah on Orach Chayim, Taz and Shach on Yoreh De'ah, Shach on Choshen Mishpat, Taz on Even HaEzer. Each comment is tied to its seif (`v`). Comments that could not be tied with certainty are left out.

Added 22 Dec 2026: the Babylonian Talmud (work `bavli`): 37 tractates, one pack each, vocalized Aramaic of the William Davidson Edition (via Sefaria; CC BY-NC as published by Sefaria, not declared in the export file). Nazir 33b has no Gemara text, so that pack goes from 33a to 34a.

Added 23 Dec 2026: commentaries on the Babylonian Talmud (work `talmud_commentary`): Rashi and Tosafot (36 tractates each), Rashbam (3), Ran on Nedarim and the commentary (Mefaresh) on Tamid, 77 packs, Vilna Edition (via Sefaria). Each comment is tied to its Gemara segment (`v`); the unit is the page side. Public Domain, except Rashi and Tosafot on Sanhedrin (Wikisource contributors, CC BY-SA); Rashbam, Ran and Mefaresh: licence not declared in the export.

Added 23 Dec 2026: the Hebrew translation and explanation of Rabbi Adin Steinsaltz (William Davidson Edition - Hebrew, Koren, CC BY-NC, via Sefaria): 37 packs `tlc_<tractate>_steinsaltz`, one text per Gemara segment. Non-commercial use only.

Added 24 Dec 2026: the English translation of Rabbi Adin Steinsaltz (William Davidson Edition - English, Koren, CC BY-NC, via Sefaria): 37 packs `tlc_<tractate>_davidson`, one text per Gemara segment, the translated words in bold. Non-commercial use only.

Added 29 Dec 2026: the dictionary of Kabbalah names, gate 23 of Pardes Rimonim by R. Moshe Cordovero (Koretz 1780; digital text by Sefaria), one pack `dict_kabbalah_pardes`, 924 entries in full. Only the layout changes: the word an entry explains is bold, and one small drawing is marked [ציור]. The licence of this digital edition is not declared in the export; used by owner decision (2 Dec 2026).

Added 30 Dec 2026: the Mishnah commentaries that had been left out (work `mishnah_commentary`): Yachin, Boaz, further tractates of Lechem Shamayim, Derekh Chayyim with Rabbi Hartman's notes (CC BY-NC), Zeroa Yamin, Motar Kinnim (CC BY) and seven introductions, and the Bartenura on Pirkei Avot; via Sefaria, licence of each book in `manifest.json`. Notes without a certain place in the text have no `v`. Books that mix linked and unlinked notes need app level 4. The Boaz books of 20 Dec put notes under the wrong mishnah; version 2 corrects this.

Added 31 Dec 2026: the commentaries on the Tanakh that had been left out (work `tanakh_commentary`): 704 packs in all. `tkc_<book>_<commentator>` is a commentary on one book; `tkx_<name>` is a work that is not on a single book (by weekly portion, general works, introductions). A comment is tied to a verse (`v`) only where the source is arranged by verse. Each row of `manifest.json` states the licence of the Hebrew editions its text was made from, as Sefaria's version list gives it (some are marked unknown; used with credit). Packs that mix tied and untied comments need app level 4.
