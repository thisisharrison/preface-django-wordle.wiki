# CSS

## Key Points: [Custom CSS file](../blob/master/project/static/css/custom.css)

1. Guess Distribution

- Apply inline css to set the width. If `0` distribution, it should still have some width (`7%`).
- Pass `max_value` (the max guess distribution) and use `widthratio` to calculate the `width` of the bar. 
- More info: [https://www.kite.com/python/docs/django.template.defaulttags.widthratio](https://www.kite.com/python/docs/django.template.defaulttags.widthratio)


```html
{% widthratio v max_value 100 as width %}

{% if width != '0' %}
    <div class="graph-bar align-right highlight" style="width: {{width}}%">
        <div class="num-guesses">{{v}}</div>
    </div>
{% else %}
    <div class="graph-bar align-right highlight" style="width: 7%">
        <div class="num-guesses">{{v}}</div>
    </div>
{% endif %}
```

2. Use variables

```css
:root {
    --brand-color: rgb(40, 151, 188);
}
td.present {
    background-color: var(--color-present);
    border-color: var(--color-present);
}
```

3. Change input fields

```css
.tile input {
    border: none;
    background: transparent;
    text-transform: uppercase;
    user-select: none;
    box-sizing: border-box;
    padding: 0;
}
.tile input:focus {
    outline: none;
}
```

4. Add animation

```css
.toast {
    -webkit-animation: fadeinout 6s ease-in-out forwards;
    animation: fadeinout 6s ease-in-out forwards;
    opacity: 0;
}

@-webkit-keyframes fadeinout {
    10% {
        opacity: 1;
    }
}

@keyframes fadeinout {
    10% {
        opacity: 1;
    }
}
```

5. Mobile responsive

```css
@media only screen and (min-device-width: 375px) and (max-device-width: 812px) and (-webkit-min-device-pixel-ratio: 3) {
    .tile {
        width: 40px;
        height: 40px;
    }
}
```

6. Use flexbox

7. Make everything uppercase through CSS

8. Use your custom font files 

```css
@font-face {
    font-family: GalanoGrotesque;
    font-style: normal;
    font-weight: 400;
    src: url("../font/GalanoGrotesqueRegular.otf") format("opentype");
}
```