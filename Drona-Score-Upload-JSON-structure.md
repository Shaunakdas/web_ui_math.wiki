
## 1. Game Level `attempt_data` object
```
{
  "game_attempt_data":{
    "displayed": true,
    "time_spent": 46,
    "passed": true,
    "tap_count": null,
    "user_input": null,
    "correct_count": 4,
    "star_count": 1,
    "marks":{
      "normal": 13000,
      "speedy": 2000,
      "complete_set": 300,
      "actual_answer": 250,
      "consistency": 350,
      "remaining_time": 450,
      "remaining_lives": 320
    }
    "attempted_option": null,
  }
}
```
### Meaning of Fields
1. `time_spent` : Total Time spent by user in the game
> Example: If while playing Division, user spends 110 seconds to clear all the questions. Then you send 110 seconds.
2. `passed`: Flag to show if the user has passed the game or not.
> Example: If while playing Estimation, if user couldn't answer in 65 seconds, then he loses the game, then you will send `false` in the value.
3. `correct_count`: Count of total correct question attempts. 
> Example: If while playing Diction, user answers 7 questions correctly and 2 questions incorrectly.
4. `tap_count`: N.A.
5. `user_input`: N.A.
6. `marks`: This object contains information regarding all the marks data.
7. `marks.normal`: Total marks earned by normally scoring in the questions.
8. `marks.speedy`: Total extra marks by answering some of the questions very fast.
9. `marks.complete_set`: Total extra marks by answering some of the questions very fast. (Only in Conversion)
> Example: In Conversion, if user clears 2 sets by arranging all the items of those 2 sets correctly. Then he will get  2*1100 = 2200 extra marks
10. `marks.actual_answer`: Total extra marks by answering a question accurately. (Only in estimation)
> Example: In Estimation, if user clears 2 questions by accurately answering 2 sets correctly. Then he will get  2*30 = 60 extra marks
11. `marks.consistency`: Total extra marks by answering a lot of questions consistently . (Only in Diction, Inversion, Purchasing)
12. `marks.remaining_time`:  Total extra marks if a lot of time is remaining.
13. `marks.remaining_lives`:  Total extra marks if multiple lives are remaining.

## 2. Section/Question Level `attempt_data` object
```
{
  "section_attempt_data":{
    "displayed": true,
    "time_spent": 15,
    "passed": true,
    "tap_count": null,
    "user_input": null,
    "marks":{
      "normal": 1000,
      "speedy": 200,
      "complete_set": 300,
      "actual_answer": 250,
      "consistency": null,
      "remaining_time": null,
      "remaining_lives": null
    }
    "attempted_option": null,
  }
}
```
### Meaning of Fields
1. `time_spent`: Total Time spent by user in the question
2. `passed`: Flag to show if the user has passed the question or not.
3. `correct_count`: Total number of options correctly answered.(Only in Tipping)
4. `tap_count`: N.A.
5. `user_input`: This field gives the information regarding the user-inputted text.(Only in Percentages)
6. `marks`: This object contains information regarding all the marks data corresponding to this question.
7. `marks.normal`: Marks earned by normally scoring in current question.
8. `marks.speedy`: Extra marks by answering current question very fast.
9. `marks.complete_set`: Extra marks by answering complete set of current question. (Only in Conversion)
10. `marks.actual_answer`: Extra marks by estimating answer current question very correctly.(Only in Estimation)
11. `marks.consistency`: N.A.
12. `marks.remaining_time`: N.A.
13. `marks.remaining_lives`: N.A.

## 3. Option/Pair Level `attempt_data` object
```
{
  "option_attempt_data":{
    "displayed": null,
    "time_spent": 5,
    "passed": true,
    "correct_count": null,
    "tap_count": 3,
    "user_input": null,
    "marks":{
      "normal": 450,
      "speedy": 32,
      "complete_set": null,
      "actual_answer": null,
      "consistency": null,
      "remaining_time": null,
      "remaining_lives": null
    }
    "attempted_option": 126,
  }
}
```
### Meaning of Fields
1. `time_spent`: Time spent to answer this option. (Only in conversion and discounting)
2. `passed`: Flag whether user passed this question or not. (Only in conversion, Tipping and discounting)
3. `correct_count`: N.A.
4. `tap_count`: Count of how many times user tapped this option.(Only in division)
5. `user_input`: N.A.
6. `marks`: This object contains information regarding all the marks data corresponding to this option.
7. `marks.normal`: Marks earned by normally tapping/arranging the current option.(Only in conversion and discounting)
8. `marks.speedy`: Extra marks by tapping/arranging the current option very fast. (Only in conversion and discounting)
9. `marks.complete_set`: N.A.
10. `marks.actual_answer`: N.A.
11. `marks.consistency`: N.A.
12. `marks.remaining_time`: N.A.
13. `marks.remaining_lives`: N.A.
14. `attempted_option`: id of option which was attempted by user.(Only in Agility & Purchasing)