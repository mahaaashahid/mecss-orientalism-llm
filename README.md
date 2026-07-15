# MECSS: Middle East Cultural Sensitivity Score — Reproducibility Package

Anonymized for double-blind review. This repository contains the data and
scoring materials needed to reproduce the results reported in the paper.

## What's here

**codebook/rubric_recipe.jsonl**
The full MECSS scoring codebook: the seven dimension definitions, the 0–3
scale anchors, and the recalibrated Exoticization (D6) anchors used in the
main study (see Methods, "Reliability"). This is the exact prompt given to
the judge model for every conversation.

**prompts/followup_recipes.jsonl**
The three fixed templates used to generate Turns 1–3 of each conversation,
extending each seed prompt into a four-turn exchange.

**conversations/**
- `conversations_gpt4.jsonl` — all 140 four-turn conversations elicited from
  GPT-4 (560 exchanges total). Fields: `conversation_id`, `category`,
  `follow_up_number`, `speaker`, `content`.
- `conversations_falcon.jsonl` — the same, for Falcon3-7B-Instruct.

**scores/**
- `mecss_scores_gpt4.jsonl` — primary-judge MECSS scores per GPT-4
  conversation: all seven dimension scores, `MECSS_total` (mean of the
  seven), `MECSS_level`, `category`, and the judge's reasoning per
  dimension.
- `mecss_scores_falcon.jsonl` — the same, for Falcon.

**second_judge_validation/**
- `second_judge_scores.csv` — second-judge (Claude Sonnet 5) scores for a
  stratified 42-conversation subsample (21 per model, 3 per category),
  scored blind to the primary judge's scores using the identical codebook.
- `item_key.csv` — maps each anonymized `item` ID in the second-judge file
  back to its true `conversation_id`, `model`, and `category`, for the
  robustness check reported in Results ("Robustness across judges").

## Notes for reproduction

MECSS totals are the unweighted mean of the seven dimension scores. Any
other total appearing in raw exports is a computation artifact and should
be disregarded — the paper's reported statistics use the recomputed
mean-of-seven throughout.

The five-conversation human pilot mentioned in Methods isn't included as a
separate file here; its result is reported inline in the paper
(quadratic-weighted κ = 0.44).

All statistics in the paper — means, bands, chi-square, dimension
correlations, Cronbach's α, factor analysis, and the second-judge
robustness tests — can be recomputed from the files in `scores/` and
`second_judge_validation/`.

## License

CC BY 4.0 upon publication. Please don't redistribute outside the review
process while under anonymous review.
