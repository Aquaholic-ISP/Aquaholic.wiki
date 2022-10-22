Authentication by using django-allauth package, there are simple steps to use allauth or look at [testauth](https://github.com/Aquaholic-ISP/Aquaholic/tree/testauth).

1. Create Line login channel in the [LINE Developers Console](https://developers.line.biz/console/register/line-login/channel/).

2. Configure setteings.py in django project.

```
INSTALLED_APPS = [
    "aquaholic.apps.AquaholicConfig",
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    'django.contrib.sites',
    "allauth",
    "allauth.account",
    "allauth.socialaccount",
    "allauth.socialaccount.providers.line",
]
```

3. Add authentication backend, site id, and login redirect URL in settings.py.

```
AUTHENTICATION_BACKENDS = [
    'django.contrib.auth.backends.ModelBackend',
    'allauth.account.auth_backends.AuthenticationBackend',
]

SITE_ID = 2
LOGIN_REDIRECT_URL = '/aquaholic/'
```
4. Add social account provider in settings.py, you will receive `client_id` and `secret` from Line login channel that you create in step 1.

```
SOCIALACCOUNT_PROVIDERS = {
    'line': {
              'APP': {
                  'client_id': 'YOUR_CHANNEL_ID',
                  'secret': 'YOUR_CHANNEL_SECRET'
              },
              "SCOPE": ['profile', 'openid', 'email']
          }
}
```

5. Create templates folder then inside folder create aquaholic folder and create file `index.html`.

```
{% load socialaccount %}
<html>
  <head>
    <title>Login page</title>
  </head>
  <body>
    {% if user.is_authenticated %}
        <h1>Welcome, {{ user.first_name }} !</h1>
    {% else %}
        <h1>Login Page</h1>
        <button onclick="document.location='{% provider_login_url 'line' %}'">
            Login with Line
        </button>
    {% endif %}
  </body>
</html>
```
6. Configure path in `urls.py`.

```
urlpatterns = [
    path('aquaholic/', include('aquaholic.urls')),
    path("admin/", admin.site.urls),
    path("accounts/", include('allauth.urls')),
    path('', TemplateView.as_view(template_name="aquaholic/index.html")),
]
```

7. Create superuser and go to http://127.0.0.1:8000/admin.

8. Add site in Sites table.

9. Add Social app in Social applications table, select Line to be provider.


## Reference
[Integrating LINE Login with your web app](https://developers.line.biz/en/docs/line-login/integrate-line-login/) <br>
[django-allauth documentation](https://django-allauth.readthedocs.io/en/latest/index.html) <br>
[ใช้งาน Django Login ด้วย Google OAuth API](https://stackpython.co/tutorial/django-login-google-oauth-api)