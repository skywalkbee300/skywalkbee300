# Backend Developer

Java와 Spring Boot를 중심으로 백엔드를 개발합니다. 외부 서비스 연동부터 Linux·AWS 배포까지 경험했고, 요청이 실패하거나 결과가 늦게 도착했을 때 데이터와 화면에 무엇이 남는지도 살핍니다.

## Projects

### [Ticket War](https://github.com/skywalkbee300/ticket-war) · 야구장 좌석 예매

여러 좌석을 한 번에 선택했을 때 하나라도 이미 선점됐다면, 이번 요청으로는 어떤 좌석도 새로 잡히지 않도록 구현했습니다. Redis Lua 스크립트로 대상 좌석의 잠금 상태를 함께 확인하고, Spring 트랜잭션 안에서 모든 좌석의 선점 가능 여부를 검증한 뒤 예약을 저장했습니다.

실패 테스트에서는 오류 응답뿐 아니라 기존 좌석 상태가 유지되고 새 예약 저장 메서드가 호출되지 않는지도 확인했습니다. 예약·결제·티켓을 별도 서비스로 나눈 뒤에는 Kafka 이벤트로 처리 결과를 전달하고, 예약이 실패하면 결제를 취소하는 흐름도 구현했습니다.

### [EEUM](https://github.com/skywalkbee300/eeum) · 어르신과 가족을 잇는 스마트 돌봄 서비스

가족이 보낸 메시지를 음성으로 들을 수 있도록 외부 음성 합성 서버를 연동했습니다. 음성 생성이 늦어져도 텍스트는 먼저 읽을 수 있게 메시지를 저장하고, 음성이 준비되면 작업 ID로 원래 메시지를 찾아 결과를 연결했습니다.

테스트 서버에서 일부 완료 웹훅이 도착하지 않아, 미완료 작업을 주기적으로 조회하는 경로를 유지했습니다. AWS EC2에 Spring Boot 서버를 배포하고 RDS 연결을 설정했으며, GitLab과 Jenkins를 연동해 테스트 서버 배포를 자동화했습니다.

### [DONT](https://github.com/ChickenBearTang/dont) · 저축·소비 관리 서비스

저축과 소비 내역을 관리하고, 구매 전에 다른 사용자에게 의견을 구할 수 있는 서비스입니다. 커뮤니티·회원 기능을 맡아 Spring Boot API와 React·TypeScript 화면을 개발했습니다.

### [SUDA](https://github.com/not-found-suda/suda) · 수어·음성 소통 서비스

농인 부모와 청인 자녀의 대화를 돕는 서비스입니다. 기기에서 수어를 인식한 뒤 결과를 자막과 음성으로 전달하며, 팀에서 Android 앱 개발을 맡았습니다.

## Tech Stack

![Java, Spring, PostgreSQL, MySQL, Redis, Docker, AWS, Linux](https://skillicons.dev/icons?i=java,spring,postgres,mysql,redis,docker,aws,linux&perline=8)
