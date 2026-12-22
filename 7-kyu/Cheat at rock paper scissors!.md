https://www.codewars.com/kata/57e141ad8a8b8d4d150004f6

## Python
```py
import random

def r_p_s_cheat(choice):
    rules = {
        'rock': ['paper', 'scissors'],
        'paper': ['scissors', 'rock'],
        'scissors': ['rock', 'paper']
    }
    if random.random()<.9:
        return rules[choice][0]
    else:
        return rules[choice][1]
```