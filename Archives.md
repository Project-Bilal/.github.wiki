### References

Old docs and sites

- [Link to old Backlog](https://trello.com/b/BHtURwAd/fullstack)
- [Original brainstorming doc](https://docs.google.com/document/d/15pIAj9tXyEhCzW9Vbl2F_SZQwYg7CyIqy3obr4KGlvc/edit)
- [Old microcontroller doc](https://docs.google.com/document/d/1i6V_0X7Eg-1X6l9PClVD-AhO147w2ncWwDb1xNI4U6s/edit#)
- [Pi image](https://drive.google.com/file/d/19ubEPpZGOxZk_-FvAbLJX6qpDgqnZgh1/view?usp=share_link)
- [How to install manually on pi](https://docs.google.com/document/d/19OCriQ7RcWNi0dteq-AXgDtFewKo98qDYCD90DN1rA0/edit?usp=share_link)
- [Google Home Styling Folder](https://drive.google.com/drive/u/0/folders/10LCtBMDc6mYGKUpyX6A1ao0CDsP4wolP)

### data.json

Here is an example `data.json` file that is used to store the configs on the pi in the old architecture. This is no longer relevant

```json
{
    "settings": {
        "lat": 47.123,
        "long": -120.123,
        "method": "ISNA",
        "jurisprudence": "Standard",
        "tz": "America/Los_Angeles",
        "athans": {
            "fajr": {
                "athanToggle": true,
                "icon": "mdi-weather-sunset-up",
                "name": "Fajr",
                "notificationTime": 10,
                "notificationToggle": true,
                "volume": 40,
                "athan": {
                    "label": "Fajr Athan 1",
                    "desc": "Mohammad Al-Amin Mosque Beirut",
                    "value": "athan_fajr_1.mp3",
                    "type": "fajr"
                },
                "notification": {
                    "label": "Tweet",
                    "value": "tweet.mp3",
                    "type": "notification"
                }
            },
            "dhuhr": {
                "athanToggle": true,
                "icon": "mdi-weather-sunny",
                "name": "Dhuhr",
                "notificationTime": 10,
                "notificationToggle": true,
                "volume": 40,
                "athan": {
                    "label": "Takbir 2",
                    "desc": "Alafasy Partial Athan",
                    "value": "takbir_2.mp3",
                    "type": "takbir"
                },
                "notification": {
                    "label": "Tweet",
                    "value": "tweet.mp3",
                    "type": "notification"
                }
            },
            "asr": {
                "athanToggle": true,
                "icon": "mdi-weather-partly-cloudy",
                "name": "Asr",
                "notificationTime": 10,
                "notificationToggle": true,
                "volume": 40,
                "athan": {
                    "label": "Takbir 3",
                    "desc": "Athkar App Partial Athan",
                    "value": "takbir_3.mp3",
                    "type": "takbir"
                },
                "notification": {
                    "label": "Tweet",
                    "value": "tweet.mp3",
                    "type": "notification"
                }
            },
            "maghrib": {
                "athanToggle": true,
                "icon": "mdi-weather-sunset-down",
                "name": "Maghrib",
                "notificationTime": 10,
                "notificationToggle": true,
                "volume": 40,
                "athan": {
                    "label": "Athan 5",
                    "desc": "Bosnia",
                    "value": "athan_5.mp3",
                    "type": "athan"
                },
                "notification": {
                    "label": "Tweet",
                    "value": "tweet.mp3",
                    "type": "notification"
                }
            },
            "isha": {
                "athanToggle": true,
                "icon": "mdi-weather-night",
                "name": "Isha",
                "notificationTime": 10,
                "notificationToggle": true,
                "volume": 40,
                "athan": {
                    "label": "Athan 3",
                    "desc": "Ameen Ka3sees Algeria",
                    "value": "athan_3.mp3",
                    "type": "athan"
                },
                "notification": {
                    "label": "Tweet",
                    "value": "tweet.mp3",
                    "type": "notification"
                }
            }
        },
        "speaker": {
            "cast_type": "audio",
            "port": 8009,
            "name": "Studio Display",
            "ip": "192.168.86.36",
            "uuid": "59591d9e-db4f-2fba-bb22-55d2a5b79298",
            "model": "Google Nest Hub"
        }
    }
```