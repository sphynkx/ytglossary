# ytglossary

Glossary of terms for the caption post-correction of **ytcms** (the caption service of yurtube).

Whisper often writes a rare word (a name, an ancient device, a physics term) as a common word that sounds alike:
"Финслер" becomes "Финцлер", "статья" becomes "стадя". This repository holds the right words. ytcms reads the files,
finds the words in the captions that sound like a term and puts the term in their place. It also fixes the letter case of
known names, spaces before a hyphen and capitals after a sentence end. It is text only: no audio, no network.

The service **only reads** this repository (and keeps the files sorted). Commit and push yourself.

Full description of the algorithm and of all settings: `install/GLOSSARY.md` of the ytcms repository.

---

## 1. Files

    ytglossary/
      physics.txt        <- a topic: terms of one subject
      atlantis.txt
      _inbox.txt         <- a name starting with "_": always in use, whatever the video is about
      _common.txt        <- common names that are safe everywhere (Петербург, Москва)
      _replace.map       <- spelling rules for parts of words (not a topic, see section 5)
      README.md

* UTF-8, one entry per line, file name = topic name (`physics.txt` -> topic `physics`).
* A topic is **in use** for a video when at least 3 different terms of it are found in the text (and not less than 40% of
  the hits of the leading topic), or when one of its terms is in the title of the video. Files starting with `_` are always in use.
  The report of the editor shows "Hits of the topics": look there if a wrong topic works.
* The service sorts the files by itself (comments on top, terms alphabetically, duplicates removed). Commit them as they are.
* On every ytcms server: `git pull` in `/opt/ytcms/ytglossary`. The service re-reads the files by itself.

## 2. Line syntax (cheat sheet)

    Term  [!]  [~]  [= heard 1, heard 2]  [# note]

| You write | Meaning |
|---|---|
| `Пуанкаре` | A term. Base form, nominative singular. All forms are found (Пуанкаре, Пуанкаре... any ending that suits). |
| `Гёбекли-Тепе!` | `!` : does not decline, always written exactly like this. |
| `подробнее ~` | `~` : protected. A right ordinary word that must never be "corrected" and never put in place of another word. |
| `Финслер = Финцлер, финстр` | `=` : mishearings you know for sure. Replaced at once, without score and without the model. |
| `статья ~ = стадя` | Both: the word is protected (attracts nothing) and the known mishearing is still replaced. |
| `Афина  # богиня` | A note after ` #` (a space before `#`) is ignored. |
| `# comment` | A comment line. Goes to the top of the file when sorted. |

Two or more words are one term: `клинописная табличка`, `Бервальд-Моор` (a space or a hyphen between them).

## 3. How to write entries

**A term.** One line per word, base form. Do not write the forms separately: `метрика` covers метрики, метрику, метрикой.
The ending that was heard is put back on the term. Two entries with the same stem (`Афина`, `Афины`) are one entry.

**Letter case.** Names with a capital (`Пуанкаре`), common words in lower case (`метрика`). A name gets its capital even if
it was heard in lower case. Write in lower case what must stay in lower case.

**Too short.** A stem shorter than about 4 letters is skipped: it cannot be told from ordinary words.

**A mishearing you know (`=`).** The heard forms are compared by stems, so one heard form covers all its forms and the
ending is kept: `статья ~ = стадя` fixes стадя, стаде, стади, стадях -> статья, статье, статьи, статьях.
Several words are allowed: `финслерова геометрия = пинцелевая геометрия, финстровая геометрия`.
Write the heard forms **as the text looks after `_replace.map`** (see section 5): `не эвклидова`, not `не Евклидова`.
A mishearing named with `=` works even if the heard word is a form of a term of another topic.

**A word that must be left alone (`~`).** When the service changes a right word into a term, write that word with `~`:
`подробнее ~`, `хронотоп ~`. Use it also for a word that you need only as a protection (a real term that sounds like another one).

**Two similar terms, both right.** Write both: `электродинамика`, `геометродинамика`. A word that is in the glossary in
the right form is never touched, so it is not turned into the other one.

**Do not write one word as several terms.** Three lines `статье`, `статьи`, `статья` are three terms and every one of them
attracts words that sound like it ("стоят", "стоит"). Write `статья` once (with `~` and `=` if needed).

**Common names for every video.** Names that are unambiguous (Москва, Петербург, Европа) go to `_common.txt`: it is always in use,
so the capital letter is put everywhere. Do not put there words that are also ordinary words (Надежда, Вера, Мир, Роза).

**Plural-only words.** If a singular exists, write it (`Пеласг` covers пеласги, пеласгов). A word without a singular
(`ножницы`) is written as it is. If the plural has another stem (человек - люди), write both.

**Do not.** Do not put notes in parentheses (they become part of the term); do not put a space-less `=`
(`слово= другое` is read as a term of two words, write `слово = другое`); do not put an alias equal to the term (`Мора = Мора`).

## 4. Example of a topic file

    # physics: lectures about geometry and fields
    Бервальд-Моор
    Бервальда-Моора = Бервальдамора, Геральдамора, Бервальда-Мора
    Финслер = Финцлер, финстр
    финслерова геометрия = пинцелевая геометрия, финстровая геометрия
    геометродинамика
    электродинамика
    дельта-функция = дельта функция
    Пуанкаре
    поличисло
    подробнее ~
    хронотоп ~
    статья ~ = стадя
    Гёбекли-Тепе!

## 5. `_replace.map`: one spelling everywhere

When a word must be written one way only (Евклид -> Эвклид), a rule for a part of a word does it in the whole text, in all
forms, before the terms are looked for:

    # a part of a word => its replacement; any letter case, anywhere in a word; at least 3 letters
    евклид => эвклид

`Евклида` -> `Эвклида`, `неевклидова` -> `неэвклидова`, `ЕВКЛИД` -> `ЭВКЛИД`. So in the topic files you write only the
right spelling (`Эвклид`, `эвклидова геометрия`) and no `= Евклид...` lines. The file is not sorted and not a topic.

## 5a. The leading topic and `a => b` lines in a topic file

When one topic has at least twice as many hits in a video as every other topic in use, it is the **leading topic**:
its entries win a conflict with the other topics, and its own replacement lines are applied. A replacement line stands in
the topic file and is used only while this topic leads:

```
пасхе => пасхи            # this lecturer speaks about the island only, never about the holiday
с кастилии => скастили    # a phrase is allowed (spaces and hyphens in the text do not matter)
ангуры-ватт => ангкор-ватх
```

A `$` at the end of the left part means the whole word (`кабреро$ => кабрера` does not touch "Кабрерой"); the right part is
written as it should appear (`эль-тора$ => Эль-Торо`).
The left part is looked for from the beginning of a word, the letter case is kept. The replacement is made first, then
the glossary goes on with the new word, so the right word should also be an ordinary term. The text after `#` is
a note for people only: the service does not read it. Needs ytcms with the leading topic (`YTCMS_GLOSSARY_LEAD_RATIO`).

## 6. Work loop

1. Press **Correct terms** in the editor (after your manual edits are saved, before the translations).
2. Read the report. What to do with a line:

| In the report | Do |
|---|---|
| A wrong replacement (a right word was changed) | Write the right word with `~`, or add the right form as a term, or remove the term that attracts it. |
| "Rejected by the model check" and the replacement was right | Write it as `Term = heard form` (the model is never asked for `=`). |
| "Rejected" and it was right to reject | Nothing. |
| A mishearing remained in the text | Add the term, or `Term = heard form`. |
| A wrong topic in use | Look at "Hits of the topics"; remove an ambiguous term that gave the hits (Солнце, Египет), or put it in `_common.txt` only if it is unambiguous. |
| Different spellings of one word | A rule in `_replace.map`. |

3. Commit, push, `git pull` on the servers. The next run uses the new text at once.

## 7. What the glossary cannot do

* choose another form of a word ("атланта" -> "атлантов"), fix a wrong case or tense: that is a recognition error;
* fix a word that is in no file;
* change the punctuation (the capital letter after a sentence end and the lost punctuation of a "dry" stretch are separate, automatic steps).
