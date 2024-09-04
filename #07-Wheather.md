#### geolocation.getCurrentPosition()

<문법>
```javascript echo
getCurrentPosition(success)
getCurrentPosition(success, error)
getCurrentPosition(success, error, options)
```
<파라미터>
- sucess : GeolocationPosition object를 하나 입력 받는 함수. -> user의 위치를 얻음.
- error : GeolocationPositionError object를 하나 입력 받는 함수. 