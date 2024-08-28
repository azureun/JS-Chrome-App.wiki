setTimeout() 함수
전역 setTimeout() 메서드는 만료된 후 함수나 지정한 코드 조각을 한 번 실행하는 타이머를 설정.

> 구문
```javascript echo
setTimeout(code)
setTimeout(code, delay)

setTimeout(functionRef)
setTimeout(functionRef, delay)
setTimeout(functionRef, delay, param1)
setTimeout(functionRef, delay, param1, param2)
setTimeout(functionRef, delay, param1, param2, /* … ,*/ paramN)
```
> 예시
```javascript echo
function sayHello(){
    console.log("hello");
}

setInterval(sayHello, 5000);    //5초에 1번씩 hello 출력
```