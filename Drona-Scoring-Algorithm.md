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
1. `limiter.time.per_question`
> 
