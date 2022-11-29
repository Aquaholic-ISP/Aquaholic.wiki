## django-crontab (Local development)
1. Install django-crontab
> ```
> pip install django-crontab
> ```

2. Add this to your INSTALLED_APPS in settings.py

> ```
> INSTALLED_APPS = (
>     'django_crontab',
>     ...
> )
> ```
3. Create cron.py in the same directory as views and models for your application.
4. In cron.py, add a task that you want to repeat in a function.

> ```
> def tasks():
>   # ex. send notification
>   pass
> ```
5. Add the following line in settings.py. 
> ```
> CRONJOBS = [
>     ('*/5 * * * *', 'your_app_name.cron.tasks')
> ]
> ```
> '*/5 * * * *' represents every five minutes. You can change it to any time interval that you wants.
> For example, 
> ```
> CRONJOBS = [
>     ('*/1 * * * *', 'your_app_name.cron.tasks')
> ]
> ```
> The code above will run the task every 1 minute.
5. Then, add your cronjob.
> ```
> python manage.py crontab add
> ```

6. Show current active jobs of this project.

> ```
> python manage.py crontab show
> ```
7. Then, you can run the server and wait to see the result.


If you want to remove your cron job, run the below command.
```
python manage.py crontab remove
```
## cron-job.org (Deployment)
1. Create a url that calls a view that do the same tasks as in cron.py.
2. Visit this [cron-job.org](https://cron-job.org/en/).
3. Fill out the url who want to send a get request to.
4. Specify the time interval for the execution
5. Save

## References
[Django cron job tutorial](https://www.youtube.com/watch?v=8Ujs7AyE2as) \
[django-crontab - PyPI](https://pypi.org/project/django-crontab/)\
[cron-job.org](https://cron-job.org/en/)