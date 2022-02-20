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

env = environ.Env(DEBUG=(bool, False))
env_file = os.path.join(BASE_DIR, ".env")

if os.path.isfile(env_file):
    env.read_env(env_file)


SECRET_KEY = env("SECRET_KEY")

DEBUG = env("DEBUG")

ALLOWED_HOSTS = ["*", "localhost", "127.0.0.1", "APP_NAME.herokuapp"]
CSRF_TRUSTED_ORIGINS = ["https://APP_NAME.herokuapp.com"]

MIDDLEWARE = [
    ...
    "whitenoise.middleware.WhiteNoiseMiddleware",
]


TIME_ZONE = "Asia/Hong_Kong"

...

STATICFILES_STORAGE = "whitenoise.storage.CompressedManifestStaticFilesStorage"

...

import django_heroku

django_heroku.settings(locals())
```
