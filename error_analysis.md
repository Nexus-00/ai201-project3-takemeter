# Error Analysis: Fine-tuned DistilBERT vs. Zero-shot Llama

## Setup

| Model | What it is | What it sees |
|---|---|---|
| **Zero-shot baseline ("Llama")** | `meta-llama/llama-3.3-70b-instruct` (~70B params), run via the **Groq** API at temperature 0 | A prompt with a plain-language **definition of each label** plus **one full worked example per class**, and the **entire post text** |
| **Fine-tuned model** | `distilbert-base-uncased` (~66M params), fine-tuned on ~140 examples | Only what it learned from the small training set; input is tokenized with `max_length=256` |

Result on the 30-example test set: baseline **0.800**, fine-tuned **0.767**, a regression of **0.033**. Fine-tuning did not help, and the analysis below explains why.

The decisive structural gap: the three labels are separated by the author's **intent and scope** (a verdict on one film, a broader thesis, or a close reading of one film), not by vocabulary. Llama is handed those definitions and reasons over the whole text. DistilBERT, with no definitions and only ~140 examples, falls back on **surface lexical and tonal cues**. In this run that bias points one direction: the model **over-predicts `analysis`**, pulling in any post that contains close-reading or craft detail.

> Note: the truncated excerpts below are for display only. The explanations concern what the model could infer from the language, not a claim that it never received the full post.

This run's seven errors: `review` to `analysis` (3), `essay` to `analysis` (2), `essay` to `review` (1), `analysis` to `review` (1). Five of the seven land in `analysis`.

---

## Per-prediction explanations

### #1: Happy Gilmore 2 (True `essay`, Predicted `review`, conf 0.91)
> "Happy Gilmore 2 is (in my opinion) not a good movie, but I'm not here to write a review… with a little critical examination, the sequel is incredibly strange…"

- **Surface trap:** the post opens with an explicit quality verdict ("not a good movie") and the literal word "review," so DistilBERT fires `review` at 0.91.
- **What it missed:** the post immediately *negates* the review framing ("I'm not here to write a review") and develops a thesis about Adam Sandler and populism. Catching the label requires handling the negation and the broader scope, which is exactly what a keyword-leaning model fails at. Llama is told `essay` means "a broader thesis… a director's career, or a concept," so the populism argument reads correctly.

### #2: Weapons (True `review`, Predicted `analysis`, conf 0.93)
> "For the first 15 minutes, I was completely sold… I loved the imagery of the children running in the night… From there, I was consistently disappointed with every step that the writing took…"

- **Surface trap (the highest-confidence miss):** the post walks scene by scene through imagery, structure, and writing choices, which is the vocabulary of close reading, so DistilBERT calls it `analysis` at 0.93.
- **What it missed:** all that detail is marshaled toward an overall verdict ("a complete waste of a great concept"). The post is a `review`; the craft detail serves the judgment. The model cannot tell "detailed critique in service of a verdict" from "fundamentally an analysis."

### #3: Joker (True `review`, Predicted `analysis`, conf 0.88)
> "I believe the movie undermines its very aggressive and shocking imagery by not going the full mile with its commentary…"

- **Surface trap:** the dissecting, commentary-focused phrasing ("undermines… commentary") reads as analysis, so the model predicts `analysis` at 0.88.
- **What it missed:** the bottom line is an evaluative judgment, the film fails to deliver on its provocation. That makes it a `review`. The analytical tone is the wrapper, not the purpose.

### #4: Arrival (True `review`, Predicted `analysis`, conf 0.71)
> "I know Arrival is in a lot of film discussion circles but I just wanted to post my thoughts after rewatching for a 2nd time. First and foremost Arrival strives at providing a riveting, complex and unconventional story…"

- **Surface trap:** the post backs its praise with detailed discussion of the film's story and adaptation, and that close, descriptive register tips the model to `analysis`.
- **What it missed:** the framing ("post my thoughts after rewatching") and the overall appreciation ("exceptional… one of my favourites of the decade") make it a `review`. Detailed enthusiasm is still a verdict, not an interpretation.

### #5: "A film's plot is not its story" (True `essay`, Predicted `analysis`, conf 0.60)
> "…a genre of film criticism and observation that centers around things that nobody normally would have noticed…"

- **Surface trap:** the post is *about* the practice of close-reading films, so it is saturated with analysis-domain vocabulary, and the model predicts `analysis`.
- **What it missed:** it never analyzes one film; it argues a general thesis about a *genre of criticism*, which is `essay`. DistilBERT cannot separate "doing analysis of a film" from "writing about the act of analysis," because both use the same words. Llama's "not confined to a single film" clause resolves it.

---

## Two errors in brief

- **#6: Barbie / Broey Deschanel** (True `essay`, Pred `analysis`, 0.49): the post discusses a video essay and argues a thesis about consumerism and commodified feminism. The critical-theory vocabulary reads as analysis, and the low 0.49 confidence shows the model was unsure. Its purpose is a broad argument, so it is an `essay`.
- **#7: The Little Girl Who Lives Down the Lane** (True `analysis`, Pred `review`, 0.48): a reading of how Foster's character is framed and sexualized in 1970s cinema. The "Just watched…" opening reads like a personal reaction, so the model barely (0.48) lands on `review`. This is the only error that points toward `review` in this run.

---

## Overarching reasons DistilBERT lost to Llama

1. **No definitions, only ~140 noisy examples.** Llama is *told* what each label means and given an example each. DistilBERT must induce three fuzzy, overlapping boundaries from a tiny sample and ends up learning lexical shortcuts, here "close-reading or craft vocabulary means analysis."
2. **The task needs whole-text intent reasoning, which favors the 70B model.** Separating review/essay/analysis depends on the author's purpose and scope, which a large model with the full text and in-context guidance handles well and a small surface-feature classifier does not.
3. **Literal keyword and negation traps.** The Happy Gilmore post contains "not a good movie" and "review," including a negation of being a review, which misleads a feature-driven model but not one that reads in context.
4. **An over-prediction bias toward `analysis`.** Because reviews and essays on /r/TrueFilm routinely include scene-level detail, the "looks analytical" cue fires constantly, so five of seven errors land in `analysis`. (In an earlier fine-tuning run the same fragility expressed itself as over-predicting `review`. The direction of the bias is unstable across runs even though accuracy holds at 0.767, which is a hallmark of an under-trained model on a tiny dataset.)
5. **Fuzzy labels cap the ceiling.** Several of these posts were borderline even for a human annotator, so DistilBERT's confident alternative is often a defensible second choice rather than a nonsense error. With only ~140 training rows, label noise bounds performance as much as the architecture does.
6. **Secondary factor, the 256-token cap.** DistilBERT's tokenizer truncates each post to 256 tokens, so a thesis statement or final verdict that appears late in a long post is invisible to it, whereas Llama reads the whole thing.

**Takeaway:** the regression is expected, not a bug. On a small, subjectively-labeled, intent-based task, a 70B model with definitions and full context beats a 66M model that can only learn surface correlations. Fine-tuning DistilBERT would likely surpass the baseline only with substantially more, and more consistently labeled, training data.
