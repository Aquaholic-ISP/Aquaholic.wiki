```
import requests


def send_notification(message):
    url = 'https://notify-api.line.me/api/notify'
    token = '1HC90jmVLAXe1HUGcqzvoEu9aaXMqMw1fTgH2UrNGKV'
    headers = {'content-type': 'application/x-www-form-urlencoded',
               'Authorization': 'Bearer ' + token}

    r = requests.post(url, headers=headers, data={'message': msg})
    print(r.text)


if __name__ == "__main__":
    msg = "Make sure to drink 200 ml to reach your goal"
    send_notification(msg)
```


Reference

[สร้าง Line notify ด้วยภาษา Python โดยใช้ PyCharm](https://medium.com/@pattanapong.sriph/สร้าง-line-notify-ด้วยภาษา-python-โดยใช้-pycharm-867de316ced0)
[LINE Notify API Document](https://notify-bot.line.me/doc/en/)
