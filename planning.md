# r/indieheads Reasoning Depth Classifier — Planning Document

## 1. Community: Why r/indieheads?

**Choice:** Reddit's r/indieheads (2M+ members) — the largest dedicated indie music discussion community.

**Why it's a good fit for this classification task:**

- **Natural reasoning spectrum**: The community spans from one-word reactions ("Eh") to multi-paragraph analytical essays. This variance within a single domain makes the three-label taxonomy meaningful and learnable.
- **Implicit quality signals**: r/indieheads explicitly positions itself against low-effort music spaces. Upvotes correlate with reasoning depth (not just hot takes), meaning community agreement on quality reasoning already exists — useful for validation.
- **Stable discourse norms**: Unlike general Reddit, indieheads has consistent expectations: members expect explanation, not just opinion. A comment with no support is recognizable as weak by the community standard. This makes the labels consistently applicable across different threads.
- **Diverse topics within scope**: Posts range across album reviews, production breakdowns, artist legacies, and discovery threads. This diversity ensures the model learns reasoning patterns that generalize, not topic-specific artifacts.
- **Real-world impact**: Music taste is deeply personal, but the community's core value is "explain why you feel that." A tool that identifies substantive comments could surface insights and reduce algorithmic amplification of hot takes.

---

## 2. Labels: Three Levels of Reasoning Depth

**Label 1: Reactive**
A statement of opinion, preference, or emotional reaction with no supporting reasoning, evidence, or explanation for why the poster feels that way.

Example 1: "This album is mid. Production is so boring."
- Opinion stated (album quality, production assessment) but no reasoning. Why is the production boring? What would improve it? Unexplained.

Example 2: "I don't get the hype. Not for me."
- Pure reaction. No claim about what specifically doesn't work, no engagement with why others might disagree.

---

**Label 2: Supported**
A claim paired with at least one specific reason, example, or observation that explains or justifies the claim. The reasoning is concrete but doesn't generalize beyond the immediate comment context.

Example 1: "The production here is underdeveloped — the drums and bass don't interact at all, they're just layered on top of each other. Compare that to [Artist] who builds coherent rhythm sections."
- Claim: production is underdeveloped. Support: specific technical observation (drums/bass separation) + concrete comparison point.

Example 2: "I love how the vocals are buried in the mix on this track. On first listen it's easy to miss the lyrics entirely, but once you catch them you hear how they tie the melody to the bass line."
- Claim: vocal placement works well. Support: specific effect (hard to hear first time) + specific payoff (ties melody to bass).

---

**Label 3: Analytical**
A comment that articulates a framework, principle, or pattern that could apply beyond the specific album/artist/track being discussed. The reasoning makes a general claim about how music, production, artistic choice, or listener reception *works* — not just why *this song* works.

Example 1: "There's a production philosophy at play here: the album treats silence and space as instruments. Each track seems to follow this rule: subtract until the song breaks, then add back the minimum needed to rebuild it. That's radically different from the maximal approach (which layers constantly) or the minimalist approach (which commits to sparse). This 'subtract-then-rebuild' cycle is rarer than people think, and it explains why albums that do it (Bon Iver, some Radiohead) create such an immediate sense of control."
- Framework: identifies a production philosophy, names it, contrasts it with other philosophies, makes a general claim about why it's effective and rare. The logic applies to any album that uses similar principles.

Example 2: "The genius of this songwriting is that it uses melodic repetition as a confidence signal to the listener. By bar 8 you've heard the main hook so many times you *believe* the artist knows exactly what they're doing, even if the production is rough. Once you've mentally committed to the song, roughness reads as 'intentional' instead of 'amateur.' This is why production polish matters less for catchy songs than for experimental ones — melody buys you trust."
- Framework: articulates a principle about how listener cognition works (repetition → confidence → reframing of imperfection). This is a general model, not a specific claim about one song.

---

## 3. Hard Edge Cases & Annotation Strategy

During annotation, you will encounter genuinely ambiguous posts. Here's how to handle them:

**Reactive ↔ Supported boundary:**
- **Ambiguous case**: "This production is so clean and tight, the drums especially."
  - Could be Reactive: just praise with no reasoning.
  - Could be Supported: "clean and tight" + "drums especially" *might* be the specific observations.
  - **Decision rule**: If the comment could be understood as explaining what worked (even if brief), code as Supported. If it's purely affirmation without identifying *what* worked, code as Reactive. When in doubt: look for a claim + a property of that claim. "Clean and tight drums" = claim (drums are well-produced) + specific detail (cleanliness and tightness). This qualifies as Supported if you read "clean" as the support; if it reads as just "good," it's Reactive.

**Supported ↔ Analytical boundary:**
- **Ambiguous case**: "The vocal layering here reminds me of Bon Iver — super ethereal and distant. It's a cool production choice that makes the voice feel less like a lead and more like another instrument."
  - Could be Supported: specific observation (vocal layering) + comparison (Bon Iver) + effect (voice as instrument).
  - Could be Analytical: identifies a principle (voice-as-instrument) that generalizes.
  - **Decision rule**: If the comment *names* a principle and implies it applies elsewhere, code as Analytical. If it's describing this song's choice without naming a transferable principle, code as Supported. In this case: "makes the voice less like a lead and more like another instrument" articulates a *principle* (voice role can vary on a spectrum). If they stopped at "Bon Iver does this too," it's Supported. Because they name what the principle *is*, it edges into Analytical.

**General guideline for edge cases:**
When unsure between two labels, ask: *Does this comment teach me a rule about how music/production/listening works, or just explain why this song works?* If rule → Analytical. If song-specific → Supported. If neither → Reactive.

**Log ambiguous posts:** Keep a separate "edge_cases.txt" while annotating. Note the post, your final label choice, and why it was hard. This helps you stay consistent and informs your evaluation metrics (you may have lower inter-rater agreement on boundary cases).

---

## 4. Data Collection Plan

**Method: PRAW (Python Reddit API Wrapper)**

Why PRAW over manual scraping:
- Returns comments with metadata (score, author, timestamp, parent post title) in minutes
- Easy to filter by subreddit, date range, comment length
- Pre-installed on Google Colab

**Collection steps:**
1. Use PRAW to pull ~400–500 comments from r/indieheads (last 3–6 months)
2. Filter out:
   - Comments shorter than 20 characters (too short to classify)
   - Comments from deleted/suspended users
   - Comments that are just links or low-effort responses
3. Shuffle and sample to 200 total
4. Annotate locally or in a spreadsheet; save as CSV with columns: `comment_text`, `label` (Reactive / Supported / Analytical)

**Target distribution (200 total):**
- Initial expectation: 50–70 Reactive, 80–100 Supported, 30–50 Analytical
  - Rationale: r/indieheads culture rewards reasoning, so Supported should be modal. Analytical requires articulating frameworks, so it's rarer. Reactive exists but is less upvoted historically.
- If after 200 examples one label is severely underrepresented (<20 examples):
  - Option A: Accept it. The model will still learn, but with lower confidence on that label.
  - Option B: Do a second collection pass targeting underrepresented label (search threads for keywords likely to surface analytical comments: "framework," "explains," "principle," etc.).
  - For this proof-of-concept, Option A (accept imbalance) is fine; note it in your results.

**Alternative: Manual scraping** (if PRAW setup feels too heavy)
- Open r/indieheads/top/?t=month, sort by top posts
- Copy/paste 200–250 comment bodies into a Google Sheet
- Manually filter and label
- Slower (~2–3 hours vs. 30 mins with PRAW) but simpler if you don't want to learn the API

---

## 5. Evaluation Metrics & Why They Matter

For a proof-of-concept classifier on a sensitive task (reasoning quality), accuracy alone is insufficient. You need metrics that reveal what the model is getting *wrong*.

**Primary metrics:**

1. **Accuracy (macro-averaged)**: Overall % correct across all labels.
   - Why: Baseline sanity check. If you're at 50% on 3 labels, you're below random guessing.
   - Acceptable range for PoC: 60–75% (with only 200 examples and potential class imbalance, perfect accuracy is unrealistic).

2. **Precision & Recall per label**:
   - Why: Reveals asymmetric failures. You care *especially* about Analytical precision and recall:
     - **Analytical Recall**: Of the true analytical posts, how many did the model catch? (Misses = users won't see good reasoning.)
     - **Analytical Precision**: Of posts the model labeled Analytical, how many were actually analytical? (False alarms = community sees mediocre posts flagged as insightful, damages trust.)
   - For this community tool, I recommend **optimizing for Analytical Recall** (catch good posts even if you mislabel some Supported ones as Analytical). Missing insight is worse than occasionally surfacing a borderline case.

3. **Confusion matrix** (visual):
   - Why: Shows which labels the model confuses most. If the model conflates Analytical and Supported, you'll see it here. This informs whether to relabel ambiguous training data or adjust your label definitions.
   - The starter Colab notebook generates this automatically.

4. **F1 score (per label)**:
   - Why: Balances precision and recall. High F1 on Analytical = the model is good at both finding analytical posts and not mislabeling other types.
   - Acceptable range for PoC: 0.55–0.70 on Analytical (with 200 examples, 0.70+ is strong).

**Why NOT to use accuracy alone:**
- If your data is 60% Supported, 30% Reactive, 10% Analytical, a naive classifier that labels everything "Supported" achieves 60% accuracy while learning nothing. Precision/recall per label reveals this fraud.
- Community trust depends on *not mislabeling* Analytical posts. Accuracy doesn't measure that; precision does.

**Additional evaluation (optional, but useful):**
- **Baseline comparison**: Run the same 200 examples through Groq's llama-3.3-70b-versatile (with a classification prompt) and compare F1 scores. If your fine-tuned DistilBERT beats the 70B baseline, you've learned something. If it doesn't, reconsider the approach (larger model, more training data, better prompting).

---

## 6. Definition of Success: What's "Good Enough" for Deployment?

**For a proof-of-concept integrating into a real system, success is:**

| Metric | Target | Why This Matters |
|--------|--------|------------------|
| **Analytical F1** | ≥ 0.60 | The core label. 0.60+ means you're catching most analytical posts and not drowning the feed in false positives. |
| **Analytical Recall** | ≥ 0.65 | With 200 examples, catching 2 out of 3 analytical posts is realistic and useful. Missing more than that means the tool isn't surfacing enough insight. |
| **Analytical Precision** | ≥ 0.55 | Can tolerate some false positives (Supported posts flagged as Analytical) to avoid missing the real thing. 55% precision means 1 in 2 flagged posts is correct — acceptable for a "might be insightful" ranking signal. |
| **Macro Accuracy** | ≥ 0.65 | Baseline reasonableness. Below 65% suggests the model is confused across the board. |
| **Baseline comparison** | DistilBERT F1 > Groq F1 (optional) | If fine-tuned DistilBERT outperforms the free Groq baseline, the custom approach is justified. If they're similar, Groq alone might be simpler for deployment. |

**Deployment scenario & tradeoffs:**

If you integrate this as a **ranking/filtering tool** (e.g., "sort comments by reasoning depth"):
- Recall matters more than precision. Better to show some borderline posts than hide good ones.
- **Success threshold**: Analytical Recall ≥ 0.65, F1 ≥ 0.55.
- **Acceptable error type**: False positives (Supported flagged as Analytical) are OK.

If you integrate as a **highlight/feature tool** (e.g., "badge this comment as 'insightful'"):
- Precision matters more than recall. Wrong badges damage credibility.
- **Success threshold**: Analytical Precision ≥ 0.70, F1 ≥ 0.60.
- **Acceptable error type**: False negatives (missing analytical posts) are OK; false positives are not.

**For this PoC, I recommend the ranking scenario** — lower precision requirement, emphasizes discovery. You can always retrain with more data or feedback later.

**When to call it "good enough":**
- Analytical F1 ≥ 0.55 and Recall ≥ 0.60: Deploy as a ranking/sorting feature. Understand it will catch ~60% of analytical posts and flag some borderline cases as analytical.
- Below those thresholds: Iterate — collect more data, revisit label definitions (especially Supported ↔ Analytical boundary), or try a larger base model.

**Red flags (do NOT deploy):**
- Analytical Recall < 0.45: You're missing most analytical posts. The tool adds no value.
- Macro accuracy < 0.60: The model is worse than sensible random guessing. Retrain.
- Confusion matrix shows Analytical is being conflated with Reactive (not Supported): Your label definitions need clarity.

---

## 7. AI Tool Plan: Three Places AI Helps in This Workflow

This project has no code to generate, so AI tools serve specific, verifiable purposes rather than driving implementation. Here's where they add value:

### 7.1 Label Stress-Testing (Before Annotation)

**Goal:** Verify your label definitions are tight enough to apply consistently before you annotate 200 examples.

**Method:**
1. Copy your three label definitions and the "Hard Edge Cases" section from this planning doc.
2. Feed them to Claude (web interface, API, or Code) with this prompt:
   ```
   I'm building a classifier for Reddit comments on music. My three labels are:
   [paste Reactive / Supported / Analytical definitions]
   
   Here are my edge case decision rules:
   [paste the three "Ambiguous case" sections]
   
   Generate 5–8 example comments that sit exactly at the boundary between two labels.
   For each, note which two labels it's ambiguous between and why it's hard to classify.
   I'll try to classify them myself using only my definitions — if I can't, my definitions need tightening.
   ```
3. Review Claude's generated posts:
   - Can you cleanly classify each one using your definitions?
   - If yes → definitions are solid; proceed to annotation.
   - If no → revise the decision rules now (before you annotate 200 examples).

**Why this matters:** 200 examples is a lot of time to spend annotating. Discovering mid-way through that "Supported" is ambiguous with "Analytical" 20% of the time is expensive. Stress-testing catches that now.

**Objective measure of success:** You read Claude's 5–8 generated posts and classify them all cleanly (no hesitation, no post-hoc rationalization).

---

### 7.2 Annotation Assistance (During Annotation)

**Decision point:** Will you pre-label examples using an LLM, then review + correct?

**Option A: Full manual annotation (Recommended for quality)**
- Annotate all 200 yourself without LLM assistance.
- Slower (7–10 hours vs. 3–4), but higher quality control.
- No disclosure overhead — all labels are yours.
- Best for: ensuring consistency and understanding edge cases deeply.

**Option B: LLM pre-labeling + review (Faster, less consistency)**
- Use Groq (free tier, llama-3.3-70b) or Claude to pre-label all 200.
- You review each pre-labeled example and correct if needed.
- Faster (3–4 hours), but higher chance of garbage-in-garbage-out.
- **Disclosure requirement:** In your final write-up, note which examples were pre-labeled vs. fully manual. Flag pre-labeled examples in your CSV with a `source` column (Manual / GroqPre-labeled / etc.).
- Best for: speed when you're confident the LLM will agree with your definitions.

**Recommendation:** Start with **Option A (full manual)** for this PoC. 200 examples is manageable in a week, and doing it manually means you truly understand the label boundaries — invaluable when analyzing failures later. If you find you're running out of time, switch to Option B for the last 50–100 and mark them clearly.

**If you choose Option B, use this pre-labeling prompt with Groq:**
```
Classify this Reddit comment about music into one of three categories:

REACTIVE: Opinion with no reasoning (e.g., "This album is bad" with no explanation).
SUPPORTED: Opinion + at least one specific reason or example (e.g., "The drums are weak because they don't interact with the bass").
ANALYTICAL: A framework or principle that generalizes beyond this comment (e.g., "This uses a subtract-then-rebuild production philosophy, which is rarer than maximal or minimalist approaches").

Comment: [INSERT COMMENT]

Respond with only the label name (REACTIVE, SUPPORTED, or ANALYTICAL) and a one-sentence confidence note.
```

---

### 7.3 Failure Analysis (After Model Evaluation)

**Goal:** Understand why your model got things wrong and whether it's fixable.

**Method:**
1. After running evaluation on Colab, download the `confusion_matrix.png` and wrong predictions (if the notebook exports them).
2. Feed your wrong predictions to Claude with this prompt:
   ```
   I built a classifier to categorize music comments by reasoning depth.
   
   My labels:
   [paste definitions]
   
   Here are examples where my model was wrong [paste 10–20 misclassified examples with true label and predicted label]:
   
   What patterns do you see? Does the model confuse certain label pairs? Are there topics or comment structures the model struggles with?
   ```
3. Claude will identify patterns (e.g., "The model flags all technical production talk as Analytical, even when it's not" or "Short comments are always labeled Reactive").
4. **Verify the patterns yourself** by checking the confusion matrix:
   - Does Analytical have high false positive rate from Supported? (Confirms the pattern.)
   - Does the model struggle with short comments? (Sample a few short comments in the wrong predictions row.)
5. Document findings:
   - Are these fixable (better labels, more training data) or fundamental (need a larger model)?
   - Does this change your success criteria?

**Objective measure:** You can point to specific rows in the confusion matrix that explain each pattern Claude identified.

---

### 7.4 Evaluation Plan Review: Are Your Success Criteria Objective?

**Checklist: Can you measure these at the end without ambiguity?**

| Criterion | Measurable? | How? |
|-----------|------------|------|
| Analytical F1 ≥ 0.55 | ✅ Yes | scikit-learn computes F1 from confusion matrix. No interpretation needed. |
| Analytical Recall ≥ 0.60 | ✅ Yes | Recall = TP / (TP + FN). The confusion matrix gives you all four numbers. |
| Macro Accuracy ≥ 0.65 | ✅ Yes | (TP + TN) / all examples. Unambiguous. |
| Analytical Precision ≥ 0.55 | ✅ Yes | Precision = TP / (TP + FP). The confusion matrix tells you this exactly. |
| Model beats Groq baseline | ✅ Yes | Run Groq on same 200 examples, compare F1 scores. Numbers don't lie. |

**Clarity check on the decision logic:**
- ✅ If Analytical F1 ≥ 0.55 AND Recall ≥ 0.60 → Deploy as ranking tool (success).
- ✅ If Analytical F1 < 0.55 OR Recall < 0.60 → Iterate or reject (failure).
- ✅ If Macro Accuracy < 0.60 → Model is broken, retrain.
- ✅ If confusion matrix shows Analytical ↔ Reactive confusion → Label definitions unclear, revise.

**What to do at the end:**
1. Run evaluation, capture the confusion matrix.
2. Check each criterion against its threshold.
3. Write a one-sentence decision: "Success — this model meets criteria for ranking deployment" or "Needs iteration — Analytical recall is 0.52, below 0.60 threshold."
4. No subjective judgment needed. Just numbers.

---

## Implementation Timeline (Estimate)

- **Data collection (PRAW)**: 30 mins setup + collection
- **Annotation** (200 comments, ~2–3 mins each with edge case deliberation): 7–10 hours (spread across days to avoid annotation drift)
- **Colab fine-tuning**: 10–20 mins (T4 GPU is fast for 200 examples)
- **Evaluation & iteration**: 1–2 hours (review confusion matrix, decide if label definitions need refinement)
- **Total**: ~1–2 weeks at a comfortable pace

---

## Key Decisions Documented Here

1. **Three labels chosen** (Reactive / Supported / Analytical) with decision rule for edge cases.
2. **200 total examples** with expected distribution (imbalance is acceptable for PoC).
3. **PRAW for data collection** (recommended) or manual scraping (backup).
4. **Recall-optimized metrics** (Analytical Recall ≥ 0.65, F1 ≥ 0.55) for ranking-style deployment.
5. **Baseline comparison with Groq LLM** to validate the fine-tuning approach.
6. **Tool stack**: DistilBERT fine-tuned on Colab GPU, Groq baseline, scikit-learn metrics.

---

## Next Steps

1. Finalize label definitions by reading 10 example comments (verify they fit the taxonomy).
2. Set up PRAW and run the collection script.
3. Annotate all 200 examples, logging edge cases as you go.
4. Upload CSV to Colab, run the training loop and evaluation.
5. Document results and note any surprising patterns in the confusion matrix.
