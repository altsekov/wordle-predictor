# Wordle difficulty predictor

what % of players solve a Wordle answer in 1-6 guesses or fail, from the word alone

## Files

- `wordle_predictor.ipynb` - the notebook
- `data/wordle_2022_results.csv` - 2022 results shared on Twitter
- `data/answers.txt`, `data/allowed.txt` - original Wordle word lists
- `outputs/predicted_distributions.csv` - predictions for all 2,315 answer-list words

## Run

```
pip install -r requirements.txt
jupyter notebook wordle_predictor.ipynb
```

`predict_word()` works for any valid guess.

## Sources

- https://comap.org/membership/member-resources/item/predicting-wordle-results
- https://gist.github.com/cfreshman/a03ef2cba789d8cf00c08f767e0fad7b
- https://gist.github.com/cfreshman/cdcdf777450c5b5301e439061d29694c
