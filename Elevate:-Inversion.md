## Chapters
## Input Fields :
* `time` : _(seconds)_ `total` -> Total time allotted for this game.
* `question` : Question Text that user sees in the bottom of screen.
* `pair_count` : Total number of questions that user has to answer correctly.
* `entry_sequence` : The sequence in which bubbles will be sent.
> eg. [3,3,8,1,1,1,1,1,1] -> First 3 elements, then 3 elements and then 8 elements together and then 1 element will be coming periodically.

> 3 and 3 will be fixed in first and second count in entry_sequence. And there should be 1 pair in first 3 and next 3 so that user can burst in first 2 rounds and then everything will be come automatically.
* `entry_delay` :  Delay in entry of single bubbles.
> eg. [3,3,8,1,1,1,1,1,1] -> First 3 indexes in this sequence dont need entry_delay as First element will come immediately, second count will come only when One pair is burst and third counts will come only when second count burst. Then 1 element will be coming periodically with time delay(eg. 4 second).
### `pair` object
* `options` : 2 option which will be paired. All the first element in option objects will have same colour. Similarly, all the second element in option objects will have same colour.
* `hint` : (Optional) If user taps on any element in any pair object and then taps incorrect element, then hint text is shown.
> Eg. lets us assume "a" matches with 2, we have these bubles in screen:- a, b, c, 2, 3, 4. 
FLOW: Lets say user taps on "a"  --> then "2", "3" and "4" will be highlighted. --> then user taps on "4" which is incorrect
--> then we have to show hint from the pair object containing "a"
{ "options":[ "a", "2"], "hint":"a should match to 2" }
* `powerup` : `shrink|arrow|blast|snow` to decide whether to show powerup like snoe fall, or arrow strike, etc
### Complete Question JSON object Examples
```
{
  "id": 213,
  "title":"Inversion",
  "pair_count":20,
  "entry_sequence":[3,3,8,1,1,1,1,1,1],
  "entry_delay": 4,
  "time":{
    "total" : 120
  },
  "question": "Match the mixed fraction with simple fraction",
  "pairs": [
    {
      "id": 801,
      "options":[ "2\\frac{1}{3}", "\\frac{7}{3}"],
      "hint":"2\\frac{1}{3}=\\frac{3*2 +1}{3}=\\frac{7}{3}"
    },
    {
      "id": 802,
      "options":[ "2\\frac{2}{3}", "\\frac{8}{3}"],
      "hint":"2\\frac{2}{3}=\\frac{3*2 +2}{3}=\\frac{8}{3}"
    },
    {
      "id": 803,
      "options":[ "3\\frac{1}{3}", "\\frac{10}{3}"],
      "hint":"3\\frac{1}{3}=\\frac{3*3 +1}{3}=\\frac{10}{3}"
    },
    {
      "id": 804,
      "options":[ "2\\frac{1}{4}", "\\frac{9}{4}"],
      "hint":"2\\frac{1}{4}=\\frac{4*2 +1}{3}=\\frac{9}{4}"
    },
    {
      "id": 805,
      "options":[ "2\\frac{3}{4}", "\\frac{11}{4}"],
      "hint":"2\\frac{3}{4}=\\frac{4*2 +3}{4}=\\frac{11}{4}"
    },
    {
      "id": 806,
      "options":[ "3\\frac{1}{4}", "\\frac{13}{4}"],
      "hint":"3\\frac{1}{4}=\\frac{4*3 +1}{4}=\\frac{13}{4}"
    },
    {
      "id": 801,
      "options":[ "2\\frac{1}{5}", "\\frac{7}{5}"],
      "hint":"2\\frac{1}{5}=\\frac{5*2 +1}{5}=\\frac{7}{5}"
    },
    {
      "id": 807,
      "options":[ "3\\frac{1}{5}", "\\frac{16}{5}"],
      "hint":"3\\frac{1}{5}=\\frac{3*5 +1}{5}=\\frac{16}{5}"
    },
    {
      "id": 808,
      "options":[ "2\\frac{3}{5}", "\\frac{13}{5}"],
      "hint":"2\\frac{3}{5}=\\frac{5*2 +3}{5}=\\frac{13}{5}"
    },
    {
      "options":[ "3\\frac{3}{5}", "\\frac{18}{5}"],
      "hint":"3\\frac{3}{5}=\\frac{3*3 +3}{5}=\\frac{18}{5}"
    },
    {
      "id": 810,
      "options":[ "5\\frac{3}{5}", "\\frac{28}{5}"],
      "hint":"5\\frac{3}{5}=\\frac{5*5 +3}{5}=\\frac{28}{5}"
    },
    {
      "id": 811,
      "options":[ "8\\frac{3}{5}", "\\frac{43}{5}"],
      "hint":"2\\frac{1}{3}=\\frac{3*2 +1}{3}=\\frac{7}{3}",
      "powerup": true
    },
    {
      "id": 812,
      "options":[ "2\\frac{1}{7}", "\\frac{15}{7}"],
      "hint":"2\\frac{1}{7}=\\frac{7*2 +1}{7}=\\frac{15}{7}"
    },
    {
      "id": 813,
      "options":[ "3\\frac{1}{7}", "\\frac{22}{7}"],
      "hint":"3\\frac{1}{7}=\\frac{3*7 +1}{7}=\\frac{22}{7}"
    },
    {
      "id": 814,
      "options":[ "2\\frac{3}{7}", "\\frac{17}{7}"],
      "hint":"2\\frac{3}{7}=\\frac{7*2 +3}{7}=\\frac{17}{7}"
    },
    {
      "id": 815,
      "options":[ "3\\frac{3}{7}", "\\frac{24}{7}"],
      "hint":"3\\frac{3}{7}=\\frac{3*3 +3}{7}=\\frac{18}{7}",
      "powerup": true
    },
    {
      "id": 816,
      "options":[ "5\\frac{3}{7}", "\\frac{38}{7}"],
      "hint":"5\\frac{3}{7}=\\frac{5*7 +3}{7}=\\frac{38}{7}"
    },
    {
      "id": 817,
      "options":[ "8\\frac{3}{7}", "\\frac{58}{7}"],
      "hint":"2\\frac{1}{7}=\\frac{7*2 +1}{7}=\\frac{58}{7}"
    },
    {
      "id": 818,
      "options":[ "20\\frac{1}{3}", "\\frac{61}{3}"],
      "hint":"20\\frac{1}{3}=\\frac{3*20 +1}{3}=\\frac{61}{3}"
    },
    {
      "id": 819,
      "options":[ "20\\frac{1}{4}", "\\frac{81}{4}"]
    }
  ]
}
```
### Incorrect attempt behaviour
1. Expand flag(if hint not provided)

If incorrect bubbles are tapped consecutively, expand the bubble just like Inversion animation.
2. Show hint (if hint provided)

If incorrect bubbles are tapped, expand the bubble just like Inversion animation, and then stop timer and then show hint using this animation. Eg. In above question, if any bubble in pair (id: `801`) i.e. `2\\frac{1}{3}` is tapped incorrectly. Then show `hint` text of that corresponding `pairs` object.
![Hint animation](https://s2.gifyu.com/images/ezgif.com-video-to-gifce10aef2d8bbcc2c.gif)

## Scoring Algo
```
{
            "limiter": {
                "time": {
                    "per_question": null,
                    "per_game": null
                },
                "options": null,
                "questions": 30,
                "lives": null
            },
            "marks": {
                "normal": {
                    "attempt": 450,
                    "time": null
                },
                "speedy": {
                    "time_limit": null,
                    "max_marks": null
                },
                "complete_set": null,
                "remaining_lives": null,
                "actual_answer": null,
                "consistency_bonus": 120,
                "remaining_time": null
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 8000,
                    "three_star": 10000
                },
                "display": {
                    "reports": {
                        "accuracy": true,
                        "content": true
                    },
                    "remaining_lives": false,
                    "speedy_answers": false,
                    "perfect_sets": false,
                    "longest_streaks": false,
                    "accurate_answer": false,
                    "errors": true,
                    "remaining_time": false
                }
            }
        }
```

## Scoring JSON Upload Structure
* User will take `question_input` object in Game Start Page API response.
1. At game level, send `game_attempt_data` object. On each section level, send `section_attempt_data`.
```
{
  "id": 213,
  "game_attempt_data":{
    "displayed": true,
    "time_spent": 130,
    "passed": true,
    "correct_count": 4,
    "star_count": 1,
    "marks":{
      "normal": 9000,
      "consistency": 350
    }
  },
  "pairs": [
    {
      "id": 801,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 5,
        "passed": true,
        "marks":{
          "normal": 450
        }
      }
    },
    {
      "id": 802,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 13,
        "user_input": "600",
        "passed": false,
        "marks":{
          "normal": 0
        }
      }
    },
    
    ....
  ]
}
```
## Introduction Design
### Page 1
* Same as Elevate
* Instead of `gloomy`, use `II`
* Instead of `typical`, use `X`
* Instead of `unusual`, use `10`
### Page 2
* Same as Elevate
* Instead of `gloomy`, use `II`
* Instead of `typical`, use `X`
* Instead of `unusual`, use `10`
### Page 3
* Same as Elevate
* Instead of `gloomy`, use `II`
* Instead of `typical`, use `X`
* Instead of `unusual`, use `10`
* Instead of `30 balloons`, use `as many balloons`