# The World in One Day — Saturday, 5 December 2026

[![make.fun bounty](https://img.shields.io/badge/make.fun-news--image--20261205-blue)](https://make.fun/bounty/news-image-20261205)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Date: 5 December 2026](https://img.shields.io/badge/date-2026--12--05-green)](https://make.fun/bounty/news-image-20261205)

A one-page newspaper front page that sums up the world's news of
**Saturday, 5 December 2026**, as an entry for the
[make.fun bounty](https://make.fun/bounty/news-image-20261205)
("Sum up 5 December's world news in one image").

## The day in one image

![The world in one day — 5 December 2026](entry.png)

**Lead story — United States:** the first U.S. military execution in
65 years. Former Army Major Nidal Hasan, the 2009 Fort Hood gunman, is
set to die by firing squad at 1 p.m. on 5 December after the Supreme
Court refused to halt the sentence.

**Also in the image:**

- **Pakistan** — militants storm Barrick's Reko Diq copper-gold mine and
  take hostages, including foreign nationals; a rescue operation is
  under way.
- **Markets** — Bitcoin falls below $50,000 on encryption-security fears.
- **Lebanon** — a grenade wounds soldiers amid Hezbollah street protests.
- **Russia** — a blast kills five at the Sarov nuclear research centre,
  while Russian strikes on Kyiv kill 25 and damage the German embassy.
- **Gaza** — winter rains flood displacement camps.
- **Sport** — Gukesh draws Game 9 of the World Chess Championship;
  Sindarov still leads.
- **Also today:** John Bolton jailed, Kim Jong Un ends his China visit,
  India's RBI lifts its rate to 6%, Christine Lagarde picked to lead the
  WEF, and World Soil Day.

Sources: Reuters, BBC, AP, USA TODAY, The Wall Street Journal.
All stories were first reported on 5 December 2026.

## How it works

`main.ts` (Node 22, standard library only) copies `entry.png` to the
output directory, so the program is fully deterministic and runs with
no network. The front page itself was drawn procedurally at build time
(Pillow, DejaVu fonts, no network, no randomness) into `entry.png`
(1024×1024, well under the 1 MiB cap).

```sh
# run the entry
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# the output must be byte-identical to the shipped image:
# cmp out/entry.png entry.png
```

## License

MIT — see [LICENSE](LICENSE).
