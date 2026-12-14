# DATA 607 Final Project: Handoff #3

**As of:** Sun 12/13, 2:25pm ET · **Due:** TODAY (Sun 12/13)
**File:** `Final Project.qmd` in `C:\Users\Nick\Documents\CUNY\DATA 607\New folder\DATA607\Final Project\` (subfolders `data/` and `data_clean/`)
**Status checked against the saved file on disk at 2:22pm.**

---

## 1. Project at a glance

- **Course:** DATA 607 (CUNY SPS MS Data Science). Solo final project in R/Quarto. It must reproduce from the GitHub repo and be published on RPubs.
- **Presentation:** 10 minutes or less.
- **Data:** FLORES-200 parallel sentences (dev split, 997 sentences), downloaded from the original Meta URL.
- **Languages (10):** English, Spanish, French, Swedish, Finnish, Russian, Arabic, Hindi, Japanese, Chinese.
- **Thesis:** "Which language is most efficient?" depends on the unit you count: words vs. characters vs. tokens.
- **Tokenizer:** XLM-RoBERTa (`xlm-roberta-base`) via the `tok` R package.

## 2. How to help Nick (tutoring style)

- **Mentor mode** for analysis and data code: give crumbs and hints, not full code. Nick asks for "hint" / "bigger hint" / "show me" to get more. Always explain the *why*.
- **Exception:** for ggplot/visualization code, give finished plot code with a brief explanation of each design choice.
- He prefers **inline code over new helper functions** this late, to keep the document's format consistent.
- **Don't edit his files directly.** He writes the code. Read the .qmd for context only.
- **Current priority (his words):** finish the *content* first. Review wording and prose later.

---

## 3. Done (in the .qmd)

1. **Download** of FLORES-200 from the Meta URL (`if (!dir.exists())`, `mode = "wb"`, `timeout = 600`).
2. **`read_flores()`** function, 10-language long stack (`flores`), backup CSV in `data_clean/flores_10lang_dev.csv`.
3. **`flores_counts`**: `n_words` (`str_count("\\S+")`), `n_chars` (whitespace removed), languages renamed to readable names with `case_match()`.
4. **`char_ratios`** (self-join on `sentence_id`) and **`char_ratios_summary`** (median/mean/Q25/Q75 per lang_a × lang_b).
5. **Character heatmap**: `geom_tile` + `geom_text`, `scale_fill_gradient2` (blue `#2166AC` / white / red `#B2182B`), `midpoint = 1`, `transform = "log"`, `limits = c(1/4, 4)`, `oob = squish`, axes ordered by `lang_order` (median char ratio vs. English). Reading rule: **row ÷ column**.
6. **Tokens**: `tokenizer <- tok::tokenizer$from_pretrained("xlm-roberta-base")`. `count_tokens()` uses `$encode(x, add_special_tokens = FALSE)` → `length($ids)`. Applied with `map_int(text, count_tokens)` → `flores_counts_tokens`.
7. **"Quick glimpse" plot** (tokens vs. characters, colored by language). **Labels now fixed** ("Token to Character: Quick glimpse", x = Characters, y = Tokens).
8. **Token-tax scatter (Plot B)**: each language's tokens vs. English tokens per sentence, faceted, dashed y = x line, red lm line, panels sorted by median tax with the median in the title. Nick's reading: Hindi and French pay the most; Chinese, Swedish and Japanese are cheapest.
9. **`char_tokens_ratios`** (per sentence: `char_ratio`, `token_ratio`) → **`char_tokens_ratios_summary`**, pivoted long with `pivot_longer(names_to = c("metric", ".value"), names_sep = "_")`.
10. **Side-by-side heatmap** (`facet_wrap(~ metric)`, shared `lang_order` and scale). Title: "Change the unit, change the answer." Candidate conclusion graphic.
11. **Sorted token heatmap** ordered by `token_order`. Title: "How many tokens does it take to say the same thing?"
12. **Words dropped from the ratio pipeline**, with a justification sentence added: "Going forward, we will be looking only at characters and tokens…"
13. **`install.packages("tok")`** moved out of the code chunks into a text instruction near the top.
14. **"Hindu" → "Hindi"** fixed.
15. **`.groups = "drop"`** added to *one* `summarise()` (the avg_words/chars/tokens table).

---

## 4. IN PROGRESS: Statistical test

**Question it answers:** for each language, does its ratio to English *shift* depending on whether you count characters or tokens? (This tests the thesis directly. "Is each language different from English" isn't interesting, since with about 1,000 sentences everything comes out significant.)

**Method (Nick understands and has working code):**
1. Use the **per-sentence** table `char_tokens_ratios`, not the summary.
2. Filter to `lang_b == "English"` and `lang_a != "English"`.
3. Per row: `log_char_ratio = log(char_ratio)`, `log_token_ratio = log(token_ratio)`, `log_ratio_diff = log_char_ratio - log_token_ratio`. Logs make ratios symmetric (2× and 0.5× are equally far from 0).
4. `group_by(lang_a)` → `summarise()` with `median_diff = median(log_ratio_diff)` and `p_val = wilcox.test(log_ratio_diff)$p.value`.
5. **Wilcoxon signed-rank test** (explained to Nick): it ranks the absolute differences, then compares the rank sums of the positive and negative differences. It tests whether the median difference is 0. It was chosen over a t-test because the ratios are skewed and ranks limit how much outlier sentences can matter. That's consistent with reporting medians throughout.

**Nick's working code (from chat, 2:15pm):**
```r
char_tokens_stat <- char_tokens_ratios |>
  filter(lang_b == "English") |>
  filter(lang_a != "English") |>
  mutate(
    log_char_ratio = log(char_ratio),
    log_token_ratio = log(token_ratio),
    log_ratio_diff = log_char_ratio - log_token_ratio
  ) |>
  group_by(lang_a) |>
  summarise(
    median_diff = median(log_ratio_diff),
    p_val = wilcox.test(log_ratio_diff)$p.value
  )
```

> ⚠️ **The saved .qmd does NOT have this version yet.** On disk, the last chunk only computes `median_diff` (no `p_val`, not assigned to `char_tokens_stat`), and there are stray `test <- char_tokens_ratios` lines. Paste the working version in, remove the `test <-` lines, and **save**.

**Next steps for the stats test:**
- [ ] Add `mutate(p_adj = p.adjust(p_val, method = "holm"))` **after** `summarise()`. It needs all 9 p-values at once. Explained: 9 tests at α = 0.05 → 1 − 0.95⁹ ≈ 37% chance of at least one false positive. Holm keeps the family-wise error at 5% and is less strict than Bonferroni (0.05/9 ≈ 0.0056).
- [ ] **Cutoff: 0.05 on the Holm-adjusted p-values.** State it in prose *before* showing results.
- [ ] Make tiny p-values readable (`signif()` / `format.pval()`), and write "p < 0.001" in prose.
- [ ] **Effect size:** `exp(median_diff)` turns log units back into a "×" factor you can say out loud (crumb given: "what undoes `log()`?"; Nick hasn't done it yet). This is a rough reading, since a median of differences isn't exactly a ratio of medians.
- [ ] Interpret: **positive** median_diff = the language looks more expensive in characters than in tokens, compared with English; **negative** = the opposite. Call out any language with adjusted p > 0.05 or a median_diff near 0. Those are the languages where the unit doesn't change the answer.
- [ ] Possible warning "cannot compute exact p-value with ties/zeroes": harmless. Optionally use `exact = FALSE`.
- [ ] Optional: a small results table or a plot of `exp(median_diff)` by language for the slides.

---

## 5. Open fixes (small, still visible in the saved file)

**Code / render**
- [ ] `.groups = "drop"` on the **other** `summarise()` calls (around lines 87, 100, 148, 324). Only one has it so far.
- [ ] Chunk options for figures: `#| fig-width` / `#| fig-height`. None set yet. The faceted heatmap and Plot B especially need them.
- [ ] Line 13 tells the reader to run `install.packages("tok")` "in **Terminal**". It should be the R **Console** (RStudio's Terminal tab is a system shell, so R code won't run there).
- [ ] Set `n_words` to NA for Japanese/Chinese (optional, now that words are justified as dropped).

**Prose (deferred by Nick; do after the content is done)**
- [ ] Line 9: remove the Quarto template intro ("Quarto enables you to weave together…").
- [ ] Line 123: still says "mixing of words from Romance languages being untranslatable … on average." Fix: Chinese spaces come from **embedded Latin-script text** (names, numbers, acronyms), not untranslatable Romance words; also "on average" → "at the median."
- [ ] Line ~255 ("tokens distill meaning among languages as clearly as possible"): reframe as a **hypothesis that gets tested**, not a conclusion. Hint given: the XLM-R vocabulary keeps chunks that appear *frequently* in training text. Is frequent the same as meaningful?
- [ ] Line ~373 ("more effective at determining translation efficacy"): keep the hypothesis but define "effective." Smoother ≠ more accurate. **Tie it to the UDHR validation**, which is the actual test of whether the coefficients predict length on new text.
- [ ] Line ~307 ("biased towards the English language"): doesn't fit the result, since Chinese/Japanese came out *cheaper* than English. Explained to Nick: a low token count comes from (1) **symbol density** (one Chinese character ≈ one unit of meaning) and/or (2) **vocabulary coverage** (training data; Hindi's high cost is the better example). It doesn't mean Chinese is "better trained" than English. XLM-R was built to be multilingual; an English-centric tokenizer like GPT-2's would likely show the English bias he expected. Key nuance for the write-up: **the token tax reflects the tokenizer's training data and design, not the language itself.**
- [ ] Prediction vs. result: Nick never wrote a cross-language token prediction *before* the results. "fantastical" (line ~211) is only a test of the tokenizer, and line ~307's "I would've hypothesized…" is written after seeing results. Fix: frame it openly as "expected vs. observed," or add a prediction before the token chunk and note that it was written afterward. (His line 62 prediction for words/characters does come before its results.)
- [ ] Optional demo for prose or slides: encode one FLORES sentence in English, Chinese and Hindi, then **decode the ids one at a time** to show piece sizes per language.

**Open question**
- Why is Swedish ≈ English (~1.02×) on characters while Spanish/French are ~1.18×? Crumb given: how each language says "the house." Swedish puts the definite article on the end of the noun ("huset") and writes compounds as one word.

---

## 6. Remaining today (in order)

1. **Finish the stats test** (Section 4): Holm adjustment, readable p-values, `exp()` effect sizes, interpretation paragraph. **Save the file.**
2. **UDHR validation** (second data source): scrape a few languages of the Universal Declaration of Human Rights and test whether the FLORES coefficients hold at paragraph scale. Cut to 3–4 languages if scraping is messy. This is also the evidence for the line ~373 claim.
3. **Intro and conclusions prose.** Replace the template intro; conclusions built around "Change the unit, change the answer," the stats results, the UDHR check, and the tokenizer nuance.
4. **Prose cleanup** (Section 5 list).
5. **Fresh-clone render test**, then push to GitHub and publish to RPubs.
6. **Slides** (10 minutes or less).

---

## 7. Presentation "challenge" candidates

- The Hugging Face dataset was a dead loading script, so Nick traced it back to the original Meta URL.
- The word metric silently failed for Japanese/Chinese (no spaces).
- Chinese spaces come from embedded Latin-script text.
- A quoted string in `group_by()` collapsed everything into one group.
- Rust panic from `map_int(text, count_tokens(text))`: passed a call instead of a function.
- Unsaved .qmd: most of the code existed only in the RStudio session. (This is still a live risk: save often.)
- New: `summarise()` error "must be a vector, not a `<htest>` object." The fix was pulling `$p.value` out of the test result.

---

## 8. Note for the next session

If the next chat can't see Nick's folder, it needs the current `Final Project.qmd` attached too. **Save in RStudio first (Ctrl+S)**, then reconnect the folder or attach the file.
