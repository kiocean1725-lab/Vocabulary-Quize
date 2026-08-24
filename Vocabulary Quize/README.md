# Vocabulary Learning Quiz

A simple vocabulary quiz built with Python and pandas.

## Features

- Add words and meanings
- Four-choice quizzes
- Track correct and wrong answers
- Mastery score from 0 to 10
- Correct: Mastery +1
- Wrong: Mastery -3
- Words become **Mastered** at Mastery 10
- Cooldown prevents the same word from appearing too often
- Separate review for Mastered words
- Wrong answers in Mastered Review return the word to Learning
- View and edit vocabulary in a table

## How to Use

1. Run the setup cell.
2. Add at least 4 words with 4 different meanings.
3. Enter `stop` to finish adding words.
4. Answer with `1`–`4`, or enter `0` to quit.
5. Run **Mastered Review** to review mastered words.
6. Run the final cell to view or edit vocabulary.

For detailed instructions, see [USER_MANUAL.md](USER_MANUAL.md).

## Requirements

- Python 3
- pandas
- Jupyter Notebook or JupyterLab
