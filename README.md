# Number Guessing Game

A command-line guessing game written in Bash. It stores each player's username, number of games played, and best score in a PostgreSQL database. Built for the freeCodeCamp Relational Database certification.

## What it does
- Asks for a username and greets new or returning players
- Picks a random number between 1 and 1000
- Gives "higher" or "lower" hints and rejects input that is not a whole number
- Saves the number of guesses and updates the player's best game

## Built with
Bash, PostgreSQL, SQL

## Skills practiced
- Reading and updating database records from a shell script
- Using loops, conditions, and input validation
- Tracking user data across sessions

## How to run
1. Create the database from `number_guess.sql`.
2. Run `./number_guess.sh` and start guessing.
