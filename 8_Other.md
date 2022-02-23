# Other Notes

## Database Limit

In Heroku, there's a 10000 row limit. We have 12K+ words from Wordle word list. 

We limit the words to play by slicing 8000 words, which is 21 years of words:

```py
for i, word in enumerate(words[0:8000]):
```

## Caching full word list

The above creates an issue. Because if we validate user's attempt with database, we'll be missing some words. 

So we can use store the word list on a private property in `Word`. And we'll use the list in property to validate, which will be much faster. To use it, we just have to `Word.valid_word('hello')`.

```py
class Word(models.Model):
    _word_list = load_word_list()
    
    @classmethod
    def valid_word(cls, word):
        return word in cls._word_list
```

## Custom Widget 

Need `FORM_RENDERER` and add `django.forms` to `INSTALLED_APPS` to use Custom Widgets. 

[https://stackoverflow.com/questions/45844032/django-templatedoesnotexist-in-case-of-a-custom-widget](https://stackoverflow.com/questions/45844032/django-templatedoesnotexist-in-case-of-a-custom-widget)

```py 
# settings.py
INSTALLED_APPS = [
    ...
    "django.forms",
    ...
]

FORM_RENDERER = "django.forms.renderers.TemplatesSetting"
```