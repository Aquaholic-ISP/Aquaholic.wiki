## Way 1: User has to generate token from line notify website.  
1. Add friend with LINE Notify.
2. Developers can generate token from this [link](https://notify-bot.line.me/en/). When users login using OAuth, the token can be accessed using access_token according to [LINE Notify API Document](https://notify-bot.line.me/doc/en/). 
3. In your python IDE, write the code below.
```
import requests


def send_notification(message):
    url = 'https://notify-api.line.me/api/notify'
    token = 'the generated token'
    headers = {'content-type': 'application/x-www-form-urlencoded',
               'Authorization': 'Bearer ' + token}

    r = requests.post(url, headers=headers, data={'message': message})
    print(r.text)


if __name__ == "__main__":
    msg = "Make sure to drink 200 ml to reach your goal"
    send_notification(msg)
```
4. When run the code, LINE Notify will send the message to you.

![IMG_4789](https://user-images.githubusercontent.com/92819559/195993608-aa1c6e3c-bad7-45fa-858a-b1155b9a7754.PNG)

## Way 2: When user give permission on our site, we can get the token from user.
1. First, developers need to create [Line Notify service](https://notify-bot.line.me/my/services/) of his own application to get the client ID and client secret.
2. While creating the service, developers have to specify the redirect_uri/callback url, which is the url that will be called after users allow notification from line authorization page.
3. Then, somewhere in your code, redirect user to the link below.
```
url = "https://notify-bot.line.me/oauth/authorize?response_type=code&client_id=**your_service_client_id**&redirect_uri=**your_callback_url**&scope=notify&state=testing123"
```
4. After, users authorize notification, they will be brought to your redirect_uri/callback url where you will have to get the code.

Example:
```
class NotificationCallback(generic.DetailView):
    """A class that handles the callback after user authorize notification."""

    def get(self, request, *args, **kwargs):
        code = request.GET['code'] # get the code
```

5. Once, you have the code, you need to generate the access token via this function.
```
def get_access_token(code):
    api_url = "https://notify-bot.line.me/oauth/token"
    content_type = "application/x-www-form-urlencoded"

    grant_type = "authorization_code"
    code = code
    redirect_uri = your_callback_url
    client_id = your_service_client_id
    client_secret = your_service_client_secret
    headers = {'Content-Type': content_type}
    data = {
        "grant_type": grant_type,
        "code": code,
        "redirect_uri": redirect_uri,
        "client_id": client_id,
        "client_secret": client_secret
    }
    r = requests.post(api_url, headers=headers, data=data)
    return r.json()['access_token']
```

Example when calling the function:
```
class NotificationCallback(generic.DetailView):
    """A class that handles the callback after user authorize notification."""

    def get(self, request, *args, **kwargs):
        code = request.GET['code'] # get the code
        token = get_access_token(code) # get the access token
```
6. Now, you are ready to send notification. The only thing you have to do is put the token in the function below.

```
def send_notification(message, token):
    url = 'https://notify-api.line.me/api/notify'
    token = token
    headers = {'content-type': 'application/x-www-form-urlencoded',
               'Authorization': 'Bearer ' + token}

    r = requests.post(url, headers=headers, data={'message': message})
    return r.json()['status']
```
Example when calling the function:
```
class NotificationCallback(generic.DetailView):
    """A class that handles the callback after user authorize notification."""

    def get(self, request, *args, **kwargs):
        code = request.GET['code'] # get the code
        token = get_access_token(code) # get the access token
        send_notification("Hello", token) # send the notification 🎉
```


References

* User has to generate token from line notify website.

[สร้าง Line notify ด้วยภาษา Python โดยใช้ PyCharm](https://medium.com/@pattanapong.sriph/สร้าง-line-notify-ด้วยภาษา-python-โดยใช้-pycharm-867de316ced0) \
[LINE Notify API Document](https://notify-bot.line.me/doc/en/) <br>

* When user give permission on our site, we can get the token of user.

[ใช้งาน LINE Notify Service](https://www.tutor4dev.com/article/2017-11-24-line-notify-service)

* Send notification to user as a scheduled task (need to run server first)

[Python Django Tutorial | CRON Job | Schedule Task Run at Specific Time](https://www.youtube.com/watch?v=MDjVZ6KIUic)
