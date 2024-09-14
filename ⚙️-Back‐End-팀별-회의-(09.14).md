##  ⚙️ Back‐End 팀별 회의 (09.14)

###  🙋‍♂️참여자 : 성오, 광우, 현수

###  🛠️ 주요 내용 :
- Rest Docs + Swagger UI 구현 완료
- GateWay 기능 구현 완료
- DB 파일 경로 변경

####  🚀 테스트 코드 변경사항 :
- fieldWithPath.type() 지정
- @DisplayName("1-1. 회원가입 테스트 - 성공") 식으로 설정해서 테스트 순서를 지정
- build.gradle 태스크 및 설정 변경

###  🧪  문서화 관련 전체적인 흐름 (gradle task) :
① cleanGeneratedSnippets : 이전에 생성된 스니펫 디렉토리(snippetsDir)을 삭제<br/><br/>
② tasks.withType(Test) : 테스트를 실행하면서 REST docs를 통해 스니펫이 snippetsDir에 생성<br/><br/>
③ openapi3 : OpenAPI3 스펙의 명세 파일을 생성 (openapi3.yaml)<br/><br/>
④ allGeneratedDocs : 생성된 명세 파일을 gateway 모듈의 src/main/resources/static 디렉토리로 복사<br/><br/>


###  🔁  사용방법 (Swagger UI) :
① 테스트 코드 문서화 (./gradlew allGeneratedDocs)<br/><br/>
② Docker 실행 (docker compose up -d)<br/><br/>
③ GatewayApplication 서버 실행<br/><br/>
④ MemberApplication 서버 실행<br/><br/>
⑤ http://localhost:8080/v1/swagger-ui.html 접속<br/><br/>
![image](https://github.com/user-attachments/assets/1b8530fb-6154-4d9f-80da-bdc98d8a43ed)

###  👨‍💻 Gateway :
- Gateway는 쉽게 말하면 하나의 port로 접속했을 때 service에 맞는 port로 매핑(라우팅)해주는 역할
- 성능적인 부분도 기여할 수 있음
- 추가 학습 필요

###  🔮  업무 분담 :
**성오:** CI/CD 파이프라인 구성 <br/><br/>
**광우:** Member 관련 기능 (회원 조회, 회원 수정, 회원 삭제)<br/><br/>
**성오:** Recipe 관련 기능 (현재 테이블 미구현으로 구체적인 Issue 등록 전까지 사전 준비 및 개인 학습)<br/><br/>