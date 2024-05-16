## 배경

AWS Lambda 상태에 따라 API 응답 시간에 차이가 있습니다.

## 결론

API 응답 시간이 늦은 경우에 맞춰 디바운스 delay 를 적용하자니 사용자 경험을 해칩니다. API 응답 시간이 늦은 경우가 매번 그러하다고 볼 수 없기 때문입니다. 때문에 API 응답 시간의 평균치를 delay 로 설정하였습니다.

![image](https://github.com/kimdev0206/project-3/assets/53007747/c38ab44d-7ecd-42f4-a3dd-944e6e2f9000)
