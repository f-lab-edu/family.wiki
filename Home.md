# Welcome to the family wiki!

![image](https://github.com/user-attachments/assets/2ebf43fa-8184-4dd5-b146-525e74387a84)


본 서비스는 사용자들이 가족들 간 소통을 활발하게 하고 일정을 관리하는데 도움을 주는 애플리케이션입니다. 이 앱은 사용자들이 서로의 생각과 고민들을 알아가고 이벤트를 생성하며  가족 간의 이해와 고민을 해결해 나가는데 도움이 됩니다.

# Home

- [Family 소개](https://github.com/f-lab-edu/family/wiki)

# Use Case

- [Use Case](https://github.com/f-lab-edu/family/wiki/Use-Case)

# API 문서

API 설계시 각 Model 들을 독립적으로 보고 Model 중심으로 설계하였습니다.

예를 들어 question과 관계를 맺고 있는 answer 를 조회하는 endpoint의 경우

`Endpoint: /api/v1/answers?questionToken=qun_eaklioyvsa`
와 같이 설정하였습니다.

다른 대안은 `/api/v1/question/{questionToken}/answers` 로 할 수 있습니다.

하지만 위와 같이 설계한 이유는 answer 과 question을 각기 다른 독립적인 Model로 생각하여 answer로 접근하는 것이 적절하다고 생각하였기 때문입니다.

- [Question API 문서](https://github.com/f-lab-edu/family/wiki/Question-API-%EB%AC%B8%EC%84%9C)
- [Answer API 문서](https://github.com/f-lab-edu/family/wiki/Answer-API-%EB%AC%B8%EC%84%9C)
- [Event API 문서](https://github.com/f-lab-edu/family/wiki/Event-API-%EB%AC%B8%EC%84%9C)
- [Week Theme API 문서](https://github.com/f-lab-edu/family/wiki/Week-Theme-API-%EB%AC%B8%EC%84%9C)
- [Video Call API 문서](https://github.com/f-lab-edu/family/wiki/Video-Call-API-%EB%AC%B8%EC%84%9C)
# API 호출 시나리오

- [API 호출 시나리오](https://github.com/f-lab-edu/family/wiki/API-%EA%B0%84%EC%9D%98-%ED%9D%90%EB%A6%84-%EB%B0%8F-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)

# 벤치 마킹

- [벤치 마킹](https://github.com/f-lab-edu/family/wiki/%EB%B2%A4%EC%B9%98-%EB%A7%88%ED%82%B9-%E2%80%90-Someone)