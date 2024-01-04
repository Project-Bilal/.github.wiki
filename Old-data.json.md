Here is an example `data.json` file that is used to store the configs on the pi in the old architecture. This is no longer relevant

```json
{
    "settings": {
        "lat": 47.xxxxxx,
        "long": -122.xxxxxx,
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