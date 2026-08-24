# User Manual

## 1. Setup

Run the first cell once to import the required libraries and create the vocabulary table.

## 2. Add Words

Run the Learning Quiz cell and enter a word and its meaning.

Example:

```text
Enter word: abundant
Enter meaning: existing in large quantities
```

Add at least 4 words with 4 different meanings.

Enter `stop` when you finish adding words.

## 3. Learning Quiz

A word and four possible meanings will be shown.

Enter:

- `1`–`4` to choose an answer
- `0` to quit the quiz

Correct answers increase Mastery by 1.

Wrong answers decrease Mastery by 3.

When Mastery reaches 10, the word becomes **Mastered**.

## 4. Mastered Review

Run the Mastered Review cell to practice Mastered words.

If a Mastered word is answered incorrectly, its Mastery decreases by 3 and it returns to Learning.

Enter `0` to quit the Mastered Review.

The review also ends automatically if there are no Mastered words left.

## 5. View and Edit Words

Run the final cell to display the vocabulary table.

Enter the ID of a word to edit it.

Enter `0` to finish editing.
