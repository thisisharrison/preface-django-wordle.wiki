# Utilities

## Questions

### Game

- What information do we need? And how do we structure it? 
- How do we convert attempts (eg. `melon,apple,hello,world`) into useful data for the templates to render or the view the process?
- How do we convert game data to stats?

### Time

- When do we compare time?
- How do we compare time? 

## [Attempt List and Keyboard List](../blob/project/wordle_app/utils.py)

1. Convert today's word into a dictionary

```py
{0: 'w', 1: 'o', 2: 'r', 3: 'l', 4: 'd'}
```

2. Convert all attempts into a list of list of tuples. Tuples of character and state, List of one attempt, and a List to contain all attempts.

```py
[[('h', 'absent'),
  ('e', 'absent'),
  ('l', 'present'),
  ('l', 'correct'),
  ('o', 'present')],
 [('w', 'correct'),
  ('o', 'correct'),
  ('r', 'correct'),
  ('l', 'correct'),
  ('d', 'correct')]]
```

3. Convert to attempts to a unique dictionary. **Important:** A better result should override a poorer result. Eg. The `o` above in `hello` is `present` and then it's `correct`. So the result of this should be `o` is `correct` not `present`.

```py
{'d': 'correct',
 'e': 'absent',
 'h': 'absent',
 'l': 'correct',
 'o': 'correct',
 'r': 'correct',
 'w': 'correct'}
```

1. Convert unique dictionary to keyboard list. Keyboard is 3 rows so it's a list of 3 lists. Use `OrderedDict` to persist ordering if you need to.

```py
[OrderedDict([('q', ''),
              ('w', 'correct'),
              ('e', 'absent'),
              ('r', 'correct'),
              ('t', ''),
              ('y', ''),
              ('u', ''),
              ('i', ''),
              ('o', 'correct'),
              ('p', '')]),
 OrderedDict([('a', ''),
              ('s', ''),
              ('d', 'correct'),
              ('f', ''),
              ('g', ''),
              ('h', 'absent'),
              ('j', ''),
              ('k', ''),
              ('l', 'correct')]),
 OrderedDict([('z', ''),
              ('x', ''),
              ('c', ''),
              ('v', ''),
              ('b', ''),
              ('n', ''),
              ('m', '')])]
```

## [Time](../blob/project/wordle_app/utils.py)

1. Find the `next_game_time`. We need it for the timer. 
2. Calculate if two dates are the same. **Be careful:** Database time `DateTimeField` is UTC, so you need to use `timezone.localtime` to convert back to Hong Kong time. 