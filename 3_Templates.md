# Templates

## Identify Components in the wireframe

[[/images/template.png|template]]

1. ## Header
   1. Render links conditionally based on authenticated status

2. ## Table
   1. ## Attempt List
      1. Use the [Utilities](4_Utilities.md) to get `attemtps_list` and add to `context`
   
   2. ## Table Form
      1. Conditionally render this form. If user has `won`, do not show it. If user has `loss`, do not show it. 
      2. Use widgets for advanced version but simple input field would do. 

   3. ## Remaining Attempts
      1. Calculate the remaining attempts

```py
if len(attempts_list) >= 1:
    range(6 - len(attempts_list))
else:
    range(6)
```

3. ## Keyboard
   1. Use the [Utilities](4_Utilities.md) to get `keyboard_list` and add to `context`

## Create Form (Easy)

### [forms.py](../blob/master/project/wordle_app/forms.py)

1. `AttemptForm` shows an easy implementation.
2. `clean` should validate: 
   1. Word is 5 letter long
   2. It is a valid word
   3. User is not submitting a form for a game that is already over

## Create Widget components (Advanced)

### [forms.py](../blob/master/project/wordle_app/forms.py)

[[/images/widget.png|widget]]

1. `AttemptClassForm`: defined `field_class` for `attempts` to use `AttemptMultiValueField`
   
2. `AttemptMultiValueField`: defined the widget to display this field is `AttemptMultiValueWidget`
   1. Provides a `compress` method which joins the input in a string
   
3. `AttemptMultiValueWidget`: is a `MultiWidget`. Its' widgets is a custom widget called `MyWidget`
   1. Provides a `decompress` method which expands input back to a list

4. `MyWidget`: loads a [template](../blob/master/project/templates/wordle_app/table/widget_template.html). This template already has all the `html` for a single cell

```html
<td>
    <div class="tile">
        <input type="text" maxlength="1" name="{{ widget.name }}" {% if widget.value %} value="{{ widget.value|stringformat:'s' }}" {% endif %} {% include "django/forms/widgets/attrs.html" %}/>
    </div>
</td>

```