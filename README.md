# Tweet Sentiment Analyser

A desktop app that classifies tweets as positive, negative or neutral. Check a single tweet, or upload a CSV file to see the percentage of each.

**Built with:** Python, Tkinter, NLTK, TextBlob, pandas

## Features

- Classifies a single tweet
- Analyses a CSV file and reports sentiment percentages
- Cleans text first by removing punctuation, numbers, links and stop words

## Run it

```bash
pip install pandas nltk textblob
python -c "import nltk; nltk.download('punkt'); nltk.download('punkt_tab')"
python "FINAL PROJECT - TWEET ANALYSER.py"
```

A CSV file needs a `content` column containing the tweet text.

## Screenshots

**Analysing a CSV file**

![Choosing a CSV file](https://github.com/hamzaraza123/Tweet-Sentiment-Analyser/assets/148256295/4c1d9d7a-02e3-4128-aa02-524e54bee216)
![CSV results](https://github.com/hamzaraza123/Tweet-Sentiment-Analyser/assets/148256295/af2ec583-4399-4a51-8dc6-966079a52c88)

**Analysing a single tweet**

![Single tweet result](https://github.com/hamzaraza123/Tweet-Sentiment-Analyser/assets/148256295/d0099393-ea38-4378-a532-ba843373593f)
