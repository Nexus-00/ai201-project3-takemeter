# Summary

Task: classify /r/TrueFilm posts into `review`, `essay`, or `analysis`. Two approaches were compared on the same 30-example held-out test set.

| Model | Accuracy |
|---|---|
| Zero-shot baseline (`meta-llama/llama-3.3-70b-instruct`) | **0.800** |
| Fine-tuned `distilbert-base-uncased` | **0.767** |

Fine-tuning *regressed* by 0.033. On a small (~140 training rows), subjectively-labeled, intent-based task, a 70B instruction-tuned model given label definitions and the full post still edges out a 66M model that can only learn surface correlations.

**Per-class metrics**

| | Baseline P / R / F1 | Fine-tuned P / R / F1 | support |
|---|---|---|---|
| review | 0.75 / 1.00 / 0.86 | 0.75 / 0.67 / 0.71 | 9 |
| essay | 0.86 / 0.60 / 0.71 | 1.00 / 0.70 / 0.82 | 10 |
| analysis | 0.82 / 0.82 / 0.82 | 0.67 / 0.91 / 0.77 | 11 |
| **accuracy** | **0.80** | **0.77** | 30 |
| macro avg | 0.81 / 0.81 / 0.79 | 0.81 / 0.76 / 0.77 | 30 |
| weighted avg | 0.81 / 0.80 / 0.79 | 0.80 / 0.77 / 0.77 | 30 |

**Confusion matrix (fine-tuned model, test set).** Rows = true label, columns = predicted.

| True ＼ Predicted | review | essay | analysis | Total |
|---|:---:|:---:|:---:|:---:|
| **review** | 6 | 0 | 3 | 9 |
| **essay** | 1 | 7 | 2 | 10 |
| **analysis** | 1 | 0 | 10 | 11 |
| **Total** | 8 | 7 | 15 | 30 |

Three specific misses with full reasoning are in [`error_analysis.md`](error_analysis.md): Happy Gilmore 2 (essay→review, conf 0.91, the post literally says "not here to write a review"), the Joker commentary post (review→analysis, conf 0.88, its analytical phrasing masks an evaluative verdict), and "A film's plot is not its story" (essay→analysis, conf 0.60, the post is *about* film criticism so it is saturated with analysis vocabulary).

# Community

I chose **/r/TrueFilm** because it is a community of people who discuss film, video essays, and other long-form professional content. It is a good fit for a text-classification task: the posts are opinions written by many different people from different backgrounds, and because the subreddit is not centered on a single film or franchise, it yields a diverse mix of fact- and opinion-based writing that makes labeling and fine-tuning genuinely interesting. The distinct writing modes on the sub (rating a film, arguing a broad point, reading a film closely) map naturally onto separate labels.

# Label Taxonomy

Three labels, each shown with two real (excerpted) examples from the dataset.

**`review`**: the author gives feedback after consuming the work, an overall verdict on its quality that may mix fact and opinion.
- *Ex 1 (Oppenheimer):* "I liked it the first time, but this time it exuded such emptiness, induced such boredom… The writing was filled with corny one-liners and truisms, the performances were decent but nothing special."
- *Ex 2 (Saltburn):* "So I just watched Saltburn on Amazon Prime and I have to say I am extremely disappointed. So let's start with the few positives, I thought the performances were from OK to great…"

**`essay`**: a broader thesis not confined to a single film, such as a trend, the industry, criticism, a director's career, or a concept.
- *Ex 1 (Netflix budgets):* "I've been watching some netflix originals lately… Then I come to find out these movies cost as much as some of the Avengers movies… Why do they offer less than what you would see from a typical hollywood movie around the same budget?"
- *Ex 2 (Animation isn't a genre):* "Animation as a subject has been looked down upon since it's conception… deemed a 'lower form of entertainment'… There are countless cases of animated works being a lot more profound than their live-action counterparts."

**`analysis`**: a detailed, closer reading of one work that interprets the meaning the author intended to convey.
- *Ex 1 (Shutter Island):* "I watched Shutter Island again recently and found myself looking past the plot twist to focus entirely on the craft… how Scorsese and his team codified the protagonist's delusion into the physical elements of the film."
- *Ex 2 (Blade Runner):* "Because the test is presented as being an empathy test, I always accepted it at face value. But… the test doesn't seem to have anything to do with empathy. Instead it's a series of questions where a replicant would fail simply because they are denied, by institutional design, any frame of reference."

The exact definitions and full-length examples used in the baseline prompt are in `planning.md`.

# Data

**Source.** Posts were collected from [reddit.com/r/TrueFilm](https://www.reddit.com/r/TrueFilm/), obtained by scraping the subreddit into JSON. 200 of those posts were labeled to form the dataset (`labeled_truefilm_200.csv`).

**Labeling process.** Each post's body text was assigned one label by its dominant purpose. Labeling was AI-assisted with human review: Claude proposed labels across the posts and flagged borderline cases, then I reviewed and corrected them and iterated on the hard ones. Text was stripped of leading/trailing whitespace and newlines for the final CSV. An initial fourth label, `reactions`, was dropped because too few posts fit it to be worth training on, leaving three classes.

**Label distribution (200 posts).**

| Label | Count |
|---|:---:|
| analysis | 75 |
| essay | 64 |
| review | 61 |

The set was split 70/15/15 (stratified): ~140 train, 30 validation, 30 test. The test set holds 11 analysis, 10 essay, and 9 review.

**Three difficult-to-label examples and my decisions.** General rule: label by the post's *primary purpose*, and for posts that are mostly criticism, lean `essay` unless they are heavily fact- or evidence-driven.

1. **"Thirteen (2003)"**: the author titles it an "analysis" and links a Letterboxd *review* with a 5/5 rating, but the body is a personal, emotional verdict rather than a structured reading. **Decision: `review`**, because the dominant purpose is an overall judgment; the author's chosen word does not match what the post does.
2. **"One Battle After Another"**: the author explicitly says they "posted this review to Letterboxd," yet the piece argues a broad thesis about the death of revolutionary cinema and PTA's place in it. **Decision: `essay`**, because the controlling purpose is the argument, not a verdict on the film.
3. **"Happy Gilmore 2"**: it opens with a verdict ("not a good movie") and states "I'm not here to write a review," then develops a thesis about Adam Sandler and populism. **Decision: `essay`** (primary purpose is the thesis). This one stayed hard for the model too, which predicted `review` at 0.91 off the early verdict language.

# Baseline

**Model.** `meta-llama/llama-3.3-70b-instruct`, run zero-shot via the **Groq** API (OpenAI-compatible client).

**Prompt.** The classification prompt names the community and task, gives a plain-language definition of each label with one full example post per label (the example texts are in `planning.md`), lists the valid label strings, and instructs the model to respond with only the label name and no explanation. The three definitions are: `review`, feedback after consuming the work, an overall verdict mixing fact and opinion; `essay`, a broader thesis not confined to a single film; `analysis`, a detailed closer reading of one work interpreting its intended message.

**How results were collected.** Each of the 30 test posts was sent to the model with `temperature=0` and `max_tokens=20`. The response was lowercased, any `<think>…</think>` block removed, and the text matched to one of the three label strings (longest-first to avoid substring collisions); unparseable responses are excluded from scoring. All 30 responses parsed, giving the baseline accuracy of 0.800.

# Which labels are being confused?

The fine-tuned model **over-predicts `analysis`** (15 predicted vs. 11 actual). Five of the seven errors are `review` and `essay` posts pulled into `analysis`: **`review` → `analysis` (3)** and **`essay` → `analysis` (2)**. The single strongest confusion pair is **review ↔ analysis (4)**. `essay` stays precise (1.00) but loses recall (catches 7 of 10), and `review` recall falls to 0.67 because a third of reviews get read as `analysis`.

In short: **review and essay are being confused with analysis.** Reviews and essays on /r/TrueFilm routinely include close-reading detail (specific scenes, techniques, themes), and the model treats that interpretive, craft-heavy vocabulary as the signature of `analysis` rather than weighing the author's overall intent.

**Run-to-run instability worth flagging:** accuracy held at 0.767 across fine-tuning runs, but the dominant error flipped, from over-predicting `review` in an earlier run to over-predicting `analysis` here. A 66M model trained on only ~140 examples is highly sensitive to initialization and data shuffling, so the *direction* of confusion is not stable even when the headline accuracy is.

# Why is that boundary hard?

The three labels are separated by the author's intent and scope, not by surface features, and on a film forum those surface features overlap almost completely. Every post names films, directors, scenes, and techniques, and every post carries some evaluative tone, so vocabulary alone cannot place a post. The label depends on the dominant purpose of the whole piece: a verdict on a film (review), a broader thesis about cinema or the industry (essay), or a close reading of one work's meaning (analysis).

What makes it genuinely hard is that a single post usually performs more than one mode. A review often includes a paragraph of close reading, an essay often opens with a quick verdict, and an analysis is frequently written with the enthusiasm of a rave. The disambiguating signal (a thesis sentence, an explicit "I'm not here to review this," an overall judgment) can sit anywhere in the post and only makes sense in the context of the entire argument. That is exactly the kind of long-range, holistic cue a 256-token bag-of-features classifier is least equipped to catch.

This shows up directly in the confusion matrix: the errors are review→analysis and essay→analysis, because reviews and essays that contain scene-level detail look, lexically, just like analysis. Producing close-reading detail is necessary for analysis but not sufficient to define it, and the model has no reliable way to tell "uses analytical detail in service of a verdict" from "is fundamentally an analysis." The fuzziness is real on the human side too: many of these posts were borderline calls during labeling, which is downstream evidence that the boundary is inherently soft rather than a quirk of this model.

# Is this a labeling problem, or a prompt/data problem?

Primarily a prompt and data problem, not a labeling problem. The strongest evidence is the baseline: with no fine-tuning at all, Llama 3.3 70B reaches 0.80 using only the prompt's plain-language definitions and one example per class, and it gets several of the posts right that DistilBERT misses. If the labels were internally inconsistent, a model that never saw the training set could not separate the classes from definitions alone, so the categories are learnable. The question is whether a given model is given enough to learn them.

For the fine-tuned model the bottleneck is capacity and data. DistilBERT has ~66M parameters and saw only ~140 training rows, so it falls back on lexical shortcuts (craft vocabulary reads as analysis). The run-to-run instability reinforces this: accuracy stayed at 0.767 while the dominant error flipped from over-predicting review to over-predicting analysis, which is the signature of an under-trained, high-variance model on a tiny dataset rather than of broken labels. A smarter model (the 70B already wins) or a better training setup raises accuracy, which matches the expectation that this is a model-and-data limitation.

The caveat is that the labels are not perfectly clean either: the categories are subjective, and mixed-mode posts make some assignments genuine judgment calls. That label noise puts a soft ceiling on any model. It is a secondary effect, though; the dominant levers here are the prompt (for the LLM) and model capacity plus training data (for the fine-tuned model).

# What would need to change to fix it?

In rough order of expected payoff:

- **More and cleaner training data.** ~140 rows is far too few for a three-way, intent-based task. Hundreds to low-thousands of examples per class, labeled by multiple annotators with disagreements adjudicated and a written rule for mixed-mode posts, would attack both the data shortage and the residual label noise at once.
- **A stronger or better-suited model.** The 70B LLM already beats fine-tuning with zero training, so few-shot or fine-tuned LLM classification is the higher-ceiling path. If staying with an encoder, a larger one (RoBERTa-large, DeBERTa-v3) has more capacity for this distinction than DistilBERT.
- **Remove the input truncation.** Tokenizing at `max_length=256` hides thesis statements and verdicts that appear late in long posts, which is exactly where the disambiguating signal often lives. Raising the cap or chunking lets the model see the whole argument.
- **Better training procedure for small data.** Add class weighting to curb the analysis over-prediction, use cross-validation and early stopping to tame the run-to-run variance, and report macro-F1 on a test set larger than 30 examples so the metric itself is stable.
- **Sharpen the prompt and the taxonomy.** For the LLM, tighter definitions and explicit decision rules for mixed posts (for example, "label by the post's primary purpose; if it reaches an overall verdict, prefer review") would lift the baseline further. Refining the taxonomy so the target is more separable helps every model.

## Fine-tuning configuration (deviation from starter defaults)

The starter defaults were `num_train_epochs=3`, `per_device_train_batch_size=16`, `warmup_steps=50`. I deviated from these to fit the small (~140-row) training set and improve accuracy:

| Argument | Starter default | Used | Reason |
|---|:---:|:---:|---|
| `num_train_epochs` | 3 | 10 | 3 epochs underfit on ~140 rows; more passes give the model time to learn. |
| `per_device_train_batch_size` | 16 | 8 | Smaller batches mean more gradient updates per epoch, which helps on a tiny dataset. |
| `warmup_steps` | 50 | 0 | The schedule is very short here, so a 50-step warmup consumes much of training; removing it reaches the target learning rate sooner. |

`load_best_model_at_end=True` with `metric_for_best_model="accuracy"` keeps the best validation checkpoint, which guards against overfitting from the extra epochs. Learning rate (`2e-5`) and weight decay (`0.01`) were left at the defaults.

# Sample Classifications

Five posts passed through the fine-tuned DistilBERT. **Confidence** is the model's softmax probability for the predicted class.

| Post (excerpt) | Predicted | Confidence | True | Correct? |
|---|:---:|:---:|:---:|:---:|
| "The IMDB Top 250 films is by no means a perfect list. It isn't as diverse as the Letterboxd Top 250 film, nor…" | essay | 0.91 | essay | ✓ |
| "I've been watching some netflix originals lately, for example Project Power, Extraction (chris hemsworth) and…" | essay | 0.85 | essay | ✓ |
| "Happy Gilmore 2 is (in my opinion) not a good movie, but I'm not here to write a review. The Happy Gilmore mov…" | review | 0.91 | essay | ✗ |
| "Hey everyone, I know Arrival is in a lot of film discussion circles but I just wanted to post my thoughts afte…" | analysis | 0.71 | review | ✗ |
| "I'll expand in proper detail… I believe the movie undermines its very aggressive and shocking imagery…" *(Joker)* | analysis | 0.88 | review | ✗ |

**Why the correct `essay` prediction is reasonable (row 1, conf 0.91):** the post argues that the IMDB Top 250 functions as a gateway to cinema and defends the list's cultural value. It advances a general thesis about a list and how people discover film, with no verdict on any single movie and no close reading of one, which is exactly what `essay` denotes, so the high-confidence `essay` label is well-founded.

The three misclassified rows all show the same failure mode: a `review` or `essay` post that contains analytical or close-reading language gets pulled into `analysis`. The Joker row is the clearest case, its dissecting tone ("undermines… commentary") reads as analysis even though the post's bottom line is a quality verdict. Full reasoning is in [`error_analysis.md`](error_analysis.md).

# What the model captured, vs what I intended it to capture?

I intended the model to classify by the author's *purpose*: whether a post delivers a verdict on a film (review), argues a broader thesis (essay), or performs a close reading of one work (analysis). That is a judgment about the dominant intent of the whole post.

What the model actually captured is a shallower proxy: vocabulary and tone. It learned that craft- and interpretation-heavy language (scenes, techniques, symbolism) signals analysis, that opinion and verdict words signal review, and that broad industry or meta topics signal essay. Those cues correlate with the labels, but they are not the labels.

The gap is visible across the errors. Reviews and essays that happen to include close-reading detail get pulled into analysis (the review→analysis and essay→analysis confusions), because the model keys on the analytical vocabulary rather than on the fact that the detail serves a verdict or a thesis. The Happy Gilmore post was read as review largely because it contains the words "not a good movie" and "review," even though it explicitly disavows being a review. The essay class's perfect precision (1.00) is the flip side: the model found a clean lexical signature for the broad, meta posts it was confident about, but missed the essays that read like analysis (recall 0.70).

This is the expected result of inducing an intent-based rule from ~140 examples with a 66M-parameter model: the surface correlation is the easiest thing to learn, so that is what it learned. It is also why the zero-shot LLM does better. Given the intent criterion stated explicitly in its prompt, it can apply the rule I actually intended instead of having to rediscover it from scarce data.

# Spec Reflection

**One way the spec helped:** it defined the workflow for obtaining and structuring the training data needed to fine-tune the `distilbert-base-uncased` classifier, which gave the project a clear path from raw posts to a labeled dataset to evaluation.

**One way implementation diverged, and why:** I changed the fine-tuning hyperparameters away from the provided starter defaults. The starter shipped sensible general settings (3 epochs, batch size 16, 50 warmup steps), but on a ~140-row training set those underfit, so I trained for 10 epochs at batch size 8 with no warmup (see the configuration table above) to squeeze out more accuracy. I also diverged from my own initial plan of four labels, dropping `reactions` once it was clear too few posts fit it to train on.

# AI Usage

I used Claude in several specific ways and revised or overrode its output where needed:

1. **Annotation (disclosed).** I directed Claude to propose a label for each of the ~200 scraped posts and to flag borderline cases. I reviewed every label and overrode the ones I disagreed with, for example posts whose author self-describes them as a "review" or "analysis" but whose content fits a different category; I relabeled those by the post's primary purpose. The final labels are my decisions, with Claude assisting on the first pass.
2. **Taxonomy.** I directed Claude to draft the label definitions and edge-case examples. I overrode its initial four-label scheme by removing `reactions`, because too few posts fit that class to be useful for training.
3. **Hyperparameter tuning.** I directed Claude to suggest training-argument changes to improve accuracy, then chose and applied the deviations from the starter defaults myself (10 epochs, batch size 8, no warmup).
4. **Report drafting.** I directed Claude to help draft and update this README and `error_analysis.md` from my run outputs. I supplied the results and corrected the numbers and framing, including making sure the latest run's metrics and the baseline provider were stated correctly.
