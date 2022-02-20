# Django Wordle

Wordle game built with Django for Preface students.

Wordle is a daily word game where players have six attempts to guess a five letter word.

## Technical Details

-   [Models](1_Models)
-   [Views](2_Views)
-   [Templates](3_Templates)
-   [Utilities](4_Utilities)
-   [JavaScript](5_JavaScript)
-   [CSS](6_CSS)
-   [Deployment](7_Deployment)
-   [Other](8_Other)

## [Live Version](https://preface-django-wordle.herokuapp.com)

## Bonus Features to Add on

1.  Add a user game history
2.  Add a leader board
3.  Use the keyboard buttons for input
4.  Add an unlimited version that lets user keeps playing
5.  Add a game room for users to battle
6.  Scale to n letter games with n + 1 attempts
7.  Connect to a third party dictionary API to return definition of a word
8.  Add dark theme
9.  Add hard mode
10. Convert the application to a BFF (Backend for Frontend)
    1.  Convert views to return JSON and they will become APIs to obtain the needed data
    2.  Format the data based on the frontend representation (can be Vanilla JavaScript or React)
    3.  Send the formatted data to the frontend

## User Stories

### Homepage

1. As a user, I can see the Game and make a guess (aka attempt).
2. As a user, after my first guess I will be prompted to login.
3. As a logged in user, I get redirected to a new game or today's unfinished game. 

### Authentication

1. As a user, I can sign up, login to an existing account, or play as a random user. This random user has not played today's game.

### Game

As a logged in user,...

4. I can keep making guesses for maximum 6 tries.
5. If guess does not exist in word list, I will see "toast" telling me it's not a valid word.
6. If my guess is a valid word but the wrong word, I will see letters coloured in "present", "absent" or "correct" in the Game board and keyboard.
7. If my guess is the right word, I will see a toast with a congratulation word.
8. If I ran out of guesses, I will see a toast with the right word.
9. If I enter an old unfinished game (aka expired game) and make an attempt, I will get redirected to a new game or my latest game.

### Stats

As a logged in user,...

9. If I don't have a game in history, I will see a toast telling me I don't have any stats.
10. I can see my stats if I have any games in history:
    1. Played: total played including Wins, Losses, and Unfinished games
    2. Win %: Total won games divided by Played
    3. Current Streak:
        1. If I skipped a day, it will reset to 0
        2. If I lost today's word, it will reset to 0
        3. If I haven't finished today's game, it will count current streak up to yesterday's win (if any)
        4. Otherwise it will count longest and latest streak
    4. Max Streak:
        1. It will count longest streak in history
    5. Guess Distribution: it will count distribution of tries for all won games
11. I can see the countdown of the Next Wordle
12. I can share the current game state (Win, Loss, or Unfinished)

### Extra Considerations

As a user,...

13. Logged in or not, I should not be able to view a game that is **not mine**.
14. On desktop, I can type on the keyboard to input the form without using my mouse.

