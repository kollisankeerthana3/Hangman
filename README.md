# Hangman Game

## Project Description

The Hangman Game is a simple command-line word guessing game developed in Python as part of the CodeAlpha Python Programming Internship.

The player has to guess a randomly selected word one letter at a time. Correct guesses reveal the letters in the word, while incorrect guesses reduce the number of available attempts. A Hangman drawing is displayed as the player makes incorrect guesses.

## Features

- Randomly selects a word from a predefined list
- Allows the player to guess one letter at a time
- Displays correctly guessed letters
- Tracks previously guessed letters
- Prevents duplicate guesses
- Validates user input
- Displays a Hangman drawing for wrong guesses
- Provides 6 attempts
- Displays a winning message when the word is guessed
- Displays the correct word when the player loses
- Simple command-line interface

## Technologies Used

- Python

## Concepts Used

- Variables
- Lists
- Loops
- Conditional statements
- Functions
- User input and output
- String handling
- Random module
- Input validation

## How to Run

### 1. Install Python

Make sure Python is installed on your computer.

### 2. Open the Project Folder

Open the `Hangman` project folder in VS Code or a terminal.

### 3. Run the Program

Open the terminal and run:

```bash
python hangman.py
```

### 4. Play the Game

Enter one letter at a time when prompted.

Try to guess the complete word before all 6 attempts are used.

## Game Rules

- The game randomly selects a word from a predefined list.
- The player starts with 6 attempts.
- A correct letter is revealed in the word.
- An incorrect letter reduces the number of attempts by 1.
- Previously guessed letters cannot be guessed again.
- Numbers and multiple characters are rejected.
- The player wins when all letters in the word are guessed.
- The player loses when all 6 attempts are used.
- When the player loses, the correct word is displayed.

## Example

```text
===== HANGMAN GAME =====
Guess the word one letter at a time!

Word: _ _ _ _ _ _ _ _ _
Guessed letters: []
Attempts remaining: 6

Enter a letter: p
Correct guess!

Word: p _ _ _ _ _ _ _ _
Guessed letters: ['p']
Attempts remaining: 6

Enter a letter: r
Correct guess!

...

Congratulations! You guessed the word!
```

## Losing Example

```text
Wrong guess!
Attempts remaining: 0

Game Over!
The word was: programming
```

## Future Enhancements

- Add more words to the word list
- Add different difficulty levels
- Add a scoring system
- Add hints for difficult words
- Add word categories such as animals, countries, and technology
- Add multiple rounds
- Add a graphical user interface
- Add high-score tracking

## Project Structure

```text
Hangman/
│
├── hangman.py
├── README.md
└── .gitignore
```

## Developed By

**Kolli Sankeerthana**

CodeAlpha Python Programming Internship