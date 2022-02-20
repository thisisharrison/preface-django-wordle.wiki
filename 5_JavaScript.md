# JavaScript 

## Questions

- Where do we need JavaScript? 
- What are dynamically changing? 
- What are some examples of interactions?

## Filling the form

### [`keyboard.js`](../blob/master/project/static/javascript/keyboard.js)

- Event listeners for keydown
- Accept inputs from a-z and A-Z
- Accept Backspace and Enter
- Traverse `inputs`: 
  - Add focus
  - Mutate the value

## Timer

### [`Timer script`](../blob/master/project/templates/wordle_app/index.html)

- To read django variables passed from views within JS, use the [`safe`](https://docs.djangoproject.com/en/4.0/ref/templates/builtins/#std:templatefilter-safe) filter.

```js
{% for message in messages %}
    data = {{ message | safe }}
{% endfor %}
```

- Pass seconds from view to template, i.e. `datetime.timedelta.seconds`
- Use `setInterval` to subtract the seconds
- Use `modulo` to calculate hour, minute, seconds. Gives you the remainder after divided by seconds, minute in seconds, hour in seconds

```js
const hr = Math.floor((data % (60 * 60 * 24)) / (60 * 60));
```

- Format the numbers, eg. if there are 9 seconds left, it's `09` not `9`.
- Use DOM manipulation (`createElement`, `appendChild`, `innerText`, `removeChild`)
- Don't forget to `clearInterval`

## Share button

[_index_script.html](../blob/master/project/templates/wordle_stat/_index_script.html)

```
Preface Wordle Feb 14, 2022 4 / 6

🟩🟩⬛⬛⬛
🟩🟩⬛⬛🟨
🟩🟩🟨🟨⬛
🟩🟩🟩🟩🟩
```

- From `attempts_list` convert it into emojis. What user shares is a string separated by newlines `\n`
- Create a `textarea` to store the text. Remove it after coping
  - Copying involves: 

```js
element.select(); // selecting
document.execCommand("copy"); // coping
```