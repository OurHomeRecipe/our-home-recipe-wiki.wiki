##  ⚙️ Back‐End 팀별 회의 (09.09)

###  🙋‍♂️참여자 : 현수, 성오, 광우

###  🛠️ 개발 환경:

DB만 존재한다고 가정 (MySQL Workbench로 대체 가능)
But, CI/CD 파이프라인 구축을 할 것임. 도구 사용: GitHub Actions,Docker etc

###  👨‍💻 개발 프로세스:
개발자가 'dev' 브랜치에 코드를 push
CI/CD 환경 설정 파일이 저장소에 포함되어 있음

###  🔄 CI/CD 파이프라인:
'dev' 브랜치로 merge 시 자동 배포 프로세스 시작

###  🐳 Docker를 사용한 컨테이너화:
프로젝트 관련 파일들을 포함한 Docker 이미지 생성
docker-compose up -d 명령어를 통한 컨테이너 실행

###  🚀 배포 프로세스:
GitHub Actions를 통해 자동화된 배포 파이프라인 구축
배포 순서: GitHub (dev merge) -> Docker 이미지 생성 -> AWS 배포
AWS 서버에서 Docker 이미지 처리 및 실행

###  🔁  무중단 배포 및 부분 업데이트:
Nginx를 활용한 무중단 배포 전략
2차 개발 때 생각.

###  🧪  테스트 및 문서화:
테스트 코드 작성 및 실행
Spring REST Docs를 이용한 API 문서 자동 생성
Swagger UI를 통한 API 문서화 및 테스트 인터페이스 제공

###  🔮  향후 개발 방향:
TDD(테스트 주도 개발) 방식 도입 예정
다음 기능 개발부터 TDD 적용 계획