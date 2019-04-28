## Difference from Elevate
* As a general rule of thumb, for each game, we have kept the same scoring structure as in Elevate. For example, Diction game has a complete game level timer, then Diction in Drona also has a game level timer, but the value of maximum allotted time will come from API side. So structure is same, the values will come from the API.
## Scoring Algo Summary
![All Game Scoring Analysis](https://i.ibb.co/dD7D21r/Screen-Shot-2019-04-28-at-8-11-10-PM.png)
## JSON Structure
```
{
  "limiter":{
    "time":{
      "per_question":10,
      "per_game":80
    },
    "options": 15,
    "questions": 7,
    "lives": 3
  },
  "marks":{
    "normal":{
      "attempt":450,
      "time":111
    },
    "speedy":{
      "time_limit": 5,
      "max_marks": 40
    },
    "complete_set": 1100,
    "remaining_lives": 1111,
    "actual_answer": 50,
    "consistency_bonus": 400,
    "remaining_time": 130
  },
  "end_screen": {
    "star_thresholds":{
      "2": 7500,
      "3": 8500
    },
    "display":{
      "reports":{
        "accuracy": true,
        "content": true,
      }
      "remaining_lives": true,
      "speedy_answers": true,
      "perfect_sets": true,
      "longest_streaks": true,
      "accurate_answer": true,
      "errors": true,
      "remaining_time": true 
    }
  }
}
```
### Meaning of Fields
1. `limiter`
> How do we want to limit the user? By using a timer or having a minimum correct attempt threshold(minimum amount of questions that user has to attempt correctly to clear the level).
2. `limiter.time`
> If you want to limit the user by time
3. `limiter.time.per_question`
> If this field is given some value, then you will set a time limit on each question by this much amount(in seconds). For example, in Discounting every question has 14 seconds time limit i.e. `"per_question":14` 
4. `limiter.time.per_game`
> If this field is given some value, then you will set a time limit on complete game by this much amount(in seconds). For example, in Conversion you have to finish the game in 80 seconds i.e. `"per_game":80` 
5. `limiter.options`
> If this field is given some value, then user has to correctly attempt this many options to clear the game. For example, in Conversion, user has to correctly arrange 15 options to clear the game. `"options":15`
6. `limiter.questions`
> If this field is given some value, then user has to correctly attempt this many questions to clear the game. For example, in Purchasing, user has to correctly arrange 9 questions to clear the game. `"questions":9`
7. `limiter.lives`
> If this field is given some value, then user is given this many lives to clear the game. For example, in Division, user is allotted 3 lives. `"lives":3`
8. `marks`
> This object will contain all the information regarding how a user can achieve marks in a game.
9. `marks.normal`
> This object will contain information about how a user can achieve marks attempting any question normally.
10. `marks.normal.attempt`
> If this field is given some value, then user will get this much score for each correct attempt 
11. `marks.normal.time`
> This object will contain information about how a user can achieve marks attempting any question normally.
10.
