1. 개발환경

Elasticsearch를 빌드 시스템으로 사용하므로 **Gradle**이 설치되어 있는지 확인하십시오. Gradle은 성공적으로 빌드하려면 버전 3.3 이상이어야합니다.
**Eclipse **및 IntelliJ IDE에서 개발을 지원합니다. **Eclipse의 경우 우리가 지원하는 최소 버전은 Eclipse Oxygen (버전 4.7)입니다.** 
 
Eclipse 사용자는 자신의 IDE(gradle eclipse)를 자동으로 구성 할 수 있습니다. 다음에 File : Import : Existing Projects를 Workspace에 배치하십시오. 중첩 프로젝트 검색 옵션을 선택하십시오. 또한 Eclipse가 GC 오버 헤드 오류를 피하기 위해 eclipse.ini를 적절히 수정하여 2048m의 힙을 사용하는지 확인하고자 할 것입니다.

Elasticsearch 코드베이스는 Java assert를 많이 사용하며 테스트 러너는 어설 션을 JVM 내에서 활성화해야합니다. 이는 시작할 때 플래그 -ea를 JVM에 전달하여 수행 할 수 있습니다.
 
Eclipse의 경우 환경 설정 -> Java -> 설치된 JRE로 이동하여 VM 인수에 -ea를 추가하십시오.

gradle 설치 방법 : http://typez.blog.me/221021406941

![29601620-651765e0-8817-11e7-9124-30f1c804adf1](https://user-images.githubusercontent.com/28823619/29603742-4517100c-8820-11e7-8d26-8e16da85a308.png)

2. 컴파일/실행 테스트
![29601720-eed6198e-8817-11e7-8928-120bdd34733e](https://user-images.githubusercontent.com/28823619/29603744-47009104-8820-11e7-8421-78e0224d3ff5.png)

3. Git 개발 환경 구성
![noname01](https://user-images.githubusercontent.com/28823619/29603889-c4d2a14e-8820-11e7-9917-d269d3e8d0a5.png)