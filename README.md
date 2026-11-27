# Palau: court decisions in git

Decisions of the courts of the Republic of Palau as the Palau Code Commission publishes them on its public Google
Drive ("Court Cases", linked from <https://palaulaw.gov.pw/>): one Markdown file per decision, one commit per
decision, dated 12:00 Pacific/Palau on the day the decision gives as decided (`In-force:` trailer). Private
companion to [lexifina/palau-law](https://github.com/lexifina/palau-law).

| Folder | What it holds |
| --- | --- |
| `palau-reports/<vol>-rop/<page>-<slug>.md` | Palau Reports, by volume and first page (`12-rop/0001-...` is 12 ROP 1) |
| `palau/<year>/<n>-<slug>.md` | Decisions with a neutral citation (`palau/2017/010-...` is 2017 Palau 10) |
| `trust-territory-cases/` | Trust Territory High Court decisions the Code Commission keeps |

- Text: the publisher's own PDF text layer, not corrected; no OCR of ours. Running heads are removed; `⊥N` marks the
  start of page N of the report, as the publisher prints it.
- Left out: decisions about family matters, children, and sexual offences (matched on the caption and text), and
  decisions with no decision date in the text or no text layer.
- Decisions dated before 1970 carry a 1970-01-01 commit date (git cannot store earlier days); the real day is in the
  subject and the `In-force:` trailer.
