Simple steps to send notification via LINE:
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


References

* User has to generate token from line notify website.

[สร้าง Line notify ด้วยภาษา Python โดยใช้ PyCharm](https://medium.com/@pattanapong.sriph/สร้าง-line-notify-ด้วยภาษา-python-โดยใช้-pycharm-867de316ced0) \
[LINE Notify API Document](https://notify-bot.line.me/doc/en/) <br>

* When user give permission on our site, we can get the token of user.

[ใช้งาน LINE Notify Service](https://www.tutor4dev.com/article/2017-11-24-line-notify-service)

* Send notification to user as a scheduled task (need to run server first)

[Python Django Tutorial | CRON Job | Schedule Task Run at Specific Time](https://www.youtube.com/watch?v=MDjVZ6KIUic)
