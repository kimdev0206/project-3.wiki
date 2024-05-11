## 문제점

배포 시, window.location.href 을 활용한 페이지 이동이 원활하지 않다. 

useNavigate 훅을 사용해 페이지 이동을 하려 했지만, 사용처가 클래스 메서드라서 다음과 같은 에러가 발생한다.

```
react-dom.production.min.js:166 Uncaught (in promise) Error: Minified React error #321; visit https://reactjs.org/docs/error-decoder.html?invariant=321 for the full message or use the non-minified dev environment for full errors and additional helpful warnings.
```