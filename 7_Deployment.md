# Deployment

## Heroku

### Benefits: 
- It's free and quick to setup
- Latest python runtime available 

### Cons: 
- Server sleeps when there's inactivity
- Server is based in United States so it's a bit slow for HK traffic
- Database 10000 row limit in the free plan


## Steps

1. Install `git` if you don't already have it 
2. Install [`homebrew`](https://brew.sh/)
3. Install [heroku-cli](https://devcenter.heroku.com/articles/heroku-cli)
4. Create [Heroku Account](https://devcenter.heroku.com/)
5. Follow these guides:
   1. [https://realpython.com/django-hosting-on-heroku/](https://realpython.com/django-hosting-on-heroku/)
   2. [https://medium.com/@hdsingh13/deploying-django-app-on-heroku-with-postgres-as-backend-b2f3194e8a43](https://medium.com/@hdsingh13/deploying-django-app-on-heroku-with-postgres-as-backend-b2f3194e8a43)

6. Key things from these guides: 
   1. Update the following in your [settings.py](../blob/master/project/project/settings.py)

```py
import environ

# Gets the DEBUG variable in Heroku
env = environ.Env(DEBUG=(bool, False))
env_file = os.path.join(BASE_DIR, ".env")

# Read the .env file in development
if os.path.isfile(env_file):
    env.read_env(env_file)


SECRET_KEY = env("SECRET_KEY")

DEBUG = env("DEBUG")

# Required fields for CORs and CSRF security purposes
ALLOWED_HOSTS = ["*", "localhost", "127.0.0.1", "APP_NAME.herokuapp"]
CSRF_TRUSTED_ORIGINS = ["https://APP_NAME.herokuapp.com"]

# Serve static data
MIDDLEWARE = [
    ...
    "whitenoise.middleware.WhiteNoiseMiddleware",
]

# Nice bonus if you want the timer to follow HKT 
TIME_ZONE = "Asia/Hong_Kong"

...

# Serve static data
STATICFILES_STORAGE = "whitenoise.storage.CompressedManifestStaticFilesStorage"

...

# Uses heroku's postgreSQL
import django_heroku

django_heroku.settings(locals())
```

   1. Deployment Checklist:
      1. Heroku config vars has these variables

        [[/images/config.png|config]]

      2. You have done all the things when you set up development. 

        ```shell
        python manage.py makemigrations
        python manage.py migrate
        python manage.py collectstatic
        ```

      3. You have added, committed everything. 

        ```shell
        git add .
        git commit -m "ready to deploy!"
        ```

      4. You create a superuser and seed the database in heroku environment.
         1. How to seed data? [link](../blob/master/project/wordle_app/seed.py)

        ```shell
        heroku run bash
        # cd into the directory of manage.py
        python manage.py createsuperuser
        # fill the required fields
        python manage.py shell
        # if you have provided seed data, run it
        from wordle_app.seed import StartGame
        StartGame.reset_game()
        ```

      5. Run `heroku local` to check if any issues first.