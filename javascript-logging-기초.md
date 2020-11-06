# console 객체

## console.trace()

console.trace()는 console.log()가 출력하는 내용에 추가로 stackt trace도 출력한다.

```javascript
var user = { name: '홍길동', age: 19 };

function main(param) {
  console.log(user);
  console.trace(user);
}

main(user);
```

```javascript
{name: "홍길동", age: 19}

{name: "홍길동", age: 19}
main        @ VM395:3
(anonymous) @ VM437:1
```

## console.log({ user })
``` javascript
var user1 = { name: '홍길동', aeg: 19 };
var user2 = { name: '임꺽정', age: 20 };
console.log({ user1, user2 });
```

``` javascript
user1: {name: "홍길동", aeg: 19}
user2: {name: "임꺽정", age: 20}
```

## console.table(배열)
배열을 표 형태로 출력한다.

![log level](/quack337/memo1/blob/main/images/console-table.png)

## console.profile(이름), console.profileEnd(이름)
CPU profile

![console profile](/quack337/memo1/blob/main/images/profile1.jpg)
![console profile](/quack337/memo1/blob/main/images/profile2.gif)

## console.time(이름), console.timeEnd(이름)
시간 측정
```javascript
console.time("측정1");
console.timeEnd("측정1");

측정1: 5935.797119140625 ms
```

## console.count(이름)
```javascript
for (var i=0; i<5; ++i) 
   console.count("측정2");

측정2: 1
측정2: 2
측정2: 3
측정2: 4
측정2: 5
```

# logging with CSS
```javascript
console.log("%c%s %c%s", 
   "display: block; padding: 20px 50px; background-color: #ffa", "안녕하세요", 
   "display: block; border: 1px solid gray; padding: 20px 50px; color: red;", "메시지 출력")
```
|format string|값|
|-|-|
|%c|CSS 서식|
|%s|메시지|


# 개발자 창

## debugger 명령어
소스 코드에 debugger 명령을 삽입하고 실행하는 것은, 
그 부분에 웹브라우저 개발자창의 중단점(breakpoint)을 설정하고 디버깅을 시작하는 것과 같다.

## log levels
DEBUG, INFO, WARN, ERROR, FATAL

``` javascript
console.error(msg) ERROR
console.warn(msg)  WARN
console.log(msg)   INFO
console.debug(msg) DEBUG
```

웹브라우저 콘솔의 기본 로깅 레벨은 INFO 단계이다. (변경 가능하다)
따라서 console.debug(msg) 출력으 보이지 않는다.

![log level](/quack337/memo1/blob/main/images/log-level.gif)

## 원문
https://dev.to/ackshaey/level-up-your-javascript-browser-logs-with-these-console-log-tips-55o2?utm_source=digest_mailer&utm_medium=email&utm_campaign=digest_email