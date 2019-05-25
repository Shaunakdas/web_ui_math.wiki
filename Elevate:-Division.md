## Chapters
### Knowing your numbers (CBSE)
#### Highest and smallest numbers
#### Roman Numerals
### Playing with numbers
#### HCF, LCM
#### Prime Factorization
#### Adding mixed fractions
#### Place Value Table
### Algebraic Expressions
#### Factors of term
#### Coefficients
#### Addition and subtraction of algebraic expressions
### Exponents and Powers
#### Exponents
#### Laws of Exponents
#### Decimal Number system
#### Percentage
## Input
* Option Range : 2 to 5
### Fields :
* `time` : _(seconds)_ `total` -> Total time allotted for this game. 
* `block_count`: Total blocks count which will be shown in right hand top side
#### `section object`
* `question`: Question Text on top
* `mode` : Doesn't affect UI. Will only impact on how to calculate final answer in the middle of screen.
* `hint`: **Optional** if the user submits wrong answer 
#### `option object`
* `display` : Display Text of each option
* `value` : blocks can be matched with matching keys. _Note: Before beginning game, you should randomize the faces of blocks so that blocks are not matched_
* `type` : `int` for integer element; `math` for math element -> `Needed for calculating user's final answer`
### Examples
#### Normal addition and multiplication of integers
```
{
  "id": 224,
  "title":"Division",
  "lives": 3,
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "id": 601,
      "mode": "addition",
      "question":"3300\\n divided by 11",
      "answer": "33",
      "hint":"\\frac{3300}{11}=\\frac{300*11}{11}=300",
      "options": [
          {
            "id" : 60101,
            "type": "int",
            "display": "100",
            "value":100
          },
          {
            "id" : 60102,
            "type": "int",
            "display": "10",
            "value":10
          },
          {
            "id" : 60103,
            "type": "int",
            "display": "5",
            "value":5
          },
          {
            "id" : 60104,
            "type": "int",
            "display": "1",
            "value":1
          }
        ]
    },
    {
      "id": 602,
      "mode": "multiplication",
      "question":"48",
      "answer": "48",
      "options": [
          {
            "id" : 60105,
            "type": "int",
            "display": 2,
            "value":2
          },
          {
            "id" : 60106,
            "type": "int",
            "display": "3",
            "value":3
          },
          {
            "id" : 60107,
            "type": "int",
            "display": "5",
            "value":5
          }
        ]
    }
  ]
}
```
* Answer to above section#1 : `100` tapped once OR `10` tapped ten times 
* Answer to above section#2 : `2` tapped four times and `3` tapped once 
#### Addition of algebraic expressions
```
{
  "title":"Division",
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "mode": "addition",
      "question":"3300\\n divided by 11",
      "answer": "33",
      "options": [
          {
            "id" : 1,
            "type": "int",
            "display": "100",
            "value":"100"
          },
          {
            "id" : 2,
            "type": "int",
            "display": "10",
            "value":"10"
          },
          {
            "id" : 3,
            "type": "int",
            "display": "5",
            "value":"5"
          },
          {
            "id" : 4,
            "type": "int",
            "display": "1",
            "value":"1"
          }
        ]
    },
    {
      "mode": "addition_algebra",
      "question":"(2 + x) + (x + y)",
      "answer": "2 + 2x + y",
      "options": [
          {
            "id" : 1,
            "type": "int",
            "display": "1",
            "value":"1"
          },
          {
            "id" : 2,
            "type": "math",
            "display": "x",
            "value":"x"
          },
          {
            "id" : 3,
            "type": "math",
            "display": "y",
            "value":"y"
          }
        ]
    }
  ]
}
```
* Answer to above section#2 : `1` tapped twice, `x` tapped twice and `y` tapped once. 
### FinalAnswerCalculation
* For different modes, the UI behaviour will be exactly the same. The only part that will change is the way to calculate the final answer to be calculated as user input. So I want it to be 
```
enum DivisionOptionType
{
    int = 0,
    math =1,
    fraction = 2
}
public class DivisionOption
{
    public int id;
    public string id;
    public DivisionOptionType type;
    public string display;
    public string value;
    public int tapped = 0;
}
string calculateUserAnswer(ArrayList<DivisionOption> divisionOptions, string sectionMode)
 {
     switch (sectionMode)
      {
          case "addition":
            int finalAnswer = 0
            foreach (DivisionOption option in divisionOptions)
              {
                   finalAnswer = finalAnswer + Int32.Parse(option.value)
              }
            return finalAnswer.ToString();
            break;
          case "multiplication":
            int finalAnswer = 0
            foreach (DivisionOption option in divisionOptions)
              {
                   finalAnswer = finalAnswer*Int32.Parse(option.value)*option.tapped
              }
            return finalAnswer.ToString();
            break;
          case "multiple_addition":
            int finalAnswer = 0
            foreach (DivisionOption option in divisionOptions)
              {
                   finalAnswer = finalAnswer + Int32.Parse(option.value)*option.tapped
              }
            return finalAnswer.ToString();
            break;
          case "multiplication_factor":
            string finalAnswer = ""
            foreach (DivisionOption option in divisionOptions)
              {
                   for (int i = 1; i < option.tapped; i++)
                   {
                        finalAnswer = finalAnswer + option.value + " \\times "; 
                   }
     
              }
            // Maybe remove the trailing \\times :-P
            return finalAnswer;
            break;
          case "multiplication_long":
            string finalAnswer = ""
            foreach (DivisionOption option in divisionOptions)
              {
                   for (int i = 1; i < option.tapped; i++)
                   {
                        finalAnswer = finalAnswer + option.value + " \\times "; 
                   }
     
              }
            // Maybe remove the trailing \\times :-P
            return finalAnswer;
            break;
          case "addition_roman_left":
            string finalAnswer = ""
            foreach (DivisionOption option in divisionOptions)
              {
                   for (int i = 1; i < option.tapped; i++)
                   {
                        finalAnswer = finalAnswer + option.value; 
                   }
     
              }
            return finalAnswer;
            break;
          case "addition_roman_right":
            string finalAnswer = ""
            foreach (DivisionOption option in divisionOptions)
              {
                   for (int i = 1; i < option.tapped; i++)
                   {
                        finalAnswer = option.value + finalAnswer; 
                   }
     
              }
            return finalAnswer;
            break;
          case "multiplication_expansion":
            string finalAnswer = ""
            foreach (DivisionOption option in divisionOptions)
              {
                if (option.tapped > 0){
                  finalAnswer = finalAnswer + option.tapped + " \\times " + option.value + " + ";
                }
                  
     
              }
            // Maybe remove the trailing + :-P
            return finalAnswer;
            break;
          case "multiplication_factor_exponent":
            string finalAnswer = ""
            foreach (DivisionOption option in divisionOptions)
              {
                   finalAnswer = finalAnswer + "{"+ option.value.toString() + "}^{" + option.tapped.toString() + "} \\times "; 
              }
            // Maybe remove the trailing \\times :-P
            return finalAnswer;
            break;
          case "addition_algebra":
            //I will add more switch statements and similarly their calculation logics
            break;
          default:
            return ""
            break;
      }
 }
```
## Mode Examples
### 1. Multiplication
```
{
  "title":"Division",
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "mode": "multiplication",
      "question":"What is the square of 10?",
      "answer": "100",
      "options": [
          {
            "id" : 1,
            "type": "int",
            "display": "2",
            "value":"2"
          },
          {
            "id" : 2,
            "type": "int",
            "display": "3",
            "value":"3"
          },
          {
            "id" : 3,
            "type": "int",
            "display": "5",
            "value":"5"
          },
          {
            "id" : 4,
            "type": "int",
            "display": "7",
            "value":"7"
          }
        ]
    }
  ]
}
```
#### Code Snippet
```
          case "multiplication_factor":
            string finalAnswer = 1
            foreach (DivisionOption option in divisionOptions)
              {
                   for (int i = 1; i < option.tapped; i++)
                   {
                        finalAnswer = finalAnswer*Int32.Parse(option.value); 
                   }
     
              }
            // Maybe remove the trailing \\vartimes :-P
            return finalAnswer.ToString();
            break;
```

### 2. Multiplication Factor
![Multiplication Factor](https://i.ibb.co/rcfyqfM/Screen-Shot-2019-04-19-at-12-23-06-PM.png)
```
{
  "title":"Division",
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "mode": "multiplication_factor",
      "question":"Express 100 in terms of factor",
      "answer": "2 \\vartimes 2 \\vartimes 5 \\vartimes 5",
      "options": [
          {
            "id" : 1,
            "type": "int",
            "display": "2",
            "value":"2"
          },
          {
            "id" : 2,
            "type": "int",
            "display": "3",
            "value":"3"
          },
          {
            "id" : 3,
            "type": "int",
            "display": "5",
            "value":"5"
          },
          {
            "id" : 4,
            "type": "int",
            "display": "7",
            "value":"7"
          }
        ]
    }
  ]
}
```
#### Code Snippet
```
          case "multiplication_factor":
            string finalAnswer = ""
            foreach (DivisionOption option in divisionOptions)
              {
                   for (int i = 1; i < option.tapped; i++)
                   {
                        finalAnswer = finalAnswer + option.value + " \\vartimes "; 
                   }
     
              }
            // Maybe remove the trailing \\vartimes :-P
            return finalAnswer;
            break;
```

### 3. Multiplication Factor Exponent
![Multiplication Factor Exponent](https://i.ibb.co/6vdRXdW/Screen-Shot-2019-04-19-at-12-23-10-PM.png)
```
{
  "title":"Division",
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "mode": "multiplication_factor_exponent",
      "question":"Express 100 in terms of exponents of prime factor",
      "answer": "{2}^{2} \\vartimes {5}^{2}",
      "options": [
          {
            "id" : 1,
            "type": "int",
            "display": "2",
            "value":"2"
          },
          {
            "id" : 2,
            "type": "int",
            "display": "3",
            "value":"3"
          },
          {
            "id" : 3,
            "type": "int",
            "display": "5",
            "value":"5"
          },
          {
            "id" : 4,
            "type": "int",
            "display": "7",
            "value":"7"
          }
        ]
    }
  ]
}
```
#### Code Snippet
```
          case "multiplication_factor_exponent":
            string finalAnswer = ""
            foreach (DivisionOption option in divisionOptions)
              {
                   finalAnswer = finalAnswer + "{"+ option.value.toString() + "}^{" + option.tapped.toString() + "} \\vartimes "; 
              }
            // Maybe remove the trailing \\vartimes :-P
            return finalAnswer;
            break;
```
### Incorrect attempt behaviour
1. Show correct answer(if hint not provided)

If an wrong answer is submitted, Show the correct answer just like the Division animation.

2. Show hint (if hint provided)

If an wrong answer is submitted, Show the correct answer just like the Division animation, then show hint using this animation.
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
                "questions": 7,
                "lives": 3
            },
            "marks": {
                "normal": {
                    "attempt": 960,
                    "time": null
                },
                "speedy": {
                    "time_limit": 5,
                    "max_marks": 120
                },
                "complete_set": null,
                "remaining_lives": 1250,
                "actual_answer": null,
                "consistency_bonus": null,
                "remaining_time": null
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 9000,
                    "three_star": 11000
                },
                "display": {
                    "reports": {
                        "accuracy": true,
                        "content": true
                    },
                    "remaining_lives": true,
                    "speedy_answers": true,
                    "perfect_sets": false,
                    "longest_streaks": false,
                    "accurate_answer": false,
                    "errors": false,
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
  "id": 224,
  "game_attempt_data":{
    "displayed": true,
    "time_spent": 130,
    "passed": true,
    "correct_count": 4,
    "star_count": 1,
    "marks":{
      "normal": 9000,
      "remaining_lives": 1250
    }
  },
  "sections": [
    {
      "id": 601,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 22,
        "user_input": "30",
        "passed": true,
        "marks":{
          "normal": 900
        }
      },
      "items": [
          {
            "id": 60101,
            "option_attempt_data":{
              "tap_count": 0
            }
          },
          {
            "id": 60102,
            "option_attempt_data":{
              "tap_count": 3
            }
          },
          {
            "id": 60103,
            "option_attempt_data":{
              "tap_count": 0
            }
          },
          {
            "id": 60104,
            "option_attempt_data":{
              "tap_count": 0
            }
          }
        ]
    },
    {
      "id": 602,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 13,
        "user_input": "24",
        "passed": false,
        "marks":{
          "normal": 0
        }
      },
      "items": [
          {
            "id": 60105,
            "option_attempt_data":{
              "tap_count": 3
            }
          },
          {
            "id": 60106,
            "option_attempt_data":{
              "tap_count": 1
            }
          },
          {
            "id": 60107,
            "option_attempt_data":{
              "tap_count": 0
            }
          }
        ]
    },
    
    ....
  ]
}
```
## Introduction Design
### Page 1
* Same as Elevate
* Instead of `36`, use `Expand`
* Instead of `DIVIDED BY 3`, use `78`
* Instead of `wistful`, use `21`
* Instead of `Divide each item by the amount beneath it`, use `Express each item at the top`
### Page 2
* Same as Elevate
### Page 3
* Same as Elevate
### Page 4
* Same as Elevate