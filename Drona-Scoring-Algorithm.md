## Difference from Elevate
* As a general rule of thumb, for each game, we have kept the same scoring structure as in Elevate. For example, Diction game has a complete game level timer, then Diction in Drona also has a game level timer, but the value of maximum allotted time will come from API side. So structure is same, the values will come from the API.
## Scoring Algo Summary
![All Game Scoring Analysis](https://i.ibb.co/TThxL15/Screen-Shot-2019-04-29-at-9-04-36-AM.png)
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
> If this field is given some value, then user will get this much score for each correct attempt. For example, in Percentage, user gets 550 score each time he is able to successfully attempt a question. `"attempt":550`
11. `marks.normal.time`
> If this field is given some value, then user will get this much score for each second he is able to survive in the game. For example, in Tipping, user gets 111 marks for each second he is able to survive in the game. `"time":111`
12. `marks.speedy`
> This object will contain information about how to calculate extra score that user gets when he attempts in very short amount of time.
13. `marks.speedy.time_limit`
> If this field is given some value, then user will get extra marks if he answers question within this time limit. For example, in Division, user will get score if he is able to answer a question within 5 seconds `"time_limit":5`
14. `marks.speedy.max_marks`
> This object will contain information about how to calculate *Speedy Answers* score. So if this key has value 120, then user will get 120 score if he attempts a question just at the start of question. And then the marks you decreases linearly to 0 when you attempt at the *time_limit* seconds. 

> So for example, in Conversion values are `"time_limit": 5, "max_marks": 40`. Hence you will get 40 marks if you get correct answer at exactly `t=0` seconds. You will get 32 marks at `t=1`, 24 marks at `t=2`, .. 0 marks if you correctly arrange the option at `t=5` 
15. `marks.complete_set`
> If this field is given some value, then you will get this much marks if you get the complete set correctly. Also it should be displayed on the screen also when user completes the set just like Elevate. So for example, in Conversion, you will 1100 if you arranged all the options in 1 section.`complete_set: 1100`
16. `marks.remaining_lives`
> If this field is given some value, then you will get this much marks for each lives(>1) that you have saved in finishing a game. You wont get score if you are just left with 1 life. Also it should be displayed on the screen also when user saves lives(>1) just like Elevate. For example, in Tipping, if you have saved 2 lives and you have survived the game, then you get `2*1111 = 2222` scores. `remaining_lives: 1111`
17. `marks.actual_answer`
> If this field is given some value, then you will get this much marks for answering the question with exact value.(This field is specific to Estimation game where you have to guess an answer). Also it should be displayed on the screen also when user answers accurately just like Elevate. For example, in Estimation, if you have estimated the exact value in a question, then you get 30 extra score. `actual_answer: 30`
18. `marks.consistency_bonus`
> If this field is given some value, then you will get this much marks for each question that you have answered correctly in a long streak of correct attempts. If a user has multiple streaks of correct attempts, then user will ghet this marks for the longest streak of correct attempts. For example, in Purchasing, if you have answered 2 questions correctly and then 1 question incorrectly and then you answered 7 questions correctly, then your longest streak is 7 questions. You will get `7*500 = 3500` extra scores. `consistency_bonus: 500`
19. `marks.remaining_time`
> If this field is given some value, then you will get this much marks for each lives(>1) that you have saved in finishing a game. You wont get score if you are just left with 1 life. Also it should be displayed on the screen also when user saves lives(>1) just like Elevate. For example, in Tipping, if you have saved 2 lives and you have survived the game, then you get `2*1111 = 2222` extra scores. `remaining_time: 1111`
