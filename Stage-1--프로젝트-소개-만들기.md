프로젝트 명 : 엘라스틱 서치

간단한 한줄 요약 : 분산형 레스트풀(RESTful) 검색 및 분석 엔진이며, 정형, 비정형, 위치정보, 메트릭 등 원하는 방법으로 다양한 유형의 검색을 수행하고 결합할 수 있다.

사용언어 : 자바 99, Groovy 0.8, Shell 0.2 
(Shell - 유닉스 계열에서 사용되는 명령어들의 조합으로 구성, 운영체제의 명령 해석)

feature 시나리오 : 
<분산시스템>
- 여러 개의 노드로 구성되는 분산 시스템
- 기존 노드에 새 노드를 연결하여 확장 가능
- 데이터는 각 노드에 분산 저장
- 복사본을 유지하여 노드 데이터 보호

총 코드 수
language                  files         blank     comment     code
java                       5457         119196     183457    681606
YAML                        440           5424       2043     36294
JSON                        208             11          0     13707
-------------------------------------------------------------------
SUM                        6296         126935     190195    747167

폴더 구조 & 프로젝트 폴더기준 : Tree가 너무 복잡 + 아직 모자란 실력..

최대 depth : 11

.git
.github
benchmarks
buildSrc
client
core
dev-tools
distribution
docs
modules
plugins
qa
rest-api-spec
test
