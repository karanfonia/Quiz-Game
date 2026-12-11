# The Final Whistle – Football Quiz

## Link to the presentation:- 'https://docs.google.com/presentation/d/1Wc2NFrUCytZnaDFpKj-SoqyM3x0rmaGsbHU5CzYgHz0/edit?usp=sharing'

## Project Overview

The Final Whistle is an interactive, text-based football quiz game developed using Python in Jupyter Notebook. It tests the player's knowledge of international football, football clubs, the FIFA World Cup and the UEFA Champions League.

The objective is to complete the quiz without losing all available lives. Correct answers are rewarded with goals, while incorrect answers result in a yellow card and the loss of a life.

## Features

- 10 football-related multiple-choice questions.
- Four answer options per question (A, B, C and D).
- Two lives at the beginning of each game.
- One goal awarded for every correct answer.
- One life deducted for every incorrect answer.
- Correct answer displayed after an incorrect response.
- Repetition of incorrectly answered questions if lives remain.
- Input validation and case-insensitive answers.
- Live score and remaining lives displayed after each valid answer.
- Final game results and automatic game termination.

## Game Rules

1. The player starts with two lives and zero goals.
2. Select an answer by entering A, B, C or D.
3. A correct answer earns one goal and advances to the next question.
4. An incorrect answer results in a yellow card and the loss of one life. The correct answer is displayed.
5. If a life remains, the player must attempt the same question again.
6. The player wins by completing all 10 questions with at least one life remaining.
7. The player loses if both lives are lost.

Invalid inputs do not cost a life.

## Code Structure

| Function | Description |
|---|---|
| `start_game()` | Welcomes the player and explains the game rules. |
| `display_question(i)` | Displays the current question and its answer options. |
| `get_answer()` | Collects, normalises and validates the player's input. |
| `check_answer(answer, i)` | Checks the answer and updates the score, lives and answer count. |
| `show_results()` | Displays the final game result and statistics. |
| `play_game()` | Resets the game state and controls the overall game flow. |

## Data Structures

| Variable | Purpose |
|---|---|
| `questions` | List containing the football questions. |
| `options` | List containing the answer options. |
| `answers` | Dictionary mapping question indices to correct answers. |
| `game_state` | Dictionary storing the score, lives, answer count and game-over status. |

## Python Concepts Used

- Variables and data types
- Lists and dictionaries
- Functions and parameters
- Conditional statements (`if`, `else`)
- `while` loops
- User input and output (`input()`, `print()`)
- String methods (`strip()`, `upper()`)
- Input validation
- Boolean values and game state management

## Requirements

- Python 3
- Jupyter Notebook

No additional Python libraries are required.

## How to Run

1. Download or clone this repository.
2. Launch Jupyter Notebook.
3. Open `Karan_Mini_Project_1.ipynb`.
4. Run all notebook cells.
5. Enter A, B, C or D when prompted.

To play again, rerun the cell containing `play_game()`.

## Final Results

At the end of the game, the following information is displayed:

- Win or loss status
- Goals scored
- Lives remaining
- Questions answered (total valid answer attempts, including retries)
- Incorrect answers

## Learning Objectives

This mini project demonstrates how fundamental Python programming concepts can be combined to create an interactive application with user input, scoring, validation and game state management.

## Future Improvements

- Randomise the question order.
- Add difficulty levels and football categories.
- Introduce a timer for each question.
- Add a replay menu.
- Develop a graphical user interface.
