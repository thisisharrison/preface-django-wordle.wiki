# Views

## Overview

[[/images/flowchart.png|flowchart]]

## Routes

### `Account`

Built-in Django routes:

- `account/login`
- `account/logout`
- `account/signup`

Custom route to login a random user: 

- `account/random`

### `Game`

- [`/`](#homepage): homepage 
- [`game/new`](#new-game): create a new game
- [`game/<str:pk>`](#update-game): update or view a game

### `Stat`

- [`stat/`](#stats): view your stats

### Homepage

Traffic director

1. If user is not logged in, show the `create` view
2. If user is logged in, 
   1. If user has an unfinished game and it's today's game, redirect to that game's `update` view
   2. If user has an unfinished game and it has expired, redirect to `create` view
   3. If user has a finished game and it is today's game, redirect to `update` view with message of when next wordle is.

### New Game

1. After new game is created successfully, use `get_success_url` to direct user to update game
2. Use `get_context_data` to render an empty game.
3. Direct user to login once `form_valid` if user is not authenticated
4. Update form `player` to `self.request.user` if user is authenticated

### Update Game

1. **Messages**: Use message to pass data through session.
   1. Definition: one-time notification message (also known as “flash message”) to the user after processing a form or some other types of user input.
   2. Use it for: congrats, giving the answer

2. **Authenticated**: User should be logged in to make updates
   1. Use the `LoginRequiredMixin` or the `login_required()` decorator:

3. **Advanced**: Create a Mixin that checks Permission
   1. Add a `test_func` to see if the game's player id matches with request users id
   2. Add message and redirect if it's not user's game

### About New Game and Update Game

The Live Version uses Class Based View, Model Forms and Custom Widgets, but there are easier implementations: 

All the implementations should consider the cases in showed in `clean` [here](3_Templates#formspy).

1. **Easy**: Without form. HTML must have name. In the `request.POST` get the named values.

```html
<form method="post" action={% url ... %}>
    <input name="char-0" value="" >
    ...
</form>
```

```py
def game(request):
    char0 = request.POST.get("char-0")
    ...
```

2. **Easy**: Use function with form

```py
def game(request):
    form = forms.AttemptForm()
    if request.method == 'GET':
        ...
    else: 
        attempt = forms.AttemptForm(request.POST)
```

3. **Medium**: Use Class Based View with `get` and `post`

[Example](../blob/game/project/wordle_app/views.py)

```py
def get(self, request, *args, **kwargs):
    try:
        self.object = self.get_object()
        if self.object.player.id == request.user.id:
    except Http404:
        return redirect("wordle_app:homepage")

def post(self, request, *args, **kwargs):
    self.object = self.get_object()
    request.POST = request.POST.copy() # Needed because you'll mutate the request.POST
```

### Stats

Calculator

1. Finds all the games this request user has played

```py
games = request.user.games.all().order_by("-created_at")
```

2. Calculate the data fields and add to context

3. **Tricky**: Current Streak
   1. If user has no wins, return `0`
   2. If user's most recent game is today's game and user lost, return `0`
   
        | Day        | 1 | 2 | 3 | Today |
        |:-----------|:-:|:--|:-:|:------|
        | Win        | X | X |   |       |
        | Lose       |   |   |   | X     |
        | Unfinished |   |   | X |       |

   3. If user's most recent winning game is **not** yesterday's game, return `0`:

        | Day        | 1 | 2 | 3 | Today |
        |:-----------|:-:|:--|:-:|:------|
        | Win        | X | X |   |       |
        | Lose       |   |   | X |       |
        | Unfinished |   |   |   | X     |

        ```py
        # i: index of most recent win
        # streak: most recent win's date
        if i == 0: 
            # timezone.localtime(): gets today's local date
            # timedelta is greater than 1 meaning, user did not win yesterday's game
            if (timezone.localtime() - streak).days > 1:
                break
        ```
    
    4. If user's most recent winning game is yesterday's or today's game, start counting until a game lost is lost or unfinished:

        | Day        | 1 | 2 | 3 | Today |
        |:-----------|:-:|:--|:-:|:------|
        | Win        |   | X | X |       |
        | Lose       | X |   |   |       |
        | Unfinished |   |   |   | X     |

        ```py
        # previous winning day - current winning day must equal to 1
        if (streaks[i - 1] - streak).days == 1:
            stat_context["current_streak"] += 1
        else:
            break
        ```



4. **Tricky**: Max Streak
   1. When calculating max streak, after traversing all the wins, you need to check if the runner is greater than the max

        ```py
        if runner > max_count:
            max_count = runner
        ```