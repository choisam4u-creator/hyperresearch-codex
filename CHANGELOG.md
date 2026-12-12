# Changelog

## [Unreleased]

- The English README and the PyPI page now open with an English beta notice, hero caption and image description (they were in Korean).
- `hpr resume` hints after a usage limit or a missing login keep the original error as the cause, so a traceback shows both. `ruff` also checks exception chaining (B904).

## [0.5.0b2] - 2026-12-13 (베타)

- Second PyPI beta: report checks (`(source mismatch)` / `(no source)` marks) and usage accounting fixes since `0.5.0b1`, plus CI hardening. No new command or flag; a person should still review every report.
- CI: every action is pinned to a commit SHA (Dependabot keeps the pins current), workflows default to read-only `contents` permission, checkouts no longer keep the token, and jobs time out after 30 minutes. A `ruff check` step (syntax errors and pyflakes only) runs on Python 3.13; eight unused imports and variables it found are removed.
- A test fixture no longer names its private-data sentinel `secret`, which CodeQL reported as clear-text storage of sensitive data.
- Mark `(source mismatch)` when a sentence states as done or current (`has hired`, `now allows`, `were added`, `도입됐다`, `추가해 운영하고 있다`) what the closest source clause gives only as in progress, planned or conditional (`is hiring`, `plans to`, `예정`), or states as certain (`will staff`, `is scheduled to`) a plan the source makes `contingent on` or `subject to` something. Sentences that themselves report a recommendation or intent (`권고했다`, `이용하겠다고 답했다`) are not marked.
- Mark `(source mismatch)` when a source gives one person's or one case's experience (`One family said`, `한 교회 관리인은`, `가운데 한 건은`) and the sentence makes it common or average (`commonly`, `routinely`, `입을 모았다`, `평균`), recorded as `scope_conflict`.
- Check a `##` section with an unrecognised heading (`## Open questions`, `## 해석할 때 주의할 점`) as the limitations section when it directly follows a claim section and comes before Next actions or Sources; before, its uncited sentences got no `(no source)` mark.
- Mark `(출처 불일치)` when a Korean sentence names a cause with `-(으)로` (`센서 도입으로 … 줄었다`, `도시락 배달로 고독사가 줄었다`) while the source says the effect cannot be confirmed; read `확인할 수 없다`, `효과로만 돌릴 수 없다` and `cautioned against direct comparison` as hedges. `0건으로 줄었다`-style target values are not causes.
- Mark `(source mismatch)` when a sentence names a different operator than a source that puts the task after the doer (`maintenance stays with the city's own electricians`) or says `위탁받아 맡는다`.
- `report_lint` no longer asks for review over heading variants such as `## Counterevidence and Limitations` or `## 반대 근거 및 한계`.
- Check claim sections whose headings differ slightly from the template (`## Counterevidence and limits`, `## Counter evidence and limitations`, `## 반대 근거 및 한계`); before, every sentence under such a heading skipped citation and `(no source)` checks.
- Mark `(source mismatch)` when the cited source names a sole funder (`전액 시비`, `시가 전액 낸다`, `시비 100%`) or excludes one (`not the general fund`, `no general fund money is used`, `Hospitals do not contribute funding`) and the sentence says another or the excluded funder pays, or that one of two listed funders `covered the full cost`.
- Mark `(source mismatch)` when a source lists a value per name in one sentence (`해솔동 88건, 서하1동 64건, 미림동 52건`, `Harbor Avenue (1,040), Quill Street (760), North Ring Road (610)`) and a cited sentence compares two of those names the wrong way round (`미림동의 설치 건수가 서하1동보다 많았다`, `Quill Street ranked behind North Ring Road`), recorded as `antonym_conflict`.
- Fewer false `(source mismatch)` marks on a payer's own share of a source total when the source lists shares per payer (`funded 70% by a state grant and 30% by the city's recreation fund` → `The city's recreation fund contributes $55,500`).
- Mark `(source mismatch)` when a source lists a value per name in one sentence (`환경부 보조 50%, 시비 30%`, `3000K … in residential areas and 4000K on arterial roads`, `시비가 70%, 도비가 30%`) and a cited sentence attaches a value to another listed name (`도비가 70%를 부담했다`), recorded as `subject_conflict`. Change clauses (`236명에서 214명으로`) and thousands separators are not read as lists.
- Fewer false `(source mismatch)` marks on Korean clock ranges whose end time has no time-of-day word (`오후 7시부터 10시까지` is 3 hours, not 15), on an hourly rate times that range (`시간당 2천 원` → `3시간이면 6천 원`), and on per-item averages over a count the source spells as a word (`two new gardens with 110 plots` → `average 55 plots each`).
- Mark `(source mismatch)` when a cited sentence calls an item the highest, largest or most (or lowest) but the source lists a larger (smaller) value for another item in the same sentence, even when the source gives no rank word (`Children's cardholders accounted for 38%, adults … 49%` → `Children made up the largest share`) or gives the runner-up in the next sentence (`Millbrook … with 1,140. Westgate was second with 890` → `Westgate saw the largest increase`).
- Fewer false `(source mismatch)` marks on a source value times a source count or period length (`$500 bonus` × `47 qualified` → `payouts totaled $23,500`; `월 최대 20만 원` × `최장 12개월` → `최대 240만 원`) when the sentence also gives the count or a total/maximum word.
- Mark `(source mismatch)` when a cited sentence gives a different frequency for the same task than the source (`twice a week` ← `once a week`, `every month` ← `every 3 months`, `매달` ← `분기마다 1회`, `매주 한 번씩` ← `2주에 한 번`); frequencies are read as times per year, so `every three months` ↔ `quarterly` and `twice weekly` ↔ `twice a week` agree.
- A time followed by a weekday or month name (`8 p.m. Saturday closing time`) no longer ends the sentence, so marks are no longer inserted mid-sentence.
- Mark `(source mismatch)` on Korean doer swaps with time/place words between the doer and the verb (`도교육청이 직접 학교로 배송한다` ← `낙농협동조합이 오전 8시 30분까지 학교에 직접 배송한다`); `not city staff` is no longer read as a doer.
- Mark `(source mismatch)` when a cited sentence names a different payer than the source (`Tenants and landlords split a $380 fee` ← `The city pays … $380`; `전기요금은 버스 운수회사가 부담했다` ← `시가 납부했다`), says a payer paid nothing or that a paid service is free (`농가는 … 아무 비용도 내지 않았다` ← `농가는 운반비만 부담했다`; `free of charge` ← `at a cost of $0.04 per message`), or swaps English funding shares between bodies (`The county paid three-quarters` ← `funded 75% by a federal grant`), recorded as `subject_conflict`.
- Mark `(source mismatch)` on causal claims worded as credit or confirmed effect (`credited the cooling centers with the drop`, `효과로 확인되었다`, `만의 효과로 볼 수 있다`) when the source names another possible cause or says the comparison is not controlled (`영향을 줬을 수 있다`, `늘렸다고 보기 어렵다`, `the comparison is not controlled`).
- Mark `(source mismatch)` on reversed cause and effect in sentence-initial `Because X, Y` and Korean `-자`/`늘어` links (`운행 차량을 늘리자 이용자가 늘었다` ← `이용자가 늘어 운행 차량을 늘렸다`).
- Fewer false `(source mismatch)` marks on upper-bound wording (`20분이 채 되지 않았다` for 18 minutes, `80만 원에 조금 못 미쳤다`, `just under`) and on a per-period source value times a period length both texts give (`월 600만 원` × `6개월` → `모두 3,600만 원`).
- Mark `(source mismatch)` when a cited sentence states a proposal as done with passive or decision verbs (`A tenth garden has been funded`, `have since been made permanent`, `개정안을 통과시켰다`, `인상했다`, `이전했다`), when it says a recommendation was adopted (`The council has adopted the auditor's recommendation`, `위원회 권고에 따라 … 인상했다`) although the source says it was not, and when it turns a proposal that was only discussed or referred into a firm future (`Volunteers will be paid an $18 hourly stipend`), recorded as `plan_conflict`.
- Mark `(source mismatch)` when a Korean cited sentence swaps the shares or amounts the source gives to each funding body (`시비 40%, 구비 60%` → `시가 60%, 구가 40%`; `국비 3억 원과 군비 1억 원` → `군비 3억 원과 국비 1억 원`), recorded as `subject_conflict`.
- Fewer false `(source mismatch)` marks on computed values: a per-unit source value times a source count in the same unit (`헥타르당 2만 원` × `4,200헥타르` → `총비용 8,400만 원`) when the sentence also gives the count or a total word, a per-unit value times a source share (`헥타르당 6,000원` = 30% of 2만 원), and a hedged source value divided by a source rate (`21,780매`, `사용률 75%` → `약 2만 9,000매`).
- Mark `(source mismatch)` when a cited sentence names a different body as doing the work than the source does (`The police department hires and supervises the guards` → `The school district hires …`; `trees are pruned … by the forestry division` → `Adjacent property owners are responsible for pruning`; `시와 계약한 동물병원 11곳이 맡는다` → `시 직영 동물보호센터가 맡는다`), recorded as `subject_conflict`. Only flagged when the doer words share nothing with the doer of the closest source clause; counting sentences (`hired 23 more lifeguards`) are left to the number checks.
- Fewer false `(source mismatch)` marks on Korean word shares that round a source percentage (`열 명 중 약 여덟 명` for 78%, `다섯 명 중 한 명꼴`, `열에 넷 이상`, `절반을 조금 넘는`): they are removed before the wording check.
- Mark `(source mismatch)` when a cited sentence states as included or allowed an item the source excludes (`도배·장판 같은 단순 내장 공사는 제외된다` → `도배·장판 공사도 지원 대상에 포함된다`; `families must still buy their own uniforms` → `The waiver also covers uniforms`; `가공식품과 주류는 살 수 없다` → `주류는 살 수 있다`), recorded as `negation_conflict`.
- Fewer false `(source mismatch)` marks on computed values: hedged sums of two source values (`about 53 devices` = 41 + 12), a percent of a value the sentence itself states (`roughly 18 percent of the fleet` = 53 ÷ 300; `$64,300, about 92 percent` of 64,300 + 5,700), the ratio of two source percentages (`1.5배` = 60% ÷ 40%), a difference of two values given in the same sentence (`grew by 16, from 22 to 38`), and the length of clock ranges (`오후 7시~오전 8시` → `13시간`; `7:15-8:45 a.m. and 2:30-3:45 p.m.` → `a combined 2 hours 45 minutes`).
- Mark `(source mismatch)` when a cited sentence names a different item as the top one than the source does (`The most common violations were missing smoke detectors, followed by mold` → `Mold … were the most common violation`; `단열 보강이 가장 많았고` → `가장 많이 한 공사는 보일러 교체`), when it moves a value to another member of a list the source gives (`grocery stores and fire stations` … `grocery stores collected 71 percent` → `Fire stations accounted for 71 percent`), and when it drops an English negation that covers a coordinated subject (`A and B were not accepted` → `were accepted`).
- Fewer false `(source mismatch)` marks: small-denominator shares (`10곳 중 약 8곳` for 78%, `7건 중 약 1건` for 14%), `12개월` ↔ `1년`, place/item counters (`3개 센터` ↔ `센터 3곳`), `전체 이용의 약 40%` (a share, not a scope claim), and subject-swap readings driven by topic words or by values the sentence itself also states.
- Mark `(source mismatch)` when a cited sentence states as done what the source only proposes, requests or leaves unconfirmed, even without `already` (`has expanded`, `confirmed`, `확정했다`, `도입했다` against `recommend … subject to approval`, `요청했으나 아직 확정되지 않았다`; `plan_conflict`); when it names a different payer without repeating the amount or with another verb (`funded mainly through a state grant` vs `city general fund`, `state` ↔ `federal`, `구 예산으로 부담` vs `특별교부세로 충당`, or `전액` for a source that lists two payers; `subject_conflict`); and when it states as fact a method the source rules out with `rather than`/`instead of`/`아니라` (`negation_conflict`).
- Stop accepting a small unhedged number as the sum or difference of two unrelated source values unless the sentence speaks of a total, gap or change (`aged 16 to 30` = 24 + 6, `3년간` = 1년 + 2년 were passing). Fewer false marks: `metric tons` is read as tonnes, month ranges across a year (`2025년 9월부터 2026년 6월까지` = 10 months) are counted, `1년 동안` is read as a duration, and a year or a difference amount (`3 more pools than in 2024`) is no longer read as a comparison side.
- Mark `(source mismatch)` when a cited sentence states as fact a cause the source only calls possible or cannot confirm (`may reflect the tank`, `could discourage repeat tagging`, `may account for part of the decline`, `too small to draw firm conclusions`, `not randomly selected`, `줄였을 수 있다`, `비교에 한계가 있다`), including `proved`/`showing`/`pushed` claims (`causal_conflict`), and when it drops or adds an eligibility condition (`allowed only if labeled` → `at any time without restriction`, `습도 70% 미만일 때만` → `습도와 관계없이`, `regardless of insurance` → `only for women with public insurance`, `except overnight` → `including overnight`; `scope_conflict`).
- Fewer false `(source mismatch)` marks on values computed from the source: the remainder of a three-way split (`58% … 27% … the rest unsure` → `about 15 percent`), per-unit figures with a stated base (`물 1톤당 약 4,000원`), small per-unit averages from two large source counts (`538회 ÷ 296명` → `1명당 평균 1.8회`), a share of a total named as a part (`운영비 가운데 도비 지원액 1억 800만 원`), and comparison base years (`2024년보다 50% 늘어 14,400명`) are no longer read as the value's year.
- Mark `(source mismatch)` when a cited sentence gives a different main reason than the source (`a shortage of replacement parts was the main reason` → `because volunteers lacked the skills`), calls a minority survey share written without "of" (`23 percent said …`, `응답이 35%`) "most", or states as done an option the source says is under review (`방안을 검토하고 있다`). Accept exact quotients and halves without an "about" word (`9,720회 ÷ 36곳 = 270회`), shares between counts with different counter words, and `12-month`; stop treating `over 12 months` as a lower bound.
- Mark `(source mismatch)` when a cited sentence says a measure the source only intends, plans or recommends was `already` done (`이미`; no number needed, `plan_conflict`), or names a different payer for the same amount (`군이 부담했다` → `지역 농협이 부담했다`, `paid from the housing trust fund` → `came from the general fund`; `subject_conflict`). Fewer false marks: `수준`/`규모` read as approximation words, totals such as `전체 지원액`/`entire budget` are not read as scope widening, and `없이` (`삭감 없이`) is not read as a negation.

## [0.5.0b1] - 2026-10-11 (베타)

- First PyPI beta (PEP 440 pre-release `0.5.0b1`). The automatic quality checks may end a run with `review_required` (exit code 3); a person should review every report.
- Mark `(source mismatch)` when a cited sentence restates a total over a stated span (`In the first twelve months, … 1,120 alerts`, `기간 중`, `첫 6개월 동안`) as a per-day/week/month figure (`period_conflict`), and when it reverses the size order of two values the cited source gives in one sentence (`58 percent supported …, while 21 percent opposed` → `Opposition outweighed support`; `antonym_conflict`). Comparisons of changes (`a larger decline than`) are not judged.
- Stop reading `2월 120곳` as the date `2월 12` (a Korean day now needs `일` or a date range), which erased source numbers and flagged correct differences. Accept bare numbers that follow a value with a unit (`fell by 9 km/h, from 38 to 29`) when the source gives them with that unit, and exact ratios of two same-unit source values (`48만 원`/`30만 원` → `1.6배`).
- Extend the comparison check: comparatives are grouped in antonym pairs (`more`/`less`, `wetter`/`drier`, `faster`/`slower`, `높`/`낮`, `길`/`짧` …); a cited sentence is marked `(source mismatch)` when it keeps the source's reference (`…보다`, `than 2025`) but reverses the direction, swaps the two sides while keeping the direction, or compares its own two numbers the wrong way (`6%로 일반 구간 11%보다 높았다`). Source values are assigned to the closer side word. `rather than` and hyphenated `Lower-income` are no longer read as comparisons, and a `than` phrase that repeats the source's reference word is no longer read as a swap.

- Read area (`㎡`, `hectares`, `㎢`, `acres`, `ft²`), temperature (`degrees Fahrenheit`/`Celsius`, `°F`/`°C`, `섭씨`/`화씨 N도`), spelled-out energy (`gigawatt-hours`, `megawatt-hours`) and `개월`/`months` units, and give the first value of `from 11 to 13 kilometers` the second value's unit, so correct conversions are not flagged and swapped units (`GWh` → `MWh`, `°F` → `°C`) are marked `(source mismatch)`. Hedged values may now also be differences, per-unit × count products, Fahrenheit↔Celsius conversions and per-day/week/month averages (including month spans such as `3월부터 12월까지`); unhedged change rates (`6 → 4.2 minutes, or 30 percent`) are accepted. Count exclusion wording (`left out`, `excluded`, `빠졌다`, `제외`) as negation. Mark `(source mismatch)` when a cited sentence reverses a source before/after pair (`up from 4,500` → `fell from 6,000 to 4,500`) or swaps the comparison reference (`겨울철 … 여름보다` → `여름철 … 겨울보다`), recorded as `antonym_conflict`.
- Mark `(source mismatch)` when a cited sentence widens the source's stated scope to "every"/"all"/nationwide/`전국`/`모든` although no related source sentence says so, even without pilot or sample words (`scope_conflict`); counted lists (`all 6,200 families`), `every two months` and negated limits are not flagged. Treat effect verbs (`reduced`, `줄였다`, `늦췄다`) as causal claims when the cited source disclaims attribution (`could not rule out`, `단정할 수 없다`, `추정하지 않았다`), and mark sentences that turn a reported null result (`did not change`, `바뀌지 않았다`, not significant) into a change (`negation_conflict`). Stop splitting sentences at `a.m.`, `p.m.`, `e.g.`, `i.e.`, `vs.` and `U.S.`, which put marks mid-sentence.
- Recover from a draft citation to a nonexistent source by removing it and marking the sentence `(no source)` instead of blocking the run; the removal is recorded and sets `review_required`.
- Collapse co-citations of the same canonical URL and warn on text-similar source pairs cited as if independent; drop duplicate Sources rows before citation checks.
- Mark cited sentences whose numbers or dates are absent from the cited source `(source mismatch)` and uncited factual sentences in Answer/Evidence/Limits `(no source)` directly in the report body.
- Fill an empty limits section with the analyst's conflicts and gaps marked `(judgment)`, or state that none were listed and review is needed.
- Mark cited sentences `(source mismatch)` when every source sentence holding the same value states the opposite direction, when the number comes from an unrelated source sentence, or when text-similar sources are described as independent; add `(no source)` to `(judgment)` sentences asserting numbers found in no source. Count body marks in `quality.json`, the report header and `hpr status`.
- Mark `(source mismatch)` when a cited sentence asserts causation that the cited source explicitly disclaims, when a number is restated with a different period (per day, per year, total) than every source sentence holding it, and when an uncited or `(judgment)` sentence states the opposite direction of a cited sentence about the same subject.
- Mark `(source mismatch)` when a cited sentence states as achieved a number the source gives only as a plan, target or forecast, or generalizes a pilot or sample result to a citywide, statewide or nationwide scope. When sentences citing different sources give opposite directions for the same subject and the limits section does not mention both sources, append a `(judgment)` line noting the disagreement (`source_conflicts.json`).
- Mark cited sentences `(source estimate)` when they state as settled a number the source gives only as an estimate or preliminary figure; counted as `marks.estimate` in `quality.json`, the header and `hpr status` without requiring review.
- Mark `(source mismatch)` when a cited sentence moves a number to a different reference year than every source spot holding it, or swaps percent and percentage points; read `%p` and "percentage points" as percent values and the first year of `2023~2025년` as a year so correct sentences are no longer flagged. The limits note now also covers same-direction changes from different sources that differ at least twofold (e.g. 8% vs 31%).
- Compare numbers with their magnitude word (천·만·억·조, thousand·million·billion·trillion): mark `(source mismatch)` when a cited sentence keeps the digits but changes the magnitude (`420억 원` → `420만 원`, `4.2 million` → `4.2 billion`), and stop flagging the same value written another way (`1.6 million` ↔ `1,600,000`, `12만` ↔ `120,000`).
- Read magnitude abbreviations (`$3.8M`, `2.5bn`, `12k`; lowercase `m`/`b` only right after a currency sign) and Korean compound numbers (`1억 2천만`, `4천5백만`, `3만 5천`) as single values, so correct conversions are no longer flagged `(source mismatch)` and changed magnitudes are reported with the exact value. The evals score gains a "false warnings" metric that counts warnings placed on sentences the scorer finds supported.
- Mark `(source mismatch)` when a cited sentence states a number the source gives only as an upper or lower bound (`up to 25 percent`, `최대 30%`) or as a range endpoint (`10~20%`, `between 8 and 12 percent`) without the bound; before/after values (`from 9,000 to 14,000`) are not ranges. Recorded as `bound_conflict` in `report_marks.json`.
- Mark `(source mismatch)` when a cited sentence moves a number to a different subject listed alongside it in the source (`night bus riders rose 18%, last-train riders 4%` → `last-train riders rose 18%`); recorded as `subject_conflict`. Lower bounds after a counter word (`300가구 이상`) are now read as bounds too.
- Extend the per-unit check to per-site, per-vehicle, per-school and average amounts (`대당 1억 원` → `총액 1억 원`, `average of 1,800` → `1,800 in total`); an average still agrees with any per-unit amount. Stop reading the `1` in `1곳당`·`1대당` as a quantity.
- Mark `(source mismatch)` when a cited sentence restates a per-person or per-household amount as a total, or the reverse, or swaps per-person and per-household (`1인당 20만 원` → `총액 20만 원`); stop reading the `1` in `1인당` as a quantity, and stop flagging a value whose subject the source states only in an earlier clause.
- Mark `(source mismatch)` when a cited Answer/Evidence/Limits sentence states something the cited source barely contains (under 40% of its Korean character bigrams or English content words appear in the source), such as an inference or fact added without numbers; recorded as `wording_conflict`. Translated citations and source-framing words ("according to the report") are not counted. The subject-swap check no longer treats singular and plural nouns as different subjects or compares numbers with different count nouns (`2.4-mile` vs `71 decibels`).
- Read more correct derived figures as supported: the `㎏`/`㎞` symbols and Korean `마일`, a per-unit rate scaled to a quantity in the claim (`1g당 20원` → `1㎏에 2만 원`), shares between counts with different counter words (`410개 중 152곳` → `약 37%`), `1건당`, and `10명 중 약 8명`. Stop the wording check (`wording_conflict`) on hedged or negative sentences (`단정하지 않았다`, `might explain`). Mark `(source mismatch)` when a survey share is restated as a share of all residents, and when a claim states as concluded an attribution the source declined (`not necessarily due to`, `효과로 보기는 어렵다`). Add a fifth labeled set (`--set holdout4`) written by a separate agent that did not read the checker code.
- Add the `evals/` fixed-case quality score (`python -m evals.run`) to CI. Fixed-case scores are not a general quality claim.
- Add a human-labeled evaluation (`python -m evals.labeled`, 12 new cases, 108 labeled sentences) that compares report marks with per-sentence labels (supported / source mismatch / unverified) and reports precision, recall and F1 instead of reusing the fixed-case scorer's rules; run it in CI with `--min-f1 75`.
- Compare tonnes, kilograms, miles and kilometers (including hyphenated `12-kilometer`) by converted value, so swapped units are marked `(source mismatch)` and correct conversions are not.
- Stop flagging hedged rounded values (`about 4 million`, `약 24%`) and values derived from cited numbers (ratios, percent changes, sums, `×365` annualization, `10명 중 7명꼴`) when they round to a value the source supports; out-of-range roundings are still marked.
- Mark `(source mismatch)` when a cited clause repeats the source's wording but drops or adds a negation (`did not reduce` → `reduced`, `줄지 않았다` → `줄었다`; `negation_conflict`), or turns a stated share (`3 of the 8 sites`, `23 percent of`, `75명 중 52명`) into "most", "all", `대부분` or `모든` (`share_conflict`).
- Accept more correct derived values without `(source mismatch)`: quotients (`8,700 visits over 9 days` → `nearly 970 a day`), percentage-point differences, lower bounds (`more than 60 percent`), rounded shares (`389 of 412` → `94%`), annualized amounts, word shares (`two thirds`), approximation words after a counter (`14권 남짓`); read `1만 2,400` as one number and Mbps/Gbps as units. Mark `(source mismatch)` when a cited clause swaps an antonym in the source wording (`longer` → `shorter`, `이상` → `미만`; `antonym_conflict`) or reverses an explicitly stated cause and effect (`causal_reversal_conflict`). Add a held-out labeled set (`python -m evals.labeled --set holdout`, 12 cases, 127 sentences).

## 0.5.0 - 2026-09-26 (not published; included in 0.5.0b1)

- Interleave search candidates across hostnames after ranking so one domain cannot monopolize the early source set.
- Treat explicitly unverified or unmeasured quantities as disclosed gaps while continuing to warn on unsupported factual numbers.
- Synchronize cited aliases into the human-readable Sources section after patching, and show `passed`, `review_required`, `missing`, or `malformed` quality state in `hpr status`.
- Add privacy-safe `review_required` troubleshooting and a structured GitHub issue template.
- Exclude private run, intake, and internal-document paths from source distributions. These deterministic fixes do not claim a new general quality or token-savings result.

## 0.4.0 - 2026-09-17

- Close short-lived SQLite connections on both success and failure, and make concurrency tests clean up surviving child processes deterministically.
- Put the no-model demo, install path, usage boundary, contribution guide and threat model where a new reviewer can find them quickly.
- Add reproducible source/wheel checks, a Trusted Publishing workflow, CodeQL scanning and documented release steps.
- Collect the maintained post-0.3.1 runtime, validation, reuse, feedback and measurement work into one versioned release. Existing measurements keep their original scope; this release does not claim general quality improvement or token savings.

## 2026-09-16 내부 품질·동시 재사용·피드백 보완

- 적용된 수정의 제외·조건·부정 표지 감소를 검토 신호로 표시하고, 수정 전후·finding 연결을 검토 안내에 추가했다.
- 발췌 부재만을 근거로 한 비평을 제한적으로 패치에서 보류하며 최종 미해결 검토 대상으로 보존한다. 의미 판정기가 아니다.
- 선택 분석 캐시의 동일키 동시 요청을 잠금 후 재확인하여 중복 생성을 줄인다. 실패 해제·대기 제한·정상 예산 경로를 유지한다.
- 동시 실행 중 SQLite 색인 재생성의 DROP/CREATE 경쟁을 트랜잭션으로 묶고 실패 시 rollback·연결 해제를 보장한다.
- `hpr demo` 합성 미리보기, `hpr feedback RUN_ID` 수동 진단 요약과 공개 제보 양식을 추가했다. 자동 전송과 추가 연구 호출은 없다.
- [구현과 검증 범위](docs/INTERNAL-POLISH-20260916.md), [제보 재현 절차](docs/FEEDBACK-TRIAGE.md). 일반 품질·절감률 실측은 추가하지 않았다.

## 2026-09-15 기존 데이터 기반 오프라인 보완

- 실제 적용한 패치·다듬기의 숫자 삭제/교체를 감사 파일과 최종 검토 필요 상태로 연결했다. 중복된 수정 제안의 부분 적용 기록도 정확히 보존한다.
- 근거 비평에 발췌·요약 부재와 원문 부재를 구분하는 안내를 추가했다.
- 선택 분석 캐시에서 후속 packet/inline 전달 옵션만 제외하고 나머지 맥락·입력 검증을 유지해 불필요한 재분석을 줄인다.
- [기존 데이터 재생과 검증 범위](docs/EXISTING-DATA-REPAIRS-20260915.md). 새 연구·평가 모델 호출과 새로운 절감률 측정은 하지 않았다.

## 2026-09-15 직접 입력 전달과 공개 실측

- 기본 OFF인 `--inline-inputs`를 추가했다. 준비된 작성·비평 입력을 보존하여 UTF-8 stdin으로 전달하며 큰 입력의 명령줄 길이 제한과 stdin 쓰기 대기로 인한 시간 초과 검사 지연을 피한다.
- 같은 도메인·관계 묶음·미수집 날짜를 원문 발행자·독립성·게시일에 대한 사실로 단정하지 않도록 입력 문구를 수정했다. 그룹 계산은 유지한다.
- [6쌍 실측](docs/INLINE-MEASUREMENT-20260915.md): 연구 토큰 16.0% 감소, 전체 본문 통과 5/6→4/6. 품질을 유지한 일반 절감 주장은 하지 않는다. 이전 수정 2쌍의 비용 증가와 모든 실패 평가 비용도 별도로 공개한다.
- 원본 보고서·판정·사용량 원장·측정 코드 패치와 모델 호출 없는 해시/산술/근거 결속 검증기를 제공한다.
- 패치가 지적 대상 외의 사실·분모·제외 조건을 지우지 않도록 최소 수정 원칙을 추가했다. 알려진 누락 사례의 패치만 재실행하여 두 독립 평가가 필수 내용 4/5 실패→5/5 통과로 일치했다. 전체 연구 재실행 결과와 구분한다.

## 2026-09-14 기존 로그 기반 근거 전달·부분 수정 보완

- 작성자에게 출처별 주장 근거와 이어지는 조건을 보충하고, 기존 발췌를 보존하며 미사용 본문 문자 예산을 공유한다.
- 입력 패킷의 감사용 해시 주석을 제거하고, 판단 표시를 지우는 수정 항목만 거부해 정상 항목을 보존한다.
- [오프라인 재생 결과](docs/OFFLINE-REPAIR-20260914.md)를 기록했다. 새 실제 리서치 호출이나 품질·토큰 절감률 입증은 아니다.

## 2026-09-14 공개 근거 줄바꿈 보존

- Git checkout의 자동 줄바꿈 변환이 실측 원문·검토 JSON·동결 실행기 해시를 바꾸지 않도록 공개 결과 경로를 바이트 그대로 보존. `core.autocrlf=true` 재현 회귀 추가.

## 2026-09-14 효율 데이터와 실측 도구 보완

- 입력 패킷 개발8회·보류12회 실측 사용량, 원본 보고서 및 전체 본문 블라인드 판정 공개. 일반적인 절감·품질 향상 주장은 보류.
- 실제 실행에 사전 고정 계획을 요구하고 호출 후 조건 변화를 감지하며, 불완전 사용량을 미측정으로 기록.
- 재사용·갱신·Full의 mock 관찰과 두 블로그 자료의 근거 메모·계산 검증 범위 정리. 근거 선택4회 실제 호출은 입력 차이가 없는 사전 점검 후 미실행.

## 효율 실측 준비 (2026-09-14)

- 입력 패킷만 바꾸는 8회(축소 탐색 4회) 사전 계획과 실행 도구를 추가했다. 기본 동작은 계획 출력이며 실제 모델 호출은 명시적 예산 지정이 필요하다.
- 실행 설정·고정 입력·코드 결속, 실패와 미측정 사용량 보존, 재실행 방지 및 블라인드 검토 자료 생성을 준비했다. 이 변경은 실제 절감률이나 품질 향상을 입증한 결과가 아니다.

## Unreleased
- [입력 효율과 조사 갱신](docs/EFFICIENCY.md): 준비 입력 진단, 선택 입력 패킷·주장별 근거 coverage, 정확 조건 분석 캐시, facts 단일 초안 경로, 변경분 분석, 근거/변경 비교표와 원문 결속 계산 검산을 추가했다. 실행 변경은 선택 기능이며 실제 토큰 절감률·품질 우위는 미측정이다.
- 날짜의 명백한 병렬 표현에만 생략 연도를 보충하고, 부호가 반대인 값은 별도 의미 검토 신호로 구분한다. 한국어 수량 단위 곳/개소·개·대·회·종을 구분하며 [검증 범위](docs/VERIFICATION-BOUNDARIES.md)를 명시했다. 푸시 후 GitHub 커밋 댓글에 수정·검증 내역을 남기는 유지보수 규칙을 추가했다.
- 내부 후속 개선: `status` 비용은 실행에 저장된 단가로 추정하고 구형 기록의 현재 단가 대체를 명시한다. 정책 비교는 미검증 품질과 사용량 누락을 미확정으로 보존한다. 한국어 날짜 범위의 숫자 조각 오경고를 줄이되 연도 생략·잘못된 날짜는 검토 대상으로 남기고, 전력(W/kW)과 에너지(Wh/kWh)를 구분한다. 실제 정확도·토큰 절감률 재실측은 하지 않았다.
- 승인된 고정 합성 입력 실측 4회 완료: 808,255토큰, 실패·재시도·미측정 0회. 역할별 배정은 Astra 대비 총 토큰이 6.3% 늘어 절감 목표를 달성하지 못했다. 기본값을 유지하며 [판정 범위와 결과](docs/PILOT-20260914.md)를 기록했다.
- 남은 작업 Goal: 선택적 세부 의미 인용 계약을 같은 검사 호출에 연결하고 발췌·원문 이중 결속과 스냅샷별 원장 연결을 추가했다. 기본 OFF이며 실제 의미 정확도는 미검증이다.
- `--total-budget` 입력+출력 중단·예약·미측정 중단, `--format` 사실/비교/분석 형식, 독립 판정과 엄격 비교를 받는 benchmark 평가 CLI를 추가했다. [후속 범위와 실측 계획](docs/REMAINING-GOAL.md)을 참고한다.
- Phase 8–13 로컬 기반: 정답 분리 고정 입력 replay·엄격한 구성 비교·품질 통과 보고서당 전체 토큰 평가, 문장/출처/발췌 해시 원장, 날짜·단위·표 문맥 보존, 선택적 변경 인용 재검사, vault 우선 gap 순위, 호출 예약·총 시도 상한·실험 economy 역할 배정, 호출 없는 review.md를 추가했다. [완료 범위와 남은 작업](docs/TOKEN-FIRST-PHASES.md)을 구분하며 실제 품질·절감률과 원본 우위는 미측정이다.
- 재개 호출의 코드·프롬프트 변경을 차단하고 유효 예산 설정 및 호출별 구성 해시를 남긴다. 오래된 인용 판정은 최종 통과 근거로 인정하지 않는다.
- Phase 2–7 최종 로컬 회귀 166개와 격리 wheel mock 실행·재개를 통과했다. Astra 검수 지적을 수정하고 관련 회귀를 추가했다.
- Phase 2–7 구현 범위를 문서화했다: 안전한 source wrapping과 정확한 private-host allowlist, `quality.json`과 검토 필요 시 CLI exit 3, 기본 OFF인 Full gap 보충(최대 2 gaps/3 sources)과 immutable vault reuse, 오프라인 evaluator, wheel package resource 기반 `install-skill`을 포함한다. 실제 모델 benchmark·외부 설치 피드백·릴리스는 아직 보류다.
- Windows 3.12 CI와 wheel smoke 단계를 추가했다. 구현 커밋 `346a82d`의 [CI](https://github.com/choisam4u-creator/hyperresearch-codex/actions/runs/34766135191)에서 Linux 3.11–3.13과 Windows 3.12가 모두 통과했다. Windows는 POSIX fixture 4개를 제외한 회귀·설치·mock 실행/재개·wheel 범위이며 실제 Codex 리서치는 미검증이다.
- 2026-09-14 Phase 1 후속 검증: 전체 회귀 112개 통과, 임시 wheel 설치·mock 실행·재개 확인. 이전 96개 기록은 앞선 구현 시점이다.
- 출처 노트를 영구 ID 기반 불변 스냅샷으로 저장해 실행 간 S번호·제목 충돌을 방지한다. 실행별 인용 별칭은 유지하고 구형 노트는 다시 쓰지 않는다.
- 게시일·수정일과 근거 메타를 노트와 모델 입력까지 전달한다. 구형 노트의 빠진 날짜는 해당 실행의 출처 메타로 보충한다.
- 실행 ID의 상위 경로·절대 경로·외부 symlink를 공통 경계에서 거부한다. 원본 비교표의 예산·재개·최종 검증 설명을 정정하고 후속 페이즈 계획을 추가했다.
- `doctor`에 검증된 Codex CLI 버전과의 불일치 경고, 버전·로그인 조회의 3초 제한, 실행 오류 진단을 추가했다. 버전 차이는 경고이며 조회 실패·로그인 미확인은 종료코드 1로 표시한다.
- 실패·재시도의 측정 가능한 사용량을 보존하고 미측정 호출을 비용 추정에서 구분한다. 시도별 로그를 덮어쓰지 않으며 구형 장부 backfill의 중복 방지를 검증한다.
- 양수 예산 입력과 호출·재시도 직전 검사를 추가했다. 진행 중·병렬 호출의 초과 가능성은 남는다. 동일 실행 잠금과 비평별 체크포인트로 중복 실행·완료된 비평 재호출을 줄인다. 이전 POSIX 전용 잠금은 이번 Phase 7에서 Windows msvcrt 지원으로 확장했다.
- HTML 본문 추출·인코딩·부분 다운로드·수집 오류 처리를 보완하고 게시일과 수정일 근거를 분리했다.
- 문서 전체의 표·목록까지 인용 표본을 분산하고, 다듬기 전 스냅샷 기준으로 미지지·미반환·표본 밖 범위를 표시한다. 다국어 합성 회귀 자료를 추가했다.
- 검색 오류 종류를 보존하고 명시적 SearXNG 주소가 있는 경우에만 빈 후보의 보조 검색을 제공한다. 기본 OFF이며 `--no-search`는 학술 검색도 막는다.
- CI에서 전체 테스트를 탐색하고 wheel 프롬프트 포함·비공개 폴더 제외·격리 설치를 검사하도록 준비했다. 실제 리서치 모델 호환성은 mock 검증에 포함하지 않는다.
- 앞선 유지보수 시점 로컬 회귀 96개 통과. macOS 임시 환경에서 최종 wheel 설치·저장소 밖 mock Light 완주·추가 호출 없는 재개를 확인했다. 원격 CI·Windows 결과와 구분한다.

## 0.3.1 - 2026-09-13
- Cite-check reads each cited note selected by the sentences that cite *that* source, not by all sample sentences at once (a Korean-vs-English mismatch left a 93-char note and produced false "unsupported" verdicts in the variance run). Verified with one more real run of the same question: unsupported 4/5 → 1/5, the English Google notes now reach the checker at 4–6k chars.
- Paragraph selection tokenizes Latin and Hangul runs separately ("Google은" now matches "Google") and, when nothing overlaps, fills the cap in document order instead of returning only the title.
- URL normalization maps developers.google.cn to developers.google.com and drops `hl=` on Google docs (a German translation had been fetched as a source).
- Test plan results for the four Light lean runs recorded in docs/TEST-PLAN.md.
- Failure paths are readable stops, not tracebacks: login expired → `state.json` `auth_required` with a `codex login` hint; codex binary missing → `codex_missing`; usage limit, auth and missing binary no longer retry or fall through to the next search provider (`HardStop`); a missing `--urls` file, an unknown `resume` id, and malformed URLs (`https://[::1`) are skipped or reported instead of crashing; a step that fails twice records `failed`.
- Timeout is enforced with the remaining time, not in 30-second heartbeat steps.
- Examples and a picture: `examples/report-en-light-lean.md` and `examples/report-ko-light-lean.md` are unedited real reports; `scripts/render-log-svg.py` turns a run log into the animated terminal SVG shown in the README (no external tools).
- Packaging for GitHub: author `samchoi`, project URLs, issue/PR templates, CI installs the package and runs the 28 mock tests on Python 3.11–3.13, comparison table and credits in both READMEs.
- 7 failure-path tests (network down, bad URLs, missing file, all search providers failing, usage limit mid-run then resume, auth error in scout, and a fake `codex` executable exercising the real subprocess path for ok/limit/auth/garbage/timeout/missing).

## 0.3.0 - 2026-09-13
- Token diet: per-step inputs. Analyst sees all notes; drafts see only sources the analyst actually cited; critics/patcher see a claims digest + 2,500-char excerpts; synthesis sees drafts + interim + digest only; cite-check sees only the cited notes; polish sees the report only.
- Live progress on stderr (`[hpr HH:MM:SS] step …`), per-run `state.json` (current step, pid, running cost) and `--quiet`.
- `--budget N` stops before the next step once cumulative input tokens exceed N; `resume --budget` continues. `status` shows an upper-bound USD estimate (configurable prices).
- `--dry-run` prints steps, expected calls and rough cost without running.
- Accuracy: truncated notes are flagged to the model; recommendation sentences are marked "(판단)" and skipped by cite-check; scout is told to stay on-topic and capped at N searches; Last-Modified header as a published-date fallback (marked with *); domain-skew warning when one domain exceeds 60 % of sources; provenance table shows which sources were actually cited.
- Prompts ask the model to read all files in one command (fewer turns → fewer re-sent tokens).
- Heartbeat every 30 s during a model call (elapsed, tool usage) and `[k/N]` step tags; final header line printed at the end.
- Relevance-based note selection (`hprc/text_select.py`): when a note exceeds its cap, keep the intro plus the paragraphs most related to the question/draft/findings instead of the head.
- `pip install .` installs the `hpr` command (CLI moved into `hprc/cli.py`; `hpr.py` is a thin wrapper); `HPR_HOME` selects the workspace; `hpr doctor` shows Codex login state.
- English README is now the default (`README.md`), Korean in `README.ko.md`; 60-second start, live-output sample, how-it-works diagram, troubleshooting table.
- `--lang ko|en`: full English prompt set (14 files) with language-aware sections, markers and lint; the language is fixed in the run manifest.
- `--preset lean` for subscription accounts (2 critics, 2 drafts, smaller caps); per-tier default budgets (light 1.2 M, full 3.5 M input tokens).
- Usage ledger `research/usage-ledger.jsonl` (every call) with `hpr usage` (per day / per run) and `--backfill` for older runs.
- Usage-limit detection: a Codex call that fails with a usage/rate-limit message stops the run without burning the retry, writes `state.json` (`usage_limit`, reset hint) and tells you how to resume; `run`/`resume --at 'HH:MM'` waits for the reset. `scripts/run-test-plan.sh` runs the pre-release test plan with lean presets and budgets.
- `install-skill --yes` copies the Codex skill; mock backend now reports approximate tokens so budget logic is testable (15 tests).

## 0.2.0 - 2026-09-13
- Full tier: depth loci → parallel investigators → 3 angle drafts → synthesis → 4 critics → patch → cite-check → polish.
- Codex scout search (`codex --search`), DuckDuckGo query variants, arXiv/OpenAlex (`--scholar`).
- Published-date and canonical-URL extraction; source independence clustering; provenance table in final report.
- Token accounting from `--json` events; `--ignore-user-config` default (measured 119,520 → 18,781 input tokens per call).
- Read-only vault MCP server (stdio, 6 tools).

## 0.1.0 - 2026-09-13
- Light tier MVP: search → fetch → analyst → writer → 3 critics → patch → cite-check → lint. Mock backend tests.

## 2026-09-14 후속 1–7

- 알려진 형식 오지적과 중복 비평을 줄이고 Light 비평 통합을 선택 기능으로 추가.
- 원자 주장 범위, 블라인드 검토 자료와 전체 주장 수동 판정 경계, 현실형 합성 입력 6건 추가.
- 허용한 정책만 바꾼 비교 검증과 실행별 단계 비용·중단 이유 표시 추가.
- 실제 정확도 및 토큰 절감률은 후속 통제 실험 결과와 구분.

## 2026-09-14 정책 실측 후속

- 승인된 정책 실측 6회 결과·비용·블라인드 모델 검토 한계 공개.
- 인용 뒤 판단 표식과 같은 줄 후속 사실 보존, 여러 공백 분리 회귀 수정.
- 통합 비평 일괄 파일 읽기, 세부 주장 범위 안내와 누락 사유 표시 보완. 수정 후 실제 절감률은 미측정.
